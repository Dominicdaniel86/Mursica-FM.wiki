This page describes the overall architecture and design principles of the application. The architecture of the project is heavily based on Cloud and AWS. In two chapters both the AWS depending architecture as well as the internal architecture is described.

### AWS Architecture

Currently the internal architecture is simply hosted inside an EC2 instance. Route 53 is used for the access via the URL and a cert manager holds a certificate to enable HTTPS.

- **Route 53** - ,,
- **Load Balancer** - ,,
- **EC2 Instance** - ,

### Internal Architecture

The internal architecture is packed into 3 containers: A nginx proxy, an nginx backend as well as a postgresql database.

- **Nginx proxy** (Port: XXX) - bla bla
- **Nodejs backend** (Port: XXX) - bla bla
- **PostgreSQL database** (Port: XXX) - bla bla

---

### Overview

![Picture](https://image.png)
