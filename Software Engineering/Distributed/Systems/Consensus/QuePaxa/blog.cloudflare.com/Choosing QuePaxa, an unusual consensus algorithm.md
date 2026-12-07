# [Choosing QuePaxa, an unusual consensus algorithm](https://blog.cloudflare.com/choosing-quepaxa/)
* Well-established consensus algorithms like Raft, Paxos, Viewstamped Replication, rely on a single leader process being available and having predictable latency
  * If the leader experiences a network partition or experiences higher latency than usual, the entire consensus system slows down or becomes unavailable until the leader is replaced or recovers
* Cloudflare's Meerkat is a distributed system where replicas agree upon an ordered log of events
  * The ordered log of events is decided by a consensus algorithm
* Meerkat is leveraged for a key/value store where the consensus algorithm guarantees that each replicas' logs do not diverge
  * Thus, each replica has identical key/value states
* Unlike similar consensus services like Consul, etcd, and Apache Zookeeper, a Meerkat cluster can be distributed across continents and can be connected by network links that have high and variable latency

## Abstract high-level summary of how Paxos works
* There are two kinds of processes: **proposers** and **acceptors**
* At an abstract level, the goal of the system is for a majority of **acceptors** to agree on a value proposed by some **proposer**
* There are two phases: the **Prepare** phase and the **Accept** phase
* In the **Prepare** phase, any **proposer** can send a ballot number to a majority of **acceptors**
  * This ballot number serves as a promise that **acceptors** will only accept proposals with that ballot number or higher
* In the **Accept** phase, the **proposer** sends its proposal along with the ballot number to a majority of **acceptors**
  * If the majority of **acceptors** still hold the ballot number of the proposal, the proposal is accepted
* When two or more **proposers** submit proposals at the same, another **proposer** can interleave its own higher ballot number in between the **Prepare** and **Accept** phases, blocking lower-numbered ballots
  * These two **proposers** can repeatedly block each other from progressing (destructively interfere)
* Destructive interference is more likely the more (concurrent) **proposers** there are
* Paxos does not guarantee that proposals are *eventually decided* (**liveness**) without assuming that, at some point, all messages arrive within a bounded amount of time
  * This is called partial synchrony

## Leaders
* To avoid this contention, most deployed consensus algorithms add a special **leader proposer**
  * The **leader** is the only replica that can make proposals
  * Centralizing proposal power in one replica forces an order on concurrent requests and avoids competing proposals
* When a leader fails, a new leader needs to be elected
  * Leader recovery / election is often how destructive interference returns to leader-based systems
* Raft elects a new leader using a majority vote
  * A replica that suspects that the leader has failed announces itself as a candidate for leadership
  * Replica requests a vote from other replicas
    * If a majority of replicas agree to vote for the candidate, it becomes the new leader
    * If a majority of replicas do not agree to vote for the candidate, a new election starts
  * Because multiple replicas can become candidates, multiple candidates can try and acquire a majority vote simultaneously
    * Like in Paxos, two (or more) replicas can mutually prevent each other from getting support from a majority and becoming leader
    * And with more failed elections, more replicas will try to be elected leader
  * Metastable failures are failure patterns that perpetuate even when the initial failure reason is resolved
    * A short-lived network outage can make the leader appear like it has permanently died and trigger leader elections
    * These elections can continue for much longer than the short-lived network failure

## When fault detection goes awry
* If replicas detect leader failures inaccurately, the system may spend an inordinate amount of time in recovery and not serving requests
* A predictable pattern of communication like a heartbeat or acknowledgement is necessary for communication over a network
  *  If an expected message does not arrive within the expected time, we suspect a fault
  * The difficulty is around managing these message timing expectations
* If a server does not reply in some amount of time, some type of terminal server failure vs. a slow network is indistinguishable
* Any practical fault detector has to make a guess based on how long it has been waiting
  * In leader-based algorithms, the outcome of these guesses triggers leader elections

