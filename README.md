# AWS Web Application Security: Deploying OWASP Juice Shop with AWS WAF, ALB & Security Monitoring

![AWS](https://img.shields.io/badge/AWS-Cloud%20Security-orange?logo=amazonaws)
![AWS WAF](https://img.shields.io/badge/AWS-WAF-orange?logo=amazonaws)
![EC2](https://img.shields.io/badge/AWS-EC2-orange?logo=amazonec2)
![OWASP](https://img.shields.io/badge/OWASP-Juice%20Shop-red?logo=owasp)
![Security](https://img.shields.io/badge/Focus-Web%20Application%20Security-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

Web applications are constantly exposed to threats such as SQL injection, cross-site scripting (XSS), and other common web-based attacks. Deploying an application in the cloud is only one part of the job; ensuring that it is properly protected, monitored, and capable of generating useful security telemetry is equally important.

In this project, I deployed **OWASP Juice Shop**, an intentionally vulnerable web application, on AWS and implemented a web application protection architecture using Amazon Web Services.

The objective was to understand how cloud infrastructure, load balancing, web application firewalls, managed security rules, and security logging work together to protect a web application.

Rather than stopping at deployment, I configured AWS WAF, tested its protection capabilities, examined the resulting security logs, and documented the infrastructure cleanup process.

This project gave me practical experience working with cloud security controls and understanding how web application attacks can be detected and blocked at the infrastructure level.

## Architecture

**Core components:**

- **Amazon EC2:** Hosted the OWASP Juice Shop application.
- **Application Load Balancer (ALB):** Provided an entry point for application traffic.
- **AWS WAF:** Inspected incoming HTTP requests and enforced web application protection rules.
- **AWS Managed Rules:** Used the AWS Managed Rules Common Rule Set to detect common web application threats.
- **AWS WAF Logging:** Captured security events for subsequent investigation and analysis.

<!-- Add your AWS architecture diagram here -->

![AWS Web Application Security Architecture](images/aws-waf-architecture.png)

## Technologies & Services Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Application hosting |
| AWS Application Load Balancer | Application traffic distribution |
| AWS WAF | Web application protection |
| AWS Managed Rules | Detection and blocking of malicious requests |
| Amazon CloudWatch | WAF logging infrastructure |
| AWS CloudShell | AWS CLI operations and resource management |
| OWASP Juice Shop | Vulnerable web application for security testing |

## Project Implementation

### 1. Application Deployment

- Provisioned an EC2 instance on AWS.
- Deployed OWASP Juice Shop as the vulnerable web application.
- Configured the application to be accessible through an Application Load Balancer.
- Verified application accessibility through the ALB endpoint.

### 2. Application Load Balancer Configuration

- Created an Application Load Balancer.
- Configured a target group for the application.
- Registered the EC2 instance as a target.
- Configured the listener to forward incoming HTTP traffic to the application.
- Verified connectivity between the load balancer and the application.

### 3. AWS WAF Implementation

Created an AWS WAF Web ACL and associated it with the Application Load Balancer.

Configured the AWS Managed Rules Common Rule Set (CRS) to provide protection against common web application attacks.

Particular attention was given to cross-site scripting (XSS) detection across different request components, including:

- Query arguments
- Request body
- Cookies
- URI path

Configured the relevant managed rule actions to **Block** matching malicious requests.

### 4. Security Testing and Validation

Tested the WAF configuration using HTTP requests against the Juice Shop application.

The testing focused on understanding how AWS WAF evaluates incoming requests and applies managed security rules.

Activities included:

- Sending test requests to application endpoints.
- Testing XSS-related request patterns.
- Observing how AWS WAF evaluated incoming requests.
- Examining blocked requests and corresponding rule matches.
- Reviewing sampled requests to understand WAF inspection results.

The purpose was to validate that the configured security controls were functioning as expected.

### 5. Security Logging and Log Analysis

Configured AWS WAF logging to capture security events generated during testing.

Retrieved the available WAF logs using AWS CloudShell and downloaded them for further analysis.

This provided an opportunity to examine security telemetry and understand the information available for investigating potentially malicious HTTP requests.

The log analysis focused on:

- Request details.
- Matching WAF rules.
- Rule actions.
- Request URIs.
- HTTP methods.
- Source information available in the logs.
- Security events associated with blocked requests.

**The objective was to move beyond simply blocking malicious traffic and understand how the resulting security events can support investigation and incident analysis.**

## Security Skills Demonstrated

Through this project, I gained practical experience in:

- AWS cloud infrastructure deployment.
- AWS Web Application Firewall configuration.
- Application Load Balancer implementation.
- OWASP Top 10 awareness.
- Web application attack detection.
- Managed WAF rule configuration.
- XSS detection and request inspection.
- Security event logging and analysis.
- AWS CLI and CloudShell.
- Cloud resource management and cleanup.

## Challenges and Lessons Learned

One of the most important lessons from this project was that deploying a security control does not automatically guarantee effective protection.

I had to understand how WAF rules inspect different parts of an HTTP request, how managed rule groups evaluate traffic, and how to interpret the resulting security events.

I also learned the importance of resource management in AWS. Security testing environments can generate unnecessary costs when resources are left running after testing.

Following the testing phase, I worked through the removal of the WAF configuration, load balancer, target group, EC2 instance, and associated storage resources.

This reinforced the importance of cloud resource lifecycle management.

## Future Improvements

Some improvements I would consider for a production-oriented version of this architecture include:

- Implementing HTTPS using AWS Certificate Manager.
- Configuring CloudWatch dashboards for security monitoring.
- Integrating Amazon SNS for security alerts.
- Exploring automated responses to suspicious traffic.
- Expanding WAF testing to cover additional OWASP Top 10 attack categories.
- Developing automated log analysis and reporting.

## Project Outcome

This project provided hands-on exposure to implementing web application protection within an AWS environment.

It strengthened my understanding of how cloud infrastructure and application security controls work together, particularly in the areas of traffic inspection, attack detection, request blocking, and security logging.

It also gave me practical experience with AWS security services beyond theoretical configuration.

## Author

**Cybersecurity Professional | Cloud Security | GRC | Network Security**

I am continuously building practical cybersecurity projects to strengthen my technical skills and demonstrate my ability to implement, test, and document security solutions.

I am particularly interested in cloud security, security operations, vulnerability management, and governance, risk, and compliance.

**Connect with me:**

- LinkedIn: []
- GitHub: [Add your GitHub profile URL]
