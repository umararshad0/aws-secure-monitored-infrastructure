# Amazon CloudWatch — Monitoring and Observability

## Overview

Amazon CloudWatch is an AWS monitoring and observability service that collects, analyzes, and visualizes operational data from AWS resources, applications, and supported environments.

CloudWatch helps infrastructure and application teams monitor resource utilization, identify performance issues, troubleshoot errors, configure alarms, and maintain operational visibility.

It integrates with AWS services such as Amazon EC2, Amazon RDS, Amazon Lambda, Elastic Load Balancing, and many others.

## Problem and Solution

### Problem

Running cloud infrastructure requires continuous visibility into resource utilization, application behavior, system health, and operational failures.

Without monitoring, administrators may not know when:

- CPU utilization becomes excessive
- Application response times increase
- Database performance deteriorates
- System logs contain repeated errors
- Infrastructure health checks fail
- Services experience unexpected behavior

### Solution

Amazon CloudWatch provides centralized monitoring capabilities through metrics, logs, alarms, dashboards, and related observability features.

It helps administrators detect operational issues, investigate failures, visualize system behavior, and respond to monitoring conditions.

## Core CloudWatch Components

| Component | Description |
|---|---|
| Metrics | Numerical measurements describing resource or application behavior |
| Namespaces | Logical containers that organize metrics by service or application |
| Dimensions | Name-value pairs used to identify and distinguish metric data |
| Statistics | Aggregations such as Average, Sum, Minimum, Maximum, and SampleCount |
| Period | Time interval over which metric data is aggregated |
| CloudWatch Logs | Centralized log collection, storage, querying, and analysis |
| Log Groups | Collections of log streams that share configuration and retention settings |
| Log Streams | Sequences of log events from a particular source |
| Alarms | Monitoring rules that evaluate metrics or other supported signals |
| Dashboards | Visual displays of metrics, alarms, and monitoring information |
| CloudWatch Agent | Software that collects operating system metrics and logs |
| SNS Integration | Sends notifications when configured alarm actions are triggered |

## CloudWatch Architecture

CloudWatch receives monitoring data from AWS services, applications, and configured external environments.

The collected data can be used to:

- Analyze infrastructure performance
- Visualize metrics
- Query logs
- Configure alarm conditions
- Trigger notification or automation actions
- Support troubleshooting and operational decisions

A typical monitoring workflow:

1. An EC2 instance runs an application.
2. AWS publishes supported EC2 metrics to CloudWatch.
3. A CloudWatch Alarm evaluates CPU utilization against a configured threshold.
4. CloudWatch changes the alarm state when the condition is met.
5. A configured alarm action can publish a notification through Amazon SNS.
6. An administrator investigates the issue using metrics and logs.

## CloudWatch Metrics

Metrics are numerical measurements collected over time.

They help describe resource utilization, performance, traffic, and application behavior.

### EC2 Metrics

Common default EC2 metrics include:

- CPUUtilization
- NetworkIn
- NetworkOut
- NetworkPacketsIn
- NetworkPacketsOut
- StatusCheckFailed
- StatusCheckFailed_Instance
- StatusCheckFailed_System

These metrics help identify performance conditions and infrastructure health issues.

### CPU Utilization

CPUUtilization represents the percentage of allocated EC2 compute processing capacity being used over a measurement interval.

High CPU utilization may indicate:

- Increased application traffic
- CPU-intensive operations
- Inefficient application code
- Resource limitations
- Background processing activity

### Network Metrics

NetworkIn and NetworkOut represent network traffic transferred to and from an EC2 instance.

These metrics help identify traffic patterns, unexpected changes in network activity, and potential bottlenecks.

### Default Monitoring and Detailed Monitoring

EC2 basic monitoring provides metrics at a standard five-minute interval.

Detailed monitoring provides one-minute metric granularity and incurs additional charges according to AWS pricing.

