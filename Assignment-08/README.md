Network Programming – Assignment 08

Student: Ahmad Salim Temori  
Lecturer: Dr. Roheed Khaliqyar  
Subject: Network Programming with Java  
Assignment: 08

1. Introduction

This assignment demonstrates the development of a graphical multi-client chat application using Java Swing, TCP sockets, multithreading and structured communication protocols.

2. Application Features

- Graphical user interface.
- Multiple simultaneous client connections.
- Unique username registration.
- Real-time message broadcasting.
- Connected users list.
- PING/PONG responsiveness checking.
- Background network communication.
- Graceful client and server shutdown.
- Input validation and exception handling.

3. Java Classes

| Class | Purpose |
|---|---|
| ChatServer.java | Manages server connections and thread pool |
| ClientHandler.java | Processes client sessions and commands |
| ChatService.java | Manages connected users and broadcasting |
| NetworkClient.java | Handles client-side network communication |
| ChatGUI.java | Provides the graphical user interface |

4. System Architecture

```text
       ChatGUI
          |
    NetworkClient
          |
    TCP Connection
          |
      ChatServer
          |
   Fixed Thread Pool
          |
     ClientHandler
          |
      ChatService
          |
     User Registry
```

The application separates graphical interface components, networking operations, protocol processing and shared server state.

5. Communication Protocol

| Command | Example | Response |
|---|---|---|
| LOGIN | LOGIN Salim | OK LOGIN |
| MSG | MSG Hello | OK MESSAGE |
| USERS | USERS | Connected usernames |
| PING | PING | PONG |
| QUIT | QUIT | BYE |

The server also broadcasts MESSAGE, JOINED and LEFT events to connected clients.

6. Network Configuration

| Parameter | Value |
|---|---|
| Protocol | TCP |
| Server address | 127.0.0.1 |
| Server port | 5001 |
| Worker threads | 20 |
| Connection timeout | 5000 milliseconds |
| Interface | Java Swing |

7. Multithreading and Synchronization

ExecutorService manages concurrent client connections using a fixed thread pool.

ConcurrentHashMap maintains a thread-safe collection of connected users.

Background receiver threads process incoming messages, while SwingUtilities.invokeLater() ensures safe graphical interface updates on the Event Dispatch Thread.

8. Exception Handling and Resource Management

The application handles duplicate usernames, invalid commands, connection failures and unexpected disconnections.

Socket resources are closed during disconnection. The server also supports controlled shutdown using the STOP command.

9. Testing Report

| Test Scenario | Expected Result |
|---|---|
| Client connection | Successful login |
| Multiple clients | Simultaneous connections |
| Message broadcasting | Messages delivered to connected users |
| Online users | Usernames displayed |
| PING command | PONG response |
| Duplicate username | Registration rejected |
| Client disconnection | User removed from registry |
| Server shutdown | Connections closed |

10. Program Execution

10.1. Server Execution

![Server Execution](Server-Execution.png)

10.2. GUI Connection

![GUI Connection](GUI-Connection.png)

10.3. Message Broadcasting

![Message Broadcasting](Message-Broadcasting.png)

10.4. Online Users and Ping

![Users and Ping](Users-and-Ping.png)

10.5. Graceful Shutdown

![Graceful Shutdown](Graceful-Shutdown.png)

11. Technologies Used

- Java
- Java Swing
- TCP Sockets
- ServerSocket
- ExecutorService
- ConcurrentHashMap
- SwingUtilities
- BufferedReader
- PrintWriter
- Apache NetBeans IDE

12. Conclusion

This assignment demonstrates the integration of graphical user interfaces, TCP socket programming, multithreading and application protocol design. Separation of concerns improves application organization, maintainability and extensibility.
