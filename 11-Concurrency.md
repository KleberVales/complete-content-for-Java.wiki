# 1. Introducing Threads

## 1.1 Comparing to Virtual Threads

## 1.2 Understanding Thread Concurrency

## 1.3 Creating a Thread

## 1.4 Working with Daemon Threads

## 1.5 Managing a Thread’s Life Cycle

# 2. Concurrency API

## 2.1 Introducing the Single-Thread Executor

## 2.2 Submitting Tasks

## 2.3 Waiting for Results

## 2.4 Investigating Callable

## 2.5 Shutting Down a Thread Executor

## 2.6 Scheduling Tasks

## 2.7 Increasing Concurrency with Pools

# 3. Identifying Threading Problems

## 3.1 Liveness

### 3.1.1 Deadlock
### 3.1.2 Livelock
### 3.1.3 Starvation

## 3.2 Race Conditions

# 4. Thread-Safe Code

## 4.1 Understanding Thread-Safety

## 4.2 Protecting Data with Atomic Classes

## 4.3 Improving Access with synchronized Blocks

## 4.4 Synchronizing Methods

## 4.5 Lock Framework

### 4.5.1 Applying a ReentrantLock
### 4.5.2 Attempting to Acquire a Lock
### 4.5.3 Acquiring the Same Lock Twice

## 4.6 Orchestrating Tasks with a CyclicBarrier

# 5. Concurrent Collections

## 5.1 Understanding Memory Consistency Errors

## 5.2 Working with Concurrent Classes

## 5.3 Obtaining Synchronized Collections

# 6. Parallel Streams

## 6.1 Creating Parallel Streams

## 6.2 Performing a Parallel Decomposition

## 6.3 Processing Parallel Reductions

## 6.4 Performing Order-Based Tasks

## 6.5 Combining Results with reduce()

## 6.6 Combining Results with collect()

## 6.7 Performing a Parallel Reduction on a Collector

---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Introducing Threads

## 1.1 Comparing to Virtual Threads

## 1.2 Understanding Thread Concurrency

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


## 1.3 Creating a Thread

Creating and starting a Thread

| Code | Type | Description |
|---|---|---|
| `var builder = Thread.ofPlatform();`<br>`Thread thread =`<br>`builder.start(runnable);` | Platform | Factory |
| `var builder = Thread.ofVirtual();`<br>`Thread thread =`<br>`builder.start(runnable);` | Virtual | Factory |
| `Thread thread = new Thread(runnable);`<br>`thread.start();` | Platform | Constructor |

## 1.4 Working with Daemon Threads

## 1.5 Managing a Thread’s Life Cycle

# 2. Concurrency API

Java includes the java.util.concurrent package. The Concurrency API includes the ExecutorService interface, which defines services that create and manage threads.

## 2.1 Introducing the Single-Thread Executor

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

## 2.2 Submitting Tasks

**ExecutorService methods**
| Method name | Description |
|---|---|
| `void execute(Runnable command)` | Executes Runnable task at some point in future. |
| `Future<?> submit(Runnable task)` | Executes Runnable task at some point in future and returns Future representing task. |
| `<T> Future<T> submit(Callable<T> task)` | Executes Callable task at some point in future and returns Future representing pending results of task. |
| `<T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks)` | Executes given tasks and waits for all tasks to complete. Returns List of Future instances in the same order in which they were in original collection. |
| `<T> T invokeAny(Collection<? extends Callable<T>> tasks)` | Executes given tasks and waits for at least one to complete. |

## 2.3 Waiting for Results

## 2.4 Investigating Callable

## 2.5 Shutting Down a Thread Executor

## 2.6 Scheduling Tasks

## 2.7 Increasing Concurrency with Pools

# 3. Identifying Threading Problems

## 3.1 Liveness

### 3.1.1 Deadlock
### 3.1.2 Livelock
### 3.1.3 Starvation

## 3.2 Race Conditions

# 4. Thread-Safe Code

## 4.1 Understanding Thread-Safety

## 4.2 Protecting Data with Atomic Classes

## 4.3 Improving Access with synchronized Blocks

## 4.4 Synchronizing Methods

## 4.5 Lock Framework

### 4.5.1 Applying a ReentrantLock
### 4.5.2 Attempting to Acquire a Lock
### 4.5.3 Acquiring the Same Lock Twice

## 4.6 Orchestrating Tasks with a CyclicBarrier

# 5. Concurrent Collections

## 5.1 Understanding Memory Consistency Errors

## 5.2 Working with Concurrent Classes

## 5.3 Obtaining Synchronized Collections

# 6. Parallel Streams

## 6.1 Creating Parallel Streams

## 6.2 Performing a Parallel Decomposition

## 6.3 Processing Parallel Reductions

## 6.4 Performing Order-Based Tasks

## 6.5 Combining Results with reduce()

## 6.6 Combining Results with collect()

## 6.7 Performing a Parallel Reduction on a Collector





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

**ExecutorService methods**
| Method name | Description |
|---|---|
| `void execute(Runnable command)` | Executes Runnable task at some point in future. |
| `Future<?> submit(Runnable task)` | Executes Runnable task at some point in future and returns Future representing task. |
| `<T> Future<T> submit(Callable<T> task)` | Executes Callable task at some point in future and returns Future representing pending results of task. |
| `<T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks)` | Executes given tasks and waits for all tasks to complete. Returns List of Future instances in the same order in which they were in original collection. |
| `<T> T invokeAny(Collection<? extends Callable<T>> tasks)` | Executes given tasks and waits for at least one to complete. |

### Waiting for Results

The Future type is actually an interface.

```java
Future<?> future = service.submit(() -> System.out.println("Hello"));
```

