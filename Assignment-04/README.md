Network Programming – Assignment 04

Student: Ahmad Salim Temori  
Lecturer: Dr. Roheed Khaliqyar  
Subject: Network Programming with Java  
Assignment: 04

1. Introduction

This assignment demonstrates graphical user interface programming in Java through a Swing-based Network Client application that simulates network connections and message communication.

2. Application Features

- Host and port input fields.
- TCP and UDP protocol selection.
- Connect, Disconnect, Send and Clear buttons.
- Scrollable message and log area.
- Dynamic connection status.
- Input validation and error handling.

3. GUI Components

| Component | Purpose |
|---|---|
| JFrame | Main application window |
| JPanel | Organizes interface components |
| JLabel | Displays labels and status |
| JTextField | Accepts user input |
| JButton | Performs user actions |
| JComboBox | Provides protocol selection |
| JTextArea | Displays messages and logs |
| JScrollPane | Provides scrollable content |
| JOptionPane | Displays error messages |

4. Layout Management

The application uses BorderLayout to organize the main window and FlowLayout to arrange buttons and connection controls. Nested panels provide an organized graphical interface.

5. Event Handling

ActionListener handles button actions such as connecting, disconnecting, sending messages and clearing logs.

SwingUtilities.invokeLater() initializes the graphical interface on the Event Dispatch Thread.

6. Input Validation

- Empty hostnames are rejected.
- Non-numeric port values are rejected.
- Port numbers must be between 0 and 65535.
- Invalid inputs generate error messages.

7. Program Execution

Successful connection and message simulation:

![Successful Execution](Successful-Execution.png)

Input validation and error handling:

![Error Handling](Error-Handling.png)

8. Testing Report

| Test Scenario | Expected Result |
|---|---|
| Connection | Connected status displayed |
| Send message | Message displayed in log |
| Disconnection | Disconnected status displayed |
| Invalid port | Error message displayed |
| Empty hostname | Connection rejected |
| Clear button | Message log cleared |

9. Technologies Used

- Java
- Java Swing
- Java AWT
- Apache NetBeans IDE
- Event-Driven Programming

10. Conclusion

This assignment demonstrates graphical interface development, layout management, event handling and input validation in Java.

The application simulates network communication without establishing actual socket connections.
