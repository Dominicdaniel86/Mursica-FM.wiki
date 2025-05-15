This guide explains how to set up and use the **AWS Cloud Development Kit (CDK)** in your project. While the current implementation leverages AWS services, the architecture remains loosely coupled to AWS. This flexibility allows for easier integration with other cloud providers or migration in the future, if needed.

### Required Steps

The project’s **Makefile** includes several automation commands that simplify the setup and usage of the AWS CDK. To view all available commands and their descriptions, run the following in the project root directory:

```bash
make help
```

#### 1. Login to AWS

Begin by **logging in** to your AWS account. You can use the following Makefile command:

```bash
make aws-login
```

This command will prompt you to enter the necessary credentials or assume a configured role, depending on your setup.

#### 2. Bootstrap CDK environment

Next, **initialize the CDK environment** in your AWS account by running:

```bash
make aws-bootstrap
```

This sets up the necessary resources that CDK needs to deploy stacks (such as an S3 bucket for storing assets). Bootstrapping is typically required only once per environment (e.g., per AWS account and region).

#### 3. Configure required parameters

Before deploying the EC2 instance, make sure **to set the following parameters** in the [AWS Systems Manager (SSM) Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html). These values are used during EC2 setup and deployment:

```text
/mursica/backend/CLIENT_ID
/mursica/backend/CLIENT_SECRET
/mursica/backend/DATABASE_URL
/mursica/backend/ENVIRONMENT
/mursica/backend/PORT
/mursica/database/POSTGRES_DB
/mursica/database/POSTGRES_PASSWORD
/mursica/database/POSTGRES_USER
```

🔗 *Refer to the [EC2 setup script](https://github.com/Dominicdaniel86/Mursica-FM/blob/main/scripts/ec2-setup.sh) to see how these parameters are used.*

If you prefer to use different parameter names or a different path prefix (e.g. not `/mursica`), you'll need to **update the EC2 deployment script** accordingly.

#### 4. Register a Domain and add a Certificate

You have two options for accessing your application:

- **Option 1: Custom Domain**
Register a domain in [Route 53](https://docs.aws.amazon.com/route53/) and request an SSL certificate through the [AWS Certificate Manager (ACM)](https://aws.amazon.com/certificate-manager/). This enables HTTPS access and a user-friendly domain name for your app.
- **Option 2: Public IP**
You can also use the public IPv4 address of the EC2 instance. However, this approach requires minor adjustments to the CDK stack (e.g., skipping domain and certificate configuration).

⚠️ *If you're not using a custom domain, you can skip the certificate setup entirely.*

**No changes** to the CDK stack are required at this point. Configuration details for either option will be set in the next step via environment variables.

#### 5. Configure values for EC2 deployment

The EC2 deployment process relies on several configuration values. You can manage these values using the following Makefile commands:

- To **view** the current configuration:

```bash
make aws-config-print
```

- To **edit** the new configuration values:

```bash
make aws-config-edit
```

These values include environment variables related to the EC2 deployment.

#### 6. Deploy the Application

Once everything is configured, you’re ready to deploy the application using the following commands:

1. **Synthesize the CDK app**:

```bash
make aws-synth
```

2. **Deploy the CDK stack** to your AWS environment:

```bash
make aws-deploy
```

##### For ongoing development and maintenance, you can use:

- **View changes** between your local CDK app and the deploy stack:

```bash
make aws-diff
```

- **Destroy the deployed application** (when no longer needed)

```bash
make aws-destroy
```

---

### Further resources

- [AWS Homepage](https://aws.amazon.com/)
- [AWS Docs](https://docs.aws.amazon.com/)
- [AWS CDK Docs](https://docs.aws.amazon.com/cdk)
- [MursicaFM Project Structure](https://github.com/Dominicdaniel86/Mursica-FM/wiki/Project-Structure)
- [MursicaFM Developer Guide](https://github.com/Dominicdaniel86/Mursica-FM/wiki/Developing)
