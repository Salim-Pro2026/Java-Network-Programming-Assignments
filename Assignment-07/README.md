Network Programming – Assignment 07

Student: Ahmad Salim Temori  
Lecturer: Dr. Roheed Khaliqyar  
Subject: Network Programming with Java  
Assignment: 07

1. Introduction

This assignment demonstrates Java socket programming through a multi-client TCP chat system that enables multiple users to connect and exchange messages through a central server.

2. Application Features

- Multiple simultaneous client connections.
- Unique username registration.
- Real-time message broadcasting.
- Connected users list.
- Thread-safe client management.
- Line-based communication protocol.
- Exception handling and graceful disconnection.

3. Java Classes

| Class | Purpose |
|---|---|
| ChatServer.java | Manages connections, thread pool and broadcasting |
| ClientHandler.java | Handles individual client sessions and commands |
| ChatClient.java | Sends commands and receives server messages |

4. System Architecture

The application follows a client-server architecture. The server listens for incoming TCP connections using ServerSocket and assigns client requests to worker threads using ExecutorService.

ConcurrentHashMap maintains a thread-safe registry of connected clients. Each client uses a background receiver thread to receive messages while accepting user input.

5. Communication Protocol

| Command | Example | Purpose |
|---|---|---|
| JOIN | JOIN Salim | Registers a unique username |
| MSG | MSG Hello | Broadcasts a message |
| USERS | USERS | Displays connected users |
| QUIT | QUIT | Disconnects from the server |

Each command is terminated by a newline character. Invalid commands and duplicate usernames generate error responses.

6. Network Configuration

| Parameter | Value |
|---|---|
| Protocol | TCP |
| Server address | 127.0.0.1 |
| Server port | 5000 |
| Worker threads | 10 |
| Connection timeout | 5000 milliseconds |
| Interface | Console |

7. Exception Handling

The application handles connection failures, connection timeouts, invalid commands, duplicate usernames and unexpected disconnections.

Try-with-resources ensures automatic socket and stream cleanup. Disconnected clients are removed from the shared user registry.

8. Program Execution

8.1. Server Execution

![Server Execution](Server-Execution.png)

8.2. Message Broadcasting

![Message Broadcasting](Message-Broadcasting.png)

8.3. Online Users

![Online Users](Online-Users.png)

8.4. Error Handling

![Error Handling](Error-Handling.png)

8.5. Client Disconnection

![Client Disconnection](Client-Disconnection.png)

9. Technologies Used

- Java
- TCP Socket
- ServerSocket
- Runnable Interface
- ExecutorService
- ConcurrentHashMap
- BufferedReader
- PrintWriter
- Apache NetBeans IDE

10. Conclusion

This assignment demonstrates practical TCP socket programming, concurrent client handling, message broadcasting and application protocol design in Java. It provides a foundation for more advanced client-server applications.
