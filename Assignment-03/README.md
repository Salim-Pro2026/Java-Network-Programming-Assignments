Network Programming – Assignment 03

Student: Ahmad Salim Temori  
Lecturer: Dr. Roheed Khaliqyar  
Subject: Network Programming with Java  
Assignment: 03

1. Introduction

This assignment demonstrates network fundamentals, network reference models, communication protocols, DNS resolution and practical network diagnostics using Java and Windows Command Prompt.

2. OSI and TCP/IP Models

| OSI Model | TCP/IP Model |
|---|---|
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Network Access |
| Physical | Network Access |

The OSI model consists of seven layers, while the TCP/IP model consists of four layers. Both models explain how data is communicated between network devices.

3. Common Network Protocols

| Protocol | Purpose | Default Port |
|---|---|---|
| HTTP | Web communication | TCP 80 |
| HTTPS | Secure web communication | TCP 443 |
| DNS | Domain name resolution | TCP/UDP 53 |
| SMTP | Sending emails | TCP 25 |
| POP3 | Retrieving emails | TCP 110 |
| IMAP | Accessing and managing emails | TCP 143 |

4. Java DNS Resolver

The application accepts a hostname from the user and displays all IP addresses returned by InetAddress.getAllByName(). Unknown hostnames are handled using UnknownHostException.

5. Program Execution

Successful hostname resolution:

![Successful Execution](Successful-Execution.png)

Unknown hostname:

![Error Handling](Error-Handling.png)

6. Network Diagnostic Commands

IP configuration:

![IP Configuration](IP-Configuration.png)

DNS lookup:

![DNS Lookup](DNS-Lookup.png)

Trace route:

![Trace Route](Trace-Route.png)

7. Network Diagnostics and Network Layers

The ipconfig command displays network interface configurations, including IP addresses, subnet masks and default gateways. These configurations primarily relate to the Network layer of the OSI model and the Internet layer of the TCP/IP model.

The nslookup command queries the Domain Name System to resolve domain names into IP addresses. DNS operates at the Application layer and uses TCP or UDP port 53 for communication.

The tracert command identifies visible intermediate routers between a source and destination. It demonstrates the responsibilities of the Network layer, particularly packet forwarding, routing and IP addressing. Some routers may not respond to diagnostic requests, resulting in timeout messages.

The Java DNSResolver application operates at the Application layer and relies on Java networking APIs and operating system services to resolve hostnames.

These diagnostic commands demonstrate how different network layers cooperate to establish communication between network devices. Together, they help developers identify addressing problems, investigate DNS failures and understand network communication paths.

8. Technologies Used

- Java
- Apache NetBeans IDE
- InetAddress
- Scanner
- Windows Command Prompt
- TCP/IP

9. Conclusion

This assignment demonstrates the relationship
