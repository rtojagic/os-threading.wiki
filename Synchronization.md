# Synchronization

## *volatile* Modifier

The **volatile** keyword is used on member variables to force individual threads to <u>reread</u> the variable's value from shared memory every time the variable is accessed. This way thread's private memory is now kept in sync with the *shared* memory, in fact, **volatile** forbids Java VM to keep private copies (to cache the variable) of the variable and instead enforces the direct work with the shared copy.

This resolves the memory consistency issues for <u>prime atomic</u> operations.

This is explored in more detail in the example, where we create two thread classes: one that represents the Santa and the other that represents a kid waiting for a present. 

*Examples can be found in the repository.*

## Intrinsic Locks and Synchronization

Every object has an intrinsic lock associated with it. By convention, a thread that needs exclusive and consistent access to an object's fields has to *acquire* the object's intrinsic lock before accessing them, and then *release* the intrinsic lock when it's done with them. A thread is said to *own* the intrinsic lock between the time it has acquired the lock and released the lock. As long as a thread owns an intrinsic lock, no other thread can acquire the same lock. The other thread will block when it attempts to acquire the lock.

## *synchronized* Keyword

The **synchronized** keyword allows for creation of complex atomic operations. Threads that call *methods with synchronized modifier* will acquire the intrinsic lock of an object and thus make it unaccessible to other threads until method has finished. 

```Java
public synchronized void criticalSection() {
    // ...
}
```

##### Efficiency issues

Using synchronized in this way is not efficient. For example, consider a class with two different synchronized methods called *cs1* and *cs2* that both operate on data that is independent of the other. Now, let's say that *t1* and *t2* are threads  that call the corresponding critical sections, and that both *c1* and *c2* take a while to finish. Here's what happens:

1. t1 calls c1 and acquires a lock on the object.
2. t2 tries to call c2 but object is locked, so it has to wait.
3. c1 finishes after a while, and t1 releases the lock.
4. t2 may now acquire a lock, and t1 will wait until c2 finishes.

With this approach, and both operations taking long time to complete, we lose benefits of concurrent programming.

Check the *example1* under synchronized examples.

##### Overcoming efficiency issues

With the proper use of **synchronized** keyword and some additions we may overcome this issue and have the full benefits of concurrent programming again.

Let's observe this on an example. Say that we have a class **Counter** that keeps increasing some values and has two methods that increase two different counters. Those counters are independent of each other, which means that we can increase them concurrently without affecting the correctness of the program.

We have two threads that both access the Counter class, each increasing it's own counter, by calling corresponding method on Counter class object. If both counter increasing methods had *synchronized* modifier we would be losing the benefits of concurrency, because of the before-mentioned intrinsic lock system. 

Now, to overcome this problem, we can create *two new objects* that would serve purpose of synchronizing operations. In Java, we can have a construct called "synchronized block".

```Java
Object lock = new Object();

public void addCounter() {
    // Intrinsic lock acquired on helper object,
    // and not on main one.
    synchronized (lock) {
        // Everything here is done
        // as atomic operation.
    }
}
```

This way, we can have multiple methods and helper objects, each responsible for it's own critical section, considering that the critical sections are independent.

In the given *example2* we observe the time taken to complete the operations implemented in both ways. We can see that the use of synchronized blocks may speed up program up to 10 times.

![image-20200110193623592](/home/rastko/.config/Typora/typora-user-images/image-20200110193623592.png)

Check the *example2* under synchronized examples.