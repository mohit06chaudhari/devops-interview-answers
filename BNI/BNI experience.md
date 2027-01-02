# BNI – Interview Experience

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

> **Preparation note:** All 34 Round 1 questions below are preserved verbatim from the supplied notes. Answers are aligned to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**. The resume confirms AWS infrastructure operations, cloud security-related services, CI/CD workflows, Terraform, containers and monitoring. It does not document hands-on ownership of an SBOM programme, a named SBOM generator, HashiCorp Vault, IaC scanning tools or PCI-DSS compliance. Those topics are explained as technical knowledge and recommended designs, not represented as personal implementation.

## Candidate profile to use

- **Role:** AWS Dev Operations Engineer – Cloud Infrastructure Operations at Tata Consultancy Services (TCS).
- **Experience:** 5+ years in AWS infrastructure operations, enterprise Linux operations and production application delivery.
- **AWS and security-related services listed:** EC2, VPC, IAM, S3, EBS, ELB/ALB, Auto Scaling, EKS, ECS, Lambda, Route 53, CloudWatch, AMIs, NAT, security groups, Secrets Manager, KMS, GuardDuty, WAF and Security Hub.
- **Infrastructure and delivery tools listed:** Terraform, CloudFormation, Ansible, Git, GitHub, GitHub Actions, Jenkins, GitLab CI/CD, AWS CodePipeline, Maven, Docker, Kubernetes (EKS, GKE, Minikube) and Helm.
- **Monitoring and logs listed:** CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana.
- **Automation / operating systems:** Python, Bash, cron, RHEL, SUSE, CentOS 7, Ubuntu, Solaris and HP-UX.
- **Certifications:** AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.
- **Important boundaries:** V8 does not name an SBOM generator, SCA platform, IaC scanner, Vault implementation, PCI-DSS assessment or ownership of PCI controls. It does not name a client or specific project. Do not claim hands-on work with tools such as Trivy, Syft, Dependency-Track, Sonatype Lifecycle, HashiCorp Vault, Checkov or tfsec unless that experience is independently true.

---

# ROUND 1 – TECHNICAL

### 1. Tell me about your experience, specifically focusing on the security aspects of what you have worked on.

**Answer:**

I have 5+ years of experience in AWS infrastructure operations, enterprise Linux and production application delivery. From the security side, my resume includes AWS IAM, least-privilege access, MFA, Secrets Manager, KMS, GuardDuty, WAF, Security Hub and S3 access controls.

My approach is to restrict access, protect credentials, keep systems patched, monitor security events and make sure infrastructure changes go through an approved process. I also work with Terraform and CI/CD workflows, where security checks can be included before infrastructure or application changes are released.

I would be clear that my resume documents these technologies and security-related responsibilities, but it does not show that I owned a dedicated enterprise DevSecOps or PCI-DSS compliance programme.

### 2. All the tools you mentioned-are those tools you personally worked on, or are they just part of the project?

**Answer:**

I would separate them into three groups. First are the tools I have actually used in my role, such as AWS services, Linux, Git, Maven, Jenkins, GitLab CI/CD, Terraform, Docker, Kubernetes and monitoring tools listed in my resume. Second are technologies listed in my skills that I can discuss, but where I would clarify the depth of my hands-on exposure. Third are tools that may exist in a project but that I have not personally configured or operated.

I do not claim ownership of every tool just because it is part of a project. I explain exactly what I configured, what I supported, and what another team owned.

### 3. Why do you think we need an SBOM?

**Answer:**

SBOM stands for Software Bill of Materials. It is an inventory of the software components and dependencies included in an application or container image.

It helps us answer questions such as:

- Which open-source libraries and versions are included?
- Is a vulnerable library present in one of our applications?
- Which application versions are affected by a newly disclosed vulnerability?
- Are there any licence or policy concerns?
- Can we provide a component inventory during an audit?

For example, if a vulnerability is reported in a Java library used by a banking payment API, its SBOM helps us find every released payment-service version that contains the affected library.

An SBOM is an inventory, not proof that an application is secure. It needs to be combined with vulnerability analysis, policy checks and remediation.

