# Amazon RDS — Database Management and High Availability

## 1. Overview

Amazon Relational Database Service (Amazon RDS) is a managed AWS service for deploying, operating, and scaling relational databases in the cloud.

RDS simplifies database administration by managing routine infrastructure tasks such as provisioning, backups, patching, monitoring, and supported database recovery operations.

### Problem

Operating a production database manually requires database installation, server maintenance, backups, security configuration, availability planning, and ongoing monitoring.

These responsibilities increase operational overhead and can introduce risks involving downtime, data loss, and misconfiguration.

### Solution

Amazon RDS provides managed database infrastructure with configurable compute, storage, networking, security, backups, and availability features.

It allows application teams to focus more on application development and database operations instead of maintaining the underlying database server infrastructure.

---

## 2. Supported Database Engines

Amazon RDS supports several relational database engines.

| Engine | Common Use |
|---|---|
| MySQL | Web applications and general-purpose relational databases |
| PostgreSQL | Applications requiring advanced SQL features and extensibility |
| MariaDB | Applications using the MariaDB relational database engine |
| Microsoft SQL Server | Microsoft-based enterprise applications |
| Oracle | Enterprise systems using Oracle Database |
| IBM Db2 | Enterprise database workloads |

Amazon Aurora is a separate AWS-managed relational database engine compatible with MySQL and PostgreSQL.

Engine features, supported versions, and availability vary by deployment configuration.

---

## 3. Core RDS Components

### DB Instance

A DB instance provides the compute resources and database environment used to run a relational database.

It includes:

- Database engine
- CPU and memory capacity
- Configurable storage
- Network connectivity
- Database endpoint
- Monitoring and maintenance configuration

### Storage

RDS storage holds database files, tables, indexes, transaction logs, and other database information.

Storage configuration depends on the engine and workload.

Common storage considerations include:

- Capacity
- IOPS
- Throughput
- Storage performance
- Automatic storage scaling where supported
- Backup storage

### DB Subnet Group

A DB subnet group identifies the subnets RDS can use within a VPC.

For production deployments, subnet groups commonly include private subnets across multiple Availability Zones.

### Security Groups

RDS security groups control network access to database instances.

They define which resources can establish connections to the database.

### Database Endpoint

The database endpoint is the DNS address used by applications and database clients to connect to the RDS instance.

Applications should use the endpoint rather than relying on a database instance's underlying IP address.

---

## 4. RDS Architecture

A common secure application architecture uses EC2 for the application layer and RDS for persistent database storage.

```text
Internet
   |
CloudFront
   |
AWS WAF
   |
Application Load Balancer
   |
EC2 Application
   |
Private RDS Database
```

The application communicates with the database through its private network connection.

The database should not be directly accessible from the public internet.

For a small lab, an EC2 instance may host the application without an Application Load Balancer. Additional components should only be included when they are actually implemented.

---

## 5. Public and Private Database Access

### Publicly Accessible Database

A publicly accessible RDS instance may receive a public network address.

This does not automatically make it reachable from the internet. Routing and security group rules must also allow access.

Public access increases exposure and should be avoided unless there is a specific requirement and appropriate protection.

### Private Database

A private RDS deployment uses private networking and is not directly exposed to the public internet.

A typical setup allows:

- Application access from EC2
- Database traffic through restricted security group rules
- Administrative access through approved private connectivity
- Database isolation from public-facing application components

**Recommended practice:** Keep the database private and permit only the application resources that require database access.

---

## 6. RDS Security

### VPC Security Groups

A database security group should permit inbound connections only from approved application resources.

Example:

| Database Engine | Default Port |
|---|---:|
| PostgreSQL | 5432 |
| MySQL | 3306 |
| MariaDB | 3306 |
| SQL Server | 1433 |
| Oracle | 1521 |

Ports may vary based on configuration.

Avoid allowing database access from `0.0.0.0/0`.

### Encryption at Rest

RDS supports encryption at rest using AWS Key Management Service (AWS KMS).

