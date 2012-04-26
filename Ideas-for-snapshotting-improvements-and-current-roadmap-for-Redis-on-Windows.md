# Ideas for snapshotting improvements and current roadmap for Redis on Windows

This is a quick overview of our plan to improve Redis on Windows. We are considering various alternative approaches, each with pros and cons. We will prototype and collect data to determine which one is more likely to provide a good solution. 
Comment, suggestions and new ideas are welcome!

## Current Plan

### 1.	[Current Master Branch] Serialize the snapshot to memory buffer on a background thread, then write the buffer to disk.  The event-loop blocks on writes while the snapshot is serialized to memory buffer.

The patch we released in Dec was based on a very simple but potentially inefficient solution: it blocks the event-loop thread while the entire dataset is serialized to disk.  The prototype that is available in “background_snapshot” branch is based on a very straightforward improvement: start a background thread, which serializes the snapshot to memory buffer first, and then saves that buffer to disk. While the dataset is serialized to memory on the background thread the event-loop thread is unblocked for all reads and blocked only at the first write (until the serialization to memory buffer is completed).  Once the snapshot is serialized the event loop is unblocked (in case it was blocked on a write), and the buffer is written to disk.

**Pros:**

* Significant improvement compared to the current approach (where the event-loop thread could get blocked for several seconds waiting for data to be saved to disk), copying to buffer blocks the event-loop for no longer than a few hundred milliseconds (with 1,000,000 items in the dataset).
* Minimal changes to the code base.

**Cons:**

* Blocking for several hundred milliseconds might still not be acceptable on writes.
* Extra memory requirements to hold the temporary snapshot buffer.

### 2.	[bksavecow branch] Serialize on a thread, and do user-level copy-on-write

For the next release we are thinking of improving the snapshotting process by mimicking copy-on-write (Linux’s Fork()) at the application level. The basic idea is to serialize the dataset on a thread (so that the event-loop thread is not blocked), and create copies of objects that are being modified (while the serialization is happening).

**Pros:**

* Significant improvement over the previous approach.   In our initial measurements, the maximum latency that we’ve observed with this approach is 138ms with 1,000,000 items in a single ordered set.  With other data structures (of similar size datasets) we’re seeing latency no greater than 100ms.

**Cons:**

* Making copies of collection objects could be expensive (compared to incremental cost that OS-level COW provides).
* Deeper integration in the Redis codebase is required hence management of the Windows fork project could become more complex.

## Other ideas

### 1.	Serialize on a thread, and redo serialization if any writes occurred
The dataset would be serialized on a thread, while the event-loop thread is unblocked to handle requests.  When the serializer thread is done, it checks whether any modifications were made to the dataset while the snapshot pass was running.  If no – we’re done.  If yes, a new snapshot is created (or old snapshot is patched) based on the modified dataset.  The mechanism for determining modifications could either use Win32 write-watch (MEM_WRITE_WATCH), or just a ‘modified’ flag could be introduced directly into Redis data structures.

**Pros:**

* Could be less complex than user-level copy-on-write.

**Cons:**

* MEM_WRITE_WATCH approach requires a custom base allocator.
* Blocking the event-loop thread might still be required if many attempts to get the dataset serialized fail.
