# Interview Questions : Capgemini – 2nd Round

## Questions

1. Tell me about yourself, your role and responsibilities.
2. What is a provisioner in Terraform?
3. What is a provisioner?
4. How many types of provisioners are there in Terraform?
5. What is the use case of the local-exec provisioner?
6. What is the use of the lifecycle block in Terraform?
7. What are the lifecycle block options?
8. You created infrastructure using Terraform. Someone intentionally changes a password in AWS Secrets Manager through the AWS Console. How can Terraform be configured to ignore that password change?
9. How do you configure Terraform to ignore the password change rather than detect it and revert it?
10. Write Terraform code to create multiple S3 buckets.
11. Write only the resource block and leave out the provider block.
12. Do not write comments in the Terraform code.
13. Two Pods are running in different Kubernetes namespaces. How can one Pod communicate with the other, and what DNS URL would it use?
14. What would the DNS URL be in that situation?
15. What are the reasons behind CrashLoopBackOff?
16. Which deployment strategy are you following?
17. How do you implement blue-green deployment?
18. Why are you using blue-green deployment?
19. Why do you think blue-green deployment is cost-effective?
20. Why are you not using canary deployment?
21. What are the other differences between blue-green and canary deployment?
22. Why did you choose blue-green deployment?
23. A frontend application and a backend application are running in two different Pods. What configuration would you write so the frontend starts only when the backend is up and running?
24. How does the frontend know whether the backend is up and running?
25. The readiness check is applied to the backend. How does the frontend know the backend is ready?
26. How does the frontend know whether the backend is running or not?
27. What is release validation?
28. Can you write code for the frontend/backend configuration?
29. You are deploying an application to Kubernetes using a CI/CD pipeline. You build an image, store it in ECR and have a Kubernetes Deployment manifest. How will you update the manifest so it uses the latest image stored in ECR?
30. Can you explain your approach again?
31. Assume the image tag is a commit ID. How will you dynamically update the newly created image name or tag in the manifest through the CI/CD pipeline rather than doing it manually?

---

## Interview Questions Category wise

### 1. Introduction / Profile

1. Tell me about yourself, your role and responsibilities.

### 2. Terraform Provisioners

2. What is a provisioner in Terraform?
3. What is a provisioner?
4. How many types of provisioners are there in Terraform?
5. What is the use case of the local-exec provisioner?

### 3. Terraform Lifecycle / Drift Management

6. What is the use of the lifecycle block in Terraform?
7. What are the lifecycle block options?
8. You created infrastructure using Terraform. Someone intentionally changes a password in AWS Secrets Manager through the AWS Console. How can Terraform be configured to ignore that password change?
9. How do you configure Terraform to ignore the password change rather than detect it and revert it?

### 4. Terraform S3 Resource Coding

10. Write Terraform code to create multiple S3 buckets.
11. Write only the resource block and leave out the provider block.
12. Do not write comments in the Terraform code.

### 5. Kubernetes Networking / DNS

13. Two Pods are running in different Kubernetes namespaces. How can one Pod communicate with the other, and what DNS URL would it use?
14. What would the DNS URL be in that situation?

### 6. Kubernetes Troubleshooting

15. What are the reasons behind CrashLoopBackOff?

### 7. Kubernetes Deployment Strategies

16. Which deployment strategy are you following?
17. How do you implement blue-green deployment?
18. Why are you using blue-green deployment?
19. Why do you think blue-green deployment is cost-effective?
20. Why are you not using canary deployment?
21. What are the other differences between blue-green and canary deployment?
22. Why did you choose blue-green deployment?

### 8. Frontend / Backend Dependency and Readiness

23. A frontend application and a backend application are running in two different Pods. What configuration would you write so the frontend starts only when the backend is up and running?
24. How does the frontend know whether the backend is up and running?
25. The readiness check is applied to the backend. How does the frontend know the backend is ready?
26. How does the frontend know whether the backend is running or not?
27. What is release validation?
28. Can you write code for the frontend/backend configuration?

### 9. ECR Image Tagging / Kubernetes Deployment Update

29. You are deploying an application to Kubernetes using a CI/CD pipeline. You build an image, store it in ECR and have a Kubernetes Deployment manifest. How will you update the manifest so it uses the latest image stored in ECR?
30. Can you explain your approach again?
31. Assume the image tag is a commit ID. How will you dynamically update the newly created image name or tag in the manifest through the CI/CD pipeline rather than doing it manually?

---

# 🎯 Summary Insight

