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
