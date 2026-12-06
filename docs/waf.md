# AWS WAF — Web Application Firewall and Application Protection

## 1. Overview

AWS Web Application Firewall (AWS WAF) is a web application firewall that helps monitor and control HTTP and HTTPS requests sent to supported AWS resources.

AWS WAF allows administrators to define rules that inspect incoming requests and decide whether to allow, block, count, or otherwise handle matching traffic.

It can help protect web applications against common web threats, unwanted traffic patterns, and abusive requests.

### Problem

Public-facing web applications can receive malicious or unwanted traffic, including:

- Automated bot traffic
- Request floods and abusive usage
- Attempts to exploit common web vulnerabilities
- Suspicious IP-based traffic
- Malformed or unexpected HTTP requests
- Requests that violate application-specific access policies

Application-level validation alone may not provide sufficient protection against every unwanted request pattern.

### Solution

AWS WAF provides configurable request filtering at supported AWS application entry points.

Administrators can combine AWS-managed rule groups, custom rules, IP-based restrictions, rate-based rules, and monitoring to create a layered web protection strategy.

AWS WAF complements other security controls such as security groups, IAM, TLS, application validation, and infrastructure monitoring.

---

## 2. Core AWS WAF Components

### Web ACL

A Web Access Control List (Web ACL) is the primary configuration object used to evaluate incoming requests.

A Web ACL contains rules and defines the default action for requests that do not match a terminating rule.

It can be associated with supported resources such as:

- Amazon CloudFront distributions
- Application Load Balancers
- Amazon API Gateway REST APIs
- Other supported AWS resources

The supported resources and configuration capabilities depend on the WAF integration.

### Rules

Rules inspect request characteristics and define actions for matching requests.

Rules can inspect attributes such as:

- IP address
- URI path
- Query strings
- HTTP headers
- Request method
- Request body, subject to inspection limits and configuration
- Request rate patterns

### Rule Groups

Rule groups contain reusable collections of rules.

They can be used to organize protection logic and apply groups of rules to Web ACLs.

### Web ACL Default Action

The default action determines what happens when a request does not match a rule that produces a terminating decision.

Common default actions include:

- Allow
- Block

A default allow policy with carefully configured blocking rules is common, but the correct policy depends on the application's requirements.

---

## 3. AWS WAF Request Evaluation

A simplified request evaluation flow is:

1. A client sends an HTTP or HTTPS request.
2. The request reaches a supported AWS resource associated with a Web ACL.
3. AWS WAF evaluates the request against configured rules in priority order.
4. A matching rule applies its configured action.
5. If a terminating action is applied, rule evaluation stops.
6. If no terminating rule decides the request, the Web ACL default action is applied.
7. The request is allowed or blocked according to the evaluation result.

Rules using Count can record matches without blocking requests.

This is useful when testing rule behavior before enforcement.

---

## 4. AWS WAF Architecture

A common web application security architecture is:

```text
Internet Users
      |
      v
Amazon CloudFront
      |
      v
AWS WAF Web ACL
      |
      v
Application Origin
      |
      v
EC2 / Application Load Balancer
      |
      v
Private Amazon RDS
```

AWS WAF can be associated with CloudFront to inspect supported requests at the content delivery layer.

For a CloudFront distribution, WAF can help filter unwanted requests before they reach the application origin.

The exact request flow depends on the configured AWS resources and their associations.

---

## 5. AWS Managed Rule Groups

AWS Managed Rule Groups provide predefined rules maintained by AWS or other supported providers.

They can help address common web threats without requiring administrators to create every inspection rule manually.

Examples of protection categories include:

- Common web application vulnerabilities
- Known malicious request patterns
- Common exploit attempts
- Suspicious request behavior
- IP reputation and threat intelligence patterns
- Automated bot traffic, where supported by the selected rule group

Managed rule groups can reduce operational effort, but they should not be treated as a complete security solution.

### Managed Rule Group Best Practices

- Review the purpose of each rule group.
- Understand its default actions.
- Test using Count mode where appropriate.
- Monitor false positives.
- Review logs and sampled requests.
- Tune exclusions carefully.
- Enable enforcement only after evaluating legitimate traffic impact.

Managed rule groups and their capabilities may change over time.

---

## 6. Custom Rules

Custom rules allow administrators to define application-specific traffic controls.

### IP Set Rules

An IP set stores IP addresses or address ranges that can be referenced by WAF rules.

Common uses include:

- Blocking known unwanted IP addresses
- Allowing selected trusted IP ranges
- Restricting administrative endpoints
- Enforcing geographic or organizational access policies where appropriate

IP-based controls should be used carefully because legitimate users may share IP addresses, and attackers may change addresses.

### URI Path Rules

Rules can inspect URI paths to apply different controls to specific application endpoints.