Metric availability and billing depend on the resource, configuration, and AWS service.

## Namespaces

A namespace organizes metrics within CloudWatch.

Examples:

- AWS/EC2
- AWS/RDS
- AWS/Lambda

AWS service namespaces help separate metrics belonging to different services.

Custom applications can also publish their own metrics under custom namespaces.

## Dimensions

Dimensions are name-value pairs that identify the specific resource or context associated with a metric.

For example, an EC2 metric may include:

- InstanceId
- ImageId
- InstanceType

Dimensions allow administrators to distinguish metric data associated with different resources.

## Metric Statistics

CloudWatch can aggregate metric data using statistics.

| Statistic | Description |
|---|---|
| Average | Average of the collected values |
| Sum | Total of the collected values |
| Minimum | Lowest recorded value |
| Maximum | Highest recorded value |
| SampleCount | Number of data points contributing to the statistic |

The appropriate statistic depends on the metric and monitoring requirement.

## CloudWatch Logs

CloudWatch Logs provides centralized log collection and analysis.

It supports logs from AWS services, applications, and configured environments.

### Log Groups

A Log Group organizes related log streams.

Log groups can be configured with:

- Retention periods
- Access controls
- Encryption settings
- Monitoring and analysis configuration

### Log Streams

A Log Stream contains log events from a particular source.

For example, a CloudWatch Log Group may contain separate streams associated with an EC2 instance or application process.

### Log Events

A log event contains a timestamp and log message.

Examples:

- Application startup messages
- Authentication failures
- System service errors
- HTTP request records
- Database connection errors

### Log Retention

CloudWatch Logs supports configurable retention periods.

Log data can be retained indefinitely or automatically expired according to the configured retention policy.

Retention configuration helps manage storage costs and operational requirements.

## CloudWatch Agent

The CloudWatch Agent is software installed on supported operating systems to collect system-level metrics and logs.

It can provide monitoring data that is not automatically available through standard EC2 metrics.

### Common System Metrics

- Memory utilization
- Swap utilization
- Disk usage
- Filesystem utilization
- Disk activity
- Additional operating system performance data

### Log Collection

The agent can collect configured log files and send them to CloudWatch Logs.

Examples include:

- System logs
- Application logs
- Web server logs
- Custom application output

### Agent Configuration

The CloudWatch Agent configuration defines:

- Metric collection settings
- Log file paths
- Log Group names
- Log Stream configuration
- Collection intervals
- Additional monitoring options

The agent requires appropriate permissions to publish monitoring data.

An EC2 IAM role is commonly used to authorize CloudWatch metric and log delivery.

## CloudWatch Alarms

CloudWatch Alarms evaluate configured monitoring conditions.

An alarm can monitor a metric or another supported signal and change state according to its evaluation.

### Alarm States

#### OK

The monitored condition is within the configured acceptable range.

#### ALARM

The configured condition has been met and the alarm is triggered.

#### INSUFFICIENT_DATA

CloudWatch does not have enough data to determine the alarm state.

### Alarm Configuration

Common configuration settings include:

- Metric
- Statistic
- Period
- Threshold
- Comparison operator
- Evaluation periods
- Datapoints to alarm
- Missing data treatment
- Alarm actions

### Example CPU Alarm

A monitoring requirement may be:

Trigger an alarm when average EC2 CPU utilization exceeds 80% for three consecutive five-minute evaluation periods.

This helps identify sustained high CPU utilization rather than triggering on every short-lived spike.

### Alarm Actions

Depending on the alarm type and configuration, actions may include:

- Sending notifications through Amazon SNS
- Triggering supported EC2 actions
- Invoking supported automation workflows

Alarm actions should be configured according to the operational requirements of the environment.

## Amazon SNS Integration

Amazon Simple Notification Service (SNS) can distribute notifications from CloudWatch alarms.

A typical workflow:

1. CloudWatch evaluates a metric.
2. An alarm enters ALARM state.
3. The configured action publishes a notification to an SNS topic.
4. SNS delivers the notification to subscribed endpoints.

Common endpoints include:

- Email
- SMS in supported regions and configurations
- AWS services
- Application integrations

Email subscriptions generally require confirmation before notifications are delivered.

## CloudWatch Dashboards

CloudWatch Dashboards provide a centralized visual representation of monitoring data.

Dashboards can include widgets for:

- Metric graphs
- Metric values
- Alarm status
- Logs and other supported monitoring information

### Example Infrastructure Dashboard

An EC2 monitoring dashboard may display:

- CPU utilization
- Network traffic
- Instance status checks
- Alarm states
- Memory utilization collected through the CloudWatch Agent
- Disk usage collected through the CloudWatch Agent

Dashboards help administrators observe infrastructure behavior without navigating individual resource pages.

## CloudWatch Log Insights

CloudWatch Logs Insights provides interactive log querying and analysis.

It can help investigate:

- Application errors
- Repeated failures
- Request patterns
- Authentication problems
- Error frequency
- Operational events

Example query:

```sql
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20
```

This query retrieves recent log events containing the text ERROR.

## EC2 and CloudWatch Integration

EC2 publishes supported infrastructure metrics automatically to CloudWatch.

Additional monitoring data can be collected using the CloudWatch Agent.

### Monitoring Workflow

1. Launch an EC2 instance.
2. Review default EC2 metrics in CloudWatch.
3. Create a CPU utilization alarm.
4. Configure notification actions if required.
5. Install and configure the CloudWatch Agent.
6. Send operating system metrics and logs to CloudWatch.
7. Build a monitoring dashboard.
8. Generate controlled activity and verify metric behavior.
9. Review alarms and logs during troubleshooting.

## RDS and CloudWatch Integration

Amazon RDS publishes database monitoring metrics to CloudWatch.

Common RDS metrics include:

- CPUUtilization
- DatabaseConnections
- FreeStorageSpace
- FreeableMemory
- ReadIOPS
- WriteIOPS
- ReadLatency
- WriteLatency

CloudWatch helps identify database resource utilization, connection pressure, storage limitations, and performance changes.

Enhanced Monitoring provides additional operating system-level visibility for supported RDS configurations and can incur additional charges.

## CloudFront and CloudWatch Integration

CloudFront provides monitoring metrics and access logs through supported AWS monitoring and logging features.

Monitoring can help analyze:

- Request volume
- Data transfer
- Cache behavior
- HTTP response patterns
- Distribution activity
- Origin performance

CloudFront standard metrics are available through CloudWatch, while additional metrics, logging options, and delivery configurations may require separate setup or incur charges.

## AWS WAF and CloudWatch Integration

AWS WAF provides monitoring and logging capabilities for protected web resources.

Monitoring can include:

- Allowed requests
- Blocked requests
- Counted requests
- Rule group activity
- Request patterns
- Security event logs

CloudWatch metrics can help identify suspicious traffic patterns and validate whether configured security rules are operating as expected.

Detailed WAF logging requires configuration and may generate additional CloudWatch Logs costs.

## Monitoring Strategy

An effective monitoring strategy should cover several areas.

### Infrastructure Health

Monitor instance status checks, resource utilization, and service availability.

### Performance

Track CPU utilization, network activity, database performance, and application response behavior where suitable instrumentation is available.

### Security

Monitor authentication events, access failures, suspicious requests, and security-related logs.

### Application Health

Collect application logs, identify recurring errors, and establish monitoring conditions for important application functions.

### Alerting

Create alarms for meaningful operational conditions and configure appropriate notification or automation actions.

## Troubleshooting

### CloudWatch Metrics Are Missing

Potential causes:

- Metric publication delay
- Incorrect resource or metric selection
- Unsupported metric configuration
- Missing custom metric publication
- Incorrect region selection
- Resource no longer exists

