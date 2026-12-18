Network Programming – Assignment 06

Student: Ahmad Salim Temori  
Lecturer: Dr. Roheed Khaliqyar  
Subject: Network Programming with Java  
Assignment: 06

1. Introduction

This assignment demonstrates multithreading and synchronization in Java through a Multi-Client Task Simulator that processes multiple client tasks concurrently using a fixed thread pool.

2. Application Features

- Simulates 20 client tasks.
- Uses five reusable worker threads.
- Implements the Runnable interface.
- Maintains a thread-safe completed client counter.
- Maintains a thread-safe collection of active clients.
- Displays worker thread names and task status.
- Implements orderly thread pool shutdown.

3. Java Classes

| Class | Purpose |
|---|---|
| ClientTask.java | Simulates individual client tasks |
| MultiClientSimulator.java | Manages the thread pool and shared resources |

4. Race Conditions

A race condition occurs when multiple threads access or modify shared resources concurrently, and the correctness of the result depends on their execution order.

For example, multiple threads incrementing an ordinary shared counter may cause lost increments.

5. Synchronization and Thread Safety

Synchronization ensures safe access to shared resources during concurrent execution.

The application uses:

- AtomicInteger: Provides atomic updates to the completed client counter.
- ConcurrentHashMap.newKeySet(): Maintains a thread-safe collection of active client IDs.

6. Thread Pool

A thread pool is a collection of reusable worker threads that execute submitted tasks.

ExecutorService manages five worker threads to process 20 client tasks while controlling resource consumption.

7. Resource Management

The application uses shutdown() to stop accepting new tasks and awaitTermination() to wait for task completion.

The shutdownNow() method is used when the waiting period expires or execution is interrupted.

8. Program Execution

Concurrent client execution:

![Concurrent Execution](Concurrent-Execution.png)

Final execution results:

![Final Results](Final-Results.png)

9. Testing Report

| Parameter | Expected Result |
|---|---|
| Total clients | 20 |
| Worker threads | 5 |
| Completed clients | 20 |
| Remaining active clients | 0 |
| Thread pool termination | Successful |

10. Technologies Used

- Java
- Runnable Interface
- ExecutorService
- AtomicInteger
- ConcurrentHashMap
- Apache NetBeans IDE

11. Conclusion

This assignment demonstrates concurrent task execution, race condition prevention, thread safety and efficient resource management in Java.

The application simulates multiple clients without establishing actual network connections.
