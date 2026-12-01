# sqldatabase in azure ( azure sql)

Azure SQL Database, a fully managed platform as a service (PaaS) database engine that handles most of the database management functions such as upgrading, patching, backups, and monitoring without user involvement.

With Azure SQL Database, you can create a highly available and high-performance data storage layer for the applications and solutions in Azure.
Azure SQL Database always runs on the latest stable version of the SQL Database Engine and patched OS.
The SQL Database Engine is the common underlying engine behind all Microsoft SQL offerings. It's an enterprise-scale, general-purpose relational database management system (RDBMS).

Azure SQL Database is a multi-model database, where you can store and work with data in multiple formats, including both relational and non-relational data such as vector, graph, JSON, XML, spatial data, and key-value pairs. You can avoid complexity of multiple platforms and languages with modern cloud applications.

The Azure SQL Database Hyperscale service tier (recommended) offers the best combination of price and performance, with no SQL license fee, and scalability up to 128 TB, including a serverless compute option.

```
CREATE TABLE :

CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50),
    EnrollmentDate DATE );

Insert a Single Row:

INSERT INTO Students (StudentID, FirstName, LastName, EnrollmentDate)
VALUES (1, 'user1', 'Sharma', '2026-12-01');

```
docker hub :
febnotechkolkata/azure-sql-email-app


container instance



