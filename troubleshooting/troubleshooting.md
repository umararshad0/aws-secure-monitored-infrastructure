# Troubleshooting Guide

Starting checks for the planned architecture. They have not yet been validated against a deployed environment.

## EC2 is not reachable

- Confirm the instance is running and passes its status checks.
- Check the security group, network ACL, route table and public IP.
- On the instance, run `curl -I http://127.0.0.1` to test the web server locally.