### 4. Can you explain the SBOM flow ideally?

**Answer:**

A practical SBOM flow would look like this:

1. A developer commits code for a banking service, such as an account or payment API, and the CI pipeline starts.
2. The application is built and its dependencies are resolved.
3. An SBOM generator inventories the direct and transitive dependencies, versions and package metadata.
4. The SBOM is generated in a standard format such as CycloneDX or SPDX.
5. The SBOM is linked to the exact service version, build ID, commit and JAR or container image digest.
6. The SBOM is stored with the build artifact and sent to an SBOM management or analysis platform.
7. The platform checks components for known vulnerabilities, licence issues and internal policies.
8. Findings are assigned to the relevant owners. Critical findings can block release; approved exceptions must be documented.
9. The SBOM and scan evidence are retained so the organisation can investigate future vulnerabilities and answer audit requests.

I would generate the SBOM from the same source or image that is being released, not from a different build.

### 5. You generated an SBOM yesterday and today. Since builds happen frequently, what do you do with those SBOMs?

**Answer:**

I would not overwrite yesterday's SBOM with today's file. Each SBOM should be linked to a unique build or release identity.

For example, for an account or payment service, I would store the service name, release version, build number, source commit, image digest, generation time and pipeline run. The latest build gets a new SBOM, while previous release SBOMs remain available according to the retention policy.

I would also ingest each new SBOM into the component analysis platform. That lets us compare versions, identify newly introduced dependencies and re-evaluate old components when new vulnerabilities are disclosed.

For short-lived development builds, the retention policy may differ from released production artefacts. The organisation should define that policy rather than deleting evidence arbitrarily.

### 6. Where do you store the SBOM files?

**Answer:**

I would store them in a controlled artefact repository or encrypted object storage, not in an engineer's laptop or an unprotected shared folder.

For an AWS design, I could use a private S3 bucket with encryption, versioning, restricted IAM access, audit logging and an appropriate retention policy. The SBOM can also be attached to or stored alongside the exact release artefact in the repository.

I would keep an index with application name, version, build ID, commit, image digest and timestamp so an SBOM can be found quickly. Access should be read-only for most auditors and consumers.

### 7. How do you decide what action to take based on the SBOM?

**Answer:**

The SBOM tells us what components are present. I then use vulnerability and policy analysis to decide what action is required.

I would check:

1. Whether a component has a known vulnerability.
2. Severity and exploitability, including whether it is known to be exploited.
3. Whether the affected package and version are actually present in the released artefact.
4. Whether the vulnerable functionality is reachable or used, where that information is available.
5. Whether the component violates an approved licence or internal policy.
6. Whether a fixed version or safe alternative is available.

A critical issue may block the release. A lower-risk finding may become a tracked remediation task. Any accepted exception should have an owner, reason, approval, compensating control and expiry date.

### 8. Think from an audit perspective-if an auditor asks for the last six months of generated SBOMs, how would you provide that information?

**Answer:**

I would use the SBOM inventory and metadata index rather than search through individual pipeline workspaces.

I would filter by the requested date range and banking service, such as the payment API, then export the SBOMs and a manifest containing service version, build ID, commit, image digest, generation timestamp and storage location.

I would also provide evidence that the files were protected from unauthorised modification, such as storage access policies, version history, integrity checks or signatures where implemented, and access logs. I would verify that the export is complete and provide it through an approved, access-controlled channel.

The retention period must be defined by organisational policy, contracts and applicable regulations. Six months should not be treated as a universal retention period for every organisation.

### 9. What tool are you primarily using for generating SBOMs?

**Answer:**

My current V8 resume does not identify a primary SBOM generation tool, so I should not claim one as hands-on experience.

For a practical open-source design, I would consider Trivy or Syft to generate an SBOM in CycloneDX or SPDX format, then use Dependency-Track to manage the component inventory and continuously analyse risk. The choice depends on the build ecosystem and organisation's requirements.

The important point is to generate the SBOM from the exact build or image being released and retain it with the artefact.

### 10. Is Sonatype open source or licensed?

**Answer:**

