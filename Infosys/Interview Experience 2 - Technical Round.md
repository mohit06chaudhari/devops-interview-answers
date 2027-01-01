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

I'm a DevOps Engineer with 5+ years of experience in AWS infrastructure management, enterprise Linux operations and production application delivery. I have been with Tata Consultancy Services (TCS) since April 2021 as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My work includes AWS infrastructure provisioning and operations using EC2, VPC, IAM, S3, EBS, EKS, ECS, Lambda, Route 53, Auto Scaling, load balancing and CloudWatch. I work with Terraform and CloudFormation for infrastructure provisioning; Git, Maven, Jenkins and GitLab CI/CD for build and deployment workflows; Docker, Kubernetes and Helm for application delivery; and CloudWatch, Prometheus, Grafana and Nagios for monitoring. I also use Python and Bash for operational automation and support production incidents, changes and releases with Development and QA teams. I hold RHCSA and Microsoft Azure Fundamentals certifications, and I cleared the AWS Certified Solutions Architect – Associate (SAA-C03) exam on 21 November 2026.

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
resource "aws_s3_bucket" "environment" { # Create S3 buckets for environments  # Declare the Terraform resource.
  for_each = toset(["dev", "test", "prod"]) # Create one bucket for each environment  # Set this Terraform value.

  bucket = "replace-with-unique-name-${each.key}" # Give each bucket a unique name  # Set this Terraform value.

  tags = { # Add tags to the bucket  # Set this Terraform value.
    Environment = each.key # Mark which environment this bucket belongs to  # Set this Terraform value.
    ManagedBy   = "Terraform" # Show that Terraform manages this bucket  # Set this Terraform value.
  } # End the tags block  # Explain this line in the example.
} # End the S3 bucket resource  # Explain this line in the example.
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
aws sts get-caller-identity  # Run the AWS CLI command.
~~~

I would never hardcode AWS access keys in the Jenkinsfile. Credentials should be managed through IAM roles or Jenkins Credentials with restricted access.


# 9. How do you back up Jenkins and Jenkins jobs?

### Answer

The main Jenkins data directory is called `JENKINS_HOME`. It contains the Jenkins configuration and job information.

My backup approach would be:

1. Back up the Jenkins configuration files.
2. Back up the jobs directory, which contains job configuration.
3. Back up required plugins and their versions.
4. Securely back up credentials and other required secrets. The Jenkins encryption keys needed to restore them must also be protected.
5. Store the backup in a secure location such as an encrypted S3 bucket.
6. Take an EBS snapshot if Jenkins is hosted on EC2 and the storage design supports it.
7. Test restoration periodically on a separate Jenkins instance.

I would also keep Jenkinsfiles in Git wherever possible. This gives us version history for pipeline changes.

I would not rely only on a backup file. I would test whether Jenkins can actually be restored and whether its jobs can run after recovery.

# 10. Write a declarative Jenkins pipeline.

### Answer

A simple Declarative Pipeline for a Maven application would look like this:

~~~groovy
pipeline { // Start the Jenkins pipeline  // Start the Jenkins pipeline.
    agent any // Run on any available Jenkins agent  // Choose where the pipeline runs.

    stages { // Start the pipeline stages  // Start the stages.

        stage('Checkout') { // Get the source code  // Name this stage.
            steps { // Start the checkout steps  // Start the stage steps.
                checkout scm // Download code from the configured Git repository  // Get the source code.
            } // End the checkout steps  // Configure this pipeline step.
        } // End the Checkout stage  // Configure this pipeline step.

        stage('Build') { // Build the Java application  // Name this stage.
            steps { // Start the build steps  // Start the stage steps.
                sh 'mvn clean compile' // Compile the application using Maven  // Run a shell command.
            } // End the build steps  // Configure this pipeline step.
        } // End the Build stage  // Configure this pipeline step.

        stage('Test') { // Run application tests  // Name this stage.
            steps { // Start the test steps  // Start the stage steps.
                sh 'mvn test' // Run the Maven unit tests  // Run a shell command.
            } // End the test steps  // Configure this pipeline step.
        } // End the Test stage  // Configure this pipeline step.

        stage('Package') { // Create the application package  // Name this stage.
            steps { // Start the package steps  // Start the stage steps.
                sh 'mvn package -DskipTests' // Create the package without running tests again  // Run a shell command.
            } // End the package steps  // Configure this pipeline step.
        } // End the Package stage  // Configure this pipeline step.

    } // End all stages  // Configure this pipeline step.
} // End the pipeline  // Configure this pipeline step.
~~~

