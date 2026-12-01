# Incident Note: SQL Injection Against the Login Form

**Date:** 27 November 2026 **Environment:** OWASP Juice Shop behind an ALB, my own lab deployment in us-east-1 **Severity:** High in a real application. Lab only here, because Juice Shop is deliberately vulnerable.

## What happened

I tested the login form with a classic SQL injection payload, `' OR 1=1 --`, in the email field. Before the WAF managed rules were switched on, the login succeeded and Juice Shop reported that I had solved the "Login Admin" challenge. In other words, I got into the administrator account without knowing the password.

After I enabled the AWS WAF managed rules and sent the same payload again, the request was rejected with a `403 Forbidden` page and the login did not go through.

## Evidence

| Evidence | What it shows |
| --- | --- |
| Login form with `' OR 1=1 --` in the email field | The payload used |
| "You successfully solved a challenge: Login Admin" banner | The injection worked with no WAF rules in place |
| Login form returning `403 Forbidden` | The same payload blocked after rules were enabled |
| WAF dashboard, last 3 hours | 251 total requests, 243 allowed, 8 blocked |
| CloudWatch log group `aws-waf-logs-juiceshop` | WAF request logs captured for review |

&#91;Add: the log entry for the blocked request, showing `action`, `terminatingRuleId`, the rule group, the URI and the timestamp. Redact the account ID and your public IP.\]

## Control response

The AWS WAF Web ACL on the ALB inspected the request and blocked it before it reached the application. The block was recorded in the WAF logs, so I could review it afterwards.

One thing I want to be straight about: the WAF stopped this payload, but it did not fix the underlying flaw. The application is still vulnerable to injection. A different payload that the managed rules don't recognise could still get through. The WAF is a compensating control, not a cure.

## Recommendations

1. **Fix the root cause.** Use parameterised queries and server-side input validation so user input is never treated as part of the SQL statement. (Juice Shop won't let me do this since it's intentionally vulnerable, but this is what I'd require of a real application.)
2. **Keep the WAF in block mode** for the SQL Database rules, and review the logs for false positives.
3. **Alert on blocks.** Add a CloudWatch metric filter and alarm so repeated SQLi blocks from one source get someone's attention instead of sitting in a log.
4. **Use HTTPS** on the listener. This lab ran over HTTP.
5. **Set a log retention period.** The log group is currently set to never expire, which costs money and keeps data longer than needed.

## Framework Mapping

| Finding | OWASP | NIST SP 800-53 | CIS Controls v8 |
| --- | --- | --- | --- |
| Login form vulnerable to SQL injection | A05:2025 Injection | SI-10 Information Input Validation | 16.12 Implement Code-Level Security Checks |
| WAF blocking injection at the edge | A05:2025 Injection | SC-7 Boundary Protection | 13.10 Perform Application Layer Filtering |
| WAF logs captured in CloudWatch |  | AU-2 Event Logging, AU-12 Audit Record Generation | 8.2 Collect Audit Logs |
| Reviewing blocked requests |  | SI-4 System Monitoring, AU-6 Audit Record Review | 8.11 Conduct Audit Log Reviews |
| No alerting on repeated blocks |  | SI-4 System Monitoring | 13.1 Centralize Security Event Alerting |