Sonatype has both free/community offerings and commercial products, so I would not describe the entire Sonatype product family as open source.

For example, Sonatype lists a free Community Edition for Nexus Repository. Its Pro, Pro+ and Enterprise offerings are paid. Sonatype's software composition analysis and governance capabilities are commercial offerings, and product packaging can change over time.

I would first clarify which Sonatype product the organisation means, such as Nexus Repository or the software composition analysis and governance platform. The official pricing page is the right place to confirm the current edition and licence details.

### 11. Do you know the pricing of Sonatype?

**Answer:**

I would not give one general price because Sonatype pricing depends on the product, deployment model, edition, usage and contract.

As a current public example checked on 2 January 2027, Sonatype's pricing page lists Nexus Repository Community Edition at no charge, Nexus Repository Cloud Pro starting at USD 1,950 per year plus consumption, and self-hosted Nexus Repository Pro starting at USD 7,500 per year. Pro+ and Enterprise packages are quote-based. These figures are examples for Nexus Repository, not a price for every Sonatype security or SBOM product.

For an enterprise purchase, I would confirm the current written quote with Sonatype rather than rely on an old estimate.

### 12. If an organization does not want to spend money, what open-source alternatives would you suggest?

**Answer:**

I would first separate SBOM generation from continuous component analysis because one tool may not cover both.

- **Trivy:** can generate SBOMs and scan images, filesystems and SBOM files for vulnerabilities and licences.
- **Syft:** can generate SBOMs from container images and filesystems.
- **Dependency-Track:** can ingest CycloneDX SBOMs, maintain an application/component portfolio, track vulnerability and licence risk, and evaluate policies.
- **OWASP Dependency-Check:** can identify known vulnerabilities in supported project dependencies.
- **Grype:** can scan container images, filesystems and SBOMs for known vulnerabilities.
- **Nexus Repository Community Edition:** can provide free artifact repository capabilities, but it is not a replacement for a complete SCA or SBOM governance platform.

A possible low-cost combination is Trivy or Syft for SBOM generation and Dependency-Track for inventory and ongoing analysis. The organisation still needs to operate, patch, secure and maintain these tools.

### 13. Can Trivy generate SBOMs?

**Answer:**

Yes. Trivy can generate SBOMs in formats such as CycloneDX and SPDX.

For example, for a container image, the pipeline can run Trivy with the image target, select the CycloneDX or SPDX format and save the output as a build artefact. Trivy also supports filesystem scanning.

One important point is that SBOM generation and vulnerability scanning are separate activities. If I need vulnerability results as well as a component inventory, I must configure the relevant scanner options rather than assume every SBOM output automatically contains vulnerability findings.

### 14. Can you use Trivy as your auditing solution?

**Answer:**

I can use Trivy to generate technical evidence, such as SBOMs and vulnerability scan results, but I would not use Trivy alone as the complete audit solution.

An audit process also needs a retained history of artefacts, traceability to releases, policy approvals, exceptions, remediation tickets, access controls, timestamps and evidence retrieval. Trivy can provide scanner output, while an SBOM management platform, artefact repository and evidence-retention process manage the wider lifecycle.

For example, Trivy can generate and scan an SBOM, Dependency-Track can maintain the component portfolio and policies, and controlled storage can retain the original SBOMs and reports for audit.

### 15. What do you think is the difference between Trivy and Dependency-Track?

**Answer:**

Trivy is primarily a scanner and SBOM generator. It can scan container images, filesystems, repositories, configuration and SBOM files for supported security findings.

Dependency-Track is an SBOM and component analysis platform. It ingests SBOMs, keeps track of components across application versions, monitors them for newly disclosed vulnerabilities and licence or policy violations, and provides portfolio-level reporting.

In simple terms: **Trivy helps generate and scan; Dependency-Track helps manage and continuously monitor the software component inventory.** They can be used together rather than treated as direct replacements.

### 16. Let's say you have a database password and need to provide datasource details to an application running in a container. What are the ways to secure that password?

**Answer:**

For a banking payment or account service, I would avoid keeping the database password in the Dockerfile, source code, image layer or plain-text configuration file. V8 also documents my support for passwordless authentication using managed identities, which helps avoid static credentials where the target service supports it.