The pipeline checks out the source code, builds it, runs tests and creates the package. In a real project, I can add image creation, registry upload, deployment and approval stages as required.

# 11. Write a Kubernetes Deployment YAML and explain every line.

### Answer

A basic Deployment YAML with three Nginx replicas would be:

~~~yaml
apiVersion: apps/v1              # Use the apps API  # Choose the Kubernetes API version.
kind: Deployment                 # Create a Deployment  # Choose the Kubernetes resource type.
metadata:                        # Start Deployment details  # Start the resource details.
  name: nginx-deployment         # Give the Deployment a name  # Set the resource name.
spec:                            # Start the desired configuration  # Start the desired configuration.
  replicas: 3                    # Run three Pods  # Set how many Pods should run.
  selector:                      # Tell Deployment which Pods it manages  # Select the Pods for this resource.
    matchLabels:                 # Match Pods using this label  # Explain this line in the example.
      app: nginx                 # Select Pods with app=nginx  # Explain this line in the example.
  template:                      # Define the Pod template  # Explain this line in the example.
    metadata:                    # Start Pod details  # Start the resource details.
      labels:                    # Add a label to the Pod  # Explain this line in the example.
        app: nginx               # This label must match the selector  # Explain this line in the example.
    spec:                        # Start container configuration  # Start the desired configuration.
      containers:                # List containers in the Pod  # Explain this line in the example.
        - name: nginx             # Give the container a name  # Add an item to the list.
          image: nginx            # Use the Nginx image  # Choose the container image.
          ports:                  # Declare container ports  # List the ports.
            - containerPort: 80    # Nginx listens on port 80  # Add an item to the list.
~~~

**Line-by-line explanation:**

- `apiVersion`: tells Kubernetes which API version to use.
- `kind`: tells Kubernetes that we want to create a Deployment.
- `metadata.name`: gives the Deployment its name.
- `spec.replicas`: tells Kubernetes to run three Pods.
- `selector.matchLabels`: tells the Deployment how to identify its Pods.
- `template`: defines how the Pods should be created.
- `template.metadata.labels`: adds the label to each new Pod.
- `containers`: lists the containers inside the Pod.
- `name`: gives the container its name.
- `image`: tells Kubernetes which container image to run.
- `containerPort`: declares the application port used inside the container.

The value under `matchLabels` must match the label under the Pod template. Otherwise, the Deployment will not correctly select its Pods.

# 12. Which Linux commands do you use, such as pwd, top and df -h?

### Answer

I use Linux commands for navigation, process monitoring, memory, disk and log troubleshooting.

~~~bash
# Show the current directory
pwd  # Explain this line in the example.

# List files and folders
ls -l  # Explain this line in the example.

# Show CPU and process usage
top  # View processes and resource usage.

# Show filesystem disk usage in human-readable format
df -h  # Check disk space.

# Show memory usage
free -h  # Check memory usage.

# Show the size of a directory
du -sh /var/log  # Check directory size.

# Show system uptime and load average
uptime  # Check system uptime and load.

# Show running processes
ps -ef  # List running processes.

# Check the status of a service
systemctl status nginx  # Check or manage a Linux service.

# View recent system logs
journalctl -u nginx  # Read system or service logs.

# Show the last lines of a log file
tail -n 50 /var/log/messages  # Explain this line in the example.
~~~

For example, if a server reports high disk usage, I start with `df -h` to identify the full filesystem and then use `du -sh` to find which directory is consuming space.

# 13. How do you create Datadog monitors, starting from agent installation?

### Answer

I understand the setup process, but Datadog is not listed as one of the monitoring tools I have used in my current production environment. My resume lists CloudWatch, Prometheus, Grafana and Nagios. So I would explain the Datadog process as follows:

1. **Get the API key:** Create or use the organization's Datadog account and get the API key.
2. **Install the Agent:** Install the Datadog Agent on the Linux or Windows servers that need monitoring.
3. **Configure the Agent:** Set the API key, Datadog site and required host tags.
4. **Verify the Agent:** Confirm that the Agent is running and that the host appears in Datadog.
5. **Configure integrations:** Enable the required integrations to collect metrics from services such as Nginx or databases.
6. **Create a monitor:** Go to Monitors, select New Monitor, and choose a metric monitor.
7. **Select the metric:** Choose the metric to monitor, such as CPU usage or memory usage.
8. **Set the condition:** Configure the threshold and evaluation period according to the application's agreed limits.
9. **Add notifications:** Add the appropriate team email, Slack or other notification channel.
10. **Test the alert:** Check that the monitor triggers and the correct team receives the notification.

For example, a CPU monitor can notify the support team when CPU usage remains above the approved limit for the configured period.

I would not choose an alert threshold randomly. I would use the application's baseline and agreed operational limits.

# 14. How do you create Datadog dashboards?

### Answer

I understand the process, although I have not listed Datadog as a production monitoring tool in my resume.

The basic steps are:

1. Open Datadog and go to **Dashboards**.
2. Select **New Dashboard**.
3. Give the dashboard a name, such as Production Application Health.
4. Select **Add Widget**.
5. Choose a widget such as a timeseries graph, query value or table.
6. Select the metric to display, such as CPU, memory, disk usage or request latency.
7. Add filters or tags for the environment, host or application.
8. Arrange the widgets so related metrics are together.
9. Save and share the dashboard with the team.

For an application dashboard, I would include CPU, memory, disk, request count, latency, error rate and application health. The exact dashboard depends on what the team needs to monitor.

# 15. How do you install Datadog agents on Linux and Windows?

### Answer

**On Linux:**

1. Get the Datadog API key and confirm the correct Datadog site.
2. Open a terminal with the required administrator/root permissions.
3. Run the official Datadog Agent installation command.
4. Verify that the Agent service is running.
5. Confirm that the server appears in the Datadog host list.

Simple example for Agent 7:

~~~bash
# Install the Datadog Agent using the organization's API key
DD_API_KEY="YOUR_API_KEY" DD_SITE="datadoghq.com" bash -c "$(curl -L https://install.datadoghq.com/scripts/install_script_agent7.sh)"  # Set a value used by the script.

# Check whether the Datadog Agent service is running
sudo systemctl status datadog-agent  # Explain this line in the example.

# Check the Agent status and enabled integrations
sudo datadog-agent status  # Explain this line in the example.
~~~

I would replace the API key and site with the values provided by the organization. I would never expose the API key in screenshots, tickets or shared logs.

**On Windows:**

1. Download the Datadog Agent MSI installer.
2. Run the installer as Administrator.
3. Enter the Datadog API key and correct Datadog site.
4. Complete the installation.
5. Open Windows Services and confirm that the DatadogAgent service is running.
6. Open Datadog Agent Manager or run the Agent status command to verify it.

A simple command-line installation example, from an elevated Command Prompt or PowerShell, is:

~~~powershell
# Install the Datadog Agent using the organization's API key
msiexec /qn /i datadog-agent-7-latest.amd64.msi APIKEY="YOUR_API_KEY" SITE="datadoghq.com"  # Set a value used by the script.
~~~

The installer file should be downloaded first, and the command should be run with administrator permissions.

# 16. Have you worked with Helm charts? What is a Helm chart?

### Answer

Yes. I have worked with Helm charts for Kubernetes application deployment support.

A Helm chart is a package that contains the Kubernetes configuration needed to deploy an application. It helps us reuse the same deployment configuration across different environments.

A chart commonly contains:

- **Chart.yaml:** Basic chart information, such as name and version.
- **values.yaml:** Default values such as image, replica count and ports.
- **templates/:** Kubernetes YAML templates for Deployments, Services and other resources.
- **charts/:** Optional dependent charts.

For example, instead of maintaining separate Deployment YAML files for development, QA and production, we can use one chart and provide different values for each environment.

