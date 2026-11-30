# AWS Cloud Security: Protecting OWASP Juice Shop with AWS WAF

## 1. Project Overview

This project involved deploying **OWASP Juice Shop**, an intentionally vulnerable web application, on Amazon Web Services (AWS), then placing it behind an **Application Load Balancer (ALB)** and protecting incoming web requests with **AWS Web Application Firewall (AWS WAF)**.

The main goal was to build and validate a cloud-hosted web application security setup rather than simply launch an EC2 instance. I wanted to understand how traffic moves through the AWS environment, how security groups control communication between resources, how managed WAF rules inspect HTTP requests, and how the resulting security events can be collected for investigation.

The deployment was built as a hands-on lab and portfolio project. Juice Shop is deliberately vulnerable and must not be treated as a production application.

## 2. Project Objectives

The project was designed to demonstrate the following:

- Building a Virtual Private Cloud (VPC) and configuring subnets, routing and internet connectivity.
- Deploying a Linux-based application server on Amazon EC2.
- Running an application in a Docker container.
- Exposing the application through an Application Load Balancer.
- Applying AWS WAF managed rule groups to inspect incoming web traffic.
- Restricting direct access to the application server through security group rules.
- Enabling WAF logging and retrieving security logs for analysis.
- Testing the security controls and collecting evidence of their behaviour.

## 3. Architecture and Traffic Flow

The application traffic follows this path:

1. A user sends an HTTP request from the internet.
2. AWS WAF evaluates the request against the rules in the Web ACL associated with the Application Load Balancer.
3. Requests allowed by WAF continue to the internet-facing ALB.
4. The ALB forwards the request to the registered target in the `JuiceShop-TG` target group.
5. The target group sends the request to the EC2 instance on TCP port `3000`.
6. Docker delivers the request to the OWASP Juice Shop container.

WAF logging is configured separately so that request evaluations and rule matches can be reviewed after testing.

### Architecture diagram

Add the architecture diagram generated for this project to the repository and update the path below if your folder or filename is different:

![AWS Juice Shop WAF Architecture](../architecture/architecture.png)

### Main AWS resources

| Component | Resource name / configuration | Purpose |
|---|---|---|
| AWS Region | `us-east-1` | Region used for the lab |
| VPC | `JuiceShop-VPC` | Network boundary for the project |
| VPC CIDR | `10.20.0.0/16` | Private IPv4 address range |
| Public subnet 1 | `JuiceShop-Public-AZ1` — `10.20.1.0/24` | First ALB subnet |
| Public subnet 2 | `JuiceShop-Public-AZ2` — `10.20.2.0/24` | Second ALB subnet |
| Application subnet | `JuiceShop-App-Subnet` — `10.20.3.0/24` | Subnet hosting the EC2 application server |
| Internet Gateway | `JuiceShop-IGW` | Internet connectivity for the VPC |
| Route table | `JuiceShop-Public-RT` | Routes VPC traffic locally and internet-bound traffic to the IGW |
| ALB security group | `JuiceShop-ALB-SG` | Controls inbound traffic to the load balancer |
| EC2 security group | `JuiceShop-EC2-SG` | Restricts access to the application instance |
| EC2 instance | `JuiceShop-Server` | Hosts Docker and the Juice Shop container |
| Target group | `JuiceShop-TG` | Registers the EC2 target on HTTP port 3000 |
| Load balancer | `JuiceShop-ALB` | Receives public HTTP traffic and forwards it to the target group |
| WAF Web ACL | `JuiceShop-Web-ACL` | Inspects requests associated with the ALB |
| CloudWatch log group | `aws-waf-logs-juiceshop` | Stores WAF log events |

## 4. Network Infrastructure

### 4.1 VPC and subnet design

I created a VPC named `JuiceShop-VPC` with the CIDR block `10.20.0.0/16`. Three subnets were created within the VPC:

| Subnet | Availability Zone | CIDR | Intended role |
|---|---|---|---|
| `JuiceShop-Public-AZ1` | `us-east-1a` | `10.20.1.0/24` | ALB |
| `JuiceShop-Public-AZ2` | `us-east-1b` | `10.20.2.0/24` | ALB |
| `JuiceShop-App-Subnet` | `us-east-1a` | `10.20.3.0/24` | EC2 application server |