* **Terraform provisioners:** know the purpose of `file`, `local-exec` and `remote-exec`, but explain why provisioners are usually a last resort.
* **Terraform lifecycle:** understand `ignore_changes`, especially when another approved process owns a particular field such as a rotated secret.
* **Terraform coding:** use `for_each` to create multiple S3 buckets from one resource block.
* **Kubernetes DNS:** communicate through a Service, not a Pod IP. Use the full Service DNS name when crossing namespaces.
* **CrashLoopBackOff:** inspect restart reason, previous logs, Pod events, probes, configuration, dependencies and resource limits.
* **Blue-green deployment:** deploy and validate the new version separately, switch traffic, monitor, and retain a rollback path. It is not automatically cheaper than canary or rolling deployment.
* **Readiness:** a backend readiness probe controls whether the backend Pod receives Service traffic. It does not directly notify the frontend Pod.
* **Release validation:** verify application behaviour and business-critical workflows, not only a successful pipeline or running Pods.
* **ECR image updates:** tag every build with an immutable commit ID, push it to ECR, and update the Deployment manifest automatically in the pipeline.

---

# Answers

# 1. Tell me about yourself, your role and responsibilities.

### Answer

I'm a DevOps Engineer with 5+ years of experience in AWS infrastructure management, enterprise Linux operations and production application delivery. I have been with Tata Consultancy Services (TCS) since April 2021 as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My work includes AWS infrastructure provisioning and operations using EC2, VPC, IAM, S3, EBS, EKS, ECS, Lambda, Route 53, Auto Scaling, load balancing and CloudWatch. I work with Terraform and CloudFormation for infrastructure provisioning; Git, Maven, Jenkins and GitLab CI/CD for build and deployment workflows; Docker, Kubernetes and Helm for application delivery; and CloudWatch, Prometheus, Grafana and Nagios for monitoring. I also use Python and Bash for operational automation and support production incidents, changes and releases with Development and QA teams. I hold RHCSA and Microsoft Azure Fundamentals certifications, and I cleared the AWS Certified Solutions Architect – Associate (SAA-C03) exam on 21 November 2026.

# 2. What is a provisioner in Terraform?

### Answer

A provisioner in Terraform is used to perform an action on a local machine or on a newly created remote resource, usually after Terraform creates that resource.

For example, suppose Terraform creates an EC2 instance. After the instance is created, I may need to copy a setup script to it or execute a command.

Terraform provides provisioners for these post-creation tasks.

The three built-in provisioner types are:

* `file` – copies files or directories to a remote resource.
* `local-exec` – runs a command on the machine where Terraform is executed.
* `remote-exec` – runs a command on the remote resource.

I generally avoid provisioners for regular server configuration because Terraform cannot reliably model every action performed by an arbitrary script. I prefer cloud-init, user data, Ansible, Systems Manager or a purpose-built configuration-management process where possible.

# 3. What is a provisioner?

### Answer

In simple terms, a provisioner is a mechanism that performs an additional setup or configuration action after infrastructure has been created.

For example:

* Terraform creates an EC2 instance.
* A provisioner can copy a configuration file to that instance.
* It can execute a command to perform an initial setup.

A provider and a provisioner are different.

* **Provider:** communicates with a platform such as AWS and creates or manages resources.
* **Provisioner:** performs an additional action on the local machine or the created resource.

# 4. How many types of provisioners are there in Terraform?

### Answer

Terraform has three built-in provisioner types.

### 1. File Provisioner

Copies a file or directory from the machine running Terraform to a remote resource.

### 2. Local-exec Provisioner

Runs a command on the machine where Terraform is executed.

### 3. Remote-exec Provisioner

Connects to a remote resource, generally through SSH or WinRM, and executes commands there.

For example, `file` can upload a setup script, while `remote-exec` can execute that script on an EC2 instance.

# 5. What is the use case of the local-exec provisioner?

### Answer

The `local-exec` provisioner is used when I need to execute a command on the machine running Terraform, not on the EC2 instance or another remote resource.

For example, after creating an EC2 instance, I may need to run a local script to generate an inventory file or trigger an approved local automation step.

Example:

```hcl
resource "aws_instance" "app" {  # Declare the AWS resource.
  ami           = var.ami_id  # Set this Terraform value.
  instance_type = "t3.micro"  # Set this Terraform value.

  provisioner "local-exec" {  # Set this Terraform value.
    command = "echo ${self.private_ip} >> inventory.txt"  # Set this Terraform value.
  }  # End this Terraform block.
}  # End this Terraform block.
```

