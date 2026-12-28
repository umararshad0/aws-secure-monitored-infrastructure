# Troubleshooting Guide

Starting checks for the planned architecture. They have not yet been validated against a deployed environment.

## EC2 is not reachable

- Confirm the instance is running and passes its status checks.
- Check the security group, network ACL, route table and public IP.
- On the instance, run `curl -I http://127.0.0.1` to test the web server locally.

## Application cannot connect to RDS

- Confirm the database security group allows the engine port from the application security group.
- Check the endpoint, port and credentials.
- Keep the database private while testing; do not open its port to `0.0.0.0/0`.

## CloudFront returns 502 or 504

- Confirm the origin protocol and port match what the server is listening on.
- For an HTTPS origin, check that the certificate is valid for the origin hostname.
- Confirm the origin security group allows traffic from CloudFront.

## WAF blocks legitimate requests

- Review sampled requests or WAF logs to find the matching rule.
- Switch that rule to Count while investigating, then tune it and restore blocking.
- A web ACL for CloudFront is managed in `us-east-1`.

## CloudWatch data is missing

- Check the Region, namespace and time range.
- For agent metrics and logs, confirm the agent is running and the instance role has `CloudWatchAgentServerPolicy`.
- Check the configured log file paths and the agent log.
