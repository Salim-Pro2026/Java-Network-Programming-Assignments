Network Programming – Assignment 05

Student: Ahmad Salim Temori  
Lecturer: Dr. Roheed Khaliqyar  
Subject: Network Programming with Java  
Assignment: 05

1. Introduction

This assignment demonstrates exception handling in Java through a Network Connection Tester that resolves hostnames, establishes TCP connections and handles network-related failures.

2. Application Features

- Accepts hostname, port and connection timeout.
- Validates user input.
- Resolves hostnames using InetAddress.
- Establishes TCP connections using Socket.
- Supports configurable connection timeout.
- Handles multiple exception types.
- Provides user-friendly error messages and developer diagnostics.

3. Exception Handling

| Exception | Purpose |
|---|---|
| NumberFormatException | Handles non-numeric input |
| IllegalArgumentException | Handles invalid input values |
| UnknownHostException | Handles hostname resolution failures |
| ConnectException | Handles connection failures |
| SocketTimeoutException | Handles connection timeouts |
| IOException | Handles general network I/O errors |

4. Input Validation

- Hostname must not be empty.
- Port must be numeric and between 1 and 65535.
- Connection timeout must be numeric and greater than zero.

5. Resource Management

The application uses try-with-resources to automatically close sockets and input resources. The finally block displays a completion message regardless of whether the connection succeeds or fails.

6. Program Execution

6.1. Successful Connection

![Successful Execution](Successful-Execution.png)

6.2. Invalid Port

![Invalid Port](Invalid-Port.png)

6.3. Unknown Hostname

![Unknown Host](Unknown-Host.png)

6.4. Connection Refused

![Connection Refused](Connection-Refused.png)

7. Testing Report

| Test Scenario | Expected Result |
|---|---|
| Successful connection | Connection established |
| Invalid port | IllegalArgumentException handled |
| Unknown hostname | UnknownHostException handled |
| Connection refused | ConnectException handled |

8. Technologies Used

- Java
- Java Networking API
- Java Exception Handling
- TCP/IP
- Apache NetBeans IDE

9. Conclusion

This assignment demonstrates input validation, exception handling, TCP connection testing and automatic resource management. These techniques improve the reliability and robustness of Java network applications.