Here, Terraform creates the EC2 instance and then runs the `echo` command on the machine executing Terraform. It writes the instance's private IP to `inventory.txt`.

I would not use `local-exec` as a replacement for a proper deployment pipeline or configuration-management tool.

# 6. What is the use of the lifecycle block in Terraform?

### Answer

The `lifecycle` block is used to control how Terraform creates, updates, replaces or destroys a resource.

By default, Terraform compares the configuration with the current infrastructure and creates an execution plan to make the infrastructure match the configuration.

The lifecycle block lets us change some of that default behaviour.

For example, if a resource must not be destroyed accidentally, I can use `prevent_destroy`. If another approved process manages a particular attribute, I can use `ignore_changes` for that attribute.

It is useful for controlling resource replacement, protecting important resources and handling attributes that are managed outside Terraform.

# 7. What are the lifecycle block options?

### Answer

The main lifecycle options are:

1. **create_before_destroy** – creates the replacement resource before deleting the existing resource, where the provider and resource support that sequence.
2. **prevent_destroy** – makes Terraform reject a plan that would destroy the resource while this lifecycle rule remains in the configuration.
3. **ignore_changes** – tells Terraform to ignore changes to selected resource attributes during update planning.
4. **replace_triggered_by** – forces a resource to be replaced when a referenced resource or attribute changes.
5. **precondition** – checks whether a condition is true before Terraform performs the relevant operation.
6. **postcondition** – checks whether a condition is true after the operation.

For example, I use `ignore_changes` when a specific attribute is intentionally controlled by another system or operational process. I use `create_before_destroy` when replacing a resource without first removing the existing one is important.

# 8. You created infrastructure using Terraform. Someone intentionally changes a password in AWS Secrets Manager through the AWS Console. How can Terraform be configured to ignore that password change?

### Answer

I would use the `ignore_changes` argument inside the resource's `lifecycle` block.

In AWS Secrets Manager, the secret value is managed through the `aws_secretsmanager_secret_version` resource. If the secret value is intentionally managed or rotated outside Terraform, I can tell Terraform to ignore changes to the `secret_string` attribute.

Example:

```hcl
resource "aws_secretsmanager_secret_version" "application" {  # Declare the AWS resource.
  secret_id     = aws_secretsmanager_secret.application.id  # Set this Terraform value.
  secret_string = var.application_password  # Set this Terraform value.

  lifecycle {  # Set resource lifecycle behaviour.
    ignore_changes = [secret_string]  # Set this Terraform value.
  }  # End this Terraform block.
}  # End this Terraform block.
```

With this configuration, Terraform uses the configured value when creating the resource, but ignores later changes to `secret_string` while planning updates.

This prevents Terraform from trying to overwrite an intentionally changed password with the value in the configuration.

One important point is that `ignore_changes` does not remove the secret from Terraform state. I would still protect the state file, restrict access and avoid exposing secret values in logs or version control.

# 9. How do you configure Terraform to ignore the password change rather than detect it and revert it?

### Answer

I configure `ignore_changes` for the exact attribute that should not be managed by Terraform.

For the AWS Secrets Manager secret version, the attribute is `secret_string`.

```hcl
lifecycle {  # Set resource lifecycle behaviour.
  ignore_changes = [secret_string]  # Set this Terraform value.
}  # End this Terraform block.
```

I would not use `ignore_changes = all` here because that would ignore every attribute on the resource. I only want Terraform to ignore the password value, while continuing to manage the other relevant configuration.

# 10. Write Terraform code to create multiple S3 buckets.

### Answer

I would use `for_each` so that Terraform creates multiple S3 buckets using one reusable resource block.

```hcl
resource "aws_s3_bucket" "buckets" {  # Declare the AWS resource.
  for_each = toset([  # Create one resource for each environment.
    "company-app-logs-dev",  # Set this Terraform value.
    "company-app-logs-qa",  # Set this Terraform value.
    "company-app-logs-prod"  # Set this Terraform value.
  ])  # Set this Terraform value.

  bucket = each.value  # Set the bucket name.
}  # End this Terraform block.
```

Terraform creates one bucket for each value in the set.

For example:

* `aws_s3_bucket.buckets["company-app-logs-dev"]`
* `aws_s3_bucket.buckets["company-app-logs-qa"]`
* `aws_s3_bucket.buckets["company-app-logs-prod"]`

S3 bucket names must be globally unique. In a real environment, I would use an approved naming convention and configure required encryption, public-access blocking, versioning and logging separately.

# 11. Write only the resource block and leave out the provider block.