### Memory Metrics Are Missing

Potential causes:

- CloudWatch Agent is not installed
- Agent service is stopped
- Agent configuration does not include memory collection
- Required IAM permissions are missing
- Agent cannot reach the CloudWatch endpoint

### Logs Are Not Appearing

Potential causes:

- Agent is not running
- Incorrect log file path
- Log Group configuration is incorrect
- File permissions prevent reading logs
- IAM permissions are insufficient
- Network connectivity is unavailable
- Log events have not yet been delivered

### Alarm Is Stuck in INSUFFICIENT_DATA

Potential causes:

- Metric data is missing
- Resource stopped publishing metrics
- Alarm evaluation period is too short for the available data
- Incorrect metric dimensions
- Missing data treatment is configured inappropriately

### Alarm Is Triggering Too Frequently

Potential causes:

- Threshold is too sensitive
- Short-lived traffic spikes
- Incorrect statistic selection
- Evaluation period is too short
- Alarm is not designed to tolerate normal variation

## CloudWatch Best Practices

- Monitor metrics relevant to operational requirements
- Use alarms with meaningful thresholds
- Configure notifications for actionable conditions
- Collect logs from important application and system components
- Configure appropriate log retention
- Use IAM roles and least-privilege permissions
- Monitor resource utilization trends
- Avoid unnecessary high-resolution or custom metrics
- Review monitoring and logging costs
- Use dashboards to centralize operational visibility
- Validate alarms and log delivery during testing
- Document monitoring configuration and troubleshooting procedures

## Interview Questions

### 1. What is Amazon CloudWatch?

CloudWatch is an AWS monitoring and observability service that collects and analyzes metrics, logs, and other supported monitoring data.

### 2. What is the difference between CloudWatch Metrics and CloudWatch Logs?

Metrics are numerical measurements collected over time. Logs are timestamped records of system, application, and operational activity.

### 3. What is a CloudWatch Alarm?

A CloudWatch Alarm evaluates a configured monitoring condition and changes state when the condition is met or when data is insufficient.

### 4. What are the three common CloudWatch Alarm states?

OK, ALARM, and INSUFFICIENT_DATA.

### 5. Why do EC2 memory metrics require additional configuration?

EC2 default metrics primarily provide infrastructure-level measurements. Memory utilization is an operating system metric and generally requires an agent or another suitable instrumentation method.

### 6. What is the CloudWatch Agent?

The CloudWatch Agent is software that collects additional operating system metrics and configured log files and publishes them to CloudWatch.

### 7. How can CloudWatch send email alerts?

Configure a CloudWatch Alarm with an Amazon SNS notification action and subscribe an email endpoint to the appropriate SNS topic.

### 8. What is a CloudWatch Dashboard?

A CloudWatch Dashboard is a customizable visual display of monitoring information such as metrics, graphs, and alarm status.

### 9. What is the difference between basic and detailed EC2 monitoring?

Basic EC2 monitoring publishes metrics at a five-minute interval, while detailed monitoring provides one-minute metric granularity and incurs additional charges.

### 10. How do you troubleshoot missing CloudWatch logs?

Check the CloudWatch Agent status, configuration, file paths, file permissions, IAM permissions, network connectivity, and destination Log Group.

## Project Integration

Amazon CloudWatch will provide monitoring and observability for the AWS Secure and Monitored Web Infrastructure project.

The implementation will include:

- EC2 metric monitoring
- CPU utilization alarm
- CloudWatch Agent installation
- Linux system and application log collection
- CloudWatch Dashboard
- RDS metric monitoring
- CloudFront monitoring
- AWS WAF monitoring
- Troubleshooting and validation evidence

## Documentation Status

This document covers CloudWatch concepts, metrics, logs, alarms, dashboards, agent integration, monitoring strategy, troubleshooting, and interview preparation.

Hands-on configuration, testing, and implementation evidence will be added as the project progresses.