The two ALB subnets are in separate Availability Zones. This satisfies the ALB subnet placement requirement for this design.

**Important design limitation:** This was a cost-conscious lab configuration. The application subnet was also configured with a route to the Internet Gateway, and the EC2 instance had a public IPv4 address to support setup and outbound access without a NAT Gateway. It is therefore a public subnet, not a private subnet. The application port was restricted by the EC2 security group so that inbound application traffic was accepted from the ALB security group only.

This arrangement is useful for demonstrating security group referencing in a lab, but it is not the network design I would recommend for a production workload. A production deployment should place the application instance in private subnets and provide controlled outbound access.
<img width="1916" height="846" alt="VPC-architecture-creation" src="https://github.com/user-attachments/assets/9307b6bc-c853-47cd-9b43-22e9905172f6" />

<img width="1910" height="698" alt="subnetscreation" src="https://github.com/user-attachments/assets/d6cdbfc5-63b5-4bd7-b764-73dcf306ce21" />


### 4.2 Internet Gateway and routing

I attached `JuiceShop-IGW` to `JuiceShop-VPC` and created the `JuiceShop-Public-RT` route table.

The relevant routes were:

| Destination | Target |
|---|---|
| `10.20.0.0/16` | `local` |
| `0.0.0.0/0` | `JuiceShop-IGW` |

<img width="1915" height="917" alt="creatingIGW_attachingto_VPC" src="https://github.com/user-attachments/assets/1dc997fe-8497-4532-9895-011de8ed3928" />

<img width="1915" height="865" alt="Editing_route_table" src="https://github.com/user-attachments/assets/1b543dec-8d06-4d9f-8ffe-b47081889ef2" />

The route table was associated with the three subnets used in this lab.

## 5. Security Group Configuration

Two security groups were used to control traffic between the internet-facing load balancer and the application server.

### 5.1 `JuiceShop-ALB-SG`

| Direction | Protocol / type | Port | Source / destination |
|---|---|---:|---|
| Inbound | HTTP | 80 | `0.0.0.0/0` |
| Outbound | All traffic | All | Allowed |

The inbound rule allows users to reach the internet-facing ALB over HTTP.

### 5.2 `JuiceShop-EC2-SG`

| Direction | Protocol / type | Port | Source / destination |
|---|---|---:|---|
| Inbound | Custom TCP | 3000 | `JuiceShop-ALB-SG` |
| Inbound | SSH (temporary setup access) | 22 | My IP; removed after setup |
| Outbound | All traffic | All | Allowed for this lab |

<img width="1913" height="872" alt="creatingEC2_SG" src="https://github.com/user-attachments/assets/0b6cac38-2aea-438d-b94f-5ee6152b4c4b" />


The important control is the port `3000` rule. Rather than allowing application traffic from every internet address, the EC2 security group references the ALB security group as its source.

This means that application traffic is expected to reach the instance through the load balancer. The temporary SSH rule was only for administration during setup and was intended to be removed afterwards.

## 6. EC2 and Docker Deployment

### 6.1 EC2 configuration

The application server was launched with the following configuration:

| Setting | Value |
|---|---|
| Instance name | `JuiceShop-Server` |
| Operating system | Amazon Linux 2023 |
| Instance type | `t3.medium` (subject to regional availability and pricing) |
| VPC | `JuiceShop-VPC` |
| Subnet | `JuiceShop-App-Subnet` |
| Public IP | Enabled for this lab |
| Security group | `JuiceShop-EC2-SG` |
| EBS storage | 8 GB gp3 |

<img width="1913" height="892" alt="creatingEC2instance" src="https://github.com/user-attachments/assets/43050a9c-0396-4a53-9b66-37c60b26f350" />

### 6.2 Installing Docker and running Juice Shop

EC2 User Data was used to install Docker and start the Juice Shop container when the instance initialized.

```bash
#!/bin/bash

dnf update -y
dnf install -y docker

systemctl enable docker
systemctl start docker

docker run -d \
  --name juice-shop \
  --restart unless-stopped \
  -p 3000:3000 \
  bkimminich/juice-shop
```

The container publishes the application on port `3000` on the EC2 host. The target group also uses port `3000` to reach the instance.