### Answer

```hcl
resource "aws_s3_bucket" "buckets" {  # Declare the AWS resource.
  for_each = toset([  # Create one resource for each environment.
    "company-app-logs-dev",  # Set this Terraform value.
    "company-app-logs-qa",  # Set this Terraform value.
    "company-app-logs-prod"  # Set this Terraform value.
  ])  # Set this Terraform value.

  bucket = each.value  # Set the bucket name.
}  # End this Terraform block.
```

# 12. Do not write comments in the Terraform code.

### Answer

```hcl
resource "aws_s3_bucket" "buckets" {  # Declare the AWS resource.
  for_each = toset([  # Create one resource for each environment.
    "company-app-logs-dev",  # Set this Terraform value.
    "company-app-logs-qa",  # Set this Terraform value.
    "company-app-logs-prod"  # Set this Terraform value.
  ])  # Set this Terraform value.

  bucket = each.value  # Set the bucket name.
}  # End this Terraform block.
```

# 13. Two Pods are running in different Kubernetes namespaces. How can one Pod communicate with the other, and what DNS URL would it use?

### Answer

I would not use the other Pod's IP directly because Pod IPs can change when Pods are recreated.

I would expose the destination Pod through a Kubernetes Service. The source Pod can then communicate with that Service using Kubernetes DNS.

For example:

* Frontend Pod is running in the `frontend` namespace.
* Backend Pod is running in the `backend` namespace.
* Backend is exposed through a Service named `backend-service`.

The frontend Pod can reach the backend Service using:

```text
http://backend-service.backend.svc.cluster.local
```

The request goes to the Kubernetes Service, and the Service forwards it to a ready backend Pod.

This gives us stable service discovery even when the backend Pod IP changes.

# 14. What would the DNS URL be in that situation?

### Answer

The full DNS format is:

```text
<service-name>.<namespace>.svc.cluster.local
```

For example, if the Service is `backend-service` and it is in the `backend` namespace:

```text
backend-service.backend.svc.cluster.local
```

From a Pod in another namespace, I would use the full name to avoid ambiguity.

# 15. What are the reasons behind CrashLoopBackOff?

### Answer

CrashLoopBackOff means a container is repeatedly starting, failing and being restarted. Kubernetes increases the delay between restart attempts.

The common reasons are:

1. **Application error:** the application starts and exits because of an exception or incorrect application logic.
2. **Wrong command or arguments:** the container starts with an invalid command or entry point.
3. **Configuration issue:** an incorrect environment variable, ConfigMap or application property.
4. **Missing secret:** a required password, token or certificate is missing or incorrect.
5. **Dependency issue:** the application cannot connect to a required database or another service and exits.
6. **OOMKilled:** the container exceeds its memory limit and is terminated.
7. **Probe failure:** an incorrectly configured liveness or startup probe repeatedly fails and causes the container to restart.
8. **Permission issue:** the application cannot access a required file, directory or mounted volume.

I would investigate it using:

```bash
kubectl get pods -n <namespace>  # Run a Kubernetes command.
kubectl describe pod <pod-name> -n <namespace>  # Run a Kubernetes command.
kubectl logs <pod-name> -n <namespace>  # Run a Kubernetes command.
kubectl logs <pod-name> -n <namespace> --previous  # Run a Kubernetes command.
kubectl get events -n <namespace> --sort-by=.lastTimestamp  # Set a value used by the script.
kubectl top pod <pod-name> -n <namespace>  # Run a Kubernetes command.
```

I would check the last termination reason, previous logs, events, probes and resource limits before changing anything.

One distinction: `ImagePullBackOff` is a different problem. It means Kubernetes cannot pull the image; it is not the same as a container repeatedly crashing after it starts.

# 16. Which deployment strategy are you following?

### Answer

My resume describes supporting rolling, blue-green and canary deployment approaches. I would explain the specific release activities I personally handled and avoid claiming ownership beyond that.

For a release where we need to validate the new version separately and switch traffic in a controlled way, I would use blue-green deployment.

The existing version continues serving traffic as the blue environment. The new version is deployed as green, validated, and then traffic is switched to green.

I would keep the previous version available during the agreed rollback period. The actual deployment strategy should follow the application team's release process and the capabilities of the platform.

# 17. How do you implement blue-green deployment?

### Answer

In blue-green deployment, we maintain two versions of the application.

* **Blue:** current production version serving users.
* **Green:** new version where the release is deployed and tested.

The implementation steps are:

1. Keep the current blue version serving production traffic.
2. Deploy the new application version into the green environment.
3. Verify that green Pods are running and Ready.
4. Perform smoke tests and release validation against green.
5. Switch traffic from blue to green through the load balancer, Ingress or Service routing configuration.
6. Monitor application errors, latency, logs and business transactions.
7. If a serious issue appears, switch traffic back to blue.
8. Remove the old version only after the agreed validation and rollback period.

For Kubernetes, traffic can be switched by updating a Service selector or by changing the routing configuration at the Ingress or load-balancer layer.

The important point is that the new version is validated before it receives production traffic.

# 18. Why are you using blue-green deployment?

### Answer

The main reason is to reduce release risk and make rollback faster.

In a normal deployment, we may update the running application and discover an issue after the new version has already received traffic.

With blue-green deployment:

* The existing version continues serving users while the new version is prepared.
* We can test the new version before switching production traffic.
* The traffic switch is controlled.
* If the new version has a serious issue, we can route traffic back to the previous version.

For a customer-facing application, this is useful because it helps control release risk and limit impact during deployment.

We still need database-compatible changes and proper handling of sessions and in-flight transactions. Switching application traffic alone does not make every rollback safe.

# 19. Why do you think blue-green deployment is cost-effective?

### Answer

I would clarify that blue-green deployment is not always cheaper in terms of infrastructure cost.

During a release, we temporarily run both the old and new versions. That can increase compute and infrastructure cost.

Its cost benefit is mainly operational:

* It reduces the risk of a failed release affecting all users.
* It gives us a quick rollback path.
* It can reduce service disruption and the business cost of an extended outage.
* It allows us to validate the release before switching traffic.

So I would describe blue-green as potentially cost-effective from a risk and recovery perspective, not as a strategy that always reduces AWS billing.

# 20. Why are you not using canary deployment?

### Answer

Canary deployment is also a good strategy. I would not say it is unsuitable in every situation.

The reason to select blue-green for a particular release is that it gives us a clear environment-level validation and a controlled traffic switch.

Canary deployment requires gradual traffic distribution, such as sending a small percentage of traffic to the new version and increasing it after monitoring the results. That requires reliable traffic-splitting and monitoring controls.

If the application and platform require progressive exposure, canary is a strong option. If the release process needs a simpler full traffic switch after validation, blue-green may be more suitable.

# 21. What are the other differences between blue-green and canary deployment?

### Answer

The main difference is how traffic reaches the new application version.

| Area | Blue-green | Canary |
|---|---|---|
| Traffic | Switches from old version to new version | Gradually sends a percentage of traffic to the new version |
| Validation | Tests the new environment before the main traffic switch | Tests the new version with a limited portion of real traffic |
| Risk | A large portion of traffic moves at the switch | Exposure increases gradually |
| Rollback | Switch traffic back to the previous environment | Reduce canary traffic to zero or route it away |
| Complexity | Usually simpler traffic switching | Needs progressive traffic control and close monitoring |
| Infrastructure | Often needs capacity for both versions during transition | Can start with fewer new-version replicas, depending on traffic and architecture |

I would choose based on application risk, traffic patterns, infrastructure cost, release requirements and the monitoring available.

# 22. Why did you choose blue-green deployment?

### Answer

I would choose blue-green when I need to validate the new version separately and have a straightforward rollback path.

For example, suppose the current application version is serving production traffic. I deploy the new version to green, verify Pod readiness, perform smoke tests and check important APIs.

Only after those checks pass do I switch traffic to green.

If error rates increase or an important feature fails, I can route traffic back to blue while the team investigates.

The decision is based on the application's release requirements. I would not claim blue-green is always better than canary or rolling deployment.

# 23. A frontend application and a backend application are running in two different Pods. What configuration would you write so the frontend starts only when the backend is up and running?

### Answer

Kubernetes does not automatically enforce startup order between two separate Deployments.

The first thing I would configure is a readiness probe on the backend. This ensures that the backend Pod receives Service traffic only after its readiness check succeeds.

If there is a strict requirement that the frontend container must not start until the backend is responding, I can use an init container in the frontend Pod to wait for the backend readiness endpoint.

In most applications, I prefer the frontend to start normally and handle temporary backend unavailability through retries and proper error handling. Blocking frontend startup can make the frontend unavailable whenever the backend has a temporary problem.

# 24. How does the frontend know whether the backend is up and running?

### Answer

The frontend does not automatically receive a notification from the backend readiness probe.

The frontend application can call the backend through its Kubernetes Service DNS name and handle the response.

For example:

