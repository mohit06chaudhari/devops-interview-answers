# Interview Experience 2 – Technical Round

## Questions

1. Tell me about your experience, projects and skills.
2. Design a highly available and scalable AWS architecture.
3. Write a Terraform file to create S3 buckets for different environments.
4. What are Terraform modules, and what is a Terraform state file?
5. How do you add slaves or agents in Jenkins?
6. What kinds of Jenkins jobs and Jenkinsfiles have you written?
7. Explain the CI/CD flow in Jenkins.
8. How do you integrate Jenkins with AWS?
9. How do you back up Jenkins and Jenkins jobs?
10. Write a declarative Jenkins pipeline.
11. Write a Kubernetes Deployment YAML and explain every line.
12. Which Linux commands do you use, such as pwd, top and df -h?
13. How do you create Datadog monitors, starting from agent installation?
14. How do you create Datadog dashboards?
15. How do you install Datadog agents on Linux and Windows?
16. Have you worked with Helm charts? What is a Helm chart?

## Interview Questions Category wise

### 1. Experience / AWS Architecture
1. Tell me about your experience, projects and skills.
2. Design a highly available and scalable AWS architecture.

### 2. Terraform / Infrastructure as Code
3. Write a Terraform file to create S3 buckets for different environments.
4. What are Terraform modules, and what is a Terraform state file?

### 3. Jenkins / CI-CD
5. How do you add slaves or agents in Jenkins?
6. What kinds of Jenkins jobs and Jenkinsfiles have you written?
7. Explain the CI/CD flow in Jenkins.
8. How do you integrate Jenkins with AWS?
9. How do you back up Jenkins and Jenkins jobs?
10. Write a declarative Jenkins pipeline.

### 4. Kubernetes / Linux
11. Write a Kubernetes Deployment YAML and explain every line.
12. Which Linux commands do you use, such as pwd, top and df -h?

### 5. Datadog Monitoring
13. How do you create Datadog monitors, starting from agent installation?
14. How do you create Datadog dashboards?
15. How do you install Datadog agents on Linux and Windows?

### 6. Helm / Kubernetes Deployment
16. Have you worked with Helm charts? What is a Helm chart?

# 🎯 Summary Insight

This technical round covered AWS high availability and scaling, Terraform, Jenkins administration and CI/CD, Kubernetes YAML, Linux troubleshooting, Datadog monitoring and Helm. The main expectation is to explain the practical flow clearly and understand why each tool or component is used. Code samples are intentionally simple and commented so they can be written and explained during a live interview.

# Answers

# 1. Tell me about your experience, projects and skills.

### Answer

I’m a DevOps and Cloud Infrastructure Engineer with over five years of experience at Tata Consultancy Services. My background started with Linux and infrastructure operations, and my responsibilities have expanded into AWS cloud operations, automation and application delivery.

I have worked with AWS services such as EC2, VPC, IAM, S3, EBS, load balancers, Auto Scaling, EKS and CloudWatch. I use Terraform and CloudFormation for infrastructure provisioning, and I have experience with Ansible for configuration management.

On the application delivery side, I have worked with Git, Maven, Jenkins and GitLab CI/CD workflows, Docker and Kubernetes deployment support using Helm. For monitoring, I have worked with CloudWatch, Prometheus, Grafana and Nagios. I also use Bash and Python for operational automation.

My responsibilities include infrastructure changes, production troubleshooting, monitoring, deployment support, incident and change management, and working with Development and QA teams.

I hold RHCSA and Azure Fundamentals certifications, and I cleared the AWS Certified Solutions Architect – Associate exam in November 2026.

# 2. Design a highly available and scalable AWS architecture.

### Answer

I would design the application across at least two Availability Zones so that if one zone has a problem, the other zone can continue serving traffic.

A simple architecture would look like this:

~~~text
                 Customers
                     |
                     v
              Route 53 (DNS)
                     |
                     v
          Application Load Balancer
              /              \
             v                v
       Availability Zone A   Availability Zone B
       Public Subnet         Public Subnet
             |                |
             +------ ALB -----+
                     |
             Private Subnets
             /              \
            v                v
       EC2 Instance      EC2 Instance
       App Server        App Server
             \              /
              \            /
               v          v
                RDS Multi-AZ
              Primary / Standby

              S3 for file storage
        CloudWatch for monitoring and alerts
~~~

**How it works:**

1. **Route 53:** Resolves the application domain name.
2. **Application Load Balancer:** Receives customer traffic and distributes it across healthy application servers.
3. **EC2 Auto Scaling Group:** Runs application servers across both Availability Zones. It can add or remove instances based on load.
4. **RDS Multi-AZ:** Provides database availability with a standby in another Availability Zone.
5. **S3:** Stores files, reports and other object data.
6. **CloudWatch:** Monitors CPU, request count, latency, instance health and alarms.
7. **Security Groups:** Allow only required traffic between the load balancer, application servers and database.

I would use private subnets for application and database servers. A NAT Gateway can provide outbound internet access from private subnets when required.

