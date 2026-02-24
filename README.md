# AWS-Migration-Lab-Support-System
Cloud architecture and migration strategy for transitioning a real-time Lab Support System from Firebase to highly available, secure AWS infrastructure.

>**Architectural Blueprint for Scalable Academic Support**

This repo documents the enterprise-grade migration of the Digital Lab Support System. Its a transition from a BaaS(Firebase) to a **Highly Available 3-Tier Architecutre** on AWS to improve security, scalability, and operational control.

![AWS 3-Tier Architecture Diagram](https://github.com/user-attachments/assets/01e94d80-3b87-4a4c-bfa4-1e3cb304f2dc)


---
## The Architecture
The desigin follows the **AWS Well-Architected Framework**, focusing on the separation of concerns between public-facing entry points and private backend logic.

### Network Layer 🌐
* **Public Subnets:** Host the **Application Load Balancer (ALB)** and **NAT Gateways**.
* **Private Subnets:** Host the **Dart/EC2 Backend** to ensure no direct exposure.
* **Connectivity:**
    * **Inbound:** Users access the app via the **Internet Gateway** $\leftrightarrow$ **ALB**.
    * **Outbound:** EC2 instances securely reach the **Piston API** via the **NAT Gateway**.
      
### Compute & Scaling
* **Auto Scaling Group:** Ensures the number of EC2 instances scales based on user demand.
* **Multi AZ Deployment:** Instances are spread across two AZ to ensure availability incase one goes down.

### Storage & Data
* **Amazon DynamoDB:** A serverless NoSQL database for real-time queue management.
* **Amazon S3 Bucket:** Utilized for long-term log retention and static documentation storage.

---

## Security & Monitoring 🔒
| Service | Purpose |
| :--- | :--- |
| **IAM Roles** | Grants EC2 "Least Privilege" access to DynamoDB and S3 without hardcoded keys. |
| **Security Groups** | Acts as a virtual firewall, restricting traffic to specific ports. |
| **CloudWatch** | Monitors system health and centralizes application logs for troubleshooting. |

---

## Migration Strategy
The migration was driven by three key requirements:
1. **Security:** Protecting the Piston API keys and user data within a Private Subnet.
2. **Resilience:** Moving away from a single-point-of-failure to a Multi-AZ AWS setup.
3. **Observability:** Using CloudWatch to gain deep insights into backend performance that weren't possible in a managed BaaS environment.

---

## Project Link 🔗
* **Code Implementation:** [Digital-Lab-Support-System](https://github.com/9zezinho/Digital-Lab-Support-System)
---
