# Amazon RDS — Relational Database Service

## 1. Overview

Amazon Relational Database Service (Amazon RDS) is an AWS managed service for deploying, operating, and scaling relational databases in the cloud.

RDS automates many routine database administration tasks, including database provisioning, infrastructure maintenance, backups, patching, and monitoring.

It allows applications to store, retrieve, and manage structured data without requiring administrators to manage the underlying database server infrastructure directly.

### Problem

Operating a database server manually requires infrastructure provisioning, database installation, patching, backup configuration, monitoring, access control, and recovery planning.

These tasks can increase operational complexity and create risks involving downtime, data loss, and misconfiguration.

### Solution

Amazon RDS provides managed relational database infrastructure with configurable storage, networking, security, backups, monitoring, and availability options.

Applications can connect to an RDS database over a private network while AWS manages many underlying database administration tasks.

---

## 2. Supported Database Engines

Amazon RDS supports several relational database engines.

| Engine | Common Use |
|---|---|
| PostgreSQL | Applications requiring advanced SQL features and extensibility |
| MySQL | Web applications and general-purpose relational workloads |
| MariaDB | Applications using the MariaDB relational database engine |
| Microsoft SQL Server | Applications built around Microsoft's relational database platform |
| Oracle | Enterprise applications requiring Oracle database compatibility |
| IBM Db2 | Enterprise relational database workloads |

Amazon Aurora is an AWS-designed relational database engine compatible with PostgreSQL and MySQL. It is available through the Amazon RDS service but has its own architecture and features.

Engine availability, versions, and supported features depend on AWS Region and service configuration.

---

## 3. Core RDS Components

### DB Instance

A DB instance is the primary database environment provisioned through RDS.

It defines resources such as:
- Compute capacity
- Memory
- Database engine and version
- Storage configuration
- Network connectivity
- Availability and backup settings

Applications connect to the database using its endpoint, port, database name, and appropriate credentials.

### DB Instance Class

The DB instance class determines the compute and memory resources available to the database.

Instance classes are selected based on workload requirements, including:
- Query complexity
- Concurrent connections
- Memory requirements
- Transaction volume
- Performance expectations

An undersized instance can cause high CPU utilization, memory pressure, slower queries, and connection bottlenecks.

### Database Storage

RDS storage holds database files, tables, indexes, and related data.

Storage configuration may include:
- Storage capacity
- Storage type
- Provisioned IOPS where supported
- Storage throughput where supported
- Storage autoscaling where supported

Storage selection should consider workload performance, capacity, and cost.

### DB Subnet Group

A DB subnet group identifies the subnets RDS can use within a VPC.

For production-style deployments, database subnet groups commonly span multiple Availability Zones to support availability configurations.

### Parameter Groups

DB parameter groups manage supported database engine configuration settings.

Examples include:
- Connection limits
- Memory-related settings
- Logging behavior
- Engine-specific performance options

Some parameters require a database restart before they take effect.

### Option Groups

Option groups provide additional engine-specific features for certain RDS database engines.

The available options depend on the database engine and version.

---

## 4. RDS Networking and Connectivity

RDS databases are deployed within a Virtual Private Cloud (VPC).

Network configuration determines which systems can connect to the database.

### Private Database Deployment

A private RDS database is not directly reachable from the public internet.

A common architecture is:

1. Users access a public application endpoint.
2. The application runs on an EC2 instance or another compute service.
3. The application connects to RDS over the VPC network.
4. RDS accepts database connections only from authorized application resources.

This reduces the database's public exposure and limits access to the required network paths.

### Public Accessibility

An RDS instance configured as publicly accessible may have a network path that allows internet access, depending on subnet routing and security group rules.

Public accessibility alone does not guarantee that the database is reachable from the internet.

For production-style architectures, direct public database access should generally be avoided.

### Security Groups

RDS security groups control inbound and outbound network traffic associated with the database.

A recommended approach is to allow inbound database traffic only from the application server's security group.

Example:

| Database Engine | Default Port |
|---|---:|
| PostgreSQL | 5432 |
| MySQL | 3306 |
| MariaDB | 3306 |
| Microsoft SQL Server | 1433 |
| Oracle | 1521 |
| IBM Db2 | 50000 |

Ports may vary depending on configuration.

### Application-to-RDS Connection

An application typically requires:
- RDS endpoint
- Database port
- Database name
- Username
- Password or supported authentication method
- Network access through the VPC and security groups

Credentials should be stored securely and should not be committed to source control.

---

## 5. High Availability and Scaling

### Multi-AZ Deployment

Multi-AZ deployments improve database availability by maintaining a standby database in another Availability Zone.

In the event of certain infrastructure or database failures, RDS can fail over to the standby.

Key characteristics:
- Designed for high availability and failover
- Supports resilience against certain Availability Zone failures
- Uses a standby database for recovery
- Does not primarily serve as a read-scaling mechanism