Example:

```text
/admin/*
/login
/api/*
```

Possible use cases include:

- Protecting administrative routes
- Applying stronger controls to login endpoints
- Restricting unnecessary request methods
- Enforcing endpoint-specific filtering

### Header Rules

Rules can inspect HTTP headers for expected request patterns.

Headers should not be treated as trustworthy authentication unless validated through a secure mechanism.

A custom header alone is not a reliable way to prevent origin bypass.

### Request Method Rules

Rules can inspect HTTP methods such as:

- GET
- POST
- PUT
- DELETE
- PATCH

Applications should permit only the methods they actually require.

WAF rules can complement application and origin-level method restrictions.

---

## 7. Rate-Based Rules

Rate-based rules monitor request rates and can apply actions when traffic exceeds a configured threshold.

They can help reduce:

- Excessive login attempts
- Repeated abusive requests
- High request rates from individual sources
- Certain automated traffic patterns

Rate-based rules can use supported aggregation options and scope-down statements to focus on selected traffic.

### Example Use Cases

- Monitor excessive requests to `/login`.
- Restrict unusually high request rates to an API endpoint.
- Count high request rates before enforcing a block.
- Apply different controls to sensitive application paths.

### Important Considerations

Rate-based rules are not a complete DDoS protection strategy.

They do not replace AWS Shield capabilities, network architecture planning, application scaling, or other security controls.

Thresholds should be based on normal traffic patterns to avoid blocking legitimate clients.

---

## 8. Rule Actions

AWS WAF rules can use different actions depending on the rule and configuration.

### Allow

Allows a matching request to proceed through the WAF evaluation as a terminating action.

### Block

Blocks a matching request.

### Count

Records that a request matched the rule without terminating evaluation.

Count mode is useful for observing potential impact before enforcing a rule.

### CAPTCHA and Challenge

Supported configurations can use CAPTCHA or Challenge actions to require additional client verification.

These actions can help distinguish certain automated or suspicious traffic from legitimate interactive requests.

They should be configured according to the application's user experience and supported integration.

---

## 9. Rule Priority and Evaluation

Rules in a Web ACL are evaluated according to their configured priority.

Priority determines which rules are evaluated first.

Terminating actions can stop further evaluation, so rule order matters.

A poorly ordered rule set may:

- Allow requests that should be blocked
- Block legitimate traffic too early
- Prevent later rules from evaluating
- Produce unexpected enforcement behavior

### Best Practices

- Define a clear rule priority structure.
- Test rules before enforcement.
- Understand terminating and non-terminating actions.
- Review managed rule group behavior.
- Avoid unnecessary overlapping rules.
- Document why each custom rule exists.

---

## 10. AWS WAF and CloudFront

AWS WAF can be associated with a CloudFront distribution.

This allows incoming web requests to be inspected before CloudFront forwards eligible requests to the configured origin.

Benefits include:

- Filtering unwanted web traffic
- Applying managed protection rules
- Rate-based traffic controls
- IP-based restrictions
- Centralized web request filtering
- Integration with monitoring and logging

### Project Integration

In this project:

1. CloudFront provides the public content delivery entry point.
2. AWS WAF is associated with the CloudFront distribution.
3. WAF evaluates incoming requests using configured rules.
4. Requests that pass WAF evaluation continue through the configured CloudFront behavior.
5. CloudFront forwards eligible requests to the application origin.
6. EC2 processes application requests.
7. EC2 connects to the private RDS database when required.

WAF protects the HTTP and HTTPS application layer. It does not replace network security groups or database access restrictions.

---

## 11. Monitoring and Logging

AWS WAF integrates with Amazon CloudWatch metrics and supports request logging through configured logging destinations.

Monitoring helps administrators understand rule behavior and investigate traffic patterns.

Useful monitoring information includes:

- Allowed requests
- Blocked requests
- Counted requests
- Rule-specific matches
- Rate-based rule activity
- CAPTCHA or Challenge activity where configured

### WAF Logs

WAF logs can help investigate:

- Requests blocked by rules
- False positives
- Suspicious request patterns
- Repeated access attempts
- Rule evaluation behavior
- Application security incidents

Logging can incur additional charges and may contain request information that requires appropriate privacy and retention controls.

### CloudWatch Alarms

CloudWatch alarms can be configured to alert on relevant WAF metrics.

Possible use cases include:

- Sudden increases in blocked requests
- Unexpected traffic spikes
- Increased matches for specific rules
- Unusual request patterns

Alert thresholds should be selected based on normal traffic behavior and operational requirements.

---

## 12. False Positives and Rule Tuning

A false positive occurs when a rule blocks or challenges a legitimate request.

False positives may result from:

- Strict managed rule settings
- Unexpected application request formats
- Legitimate query strings matching suspicious patterns
- Request body inspection rules
- Incorrect rule priorities
- Overly broad IP restrictions

### Safe Rule Tuning

A recommended workflow is:

1. Deploy a rule in Count mode where appropriate.
2. Generate representative application traffic.
3. Review WAF metrics and logs.
4. Identify legitimate requests that match the rule.
5. Tune exclusions or rule scope.
6. Test again.
7. Enable enforcement when the rule behavior is understood.
8. Continue monitoring after deployment.

Avoid disabling an entire protection group when a narrow rule exclusion would solve the issue.

---

## 13. Common Troubleshooting

### Legitimate Requests Are Blocked

Check:

- Web ACL rule matches
- Managed rule group findings
- Rule priority
- URI path and query string
- Request headers
- Request body inspection behavior
- WAF logs
- Count-mode testing

### WAF Is Not Blocking Expected Traffic

Check:

- Web ACL association
- CloudFront distribution configuration
- Rule priority
- Rule action
- Scope-down statement
- IP address format
- Request matching conditions
- Whether the request is reaching the associated resource

### Excessive Blocked Requests

Investigate:

- Application request patterns
- Rule configuration
- Managed rule group matches
- Automated traffic
- Legitimate client behavior
- Recent application changes

### Rate-Based Rule Triggers Unexpectedly

Check:

- Configured rate threshold
- Evaluation behavior
- Request aggregation settings
- Scope-down statement
- Legitimate traffic volume
- Shared client IP behavior

### Origin Receives Unexpected Requests

Check:

- CloudFront origin protection
- Origin security group rules
- Direct public origin access
- WAF association
- CloudFront behavior configuration
- Origin authentication controls

WAF association alone does not guarantee that users cannot bypass CloudFront and reach a publicly accessible origin directly.

---

## 14. AWS WAF Best Practices

- Associate WAF with supported public-facing application resources.
- Start with managed rule groups that fit the application's threat model.
- Use Count mode for testing when appropriate.
- Monitor false positives.
- Configure rate-based rules for sensitive endpoints.
- Use custom rules for application-specific requirements.
- Maintain a clear rule priority structure.
- Review WAF metrics and logs.
- Protect origins against direct access.
- Avoid relying on IP filtering as the only security control.
- Tune rules carefully before enforcing them.
- Document rule purpose and expected behavior.
- Review costs associated with Web ACLs, rules, and request processing.

---

## 15. Interview Questions

### What is AWS WAF?

AWS WAF is a web application firewall that inspects HTTP and HTTPS requests and applies configured rules to allow, block, count, or otherwise handle matching traffic.

### What is a Web ACL?

A Web ACL is a collection of rules and a default action used to evaluate incoming requests for a supported AWS resource.

### What are AWS Managed Rule Groups?

Managed rule groups provide predefined security rules maintained by AWS or supported providers to help protect applications against common web threats.

### What is a rate-based rule?

A rate-based rule monitors request rates and applies configured actions when traffic exceeds a defined threshold.

### What is Count mode?

Count mode records rule matches without blocking the requests, allowing administrators to evaluate rule behavior before enforcement.

### How does WAF integrate with CloudFront?

A Web ACL can be associated with a CloudFront distribution to inspect and filter incoming web requests before eligible traffic reaches the origin.

### Does WAF replace security groups?

No. WAF provides application-layer request filtering, while security groups control network traffic to AWS resources.

### Can WAF protect against every DDoS attack?

No. WAF can help control certain web traffic patterns, but it does not replace AWS Shield, network protections, scalable architecture, or a broader DDoS defense strategy.

---

## 16. Integration with This Project

AWS WAF will provide the web request filtering layer for the AWS Secure Monitored Infrastructure project.

Planned implementation:

- Create or configure a CloudFront distribution.
- Create a WAF Web ACL.
- Associate the Web ACL with CloudFront.
- Configure suitable AWS Managed Rule Groups.
- Add selected custom rules.
- Configure rate-based protection where appropriate.
- Test using Count mode where suitable.
- Review WAF metrics and request logs.
- Validate legitimate traffic is allowed.
- Confirm unwanted traffic is handled as expected.
- Document security behavior and troubleshooting.
- Capture implementation screenshots.

The final documentation will describe the actual Web ACL, rules, association, and validation results.

---

## 17. Status

**Documentation:** Completed

**Implementation:** Planned

**Next Steps:**
- Review all AWS service theory.
- Build the integrated infrastructure.
- Configure security and monitoring.
- Validate application connectivity and protection.
- Document implementation and troubleshooting.

**Cost Consideration:** AWS WAF charges can depend on Web ACLs, rules, request volume, and selected features. Review current AWS pricing before deployment and remove unused resources when the lab is complete.
