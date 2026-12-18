Network Programming – Assignment 09

Student: Ahmad Salim Temori  
Lecturer: Dr. Roheed Khaliqyar  
Subject: Network Programming with Java  
Assignment: 09

1. Introduction

This assignment demonstrates Java Input and Output (I/O) through a TCP file-transfer application that allows clients to transmit binary files to a server using buffered streams.

2. Application Features

- TCP-based file transmission.
- Filename and file size transmission.
- Buffered binary data processing.
- Real-time transfer progress.
- File size and filename validation.
- Duplicate file prevention.
- Automatic destination folder creation.
- Exception handling and resource cleanup.

3. Java Classes

| Class | Purpose |
|---|---|
| FileTransferServer.java | Receives, validates and stores files |
| FileTransferClient.java | Reads and transfers files to the server |

4. System Architecture

```text
      Original File
            |
   FileTransferClient
            |
      TCP Connection
        Port 5002
            |
   FileTransferServer
            |
      received_files/
```

5. Communication Protocol

The application uses a structured binary communication protocol over TCP.

| Order | Data | Method |
|---|---|---|
| 1 | Filename | writeUTF() |
| 2 | File size | writeLong() |
| 3 | Server validation response | writeUTF() |
| 4 | File content | write() |
| 5 | Transfer confirmation | writeUTF() |

File transmission begins after the server validates the metadata and returns READY.

6. Network Configuration

| Parameter | Value |
|---|---|
| Protocol | TCP |
| Server address | 127.0.0.1 |
| Server port | 5002 |
| Buffer size | 8192 bytes |
| Maximum file size | 50 MiB |
| Connection timeout | 5 seconds |
| Socket read timeout | 30 seconds |
| Destination folder | received_files |

7. Java I/O Classes

| Class | Purpose |
|---|---|
| DataInputStream | Reads binary data and metadata |
| DataOutputStream | Writes binary data and metadata |
| BufferedInputStream | Improves input efficiency |
| BufferedOutputStream | Improves output efficiency |
| Path | Represents filesystem paths |
| Files | Manages file operations |
| Scanner | Accepts user input |

8. Exception Handling

The application handles invalid file paths, oversized files, duplicate filenames, connection failures and unexpected end-of-stream errors.

Temporary files prevent incomplete transfers from being saved as successfully received files.

Try-with-resources ensures proper socket and stream cleanup.

9. Testing Report

| Test Scenario | Expected Result |
|---|---|
| Successful transfer | File received successfully |
| File verification | Matching file sizes |
| Invalid file path | Error message displayed |
| Duplicate filename | Transfer rejected |
| Oversized file | Transfer rejected |
| Interrupted transfer | Temporary file removed |

10. Program Execution

10.1. Server Execution

![Server Execution](Server-Execution.png)

10.2. Client Execution

![Client Execution](Client-Execution.png)

10.3. Received File

![Received File](Received-File.png)

10.4. Error Handling

![Error Handling](Error-Handling.png)

11. Technologies Used

- Java
- TCP Sockets
- ServerSocket
- DataInputStream
- DataOutputStream
- Buffered Streams
- Java NIO
- Apache NetBeans IDE

12. Conclusion

This assignment demonstrates the practical implementation of Java I/O through TCP file transmission, binary communication protocols, buffered streams, input validation and safe resource management.
