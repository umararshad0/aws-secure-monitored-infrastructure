# AWS Secure and Monitored Web Infrastructure

A hands-on AWS infrastructure project covering compute, monitoring, managed databases, content delivery, and web application security using Amazon EC2, Amazon CloudWatch, Amazon RDS, Amazon CloudFront, and AWS WAF.

## Project Overview

This project focuses on designing and implementing a secure, monitored web infrastructure on Amazon Web Services (AWS).

The infrastructure combines application hosting, database management, traffic delivery, web security, and operational monitoring to demonstrate how core AWS services work together in a practical deployment.

## Problem Statement

Hosting a web application requires more than running an application server.

Infrastructure must provide:

- Reliable application hosting
- Secure database connectivity
- Efficient content delivery
- Protection against malicious web traffic
- Infrastructure and application monitoring
- Visibility into operational issues

This project addresses these requirements through an integrated AWS architecture.

## Solution

The proposed infrastructure uses:

- **Amazon EC2** to host the application server
- **Amazon RDS** to provide managed relational database services
- **Amazon CloudFront** to deliver application content through a content delivery network
- **AWS WAF** to inspect and filter incoming web requests
- **Amazon CloudWatch** to collect metrics, monitor logs, and configure alarms

The project includes architecture documentation, service configuration, implementation evidence, and troubleshooting notes.

## Architecture

The planned request flow is:

```text
                  Users
                    |
                    v
               CloudFront
                    |
                    v
                  AWS WAF
                    |
                    v
              Application EC2
                    |
                    v
                Amazon RDS

       CloudWatch monitors infrastructure
       and collects configured metrics and logs
```

The final architecture and request flow will be refined during implementation.

## AWS Services

| Service | Purpose |
|---|---|
| Amazon EC2 | Application hosting and compute infrastructure |
| Amazon CloudWatch | Metrics, logs, monitoring, and alarms |
| Amazon RDS | Managed relational database |
| Amazon CloudFront | Content delivery and caching |
| AWS WAF | Web application traffic filtering and protection |

## Project Objectives

- Deploy an application on Amazon EC2
- Understand AWS infrastructure monitoring
- Configure CloudWatch metrics and alarms
- Integrate Linux system logs with CloudWatch
- Deploy and configure an Amazon RDS database
- Establish secure application-to-database connectivity
- Configure CloudFront distribution and caching
- Implement AWS WAF rules and managed protections
- Test application availability and security controls
- Document infrastructure configuration and troubleshooting

## Implementation Roadmap

| Phase | Module | Status |
|---|---|---|
| 01 | AWS Architecture and Service Fundamentals | In Progress |
| 02 | Amazon EC2 Deployment | Planned |
| 03 | Amazon CloudWatch Monitoring | Planned |
| 04 | Amazon RDS Integration | Planned |
| 05 | Amazon CloudFront Configuration | Planned |
| 06 | AWS WAF Security Configuration | Planned |
| 07 | Integrated Infrastructure Testing | Planned |
| 08 | Documentation and Architecture Diagrams | Planned |

## Security Considerations

- Apply least-privilege IAM permissions
- Restrict SSH access to trusted sources
- Use security groups to control network traffic
- Keep database access private where possible
- Avoid exposing database ports to the public internet
- Use HTTPS for application traffic
- Apply AWS WAF managed rules and request filtering
- Monitor infrastructure activity and application logs
- Avoid committing credentials, private keys, or sensitive configuration files

## Monitoring and Observability

Amazon CloudWatch will be used to monitor infrastructure health and operational activity.

Planned monitoring includes:

- EC2 CPU utilization
- EC2 instance status checks
- Network traffic metrics
- RDS performance metrics
- Application and system logs
- CloudWatch alarms
- Infrastructure monitoring dashboards

## Testing and Validation

The project will include validation of:

- Application accessibility
- EC2 instance health
- Database connectivity
- CloudFront distribution behavior
- HTTPS configuration
- WAF rule enforcement
- CloudWatch metric collection
- Alarm state transitions
- Log ingestion and troubleshooting

## Documentation

Project documentation will include:

- AWS architecture diagrams
- Service configuration guides
- Implementation steps
- Screenshots of completed configurations
- Testing and validation evidence
- Troubleshooting scenarios
- Infrastructure cleanup procedures

## Cost Management

AWS resources will be provisioned with cost awareness.

The implementation will consider:

- EC2 instance and storage costs
- RDS instance and storage costs
- Public IPv4 charges
- CloudWatch metrics, logs, alarms, and dashboards
- CloudFront request and data transfer charges
- AWS WAF request processing and rule costs

Resources will be reviewed and cleaned up after lab sessions to avoid unnecessary ongoing charges.

## Environment

| Component | Platform |
|---|---|
| Cloud Provider | Amazon Web Services |
| Compute | Amazon EC2 |
| Monitoring | Amazon CloudWatch |
| Database | Amazon RDS |
| CDN | Amazon CloudFront |
| Web Security | AWS WAF |
| Operating System | Ubuntu Server Linux |
| Documentation | Markdown |
| Version Control | Git and GitHub |

## Project Status

Infrastructure design and service fundamentals are being documented.

Hands-on implementation, testing, and architecture validation will be added as the project progresses.

---

**Project:** AWS Secure and Monitored Web Infrastructure  
**Focus:** AWS Infrastructure, Monitoring, Security, and Deployment
