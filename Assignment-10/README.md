Network Programming – Assignment 10

Student: Ahmad Salim Temori  
Lecturer: Dr. Roheed Khaliqyar  
Subject: Network Programming with Java  
Assignment: 10

1. Introduction

This assignment demonstrates Java Database Connectivity (JDBC) through a network-based Student Management System. The application uses TCP sockets to communicate with a server that manages student records in an SQLite database.

2. Application Features

- TCP client-server communication.
- Automatic database and table creation.
- Complete CRUD operations.
- Concurrent client handling.
- Parameterized SQL queries.
- DAO architecture.
- Persistent data storage.
- Input validation and exception handling.
- Console-based user interface.

3. Java Classes

| Class | Purpose |
|---|---|
| Student.java | Represents student records |
| DatabaseConnection.java | Manages database connections |
| StudentDAO.java | Performs database operations |
| StudentServer.java | Processes client requests |
| StudentClient.java | Provides the console interface |

4. System Architecture

```text
       StudentClient
             |
      TCP Connection
        Port 5003
             |
       StudentServer
             |
        StudentDAO
             |
    DatabaseConnection
             |
        JDBC Driver
             |
      SQLite Database
```

The client communicates with the server without directly accessing the database. Database operations are performed through the DAO layer.

5. Communication Protocol

| Command | Format | Purpose |
|---|---|---|
| ADD | ADD\|name\|email\|department | Add student |
| FIND | FIND\|id | Find student |
| LIST | LIST | Display all students |
| UPDATE | UPDATE\|id\|name\|email\|department | Update student |
| DELETE | DELETE\|id | Delete student |
| QUIT | QUIT | Disconnect |

The server returns success or error messages followed by an END marker.

6. Database Schema

Database: students.db

Table: students

| Column | Data Type | Constraint |
|---|---|---|
| id | INTEGER | Primary Key, Auto Increment |
| name | TEXT | NOT NULL |
| email | TEXT | UNIQUE, NOT NULL |
| department | TEXT | None |
| created_at | TIMESTAMP | Default Current Timestamp |

7. Network Configuration

| Parameter | Value |
|---|---|
| Protocol | TCP |
| Server address | 127.0.0.1 |
| Server port | 5003 |
| Worker threads | 5 |
| Database | SQLite |
| JDBC driver | SQLite JDBC 3.36.0.3 |
| Interface | Console |

8. JDBC Components

| Component | Purpose |
|---|---|
| DriverManager | Establishes database connections |
| Connection | Represents a database session |
| Statement | Executes fixed SQL statements |
| PreparedStatement | Executes parameterized SQL queries |
| ResultSet | Retrieves database records |
| SQLException | Handles database errors |

9. Security and Resource Management

The application uses PreparedStatement to reduce SQL injection risks. Student information is validated, duplicate email addresses are rejected, and database access is performed exclusively through the server.

Try-with-resources ensures automatic cleanup of database connections, statements, result sets and sockets.

10. Testing Report

| Test Scenario | Expected Result |
|---|---|
| Add student | Student added |
| Find student | Student information displayed |
| List students | Records displayed |
| Update student | Information updated |
| Delete student | Record removed |
| Duplicate email | Request rejected |
| Invalid student ID | Error message displayed |
| Missing student | Student not found |
| Client disconnection | Connection closed |

11. Running the Application

- Add sqlite-jdbc-3.36.0.3.jar to the project libraries.
- Run StudentServer.java.
- Run StudentClient.java.
- Select an operation from the console menu.
- The database is created automatically.

JDBC Driver:
https://repo.maven.apache.org/maven2/org/xerial/sqlite-jdbc/3.36.0.3/sqlite-jdbc-3.36.0.3.jar

12. Program Execution

12.1. Server Execution

![Server Execution](Server-Execution.png)

12.2. CRUD Operations

![CRUD Operations](CRUD-Operations.png)

12.3. Student List

![Student List](Student-List.png)

12.4. Error Handling

![Error Handling](Error-Handling.png)

13. Technologies Used

- Java
- TCP Sockets
- JDBC
- SQLite
- SQL
- PreparedStatement
- DAO Pattern
- ExecutorService
- Apache NetBeans IDE

14. Conclusion

This assignment demonstrates the integration of database connectivity and Java network programming through persistent data storage, TCP communication, CRUD operations, parameterized SQL queries and separation of concerns.