**Future methods**
| Method name | Description |
|---|---|
| `boolean isDone()` | Returns true if task was completed, threw exception, or was cancelled. |
| `boolean isCancelled()` | Returns true if task was cancelled before it completed normally. |
| `boolean cancel(boolean mayInterruptIfRunning)` | Attempts to cancel execution of task and returns true if it was successfully cancelled or false if it could not be cancelled or is complete. |
| `V get()` | Retrieves result of task, waiting endlessly if it is not yet available. |
| `V get(long timeout, TimeUnit unit)` | Retrieves result of task, waiting specified amount of time. If result is not ready by time timeout is reached, checked TimeoutException will be thrown. |

The following uses a Future instance to wait for the results:
```java
import java.util.concurrent.*;

public class CheckResults {

   private static int counter = 0;

   public static void main(String[] unused) throws Exception {

      try (var service = Executors.newSingleThreadExecutor()) {
          Future<?> result = service.submit(() -> { for (int i = 0; i < 1_000_000; i++) counter++;});

          result.get(10, TimeUnit.SECONDS); // Returns null for Runnable

          System.out.println("Reached!");

       } catch (TimeoutException e) {
          System.out.println("Not reached in time");
       } 
     } 
}
```

The Future.get() method can take an optional value and enum type java.util.concurrent.TimeUnit. Table lists the full list of TimeUnit values since numerous methods in the Concurrency API use this enum.

**TimeUnit values**
| Enum name | Description |
|---|---|
| `TimeUnit.NANOSECONDS` | Time in one-billionths of a second (1/1,000,000,000) |
| `TimeUnit.MICROSECONDS` | Time in one-millionths of a second (1/1,000,000) |
| `TimeUnit.MILLISECONDS` | Time in one-thousandths of a second (1/1,000) |
| `TimeUnit.SECONDS` | Time in seconds |
| `TimeUnit.MINUTES` | Time in minutes |
| `TimeUnit.HOURS` | Time in hours |
| `TimeUnit.DAYS` | Time in days |


### Investigating Callable

The java.util.concurrent.Callable functional interface is similar to Runnable except that its call() method returns a value and can throw
a checked exception. 

```java
@FunctionalInterface 
public interface Callable<V> {
    V call() throws Exception;
}
```

When Callable<V> is passed to an ExecutorService via submit(), a Future<V> object is returned. 

```java
try (var service = Executors.newSingleThreadExecutor())
   Future<Integer> result = service.submit(() -> 30 + 11);
   System.out.println(result.get()); // 41
}
```

### Shutting Down

You might have noticed the ExecutorService has been declared in a try-with-resources block.

A thread executor creates a non-daemon thread on the first task that is executed, so forgetting to do this will result in your application never terminating.

```java
public class MissingClose {

   public static void main(String[] args) {
       var service = Executors.newSingleThreadExecutor();
       service.submit(() -> System.out.println("Never stops"));
   } 
}
```

This code runs but never terminates, because the ExecutorService is never shut down or closed.

**ExecutorService states**
| Scenario | Description | More tasks allowed | isShutdown() | isTerminated() |
|---|---|---|---|---|
| Active | Accepts tasks | Yes | false | false |
| shutdown() | Runs waiting tasks to completion, but doesn’t accept more | No | true | false while tasks running<br>true when tasks complete |
| close() | Calls shutdown() and then awaits termination of executing tasks | No | true | true |
| shutdownNow() | Stops executing tasks and cancels waiting tasks | No | true | false while tasks running<br>true when tasks complete |


### Scheduling Tasks

Often in Java, we need to schedule a task to happen at some future time. We might even need to schedule the task to happen repeatedly, at some
set interval. For example, imagine that we want to check the supply of food for zoo animals once an hour and fill it as needed.

<img width="882" height="350" alt="Captura de tela 2026-06-22 083355" src="https://github.com/user-attachments/assets/c015bfeb-88fa-4d85-b6d0-f69b0dc6b69a" />

ScheduledExecutorService, which is a subinterface of ExecutorService, can be used for just such a task.

Like ExecutorService, we obtain an instance of ScheduledExecutorService using a factory method in the Executors class, as shown in the following snippet:

```java
ScheduledExecutorService service = Executors.newSingleThreadScheduledExecutor();
```

Refer to Table for our summary of ScheduledExecutorService methods. Each of these methods returns a ScheduledFuture object.

**ScheduledExecutorService methods**
| Method name | Description |
|---|---|
| `schedule(Callable<V> callable, long delay, TimeUnit unit)` | Creates and executes Callable task after given delay |
| `schedule(Runnable command, long delay, TimeUnit unit)` | Creates and executes Runnable task after given delay |
| `scheduleAtFixedRate(Runnable command, long initialDelay, long period, TimeUnit unit)` | Creates and executes Runnable task after given initial delay, creating new task every period value that passes |
| `scheduleWithFixedDelay(Runnable command, long initialDelay, long delay, TimeUnit unit)` | Creates and executes Runnable task after given initial delay and subsequently with given delay between termination of one execution and commencement of next |

In practice, these methods are among the most convenient in the Concurrency API, as they perform relatively complex tasks with a single line of code. The delay and period parameters rely on the TimeUnit argument to determine the format of the value, such as seconds or milliseconds.

The first two schedule() methods in Table take a Callable or Runnable, respectively; perform the task after some delay; and return a ScheduledFuture instance. The ScheduledFuture interface is identical to the Future interface, except that it includes a getDelay() method that returns the remaining delay. The following uses the schedule() method with Callable and Runnable tasks:

