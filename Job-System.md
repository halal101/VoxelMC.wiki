# Job System

`JobSystem` owns a fixed number of worker threads and a bounded task queue. When the queue is full, submission fails with an exception instead of growing without limit.

Ready tasks run by priority (`urgent`, `normal`, `background`) and submission order among equal priorities. Jobs can depend on previously submitted jobs from the same pool. Workers select ready work rather than blocking on unfinished dependencies. Dependency and task exceptions are carried by completion handles.

Cancellation requests a C++ stop token. A queued cancelled task completes with an exception; running work must check the token itself. Shutdown rejects new submissions, drains queued work, and joins workers.

Do not call shutdown from a worker, wait inside a worker for new work submitted to the same pool, or run a task that waits forever. The queue uses a bounded linear scan and one mutex; work stealing and starvation guarantees are not implemented.
