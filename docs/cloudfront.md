# Amazon CloudFront — Content Delivery and Edge Caching

## 1. Overview

Amazon CloudFront is an AWS content delivery network (CDN) that distributes web content, application responses, and other supported resources through a global network of edge locations.

CloudFront helps reduce latency, improve content delivery performance, and reduce the amount of traffic reaching the origin server.

### Problem

When a web application serves every request directly from a single origin server, users located far away may experience increased latency.

The origin server may also experience unnecessary load when repeatedly delivering static content such as images, stylesheets, JavaScript files, and other cacheable resources.

### Solution

CloudFront caches eligible content at edge locations closer to users.

When content is available in cache, CloudFront can deliver it without contacting the origin for every request.

This improves delivery performance and can reduce origin traffic.

---

## 2. Core CloudFront Components

### Distribution

A CloudFront distribution defines how content is delivered to users.

It includes configuration for:

- Origins
- Cache behaviors
- Allowed HTTP methods
- HTTPS
- Cache policies
- Origin request policies
- Access restrictions
- Logging and monitoring

A distribution provides the CloudFront endpoint used by clients.

### Edge Locations

Edge locations are CloudFront points of presence used to deliver content closer to users.

CloudFront uses its distributed infrastructure to serve cached content and route requests through its network.

### Origin

An origin is the source from which CloudFront retrieves content when it is not available in cache or when the request requires origin processing.

Common origins include:

- Amazon S3
- Amazon EC2-hosted web applications
- Application Load Balancers
- Other supported HTTP servers

### Cache Behavior

Cache behaviors determine how CloudFront processes requests for different URL paths.

For example:

- `/static/*` can use a long cache duration.
- `/api/*` can use a shorter cache duration or disable caching where appropriate.
- `/images/*` can use a separate cache policy.

Behaviors can also define allowed HTTP methods and other request-handling settings.

---

## 3. CloudFront Request Flow

A typical request follows this process:

1. A client requests content through the CloudFront distribution.
2. CloudFront evaluates the request and its applicable cache behavior.
3. CloudFront checks whether an eligible cached response is available.
4. If a valid cached response exists, CloudFront serves it.
5. If content is missing, expired, or requires origin processing, CloudFront forwards the request to the configured origin.
6. The origin processes the request and returns a response.
7. CloudFront may cache the response according to the configured caching rules.
8. The response is delivered to the client.

CloudFront does not automatically cache every response. Caching depends on cache policies, response headers, request characteristics, and the behavior configuration.

---

## 4. CloudFront Architecture

A common web application architecture is:

```text
Internet Users
      |
      v
Amazon CloudFront
      |
      v
AWS WAF
      |
      v
Application Origin
      |
      v
EC2 / Application Load Balancer
      |
      v
Amazon RDS
```

AWS WAF can be associated with CloudFront to inspect and filter supported web requests before they reach the origin.

In this project, CloudFront will serve as the public content delivery entry point, while the application runs on EC2 and the database remains private in RDS.

The actual deployment architecture will reflect the resources and associations implemented in AWS.

---

## 5. CloudFront Caching

Caching stores eligible content temporarily so it can be served without repeatedly contacting the origin.

### Cache Hit

A cache hit occurs when CloudFront has a valid cached response matching the request's cache key.

Benefits include:

- Faster response delivery
- Reduced origin requests
- Lower application server load
- Improved content delivery efficiency

### Cache Miss

A cache miss occurs when a suitable response is not available in cache.

CloudFront retrieves the content from the origin and may cache the response according to the configured policies.

### Time to Live (TTL)

TTL defines how long CloudFront can retain an object in cache before it becomes stale.

Cache policies can configure:

- Minimum TTL
- Default TTL
- Maximum TTL

The effective caching behavior also depends on the origin response headers and the cache policy.

### Cache Key

The cache key determines which requests can share a cached response.

It may include selected:

- URL path
- Query strings
- Cookies
- Headers

Including unnecessary request values in the cache key can reduce cache efficiency.

Including required values is important when responses differ based on those values.

---

## 6. Cache Policies and Origin Request Policies

### Cache Policy

A cache policy determines how CloudFront builds its cache key and controls TTL behavior.

It can specify which query strings, headers, and cookies are included in the cache key.

A smaller cache key can improve cache reuse when responses do not vary by those request values.

