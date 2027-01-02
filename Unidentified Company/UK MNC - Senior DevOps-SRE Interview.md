# Interview Questions : Unidentified UK MNC – Senior DevOps / SRE Interview

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

## Questions

1. Where are you from?
2. Are you married?
3. How should I pronounce your name?
4. Your CV has project dates that do not match your professional experience dates. Is this the latest CV, or do you have
a more updated version?
5. It looks like you were working on two projects at the same time in August 2025. Is that correct?
6. Where did you do your engineering?
7. You passed out in September 2020, right?
8. Your first experience is showing as Junior DevOps Engineer at Nam Global. Is that your last company?
9. The company order and dates look out of order. Is it a formatting issue?
10. Where do you currently work?
11. Can you tell me about the Fourth TestOps project you mentioned?
12. So your role was to take the developers' code and automate the deployments, correct?
13. Have you worked only on AWS, or have you also worked with other cloud providers?
14. You mentioned golden AMIs. Did you take a base image such as RHEL or Ubuntu and create your own custom
image?
15. What tool did you use to create that custom image?
16. Do you know any other tools used to build custom images apart from the built-in AWS option?
17. Between Python and Bash, which one is your stronger skill?
18. Can you explain the Python script you created for EC2 scheduling?
19. You said you used Bash scripts for deployment. What was the setup?
20. You mentioned cron jobs and log rotation. Can you explain what you implemented?
21. What do you do with the archived ZIP files after some time?
22. Tell me about your CI/CD experience. Which tools have you used?
23. Can you walk me through your CI/CD pipeline?
24. In a Jenkinsfile, have you written a function once and called it from multiple stages?
25. How would you resolve a domain name to a particular IP address in a Linux environment?
26. What are the different deployment strategies?
27. Do you have experience with Infrastructure as Code?
28. What is one of the most important files for Terraform to track the infrastructure?
29. Where do you normally store the Terraform state file in AWS?
30. In Terraform, which block tells it which cloud provider to use?
31. If a load balancer is not an option, what alternative could you use?
32. For health checks, what if you need to run multiple checks before declaring an endpoint healthy?
33. Can you send a custom query, check the response and then mark the endpoint healthy?
34. How would you put this custom health check into the proxy configuration? Have you worked with a proxy such as
HAProxy?
35. Which Linux distributions have you used?

## Interview Questions Category wise

### 1. Introduction / Personal Details / CV Validation
1. Where are you from?
2. Are you married?
3. How should I pronounce your name?
4. Your CV has project dates that do not match your professional experience dates. Is this the latest CV, or do you have
a more updated version?
5. It looks like you were working on two projects at the same time in August 2025. Is that correct?
6. Where did you do your engineering?
7. You passed out in September 2020, right?
8. Your first experience is showing as Junior DevOps Engineer at Nam Global. Is that your last company?
9. The company order and dates look out of order. Is it a formatting issue?
10. Where do you currently work?
11. Can you tell me about the Fourth TestOps project you mentioned?

### 2. DevOps Role / Cloud / Machine Images
12. So your role was to take the developers' code and automate the deployments, correct?
13. Have you worked only on AWS, or have you also worked with other cloud providers?
14. You mentioned golden AMIs. Did you take a base image such as RHEL or Ubuntu and create your own custom
image?
15. What tool did you use to create that custom image?
16. Do you know any other tools used to build custom images apart from the built-in AWS option?

### 3. Scripting / Scheduling / Log Management
17. Between Python and Bash, which one is your stronger skill?
18. Can you explain the Python script you created for EC2 scheduling?
19. You said you used Bash scripts for deployment. What was the setup?
20. You mentioned cron jobs and log rotation. Can you explain what you implemented?
21. What do you do with the archived ZIP files after some time?

### 4. CI/CD / Jenkins
22. Tell me about your CI/CD experience. Which tools have you used?
23. Can you walk me through your CI/CD pipeline?
24. In a Jenkinsfile, have you written a function once and called it from multiple stages?

### 5. Linux Networking / DNS
25. How would you resolve a domain name to a particular IP address in a Linux environment?