```text
http://backend-service.backend.svc.cluster.local
```

The backend Service routes traffic only to Pods that are Ready.

If the backend is not ready, the frontend request may fail or time out. The frontend should handle that condition using a controlled retry or a user-friendly error response.

The readiness probe is checked by the Kubernetes kubelet; it is not a direct communication mechanism between the two Pods.

# 25. The readiness check is applied to the backend. How does the frontend know the backend is ready?

### Answer

The backend readiness probe tells Kubernetes whether the backend Pod is ready to receive traffic.

When the probe succeeds, Kubernetes marks the Pod as Ready and includes it as a ready endpoint for the backend Service.

The frontend does not directly read that probe result. It calls the backend Service.

If the backend is not ready, the Service does not send normal traffic to that unready Pod. The frontend can detect an unsuccessful request and retry according to its application logic.

If the frontend must wait before starting, I can add an init container that repeatedly calls the backend readiness endpoint until it receives a successful response.

# 26. How does the frontend know whether the backend is running or not?

### Answer

I would distinguish between the backend process running and the backend being ready to serve requests.

A Pod can be Running but still not be Ready. For example, the application may still be initializing or may not have connected to a required dependency.

The frontend should not rely only on Pod status. It should call the backend through the Kubernetes Service and check the response.

For application-level monitoring, the backend can expose a health endpoint. The frontend can use that endpoint for a startup wait or health check, while normal API requests should still handle failures and timeouts.

# 27. What is release validation?

### Answer

Release validation is the process of confirming that a newly deployed application version is working correctly in the target environment.

After deployment, I validate:

1. **Deployment status:** rollout completed successfully and the expected number of replicas are available.
2. **Pod health:** Pods are Running and Ready, with no unexpected restarts.
3. **Application health:** health endpoints return the expected response.
4. **Connectivity:** the application can reach required backend services and dependencies.
5. **Functional checks:** important APIs and smoke tests work as expected.
6. **Logs and metrics:** no unexpected error spikes, latency increase or resource saturation.
7. **Business validation:** application owners or QA validate the important user flows.

For a customer-facing application, I would also make sure business-critical validation uses the approved test process. A green pipeline or healthy Pod alone does not prove that a business transaction is working correctly.

Useful commands:

```bash
kubectl rollout status deployment/<deployment-name> -n <namespace>  # Run a Kubernetes command.
kubectl get pods -n <namespace>  # Run a Kubernetes command.
kubectl get events -n <namespace> --sort-by=.lastTimestamp  # Set a value used by the script.
kubectl logs deployment/<deployment-name> -n <namespace> --since=10m  # Set a value used by the script.
```

# 28. Can you write code for the frontend/backend configuration?

### Answer

I would create a backend Deployment and expose it through a ClusterIP Service. The backend has a readiness probe.

The frontend can use the backend Service DNS name. If the requirement is to delay frontend container startup until the backend is ready, I can add an init container that checks the backend readiness endpoint.

### Backend Deployment and Service

```yaml
apiVersion: apps/v1  # Choose the Kubernetes API version
kind: Deployment  # Choose the resource type
metadata:  # Start the resource details
  name: backend  # Set the item name
  namespace: backend  # Choose the namespace
spec:  # Start the desired configuration
  replicas: 2  # Set how many Pods should run
  selector:  # Choose the Pods that receive traffic
    matchLabels:  # Match Pods using labels
      app: backend  # Set this configuration value
  template:  # Define the Pod template
    metadata:  # Start the resource details
      labels:  # Set labels for the Pods
        app: backend  # Set this configuration value
    spec:  # Start the desired configuration
      containers:  # List the containers
        - name: backend  # Add an item to this list
          image: <backend-image>  # Choose the container image
          ports:  # List the container ports
            - containerPort: 8080  # Add an item to this list
          readinessProbe:  # Check when the Pod can receive traffic
            httpGet:  # Send an HTTP health-check request
              path: /actuator/health/readiness  # Set the health-check URL path
              port: 8080  # Set this configuration value
            initialDelaySeconds: 10  # Wait before the first health check
            periodSeconds: 5  # Set the health-check interval
            timeoutSeconds: 2  # Set this configuration value
            failureThreshold: 3  # Set allowed failed checks
---  # Start the next YAML resource
apiVersion: v1  # Choose the Kubernetes API version
kind: Service  # Choose the resource type
metadata:  # Start the resource details
  name: backend-service  # Set the item name
  namespace: backend  # Choose the namespace
spec:  # Start the desired configuration
  type: ClusterIP  # Choose the Service type
  selector:  # Choose the Pods that receive traffic
    app: backend  # Set this configuration value
  ports:  # List the container ports
    - port: 80  # Add an item to this list
      targetPort: 8080  # Set the application port
```