```java

try (var service = Executors.newSingleThreadScheduledExecutor()) {

     Runnable task1 = () -> System.out.println("Hello Zoo");
     Callable<String> task2 = () -> "Monkey";
     ScheduledFuture<?> r1 = service.schedule(task1, 10, TimeUnit.SECONDS);
     ScheduledFuture<?> r2 = service.schedule(task2, 8, TimeUnit.MINUTES);
}

```

The first task is scheduled 10 seconds in the future, whereas the second task is scheduled 8 minutes in the future.

### Increasing Concurrency with Pools

All of our examples up until now have been with a single-thread executor, which, while interesting, weren’t particularly useful. After all, the name
of this chapter is “Concurrency,” and you can’t do a lot of that with a single-thread executor!

Luckily, the Executors class includes a variety of methods that act on a pool of threads. A thread pool is a group of pre-instantiated reusable
threads that are available to perform a set of arbitrary tasks. Table includes our two previous single-thread executor methods, along with the
new ones that you should know for the exam.

**Executors factory methods**
| Method name | Description |
|---|---|
| `ExecutorService newSingleThreadExecutor()` | Creates single-threaded executor that uses single worker platform thread operating off unbounded queue. Results are processed sequentially in the order in which they are submitted. |
| `ScheduledExecutorService newSingleThreadScheduledExecutor()` | Creates single-threaded executor for platform threads that can schedule commands to run after given delay or to execute periodically. |
| `ExecutorService newCachedThreadPool()` | Creates platform thread pool that creates new threads as needed but reuses previously constructed threads when they are available. |
| `ExecutorService newFixedThreadPool(int)` | Creates platform thread pool that reuses fixed number of threads operating off shared unbounded queue. |
| `ScheduledExecutorService newScheduledThreadPool(int)` | Creates platform thread pool that can schedule commands to run after given delay or execute periodically. |
| `ExecutorService newVirtualThreadPerTaskExecutor()` | Creates thread pool that creates a new virtual thread for each task. |

As shown in Table, these methods return the same instance types, ExecutorService and ScheduledExecutorService, that we used earlier in this chapter. In other words, all of our previous examples are compatible with these new pooled-thread executors!

The difference between a single-thread and a pooled-thread executor is what happens when a task is already running. While a single-thread
executor will wait for the thread to become available before running the next task, a pooled-thread executor can execute the next task
concurrently. If the pool runs out of available threads, the task will be queued by the thread executor and wait to be completed.

# Identifying Threading Problems

### Liveness

- Deadlock\
   Deadlock occurs when two or more threads are blocked forever, each waiting on the other.
- Starvation\
   Starvation occurs when a single thread is perpetually denied access to a shared resource or lock. The thread is still active, but it is unable to complete its work as a result of other threads constantly taking the resource that it is trying to access.
- Livelock\
   Livelock occurs when two or more threads are conceptually blocked forever, although they are each still active and trying to complete their task. Livelock is a special case of resource starvation in which two or more threads actively try to acquire a set of locks, are unable to do so, and restart part of the process.
   Livelock is often a result of two threads trying to resolve a deadlock.

### Race Conditions

A race condition is an undesirable result that occurs when two tasks that should be completed sequentially are completed at the same time. We encountered examples of race conditions earlier in the chapter when we introduced synchronization.

# Thread-Safe Code

In this part of the chapter, we show how to use a variety of techniques to protect data, including atomic classes, synchronized blocks, the Lock
framework, and cyclic barriers.

### Understanding Thread-Safety

Imagine that our zoo has a program to count sheep, preferably one that won’t put the zoo workers to sleep! Each zoo worker runs out to a field,
adds a new sheep to the flock, counts the total number of sheep, and runs back to us to report the results. The following shows this conceptually,
choosing a thread pool size so that all tasks can be run concurrently:

```java
1: import java.util.concurrent.*;
2: public class SheepManager {
3:    private int sheepCount = 0;
4:    private void incrementAndReport() {
5:         System.out.print((++sheepCount) + " ");
6:    }
7:    public static void main(String[] args) {
8:        try (var service = Executors.newFixedThreadPool(20)) {
9:              SheepManager manager = new SheepManager();
10:             for (int i = 0; i < 10; i++)
11:                  service.submit(() -> manager.incrementAndReport());
12:        } 
13:    } 
14:}
```

What does this program output? You might think it will output numbers from 1 to 10, in order, but that is far from guaranteed. It may output in a
different order. Worse yet, it may print some numbers twice and not print some numbers at all! The following are possible outputs of this program:

```text
1 2 3 4 5 6 7 8 9 10
1 9 8 7 3 6 6 2 4 5
1 8 7 3 2 6 5 4 2 9
```

### Atomic Classes

In our previous SheepManager application, the same values were sometimes printed twice, with the highest counter being 9 instead of 10.
As we saw, the increment operator ++ is not thread-safe because the operation is not atomic, carrying out two tasks, read and write, that can be
interrupted by other threads.

Atomic is the property of an operation to be carried out as a single unit of execution without any interference from another thread. A thread-safe
atomic version of the increment operator would perform the read and write of the variable as a single operation, not allowing any other threads
to access the variable during the operation. Figure shows the result of making the sheepCount variable atomic.

In this case, any thread trying to access the sheepCount variable while an atomic operation is in process will have to wait until the atomic operation
on the variable is complete. Conceptually, this is like setting a rule for our zoo workers that there can be only one employee in the field at a time,
although they may not each report their results in order.

Since accessing primitives and references is common in Java, the Concurrency API includes numerous useful classes in the java.util.concurrent.atomic package. 

**Atomic classes**
| Class name | Description |
|---|---|
| `AtomicBoolean` | A boolean value that may be updated atomically |
| `AtomicInteger` | An int value that may be updated atomically |
| `AtomicLong` | A long value that may be updated atomically |

