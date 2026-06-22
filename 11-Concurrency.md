# Threads

### Introducing Threads

### Thread’s Life Cycle

### Platform threads and Virtual Threads

### Understanding Thread Concurrency

### Creating a Thread

### Daemon Threads

# Concurrency API

### Single-Thread Executor

### Submitting Tasks

### Waiting for Results

### Investigating Callable

### Shutting Down

### Scheduling Tasks

### Increasing Concurrency with Pools

# Identifying Threading Problems

### Liveness

- Deadlock
- Livelock
- Starvation

### Race Conditions

# Thread-Safe Code

### Atomic Classes

### Access with synchronized Blocks

### Synchronizing Methods

### Lock Framework

### Orchestrating Tasks with a CyclicBarrier

# Concurrent Collections

### Memory Consistency Errors

### Concurrent Classes

### Obtaining Synchronized Collections

# Parallel Streams

### Creating Parallel Streams

### Performing a Parallel Decomposition

### Processing Parallel Reductions

### Performing Order-Based Tasks

### Combining Results with reduce()

### Combining Results with collect()

### Performing a Parallel Reduction on a Collector

---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# Threads

### Introducing Threads

### Thread’s Life Cycle

### Platform threads and Virtual Threads

### Understanding Thread Concurrency

The property of executing multiple threads and processes at the same time is referred to as concurrency. A thread scheduler determines which threads
should be currently executing. For example, a thread scheduler may employ a round-robin schedule in which each available thread receives an equal number of CPU cycles with which to execute, with threads visited in a circular order.

When a thread’s allotted time is complete but the thread has not finished processing, a context switch occurs. A context switch is the process of storing a thread’s current state and later restoring the state of the thread to continue execution. Since there’s a cost to context switch due to lost time and having to reload a thread’s state, intelligent thread schedulers do their best to minimize the number of context switches while keeping an application running smoothly.

Finally, a thread can interrupt or supersede another thread if it has a higher thread priority. A thread priority is a numeric value associated with
a thread that the thread scheduler considers when determining which threads should execute. The priority can be set from 1 (Thread.MIN_PRIORITY) to 10 (Thread.MAX_PRIORITY), either before a thread is started or while it is running.

```java
var thread1 = new Thread(() -> System.out.print("Super Important"));
thread1.setPriority(Thread.MAX_PRIORITY);
thread1.start();

var thread2 = new Thread(() -> System.out.print("Less Important"));
thread2.start();
thread2.setPriority(2);
```

Note that thread priority is just a suggestion and the JVM does not guarantee the order that the threads will execute. For example, if there are
enough thread resources available for all processes, then all threads will run at the same time.

### Creating a Thread

Creating and starting a Thread

| Code | Type | Description |
|---|---|---|
| `var builder = Thread.ofPlatform();`<br>`Thread thread =`<br>`builder.start(runnable);` | Platform | Factory |
| `var builder = Thread.ofVirtual();`<br>`Thread thread =`<br>`builder.start(runnable);` | Virtual | Factory |
| `Thread thread = new Thread(runnable);`<br>`thread.start();` | Platform | Constructor |

### Daemon Threads

# Concurrency API

Java includes the java.util.concurrent package. The Concurrency API includes the ExecutorService interface, which defines services that create and manage threads.

### Single-Thread Executor

The Concurrency API includes the Executors factory class that can be used to create instances of the ExecutorService object.

```java
try (ExecutorService service = Executors.newSingleThreadExecutor()) {
    System.out.println("begin");
    service.execute(printInventory);
    service.execute(printRecords);
    service.execute(printInventory);
    System.out.println("end");
}
```

### Submitting Tasks

ExecutorService methods
| Method name | Description |
|---|---|
| `void execute(Runnable command)` | Executes Runnable task at some point in future. |
| `Future<?> submit(Runnable task)` | Executes Runnable task at some point in future and returns Future representing task. |
| `<T> Future<T> submit(Callable<T> task)` | Executes Callable task at some point in future and returns Future representing pending results of task. |
| `<T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks)` | Executes given tasks and waits for all tasks to complete. Returns List of Future instances in the same order in which they were in original collection. |
| `<T> T invokeAny(Collection<? extends Callable<T>> tasks)` | Executes given tasks and waits for at least one to complete. |

### Waiting for Results

### Investigating Callable

### Shutting Down

### Scheduling Tasks

### Increasing Concurrency with Pools

# Identifying Threading Problems

### Liveness

- Deadlock
- Livelock
- Starvation

### Race Conditions

# Thread-Safe Code

### Atomic Classes

### Access with synchronized Blocks

### Synchronizing Methods

### Lock Framework

### Orchestrating Tasks with a CyclicBarrier

# Concurrent Collections

### Memory Consistency Errors

### Concurrent Classes

### Obtaining Synchronized Collections

# Parallel Streams

### Creating Parallel Streams

### Performing a Parallel Decomposition

### Processing Parallel Reductions

### Performing Order-Based Tasks

### Combining Results with reduce()

### Combining Results with collect()

### Performing a Parallel Reduction on a Collector

---

Practice Set 1: 02, 06, 10, 37, 58

Practice Set 2: 33




