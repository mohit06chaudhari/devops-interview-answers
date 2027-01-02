# Interview Questions : Unidentified Company – Senior DevOps Engineer L2 (MNC)

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

## Questions

1. What are your technical skills, project experience and current roles and responsibilities?
2. What CI/CD pipeline and tools have you used?
3. Have you used GitHub Actions?
4. What are the main components of a GitHub Actions workflow?
5. Why do you need a self-hosted runner when GitHub provides hosted runners?
6. What is the hierarchy inside a GitHub Actions YAML file? Can you explain its jobs and steps?
7. How do you exchange or share artifacts between two different jobs in the same workflow?
8. Can you explain what a Service is in Kubernetes?
9. What is meant by a Kubernetes Service?
10. If a LoadBalancer Service can expose workloads externally, why do you need an Ingress controller?
11. Do you understand what STTO is? [Term unclear in transcript.]
12. Have you worked with any API Gateway products?
13. What are the typical features offered by an API Gateway product?
14. What is the PostgreSQL database used for in the Kong Gateway setup?
15. Have you configured API authentication in the gateway?
16. Are you using Keycloak as an OAuth service, and what exactly did you do with it?

---

## Interview Questions Category wise

### 1. Candidate Profile and CI/CD
- What are your technical skills, project experience and current roles and responsibilities?
- What CI/CD pipeline and tools have you used?
- Have you used GitHub Actions?
- What are the main components of a GitHub Actions workflow?
- Why do you need a self-hosted runner when GitHub provides hosted runners?
- What is the hierarchy inside a GitHub Actions YAML file? Can you explain its jobs and steps?
- How do you exchange or share artifacts between two different jobs in the same workflow?

### 2. Kubernetes Services and Traffic Routing
- Can you explain what a Service is in Kubernetes?
- What is meant by a Kubernetes Service?
- If a LoadBalancer Service can expose workloads externally, why do you need an Ingress controller?

### 3. API Gateway, Kong and Identity
- Do you understand what STTO is? [Term unclear in transcript.]
- Have you worked with any API Gateway products?
- What are the typical features offered by an API Gateway product?
- What is the PostgreSQL database used for in the Kong Gateway setup?
- Have you configured API authentication in the gateway?
- Are you using Keycloak as an OAuth service, and what exactly did you do with it?

---

# Answers

## 1. What are your technical skills, project experience and current roles and responsibilities?

**Suggested answer:**

"I'm a DevOps Engineer with 5+ years of experience in AWS infrastructure management, enterprise Linux operations and production application delivery. I have been with Tata Consultancy Services (TCS) since April 2021 as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My work includes AWS infrastructure provisioning and operations using EC2, VPC, IAM, S3, EBS, EKS, ECS, Lambda, Route 53, Auto Scaling, load balancing and CloudWatch. I work with Terraform and CloudFormation for infrastructure provisioning; Git, Maven, Jenkins and GitLab CI/CD for build and deployment workflows; Docker, Kubernetes and Helm for application delivery; and CloudWatch, Prometheus, Grafana and Nagios for monitoring. I also use Python and Bash for operational automation and support production incidents, changes and releases with Development and QA teams. I hold RHCSA and Microsoft Azure Fundamentals certifications, and I cleared the AWS Certified Solutions Architect – Associate (SAA-C03) exam on 21 November 2026." My current project is in the banking domain, where secure and reliable delivery is important for customer/account services and transaction workflows. I focus on controlled changes, protection of sensitive data, clear audit trails and service availability.

**Keep the experience boundaries clear:**
- Your resume supports 5+ years of overall DevOps/cloud operations experience.
- It describes Jenkins and GitLab workflows in your current role. Do not say every listed CI/CD tool is used in one pipeline.
- GitHub Actions is in your technical toolkit, but your resume does not document a named, detailed production workflow you personally built.
- Kong Gateway, Keycloak and production API authentication configuration are not established by the resume. Explain them as technical knowledge unless you have separate hands-on project evidence.

