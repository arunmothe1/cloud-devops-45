# Amazon RDS

RDS – Relational Database Service

Amazon RDS is a fully managed relational database service provided by AWS that allows users to create, operate and scale relational databases in the cloud.


Amazon RDS makes database management easy by automatically handling tasks like:

- Database installation
- Software updates
- Data backups
- Failure detection
- Database recovery

AWS manages the database infrastructure, so developers can focus on building applications and managing data.

---

## What is a Relational Database?

A relational database stores data in a structured format using tables consisting of rows and columns.

Multiple tables can be connected using Primary Keys and Foreign Keys. SQL (Structured Query Language) is used to store, retrieve, update and delete data.

Examples – MySQL, PostgreSQL, Oracle and Microsoft SQL Server.

---

### 1. Primary Key (PK)
A Primary Key is a column or combination of columns that uniquely identifies each record in a table.
- Must contain unique values.
- Cannot contain NULL values.
- A table can have only one Primary Key constraint.
Example – Students Table


### 2. Foreign Key (FK)
A Foreign Key is a column or combination of columns that connects one table to another table.
- References a Primary Key or another unique key.
- Can contain duplicate values.
- Can contain NULL values if allowed.
- Maintains relationships and data consistency between tables.
Example – Orders Table

---

## Why Do We Need Amazon RDS?

In traditional database management, users need to set up and maintain the entire database environment manually.

For example, if we want to run a MySQL database on an EC2 instance, we need to perform several tasks.
- Launch and configure an EC2 instance.
- Install MySQL database software.
- Configure database settings.
- Manage database users and permissions.
- Configure regular database backups.
- Update the operating system and database software.
- Monitor database performance.
- Manage storage capacity.
- Handle database failures.
- Configure high availability.

Managing all these tasks requires time, technical knowledge and regular maintenance.

Amazon RDS makes this process easier by automating most of these tasks.

Users can simply select the database engine, instance size, storage capacity and network settings. AWS then creates and manages the database environment based on the selected configuration.

This reduces manual work and makes database management easier.


---

## Key Features of Amazon RDS

Automated Backups - Scalability - High Availability - Security - Monitoring - ect.

---

## Amazon RDS Database Engines

### What is a Database Engine?

A database engine is the main software that stores, manages and retrieves data from a database.

It receives requests from users or applications, processes SQL queries and performs operations on the stored data.

A database engine is responsible for the following tasks.
- Storing and retrieving data.
- Processing SQL queries.
- Inserting, updating and deleting records.
- Managing database transactions.
- Maintaining data accuracy and consistency.
- Controlling access to the database.
Amazon RDS allows users to choose different database engines according to their application requirements.

### Types of Database Engines Supported by Amazon RDS

- AWS supports open-source and commercial database engines, along with Amazon Aurora

### 1. MySQL

MySQL is the open-source relational database management system developed and maintained by oracle corporation.

it is widely used for web application because it is easy to learn, simple to manage and supports many programming languages.

MySQL stores data in tables and SQL to perform database operation.

default port -- 3306

#### key features-
- open-source database
- easy to learn and manage
- support multiple users
- supports transaction and relationships between tables


### 2. PostgreSQL

PostgreSQL is an advanced open-source relational database management system.

it is useful for applications that require complex SQL queries, strong data accuracy and advanced database features.

PostgreSQL supports both structure data and JSON data . it also allows users to add extra feature through extensions.

Default port -- 5432


#### Key Features
- Open-source database.
- Supports complex SQL queries.
- Supports JSON data.
- Maintains data accuracy and consistency.
- Supports additional features through extensions.

#### Use Cases
- Financial applications - Data analytics - Location-based applications  - Enterprise applications


### 3. MariaDB
MariaDB is an open-source relational database management system created by the original developers of MySQL.

It was developed from MySQL and supports many of the same SQL commands, tools and applications. However, some features and versions are different.