### Frontend Deployment and Service

```yaml
apiVersion: apps/v1  # Choose the Kubernetes API version
kind: Deployment  # Choose the resource type
metadata:  # Start the resource details
  name: frontend  # Set the item name
  namespace: frontend  # Choose the namespace
spec:  # Start the desired configuration
  replicas: 2  # Set how many Pods should run
  selector:  # Choose the Pods that receive traffic
    matchLabels:  # Match Pods using labels
      app: frontend  # Set this configuration value
  template:  # Define the Pod template
    metadata:  # Start the resource details
      labels:  # Set labels for the Pods
        app: frontend  # Set this configuration value
    spec:  # Start the desired configuration
      initContainers:  # Set this configuration value
        - name: wait-for-backend  # Add an item to this list
          image: curlimages/curl:8.11.0  # Choose the container image
          command:  # Set this configuration value
            - sh  # Add an item to this list
            - -c  # Add an item to this list
            - |  # Add an item to this list
              until curl -fsS http://backend-service.backend.svc.cluster.local/actuator/health/readiness; do  # Set this configuration value
                echo "Waiting for backend"  # Set this configuration value
                sleep 3  # Set this configuration value
              done  # Set this configuration value
      containers:  # List the containers
        - name: frontend  # Add an item to this list
          image: <frontend-image>  # Choose the container image
          ports:  # List the container ports
            - containerPort: 3000  # Add an item to this list
          env:  # Set this configuration value
            - name: BACKEND_URL  # Add an item to this list
              value: "http://backend-service.backend.svc.cluster.local"  # Set this configuration value
          readinessProbe:  # Check when the Pod can receive traffic
            httpGet:  # Send an HTTP health-check request
              path: /health  # Set the health-check URL path
              port: 3000  # Set this configuration value
            initialDelaySeconds: 5  # Wait before the first health check
            periodSeconds: 5  # Set the health-check interval
---  # Start the next YAML resource
apiVersion: v1  # Choose the Kubernetes API version
kind: Service  # Choose the resource type
metadata:  # Start the resource details
  name: frontend-service  # Set the item name
  namespace: frontend  # Choose the namespace
spec:  # Start the desired configuration
  type: ClusterIP  # Choose the Service type
  selector:  # Choose the Pods that receive traffic
    app: frontend  # Set this configuration value
  ports:  # List the container ports
    - port: 80  # Add an item to this list
      targetPort: 3000  # Set the application port
```

### Explanation

* The backend Deployment creates backend Pods in the `backend` namespace.
* The backend readiness probe checks whether the application can serve requests.
* The backend Service provides a stable DNS name.
* The frontend init container waits until the backend readiness endpoint responds successfully.
* After the init container completes, the frontend container starts.
* The frontend can use the backend Service DNS name for in-cluster communication.

This example assumes the frontend container has server-side code or a proxy that reads `BACKEND_URL`. A browser running outside the cluster cannot resolve Kubernetes internal DNS names. For a single-page application called directly by a user's browser, I would expose the backend through an Ingress or API gateway and configure the browser to call that external API route.

# 29. You are deploying an application to Kubernetes using a CI/CD pipeline. You build an image, store it in ECR and have a Kubernetes Deployment manifest. How will you update the manifest so it uses the latest image stored in ECR?

### Answer

After building the Docker image, I would push it to Amazon ECR and update the `image` field in the Kubernetes Deployment manifest with the exact ECR image URI and tag.

For example:

```yaml
spec:  # Start the desired configuration
  template:  # Define the Pod template
    spec:  # Start the desired configuration
      containers:  # List the containers
        - name: backend  # Add an item to this list
          image: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/sample-backend:v1.2.0  # Choose the container image
```

The pipeline should generate the image tag and update the manifest automatically.

I prefer using an immutable tag such as a Git commit ID instead of relying only on the `latest` tag. That way, we know exactly which application version is deployed and can roll back to a known image.

# 30. Can you explain your approach again?

### Answer

The flow is:

1. Developer pushes code to Git.
2. CI/CD pipeline checks out the code.
3. Pipeline builds the Docker image.
4. Pipeline tags the image with a unique version, preferably the commit ID.
5. Pipeline authenticates to Amazon ECR and pushes the image.
6. Pipeline updates the Kubernetes Deployment manifest with the new ECR image URI.
7. The approved deployment process applies the manifest or updates the GitOps repository.
8. Kubernetes performs the rollout.
9. I validate Pod readiness and application health.