Encryption can protect database storage, supported backups, snapshots, and other associated resources.

Encryption configuration should be considered during initial database creation because changing encryption later may require migration or snapshot-based recreation.

### Encryption in Transit

Database connections can use TLS to protect data transmitted between applications and the database.

Applications should validate database certificates when configuring secure connections.

### Database Credentials

Database credentials should not be stored directly in:

- Public GitHub repositories
- Application source code
- Docker images
- Plain-text configuration files

AWS Secrets Manager or another approved secrets-management approach can be used to store and manage credentials.

IAM database authentication is supported for certain engines and configurations.

---

## 7. High Availability and Scaling

### Multi-AZ Deployment

Multi-AZ deployments provide high availability by maintaining a standby database in another Availability Zone for supported configurations.

When a failure occurs, RDS can initiate a failover to the standby instance.

Benefits include:

- Improved database availability
- Cross-AZ redundancy
- Managed failover
- Reduced dependence on a single Availability Zone

**Important:** Traditional Multi-AZ standby deployments primarily provide high availability and failover, not read-scaling capacity.

### Read Replicas

Read replicas provide additional database copies that can serve read traffic.

They can help:

- Reduce read load on the primary database
- Support reporting workloads
- Improve read scalability
- Separate certain read-heavy operations from transactional workloads

Read replica support and replication behavior vary by engine.

### Vertical Scaling

An RDS DB instance can be scaled by changing its instance class to provide additional CPU and memory capacity.

Scaling may require a modification window or cause downtime depending on the configuration.

### Storage Scaling

Supported RDS configurations can increase storage capacity as database requirements grow.

Storage performance and scaling limits depend on the selected engine and storage type.

---

## 8. Backups and Recovery

### Automated Backups

Automated backups allow RDS to retain database backups and transaction logs according to the configured retention period.

They support point-in-time recovery within the available backup window.

### Manual Snapshots

Manual snapshots are user-initiated database backups.

They can be retained beyond the automated backup retention period and used to restore a database.

### Point-in-Time Recovery

Point-in-time recovery allows restoration to a supported time within the backup retention window.

It can help recover from:

- Accidental data deletion
- Incorrect database updates
- Application errors that modify data
- Certain database corruption scenarios

### Recovery Planning

Backup configuration should include:

- Backup retention
- Recovery requirements
- Snapshot management
- Restoration testing
- Data retention policies
- Recovery Point Objective (RPO)
- Recovery Time Objective (RTO)

A backup is only useful if the restoration process has been validated.

---

## 9. Monitoring and Performance

Amazon RDS integrates with Amazon CloudWatch for monitoring database performance and health.

Important metrics include:

- CPU utilization
- Freeable memory
- Database connections
- Free storage space
- Read and write IOPS
- Read and write latency
- Network throughput
- Storage queue depth

### Performance Monitoring

Database performance can be affected by:

- Inefficient SQL queries
- Missing indexes
- High connection counts
- Insufficient memory
- Storage bottlenecks
- Lock contention
- Excessive application requests

Performance Insights and AWS's evolving database monitoring capabilities can help identify database load patterns and performance bottlenecks. Available features depend on engine, configuration, and AWS service updates.

### CloudWatch Alarms

CloudWatch alarms can notify administrators when database metrics exceed defined thresholds.

Examples include:

- High CPU utilization
- Low free storage
- Excessive database connections
- High read or write latency

Alarm thresholds should be selected based on actual workload behavior.

---

## 10. Connecting EC2 to RDS

A typical application connection requires:

1. An EC2 instance running the application.
2. An RDS instance deployed in the appropriate VPC.
3. Network routing that allows the application to reach the database.
4. A database security group allowing inbound traffic from the EC2 security group.
5. The correct database endpoint and port.
6. Valid database credentials.
7. A compatible database driver.
8. Application configuration that securely stores connection details.

### Example Connection Configuration

