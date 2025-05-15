This page outlines the overall architecture and core design principles of the application. The project architecture is primarily based on **Microservices**, **Cloud-native** principles, and **AWS infrastructure**. It is described in two main sections: the **AWS-dependent architecture** and the **internal service architecture**.

### AWS Architecture

The application is currently deployed on a single **EC2 instance**, serving as the host for the internal architecture. **Route 53** manages domain resolution, while **AWS Certificate Manager** provides SSL certificates for secure HTTPS access.

- **Route 53** - Manages DNS routing for the application. It resolves the domain name to AWS resources and directs incoming traffic to the load balancer.
- **Load Balancer** - Terminates HTTPS requests using certificates from AWS Certificate Manager. It forwards traffic to a target group (currently consisting of a single EC2 instance) and performs health checks to ensure availability.
**EC2 Instance** - Hosts the Dockerized internal architecture, including the Nginx proxy, Node.js backend, and PostgreSQL database. The instance runs within the default VPC, is associated with a secure IAM role for AWS Parameter Store access, and is protected by a tightly configured Security Group.

### Internal Architecture

The internal application components are containerized into three Docker services, allowing the same stack to run both on AWS and in local development environments.

- **Nginx proxy** (Port: 80) - Serves as the entry point for all traffic. It delivers static assets (HTML, CSS, JS) and forwards API requests to the backend. It enables clean routing and separation of frontend and backend responsibilities.
- **Nodejs backend** (Port: 3000) - Implements the application’s business logic. It provides REST APIs, performs processing, interacts with the Spotify API, and manages data persistence.
- **PostgreSQL database** (Port: 5432) - A relational database storing authentication tokens, user data, and domain-specific entities. It serves as the authoritative data store for the application.

---

### System Diagram

![Picture](https://raw.githubusercontent.com/Dominicdaniel86/Mursica-FM/refs/heads/main/media/images/ec2-architecture.png)
