# Introduction

#### What is a thread?

When a modern operating system wants to start running a program, it creates a new process. A process is a program that is currently executing. Every process has at least one thread running within it. _Sometimes threads are referred to as lightweight processes_. A thread is a path of code execution through a program, and each thread has its own local variables, program counter (pointer to the current instruction being executed), and lifetime.

In each Java program, there are at least two threads: **main thread** and **the garbage collection thread**.

#### Threading problems

There are two main problems in multi-threaded programming:

1. Memory consistency (caching problem)
2. Thread interference (interleaving on shared data)

##### Memory Consistency

Computers with multiple threads of execution, either with multiple processors, multiple cores per processor, or both, introduce additional complexity to caches. __Different threads accessing the same data can now have private copies of the data in their local caches, but writes to the data by one thread must still be seen by all other threads__. Some mechanism to keep the caches synchronized is needed.

##### Thread Interference

When multiple threads share the same memory, there is a chance that two or more different threads performing different operations on the same data interleave with each other and create inconsistent data in the memory. __Threads interleave when they are performing operations with multiple steps and their sequence of steps overlap.__ This is called thread interference.

## References

Based on Operating Systems course at the Faculty of Sciences, University of Novi Sad.

### Links

https://geeksforgeeks.org/

https://docs.roguewave.com/threadspotter/2011.2/manual_html_linux/

### Books

Paul Hyde - Java Thread Programming