My preferred options are:

1. Use a managed secret store such as AWS Secrets Manager or HashiCorp Vault.
2. Authenticate the workload using an IAM role or another workload identity, instead of keeping a long-lived cloud access key.
3. Where supported, use short-lived or dynamically generated database credentials.
4. Inject the secret at runtime using a supported secrets integration, such as a CSI driver or controlled secret mount.
5. Prefer a read-only file mount with restrictive permissions over exposing the value in command-line arguments or environment variables, where the application supports it.
6. Restrict who can exec into production containers or access the worker nodes.
7. Rotate credentials and audit secret access.

The application still needs access to the credential to authenticate, so the goal is to minimise exposure, duration and the number of people or processes that can retrieve it.

### 17. When we say HashiCorp Vault or another secrets manager, somebody still has to upload the password there. Correct?

**Answer:**

For a static password, yes, some trusted process has to provision it initially. But it does not have to be a person manually uploading and reading the password.

A better design is to generate the credential automatically during database provisioning, then pass it directly to the secrets manager through a protected automation identity. Another option is dynamic database credentials, where Vault creates a temporary database user when an authorised application requests access.

That reduces human handling and avoids sharing a permanent password.

### 18. When that secret is injected into a container, someone with access to the container can still retrieve it. Correct?

**Answer:**

Yes, depending on the type of access. If a person has sufficient permission to exec into the container, inspect its environment or read the mounted secret file, they may be able to retrieve the credential.

Mounting a secret securely protects it at rest and controls delivery, but it cannot guarantee that a privileged person with access to the running workload can never see it. We have to combine secret delivery with runtime access controls, short-lived credentials and auditing.

### 19. How do you solve that problem?

**Answer:**

I would reduce the need for a reusable password first. If the database supports IAM or workload identity authentication, the application can obtain short-lived authentication rather than hold a long-lived password.

If a password is required, I would use dynamic database credentials from Vault or a managed secrets service. The application authenticates using its workload identity, receives a short-lived credential, and the credential expires or is rotated automatically.

I would also restrict container exec permissions, node access and secret-file permissions, and audit all privileged access. This reduces exposure, although it does not make a privileged administrator technically powerless over the runtime.

### 20. How do you ensure the person uploading the password never knows the actual password?

**Answer:**

I would avoid manual password entry and use automated credential generation.

For example, when provisioning a database for a banking service, an automation identity can create the database account and store the generated credential directly in a secrets manager. With Vault dynamic database secrets, Vault can create a temporary database user and return the credential only to the authorised workload.

The operator manages the policy and automation but does not need to view the generated application credential. I would also separate duties so the person managing the pipeline cannot read the secret value.

### 21. How do you prevent anyone-including administrators-from seeing the actual password?

**Answer:**

I would first clarify that absolute prevention is not realistic if the application receives a conventional plaintext password. A sufficiently privileged administrator who controls the host, container runtime or application process may be able to inspect the running workload or its memory.

The stronger solution is to avoid a reusable password wherever possible. Use workload identity or database IAM authentication, short-lived tokens, dynamic credentials and automatic rotation. Restrict access to the secrets platform, separate administrator roles, encrypt secrets at rest, audit break-glass access and prevent routine operators from reading secret values.

Confidential-computing techniques can reduce some privileged-host risks in supported architectures, but they do not justify claiming that no administrator could ever access a secret. I would state the residual risk honestly.

### 22. How do you stop a container from running as the root user?

**Answer:**

At the image level, I create a dedicated non-root user and set it as the default user with the Dockerfile USER instruction.

At Kubernetes level, I set runAsNonRoot and a non-zero runAsUser in the Pod security context. I would also disable privilege escalation, drop unnecessary Linux capabilities and use a read-only root filesystem where possible.

Example Dockerfile approach:

    # Create a dedicated non-root application user.
    RUN useradd --uid 10001 --create-home appuser

    # Run the application as that user by default.
    USER 10001

