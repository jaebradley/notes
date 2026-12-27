# [How Redis Stays Fast with a Single-Threaded Event Loop - Redis Decode 2](https://sushantdhiman.dev/blog/redis-decode-2/)

## Event Loop
* Creating a new thread to handle every request is wasteful because most of the time the thread is idle waiting for disk I/O to complete
* Single thread that accepts multiple clients
* Does not block on a single client request, but instead starts processing other requests and puts clients waiting for disk I/O to complete in a queue to process when the clients are ready
* Two types of events in Redis: file events and time events
  * File events are those related to disk I/O
  * Time events are Redis cron jobs that run a particular function at regular intervals of time

## `aeProcessEvents`
* `fd_set` (File Descriptor Set) is a data structure maintained by the Linux kernel that stores file descriptors (network sockets, files)
* `aeProcessEvents` processes all `AE_READABLE` and `AE_WRITABLE` events
* Stores `AE_READABLE/WRITABLE` events in the appropriate `fd_set`
* `select(maxfd=1, &rfds, &wfds, &efds, tvp)`: Call the `select` system call
  * System call returns how many file descriptors are ready to read or write from the given set of file descriptors
  * If the return value is greater than `0`, there is at least one file descriptor ready for processing
  * The underlying file descriptors (`&rfds`, `&wfds`, and `&efds`) modified to contain only file descriptors that are ready to process
  * Within the event loop, find the processable file descriptor(s), execute the `fileProc` function, passing any arguments needed by the `fileProc` function for this specific event
* Main function starts an infinite loop `while (false) { aeProcessEvents(eventLoop, AE_ALL_EVENTS) }`

