**Java Concurrency cookbook notes** - [Reference](https://www.safaribooksonline.com/library/view/java-9-concurrency/9781787124417/679981de-5616-4599-9965-85e5113cca1d.xhtml)

# Threads
## States
* NEW
* RUNNABLE
* BLOCKED
* WAITING
* TIMED_WAITING
* TERMINATED

Two ways to implement
* Extend Thread
* Implement Runnable

## Daemon Thread 

A daemon thread is a thread that does not prevent the JVM from exiting when the program finishes but the thread is still running

When a new thread is created it inherits the daemon status of its parent.
Normal thread and daemon threads differ in what happens when they exit. When the JVM halts any remaining daemon threads are abandoned:

finally blocks are not executed,
stacks are not unwound - the JVM just exits.

* When all of the non-daemon threads complete, daemon threads terminates automatically.
* Daemon threads are service providers for user threads running in the same process.
* The JVM does not care about daemon threads to complete when in Running state, not even finally block also let execute. JVM do give preference to non-daemon threads that is created by us.
* Daemon threads acts as services in Windows.
* The JVM stops the daemon threads when all user threads (in contrast to the daemon threads) are terminated. Hence daemon threads can be used to implement, for example, a monitoring functionality as the thread is stopped by the JVM as soon as all user threads have stopped.

They usually have an infinite loop that waits for the service request or performs the tasks of a thread. A typical example of these kinds of threads is the Java garbage collector.

## Interrupt
thread has to explicitly check isInterrupted and take care of interruption logic
Either use catch(InterruptedException) or use isInterrupted() method to handle the interruption.

## Join
Main thread can wait for other threads to finish using this

```java
thread1.join();
thread2.join();
```
## Sleep

TimeUnit.SECONDS.sleep() - allows selection of different time units and provide time to sleep

```java
       try { 
              TimeUnit.SECONDS.sleep(1); 
            } catch (InterruptedException e) { 
              System.out.printf("The FileClock has been interrupted"); 
            } 
```
calling interrupt() on this thread will wake it immediately

## Handling exception with UncaughtExceptionHandler 
* Checked Exception
When checked exceptions are thrown, that must be handled inside run method, as run method **doesnt allow throws**

* Un-Checked Exception
We can handle the Un-Checked exceptions using this approach.

```java
 public class ExceptionHandler implements UncaughtExceptionHandler { 
          @Override 
          public void uncaughtException(Thread t, Throwable e) { 
            System.out.printf("An exception has been captured\n"); 
            System.out.printf("Thread: %s\n",t.getId()); 
            System.out.printf("Exception: %s: %s\n",
                              e.getClass().getName(),e.getMessage()); 
            System.out.printf("Stack Trace: \n"); 
            e.printStackTrace(System.out); 
            System.out.printf("Thread status: %s\n",t.getState()); 
          } 
        }

  public class Task implements Runnable { 
          @Override 
          public void run() { 
            int numero=Integer.parseInt("TTT"); 
          } 
        }

  public class Main { 
          public static void main(String[] args) {
            Task task=new Task(); 
            Thread thread=new Thread(task); 
            thread.setUncaughtExceptionHandler(new ExceptionHandler()); 
            thread.start(); 
          } 
        }
```

## TheadLocal variables
variables local to given thread

If you have a single Runnable object and give it to N threads, then all would be updating the shared state, this causes problem.

```java
public class UnsafeTask implements Runnable{ 
          private Date startDate;
@Override 
        public void run() { 
          startDate=new Date(); 
          System.out.printf("Starting Thread: %s : %s\n",
                            Thread.currentThread().getId(),startDate); 
          try { 
            TimeUnit.SECONDS.sleep( (int)Math.rint(Math.random()*10)); 
          } catch (InterruptedException e) { 
            e.printStackTrace(); 
          } 
          System.out.printf("Thread Finished: %s : %s\n",
                            Thread.currentThread().getId(),startDate); 
        }

 public class Main { 
          public static void main(String[] args) { 
            UnsafeTask task=new UnsafeTask(); 
            for (int i=0; i<10; i++){ 
              Thread thread=new Thread(task); 
              thread.start(); 
              try { 
                TimeUnit.SECONDS.sleep(2); 
              } catch (InterruptedException e) { 
                e.printStackTrace(); 
              } 
            } 
          } 
        }
```

One should use ThreadLocal variable instead.

Example below.
```java
 public class SafeTask implements Runnable {
 private static ThreadLocal<Date> startDate=new
                                                ThreadLocal<Date>(){ 
          protected Date initialValue(){ 
            return new Date(); 
          } 
        };
@Override 
        public void run() { 
          System.out.printf("Starting Thread: %s : %s\n",
                       Thread.currentThread().getId(),startDate.get()); 
          try { 
            TimeUnit.SECONDS.sleep((int)Math.rint(Math.random()*10)); 
          } catch (InterruptedException e) { 
            e.printStackTrace(); 
          } 
          System.out.printf("Thread Finished: %s : %s\n",
                       Thread.currentThread().getId(),startDate.get()); 
        }


```

another common example

```java

public class Foo
{
    // SimpleDateFormat is not thread-safe, so give one to each thread
    private static final ThreadLocal<SimpleDateFormat> formatter = new ThreadLocal<SimpleDateFormat>(){
        @Override
        protected SimpleDateFormat initialValue()
        {
            return new SimpleDateFormat("yyyyMMdd HHmm");
        }
    };

    public String formatIt(Date date)
    {
        return formatter.get().format(date);
    }
}

```

You need to be very careful about cleaning up any ThreadLocals you get() or set() by using the ThreadLocal's remove() method

##Reentrancy of threads
Reentrancy means that locks are acquired on a per-thread rather than per-invocation basis.

Reentrancy is implemented by associating with each lock an acquisition count and an owning thread. When the count is zero, the lock is considered unheld. When a thread acquires a previously unheld lock, the JVM records the owner and sets the acquisition count to one. If that same thread acquires the lock again, the count is incremented, and when the owning thread exits the synchronized block, the count is decremented. When the count reaches zero, the lock is released.

This differs from the default locking behavior for pthreads (POSIX threads) mutexes, which are granted on a per-invocation basis.

##Locking of threads
Acquiring the lock associated with an object does not prevent other threads from accessing that object—the only thing that acquiring a lock prevents any other thread from doing is acquiring that same lock.

A common locking convention is to encapsulate all mutable state within an object and to protect it from concurrent access by synchronizing any code path that accesses mutable state using the object's intrinsic lock. This pattern is used by many thread-safe classes, such as Vector and other synchronized collection classes. In such cases, all the variables in an object's state are guarded by the object's intrinsic lock.