## 2. What CI/CD pipeline and tools have you used?

**Suggested answer:**

"In my current role, I maintain Jenkins and GitLab CI/CD workflows using Git and Maven. The workflows support build, automated testing and deployment for Java, Python and Node.js applications across development, QA, staging and production.

A typical flow is: a developer pushes code to Git, the pipeline checks out the commit, runs the Maven build and automated tests, creates the required package, performs the configured quality or security checks, and then deploys to the target environment. After deployment, we validate the application and review any failures through the pipeline logs and monitoring.

My wider toolkit also includes GitHub Actions and AWS CodePipeline, but Jenkins and GitLab are the workflow tools explicitly described in my current role."

**Pipeline flow:**

`Developer commit → Git repository → CI trigger → Checkout → Build → Unit tests → Quality/security gates → Package/image → Publish → Deploy → Smoke test → Monitor`

**Be ready to explain:**
- **Git:** Source control, branches, commits, pull requests and tags.
- **Maven:** Java build lifecycle, dependency resolution, tests and packaging.
- **Jenkins / GitLab CI:** Pipeline orchestration and job execution.
- **Docker:** Container image packaging.
- **Kubernetes / Helm:** Workload deployment and release management.
- **Monitoring:** Validate deployment health using the configured monitoring stack.

## 3. Have you used GitHub Actions?

**Suggested answer:**

"GitHub Actions is part of my CI/CD toolkit. I understand how to define a workflow in YAML, trigger it from repository events, configure jobs and steps, and run build, test and deployment tasks.

My current role description specifically identifies Jenkins and GitLab delivery workflows. It does not document a detailed production GitHub Actions implementation, so I would not present GitHub Actions as the primary pipeline in my current project without a specific example. I can explain how I would design and troubleshoot a GitHub Actions workflow."

**A simple flow to explain:**

`push / pull request → checkout → set up build tools → build → test → package → publish artifact → deploy`

## 4. What are the main components of a GitHub Actions workflow?

**Suggested answer:**

"The main components are the workflow, trigger events, jobs, runners, steps, actions, environment variables, secrets, permissions and dependencies between jobs.

A workflow is a YAML file stored under the repository's `.github/workflows/` directory. The `on` section defines when it runs. The `jobs` section defines the work to execute. Each job runs on a runner, and each job contains steps. A step can run a shell command or call a reusable action using `uses`.

For example, a build job may check out code, set up Java, run Maven tests and upload the generated JAR as an artifact. A deployment job can download that artifact and deploy it."

**Main components:**

| Component | Purpose |
|---|---|
| Workflow | Complete automated process defined in a YAML file |
| Trigger (`on`) | Event that starts the workflow, such as push, pull request or manual dispatch |
| Job | Independent unit of work inside the workflow |
| Runner | Machine or environment that executes a job |
| Step | Individual task executed inside a job |
| Action (`uses`) | Reusable unit of automation invoked as a step |
| Command (`run`) | Shell command executed by a step |
| `needs` | Defines dependencies and execution order between jobs |
| `env` | Defines environment variables at workflow, job or step scope |
| `secrets` | Provides protected credentials or sensitive values |
| `permissions` | Limits the access granted to the workflow's token |
| `with` | Supplies input parameters to an action |

**Simple YAML example:**

~~~yaml
name: Java CI # Name the workflow.

on: # Choose workflow triggers.
  push: # Run when code is pushed.
  pull_request: # Run when a pull request is opened.

jobs: # Start workflow jobs.
  build: # Name this job.
    runs-on: ubuntu-latest # Use a GitHub-hosted Linux runner.
    steps: # Start the job steps.
      - name: Checkout code # Name the step.
        uses: actions/checkout@v4 # Download the repository.
      - name: Build and test # Name the step.
        run: mvn clean verify # Build the Java app and run tests.
~~~

The example is illustrative. In a real repository, action versions, Java version, permissions and build commands should match the organization's approved standards.

## 5. Why do you need a self-hosted runner when GitHub provides hosted runners?

