# IP-Based Rate Limiting Strategy

**IP-based rate limiting** is a technique used to restrict the number of requests a user (identified by their IP address) can make to a server in a specific time frame. It plays a crucial role in:

- **Mitigating abuse** (e.g., brute-force attacks)
- **Preventing denial-of-service** attacks
- **Ensuring fair usage** of shared resources

## **Client Identification**

Each client is uniquely identified using their **IP address**. We use HTTP headers to enforce the policy behind our load balancer.

## **Rate-Limiting Techniques**

We will set specific limits depending on field tests before any public release. We will adjust those limits depending on the actual load once the application was launched.

- **Low-risk endpoints have a higher limit**: e.g., fetch messages from queue → 100 reqs/min
- **High-risk endpoints have a lower limit**: e.g., user creation → 5-10 reqs/min
- Endpoint risk is determined on the nature of the endpoint and any authentication performed as part of endpoint processing.

In addition to limits in terms of requests per unit time, we will also define burst limits. Bursts refer to short periods of rapid requests that exceed the steady-state rate but are still within acceptable bounds. Managing them is essential to retain a good user experience while avoiding server overload. Burst is managed through a token bucket:

- Allows requests to accumulate tokens when idle.
- Bursts are allowed as long as tokens are available.
- Example: refill rate = 1 req/sec, burst capacity = 10 tokens → 10 immediate requests are allowed after idle period.

Depending on real-world experience, we might switch to a different burst management strategy such as fixed window with slack or pre-allocated burst budgets.

## Handling Over-Limit Requests

When a request exceeds the limit it is rejected by default.

- **Respond with HTTP 429 Too Many Requests**
- Include:
    - `Retry-After` header: tells client when to try again
    - Optional: `X-RateLimit-*` headers to expose usage stats (used by GitHub, Twitter APIs, etc.)

## Optional measures

Depending on the specific situation we might (temporarily) adjust the rate-limiting policy using one of the following tools.

### Allowlisting and Blocklisting

- Allowlist trusted IPs (e.g., internal services, monitoring tools)
- Blocklist abusive or malicious IPs temporarily

### Adaptive Rate Limits

- Increase limits for verified users or API clients
- Use geo-awareness or behavioral data to dynamically adjust thresholds

## Observability and Tuning

Monitoring rate limiter effectiveness is going to important to preserve a good user experience while protecting from (D)DoS attacks:

- Log rate limit exceedances with IP and endpoint info
- Track:
    - Top IPs by usage
    - Hit/miss ratios for limits
    - Performance impact

Use the data to:

- Adjust default rate settings
- Spot attackers
- Predict scaling needs