Example Kubernetes security settings:

    securityContext: # Set container security rules.
      runAsNonRoot: true # Reject root execution.
      runAsUser: 10001 # Use the non-root user ID.
      allowPrivilegeEscalation: false # Prevent gaining extra privileges.
      readOnlyRootFilesystem: true # Prevent writes to the container root filesystem.
      capabilities: # Control Linux capabilities.
        drop: # Remove the capabilities the app does not need.
          - ALL # Remove Linux capabilities not required by the application.

I would validate the setting by checking the process user inside the running container and by testing that the workload starts correctly without root permissions.

### 23. Have you done Infrastructure as Code (IaC) scanning?

**Answer:**

My V8 resume confirms Terraform, CloudFormation and Ansible, but it does not name a dedicated IaC security scanner such as Checkov or tfsec. I should not claim hands-on use of a scanner that is not documented.

I understand the purpose and where it fits: scan infrastructure definitions during pull requests, identify insecure configurations before deployment and block serious policy violations. If asked about my actual work, I would explain the Terraform validation and review activities I performed and clearly separate them from dedicated security scanning.

### 24. When I say IaC scanning, what exactly do we do there?

**Answer:**

IaC scanning means analysing infrastructure code and configuration files before they create or modify cloud resources.

For example, we scan Terraform, CloudFormation, Kubernetes manifests or other supported configuration files to find insecure settings. The scan can identify a public storage bucket, an overly open security group, excessive IAM permissions, missing encryption or a resource exposed to the internet.

The scan runs in CI, usually on a pull request. Findings are reviewed and prioritised, and critical issues can block the merge until they are fixed or receive an approved exception. IaC scanning helps catch misconfigurations before they reach production; it does not prove that the live environment is secure.

### 25. Can you list down the things that are scanned during IaC scanning?

**Answer:**

Common checks include:

1. Publicly accessible S3 buckets or storage.
2. Security groups or firewall rules open to all IPs or unnecessary ports.
3. Publicly exposed databases or compute instances.
4. Overly permissive IAM policies and wildcard permissions.
5. Hard-coded passwords, tokens or access keys.
6. Missing encryption for storage, databases or supported services.
7. Disabled audit logging, monitoring or access logging.
8. Missing backups, retention settings or deletion protection where required.
9. Weak TLS or insecure protocol settings.
10. Privileged containers, root execution or missing Kubernetes security contexts.
11. Unpinned or outdated provider, module or image references where policy checks support them.
12. Missing required security tags or policy-defined configuration.

The exact checks depend on the scanner, file types, custom policies and cloud environment.

### 26. Apart from passwords, what else do you think IaC scanning looks for?

**Answer:**

It also looks for insecure network exposure, public resources, excessive permissions, missing encryption, weak TLS settings, disabled logging, missing backups, privileged workloads, insecure container settings and non-compliant cloud configurations.

For example, a Terraform security group allowing SSH from anywhere or an S3 bucket configured for public access can be flagged even if no password is present.

### 27. You said you worked in a PCI-DSS environment. Tell me the usual activities that happen daily, monthly, and quarterly.

**Answer:**

I would first clarify my exact role. My current V8 resume does not document direct PCI-DSS control ownership or a PCI assessment role, so I should only claim activities I actually performed in an in-scope environment.

A practical operating rhythm could look like this:

- **Daily:** review required security and audit-log alerts, monitor critical systems, investigate suspicious events, check backup and security-agent failures, review production changes and track urgent vulnerabilities.
- **Monthly:** review patch and vulnerability status, overdue remediation, access changes, security exceptions, configuration deviations and evidence completeness. The organisation may set these monthly reviews as internal policy; this is not a universal PCI-DSS monthly checklist.
- **Quarterly:** perform the required internal vulnerability scans and external ASV scans, remediate findings and complete required rescans. Also review other controls according to their own specified cadence and the organisation's risk programme.

Important PCI-DSS frequencies are requirement-specific. For example, specified audit logs are reviewed at least daily, internal and external vulnerability scans are performed at least once every three months, and network security control configurations are reviewed at least once every six months. Critical security patches must be installed within one month of release under the applicable requirement.