**Suggested answer:**

"GitHub-hosted runners are convenient because GitHub provides and maintains the runner environment. A self-hosted runner is useful when the organization needs more control over the environment or when a job must access internal resources that are not reachable from a GitHub-hosted runner.

For example, a company may need a runner inside its private network to access an internal package repository, private Kubernetes API, private deployment endpoint or on-premises system. It may also need custom tools, hardware, operating-system configuration or specific compliance controls.

The trade-off is that the organization becomes responsible for securing, patching, updating, monitoring and maintaining the runner. I would also consider ephemeral self-hosted runners so that a clean runner is created for a job and removed after it finishes."

**Comparison:**

| GitHub-hosted runner | Self-hosted runner |
|---|---|
| GitHub manages the VM/image and maintenance | Organization manages the machine and runner software |
| Quick to start and simple to operate | More control over network, software and hardware |
| Suitable for standard build/test workflows | Useful for private-network or specialized workloads |
| Limited to the available hosted environments and network access | Can reach approved internal services |
| Fresh runner environment for most jobs | Can be persistent or designed to be ephemeral |

**Security point:** Do not expose a privileged self-hosted runner to untrusted pull-request code. Restrict runner groups and repository access, use least privilege, and isolate workloads. A self-hosted runner is not automatically safer just because it is inside the company's network.

## 6. What is the hierarchy inside a GitHub Actions YAML file? Can you explain its jobs and steps?

**Suggested answer:**

"The file starts with workflow-level information such as the name and trigger. Then we can define workflow-level permissions, environment variables and concurrency. Under `jobs`, we define one or more jobs. Each job has a unique ID, runner selection, optional dependencies, and a list of steps.

Jobs run in parallel by default unless we use `needs` to make one job wait for another. Steps inside a job run in sequence on that job's runner. A step can execute a command with `run` or call an action with `uses`."

**Hierarchy:**

~~~yaml
name: Build and deploy # Name the workflow.

on: # Choose workflow triggers.
  push: # Run when code is pushed.
    branches: [main] # Run for the main branch.

jobs: # Start workflow jobs.
  build: # First job.
    runs-on: ubuntu-latest # Use a hosted runner.
    steps: # Start build steps.
      - uses: actions/checkout@v4 # Download the code.
      - run: mvn clean package # Build the application.
  deploy: # Second job.
    needs: build # Wait for the build job.
    runs-on: ubuntu-latest # Use a hosted runner.
    steps: # Start deployment steps.
      - run: echo "Deploy the application" # Replace with the approved deploy command.
~~~

**How to explain it:**
1. **Workflow level:** Name, trigger, permissions, environment and concurrency.
2. **Jobs level:** Separate units such as build, test, security scan and deploy.
3. **Job configuration:** Runner, dependencies (`needs`), outputs, environment and strategy.
4. **Steps:** Ordered actions or shell commands inside a job.
5. **Actions:** Reusable operations called by a step using `uses`.

A job gets its own runner environment. Files are not automatically shared between different jobs, even if those jobs belong to the same workflow.

## 7. How do you exchange or share artifacts between two different jobs in the same workflow?

**Suggested answer:**

"I use workflow artifacts. The first job generates a file, such as a JAR, test report or deployment package, and uploads it using `actions/upload-artifact`. The next job declares a dependency on the first job with `needs`, then downloads the artifact using `actions/download-artifact`.

This allows the build and deployment jobs to run on different runners while using the same output. I would pass the built artifact forward instead of rebuilding a different binary in the deployment job."

**Example:**

~~~yaml
name: Share build artifact # Name the workflow.

on: # Choose when it runs.
  push: # Run after a push.
    branches: [main] # Run for main only.