The important part is that the pipeline updates the image tag automatically. I do not manually edit the Deployment manifest for every release.

# 31. Assume the image tag is a commit ID. How will you dynamically update the newly created image name or tag in the manifest through the CI/CD pipeline rather than doing it manually?

### Answer

I would use the Git commit ID as the Docker image tag. The pipeline can get that value directly from the checked-out source code.

For example, in a Jenkins pipeline or another CI/CD tool, I can perform the following steps.

### Step 1: Generate the commit ID and image URI

```bash
IMAGE_TAG=$(git rev-parse --short=12 HEAD)  # Set a value used by the script.

AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)  # Set a value used by the script.

ECR_REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"  # Set a value used by the script.

IMAGE_URI="${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}"  # Set a value used by the script.

echo "${IMAGE_URI}"  # Print a message.
```

### Step 2: Build and push the image to ECR

```bash
aws ecr get-login-password --region "${AWS_REGION}" \
# Continue this command on the next line.
  | docker login --username AWS --password-stdin "${ECR_REGISTRY}"  # Run this step.

docker build -t "${IMAGE_URI}" .  # Run a Docker command.

docker push "${IMAGE_URI}"  # Run a Docker command.
```

### Step 3: Update the Kubernetes manifest using yq

```bash
export IMAGE_URI  # Set an environment variable for this shell.

yq -i '(.spec.template.spec.containers[] | select(.name == "backend").image) = strenv(IMAGE_URI)' \
# Set a value used by the script.
  k8s/backend-deployment.yaml  # Run this step.
```

Now the Deployment manifest contains the exact image URI that was just pushed to ECR.

### Step 4: Deploy the updated manifest

If the project uses a GitOps approach with Argo CD, I would commit and push the updated manifest to the GitOps repository. Argo CD detects the change and reconciles the cluster.

If the project uses a direct deployment pipeline, the approved deployment stage can apply the updated manifest:

```bash
kubectl apply -f k8s/backend-deployment.yaml  # Run a Kubernetes command.
```

Then I verify the rollout:

```bash
kubectl rollout status deployment/backend -n backend  # Run a Kubernetes command.
kubectl get pods -n backend  # Run a Kubernetes command.
kubectl describe deployment backend -n backend  # Run a Kubernetes command.
```

### Interview explanation

So the main idea is that I don't hardcode the image tag or manually edit the YAML file. The pipeline gets the commit ID, builds and pushes the image to ECR, updates the Deployment manifest using that same tag, and then deploys through the approved release process.

I would also make sure the pipeline uses an AWS IAM role or OIDC-based authentication rather than storing long-lived AWS access keys in the Jenkinsfile.

---

## Accuracy Notes

- The resume lists container image registry workflows but does not explicitly name Amazon ECR. ECR is used in this round because the interviewer question names it; the answer explains the technical workflow and should not be presented as a confirmed project implementation unless accurate.
- Argo CD is not listed in the resume. Its use in the deployment answer is conditional on a project actually using GitOps with Argo CD; do not claim hands-on Argo CD experience from this resume.
- The resume lists support for rolling, blue-green and canary deployment approaches. Describe only the release activities and level of ownership personally performed.

# References

* [Terraform provisioners](https://developer.hashicorp.com/terraform/language/provisioners)
* [Terraform resource lifecycle](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
* [Kubernetes DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
* [Kubernetes probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
* [Kubernetes init containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
* [Amazon ECR documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)

## Resume Alignment

The candidate profile is aligned exclusively to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(7).pdf**: **DevOps Engineer** with 5+ years of experience; TCS (April 2021–Present) as an AWS Dev Operations Engineer in Cloud Infrastructure Operations; Pune, India; serving notice period with one month remaining; B.E. Mechanical Engineering, University of Mumbai, 2019; AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals. The resume supports AWS infrastructure operations, Terraform, CloudFormation, Ansible, Jenkins, GitLab CI/CD, Git/GitHub/GitHub Actions, Docker, Kubernetes (EKS, GKE, Minikube), Helm, monitoring, Python and Bash. Linux administration is a supporting skill, not the candidate’s primary job title. GCP is listed in the skills section, but the resume does not state GCP-only years or give detailed GCP project responsibilities. The resume does not name a client or a specific project. Do not claim tools, implementation details, project metrics or ownership that the resume does not support. Preserve each interviewer question exactly as provided.