### 28. On a daily basis, what activities do you perform? Just list them.

**Answer:**

For day-to-day cloud infrastructure and production operations, my list would be:

1. Check infrastructure, application and security alerts.
2. Review relevant logs and investigate anomalies.
3. Check system and application availability.
4. Monitor CPU, memory, disk and network utilisation.
5. Review production incidents and change tickets.
6. Check critical vulnerability and patch alerts.
7. Verify backup and scheduled-job status.
8. Review access or permission changes requiring attention.
9. Check certificate and service expiry alerts.
10. Update tickets and record evidence of completed actions.

For a PCI-DSS environment, the exact in-scope systems and required log reviews must be identified from the organisation's PCI scope and control procedures.

### 29. Other than SBOM, CBOM, SAST, and related scans, what else do you do regularly?

**Answer:**

Other regular security and operations activities can include:

- IAM and privileged-access reviews.
- Patch and configuration compliance checks.
- Firewall, security-group and network-rule reviews.
- Centralised log monitoring and alert investigation.
- Endpoint and malware-protection monitoring.
- Backup and restore verification.
- TLS certificate and encryption checks.
- Change, incident and access-ticket reviews.
- Container and Kubernetes runtime security checks.
- Remediation tracking, exception review and audit evidence collection.

I would describe only the activities I personally performed as my own responsibilities. The list above is a broader operating model, not a claim that all these controls were part of my current assignment.

### 30. How many requirements are there in PCI-DSS?

**Answer:**

PCI DSS version 4.0.1 has **12 principal requirements grouped under six security goals**. The 12 requirements contain many detailed sub-requirements and testing procedures, so the total number of individual controls is much larger than 12.

As of 2 January 2027, PCI SSC's document library lists PCI DSS v4.0.1. I would name the version when answering because the standard can be revised.

### 31. When we say an application is PCI-DSS compliant, what are the requirements that need to be met?

**Answer:**

I would first establish whether the application stores, processes or transmits cardholder data or sensitive authentication data, or can affect the security of the cardholder data environment.

PCI DSS applies to the relevant entity and in-scope environment, not just to an application in isolation. The organisation must define the cardholder data environment and connected or security-impacting systems, confirm scope, and implement the applicable requirements.

For an application, that usually means secure network boundaries, hardened configurations, protecting account data, secure development and vulnerability management, access control, logging and monitoring, regular testing and supporting security policies. The evidence and assessment method depend on the organisation's role and validation path, such as an applicable SAQ or a Report on Compliance.

A development team cannot declare an application compliant only because it passed SAST or an SBOM scan. The full applicable control set and assessment evidence matter.

### 32. What are the PCI-DSS requirements?

**Answer:**

PCI DSS v4.0.1 has 12 principal requirements under six goals:

**Goal 1 – Build and maintain a secure network and systems**
1. Install and maintain network security controls.
2. Apply secure configurations to all system components.

**Goal 2 – Protect account data**
3. Protect stored account data.
4. Protect cardholder data with strong cryptography during transmission over open, public networks.

**Goal 3 – Maintain a vulnerability management programme**
5. Protect all systems and networks from malicious software.
6. Develop and maintain secure systems and software.

**Goal 4 – Implement strong access control measures**
7. Restrict access to system components and cardholder data by business need to know.
8. Identify users and authenticate access to system components.
9. Restrict physical access to cardholder data.

**Goal 5 – Regularly monitor and test networks**
10. Log and monitor all access to system components and cardholder data.
11. Test security of systems and networks regularly.

**Goal 6 – Maintain an information security policy**
12. Support information security with organisational policies and programmes.

These are the principal requirement headings; each includes more detailed requirements and testing procedures.

### 33. Have you worked on those PCI-DSS requirements directly?

**Answer:**

My V8 resume does not document direct PCI-DSS assessment ownership or responsibility for implementing all 12 requirements. It does confirm related infrastructure and security experience, including AWS IAM, least privilege, MFA, Secrets Manager, KMS, GuardDuty, WAF, Security Hub, S3 access controls, monitoring, infrastructure operations and CI/CD workflows.