**Common atomic methods**
| Method name | Description |
|---|---|
| `get()` | Retrieves current value |
| `set(type newValue)` | Sets given value, equivalent to assignment = operator |
| `getAndSet(type newValue)` | Atomically sets new value and returns old value |
| `incrementAndGet()` | For numeric classes, atomic pre-increment operation equivalent to ++value |
| `getAndIncrement()` | For numeric classes, atomic post-increment operation equivalent to value++ |
| `decrementAndGet()` | For numeric classes, atomic pre-decrement operation equivalent to --value |
| `getAndDecrement()` | For numeric classes, atomic post-decrement operation equivalent to value-- |

In the following example, assume we import the atomic package and then update our SheepManager class with an AtomicInteger:

```java
3: private AtomicInteger sheepCount = new AtomicInteger(0);
4: private void incrementAndReport() {
5:        System.out.print(sheepCount.incrementAndGet() + " ");
6: }
```

How does this implementation differ from our previous examples? When we run this modification, we get varying output, such as the following:

```text
2 3 1 4 5 6 7 8 9 10
1 4 3 2 5 6 7 8 9 10
1 4 3 5 6 2 7 8 10 9
```

### Access with synchronized Blocks

While atomic classes are great at protecting a single variable, they aren’t particularly useful if you need to execute a series of commands or call a
method. For example, we can’t use them to update two atomic variables at the same time. How do we improve the results so that each worker is able
to increment and report the results in order?

The most common technique is to use a monitor to synchronize access. A
monitor, also called a lock, is a structure that supports mutual exclusion,
which is the property that at most one thread is executing a particular
segment of code at a given time.

In Java, any Object can be used as a monitor, along with the
synchronized keyword, as shown in the following example:

```java
var manager = new SheepManager();
synchronized(manager) {
    // Work to be completed by one thread at a time
}
```

This example is referred to as a synchronized block. Each thread that arrives
will first check if any threads are already running the block. If the lock is
not available, the thread will transition to a BLOCKED state until it can
“acquire the lock.” If the lock is available (or the thread already holds the
lock), the single thread will enter the block, preventing all other threads
from entering. Once the thread finishes executing the block, it will release
the lock, allowing one of the waiting threads to proceed.

Let’s revisit our SheepManager example that used ++sheepCount and
see whether we can improve the results so that each worker increments
and outputs the counter in order. 

```java
1: import java.util.concurrent.*;
2: public class SheepManager {
3:    private int sheepCount = 0;
4:    private void incrementAndReport() {
5:       synchronized(this) {
6:           System.out.print((++sheepCount) + " ");
7:       }
8:    }
9:    public static void main(String[] args) {
10:       try (var service = Executors.newFixedThreadPool(20)) {
11:             var manager = new SheepManager();
12:             for (int i = 0; i < 10; i++)
13:                   service.submit(() -> manager.incrementAndReport());
14:        } 
15:     } 
16: }
```

When this code executes, it will consistently output the following:

```text
1 2 3 4 5 6 7 8 9 10
```

### Synchronizing Methods

In the previous example, we established our monitor using synchronized(this) around the body of the method. Java provides a more convenient syntax for doing so. We can add the synchronized modifier to any instance method to synchronize automatically on the object itself. For example, the following two method definitions are equivalent:

```java
void sing() {
    synchronized(this) {
         System.out.print("La la la!");
    } 
}
synchronized void sing() {
     System.out.print("La la la!");
}
```

The first uses a synchronized block, whereas the second uses the synchronized method modifier. Which you use is completely up to you.

We can also apply the synchronized modifier to static methods. What
object is used as the monitor when we synchronize on a static method?
The class object, of course! For example, the following two methods are
equivalent for static synchronization inside our SheepManager class:

```java
static void dance() {
    synchronized(SheepManager.class) {
         System.out.print("Time to dance!");
     } 
}
static synchronized void dance() {
     System.out.print("Time to dance!");
}
```

As before, the first uses a synchronized block, with the second example
using the synchronized modifier. You can use static synchronization
if you need to order thread access across all instances rather than a single
instance.

### Lock Framework

A synchronized block supports only a limited set of functionality. For
example, what if we want to check whether a lock is available and, if it is
not, perform some other task? Furthermore, if the lock is never available
and we synchronize on it, we might wait forever.

- **Applying a ReentrantLock**

The Lock interface is pretty easy to use. When you need to protect a piece
of code from multithreaded processing, create an instance of Lock that all
threads have access to. Each thread then calls lock() before it enters the
protected code and calls unlock() before it exits the protected code.

For contrast, the following shows two implementations, one with a
synchronized block and one with a Lock instance. While longer, the
Lock solution has a number of features not available to the
synchronized block.

```java
// Implementation #1 with a synchronized block
var object = new Object();
synchronized(object) {
    // Protected code
} 

// Implementation #2 with a Lock
var myLock = new ReentrantLock();
try {
     myLock.lock();
         // Protected code
} finally {
     myLock.unlock();
}
```

These two implementations are conceptually equivalent. The
ReentrantLock class is a simple monitor that implements the Lock
interface and supports mutual exclusion. In other words, at most one
thread is allowed to hold a lock at any given time.

The ReentrantLock class ensures that once a thread has called lock()
and obtained the lock, all other threads that call lock() will wait until the
first thread calls unlock(). Which thread gets the lock next depends on
the parameters used to create the Lock object.

If you need to control the order threads run, you can use the
ReentrantLock constructor that takes a single boolean “fairness”
parameter. In practice, you should enable fairness only when ordering is
absolutely required, as it could lead to a significant slowdown.

Besides always making sure to release a lock, you also need to be sure
that you only release a lock that you have. If you attempt to release a lock
that you do not have, you will get an exception at runtime.