### Origin Request Policy

An origin request policy controls which additional request values CloudFront forwards to the origin without necessarily including them in the cache key.

These policies help separate cache behavior from origin request requirements.

### Example

A static image endpoint may need only its URL path for caching.

A dynamic application endpoint may need authentication-related headers, query strings, or cookies forwarded to the origin.

These values should be configured carefully to avoid incorrect caching or unintended exposure of personalized responses.

---

## 7. Origins and Origin Protection

### Amazon S3 Origin

CloudFront can distribute static content stored in Amazon S3.

For private S3 content, Origin Access Control (OAC) can restrict access so CloudFront is authorized to retrieve objects while users cannot directly access them through public bucket permissions.

### EC2 or Application Load Balancer Origin

CloudFront can forward requests to an application hosted on EC2 or behind an Application Load Balancer.

The origin handles dynamic requests and returns application responses.

### Protecting the Origin

CloudFront does not automatically prevent users from accessing a publicly reachable EC2 or load balancer origin directly.

Origin protection may require:

- Restricting origin ingress to approved CloudFront traffic
- Using supported CloudFront origin-facing controls or managed prefix lists where appropriate
- Configuring security groups and network access
- Using an origin authentication mechanism
- Validating request headers or other controls where suitable

Origin protection should be tested to ensure that users cannot bypass CloudFront and access the application directly when that is not intended.

---

## 8. HTTPS and TLS

CloudFront supports HTTPS delivery to clients using TLS.

HTTPS helps protect data transmitted between users and CloudFront.

For custom domain names, CloudFront can use an appropriately configured TLS certificate.

CloudFront can also communicate with an HTTP or HTTPS origin, depending on the origin protocol configuration.

### HTTPS Best Practices

- Use HTTPS for public application delivery.
- Configure a valid certificate for custom domains.
- Select an appropriate origin protocol policy.
- Avoid sending sensitive application traffic to an origin over unprotected HTTP.
- Test redirects and certificate validation.
- Ensure application behavior works correctly behind HTTPS termination at CloudFront.

CloudFront custom certificates are managed through AWS Certificate Manager and must be provisioned in the required AWS Region for CloudFront distributions.

---

## 9. Cache Invalidation and Content Updates

Cached content may remain available until its TTL expires.

### Cache Invalidation

An invalidation requests that CloudFront remove selected objects from its cache so subsequent requests can retrieve updated content.

Examples include:

- `/index.html`
- `/static/app.js`
- `/images/logo.png`

Invalidations can be useful when content changes and an immediate refresh is required.

### Versioned Assets

A common strategy is to publish versioned asset names.

For example:

```text
/static/app-v1.js
/static/app-v2.js
```

Versioned assets can reduce the need for repeated invalidations and support long cache durations.

### Best Practice

Use versioned filenames for frequently updated static assets and reserve invalidations for cases that require them.

---

## 10. CloudFront and AWS WAF

AWS WAF can be associated with a CloudFront distribution to inspect HTTP and HTTPS requests.

WAF rules can help protect applications against unwanted traffic patterns and common web threats.

Examples include:

- Rate-based restrictions
- IP-based filtering
- Managed rule groups
- Request pattern inspection
- Custom request filtering

CloudFront and WAF work together as part of a layered application security strategy.

WAF rules should be tested carefully to avoid blocking legitimate application traffic.

---

## 11. CloudFront Security Best Practices

- Use HTTPS for public application delivery.
- Configure appropriate cache policies.
- Avoid caching sensitive personalized responses unintentionally.
- Associate AWS WAF where web protection is required.
- Protect origins against direct access when CloudFront is intended to be the only public entry point.
- Use OAC for private S3 origins where appropriate.
- Restrict allowed HTTP methods to those required by the application.
- Review forwarded headers, cookies, and query strings.
- Monitor unusual traffic patterns.
- Use appropriate TLS and origin protocol settings.
- Review distribution configuration changes.
- Avoid exposing sensitive origin information unnecessarily.

---

## 12. Monitoring and Logging

CloudFront provides monitoring information through Amazon CloudWatch and supported logging features.

Important operational measurements include:

- Requests
- Data transfer
- Cache hit ratio
- Error rates
- Origin response behavior
- Traffic volume

### Cache Hit Ratio