```text
DB_HOST=<RDS endpoint>
DB_PORT=5432
DB_NAME=<database name>
DB_USER=<database user>
DB_PASSWORD=<securely managed password>
```

The example uses PostgreSQL's default port.

Do not commit actual credentials or sensitive endpoints into public source code.

---

## 11. Common Troubleshooting

### EC2 Cannot Connect to RDS

Check:

- EC2 and RDS VPC configuration
- Subnet and route configuration
- Database security group inbound rules
- EC2 security group identity
- Database endpoint and port
- Database availability
- DNS resolution
- Network ACLs, if configured restrictively

### Authentication Failure

Check:

- Database username
- Password or authentication method
- Database permissions
- Database name
- Credential rotation
- Connection configuration

### High Database CPU

Investigate:

- Expensive SQL queries
- Missing or inefficient indexes
- High request volume
- Long-running transactions
- Resource capacity
- Query execution plans

### Too Many Connections

Investigate:

- Application connection pooling
- Connection leaks
- Excessive concurrent requests
- Database connection limits
- Idle connections
- Application retry behavior

### Low Free Storage

Investigate:

- Database growth
- Transaction logs
- Temporary files
- Backup and maintenance behavior
- Storage scaling configuration

---

## 12. RDS Best Practices

- Deploy production databases in private subnets.
- Restrict database access to approved application resources.
- Use encryption at rest and TLS where appropriate.
- Store credentials securely.
- Enable backups and configure retention.
- Test restoration procedures.
- Monitor database health with CloudWatch.
- Configure alerts for capacity and performance risks.
- Use Multi-AZ deployments when high availability is required.
- Use read replicas for supported read-heavy workloads.
- Apply least-privilege access controls.
- Review database maintenance and patching plans.
- Avoid exposing database ports publicly.
- Monitor costs and remove unused database resources.

---

## 13. Interview Questions

### What is Amazon RDS?

Amazon RDS is a managed relational database service that simplifies database provisioning, maintenance, backups, monitoring, and supported recovery operations.

### What is the difference between Multi-AZ and Read Replicas?

Multi-AZ deployments primarily improve availability and failover.

Read replicas primarily provide additional read capacity and help scale read-heavy workloads.

### Why should RDS be deployed in private subnets?

Private subnets reduce direct public exposure and allow database access to be controlled through internal networking and security groups.

### What is a DB subnet group?

A DB subnet group identifies the subnets RDS can use within a VPC for database deployment and networking.

### How does EC2 connect to RDS securely?

EC2 connects through the database endpoint using the configured database port. The RDS security group permits inbound connections from the EC2 security group, and credentials are managed securely.

### What is point-in-time recovery?

Point-in-time recovery restores a database to a supported point in time using available automated backups and transaction logs.

### How can RDS performance be monitored?

CloudWatch metrics, database monitoring tools, query analysis, and performance diagnostics can be used to identify resource pressure and database bottlenecks.

---

## 14. Integration with This Project

Amazon RDS will provide the managed relational database layer for the AWS Secure Monitored Infrastructure project.

Planned implementation:

- Create a database instance in the project VPC.
- Use private subnet placement where supported by the selected configuration.
- Configure database security groups.
- Restrict inbound access to the application tier.
- Configure database credentials securely.
- Connect the application hosted on EC2 to RDS.
- Enable backups and define retention.
- Configure CloudWatch database monitoring.
- Validate application connectivity.
- Test database access restrictions.
- Document troubleshooting and recovery procedures.
- Capture implementation screenshots.

The final architecture and documentation will reflect the resources actually deployed and tested.

---

## 15. Status

**Documentation:** Completed

**Implementation:** Planned

**Next Steps:**
- Review CloudFront theory.
- Review AWS WAF theory.
- Build the integrated AWS infrastructure.
- Validate connectivity, security, and monitoring.
- Document results and troubleshooting.

**Cost Consideration:** RDS instances, storage, backups, and related resources may incur charges. Review AWS pricing and clean up lab resources when they are no longer needed.