Multi-AZ configuration can increase cost because additional database resources are maintained.

### Read Replicas

Read replicas provide additional database instances that can serve read traffic.

They are useful when:
- Read workloads are increasing
- Reporting queries affect application performance
- Read-heavy applications need additional database capacity

Read replicas are not the same as Multi-AZ standby databases.

| Feature | Multi-AZ | Read Replica |
|---|---|---|
| Primary purpose | High availability | Read scaling |
| Main use | Failover | Distributing read workloads |
| Application read traffic | Typically uses primary endpoint | Can use replica endpoint |
| Replication behavior | Designed for managed HA | Replication characteristics depend on engine and configuration |

Replication behavior and promotion options vary by engine and deployment type.

---

## 6. Backups and Recovery

Database backups are essential for protecting against accidental deletion, application errors, and data corruption.

### Automated Backups

RDS automated backups can support:
- Database backup retention
- Transaction log preservation where supported
- Point-in-time recovery
- Restoration to a new DB instance

Backup retention and recovery capabilities depend on engine and configuration.

### Manual Snapshots

Manual snapshots are user-initiated backups that can be retained beyond the automated backup retention window.

They can be useful before:
- Major database changes
- Application releases
- Database migrations
- Configuration updates
- Decommissioning a database

### Point-in-Time Recovery

Point-in-time recovery allows a database to be restored to a supported point within its backup retention period.

This can help recover from accidental data modification or deletion.

### Recovery Planning

A database recovery plan should define:
- Backup frequency
- Backup retention
- Recovery Point Objective (RPO)
- Recovery Time Objective (RTO)
- Restoration procedure
- Validation process
- Backup access permissions

A backup strategy should be tested through actual restoration exercises.

---

## 7. Database Security

### Encryption at Rest

RDS supports encryption at rest for supported configurations using AWS Key Management Service (AWS KMS).

Encryption can protect database storage, automated backups, snapshots, and other supported database artifacts.

Encryption choices should be considered when creating the database because changing encryption configuration later may require migration or restoration workflows.

### Encryption in Transit

Applications can use TLS to encrypt connections between the application and the database.

Clients should be configured to validate certificates and use the database engine's supported secure connection settings.

### Authentication

Database access may use:
- Database-native usernames and passwords
- IAM database authentication for supported engines and configurations

Authentication mechanisms should be selected based on application requirements and security policy.

### Secrets Management

Database credentials should not be hardcoded into application source code.

Recommended approaches include:
- AWS Secrets Manager
- Secure environment configuration
- Restricted access to secret values
- Credential rotation where supported and appropriate

### Least Privilege

Database users should receive only the permissions required for their workload.

Examples:
- Application users receive permissions required for application operations.
- Reporting users receive read-only access where appropriate.
- Administrative users are restricted to trusted operators.

---

## 8. Monitoring and Performance

Amazon RDS integrates with Amazon CloudWatch for monitoring database metrics.

Common metrics include:
- CPU utilization
- Database connections
- Freeable memory
- Free storage space
- Read and write IOPS
- Read and write latency
- Network throughput

Metrics and available monitoring options depend on engine, instance class, and configuration.

### Enhanced Monitoring

Enhanced Monitoring provides more detailed operating-system-level metrics for supported RDS configurations.

It can help investigate resource usage beyond standard database-level CloudWatch metrics.

### Performance Insights / Database Insights

AWS database performance analysis features can help identify database load, expensive queries, and performance bottlenecks.

The available capabilities, naming, and retention options depend on engine, configuration, and AWS service updates.

### Monitoring Strategy

A practical database monitoring strategy should track:
- CPU and memory pressure
- Database connection utilization
- Storage capacity
- Query latency
- Read and write performance
- Database availability
- Backup and maintenance status
- Application errors related to database connectivity

CloudWatch alarms can notify operators when important metrics cross defined thresholds.

---

## 9. Common RDS Troubleshooting

### Connection Timeout

Possible causes:
- RDS security group does not allow application traffic
- Incorrect subnet or routing configuration
- Application and database are in incompatible network paths
- Database endpoint or port is incorrect
- Network ACL rules block traffic

Troubleshooting:
1. Verify the RDS endpoint and port.
2. Confirm the application is running in the expected VPC.
3. Check the RDS security group's inbound rules.
4. Confirm the source security group is correct.
5. Review subnet routing and network ACLs.
6. Test connectivity from the application host.

### Authentication Failure

Possible causes:
- Incorrect username or password
- Wrong database name
- Database user lacks required permissions
- Authentication method is misconfigured
- Credentials have changed but the application still uses old values

Troubleshooting:
1. Verify the database endpoint.
2. Confirm the username and database name.
3. Check the current secret or credential configuration.
4. Validate the database user's permissions.
5. Review application and database logs.