```java
var lock = new ReentrantLock();
lock.unlock(); // IllegalMonitorStateException
```

The Lock interface includes four methods you should know for the exam, as listed in Table.

**Lock methods**
| Method name | Description |
|---|---|
| `void lock()` | Requests lock and blocks until lock is acquired. |
| `void unlock()` | Releases lock. |
| `boolean tryLock()` | Requests lock and returns immediately. Returns boolean indicating whether lock was successfully acquired. |
| `boolean tryLock(long timeout, TimeUnit unit)` | Requests lock and blocks for specified time or until lock is acquired. Returns boolean indicating whether lock was successfully acquired. |

- **Attempting to Acquire a Lock**

While the ReentrantLock class allows you to wait for a lock, it so far
suffers from the same problem as a synchronized block. A thread could
end up waiting forever to obtain a lock. Luckily, Table 13.11 includes two
additional methods that make the Lock interface a lot safer to use than a
synchronized block.

For convenience, we use the following printHello() method for the
code in this section:

```java
static void printHello(Lock myLock) {
   try {
      myLock.lock();
      System.out.println("Hello");
   } finally {
       myLock.unlock();
   } 
}
```

The tryLock() method will attempt to acquire a lock and immediately
return a boolean result indicating whether the lock was obtained. Unlike
the lock() method, it does not wait if another thread already holds the
lock. It returns immediately, regardless of whether a lock is available.

The following is a sample implementation using the tryLock() method:

```java

var myLock = new ReentrantLock();
Thread.ofPlatform().start(() -> printHello(myLock));

if (myLock.tryLock()) {
    try {
         System.out.println("Lock obtained, entering protected code");
    } finally {
         myLock.unlock();
    }
} else {
    System.out.println("Unable to acquire lock, doing something else");
}
```

When you run this code, it could produce either the if or else message,
depending on the order of execution. It will always print Hello, though,
as the call to lock() in printHello() will wait indefinitely for the lock
to become available. A fun exercise is to insert some Thread.sleep()
delays into this snippet to encourage a particular message to be displayed.

The Lock interface includes an overloaded version of
tryLock(long,TimeUnit) that acts like a hybrid of lock() and
tryLock(). Like the other two methods, if a lock is available, it will
immediately return with it. If a lock is unavailable, though, it will wait up
to the specified time limit for the lock.

- **Acquiring the Same Lock Twice**

The ReentrantLock class maintains a counter of the number of times a
lock has been successfully granted to a thread. To release the lock for
other threads to use, unlock() must be called the same number of times
the lock was granted. The following code snippet contains an error. Can
you spot it?

```java
var myLock = new ReentrantLock();

if (myLock.tryLock()) {

   try {
      myLock.lock();
      System.out.println("Lock obtained, entering protected code");
    } finally {
          myLock.unlock();
    } 
}
```

The thread obtains the lock twice but releases it only once. You can verify
this by spawning a new thread after this code runs that attempts to obtain
a lock. The following prints false:

```java
Thread.ofPlatform().start(() -> System.out.print(myLock.tryLock()));
```

It is critical that you release a lock the same number of times it is acquired! For
calls with tryLock(), you need to call unlock() only if the method
returned true.

### Orchestrating Tasks with a CyclicBarrier

We started the thread-safety topic by discussing protecting individual
variables and then moved on to blocks of code and locks. We complete
our discussion of thread-safety by showing how to orchestrate complex
tasks with many steps.

Our zoo workers are back, and this time they are cleaning pens. Imagine a
lion pen that needs to be emptied, cleaned, and then refilled with the lions.
To complete the task, we have assigned four zoo workers. Obviously, we
don’t want to start cleaning the cage while a lion is roaming in it, lest we
end up losing a zoo worker! Furthermore, we don’t want to let the lions
back into the pen while it is still being cleaned.

We could have all of the work completed by a single worker, but this
would be slow and ignore the fact that we have three zoo workers
standing by to help. A better solution would be to have all four zoo
employees work concurrently, pausing between the end of one set of tasks
and the start of the next.

To coordinate these tasks, we can use the CyclicBarrier class:

```java
import java.util.concurrent.*;

public class LionPenManager {

   private void removeLions() {
      System.out.println("Removing lions"); 
   }
   private void cleanPen() {
       System.out.println("Cleaning the pen"); 
   }
   private void addLions() {
       System.out.println("Adding lions"); 
   }
   public void performTask() {
       removeLions();
       cleanPen();
       addLions();
    }

    public static void main(String[] args) {
        try (var service = Executors.newFixedThreadPool(4)) {
             var manager = new LionPenManager();
             for (int i = 0; i < 4; i++)
                  service.submit(() -> manager.performTask());
          } 
      } 
}
```

The following is sample output based on this implementation:

```text
Removing lions
Removing lions
Cleaning the pen
Adding lions
Removing lions
Cleaning the pen
Adding lions
Removing lions
Cleaning the pen
Adding lions
Cleaning the pen
Adding lions
```

Although the results are ordered within a single thread, the output is
entirely random among multiple workers. We see that some lions are still
being removed while the cage is being cleaned, and other lions are added
before the cleaning process is finished. Let’s hope none of the zoo
workers get eaten!

We can improve these results by using the CyclicBarrier class. The
CyclicBarrier class takes in its constructors a limit value, indicating
the number of threads to wait for. As each thread finishes, it calls the
await() method on the cyclic barrier. Once the specified number of
threads have each called await(), the barrier is released, and all threads
can continue.

