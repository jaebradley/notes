# [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)

## TinyAgent
* Core loop is "Reason and Act" (ReAct) an "old" technique from 2022
* At every single loop, the model reasons about what it should do next, then it executes that particular action, observing any side-effects
* Usually action execution involves a tool call and the "observation" involves adding the tool call output to memory

```python
def _step(self) -> str | None:
    response = self.llm.generate(
        self.memory.get_messages(), tools=self.tools.schemas
    )
    self.memory.add(
        "assistant", response.content, tool_call=response.tool_call
    )
    if self.tools.is_done(response):
        return response.content

    result = self.tools.execute(response)
    role, observation = self.tools.observation(result)
    self.memory.add(role, observation)
    return None
```

## Pi

### Compaction
* Many thought-intensive activities (like coding sessions) will eventually reach context limits
* Conversation history is trimmed to open up space in the context window
  * Pi's context window will start compacting conversation history around 184k tokens
* Compaction involves an LLM summarizing the conversation history from the oldest loop steps
* The most recent 20k tokens are not compacted
* Pi writes each loop step to `JSONL` persisted on disk that are linked through `id` and `parent` pointers
* It is easy to revert an earlier step and branch from that step

### Steering
* While the model is executing, the model is queryable
* The user's query is injected right before tool call output is returned to the LLM
* There are two types of messages, a steering message that redirects the next LLM call and a follow-up message that waits until the model step has completed

## OpenCode

### Server
* Clients call an HTTP server that interacts with the LLM
* These clients share one SQLite session

### Code Mode
* Allows the LLM to write a short script chaining together multiple tool calls
* Thus, the step "output" is the output from this script of an entire chain of tool calls

### Planning
* When "Plan Mode" is activated, the harness blocks the `edit` tool from executing everything except `plan.md`

### Subagents
* When the LLM has to execute read-like tasks (e.g. `grep`) this task is delegated to a subagent
* The subagent will execute the task, filling up its context window
* The subagent will summarize its task outcomes and return this summary to the parent agent
