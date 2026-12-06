# Amazon EC2 — Compute Infrastructure

## Overview

Amazon Elastic Compute Cloud (Amazon EC2) is an AWS service that provides scalable virtual computing resources in the cloud.

EC2 allows infrastructure to be provisioned on demand without purchasing or maintaining physical servers. It supports a wide range of operating systems, workloads, instance configurations, and networking options.

EC2 is commonly used for application hosting, web servers, development environments, backend services, automation, and infrastructure workloads.

## Problem and Solution

### Problem

Running applications on physical infrastructure requires hardware procurement, capacity planning, server maintenance, and manual resource allocation.

Infrastructure also needs to accommodate changing workloads while maintaining availability, security, and operational visibility.

### Solution

Amazon EC2 provides virtual server instances that can be provisioned, configured, monitored, scaled, and terminated through AWS.

The service supports configurable compute capacity, persistent storage, network connectivity, access controls, and integration with other AWS services.

## Core EC2 Components

| Component | Description |
|---|---|
| EC2 Instance | Virtual server running an operating system and workload |
| AMI | Amazon Machine Image used as a template to launch instances |
| Instance Type | Defines compute capacity, memory, networking, and hardware characteristics |
| Key Pair | Cryptographic credentials used for supported instance authentication methods |
| Security Group | Stateful virtual firewall controlling instance network traffic |
| EBS | Persistent block storage used by EC2 instances |
| Instance Store | Temporary local storage available on supported instance types |
| Elastic IP | Static public IPv4 address allocated through AWS |
| IAM Role | Provides temporary AWS credentials and permissions to applications running on an instance |
| User Data | Startup configuration or scripts executed during instance initialization |
| Elastic Network Interface | Virtual network interface associated with an EC2 instance |

## EC2 Architecture

An EC2 instance operates within an AWS Region and Availability Zone and is connected to a Virtual Private Cloud (VPC).

Its networking configuration includes a subnet, network interface, private IP address, security group, and optionally public connectivity.

The instance can access other AWS services through appropriate network paths and IAM permissions.

## Instance Types

EC2 instance types define the hardware resources and performance characteristics available to a workload.

### General Purpose

Balanced compute, memory, and networking resources.

Common use cases:
- Web servers
- Application servers
- Development environments
- Small and medium workloads

### Compute Optimized

Higher compute capacity relative to memory.

Common use cases:
- CPU-intensive applications
- Batch processing
- High-performance application workloads

### Memory Optimized

Designed for workloads requiring larger amounts of memory.

Common use cases:
- In-memory databases
- Memory-intensive application processing
- Analytics workloads

### Storage Optimized

Designed for workloads requiring high storage throughput, IOPS, or low-latency local storage.

Common use cases:
- Data processing
- Storage-intensive workloads
- Large-scale application data processing

### Accelerated Computing

Uses specialized hardware such as GPUs or other accelerators.

Common use cases:
- Machine learning
- Graphics processing
- Specialized compute workloads

## AMI — Amazon Machine Image

An AMI provides the information required to launch an EC2 instance.

It typically includes:

- Operating system
- Root volume configuration
- Software and configuration
- Launch permissions
- Block device mappings

AMI categories include:

- AWS-provided images
- Marketplace images
- Custom images created from existing environments

AMI selection determines the initial operating system and software environment of an instance.

## EC2 Instance Lifecycle

### Pending

The instance is being provisioned and prepared for launch.

### Running

The instance is active and can execute workloads.

### Stopping

The instance is transitioning to a powered-off state.

### Stopped

The instance is powered off and can generally be started again.

### Shutting Down

The operating system is shutting down.

### Terminated

The instance has been permanently removed and cannot be restarted.

Instance termination behavior depends on configured storage and termination protection settings.

## EC2 Storage

### Amazon EBS

Amazon Elastic Block Store provides persistent block storage for EC2.

EBS volumes can retain data independently of the lifetime of an instance, subject to volume configuration and deletion policies.

Common EBS volume characteristics include:

- Volume capacity
- Performance and throughput
- IOPS
- Encryption
- Snapshot support
- Attachment configuration

Common use cases include operating system disks, application storage, and database storage.

### Instance Store

Instance store provides local storage attached to supported EC2 hardware.

It is generally temporary and data persistence depends on the instance lifecycle and hardware behavior.

It is suitable for temporary files, caches, and workloads that can tolerate data loss.

## EC2 Networking

EC2 instances operate within a VPC.

Networking components include:

- VPC
- Subnets
- Route tables
- Internet Gateway
- NAT Gateway
- Security Groups
- Network ACLs
- Elastic Network Interfaces
- Private and public IP addresses

### Public Subnet

A subnet is considered public when its route table provides a route to an Internet Gateway.

Public IP addressing and appropriate security controls are also needed for direct internet communication with an instance.

### Private Subnet

A private subnet does not provide direct inbound internet connectivity through an Internet Gateway route.

Private resources may access external services through controlled outbound paths such as a NAT Gateway or other configured networking solutions.

## Security Groups

Security Groups act as virtual firewalls associated with EC2 network interfaces.

They control inbound and outbound traffic using rules based on protocols, ports, and source or destination definitions.

Important characteristics:

- Stateful traffic filtering
- Allow rules only
- Rules can reference other security groups
- Applied at the network interface level
- Changes generally take effect without restarting the instance