```java
import java.util.concurrent.*;

public class LionPenManager {

   private void removeLions() {
      System.out.println("Removing lions"); }
      private void cleanPen() {
          System.out.println("Cleaning the pen"); 
      }
      private void addLions() {
          System.out.println("Adding lions"); 
      }
      public void performTask(CyclicBarrier c1, CyclicBarrier c2) {
          try {
              removeLions();
              c1.await();
              cleanPen();
              c2.await();
              addLions();
          } catch (InterruptedException | BrokenBarrierException e) {
               // Handle checked exceptions here
          }
       }
       public static void main(String[] args) {
            try (var service = Executors.newFixedThreadPool(4)) {
                var manager = new LionPenManager();
                var c1 = new CyclicBarrier(4);
                var c2 = new CyclicBarrier(4, () -> System.out.println("*** Pen Cleaned!"));
                for (int i = 0; i < 4; i++)
                    service.submit(() -> manager.performTask(c1, c2));
             } 
        } 
}
```

The following is sample output based on this revised implementation of
our LionPenManager class:

```text
Removing lions
Removing lions
Removing lions
Removing lions
Cleaning the pen
Cleaning the pen
Cleaning the pen
Cleaning the pen
*** Pen Cleaned!
Adding lions
Adding lions
Adding lions
Adding lions
```

As you can see, all of the results are now organized. Removing the lions
happens in one step, as does cleaning the pen and adding the lions back
in. In this example, we used two different constructors for our
CyclicBarrier objects, the latter of which executes a Runnable
instance upon completion.


# Concurrent Collections

Besides managing threads, the Concurrency API includes interfaces and
classes that help you coordinate access to collections shared by multiple
tasks. 

### Memory Consistency Errors

The purpose of the concurrent collection classes is to solve common
memory consistency errors. A memory consistency error occurs when two
threads have inconsistent views of what should be the same data.
Conceptually, we want writes on one thread to be available to another
thread if it accesses the concurrent collection after the write has occurred.

When two threads try to modify the same nonconcurrent collection, the
JVM may throw a ConcurrentModificationException at runtime. In
fact, it can happen with a single thread. Take a look at the following code
snippet:

```java
11: var foodData = new HashMap<String, Integer>();
12: foodData.put("penguin", 1);
13: foodData.put("flamingo", 2);
14: for (String key : foodData.keySet())
15:     foodData.remove(key);
```

This snippet will throw a ConcurrentModificationException during
the second iteration of the loop, since the iterator on keySet() is not
properly updated after the first element is removed. Changing the first line
to use a ConcurrentHashMap will prevent the code from throwing an
exception at runtime.

```java
11: var foodData = new ConcurrentHashMap<String, Integer>();
```

Although we don’t usually modify a loop variable, this example
highlights the fact that the ConcurrentHashMap is ordering read/write
access such that all access to the class is consistent. In this code snippet,
the iterator created by keySet() is updated as soon as an object is
removed from the Map.

The concurrent classes were created to help avoid common issues in
which multiple threads are adding and removing objects from the same
collections. At any given instance, all threads should have the same
consistent view of the structure of the collection.

### Concurrent Classes

You should use a concurrent collection class any time you have multiple
threads modify a collection outside a synchronized block or method,
even if you don’t expect a concurrency problem. Without the concurrent
collections, multiple threads accessing a collection could result in an
exception being thrown or, worse, corrupt data!

**Concurrent collection classes**
| Class name | Java Collections interfaces | Sorted? | Blocking? |
|---|---|---|---|
| `ConcurrentHashMap` | Map<br>ConcurrentMap | No | No |
| `ConcurrentLinkedQueue` | Queue | No | No |
| `ConcurrentSkipListMap` | Map<br>SequencedMap<br>SortedMap<br>NavigableMap<br>ConcurrentMap<br>ConcurrentNavigableMap | Yes | No |
| `ConcurrentSkipListSet` | Set<br>SequencedSet<br>SortedSet<br>NavigableSet | Yes | No |
| `CopyOnWriteArrayList` | List<br>SequencedCollection | No | No |
| `CopyOnWriteArraySet` | Set | No | No |
| `LinkedBlockingQueue` | Queue<br>BlockingQueue | No | Yes |

Most of the classes in Table are just concurrent versions of their
nonconcurrent counterpart classes, such as ConcurrentHashMap vs.
HashMap, or ConcurrentLinkedQueue vs. LinkedList. For the exam,
you don’t need to know any class-specific concurrent methods. You just
need to know the inherited methods, such as get() and set() for List
instances.

The Skip classes might sound strange, but they are just “sorted” versions
of the associated concurrent collections. When you see a class with Skip
in the name, just think “sorted concurrent” collections, and the rest should
follow naturally.

The CopyOnWrite classes behave a little differently than the other
concurrent data structures you have seen. These classes create a copy of
the collection any time a reference is added, removed, or changed in the
collection and then update the original collection reference to point to the
copy. These classes are commonly used to ensure an iterator doesn’t see
modifications to the collection.

Let’s take a look at how this works with an example:

```java
List<Integer> favNumbers = new CopyOnWriteArrayList<>(List.of(4, 3, 42));

for (var n : favNumbers) {
    System.out.print(n + " "); // 4 3 42
    favNumbers.add(n + 1);
} 
System.out.println();
System.out.println("Size: " + favNumbers.size()); // Size: 6
```

Despite adding elements, the iterator is not modified, and the loop
executes exactly three times. Alternatively, if we had used a regular
ArrayList object, a ConcurrentModificationException would have
been thrown at runtime. The CopyOnWrite classes can use a lot of
memory, since a new collection structure is created any time the
collection is modified. Therefore, they are commonly used in
multithreaded environment situations where reads are far more common
than writes.