For scalability, I would configure Auto Scaling based on suitable metrics. For high availability, I would make sure the load balancer, application instances and database are not dependent on a single Availability Zone.

# 3. Write a Terraform file to create S3 buckets for different environments.

### Answer

I can use the Terraform `for_each` option. It allows me to create the same resource for dev, test and prod without writing three separate resource blocks.

~~~hcl
resource "aws_s3_bucket" "environment" { # Create S3 buckets for environments
  for_each = toset(["dev", "test", "prod"]) # Create one bucket for each environment

  bucket = "replace-with-unique-name-\${each.key}" # Give each bucket a unique name

  tags = { # Add tags to the bucket
    Environment = each.key # Mark which environment this bucket belongs to
    ManagedBy   = "Terraform" # Show that Terraform manages this bucket
  } # End the tags block
} # End the S3 bucket resource
~~~

Here, Terraform creates three buckets, one each for dev, test and prod.

I would replace the example prefix with a name that is globally unique, because S3 bucket names must be unique across AWS. The AWS provider and region would be configured separately in the Terraform project.

# 4. What are Terraform modules, and what is a Terraform state file?

### Answer

A **Terraform module** is a reusable group of Terraform files. We use modules to avoid writing the same infrastructure code again and again.

For example, I can create one VPC module and use it for development, testing and production with different input values.

A **Terraform state file** keeps the information about the infrastructure Terraform manages. It maps the resources in the Terraform configuration to the actual resources created in AWS.

For example, it helps Terraform know which EC2 instance or S3 bucket belongs to a particular resource block.

In a team environment, I would store state in a secure remote backend, such as an S3 bucket, with access controls, versioning and state locking. I would not manually edit the state file.

# 5. How do you add slaves or agents in Jenkins?

### Answer

In Jenkins, the worker machines are now called **agents**. The controller manages Jenkins jobs, and the agents execute the build steps.

The basic steps are:

1. Prepare a Linux or Windows machine for the agent.
2. Make sure Java and network connectivity to the Jenkins controller are available.
3. In Jenkins, go to **Manage Jenkins → Nodes → New Node**.
4. Give the agent a name and select **Permanent Agent**.
5. Configure the remote root directory, number of executors and a label.
6. Select a connection method, such as SSH or inbound agent.
7. Add the required credentials securely in Jenkins.
8. Save the configuration and confirm that the agent comes online.

I can then assign a pipeline to that agent using its label. For example, a job that needs a Linux environment can run on an agent labelled linux.

# 6. What kinds of Jenkins jobs and Jenkinsfiles have you written?

### Answer

Jenkins has a few common job types:

1. **Freestyle job:** Used for simpler build tasks configured through the Jenkins UI.
2. **Pipeline job:** Defines the build and deployment steps as code.
3. **Multibranch Pipeline:** Detects branches in a source-code repository and runs the Jenkinsfile for each branch.

My work has mainly involved application build and deployment workflows using Jenkins. In a Pipeline job, the Jenkinsfile defines stages such as source checkout, Maven build, testing, packaging and deployment.

A Jenkinsfile can use either **Declarative Pipeline** or **Scripted Pipeline** syntax. Declarative Pipeline is easier to read and maintain for standard delivery flows, so it is commonly used for structured pipelines.

# 7. Explain the CI/CD flow in Jenkins.

### Answer

A typical Jenkins CI/CD flow for a Java application is:

1. **Developer commits code:** The developer pushes code to Git.
2. **Pipeline starts:** A webhook or configured trigger starts Jenkins.
3. **Checkout:** Jenkins downloads the latest code from the repository.
4. **Build:** Maven compiles the application and downloads dependencies.
5. **Test:** Jenkins runs unit tests and publishes the results.
6. **Quality checks:** The pipeline can run code-quality and security checks if configured.
7. **Package:** Jenkins creates the application artifact.
8. **Docker image:** If the application is containerized, Jenkins builds the Docker image and pushes it to the approved registry.
9. **Deploy:** Jenkins or the deployment tool deploys the application to the target environment.
10. **Validation:** The team checks application health and performs smoke testing.

For production, I would include the required approval and change process before deployment.

# 8. How do you integrate Jenkins with AWS?

### Answer

I can integrate Jenkins with AWS using the AWS CLI, AWS plugins and IAM permissions.

The basic steps are:

1. Install the AWS CLI or required AWS plugin on the Jenkins agent.
2. Create an IAM role with only the permissions needed by the pipeline.
3. Attach the role to the EC2 instance running the Jenkins agent, or use an approved role-assumption method.
4. Configure the pipeline to use the AWS CLI or plugin.
5. Use it to access services such as S3, ECR, EC2 or EKS.
6. Check that the required permissions are working.

For example, I can run this command from the Jenkins agent:

~~~bash
# Check which AWS identity the Jenkins agent is using
aws sts get-caller-identity
~~~

I would never hardcode AWS access keys in the Jenkinsfile. Credentials should be managed through IAM roles or Jenkins Credentials with restricted access.