### High CPU Utilization

Possible causes:
- Expensive queries
- Missing or ineffective indexes
- Excessive concurrent requests
- Inefficient application logic
- Instance capacity limitations

Troubleshooting:
1. Review CloudWatch CPU metrics.
2. Investigate database load and query performance.
3. Identify expensive queries.
4. Check indexes and query plans.
5. Review connection pooling and application workload.
6. Evaluate instance sizing if required.

### Low Free Storage

Possible causes:
- Database growth
- Large indexes or tables
- Excessive log generation
- Temporary files
- Unexpected application data volume

Troubleshooting:
1. Review free storage metrics.
2. Identify large tables and indexes.
3. Check database logs and storage usage.
4. Review storage autoscaling configuration if supported.
5. Plan storage expansion before capacity becomes critical.

### Too Many Database Connections

Possible causes:
- Application opens connections without releasing them
- Excessive application instances
- Missing connection pooling
- Database connection limits reached

Troubleshooting:
1. Review database connection metrics.
2. Check application connection pool settings.
3. Inspect connection leaks.
4. Reduce unnecessary concurrent connections.
5. Evaluate database capacity and connection management options.

---

## 10. RDS Best Practices

- Deploy databases in private subnets where practical.
- Restrict database access to authorized application resources.
- Avoid opening database ports to unrestricted internet sources.
- Use encryption at rest and TLS in transit where supported and required.
- Store credentials in a secure secrets-management system.
- Apply least-privilege permissions.
- Enable automated backups and define retention.
- Create snapshots before significant changes.
- Test database restoration procedures.
- Monitor CPU, connections, storage, and latency.
- Review query performance and indexing.
- Use Multi-AZ where availability requirements justify it.
- Use read replicas where supported and appropriate for read scaling.
- Keep database engines and configurations maintained.
- Review AWS costs and database sizing regularly.

---

## 11. Interview Questions

### What is Amazon RDS?

Amazon RDS is an AWS managed relational database service that simplifies database provisioning, maintenance, backups, monitoring, and availability management.

### What is the difference between RDS and a database installed on EC2?

With a database installed on EC2, the operator manages the database software, operating system, patching, backup configuration, and much of the infrastructure administration.

RDS automates many database administration tasks while still allowing users to configure supported database settings and access controls.

### What is Multi-AZ in RDS?

Multi-AZ is an availability configuration designed to support managed failover to a standby database in another Availability Zone.

### What is an RDS Read Replica?

A read replica is an additional database instance that can serve read workloads, helping distribute read traffic and reduce pressure on the primary database.

### Does Multi-AZ automatically scale read traffic?

No. Multi-AZ is primarily an availability and failover feature, not a read-scaling solution.

### Why should an RDS database usually be private?

A private database limits direct exposure to the public internet and allows database access to be restricted to approved application and administration paths.

### What is point-in-time recovery?

Point-in-time recovery allows restoration to a supported point in time within the available backup retention period.

### How does EC2 connect to RDS?

An application on EC2 connects using the RDS endpoint, database port, database name, and authentication credentials. The network and security group configuration must permit the connection.

---

## 12. Integration with the AWS Secure Monitored Infrastructure Project

The project will use Amazon RDS as the managed relational database layer.

Planned integration:

1. Provision an RDS database in the project's VPC.
2. Configure the database to avoid unnecessary public exposure.
3. Create or configure a database security group.
4. Permit database traffic only from the authorized application security group.
5. Configure database credentials using a secure method.
6. Connect the EC2 application to RDS.
7. Test database connectivity and application operations.
8. Configure backups and appropriate retention.
9. Enable CloudWatch monitoring and selected alarms.
10. Document database configuration and troubleshooting evidence.

### Planned Architecture

```text
Internet
   |
CloudFront
   |
AWS WAF
   |
EC2 Application
   |
Private VPC Connection
   |
Amazon RDS Database
```

The exact request flow and service placement will depend on the implemented CloudFront origin, WAF association, application design, and VPC configuration.

### Planned Validation

- Application can connect to RDS.
- Database is not unnecessarily exposed to the public internet.
- Security group rules restrict database access.
- Application can perform expected database operations.
- Database backups are configured.
- CloudWatch metrics are available.
- Database connectivity failures can be diagnosed.
- AWS resources are reviewed and cleaned up after testing.

---

## 13. Project Status

**Status:** Theory and design documentation

**Next Steps:**
- Provision an RDS database.
- Configure VPC networking and database security.
- Connect the EC2 application to RDS.
- Validate database operations.
- Configure monitoring and backups.
- Document implementation and troubleshooting evidence.

**Environment:** AWS Cloud

**Related Services:**
- Amazon EC2
- Amazon VPC
- Amazon CloudWatch
- Amazon CloudFront
- AWS WAF
- AWS KMS
- AWS Secrets Manager