Finally, Table includes LinkedBlockingQueue, which implements
the concurrent BlockingQueue interface. This class is just like a regular
Queue, except that it includes overloaded versions of offer() and
poll() that take a timeout. These methods wait (or block) up to a specific
amount of time to complete an operation.

### Obtaining Synchronized Collections

Besides the concurrent collection classes that we have covered, the
Concurrency API also includes methods for obtaining synchronized
versions of existing nonconcurrent collection objects. These synchronized
methods are defined in the Collections class. They operate on the
inputted collection and return a reference that is the same type as the
underlying collection. We list these static methods in Table.

**Synchronized Collections methods**
| Method name |
|---|
| `synchronizedCollection(Collection<T> c)` |
| `synchronizedList(List<T> list)` |
| `synchronizedMap(Map<K,V> m)` |
| `synchronizedNavigableMap(NavigableMap<K,V> m)` |
| `synchronizedNavigableSet(NavigableSet<T> s)` |
| `synchronizedSet(Set<T> s)` |
| `synchronizedSortedMap(SortedMap<K,V> m)` |
| `synchronizedSortedSet(SortedSet<T> s)` |

# Parallel Streams

We conclude this chapter by combining what you learned in Chapter,
“Streams,” with the concepts you learned about in this chapter. One of the
most powerful features of the Stream API is built-in concurrency support.

Up until now, all of the streams you have worked with have been serial
streams. A serial stream is a stream in which the results are ordered, with
only one entry being processed at a time.

A parallel stream is capable of processing results concurrently, using
multiple threads. For example, you can use a parallel stream and the
map() operation to operate concurrently on the elements in the stream,
vastly improving performance over processing a single element at a time.

Using a parallel stream can change not only the performance of your
application but also the expected results. As you shall see, some
operations also require special handling to be able to be processed in a
parallel manner.

### Creating Parallel Streams

The Stream API was designed to make creating parallel streams quite
easy. For the exam, you should be familiar with two ways of creating a
parallel stream.

```java
Collection<Integer> collection = List.of(1, 2);
Stream<Integer> p1 = collection.stream().parallel();
Stream<Integer> p2 = collection.parallelStream();
```

The first way to create a parallel stream is from an existing stream. Isn’t
this cool? Any stream can be made parallel! The second way to create a
parallel stream is from a Java Collection class. We use both of these
methods throughout this section.

### Performing a Parallel Decomposition

A parallel decomposition is the process of taking a task, breaking it into
smaller pieces that can be performed concurrently, and then reassembling
the results. The more concurrent a decomposition, the greater the
performance improvement of using parallel streams.

Let’s try it out. First, let’s define a reusable function that “does work” just
by waiting for five seconds.

```java
private static int doWork(int input) {

    try {
        Thread.sleep(5000);
     } catch (InterruptedException e) {}

      return input;
}
```

We can pretend that in a real application, this work might involve calling
a database or reading a file. Now let’s use this method with a serial
stream.

```java
10: long start = System.currentTimeMillis();
11: List.of(1, 2, 3, 4, 5)
12: .stream()
13: .map(w -> doWork(w))
14: .forEach(s -> System.out.print(s + " "));
15:
16: System.out.println();
17: var timeTaken = (System.currentTimeMillis() - start)/1000;
18: System.out.println("Time: " + timeTaken + "
seconds");
```

What do you think this code will output when executed as part of a
main() method? Let’s take a look:

```text
1 2 3 4 5
Time: 25 seconds
```

As you might expect, the results are ordered and predictable because we
are using a serial stream. It also took around 25 seconds to process all five
results, one at a time. What happens if we replace line 12 with one that
uses a parallelStream()? The following is some sample output:

```text
3 2 1 5 4
Time: 5 seconds
```

As you can see, the results are no longer ordered or predictable. The
map() and forEach() operations on a parallel stream are equivalent to
submitting multiple Runnable lambda expressions to a pooled thread
executor and then waiting for the results.

What about the time required? In this case, our system had enough CPUs
for all of the tasks to be run concurrently. If you ran this same code on a
computer with fewer processors, it might output 10 seconds, 15 seconds,
or some other value. The key is that we’ve written our code to take
advantage of parallel processing when available, so our job is done.

### Processing Parallel Reductions

Besides potentially improving performance and modifying the order of
operations, using parallel streams can impact how you write your
application. A parallel reduction is a reduction operation applied to a
parallel stream. The results for parallel reductions can differ from what
you expect when working with serial streams.

### Performing Order-Based Tasks

Since order is not guaranteed with parallel streams, methods such as
findAny() on parallel streams may result in unexpected behavior.
Consider the following example:

```java
System.out.print(List.of(1, 2, 3, 4, 5, 6)
.parallelStream()
.findAny()
.get());
```

The JVM allocates a number of threads and returns the value of the first
one to return a result, which could be 4, 2, and so on. While neither the
serial nor the parallel stream is guaranteed to return the first value, the
serial stream often does. With a parallel stream, the results are likely to be
more random.

What about operations that consider order, such as findFirst(),
limit(), and skip()? Order is still preserved, but performance may
suffer on a parallel stream as a result of a parallel processing task being
forced to coordinate all of its threads in a synchronized-like fashion.

On the plus side, the results of ordered operations on a parallel stream will
be consistent with a serial stream. For example, calling
skip(5).limit(2).findFirst() will return the same result on
ordered serial and parallel streams.

### Combining Results with reduce()

As you learned in Chapter 10, the stream operation reduce() combines a
stream into a single object. Recall that the first parameter to the reduce()
method is called the identity, the second parameter is called the
accumulator, and the third parameter is called the combiner. The following
is the signature for the method:

```java
<U> U reduce(U identity,
BiFunction<U,? super T,U> accumulator,
BinaryOperator<U> combiner)
```