### 6. Deployment Strategies / Infrastructure as Code / Terraform
26. What are the different deployment strategies?
27. Do you have experience with Infrastructure as Code?
28. What is one of the most important files for Terraform to track the infrastructure?
29. Where do you normally store the Terraform state file in AWS?
30. In Terraform, which block tells it which cloud provider to use?

### 7. Load Balancing / Proxy / Health Checks
31. If a load balancer is not an option, what alternative could you use?
32. For health checks, what if you need to run multiple checks before declaring an endpoint healthy?
33. Can you send a custom query, check the response and then mark the endpoint healthy?
34. How would you put this custom health check into the proxy configuration? Have you worked with a proxy such as
HAProxy?

### 8. Linux Operating Systems
35. Which Linux distributions have you used?

# 🎯 Summary Insight

This interview tested both CV accuracy and practical Senior DevOps/SRE knowledge. The first part was not just an introduction: the interviewer challenged project dates, company order, employer history, graduation date and a project name. Those details must be reconciled against the exact CV that was sent for the interview before giving a definitive answer.

The current source-of-truth resume for this repository is **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**. It identifies the candidate as a DevOps and Cloud Infrastructure Engineer with 5+ years of experience at TCS from April 2021 to the present, with a B.E. in Mechanical Engineering from the University of Mumbai in 2019. It does not list Nam Global, the Fourth TestOps project, overlapping project dates in August 2025, golden AMI creation, an EC2 scheduling script, logrotate implementation, Packer or HAProxy hands-on experience. The answers therefore distinguish confirmed profile facts from technical explanations and details that must be checked against the CV actually received by the interviewer.

The technical topics are image building, Bash/Python automation, EC2 lifecycle scheduling, cron and log retention, CI/CD, reusable Jenkins pipeline functions, DNS resolution, deployment strategies, Terraform state/provider configuration, and HAProxy health checks. The examples below explain the approach but must not be presented as completed personal work unless they match the candidate's actual work.

# Answers

# 1. Where are you from?

### Answer

I am currently based in Pune, Maharashtra, India.

If the interviewer is asking about my hometown or where I originally come from, I would give my actual hometown separately rather than confuse it with my current work location.

# 2. Are you married?

### Answer

Yes, I am married.

# 3. How should I pronounce your name?

### Answer

It is pronounced **Mohit Chow-dha-ree**. You can call me Mohit.

# 4. Your CV has project dates that do not match your professional experience dates. Is this the latest CV, or do you have
a more updated version?

### Answer

Thank you for pointing that out. The latest resume I am using is the DevOps Engineer version. It shows my employment at Tata Consultancy Services from April 2021 to the present.

The project dates should align with the actual project allocation and transition dates. I do not want to give you an incorrect date from memory, so I would cross-check the version you received against the confirmed project records and share a corrected, consistent copy. I will also make sure the overall employment dates and project timelines are clearly separated.

**Preparation note:** Do not tell the interviewer that the CV is correct if the project dates actually conflict. The current resume V8 does not provide a project-by-project date history, so the exact dates must be checked against the CV submitted for this interview.

# 5. It looks like you were working on two projects at the same time in August 2025. Is that correct?

### Answer

I would like to clarify the dates before confirming that. Sometimes a project transition or handover can create an overlap in the recorded allocation dates, but I do not want to assume that is what happened here.

The latest resume I am using does not list project-level dates or identify two simultaneous projects in August 2025. I would verify the exact allocation dates and explain whether it was a genuine parallel responsibility or a date-formatting issue.

**Preparation note:** Only say the projects overlapped because of transition, support or parallel allocation if that is what actually happened. Do not invent a reason.

# 6. Where did you do your engineering?

### Answer

I completed my Bachelor of Engineering in Mechanical Engineering from the **University of Mumbai**.

# 7. You passed out in September 2020, right?

### Answer

The latest resume I am using records my B.E. in Mechanical Engineering from the University of Mumbai in **2019**. It does not show September 2020 as my passing-out date.

I would like to verify the exact date against my final marksheet or degree certificate. If the official completion date is different from the resume, I will correct the CV so the education details are accurate.

**Preparation note:** The resume currently says 2019. Do not confirm September 2020 unless the official education record supports it.

