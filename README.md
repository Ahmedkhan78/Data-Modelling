# Wells Fargo Task 2 - Data Model Implementation

## Overview

This project is part of the Wells Fargo Software Engineering Virtual Experience Program on Forage.

The goal of this task is to implement a relational data model using **Java Spring Boot** and **Java Persistence API (JPA)**. The application models the relationship between financial advisors, their clients, client portfolios, and portfolio securities.

## Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- Maven
- Relational Database
- Git & GitHub

## Project Structure

```
src
└── main
    └── java
        └── com.wellsfargo.counselor
            └── entity
                ├── Advisor.java
                ├── Client.java
                ├── Portfolio.java
                └── Security.java
```

## Data Model

The application contains the following entities:

### Advisor

Represents financial advisors who manage multiple clients.

Attributes:

- Advisor ID
- First Name
- Last Name
- Address
- Phone
- Email

Relationship:

- One advisor can have many clients.

---

### Client

Represents customers managed by financial advisors.

Attributes:

- Client ID
- First Name
- Last Name
- Phone
- Email

Relationship:

- Each client belongs to one advisor.
- Each client has one portfolio.

---

### Portfolio

Represents a client's investment portfolio.

Attributes:

- Portfolio ID
- Portfolio Name
- Total Value

Relationship:

- Each portfolio belongs to one client.
- A portfolio can contain multiple securities.

---

### Security

Represents investments held within a portfolio.

Attributes:

- Security ID
- Name
- Category
- Purchase Date
- Purchase Price
- Quantity

Relationship:

- Each security belongs to one portfolio.

---

## Entity Relationships

```
Advisor
   |
   | One-to-Many
   |
Client
   |
   | One-to-One
   |
Portfolio
   |
   | One-to-Many
   |
Security
```

## Running the Project

### Prerequisites

Make sure you have installed:

- Java JDK
- Maven

### Build and Test

Run:

```bash
./mvnw test
```

For Windows:

```bash
mvnw.cmd test
```

## Implementation Details

The entities are implemented using JPA annotations:

- `@Entity` for database tables
- `@Id` for primary keys
- `@GeneratedValue` for automatically generated IDs
- Relationship annotations:
  - `@OneToMany`
  - `@OneToOne`
  - `@ManyToOne`

## Author

Ahmed Hasan

## License

This project was created as part of the Wells Fargo Software Engineering Virtual Experience Program.
