# [Lockfree Programming: A Mental Model](https://xorvoid.com/lockfree_programming_a_mental_model.html)
* Modern machines have lots of cores
* Mental model is not that there's a single computer but rather that there are many individual comptuers that are tightly networked-together
  * Additional mental model is that many concurrent programming operations are akin to networking concepts
  * Packet frames are cache lines
  * Maximum Transmission Unit is the cache line size
* In a single-threaded world, after loading a value from a pointer into a local variable we'd expect the local variable value to be the the same value as the pointer
  * In a multi-core machine, the pointer is shared state and after the pointer value is loaded into a local variable one should assume the pointer is stale
* Storing data takes time to propagate
  * `msg_send` and `msg_recv` are not sychronous
    * If loading and storing data was synchronous, every memory operation would require coordination across all CPUs, effectievely a big global lock
  * Data can be in CPU load/store queue

```c
int *ptr_to_shared_1;  // init: *ptr_to_shared_1 == 0
int *ptr_to_shared_2;  // init: *ptr_to_shared_2 == 0

void thread_1()
{
    *ptr_to shared_1 = 1;
  *ptr_to shared_2 = 1;
}

void thread_2()
{
  printf("value_1: %d\n", *ptr_to_shared_1);
    printf("value_2: %d\n", *ptr_to_shared_2);
}

// could produce the output
value_1: 0
value_2: 1
```

* `msg_send` and `msg_recv` can have independent delays
  * Some packets may take different paths and get reordered

## Fences Bring Order To Chaos