I would explain the specific controls I actually supported, such as access management, infrastructure changes, monitoring or security-related operations, only where they were genuinely part of my assignment. I would not claim that I led PCI-DSS compliance, worked directly with a QSA or owned the full audit unless that is true.

### 34. Any questions for me?

**Answer:**

Yes, thank you. I would like to understand how the organisation manages SBOMs and software supply-chain risk today. Do you use a central platform for SBOM inventory and continuous vulnerability monitoring, and would this role be responsible for operating those controls or integrating them into CI/CD pipelines?

---

## PCI-DSS frequency points to remember

These are examples of explicit frequencies in PCI DSS v4.0.1, not a universal daily/monthly/quarterly calendar:

- **Daily:** specified audit logs are reviewed at least once daily under Requirement 10.4.1. Automated mechanisms are required for audit-log reviews under 10.4.1.1.
- **At least every three months:** internal vulnerability scans under 11.3.1 and external vulnerability scans by a PCI SSC Approved Scanning Vendor under 11.3.2. Scans are also required after significant changes.
- **At least every six months:** network security control configurations are reviewed under Requirement 1.2.7. User accounts and related access privileges are reviewed under Requirement 7.2.4.
- **Within one month:** critical security patches and updates must be installed within one month of release under Requirement 6.3.3.

The exact applicability, evidence and testing method must be confirmed against the current PCI DSS standard and the entity's assessment scope. Do not present a missed periodic control as fixed simply by performing it later; PCI SSC explains that periodic controls cannot be retroactively backdated.

## Final interview reminders

1. Keep your introduction consistent with V8: DevOps Engineer with 5+ years of experience, TCS, AWS Dev Operations Engineer in Cloud Infrastructure Operations.
2. Do not invent an SBOM generator, SCA platform, IaC scanner, Vault implementation or PCI-DSS ownership. V8 does not identify those as hands-on tools or responsibilities.
3. Explain SBOM as the inventory, Trivy as a generator/scanner, and Dependency-Track as a portfolio and continuous component-analysis platform.
4. Remember that a secrets manager protects storage and delivery, but a privileged user may still access a secret exposed to a running process. Dynamic credentials or workload identity are stronger than long-lived passwords.
5. IaC scanning checks configuration before deployment. It does not by itself prove that deployed resources remain secure.
6. PCI DSS v4.0.1 has 12 principal requirements under six goals. Specific controls have different frequencies; do not invent one universal monthly checklist.
7. When asked about direct experience, explain your actual contribution and distinguish it from recommended designs or conceptual knowledge.

---

## References checked for this guide

- [PCI Security Standards Council – PCI DSS document library](https://www.pcisecuritystandards.org/document_library/) — current document library listing PCI DSS v4.0.1.
- [PCI SSC – PCI DSS overview and intended audience](https://www.pcisecuritystandards.org/standards/pci-dss/) — scope context for entities that store, process or transmit payment account data or can affect the security of the CDE.
- [PCI SSC FAQ 1087 – quarterly vulnerability scan frequency](https://www.pcisecuritystandards.org/faqs/1087/) — scans at least once every three months and after significant changes.
- [PCI SSC FAQ 1597 – vulnerability ranking and patch timelines](https://www.pcisecuritystandards.org/faqs/1597/) — critical patches within one month under Requirement 6.3.3.
- [PCI SSC FAQ 1572 – missed periodic controls](https://www.pcisecuritystandards.org/faqs/1572/) — periodic controls cannot be performed retroactively or backdated.
- [Sonatype pricing](https://www.sonatype.com/products/pricing) — current public pricing examples and quote-based offerings; check the relevant product and deployment model.
- [Trivy documentation – SBOM generation](https://trivy.dev/docs/latest/guide/supply-chain/sbom/) — CycloneDX and SPDX SBOM generation.
- [Trivy documentation – SBOM scanning](https://trivy.dev/docs/latest/target/sbom/) — scanning SBOM files for vulnerabilities and licences.
- [OWASP Dependency-Track documentation](https://docs.dependencytrack.org/) — SBOM ingestion, component inventory, continuous analysis and policy management.

---

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