## When fault detection is slow
* Fault detectors react to failures by observing messages on the network
  * The detector's timeout cannot be below network latency
* Raft is commonly deployed with an election timeout that isis 5-10x the network round-trip time
  * The election timeout needs to be high enough to give the leader the chance to signal that it is alive

## Why QuePaxa is the right fit
* Like Paxos, there are two roles: proposers and recorders
  * Proposers submit proposals that await a future decision
  * Recorders serve as intermediaries between proposers, recording every proposal they see
 * QuePaxa signs priority to proposals (random number)
 * An optional leader gets an exclusive maximum priority
 * When proposers receive a higher priority proposal from a recorder, they adopt the new proposal and begin broadcasting the higher priority proposal instead of their previous lower priority proposal
  * Thus, as more proposers submit proposals, the more likely the proposers are able to converge on the highest priority proposal
 * A proposer is designated the leader
 * The leader is the only proposer capable of deciding
 * Leader always proposes with the highest priority
 * Clients aren't forced to make requests to the leader
 * If the leader is unavailable, clients keep making requests to other proposers
 * Leader is optional, and is, effectively, a decision-making optimization (fast path)
* Clients send proposals to every replica
  * Non-leader replicas wait for some small timeout
  * This lets the optional leader submit a proposal (and use that proposal, since it has the highest priority)
* Increased number of proposers lead to an increase in broadcasted proposals which in turn leads to a greater likelihood that replicas fail to make decision within a round

## How QuePaxa works under the hood
* Each round is made up of four phases
* New rounds start when a proposal hasn't been decided in the last phase of the current round
* Phase 0: Proposers randomly select priorities
  * Proposers send proposals to recorders
  * Proposers then adopt the highest-priority proposal they receive from a majority of recorders first
  * If it's the first round and the leader knows its proposal reached a majority of recorders first, the leader decides immediately
* Phase 1: Proposers spread their adopted proposal to a majority of recorders
* Phase 2: Proposers ask a majority of recorders for the highest-priority proposal they saw in Phase 1
  * If the highest-priority proposal matches their own adopted proposal, they decide on this proposal
* Phase 3: Any proposer that failed to decide in the previous phase adopts the proposal they've received from the majority of recorders
* Leader Fast Path: checks if the leader reached a majority of recorders
  * Leader priority will always have the highest possible priority
  * Due to majority intersection, any other proposer that queries a majority of recorders will always see the leader's proposal as the proposal with the highest priority (and thus, adopt the leader's proposal)
* Slow Path: leader fails to reach a majority of recorders first
  * Phase 0: Second proposer reaches two out of the three recorders in this example system
    * The fast path is blocked because the leader has not reached a majority of recorders
  * Phase 1: Proposers spread the proposal they just adopted in Phase 0 (i.e. the second proposer's proposal) to a majority of recorders
  * The recorders keep track of the highest-priority proposal they observe
 * Phase 2: Each proposer determines if a higher-priority proposal gained enough support to overtake its own proposal by asking a majority of recorders for the highest-priority proposal they observed during Phase 1
   * If the highest proposal returned is still their adopted priority, they decide on this proposal
   * In the illustrated example, the leader will see its own proposal as the highest-priority proposal
   * The second proposer sees conflicting summaries where one recorder didn't receive the leader's proposal but received the second proposer's proposal
     * However, the other two recorders ended up seeing the leader's proposal and thus pass this priority to the second proposer
     * Thus, the second proposer sees a higher priority proposal from a recorder for the leader's proposal
     * The second proposer does not decide on a proposal
 * Phase 3: This is the cleanup phase where proposers that don't decide in Phase 2 make a decision to prepare for the next round
   * Proposers spread their proposals again and adopt the maximum priority proposal seen amongst a majority of recorders
   * If a decision was made by a proposer in Phase 2, the majority of recorders would have that proposal
   * Any remaining proposers are guaranteed to adopt this proposal