To check whether the container is running, the following command can be used on the instance:

```bash
sudo docker ps
```
<img width="1475" height="301" alt="deployingdocker_juiceshop" src="https://github.com/user-attachments/assets/aa737555-6ab9-4f0e-af3d-9b097c56b1b6" />

## 7. Application Load Balancer

The Application Load Balancer provides the public entry point to the application and forwards requests to the EC2 target.

### 7.1 Target group

I created a target group with the following settings:

| Setting | Value |
|---|---|
| Name | `JuiceShop-TG` |
| Target type | Instances |
| Protocol | HTTP |
| Port | 3000 |
| VPC | `JuiceShop-VPC` |
| Protocol version | HTTP1 |
| Health check protocol | HTTP |
| Health check path | `/` |
| Success codes | `200-399` |

<img width="1532" height="693" alt="ALB_TargetGroup" src="https://github.com/user-attachments/assets/e00911bf-09d3-4e35-bffc-a765faa872b5" />


The `JuiceShop-Server` EC2 instance was registered as the target. The target health status was checked to confirm that the ALB could reach the application.

### 7.2 Load balancer

The ALB was configured as follows:

| Setting | Value |
|---|---|
| Name | `JuiceShop-ALB` |
| Type | Application Load Balancer |
| Scheme | Internet-facing |
| IP address type | IPv4 |
| VPC | `JuiceShop-VPC` |
| Subnets | `JuiceShop-Public-AZ1`, `JuiceShop-Public-AZ2` |
| Security group | `JuiceShop-ALB-SG` |
| Listener | HTTP : 80 |
| Default action | Forward to `JuiceShop-TG` |

<img width="1535" height="706" alt="setup_ALB" src="https://github.com/user-attachments/assets/e04f0f7b-72e7-465a-8bac-f95610e26063" />

After the load balancer became active, I used its DNS name to access the Juice Shop interface in a browser.

<img width="1526" height="743" alt="owasphomepage" src="https://github.com/user-attachments/assets/fc3efc16-de84-49ba-b484-de4ac71cb4fe" />


## 8. AWS WAF Configuration

I created a regional Web ACL named `JuiceShop-Web-ACL` in `us-east-1` and associated it with `JuiceShop-ALB`.

The purpose of the Web ACL is to inspect incoming HTTP requests and apply the configured rules before requests are forwarded to the application.

### 8.1 Managed rule groups

The project configuration included AWS managed rule groups for common web threats:

| Managed rule group | What it is intended to inspect |
|---|---|
| Core Rule Set | Common web application attack patterns and suspicious HTTP requests |
| SQL Database | Request patterns associated with SQL injection |
| Known Bad Inputs | Known malicious or suspicious input patterns |
| Amazon IP Reputation List | Block Amazon known malicious IP addresses |
| Linux operating system managed rule group | blocks request patterns associated with exploiting Linux-specific vulnerabilities |

During initial validation, Count mode was used where available so that matches could be observed before enforcing blocking. Rules were then adjusted to blocking behaviour after review.

The final rule actions should be confirmed against the Web ACL configuration and the evidence committed to the repository. Do not assume that every rule in a managed group has the same action if rule-level overrides have been configured.

### 8.2 Cross-site scripting rule coverage

The WAF configuration and subsequent review included cross-site scripting (XSS) inspection in the Core Rule Set. The project work specifically examined the following rule labels:

- `CrossSiteScripting_QUERYARGUMENTS`
- `CrossSiteScripting_BODY`
- `CrossSiteScripting_COOKIE`
- `CrossSiteScripting_URIPATH`

These rule labels cover different parts of an HTTP request. Their presence and action should be verified in the actual Web ACL configuration and supporting log evidence.

## 9. WAF Logging and Log Retrieval

A firewall is more useful when its decisions can be reviewed. I enabled AWS WAF logging so that requests and rule matches could be investigated after testing.

The CloudWatch Logs destination used in the project guide was:

```text
aws-waf-logs-juiceshop
```

The log group was configured with a short retention period to limit storage costs.

The fields of interest during analysis include:

| Field | Why it matters |
|---|---|
| Timestamp | Establishes when the request occurred |
| Source IP | Identifies the request source recorded by WAF |
| URI | Shows the requested application path |
| HTTP method | Shows whether the request used GET, POST, PUT, etc. |
| Action | Shows whether WAF allowed, blocked or counted the request |
| Rule ID / rule group | Identifies the rule responsible for a match |
| Country | Provides geographic context where available |

I also used AWS CloudShell to retrieve WAF log data for further review. The intention was to retain the records and analyse the requests rather than relying only on the WAF console's sampled requests view.

When publishing log samples, remove or mask account-specific identifiers, public IP addresses where appropriate, session values, cookies, tokens and any other sensitive data.

## 10. Security Validation (Observed Results)

All tests were run against my own deployment at the ALB DNS name. Test date: 27 November 2026.

### 10.1 Legitimate traffic
The Juice Shop storefront loaded through the ALB and product pages rendered normally
(evidence/sqladminchallenge_solved.png shows the app serving content through the ALB DNS name).
The WAF dashboard recorded 243 allowed requests out of 251 in the review window.

### 10.2 SQL injection: before and after
**Before WAF managed rules:** I entered `' OR 1=1 --` in the login email field. The login
succeeded and Juice Shop reported "Login Admin" solved (evidence/SQLATTACK.png and
evidence/sqladminchallenge_solved.png).

**After enabling managed rules:** The same payload returned `403 Forbidden` and the login
failed (evidence/afterenablingWAFRULES.png). 

**Result:** The WAF blocked this payload.
<img width="1530" height="817" alt="sqladminchallenge_solved" src="https://github.com/user-attachments/assets/5c18d0c7-95b7-4b7f-88ba-27ce5f9cd606" />
<img width="1535" height="738" alt="afterenablingWAFRULES" src="https://github.com/user-attachments/assets/9ae1717f-d43f-4129-98a4-e487a9e71341" />


### 10.3 Cross-site scripting
I entered `<img src="invalid.jpg" onerror="alert('XSS')">` in the search bar. The alert
executed (evidence/cross_sitecheck.png). [State whether this was before or after the rules were enabled.]

Juice Shop's search is a client-side route (`/#/search?q=...`). Browsers do not send the
URL fragment to the server, so the WAF did not see the payload at all. [Confirm by checking
the logs for any request containing the payload; if none, say so.] This shows a real limitation
of edge filtering: This emphasis on defence-in-depth. XSS in client-side code that needs fixes in the app not just a WAF.

### 10.4 Direct access restriction
[Add the test: attempt `http://<EC2 public IP>:3000` from your machine, record that it times
out, and add a screenshot. This is the one test with no evidence yet.]
**Procedure:** Open the ALB DNS name in a browser and navigate through the Juice Shop interface.

**Expected behaviour:**
- The application loads through the ALB.
- WAF permits legitimate requests.
- The ALB forwards traffic to the registered EC2 target.

**Evidence to include:** Browser screenshot, ALB target health and relevant WAF sampled requests or log entries.

### 10.4 Direct access restriction

**Procedure:** Compare access through the ALB with a direct attempt to reach the EC2 application's port.

**Expected behaviour:**
- Access through the ALB succeeds.
- Direct inbound access to TCP port `3000` from an unrelated internet source is not permitted by the EC2 security group.

This test checks the security group reference between `JuiceShop-ALB-SG` and `JuiceShop-EC2-SG`.

**Testing boundary:** All tests must remain within infrastructure that I own or have permission to assess. Juice Shop is intentionally vulnerable; it should not be left running as an unrestricted public target.

## 11. Findings and Security Considerations

The following points are important when assessing the design. They should be treated as assessment areas, not as claims that a vulnerability was confirmed unless supporting evidence is available.

| Area | Observation / consideration | Recommendation |
|---|---|---|
| Intentionally vulnerable application | Juice Shop is designed for security training and contains deliberate vulnerabilities. | Do not use it for production workloads. Restrict access and remove the lab when testing is complete. |
| Public application subnet | The EC2 instance was placed in a public subnet to avoid the cost of a NAT Gateway. | For production, move the application instance to a private subnet and design controlled outbound access. |
| Application ingress | The EC2 security group references the ALB security group for TCP 3000. | Retain this least-privilege relationship and periodically review security group rules. |
| Temporary administration access | SSH was included as temporary setup access. | Remove the SSH inbound rule after administration is complete. Prefer managed access methods where practical. |
| Web request inspection | AWS WAF managed rules inspect requests at the ALB. | Review rule matches, false positives and actions; keep rule configuration evidence. |
| Security monitoring | WAF logging provides records for investigation. | Maintain an appropriate retention period and review logs for suspicious patterns. |
| Transport security | The lab listener was configured for HTTP on port 80. | Use HTTPS with an appropriate certificate for a production-facing application. |