# 8. Your first experience is showing as Junior DevOps Engineer at Nam Global. Is that your last company?

### Answer

The latest resume I am using lists Tata Consultancy Services from April 2021 to the present, where my designation is AWS Dev Operations Engineer in Cloud Infrastructure Operations. It does not list Nam Global.

It looks like you may be referring to a different version of my CV. I would like to reconcile the version you received with my latest employment history so I can explain the company sequence and dates correctly.

**Preparation note:** Do not confirm or deny Nam Global as an employer from resume V8 alone. The latest supplied resume does not contain that company or a Junior DevOps Engineer role.

# 9. The company order and dates look out of order. Is it a formatting issue?

### Answer

Thank you for highlighting it. The employment timeline should be presented clearly in reverse chronological order, with each company's joining and relieving dates separated from project dates.

The latest resume I am using shows TCS from April 2021 to the present. If the version you received has a different company order or inconsistent dates, I would correct the formatting and cross-check every date before resending it. I would not want a formatting issue to create confusion about my actual experience.

# 10. Where do you currently work?

### Answer

I currently work at **Tata Consultancy Services (TCS)** as an **AWS Dev Operations Engineer in Cloud Infrastructure Operations**. My employment began in April 2021.

My responsibilities include AWS infrastructure provisioning and operations, Terraform and CloudFormation, CI/CD and build workflows, Docker and Kubernetes deployment support, monitoring, Linux operations, automation, and production incident and change management.

# 11. Can you tell me about the Fourth TestOps project you mentioned?

### Answer

I want to make sure I am referring to the correct project. The latest resume I am using does not contain a project named **Fourth TestOps**, so I do not want to describe a project that may belong to an older CV version or a different section.

My current resume describes my work in AWS cloud infrastructure operations and application delivery. If you can point me to the specific project entry you are referring to, I can clarify its scope, responsibilities, tools and dates accurately.

**Preparation note:** This is a CV reconciliation question, not an invitation to invent a project. Confirm what “Fourth TestOps” refers to in the CV the interviewer received before the interview.

# 12. So your role was to take the developers' code and automate the deployments, correct?

### Answer

That is one part of my role, but my responsibilities are broader than only deployment automation.

I support application build and deployment workflows using Git, Maven, Jenkins and GitLab CI/CD. I also support Docker packaging and Kubernetes deployments with Helm. Alongside that, I work on AWS infrastructure operations, Terraform and CloudFormation changes, monitoring, Linux administration, automation and production incident and change management.

I coordinate with Development and QA teams so that builds, deployments and infrastructure changes are validated properly.

# 13. Have you worked only on AWS, or have you also worked with other cloud providers?

### Answer

AWS is my primary cloud platform and the area where my strongest infrastructure operations experience is focused. I have worked with services such as EC2, VPC, IAM, S3, EBS, ELB/ALB, Auto Scaling, EKS, ECS, Lambda, Route 53 and CloudWatch.

My resume also lists GCP, Microsoft Azure and VMware as other platforms in my technical background. I would describe my depth accurately: AWS is my main hands-on cloud focus, while I would discuss my GCP, Azure and VMware exposure according to the specific work I have performed on each.

# 14. You mentioned golden AMIs. Did you take a base image such as RHEL or Ubuntu and create your own custom
image?

### Answer

Yes, that is the general idea of a golden AMI. We start with an approved base image, such as RHEL or Ubuntu, and customise it so that new EC2 instances are launched with a consistent and approved configuration.

A typical image-building process would be:

1. Select and verify the approved base AMI.
2. Apply required operating-system patches.
3. Install approved packages, monitoring agents and operational tools.
4. Apply security hardening and standard configuration.
5. Remove temporary files, credentials and build-specific data.
6. Run security and functional validation.
7. Create and version the AMI, then test it by launching a new instance.
8. Publish or share the approved image with the required accounts or environments.

This helps reduce manual setup and keeps server builds consistent.

**Experience boundary:** The current resume mentions EC2 operations, AMIs, infrastructure lifecycle and security, but it does not explicitly describe building golden AMIs. Explain the process as technical knowledge unless you can confirm the exact custom-image work you personally performed.

# 15. What tool did you use to create that custom image?

