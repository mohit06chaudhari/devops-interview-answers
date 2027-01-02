# DevOps Interview Answers

Company-wise interview preparation notes based on questions shared from actual interview rounds.

## Companies

- [CGI – Interview Experience](CGI/CGI%20experience.md) — DevSecOps, secure CI/CD, Azure identity and Key Vault, IaC, SSDLC, threat modelling, monitoring and client-round preparation.
- [CBC – Interview Experience](CBC/CBC%20experience.md) — Jenkins CI/CD, Kubernetes RBAC and troubleshooting, Terraform state, SAST release gates, credential exposure and operational automation.
- [BNI – Interview Experience](BNI/BNI%20experience.md) — SBOM lifecycle, supply-chain security, secrets management, container hardening, IaC scanning and PCI-DSS interview questions.
- [Antino – Interview Experience 2](Antino/Antino%20experience%202.md) — DevOps / DevSecOps technical interview covering high availability, Kubernetes, CI/CD security, vulnerability management, Terraform drift and DDoS protection.
- [Accenture – Interview Experience 2](Accenture/Accenture%20experience%202.md) — Four rounds covering DevSecOps, CI/CD, AWS/Azure, Kubernetes, Terraform, security controls and client technical scenarios.
- [Barclays](Barclays/1st%20Round.md) — First-round questions and structured interview answers.
- [Capgemini – Round 1](Capgemini/1st%20Round.md) — First-round questions and structured interview answers.
- [Capgemini – Round 2](Capgemini/2nd%20Round.md) — Second-round questions and structured interview answers.
- [Walmart – Round 1](Walmart/1st%20Round.md) — First-round questions and structured interview answers.
- [Walmart – Round 2](Walmart/2nd%20Round.md) — Second-round questions and structured interview answers.
- [Infosys – Interview Experience 1 (Technical Round)](Infosys/Interview%20Experience%201%20-%20Technical%20Round.md) — Technical interview questions and structured answers.
- [Infosys – Interview Experience 2 (Technical Round)](Infosys/Interview%20Experience%202%20-%20Technical%20Round.md) — Technical interview questions and structured answers.
- [Infosys – Interview Experience 2 (HR Round)](Infosys/Interview%20Experience%202%20-%20HR%20Round.md) — HR questions and concise interview answers.
- [Infosys – Interview Experience 1 (Manager / Alignment and HR Follow-up)](Infosys/Interview%20Experience%201%20-%20Manager%20Alignment%20and%20HR%20Follow-up.md) — Manager alignment and HR follow-up questions with answers.

- [NTT DATA – Linux Interview Questions](NTT%20DATA/Interview%20Questions.md) — Linux administration, troubleshooting and high-availability interview questions with structured answers.

- [Unidentified Company – Senior DevOps Engineer L2 (MNC)](Unidentified%20Company/Senior%20DevOps%20Engineer%20L2%20%28MNC%29.md) — GitHub Actions, runners, workflow artifacts, Kubernetes Services, API Gateway, Kong, PostgreSQL, authentication and Keycloak.
- [Unidentified Company – AWS / GCP DevOps Interview](Unidentified%20Company/AWS%20-%20GCP%20DevOps%20Interview.md) — AWS compute, storage, load balancing, EC2 recovery, S3 and Route 53.
- [Unidentified Company – DevOps SRE Screening Round](Unidentified%20Company/DevOps%20SRE%20Screening%20Round.md) — SRE principles, error budgets, SLIs/SLOs, incident management, Terraform and compliance as code.
- [Unidentified Company – GCP DevOps Interview](Unidentified%20Company/GCP%20DevOps%20Interview.md) — GCP landing zones, resource hierarchy, IAM, Shared VPC and secure Compute Engine access.
- [Unidentified Company – Senior DevOps Engineer Interview (4–7 Years)](Unidentified%20Company/Senior%20DevOps%20Engineer%20Interview%20%284-7%20Years%29.md) — AWS, Terraform, CI/CD, Kubernetes, Linux, scaling and troubleshooting.
- [Friend's DevOps Interview – Interviewer from Antino](Unidentified%20Company/Friend's%20DevOps%20Interview%20-%20Antino%20Interviewer.md) — Kubernetes API deployment, secrets, load balancing, storage, Istio, Jenkins and Prometheus.
- [Unidentified Company – DevOps / Cloud Support Interview](Unidentified%20Company/DevOps%20-%20Cloud%20Support%20Interview.md) — Kubernetes, Gateway API, NetworkPolicy, secrets, container security, CI/CD runners, cluster operations and EKS networking.
- [Unidentified Company – UK MNC Senior DevOps / SRE Interview](Unidentified%20Company/UK%20MNC%20-%20Senior%20DevOps-SRE%20Interview.md) — CV validation, AWS, scripting, CI/CD, Terraform, DNS, deployment strategies and HAProxy health checks.

## Candidate Profile Source of Truth

All candidate-specific answers in this repository must align exclusively to the latest supplied resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)**. The profile is **DevOps Engineer | AWS Cloud | Terraform & CloudFormation | Kubernetes | CI/CD**, with 5+ years of experience at TCS (April 2021–Present) as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. The V8 resume lists Pune, India and one month remaining in the notice period. It confirms a B.E. in Mechanical Engineering from the University of Mumbai (2019), RHCSA, Microsoft Azure Fundamentals and the AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026. It documents AWS infrastructure provisioning and operations, Terraform, CloudFormation, Ansible, Jenkins/GitLab build and deployment workflows for Java, Python and Node.js applications, Docker/Kubernetes/Helm deployment support, ServiceNow platform development, AWS security patching and passwordless authentication using managed identities. It also records a 40% reduction in MTTR through monitoring and observability improvements. Linux administration is a supporting capability within the broader DevOps/cloud infrastructure role, not the candidate’s primary job title. GCP is listed among cloud-platform skills, but the resume does not state GCP-only years or provide detailed GCP project responsibilities. V8 does not name a client or specific application architecture.
## Format

Each company folder contains round-wise Markdown files. Original interviewer questions are preserved, followed by practical first-person answers, examples, commands, and configuration snippets where relevant.

**Interview answer and code style:** Keep answers natural, short and in first person. Use banking-domain examples where appropriate. Keep code samples small enough to write during a live interview. Use familiar commands and simple variable names. Add a plain-language comment to every active code/configuration line; when the language does not allow a safe inline comment, put a clear comment immediately above that line. Avoid over-engineered scripts, nested abstractions and unnecessary options. Explain production hardening separately.

