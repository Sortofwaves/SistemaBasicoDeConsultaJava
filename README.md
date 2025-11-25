# Warehouse Management System

This is a basic warehouse management system developed as a practical exercise to apply knowledge in JSF, PrimeFaces, Java 17/21, Hibernate, PostgreSQL, and Spring Security.

## Technology Stack

- **Language:** Java 17
- **Frameworks:**
  - JSF 2.3+
  - PrimeFaces
  - Hibernate/JPA
  - Spring Security
- **Database:** PostgreSQL 12+
- **Application Server:** Payara
- **Reporting:** JasperReports (PDF/Excel)
- **Dependency Management:** Maven

## Setup Instructions

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    ```
2.  **Database Setup:**
    - Make sure you have PostgreSQL installed and running.
    - Create a database named `warehouse`.
    - Run the `src/main/resources/init.sql` script to create the necessary tables and roles.
3.  **Configure Datasource:**
    - In your Payara application server, configure a JDBC data source with the JNDI name `java:global/jdbc/warehouseDS` pointing to your `warehouse` database.
4.  **Build and Deploy:**
    - Build the project using Maven:
      ```bash
      mvn clean install
      ```
    - Deploy the generated `war` file from the `target` directory to your Payara server.
