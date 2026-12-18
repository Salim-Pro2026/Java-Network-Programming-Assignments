Network Programming – Assignment 11

Student: Ahmad Salim Temori  
Lecturer: Dr. Roheed Khaliqyar  
Subject: Network Programming with Java  
Assignment: 11

Project: Distributed Architecture for a University Course Registration System

1. Introduction

This assignment presents a distributed architecture for a university course registration system. The proposed system allows students to register for courses, teachers to view enrolled students and administrators to manage academic records.

The system follows a three-tier architecture to improve scalability, availability, security and maintainability.

2. System Objectives

- Provide centralized course registration services.
- Support multiple concurrent users.
- Prevent duplicate registrations and course overbooking.
- Maintain accurate academic records.
- Ensure secure access to information.
- Improve system performance and reliability.

3. System Architecture

![System Architecture](Architecture-Diagram.png)

4. Architecture Components

| Component | Responsibility |
|---|---|
| Student Client | Browse and register for courses |
| Teacher Client | View courses and enrolled students |
| Administrator Client | Manage academic information |
| Load Balancer | Distributes incoming requests |
| Application Server | Processes requests and business rules |
| Authentication Module | Verifies user identity and permissions |
| Database | Stores permanent academic records |
| Shared Cache | Stores sessions and frequently accessed information |

5. Three-Tier Architecture

5.1. Presentation Tier

Provides a web-based interface for students, teachers and administrators to interact with the system.

5.2. Application Tier

Contains Java-based services responsible for authentication, registration, course management, input validation and business rules.

5.3. Data Tier

Stores permanent academic records in a relational database and temporary information in a shared cache.

6. Communication Protocols

| Communication | Protocol or Technology |
|---|---|
| Client to Load Balancer | HTTPS |
| Load Balancer to Application Server | HTTPS |
| Application Request Format | REST API / JSON |
| Application Server to Database | JDBC |
| Application Server to Cache | Redis Protocol |

The system primarily uses synchronous request-response communication to provide immediate registration results.

7. State Management

| State | Storage Location |
|---|---|
| User sessions | Redis |
| Student records | Database |
| Course information | Database |
| Registration records | Database |
| Frequently accessed course catalog | Redis Cache |

Application servers remain stateless by storing session information externally.

8. Database Design

| Table | Main Attributes |
|---|---|
| Users | id, username, password_hash, role |
| Students | id, user_id, name, department |
| Teachers | id, user_id, name, department |
| Courses | id, title, teacher_id, capacity |
| Registrations | id, student_id, course_id, registration_date |

Primary keys, foreign keys and unique constraints maintain data integrity and prevent duplicate registrations.

9. Load Balancing and Caching

The load balancer distributes incoming requests among available application servers using the Round Robin strategy.

Redis caches frequently accessed course information and stores user sessions to reduce database workload. Cached information is refreshed or invalidated when relevant database records change.

Final registration decisions use authoritative database information.

10. Failure Handling

- Connection and response timeouts.
- Bounded retries with backoff for safe operations.
- Application server health checks.
- Automatic routing to available servers.
- Database replication and regular backups.
- Transaction rollback.
- Error logging and system monitoring.

Unique request identifiers help prevent duplicate registration processing during retries.

11. Security Architecture

- HTTPS encryption.
- Secure password hashing.
- User authentication.
- Role-based authorization.
- Input validation.
- Parameterized SQL queries.
- Restricted database and cache access.
- Security event logging.

Clients cannot access the database directly. Authentication and authorization are enforced at the application tier.

12. Scalability, Availability and Consistency

Scalability:

Horizontal scaling allows additional application servers to be introduced as the number of users increases.

Availability:

Redundant application servers, load balancers, health checks and database replication reduce dependence on individual components.

Consistency:

Database transactions and appropriate locking maintain accurate registration records and prevent course overbooking. Eventual consistency is acceptable for non-critical cached information.

13. Two-Tier vs Three-Tier Architecture

| Feature | Two-Tier | Three-Tier |
|---|---|---|
| Structure | Two layers | Three layers |
| Business logic | Often client-side | Application server |
| Database access | May be direct | Through application server |
| Scalability | Limited | Supports independent scaling |
| Security | Less centralized | Centralized access control |
| Maintenance | More client-dependent | Centralized business logic |
| Complexity | Lower | Higher |

Three-tier architecture is selected because the system requires concurrent user support, centralized business rules, secure database access and future expansion.

14. Proposed Technologies

| Component | Technology |
|---|---|
| Presentation | Web Browser |
| Application | Java |
| Communication | HTTPS / REST API |
| Database Connectivity | JDBC |
| Database | MySQL |
| Caching and Sessions | Redis |
| Load Balancer | Nginx |
| Authentication | Session-Based Authentication |

15. Conclusion

The proposed distributed architecture provides a scalable, secure and maintainable foundation for a university course registration system.

The combination of three-tier architecture, load balancing, caching, authentication and database transactions supports concurrent users while maintaining data integrity and system reliability.

This assignment represents a conceptual architecture design rather than an implemented application.