Example configuration for a public web server:

| Protocol | Port | Source | Purpose |
|---|---|---|---|
| TCP | 80 | 0.0.0.0/0 | HTTP |
| TCP | 443 | 0.0.0.0/0 | HTTPS |
| TCP | 22 | Trusted IP only | SSH administration |

SSH should not be exposed broadly when restricted administrative access is possible.

## IAM Roles for EC2

IAM roles allow applications running on EC2 to access AWS services without embedding long-lived credentials in configuration files.

An instance profile makes the assigned role available to the instance.

Examples include:

- Reading objects from Amazon S3
- Sending logs to CloudWatch
- Retrieving authorized configuration from AWS services

Permissions should follow the principle of least privilege.

## EC2 User Data

EC2 User Data supports startup scripts and configuration tasks during instance initialization.

Typical uses include:

- Installing packages
- Configuring application dependencies
- Starting services
- Preparing application directories
- Setting up basic server configuration

User Data should not be used to expose secrets or sensitive credentials.

## EC2 Monitoring

Amazon CloudWatch provides monitoring capabilities for EC2.

Default metrics include:

- CPU Utilization
- Network In
- Network Out
- Network Packets In
- Network Packets Out
- Status Check Failed

Additional operating system metrics such as memory utilization, filesystem usage, and disk usage require suitable instrumentation, such as the CloudWatch Agent.

## EC2 Scaling and Availability

EC2 infrastructure can be expanded or made more resilient using additional AWS services.

### Auto Scaling

Amazon EC2 Auto Scaling adjusts instance capacity according to configured scaling policies and conditions.

### Elastic Load Balancing

Elastic Load Balancing distributes traffic across configured targets.

### Multi-AZ Architecture

Deploying resources across multiple Availability Zones can improve resilience and reduce the impact of individual infrastructure failures.

These services can be combined to create scalable and highly available application infrastructure.

## Common EC2 Use Cases

- Hosting web applications
- Running backend APIs
- Deploying Linux application servers
- Hosting development and testing environments
- Running scheduled automation
- Supporting CI/CD workloads
- Processing data and application jobs

## Troubleshooting Scenarios

### Instance Is Running but Application Is Unreachable

Potential causes:

- Security group does not allow the application port
- Incorrect subnet routing
- Missing Internet Gateway route
- Instance has no suitable public IP
- Application service is not running
- Operating system firewall blocks traffic

### SSH Connection Fails

Potential causes:

- Incorrect private key
- Incorrect username
- Security group blocks port 22
- Instance lacks public connectivity
- Incorrect route configuration
- SSH service is unavailable

### Instance Status Check Failure

Potential causes:

- Operating system boot issues
- Networking problems
- Resource exhaustion
- Underlying AWS infrastructure issues

### Application Is Slow

Potential causes:

- CPU saturation
- Memory pressure
- Storage performance limitations
- Network bottlenecks
- Application-level issues
- Database latency

CloudWatch metrics, system logs, and application logs can help identify the cause.

## EC2 Best Practices

- Select instance types according to workload requirements
- Use IAM roles instead of embedded credentials
- Restrict administrative access
- Apply security group rules according to least privilege
- Encrypt sensitive EBS volumes
- Use private subnets for internal resources where appropriate
- Monitor infrastructure health and resource utilization
- Maintain backups and snapshots when needed
- Use Auto Scaling and load balancing for suitable production workloads
- Review AWS costs and terminate unused resources
- Document deployment and troubleshooting procedures

## Interview Questions

### 1. What is Amazon EC2?

Amazon EC2 is an AWS service that provides scalable virtual computing capacity for running applications and workloads.

### 2. What is the difference between an AMI and an instance?

An AMI is a template used to launch a server. An instance is the running virtual server created from that template.

### 3. What is a Security Group?

A Security Group is a stateful virtual firewall that controls inbound and outbound traffic for associated EC2 network interfaces.

### 4. What is the difference between EBS and Instance Store?

EBS provides persistent block storage, while Instance Store provides local storage whose persistence depends on the instance lifecycle and hardware.

### 5. What happens when an EC2 instance is stopped?

The instance is powered off and can generally be restarted. Compute charges stop for supported instance billing models, but attached storage and other resources may continue generating charges.

### 6. How can an EC2 instance access Amazon S3 securely?

Assign an IAM role to the EC2 instance with the required S3 permissions and use the AWS SDK or CLI with the provided temporary credentials.

### 7. How can EC2 instances scale automatically?

Amazon EC2 Auto Scaling can adjust instance capacity based on configured scaling policies, schedules, or monitoring conditions.

### 8. How do you troubleshoot an unreachable EC2 web server?

Check instance status, security group rules, subnet routing, public IP configuration, operating system firewall, application service status, and relevant logs.

## Project Integration

Amazon EC2 will provide the application hosting layer in the AWS Secure and Monitored Web Infrastructure project.

The implementation will include:

- Ubuntu Server deployment
- Application hosting
- Security group configuration
- SSH administration
- CloudWatch monitoring
- IAM role integration
- Application connectivity with Amazon RDS
- CloudFront and AWS WAF integration

## Documentation Status

This document covers EC2 concepts, architecture, networking, storage, security, monitoring, and troubleshooting.

Hands-on deployment configuration, testing, and implementation evidence will be added as the project progresses.