The cache hit ratio indicates the proportion of requests served from cache.

A higher ratio may reduce origin load, but the target depends on the application.

Dynamic or personalized applications may intentionally have lower cache hit ratios.

### CloudFront Logs

CloudFront supports standard logging and real-time logging options, subject to configuration and service capabilities.

Logs can help investigate:

- Request patterns
- Client errors
- Origin errors
- Cache behavior
- Suspicious traffic
- Performance issues

Log delivery, retention, and analysis may incur additional costs.

---

## 13. Troubleshooting

### CloudFront Returns 403 Forbidden

Check:

- Origin permissions
- S3 bucket policy or OAC configuration
- WAF rule matches
- Application authorization
- Signed URL or signed cookie requirements
- Origin access restrictions

### CloudFront Returns 502 or 504

Investigate:

- Origin availability
- Origin DNS configuration
- TLS certificate problems
- Origin protocol mismatch
- Application response time
- Network connectivity
- Origin timeout behavior

### Changes Are Not Appearing

Check:

- Cache TTL
- Cache policy
- Response cache headers
- Distribution configuration
- Invalidation status
- Versioned asset URLs
- Browser-side caching

### Cache Hit Ratio Is Low

Investigate:

- Cache key includes unnecessary query strings
- Cache key includes unnecessary headers or cookies
- Responses use restrictive cache headers
- Dynamic content is not cacheable
- TTL settings are too short
- URLs vary excessively

### Direct Origin Access

Check:

- Origin security group rules
- Load balancer access restrictions
- CloudFront-origin access controls
- Origin authentication
- DNS and public endpoint exposure

---

## 14. CloudFront Best Practices

- Design cache policies based on application behavior.
- Use longer TTLs for versioned static assets.
- Keep dynamic and personalized content caching conservative.
- Use HTTPS for clients and secure origin communication.
- Associate WAF where appropriate.
- Protect origins from unintended direct access.
- Monitor cache hit ratio and error rates.
- Review allowed HTTP methods.
- Use invalidations only when needed.
- Test changes before production deployment.
- Monitor CloudFront usage and data transfer costs.

---

## 15. Interview Questions

### What is Amazon CloudFront?

Amazon CloudFront is an AWS content delivery network that distributes content through a global network of edge locations to reduce latency and improve delivery performance.

### What is a CloudFront distribution?

A distribution defines how CloudFront serves content, including origins, cache behaviors, protocols, and access configuration.

### What is the difference between a cache hit and a cache miss?

A cache hit means a valid matching response is available in CloudFront cache.

A cache miss means CloudFront must retrieve the response from the origin or otherwise process the request without a suitable cached response.

### What is TTL?

TTL defines how long CloudFront can retain an object in cache before it becomes stale.

### How can CloudFront reduce origin load?

CloudFront serves eligible cached responses directly from its edge network, reducing the number of requests that need to reach the origin.

### How does CloudFront integrate with AWS WAF?

AWS WAF can be associated with a CloudFront distribution to inspect and filter incoming web requests using configured rules.

### How can a CloudFront origin be protected?

Origin access can be restricted through security groups, supported CloudFront origin controls, origin authentication, and appropriate network configuration.

### What is cache invalidation?

Cache invalidation requests removal of selected objects from CloudFront cache so updated content can be fetched from the origin.

---

## 16. Integration with This Project

CloudFront will provide the content delivery and public entry point for the AWS Secure Monitored Infrastructure project.

Planned implementation:

- Create a CloudFront distribution.
- Configure the application origin.
- Define cache behaviors.
- Configure HTTPS.
- Associate AWS WAF.
- Test application delivery through CloudFront.
- Review caching behavior.
- Validate origin access restrictions.
- Monitor traffic and error metrics.
- Document troubleshooting and configuration.
- Capture implementation screenshots.

The final documentation will reflect the actual distribution, origin, and security configuration.

---

## 17. Status

**Documentation:** Completed

**Implementation:** Planned

**Next Steps:**
- Review AWS WAF theory.
- Build the integrated AWS infrastructure.
- Validate application delivery, security, and monitoring.
- Document implementation results and troubleshooting.

**Cost Consideration:** CloudFront usage, data transfer, logging, and related features may incur charges. Review current AWS pricing and remove unused resources where applicable.