Simple commands:

~~~bash
# Create a sample Helm chart
helm create myapp  # Run the Helm command.

# Install the chart in Kubernetes
helm install myapp ./myapp  # Run the Helm command.

# Update the installed chart after changing its values
helm upgrade myapp ./myapp  # Run the Helm command.
~~~

The main benefit is reusable and consistent Kubernetes deployment configuration. We can change values for each environment without maintaining completely separate YAML files.

---

## Accuracy Notes

- The experience and skills answer is based on the latest supplied resume: 5+ years at TCS, AWS infrastructure, Linux, Terraform, CloudFormation, Ansible, Jenkins/GitLab CI/CD, Docker, Kubernetes/Helm, monitoring, Bash/Python and RHCSA, Azure Fundamentals and AWS Solutions Architect – Associate.
- The resume supports Jenkins build and deployment workflow experience. The Jenkins examples are practical interview explanations; do not claim to have independently built every job type or configured every agent connection method unless that matches your work.
- Datadog is not listed in the latest resume. Answers 13–15 explicitly distinguish technical understanding from confirmed production hands-on experience.
- The AWS architecture, Terraform example, Jenkins pipeline, Kubernetes YAML and Helm commands are illustrative interview examples, not claims that this exact configuration is currently deployed at TCS.
- Use your actual Jenkins tool names, agent setup, backup frequency, AWS permissions and environment details if the interviewer asks for specifics.

## Official Technical References

### AWS
- [AWS Well-Architected: Deploy the workload to multiple locations](https://docs.aws.amazon.com/wellarchitected/2025-02-25/framework/rel_fault_isolation_multiaz_region_system.html)
- [AWS Well-Architected: Load balancing](https://docs.aws.amazon.com/wellarchitected/2024-06-27/framework/perf_networking_load_balancing_distribute_traffic.html)
- [Amazon RDS Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)

### Terraform
- [Terraform for_each](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each)
- [Terraform modules overview](https://developer.hashicorp.com/terraform/tutorials/modules/module)
- [Terraform S3 backend and state locking](https://developer.hashicorp.com/terraform/language/backend/s3)

### Jenkins
- [Using Jenkins agents](https://www.jenkins.io/doc/book/using/using-agents/)
- [Jenkins Pipeline](https://www.jenkins.io/doc/book/pipeline/)
- [Backing up and restoring Jenkins](https://www.jenkins.io/doc/book/system-administration/backing-up/)

### Datadog
- [Datadog Agent overview](https://docs.datadoghq.com/agent/)
- [Install and configure the Agent on Linux](https://docs.datadoghq.com/agent/supported_platforms/linux/)
- [Install the Agent on Windows](https://docs.datadoghq.com/agent/supported_platforms/windows/)
- [Agent status and commands](https://docs.datadoghq.com/agent/configuration/agent-commands/)
- [Create a metric monitor](https://docs.datadoghq.com/monitors/types/metric/)
- [Create dashboards and add widgets](https://docs.datadoghq.com/dashboards/widgets/)

### Kubernetes and Helm
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Helm chart structure](https://docs.helm.sh/docs/topics/charts/)
- [Helm getting started](https://docs.helm.sh/docs/chart_template_guide/getting_started/)

## Resume Alignment

The candidate profile is aligned exclusively to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(7).pdf**: **DevOps Engineer** with 5+ years of experience; TCS (April 2021–Present) as an AWS Dev Operations Engineer in Cloud Infrastructure Operations; Pune, India; serving notice period with one month remaining; B.E. Mechanical Engineering, University of Mumbai, 2019; AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals. The resume supports AWS infrastructure operations, Terraform, CloudFormation, Ansible, Jenkins, GitLab CI/CD, Git/GitHub/GitHub Actions, Docker, Kubernetes (EKS, GKE, Minikube), Helm, monitoring, Python and Bash. Linux administration is a supporting skill, not the candidate’s primary job title. GCP is listed in the skills section, but the resume does not state GCP-only years or give detailed GCP project responsibilities. The resume does not name a client or a specific project. Do not claim tools, implementation details, project metrics or ownership that the resume does not support. Preserve each interviewer question exactly as provided.
