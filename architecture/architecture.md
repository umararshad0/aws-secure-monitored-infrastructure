# AWS Secure and Monitored Web Infrastructure

## Architecture Overview

This project demonstrates an AWS web infrastructure designed around application hosting, database management, web traffic delivery, security, and operational monitoring.

The architecture integrates Amazon EC2, Amazon RDS, Amazon CloudFront, AWS WAF, and Amazon CloudWatch.

## Architecture Components

| Component | AWS Service | Responsibility |
|---|---|---|
| Content Delivery | CloudFront | Distributes content and caches responses at edge locations |
| Web Security | AWS WAF | Inspects web requests and applies security rules |
| Application Layer | Amazon EC2 | Hosts and runs the web application |
| Database Layer | Amazon RDS | Provides managed relational database services |
| Monitoring Layer | CloudWatch | Collects metrics, logs, and monitoring information |

## Request Flow

1. A user sends an HTTP or HTTPS request to the application.
2. Amazon CloudFront receives the request and evaluates its cache.
3. Requests requiring origin access are forwarded according to the distribution configuration.
4. AWS WAF evaluates requests associated with the protected resource.
5. Approved requests reach the application hosted on EC2.
6. The application communicates with Amazon RDS through controlled network access.
7. CloudWatch collects configured infrastructure metrics and logs for monitoring and troubleshooting.

## Security Design

- Restrict EC2 administrative access through security groups.
- Keep the database in private subnets where practical.
- Allow database connections only from authorized application resources.
- Use HTTPS for application traffic.
- Apply AWS WAF managed rules and request filtering.
- Follow IAM least-privilege principles.
- Avoid exposing sensitive credentials in source code or repository documentation.

## Monitoring Design

CloudWatch will provide visibility into:

- EC2 CPU utilization
- EC2 status checks
- Network traffic
- RDS performance metrics
- System and application logs
- Alarm states
- Infrastructure health

## Implementation Plan

The architecture will be implemented in stages:

1. Deploy the application infrastructure on EC2.
2. Configure CloudWatch monitoring and alarms.
3. Provision RDS and establish secure database connectivity.
4. Configure CloudFront distribution and caching.
5. Deploy AWS WAF protections.
6. Validate connectivity, security, monitoring, and application behavior.
7. Document the final architecture and implementation evidence.

## Architecture Status

This document describes the planned architecture. Final configurations and implementation details will be updated as the project progresses.