We can concatenate a list of char values using the reduce() method, as
shown in the following example:

```java
System.out.println(List.of('w', 'o', 'l', 'f')
.parallelStream()
.reduce("", (s1, c) -> s1 + c, (s2, s3) -> s2 + s3)); // wolf
```

On parallel streams, the reduce() method works by applying the
reduction to pairs of elements within the stream to create intermediate
values and then combining those intermediate values to produce a final
result. Put another way, in a serial stream, wolf is built one character at a
time. In a parallel stream, the intermediate values wo and lf are created
and then combined.

With parallel streams, we now have to be concerned about order. What if
the elements of a string are combined in the wrong order to produce wlfo
or flwo? The Stream API prevents this problem while still allowing
streams to be processed in parallel, as long as you follow one simple rule:
make sure that the accumulator and combiner produce the same result
regardless of the order they are called in.

While the requirements for the input arguments to the reduce() method
hold true for both serial and parallel streams, you may not have noticed
any problems in serial streams because the result was always ordered.
With parallel streams, though, order is no longer guaranteed, and any
argument that violates these rules is much more likely to produce side
effects or unpredictable results.

Let’s take a look at an example using a problematic accumulator. In
particular, order matters when subtracting numbers; therefore, the
following code can output different values depending on whether you use
a serial or parallel stream. We can omit a combiner parameter in these
examples, as the accumulator can be used when the intermediate data
types are the same.

```java
System.out.println(List.of(1, 2, 3, 4, 5, 6)
.parallelStream()
.reduce(0, (a, b) -> (a - b))); // PROBLEMATIC ACCUMULATOR
```

It may output -21, 3, or some other value.
You can see other problems if we use an identity parameter that is not
truly an identity value. For example, what do you expect the following
code to output?

```java
System.out.println(List.of("w","o","l","f")
.parallelStream()
.reduce("X", String::concat)); // XwXoXlXf
```

On a serial stream, it prints Xwolf, but on a parallel stream, the result is
XwXoXlXf. As part of the parallel process, the identity is applied to
multiple elements in the stream, resulting in very unexpected data.




### Combining Results with collect()

Like reduce(), the Stream API includes a three-argument version of
collect() that takes accumulator and combiner operators along with a
supplier operator instead of an identity.

```java
<R> R collect(Supplier<R> supplier, BiConsumer<R, ? super T> accumulator, BiConsumer<R, R> combiner)
```

Also, like reduce(), the accumulator and combiner operations must be
able to process results in any order. In this manner, the three-argument
version of collect() can be performed as a parallel reduction, as shown
in the following example:

```java
Stream<String> stream = Stream.of("w", "o", "l", "f").parallel();
SortedSet<String> set = stream.collect(ConcurrentSkipListSet::new, Set::add, Set::addAll);
System.out.println(set); // [f, l, o, w]
```

Recall that elements in a ConcurrentSkipListSet are sorted according
to their natural ordering. You should use a concurrent collection to
combine the results, ensuring that the results of concurrent threads do not
cause a ConcurrentModificationException.

Performing parallel reductions with a collector requires additional
considerations. For example, if the collection into which you are inserting
is an ordered data set, such as a List, the elements in the resulting
collection must be in the same order, regardless of whether you use a
serial or parallel stream. This may reduce performance, though, as some
operations cannot be completed in parallel.

### Performing a Parallel Reduction on a Collector

While we covered the Collector interface in Chapter 10, we didn’t go
into detail about its properties. Every Collector instance defines a
characteristics() method that returns a set of
Collector.Characteristics attributes. When using a Collector to
perform a parallel reduction, a number of properties must hold true.
Otherwise, the collect() operation will execute in a single-threaded
fashion.

- **Requirements for Parallel Reduction with collect()**

   - The stream is parallel.
   - The parameter of the collect() operation has the Characteristics.CONCURRENT characteristic.
   - Either the stream is unordered or the collector has the characteristic Characteristics.UNORDERED.

For example, while Collectors.toSet() does have the UNORDERED
characteristic, it does not have the CONCURRENT characteristic. Therefore,
the following is not a parallel reduction even with a parallel stream:

```java
parallelStream.collect(Collectors.toSet()); // Not a parallel reduction
```

The Collectors class includes two sets of static methods for
retrieving collectors, toConcurrentMap() and
groupingByConcurrent(), both of which are UNORDERED and
CONCURRENT. These methods produce Collector instances capable of
performing parallel reductions efficiently. Like their nonconcurrent
counterparts, there are overloaded versions that take additional arguments.

Here is a rewrite of an example from Chapter 10 to use a parallel stream and parallel reduction:

```java
Stream<String> ohMy = Stream.of("lions", "tigers", "bears").parallel();
ConcurrentMap<Integer, String> map = ohMy.collect(Collectors
.toConcurrentMap(String::length, k -> k,(s1, s2) -> s1 + "," + s2));
System.out.println(map); // {5=lions,bears, 6=tigers}
System.out.println(map.getClass()); //java.util.concurrent.ConcurrentHashMap
```

We use a ConcurrentMap reference, although the actual class returned is
likely ConcurrentHashMap. The particular class is not guaranteed; it will
just be a class that implements the interface ConcurrentMap.

Finally, we can rewrite our groupingBy() example from Chapter 10 to
use a parallel stream and parallel reduction.

```java
var ohMy = Stream.of("lions", "tigers","bears").parallel();
ConcurrentMap<Integer, List<String>> map = ohMy.collect(
Collectors.groupingByConcurrent(String::length));
System.out.println(map); // {5=[lions,bears], 6=[tigers]}
```

---

Practice Set 1: 02, 06, 10, 37, 58

Practice Set 2: 33