#### Key Features
- Open-source database.
- Supports many MySQL features.
- Supports multiple storage engines.
- Supports database replication.
- Suitable for web applications.

Default Port – 3306

### 4. Oracle Database
Oracle Database is a commercial relational database management system developed by Oracle Corporation.

It is commonly used by large organizations that need to manage large amounts of data and process a high number of transactions.

It provides advanced features for database security, performance, backup and recovery.

#### Use Cases
- Banking systems
- Insurance companies
- Government applications
- Large enterprise applications

Default Port – 1521


### 5. Microsoft SQL Server

Microsoft SQL Server is a commercial relational database management system developed by Microsoft.

It is commonly used by organizations that work with Microsoft technologies such as .NET, Windows Server and Microsoft-based business applications.

It uses T-SQL (Transact-SQL), an extended version of SQL.

#### Use Cases
- Business applications
- Employee Management Systems
- .NET applications
- Reporting systems

Default Port – 1433


### 6. IBM Db2

IBM Db2 is a commercial relational database management system developed by IBM.

It is used by organizations that need to manage large databases and process many transactions at the same time.

Amazon RDS for Db2 allows organizations to run their existing Db2 databases in the AWS Cloud with less manual maintenance.

#### Use Cases
- Banking applications
- Financial systems
- Insurance applications
- Large business applications

Default Port – 50000

### 7. Amazon Aurora

Amazon Aurora is a fully managed relational database engine developed by AWS and designed specifically for cloud environments.

It is compatible with MySQL and PostgreSQL.

Aurora is designed to provide high performance, high availability and scalability. Its storage automatically grows as the amount of data increases.

Amazon Aurora provides two engine options.
- Aurora MySQL-Compatible
- Aurora PostgreSQL-Compatible

Applications that already use MySQL or PostgreSQL can often move to Aurora with minimal changes. Amazon Aurora

#### Key Features
- Automatic storage scaling.
- High availability.
- Automatic failover.
- Distributed storage across multiple Availability Zones.
- Support for read replicas.
- Serverless deployment options.
#### Use Cases
- High-traffic websites
- Financial applications
- Large e-commerce platforms
- SaaS applications

| Database Engine      | Type          | Default Port |
|----------------------|---------------|--------------|
| MySQL                | Open Source   |   3306       |
| PostgreSQL           | Open Source   |   5432       |
| MariaDB              | Open Source   |   3306       |
| Oracle               | Commercial    |   1521       |
| Microsoft SQL Server | Commercial    |   1433       |
| IBM Db2              | Commercial    |   50000      |
| Aurora MySQL         | AWS Developed |   3306       |
| Aurora PostgreSQL    | AWS Developed |   5432       |

---


## Open-Source and Commercial Databases

### open source -
- source code is publicly available
- generally available without a software licence fee.
- community and optional paid support are available.
- like -- MySQL, PostgreSQL, MariaDB

### Commercial Database -
- Source code is generally controlled by the company.
- usually requires  paid licence
- Support is generally provided by the vendor.
like  - Oracle, SQL Server, IBM Db2

---



## Core Components of Amazon RDS

### 1. DB Instance (Database Instance)

A DB instance is a managed database environment running in the AWS Cloud.

It provides the computing resources, memory, storage and database software required to run a database.

A single DB instance can contain multiple databases depending on the database engine.

For example, we can create one MySQL DB instance and create multiple databases inside it.
- student_db
- employee_db
- college_db
Each database can contain multiple tables and records.


### 2. DB Instance Identifier

A DB instance identifier is a unique name given to an RDS instance to identify and manage it within an AWS Region in your account.

It helps users identify a particular database instance in the AWS Management Console.

Example
- DB Instance Identifier – college-db-server
- Database Engine – MySQL
- Database Name – studentdb
The DB instance identifier represents the RDS instance, while the database name represents a database created inside that instance.


### 3. Database Engine

A database engine is the software responsible for storing, managing and retrieving data.