The severity of any finding should be assigned based on the actual configuration, exposure and evidence. Do not label an issue as confirmed solely because it appears in a generic assessment checklist.

## 12. Cost Management

Cost was a consideration throughout the build. The initial plan used a small EC2 instance and avoided a NAT Gateway. However, the ALB, WAF, public IPv4 addresses, EC2 runtime, EBS storage and log ingestion can all contribute to charges.

During the project, the AWS WAF estimated cost displayed in the console reached approximately **US$16**. This is an estimate shown during configuration, not a final statement of the total amount billed.

A budget notification is not a hard spending cap. Actual charges should be checked in AWS Billing and Cost Explorer.

Before deleting the environment, collect the screenshots and logs needed for the portfolio. Then remove the resources that are no longer required and check for any remaining billable items, including public IPv4 addresses, Elastic IPs, EBS volumes and snapshots.

## 13. Cleanup

After completing validation and saving the required evidence, remove the lab resources to avoid unnecessary ongoing charges.

A sensible cleanup order is:

1. Disassociate and delete the AWS WAF Web ACL when it is no longer needed.
2. Delete the Application Load Balancer.
3. Delete the target group.
4. Terminate the EC2 instance.
5. Check for and remove unused EBS volumes and snapshots.
6. Delete the WAF log group if the logs have been safely retained elsewhere and are no longer needed.
7. Delete the custom security groups.
8. Delete the custom route table after removing its subnet associations.
9. Detach and delete the Internet Gateway.
10. Delete the subnets.
11. Delete the VPC.

Check the AWS console afterwards to confirm that no project resources remain that could continue generating charges. Review Billing and Cost Explorer to verify the final cost.

## 14. Lessons Learned

This project gave me practical experience with several parts of AWS cloud security:

- Designing a VPC and understanding how subnet placement and route tables affect connectivity.
- Using security group references to restrict application traffic to a trusted load balancer.
- Deploying a containerised web application on EC2 with Docker.
- Configuring an Application Load Balancer and target group health checks.
- Associating a regional AWS WAF Web ACL with an ALB.
- Reviewing managed rule groups and understanding the difference between Count and Block actions.
- Enabling WAF logging and retrieving log records for investigation.
- Considering the cost and security trade-offs involved in a small cloud lab.

One of the main design trade-offs was using a public application subnet to avoid NAT Gateway charges. This kept the lab simpler and more cost-conscious, but it is not a substitute for private-subnet architecture in a production environment.

## 15. Repository Evidence

The following evidence can be added to the repository as it is collected. Update the filenames to match the actual screenshots you upload.

```text
aws-juice-shop-waf/
│
├── README.md
├── documentation.md
│
├── architecture/
│   └── architecture.png
│
├── evidence/
│   ├── vpc.png
│   ├── subnets.png
│   ├── route-table.png
│   ├── security-groups.png
│   ├── ec2-instance.png
│   ├── docker-container.png
│   ├── juice-shop.png
│   ├── target-group-health.png
│   ├── application-load-balancer.png
│   ├── waf-web-acl.png
│   ├── waf-managed-rules.png
│   └── waf-logs.png
│
└── findings/
    └── security-assessment.md
```

Only include screenshots and findings that you have actually captured or verified. Before uploading, review them for AWS account IDs, credentials, private keys, tokens, cookies, sensitive IP information and other details that should not be public.

## 16. References

- [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [AWS WAF logging](https://docs.aws.amazon.com/waf/latest/developerguide/logging.html)
- [Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)

---

**Project note:** This documentation describes the lab design and the configuration work carried out during the project. Where a test result or configuration detail needs proof, use the corresponding screenshot or log evidence in the repository rather than presenting an expected result as a confirmed result.