jobs: # Start workflow jobs.
  build: # Build job.
    runs-on: ubuntu-latest # Use a hosted runner.
    steps: # Start build steps.
      - uses: actions/checkout@v4 # Download source code.
      - run: mvn clean package # Build the JAR.
      - uses: actions/upload-artifact@v4 # Upload the build output.
        with: # Set artifact details.
          name: app-package # Name the artifact.
          path: target/*.jar # Select the JAR file.

  deploy: # Deployment job.
    needs: build # Wait for the build job.
    runs-on: ubuntu-latest # Use a hosted runner.
    steps: # Start deployment steps.
      - uses: actions/download-artifact@v4 # Download the JAR.
        with: # Set download details.
          name: app-package # Get the same artifact.
      - run: ls -l # Confirm the file is present.
~~~

**Explain the important points:**
- `upload-artifact` stores the generated file in the workflow run.
- `needs: build` makes the deployment job wait for the build job.
- `download-artifact` retrieves the named artifact into the next job's workspace.
- Artifacts are for files produced by a workflow. Caches are mainly for reusing dependencies or data to speed up later runs.
- For a production pipeline, retain the artifact appropriately and use immutable versioning or a digest so the exact tested build is the one deployed.

## 8. Can you explain what a Service is in Kubernetes?

**Suggested answer:**

"A Kubernetes Service provides a stable network endpoint for a group of Pods. Pods are temporary and their IP addresses can change when they are recreated. A Service selects the matching Pods using labels and forwards traffic to the healthy endpoints.

For a banking example, the customer API should call the payment Service name rather than a Pod IP directly. Kubernetes keeps the Service endpoint stable and sends requests to an available payment Pod."

**Common Service types:**

| Type | Purpose |
|---|---|
| ClusterIP | Internal access within the cluster; default Service type |
| NodePort | Exposes a port on each node |
| LoadBalancer | Requests an external load balancer through the environment's integration |
| ExternalName | Maps a Service name to an external DNS name |

**Example:**

~~~yaml
apiVersion: v1  # Use the core Kubernetes API.
kind: Service  # Create a stable network endpoint for the Pods.
metadata:  # Set the Service name and namespace.
  name: payment-service  # Name the Service for the payment API.
  namespace: banking  # Keep it in the banking namespace.
spec:  # Define how the Service sends traffic to Pods.
  type: ClusterIP  # Keep the Service internal to the cluster.
  selector:  # Select the backend application Pods.
    app: payment-api  # Send traffic only to payment API Pods.
  ports:  # Define the Service ports.
    - name: http  # Name the HTTP port.
      port: 80  # Expose port 80 inside the cluster.
      targetPort: 8080  # Forward traffic to the application port.
      protocol: TCP  # Use TCP for the connection.
~~~

The selector matches Pods labelled `app: payment-api`. Clients in the cluster can call `payment-service.banking.svc.cluster.local` (or simply `payment-service` from the banking namespace).

## 9. What is meant by a Kubernetes Service?

**Suggested answer:**

"A Kubernetes Service is an abstraction that groups a set of Pods and gives them a stable virtual IP address and DNS name. It decouples application clients from individual Pod IP addresses.

For example, even if a payment Pod is deleted and a new Pod is created with a different IP, the account or customer API continues connecting to the same payment Service name. The Service routes traffic to the Pods selected by its labels."

**If the interviewer asks how it works:**
1. A Service defines a label selector and port mapping.
2. Kubernetes identifies matching Pods and publishes their endpoints through EndpointSlices.
3. The cluster networking implementation routes traffic sent to the Service IP to an available endpoint.
4. CoreDNS provides DNS-based service discovery.

**Difference between Service and Pod:**
- A Pod is where one or more containers run.
- A Service is the stable networking abstraction used to reach a changing set of Pods.

## 10. If a LoadBalancer Service can expose workloads externally, why do you need an Ingress controller?

**Suggested answer:**

"A LoadBalancer Service can expose an application externally, but if every application uses its own LoadBalancer Service, we may end up with multiple load balancers and additional cost and configuration.

An Ingress controller lets us use HTTP or HTTPS host-based and path-based routing through a shared entry point. For example, `api.example.com` can route to the API Service and `shop.example.com` can route to the frontend Service through the same external load balancer.

The Ingress resource defines the routing rules, while the Ingress controller implements them. The controller may provision or configure the actual load balancer or proxy. Ingress is primarily for HTTP/HTTPS routing; for more advanced traffic-management needs, Gateway API may be a better fit."

**Comparison:**

| LoadBalancer Service | Ingress |
|---|---|
| Commonly exposes one Service through a provider load balancer | Routes HTTP/HTTPS traffic to multiple Services |
| Can handle TCP/UDP depending on provider implementation | Standard Ingress focuses on HTTP/HTTPS |
| Often creates a separate external load balancer per Service | Can share an entry point across several applications |
| Simple external exposure | Host/path routing and TLS-related configuration, depending on controller |

**Important:** An Ingress object alone does not work. A compatible Ingress controller must be installed and configured.

## 11. Do you understand what STTO is? [Term unclear in transcript.]

**Suggested answer:**

"I would like to clarify the abbreviation first. I heard it as 'STTO', but I do not want to assume the wrong technical term. Could you expand it or explain the context in which it is used?"

**Why this is the right response:** The transcript does not establish what "STTO" means. In an API Gateway and identity discussion, the interviewer might be referring to SSO, service-to-service authentication or an internal product term, but these are not interchangeable. Ask for clarification before answering.

**If the interviewer confirms they meant SSO:**

"SSO stands for Single Sign-On. It allows a user to authenticate with a central identity provider and then access multiple connected applications without separately entering credentials into each one. Keycloak can act as the identity provider using protocols such as OpenID Connect or SAML."

## 12. Have you worked with any API Gateway products?

**Suggested answer:**

"My resume does not identify a specific API Gateway product such as Kong, Apigee or AWS API Gateway as a tool I have operated in production. My experience is broader across cloud infrastructure, application delivery, Kubernetes and CI/CD.

I understand the API Gateway architecture and how products such as Kong or AWS API Gateway sit in front of backend services to provide routing, authentication, rate limiting, TLS handling and observability. I can explain the design and integration, but I would distinguish that knowledge from direct production administration of a gateway product."

**Products worth recognizing:**
- **Kong Gateway:** API gateway and plugin-based traffic management.
- **Amazon API Gateway:** Managed API creation, publishing, protection and monitoring within AWS.
- **Apigee:** Google's API management platform.
- **Azure API Management:** Microsoft's API publishing and management service.
- **NGINX:** Can be used as a reverse proxy and, with appropriate capabilities and configuration, for API gateway patterns.

Do not claim to have used a specific product hands-on unless you can describe an actual service, route, plugin, policy or production change you implemented.

## 13. What are the typical features offered by an API Gateway product?

**Suggested answer:**

"An API Gateway acts as the entry point between API consumers and backend services. It receives a request, applies the configured security and traffic policies, routes the request to the correct upstream service and returns the response.

Typical features include routing, authentication, authorization, TLS termination, rate limiting, throttling, request and response transformation, logging, metrics, traffic control and API versioning. Some products also provide caching, developer portals, analytics, quotas and policy management."

**Explain the main features:**

| Feature | What it does |
|---|---|
| Routing | Sends a request to the correct backend service based on host, path or other rules |
| Authentication | Verifies the identity or credentials of the caller |
| Authorization | Checks whether the authenticated caller can access the API |
| Rate limiting | Restricts requests over a defined time window |
| Throttling / quotas | Controls traffic volume and protects backend capacity |
| TLS termination | Handles HTTPS at the gateway and manages certificates |
| Request transformation | Changes headers, paths or payloads before forwarding |
| Response transformation | Modifies the response before returning it to the client |
| Load balancing | Distributes requests across upstream targets, where supported |
| Logging and monitoring | Captures access logs, metrics, latency and error information |
| Caching | Stores eligible responses to reduce backend requests |
| Versioning | Supports controlled versions of API routes |
| Developer portal / analytics | Helps publish APIs and understand usage, where the product supports it |

**Simple request flow:**

`Client → API Gateway → Authentication / policy checks → Route selection → Backend API → Gateway → Client`

An API Gateway does not replace application authorization. Backend services should still enforce business-level authorization and validate sensitive operations.

## 14. What is the PostgreSQL database used for in the Kong Gateway setup?

**Suggested answer:**

"In a database-backed Kong Gateway deployment, PostgreSQL stores Kong's configuration entities, such as Services, Routes, Consumers and plugin configuration. Kong nodes in the same traditional cluster use the shared database so they work from the same gateway configuration.

It is not normally the application's business database, and it is not where the backend application's business records are stored just because Kong uses it. It stores Kong's gateway configuration and related metadata.

Kong can also run in DB-less mode. In that mode, configuration is supplied declaratively through YAML or JSON and kept in memory, so PostgreSQL is not required for that configuration model."

**Technical distinction:**

| Kong mode | Where gateway configuration is held |
|---|---|
| Traditional / database-backed | PostgreSQL |
| DB-less | In-memory entities loaded from declarative YAML/JSON configuration |
| Hybrid | Control plane manages configuration and distributes it to data planes; the control-plane side uses the configured datastore |

**Why PostgreSQL matters in database-backed mode:**
- Persists Services, Routes, Consumers and plugin settings.
- Provides shared configuration storage for Kong nodes in a cluster.
- Supports configuration changes and coordination across the gateway deployment.
- Needs availability, backup, access control, monitoring and capacity planning because gateway configuration depends on it.

**Interview point:** Do not say every Kong deployment requires PostgreSQL. DB-less deployments use declarative configuration and do not need a PostgreSQL database for gateway entities.

## 15. Have you configured API authentication in the gateway?

**Suggested answer:**

"My resume does not document a production implementation where I configured API authentication inside Kong or another API Gateway, so I would not claim that I have done that hands-on. I understand the configuration flow.

At a high level, I would identify the API Service and Route, select the required authentication method, configure the gateway plugin or policy, connect it to the identity provider if required, and define the claims, scopes or consumer permissions that should be accepted. Then I would test valid, expired, missing and invalid credentials and confirm that unauthenticated requests are rejected before reaching the upstream service."

**Common gateway authentication methods:**
- API key authentication.
- JWT validation.
- OAuth 2.0 access-token validation.
- OpenID Connect integration with an identity provider.
- Mutual TLS for client-certificate authentication.
- Basic authentication for limited or legacy use cases, normally over TLS.

**Example design using Keycloak and Kong:**
1. Register the API client and configure the required flow in Keycloak.
2. Configure Kong's supported OIDC integration with the Keycloak issuer and discovery metadata.
3. Attach the authentication plugin to the relevant Kong Route or Service.
4. Define accepted scopes, claims, audiences and authorization rules.
5. Test valid and invalid tokens, expiry, issuer and audience.
6. Forward only the required identity information to the upstream service.
7. Keep client secrets protected and rotate them according to policy.

Kong's OpenID Connect plugin is an Enterprise capability. The exact plugin or integration option depends on the Kong edition and architecture.

## 16. Are you using Keycloak as an OAuth service, and what exactly did you do with it?

**Suggested answer:**

"My resume does not identify Keycloak as a product I have implemented in my current project, so I would not claim that I have configured it in production. I understand its role in an API security architecture.

Keycloak can act as an identity provider and OAuth 2.0 authorization server, and it supports OpenID Connect. We can create a Realm and configure Clients, users, roles, scopes and redirect URIs. Applications authenticate through Keycloak and receive tokens. An API Gateway such as Kong can validate the access token and apply the required policies before forwarding the request to the backend."

**How the integration works:**

`User / Application → Keycloak → Access Token → Kong Gateway → Backend API`

**Important concepts:**

- **Realm:** Security boundary that contains users, clients, roles and identity-provider configuration.
- **Client:** An application or service registered in Keycloak.
- **Client ID:** Identifier for the registered application.
- **Client secret:** Credential for a confidential client; it must be protected.
- **Access token:** Token presented to an API to authorize access.
- **ID token:** OpenID Connect token that carries authentication information for the client; it is not a substitute for an API access token.
- **Scope:** Represents requested or granted access.
- **Role:** Represents an assigned permission or application role.
- **Issuer / discovery endpoint:** Identifies the Keycloak realm and publishes its OIDC metadata and endpoints.
- **JWKS:** Public keys used by a resource server or gateway to verify signed JWTs.

**Common flows:**

| Flow | Suitable use |
|---|---|
| Authorization Code with PKCE | User-facing web, mobile or public clients |
| Client Credentials | Machine-to-machine communication where a service authenticates as itself |
| Refresh token | Obtaining a new access token where the client and policy allow it |

**What the gateway validates:**
- Token signature and signing key.
- Issuer (`iss`).
- Audience (`aud`), where required by the API.
- Expiry (`exp`) and not-before (`nbf`).
- Required scopes or roles.
- Other route-specific authorization rules.

**A good practical example to explain:**

"Suppose a mobile application calls an order API. The user signs in through Keycloak using Authorization Code with PKCE. Keycloak issues an access token. The client sends that token in the Authorization Bearer header. Kong validates the token and checks the required scope or claims. If the request is valid, Kong forwards it to the order service. If the token is missing, invalid or expired, the gateway rejects the request."

**Important:** OAuth 2.0 is an authorization framework. OpenID Connect adds an identity/authentication layer on top of OAuth 2.0. In an interview, describe Keycloak as an identity provider and OAuth 2.0 / OIDC server rather than simply calling it an OAuth service.

---

# Resume Alignment and Accuracy Notes

The candidate profile is aligned exclusively to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**: **DevOps Engineer** with 5+ years of experience; TCS (April 2021–Present) as an AWS Dev Operations Engineer in Cloud Infrastructure Operations; Pune, India; serving notice period with one month remaining; B.E. Mechanical Engineering, University of Mumbai, 2019; AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals. The resume supports AWS infrastructure operations, Terraform, CloudFormation, Ansible, Jenkins, GitLab CI/CD, Git/GitHub/GitHub Actions, Docker, Kubernetes (EKS, GKE, Minikube), Helm, monitoring, Python and Bash. V8 also documents ServiceNow platform development, AWS security patching and passwordless authentication using managed identities. Linux administration is a supporting skill, not the candidate’s primary job title. GCP is listed in the skills section, but the resume does not state GCP-only years or give detailed GCP project responsibilities. The resume does not name a client or a specific project. Do not claim tools, implementation details, project metrics or ownership that the resume does not support. Preserve each interviewer question exactly as provided.
# Technical References

1. GitHub Actions workflow syntax: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
2. GitHub-hosted runners: https://docs.github.com/en/actions/concepts/runners/github-hosted-runners
3. GitHub self-hosted runners: https://docs.github.com/en/actions/concepts/runners/self-hosted-runners
4. GitHub workflow artifacts: https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts
5. GitHub – Store and share data with workflow artifacts: https://docs.github.com/en/actions/tutorials/store-and-share-data
6. Kubernetes Services: https://kubernetes.io/docs/concepts/services-networking/service/
7. Kubernetes Ingress: https://kubernetes.io/docs/concepts/services-networking/ingress/
8. Kong Gateway configuration and PostgreSQL datastore: https://developer.konghq.com/gateway/configuration/
9. Kong Gateway DB-less mode: https://developer.konghq.com/gateway/db-less-mode/
10. Kong Gateway authentication: https://developer.konghq.com/gateway/authentication/
11. Kong Gateway OpenID Connect: https://developer.konghq.com/gateway/openid-connect/
12. Keycloak – Securing applications and services with OpenID Connect: https://www.keycloak.org/securing-apps/oidc-layers
13. Keycloak Server Administration Guide: https://www.keycloak.org/docs/latest/server_admin/

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