It processes SQL queries and performs operations such as inserting, updating, reading and deleting records.

During RDS creation, users select a database engine according to their application requirements.

Examples include MySQL, PostgreSQL, MariaDB and Oracle.


### 4. DB Instance Class

A DB instance class defines the computing capacity of a database instance.

It determines how much CPU, RAM and other computing resources are available to the database.

It is similar to selecting an instance type while launching an EC2 instance.

Examples of DB instance classes include:
- db.t3.micro
- db.t3.small
- db.m6g.large
- db.r6g.large

RDS provides different categories of instance classes.

#### Burstable Performance Instances

These instances are suitable for learning, development, testing and applications with low or changing workloads.

#### General Purpose Instances

These instances provide a balance between CPU and memory. They are suitable for many business applications.

#### Memory Optimized Instances

These instances provide more RAM and are suitable for databases that need to process large amounts of data in memory. Amazon Relational Database Service


### 5. Database Storage

Database storage is the disk space allocated to an RDS instance to store database files, tables, indexes and transaction logs.

Amazon RDS uses Amazon EBS-based storage for standard DB instances.

The main storage options are:
- General Purpose SSD (gp2, gp3) – Suitable for general applications, development and testing environments.

- Provisioned IOPS SSD (io1, io2) – Suitable for applications that require fast and consistent storage performance.

RDS also supports Storage Auto Scaling, which can automatically increase storage capacity when available storage becomes low.


### 6. VPC (Virtual Private Cloud)
A VPC is a private network environment within AWS where users can deploy and manage cloud resources.

Amazon RDS can be deployed inside a VPC to control network access and protect the database.

In a typical architecture, EC2 application servers and RDS databases are placed inside the same VPC so they can communicate using private networking.


### 7. DB Subnet Group
A DB Subnet Group is a collection of subnets inside a VPC that Amazon RDS uses to decide where to place database instances.

For a standard regional RDS deployment, a DB Subnet Group must contain subnets from at least two different Availability Zones.

For example:
- Private Subnet 1 – ap-southeast-2a
- Private Subnet 2 – ap-southeast-2b

Amazon RDS selects an available subnet from the DB Subnet Group and assigns a private IP address to the database instance.

Even when creating a Single-AZ database, the subnet group normally requires two Availability Zones. This does not mean that two database instances will be created. Amazon Relational Database Service


### 8. Security Group
A Security Group acts as a virtual firewall that controls network traffic to and from an RDS instance.

It determines which resources are allowed to connect to the database.

For example, if an application running on EC2 needs to connect to an RDS MySQL database, we can configure the following inbound rule in the RDS Security Group.
- Type – MySQL/Aurora
- Protocol – TCP
- Port – 3306
- Source – EC2 Application Security Group (app-sg)

This rule allows network connections from application servers associated with the specified Security Group.

The database should remain private, and database authentication is still required. Amazon Relational Database Service


### 9. RDS Endpoint

An RDS Endpoint is a DNS address provided by AWS that applications use to connect to a database instance.

Example
college-db.abc123xyz.ap-southeast-2.rds.amazonaws.com

Applications use this endpoint as the database hostname.

AWS recommends using the endpoint because the underlying IP address can change during database failover.

The endpoint allows applications to reconnect using the same hostname after such changes.


### 10. DB Parameter Group
A DB Parameter Group is a collection of configuration settings that control how a database engine works.

It allows users to change certain database settings according to application requirements.

For example, a MySQL Parameter Group can control:
- Maximum number of database connections.
- Query timeout settings.
- Memory-related settings.
- Database logging settings.
- Character encoding.
AWS provides default Parameter Groups. Users can create custom Parameter Groups when they need to modify supported database settings.


### 11. Master Username and Password
The master username and password are database credentials created during RDS setup when password authentication is selected.

The master user has administrative permissions to perform database management tasks such as creating databases, creating users and managing database permissions.