### Answer

AWS provides **EC2 Image Builder**, which can automate the image pipeline. We can define a base image, add build components such as patches and software, run validation components, and produce a new AMI.

Another approach is to launch an EC2 instance from an approved base AMI, configure it, validate it and create an AMI from that instance.

I would name the tool I personally used only after checking the actual implementation. The latest resume does not identify EC2 Image Builder or another image-building tool as a hands-on project skill.

# 16. Do you know any other tools used to build custom images apart from the built-in AWS option?

### Answer

Yes. One widely used tool is **HashiCorp Packer**. It can create repeatable machine images for different platforms from a template. For AWS, it can launch a temporary EC2 build instance, provision it with the required packages and configuration, and create an AMI.

We can also use **Ansible** as a configuration tool during the image build to install packages and apply standard settings. Ansible helps with configuration, while Packer or EC2 Image Builder manages the image-building workflow.

For RHEL environments, image creation can also use tools such as **osbuild-composer**. The right option depends on the operating system, cloud platform and existing automation process.

Packer and osbuild-composer are not listed in the latest resume. I can explain their purpose, but I should not claim hands-on implementation unless I have actually used them. [AWS EC2 Image Builder documentation](https://docs.aws.amazon.com/imagebuilder/latest/userguide/what-is-image-builder.html) | [HashiCorp Packer documentation](https://developer.hashicorp.com/packer/docs/intro)

# 17. Between Python and Bash, which one is your stronger skill?

### Answer

I use both, but I choose them based on the task.

For Linux administration and command-line operations, Bash is very useful for combining commands, checking services, filesystems, logs and system health. Python is better when I need more structured logic, file processing, reporting or API integration.

My resume lists both Bash and Python for system-administration automation. I would describe my strongest one based on the scripts I have personally written and can explain in detail, rather than overstating proficiency in either language.

# 18. Can you explain the Python script you created for EC2 scheduling?

### Answer

The latest resume confirms Python automation and AWS EC2 operations, but it does not specifically mention an EC2 scheduling script. So I should only call this my own project if I actually built it.

The usual design for an EC2 scheduling script is:

1. Use the AWS SDK for Python, called Boto3, to connect to EC2.
2. Identify the instances using tags or an approved instance list.
3. Check the current instance state before taking action.
4. Start instances during the required working hours.
5. Stop eligible instances outside working hours.
6. Exclude production or critical instances that must remain running.
7. Log each action and report failures.

The script should use an IAM role with least-privilege permissions rather than hard-coded access keys. It should also handle time zones, holidays, maintenance windows and Auto Scaling-managed instances carefully.

A typical architecture could use EventBridge Scheduler to trigger a Lambda function, and the function could use Boto3 to start or stop the tagged instances. A standalone Python script could also be scheduled through cron, depending on the environment.

If I am asked about the exact script I created, I should explain its actual trigger, filters, Python functions, IAM permissions, logging and exception handling. I should not claim EventBridge, Lambda or Boto3 implementation as my personal work unless I used them.

# 19. You said you used Bash scripts for deployment. What was the setup?

### Answer

A typical Bash-based deployment setup uses a script to make the deployment steps repeatable. The script may be called from Jenkins or GitLab CI/CD after a developer pushes code.

The flow can be:

1. Receive the target environment and build version as inputs.
2. Check required variables and confirm the target environment.
3. Download or locate the approved build artifact.
4. Run basic pre-deployment checks.
5. Deploy the artifact or update the application configuration.
6. Check the service status or deployment rollout.
7. Run a health check and print a clear success or failure result.
8. Exit with a non-zero status if a critical step fails, so the pipeline stops.

For Kubernetes workloads, the pipeline may update a Helm release or deploy the approved manifest and then wait for rollout validation.

My resume confirms Bash automation and build/deployment workflow experience, but it does not specify a particular Bash deployment script. I would describe the actual script, server or Kubernetes target, trigger and rollback handling only if those match the work I performed.

# 20. You mentioned cron jobs and log rotation. Can you explain what you implemented?

### Answer

Cron is used to schedule commands or scripts at a defined time. For example, a job can run a report or system check every day at a specific time.

A cron entry has five schedule fields followed by the command:

~~~cron
# Run the server health check every day at 2 AM.
0 2 * * * /opt/scripts/health-check.sh
~~~

This runs the script daily at 2:00 AM, based on the server's configured time zone.

For log rotation, Linux commonly uses the **logrotate** utility. Its configuration defines how often logs rotate, how many old copies are retained, whether they are compressed, and whether an application needs to be signalled to reopen its log file.

A typical policy might rotate a log daily, retain a fixed number of archives, compress older files and remove them after the retention policy allows it. The exact settings depend on application and compliance requirements.

I would check the configuration under /etc/logrotate.conf and /etc/logrotate.d, then check the cron job or systemd timer that invokes logrotate on that distribution.

**Experience boundary:** My resume explicitly lists cron/crontab and Bash/Python automation. It does not specifically state that I implemented logrotate policies. I should only describe a log-rotation configuration I personally changed or maintained if that is accurate.

# 21. What do you do with the archived ZIP files after some time?

### Answer

I follow the application's and organisation's log-retention policy. I do not keep archived ZIP files indefinitely on the application server.

The usual process is:

1. Check the retention period and whether the logs are needed for audit, troubleshooting or compliance.
2. Move required archives to approved central storage, such as Amazon S3.
3. Enable encryption and restrict access through IAM.
4. Apply an S3 Lifecycle policy to transition older archives to a lower-cost storage class, such as S3 Glacier storage, when suitable.
5. Delete the archives only after the approved retention period expires.
6. Ensure sensitive information is protected and that any required restore process is tested.

My resume includes S3 lifecycle policies and backup/storage operations, so I can explain the storage lifecycle. The exact retention period must come from the organisation's policy, not an assumed number.

# 22. Tell me about your CI/CD experience. Which tools have you used?

### Answer

I have worked with application build and deployment workflows using Git, Maven, Jenkins and GitLab CI/CD. My resume also lists GitHub Actions and AWS CodePipeline.

For containerised applications, I support Docker image packaging and Kubernetes deployments with Helm. The pipeline helps automate source checkout, build, testing, image packaging, publishing to the configured registry and deployment validation.

I have worked with these tools across application delivery workflows, but I would not say that all of them are used together in one pipeline. The actual CI/CD platform depends on the project.

# 23. Can you walk me through your CI/CD pipeline?

### Answer

For a banking Java service, such as an account or payment API, the flow starts when a developer pushes code to Git and raises a pull request. The pipeline checks out the approved source and runs the build using Maven.

The stages are:

1. **Source:** Checkout the branch or approved commit from Git.
2. **Build:** Run Maven to compile and package the application.
3. **Test:** Execute unit tests and publish the test result.
4. **Quality and security:** Run the configured code-quality, dependency and security checks.
5. **Package:** Build a Docker image using the application artifact.
6. **Publish:** Tag the image with a unique version or commit ID and push it to the approved container registry.
7. **Deploy:** Deploy to the target environment using Kubernetes and Helm, following the project's release process.
8. **Validate:** Check rollout status, Pod readiness, service health and the approved banking test flow.
9. **Promote:** After approval and validation, promote the same version through the next environment.

In a production environment, I would also include credentials management, approval gates, release records, rollback steps and notifications.

My resume confirms Jenkins and GitLab CI/CD workflows, Git, Maven, Docker, Kubernetes and Helm. I would use the actual project pipeline tool when describing a specific implementation.

# 24. In a Jenkinsfile, have you written a function once and called it from multiple stages?

### Answer

Yes. In a Jenkins Declarative Pipeline, I can define a Groovy function outside the pipeline block and call it from multiple stages. This avoids repeating the same logic.

For example:

~~~groovy
def showStep(String name) { echo "Running: " + name } // Reuse this small helper.
pipeline { // Start the banking service pipeline.
    agent any // Use an available agent.
    stages { // Define the build and test stages.
        stage('Build') { steps { script { showStep('Build') } } } // Run the build step.
        stage('Test') { steps { script { showStep('Test') } } } // Run the test step.
    } // End the stages.
} // End the pipeline.
~~~

For a larger team or multiple Jenkinsfiles, I would normally move common functions into a **Jenkins Shared Library**. That makes the code reusable across multiple pipelines and easier to maintain.

# 25. How would you resolve a domain name to a particular IP address in a Linux environment?

### Answer

I can use commands such as getent, dig, host or nslookup.

~~~bash
# Use the system name-service configuration to resolve the hostname.
getent hosts example.com  # Resolve the name using the server's DNS settings.

# Query the DNS A record.
dig example.com A  # Query the DNS A record.

# Return only the IPv4 address records.
dig +short example.com A  # Print only the returned IPv4 addresses.

# Resolve the hostname with the host command.
host example.com  # Check the hostname and its resolved address.

# Check the configured DNS resolver and lookup result.
nslookup example.com  # Check DNS resolution.
~~~

If I specifically need to test a domain against one known IP without changing DNS, I can use curl with the resolve option:

~~~bash
# Send the request to the specified IP while retaining the hostname for HTTP Host and TLS SNI.
curl --resolve example.com:443:192.0.2.10 https://example.com/  # Test the HTTP endpoint.
~~~

The /etc/hosts file can also provide a local static name-to-IP mapping, but I would use it only when that is appropriate and approved.

# 26. What are the different deployment strategies?

### Answer

The common deployment strategies are:

1. **Recreate:** Stop the old version and deploy the new version. It is simple, but causes downtime during the replacement.
2. **Rolling deployment:** Replace old instances or Pods gradually. It reduces downtime and is commonly used for Kubernetes Deployments.
3. **Blue-green deployment:** Keep the current version as blue, deploy the new version to green, validate it, and then switch traffic. Rollback can be done by switching traffic back.
4. **Canary deployment:** Send a small percentage of traffic to the new version first. If the metrics and application behaviour are healthy, gradually increase traffic.
5. **A/B deployment:** Route selected user groups to different application versions to compare behaviour or business outcomes.

The choice depends on application architecture, availability requirements, traffic-control capability, database compatibility, monitoring and rollback needs.

My resume mentions support for blue-green, rolling and canary deployment approaches. I would explain the specific method and level of responsibility I handled in the relevant project.

# 27. Do you have experience with Infrastructure as Code?

### Answer

Yes. I have worked with Terraform and AWS CloudFormation for infrastructure provisioning and repeatable infrastructure changes.

With Terraform, I define the required infrastructure in configuration files, use variables and reusable modules where appropriate, review the execution plan and apply approved changes.

I have also worked with Ansible for configuration management. The main benefit of Infrastructure as Code is that infrastructure changes become version-controlled, reviewable, repeatable and easier to maintain across environments.

# 28. What is one of the most important files for Terraform to track the infrastructure?

### Answer

The Terraform **state file**, normally named **terraform.tfstate**, is one of the most important files.

It stores the mapping between the resources declared in Terraform configuration and the actual resources managed by Terraform. Terraform uses it when it creates an execution plan and decides what needs to change.

The state can contain sensitive information, so it must be protected. For team environments, I use a remote backend rather than committing the state file into Git.

# 29. Where do you normally store the Terraform state file in AWS?

### Answer

I would normally store the Terraform state remotely in an **Amazon S3 bucket**.

For production use, I would enable bucket versioning, encryption and strict IAM access controls. I would also configure state locking so two engineers or pipelines do not modify the same state at the same time.

I would keep separate state keys for different environments or infrastructure components. For example, development and production should not unintentionally share the same state file.

A simplified backend configuration is:

~~~hcl
terraform {  # Start the Terraform backend settings.
  backend "s3" {  # Store remote state in an S3 bucket.
    bucket       = "company-terraform-state"  # Name the bucket that stores state.
    key          = "prod/network/terraform.tfstate"  # Store the production network state here.
    region       = "ap-south-1"  # Use the region containing the bucket.
    encrypt      = true  # Encrypt the state file at rest.
    use_lockfile = true  # Lock state during Terraform changes.
  }  # End this block.
}  # End this block.
~~~

The bucket name and key above are examples. In an actual project, I would use the approved backend, account, region, permissions and locking configuration.

# 30. In Terraform, which block tells it which cloud provider to use?

### Answer

The **provider block** tells Terraform which provider to use and configures its settings, such as the AWS region.

For example:

~~~hcl
provider "aws" {  # Configure the provider.
  region = "ap-south-1"  # Deploy AWS resources in this region.
}  # End this block.
~~~

The provider plugin is declared in the terraform required_providers block, while the provider block configures the provider instance.

# 31. If a load balancer is not an option, what alternative could you use?

### Answer

One option is to use a reverse proxy such as **HAProxy** or **Nginx** on an EC2 instance. It can accept incoming connections, check backend health and distribute traffic across multiple application servers.

Another option is DNS-based routing through Amazon Route 53, using routing policies and health checks. However, DNS-based failover depends on DNS caching and TTL behaviour, so it may not switch traffic as immediately as a proxy.

For an application that requires local or client-side balancing, service discovery and client-side load balancing can also be considered.

The right choice depends on whether the requirement is Layer 4 or Layer 7 routing, health-based failover, TLS termination, high availability and operational overhead. If HAProxy itself is used, it also needs redundancy so it does not become a single point of failure.

# 32. For health checks, what if you need to run multiple checks before declaring an endpoint healthy?

### Answer

I would avoid marking a banking payment endpoint healthy based only on whether its port is open. I would check the application readiness and the dependencies needed to serve account or payment requests.

A good design is to expose an application readiness endpoint, such as /readyz. The application endpoint can verify the required dependencies, for example:

- Application process is running and able to serve requests.
- Database connection is available.
- Required cache or messaging dependency is reachable, if the application needs it.
- Required downstream banking service is responding.
- The application is not in a maintenance or startup state.

The readiness endpoint should return success only when all mandatory checks pass. If the payment service cannot reach its required database or downstream dependency, it should return an unhealthy status. A health check should not create a real payment; transaction validation should use a separate approved test flow.

I would keep liveness and readiness separate. Liveness should answer whether the process needs to be restarted; readiness should answer whether it should receive traffic. I would not make a temporary downstream issue cause unnecessary process restarts.

# 33. Can you send a custom query, check the response and then mark the endpoint healthy?

### Answer

Yes. A proxy such as HAProxy can send a custom HTTP request to a health endpoint and inspect the response.

For example, it can send a GET request to /readyz and expect HTTP 200. It can also check for a specific response string if the application returns one.

The application should perform the dependency checks and return the correct health status. The proxy then uses that response to decide whether the backend server should remain in the traffic pool.

I would also configure an interval, timeout, failure threshold and recovery threshold so that one temporary network delay does not immediately mark a healthy application as down.

# 34. How would you put this custom health check into the proxy configuration? Have you worked with a proxy such as
HAProxy?

### Answer

In HAProxy, I would configure an HTTP health check in the backend section. I can define the HTTP method, endpoint, expected response and health-check interval.

For example:

~~~haproxy
backend application_servers  # Define the application server group.
    # Enable HTTP-based health checks.
    option httpchk  # Enable HTTP health checks.

    # Send a GET request to the application's readiness endpoint.
    http-check send meth GET uri /readyz ver HTTP/1.1 hdr Host app.example.com  # Request the application's readiness endpoint.

    # Consider the server healthy only when it returns HTTP 200.
    http-check expect status 200  # Treat HTTP 200 as a healthy response.

    # Define the backend application server and health-check thresholds.
    server app1 10.0.1.10:8080 check inter 5s fall 3 rise 2  # Check every five seconds; mark down after three failures.
~~~

Here, inter 5s means HAProxy checks every five seconds, fall 3 means three consecutive failures mark the server down, and rise 2 means two consecutive successful checks are needed before it is marked healthy again.

If the requirement is to check multiple endpoints, supported HAProxy versions can run a sequence of HTTP checks. For example, the proxy can query two local application components on different ports. If either check fails, the overall health check fails.

~~~haproxy
backend application_servers  # Define the application server group.
    # Enable HTTP health checks.
    option httpchk  # Enable HTTP health checks.

    # Connect to the first component.
    http-check connect port 8081  # Connect to the first application component.

    # Check the first component's health endpoint.
    http-check send meth GET uri /health  # Check the first component's health endpoint.

    # Connect to the second component.
    http-check connect port 8082  # Connect to the second application component.

    # Check the second component's readiness endpoint.
    http-check send meth GET uri /ready  # Check the second component's readiness endpoint.

    # Define the application server.
    server app1 10.0.1.10:8080 check inter 5s fall 3 rise 2  # Check every five seconds; mark down after three failures.
~~~

In practice, if the application can expose one reliable readiness endpoint that checks all required dependencies, I prefer that because it keeps the proxy configuration simpler.

I understand the HAProxy health-check approach, but HAProxy is not listed as a hands-on tool in my latest resume. I would explain this as technical knowledge unless I have actually configured HAProxy in a real environment. [HAProxy health-check documentation](https://www.haproxy.com/documentation/haproxy-configuration-tutorials/reliability/health-checks/)

# 35. Which Linux distributions have you used?

### Answer

My resume lists the following operating systems:

- **RHEL**
- **SUSE**
- **CentOS 7**
- **Ubuntu**

It also lists **Solaris** and **HP-UX**, which are Unix operating systems.

My Linux administration work includes users and groups, filesystems, permissions, packages, patching and LVM. I would explain the distribution-specific commands based on the environment. For example, RHEL and CentOS commonly use DNF or YUM, SUSE uses Zypper, and Ubuntu uses APT.

---

# Accuracy Notes

- **Source of truth:** DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf. It lists DevOps and Cloud Infrastructure Engineer, 5+ years, TCS April 2021–Present, AWS Dev Operations Engineer in Cloud Infrastructure Operations, B.E. Mechanical Engineering from University of Mumbai in 2019, Pune, India, and approximately one month remaining in the notice period.
- The latest resume does not list Nam Global, a Junior DevOps Engineer role, Fourth TestOps, project-level dates for August 2025, or a September 2020 graduation date. Questions 4–9 and 11 must be reconciled against the exact CV the interviewer received before the candidate confirms those details.
- The resume supports AWS as the primary cloud platform and also lists GCP, Microsoft Azure and VMware. It does not name EC2 scheduling as a specific Python project.
- The resume lists Bash and Python automation, cron/crontab, Git, GitHub, GitHub Actions, Jenkins, GitLab CI/CD, AWS CodePipeline, Maven, Docker, Kubernetes, Helm, Terraform, CloudFormation and Ansible. It does not describe a specific EC2 scheduling script, custom Bash deployment script, logrotate policy, Packer build, EC2 Image Builder pipeline or HAProxy implementation.
- Golden AMIs, EC2 Image Builder, Packer, osbuild-composer and HAProxy are explained as technical concepts. Do not present them as personally implemented tools unless confirmed.
- AWS EC2 Image Builder and Packer are established ways to automate custom machine images. Ansible can provision/configure the build image but is not itself an image builder. [AWS EC2 Image Builder](https://docs.aws.amazon.com/imagebuilder/latest/userguide/what-is-image-builder.html) | [HashiCorp Packer](https://developer.hashicorp.com/packer/docs/intro)
- The HAProxy multiple HTTP endpoint example follows the documented send/connect health-check sequence. Confirm syntax against the HAProxy version deployed in the actual environment before using it. [HAProxy Health Checks](https://www.haproxy.com/documentation/haproxy-configuration-tutorials/reliability/health-checks/)
- The Terraform S3 backend example is illustrative. The actual bucket, key, region, encryption, IAM and state-locking settings must follow the organisation's platform standards.
- Do not invent project names, company dates, automation outcomes, time savings, custom image tools or production proxy experience. Where a specific implementation is not established by the resume, explain the technical approach and clearly separate it from personal hands-on experience.

## Technical References

- [AWS EC2 Image Builder – What is Image Builder?](https://docs.aws.amazon.com/imagebuilder/latest/userguide/what-is-image-builder.html)
- [HashiCorp Packer – Documentation](https://developer.hashicorp.com/packer/docs)
- [HashiCorp Packer – Introduction](https://developer.hashicorp.com/packer/docs/intro)
- [HAProxy – Health checks](https://www.haproxy.com/documentation/haproxy-configuration-tutorials/reliability/health-checks/)
- [Terraform – S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Jenkins – Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/)

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
