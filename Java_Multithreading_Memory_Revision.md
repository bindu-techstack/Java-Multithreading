# Java Multithreading & Memory Basics -- Revision Notes

## 1. Stack vs Heap

### Stack

-   Stores local variables and references.
-   Each thread has its own stack.
-   Stores addresses (references), not objects.

### Heap

-   Stores actual objects.
-   Shared among all threads.
-   Objects live here until garbage collected.

------------------------------------------------------------------------

## 2. References and Objects

``` java
Student s1 = new Student();
Student s2 = s1;
```

-   One object in heap.
-   Two references pointing to same object.
-   Changing object via one reference affects the other.

``` java
s2 = new Student();
```

-   Now two different objects.
-   s1 and s2 point to different heap objects.

------------------------------------------------------------------------

## 3. Garbage Collection

An object becomes eligible for Garbage Collection when:

-   No references point to it.

Example:

``` java
s1 = null;
s2 = null;
```

Now object has 0 references → eligible for GC.

Important: GC does NOT immediately destroy object. It removes it later
automatically.

------------------------------------------------------------------------

# Multithreading Basics

## 4. What is a Thread?

A thread is a single path of execution in a program.

Java automatically creates: - Main Thread

------------------------------------------------------------------------

## 5. Creating a Thread (Extending Thread)

``` java
class MyThread extends Thread {
    public void run() {
        System.out.println("Thread running");
    }
}
```

Start thread:

``` java
MyThread t1 = new MyThread();
t1.start();
```

Important: - start() → creates new thread + calls run() - run() → normal
method call (no new thread)

------------------------------------------------------------------------

## 6. start() vs run()

t1.run(); - Runs in main thread. - No multithreading.

t1.start(); - Creates new thread. - JVM calls run().

------------------------------------------------------------------------

## 7. Thread Life Cycle (Simple Version)

1.  NEW -- Thread object created.
2.  RUNNABLE -- start() called, waiting for CPU.
3.  RUNNING -- executing run().
4.  TERMINATED -- run() finished.

Important: Thread can be started only once. Calling start() twice →
IllegalThreadStateException.

------------------------------------------------------------------------

## 8. sleep()

``` java
Thread.sleep(2000);
```

-   Pauses CURRENT thread only.
-   Does not pause whole program.

------------------------------------------------------------------------

## 9. join()

``` java
t1.join();
```

-   Makes current thread wait until t1 finishes.
-   Used to control execution order.

Without join(): Output order is not guaranteed.

With join(): Order becomes controlled.

------------------------------------------------------------------------

## 10. Important Rules

-   Always override public void run().
-   Never call run() directly for multithreading.
-   Use start() to create new thread.
-   Thread object can be started only once.
-   Order is NOT guaranteed in multithreading unless controlled.

------------------------------------------------------------------------

# Daily Revision Checklist

Before coding, ask yourself:

□ What is stack and heap? □ What is a reference? □ When is an object
eligible for GC? □ Difference between start() and run()? □ What does
sleep() do? □ What does join() do? □ Why is thread order not guaranteed?

------------------------------------------------------------------------

Keep revising this daily before starting new topics.