For production applications, it is recommended to create a separate database user with only the required permissions.

---

## How Amazon RDS Architecture Works

Consider a Student Management System hosted on AWS.

Step 1 – User Request

A student opens the website and submits a registration form.

Step 2 – Load Balancer

The Application Load Balancer receives the request and forwards it to a healthy EC2 application server.

Step 3 – Application Processing

The backend application running on EC2 checks and validates the information submitted by the student.

Step 4 – Database Connection

The application connects to the RDS MySQL database using the endpoint, port number and database credentials.

Step 5 – Data Storage

The application executes an SQL query to store student information in the database.

Step 6 – Database Replication

If Multi-AZ DB instance deployment is enabled, RDS synchronously copies database changes to a standby instance in another Availability Zone.

Step 7 – Response

After the database operation is successful, the application sends a registration confirmation message to the student.


### Amazon RDS Architecture Diagram

```mermaid
flowchart TD
    U[Student / User] -->|HTTPS| ALB[Application Load Balancer]
    subgraph VPC[AWS VPC]
        ALB --> APP[EC2 Application Server]
        APP -->|SQL - TCP 3306| DB[(RDS MySQL Primary - AZ 1)]
        DB -. Synchronous replication if Multi-AZ enabled .-> ST[(RDS Standby - AZ 2)]
    end
```

---


## Amazon RDS Backup and Recovery

Database backup is the process of creating a copy of database data so that it can be recovered in case of accidental deletion, data corruption or database failure.

Amazon RDS provides two main types of backups.
- Automated Backups
- Manual Snapshots

### 1. Automated Backups
Automated Backup is a feature of Amazon RDS that automatically creates database backups without manual effort.

When automated backups are enabled, RDS takes daily database snapshots and saves transaction logs. These backups are stored in Amazon S3.

Amazon RDS uploads transaction logs every five minutes. These logs help restore the database to a specific point in time. Amazon Relational Database Service

#### Key Points
- Automatically managed by AWS.
- Supports Point-in-Time Recovery.
- Maximum retention period is 35 days.
- Older backups are automatically removed after the retention period.


#### Backup Retention Period

The Backup Retention Period is the number of days that Amazon RDS keeps automated backups.

For example, if the retention period is set to 7 days, RDS keeps automated backups for the previous 7 days.

For standard RDS DB instances:
- Minimum – 0 days (disables automated backups where supported).
- Maximum – 35 days.
- Default through AWS Console – 7 days.
- Default through AWS CLI/API – 1 day. Amazon Relational Database Service


### 2. Manual Snapshot
A Manual Snapshot is a backup of an entire DB instance created by the user whenever required.

Manual snapshots remain available until the user deletes them, even after the original database instance is deleted.

They are commonly created before important database changes, software upgrades or application deployments. Amazon Relational Database Service

Example

Before updating a production database, a DevOps engineer creates a manual snapshot. If the update causes problems, the engineer can restore the database from that snapshot.

### Point-in-Time Recovery (PITR)
Point-in-Time Recovery is a feature that allows users to restore a database to a specific date and time within the available backup retention period.

It uses automated backups and transaction logs to recover data.

Example

Suppose a developer accidentally deletes student records at 2:00 PM.

Using PITR, we can restore the database to 1:59 PM, provided that time is within the available recovery window.

AWS creates a new DB instance containing the recovered data. The original database remains unchanged.

### RDS Backup and Recovery Flow

```mermaid
flowchart TD
    DB[(Amazon RDS DB Instance)] --> AB[Automated Backups]
    DB --> MS[Manual Snapshots]
    AB --> SNAP[Daily Snapshots]
    AB --> LOG[Transaction Logs]
    SNAP --> PITR[Point-in-Time Recovery]
    LOG --> PITR
    PITR --> NEW[(Restored DB Instance)]
    MS --> RESTORE[Restore Snapshot]
    RESTORE --> NEW
```

