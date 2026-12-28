# SQL Server to Azure SQL Database Migration

## Project Overview

This academic cloud engineering project demonstrates the migration of the AdventureWorks2012 sample database from a local SQL Server instance to Microsoft Azure SQL Database.

The objective was to assess database compatibility, provision cloud resources, configure hybrid connectivity, migrate data, and validate the results.

## Technologies Used

- Microsoft SQL Server

- SQL Server Management Studio (SSMS)

- Azure SQL Database

- Azure Database Migration Service (DMS)

- Self-Hosted Integration Runtime

- Transact-SQL (T-SQL)

## Solution Architecture

```mermaid

flowchart LR

    A[Local SQL Server] --> B[Self-Hosted Integration Runtime]

    B --> C[Azure Database Migration Service]

    C --> D[Azure SQL Database]

```

## Migration Process

1. Restored the AdventureWorks2012 backup to SQL Server.

2. Performed a migration readiness assessment to identify compatibility issues.

3. Provisioned the target Azure SQL Database.

4. Created and configured Azure Database Migration Service.

5. Registered the self-hosted integration runtime to enable access to the local database.

6. Configured source and target connections and selected the tables to migrate.

7. Executed and monitored the migration.

8. Validated the migrated data using SQL queries.

## Results and Validation

The migration completed successfully. I executed the same SQL query against the source SQL Server database and the target Azure SQL Database, and the results matched.

This validation demonstrated that the tested data was successfully transferred.

## Skills Demonstrated

- Database backup and restoration

- Azure resource provisioning

- Database migration and compatibility assessment

- Hybrid cloud connectivity

- SQL query execution and data validation

- Cloud service configuration and troubleshooting

- Technical documentation

## Project Scope

This was a practical academic migration exercise using the AdventureWorks2012 sample database, not a production migration.

## Author

Refilwe Nkosi

Diploma in ICT (Application Development)

[GitHub Profile](https://github.com/Mreezo)
