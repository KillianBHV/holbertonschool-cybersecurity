# Vanguard Offensive Security - Careers & Recruitment Plan

## Role 1: Infrastructure Penetration Tester
Do you enjoy dissecting complex network architectures and chaining misconfigurations until you reach Domain Admin? Vanguard is looking for an Infrastructure Penetration Tester to assess the real-world resilience of our clients' core networks and servers against targeted attacks.

### 1. Positioning & Collaboration
You will operate within our core offensive security team, reporting directly to the Lead Penetration Tester. On client engagements, you will work closely with internal System and Network Administrators as well as Chief Information Security Officers (CISOs) to translate technical findings into actionable remediation plans.

### 2. Scope of Intervention
* **In-Scope:** Internal and external network perimeters (LAN, Wi-Fi, VPNs, firewalls), Windows and Linux servers, and Active Directory environments.
* **Out-of-Scope:** Complex web application business logic (handled by Web App Consultants), cloud-native IAM configurations (handled by Cloud Assessors), human manipulation (Social Engineering), and embedded/industrial hardware (IoT/OT).

### 3. Key Technical & Soft Skills
* **Technical:** Strong command of core networking protocols (TCP/IP, routing, VLAN segmentation), Windows/Linux system administration, Active Directory attack paths, and industry-standard tooling (Nmap, BloodHound, NetExec, Metasploit).
* **Soft Skills:**
  * **Actionable Technical Writing:** Documenting every step of an attack chain with clear evidence so administrators can reproduce and patch the issue.
  * **Constructive Communication:** Explaining critical system misconfigurations to infrastructure teams clearly and diplomatically, focusing on risk reduction rather than blame.

### 4. Relevant Certifications
* **OSCP (Offensive Security Certified Professional):** Validates hands-on exploitation methodology under strict time constraints and solid reporting discipline.
* **CRTP (Certified Red Team Professional)** or **PNPT:** Demonstrates practical mastery of Active Directory enumeration, lateral movement, and privilege escalation.

### 5. Distinction from Adjacent Roles
* **Vs. Red Team Operator:** As an Infrastructure Pentester, your approach is overt and exhaustive—you work within an agreed timeframe to uncover as many vulnerabilities as possible. A Red Team Operator acts covertly over months to test a client's detection and response capabilities (SOC/Blue Team) through a single stealthy path.
* **Vs. Cloud Security Assessor:** You focus on traditional on-premise or hosted network/OS layers rather than auditing logical control planes and identity policies within AWS, Azure, or GCP.

### 6. Typical Engagement Scenario
* **Scoping:** Reviewing target IP ranges, network diagrams, and signing the Rules of Engagement (RoE) to define strict testing boundaries.
* **Execution:** Connecting to the client's internal network, identifying exposed services, capturing or cracking initial user credentials, and pivoting through Active Directory to demonstrate full domain compromise.
* **Deliverable:** Producing a dual-audience report (an executive risk summary for leadership and a step-by-step remediation guide for sysadmins), followed by a live debriefing session.

## Role 2: Cloud Security Assessor
Do you enjoy untangling complex identity policies, hunting for subtle misconfigurations in cloud control planes, and chaining permissions to escalate privileges? Vanguard is looking for a Cloud Security Assessor to evaluate the real-world resilience of our clients' cloud architectures before attackers exploit them.

### 1. Positioning & Collaboration
You will act as a specialized member of our offensive security unit, reporting to the Lead Penetration Tester and frequently partnering with Infrastructure and Web consultants on hybrid engagements. On client projects, you will collaborate directly with Cloud Architects, DevOps/Platform Engineers, and CISOs to harden their cloud environments.

### 2. Scope of Intervention
* **In-Scope:** Public cloud environments (AWS, Azure, GCP), Identity and Access Management (IAM) policies, cloud storage (S3 buckets, Azure Blobs), container orchestration (Kubernetes), serverless functions, and Infrastructure-as-Code (Terraform/CloudFormation).
* **Out-of-Scope:** The underlying physical infrastructure managed by the cloud provider (under the Shared Responsibility Model), traditional on-premise local networks (handled by Infrastructure Pentesters), and deep application business logic (handled by Web App Consultants).

### 3. Key Technical & Soft Skills
* **Technical:** Deep architectural knowledge of at least one major cloud provider (AWS, Azure, or GCP), proficiency in reading and abusing JSON/YAML permission policies, command-line mastery (AWS CLI, Az CLI), and specialized auditing/exploitation tooling (ScoutSuite, Prowler, Pacu, CloudFox).
* **Soft Skills:**
  * **Systemic Analytical Thinking:** Connecting seemingly minor configuration flaws across multiple cloud services to demonstrate a critical data-exfiltration or takeover path.
  * **DevOps-Friendly Collaboration:** Translating security findings into practical, code-level fixes (such as hardened IAM JSON policies or Terraform snippets) that engineering teams can easily deploy.

### 4. Relevant Certifications
* **CARTP (Certified Azure Red Team Professional)** or **ACRTP (AWS Cloud Red Team Professional):** Validates hands-on capability to enumerate and exploit privilege escalation paths in live cloud environments.
* **AWS Certified Security – Specialty (or Microsoft AZ-500):** Demonstrates comprehensive mastery of native cloud security controls, logging mechanisms, and secure architectural design.

### 5. Distinction from Adjacent Roles
* **Vs. Infrastructure Penetration Tester:** Rather than scanning ports and exploiting operating systems over a network, you audit logical control planes, APIs, and trust relationships—often starting with read-only auditor credentials to map out escalation paths.
* **Vs. Web Application Security Consultant:** While a Web Consultant tests the application hosted on a cloud instance, you assess the cloud wrapper around it (e.g., whether that instance holds overly permissive IAM roles that compromise the entire cloud tenant).

### 6. Typical Engagement Scenario
* **Scoping:** Identifying target cloud accounts or tenants (AWS Account IDs, Azure Subscriptions), defining Rules of Engagement, and securing a read-only audit role from the client to initiate the review.
* **Execution:** Running automated enumeration tools (ScoutSuite/Prowler) to map exposed assets, followed by manual analysis of IAM roles and trust policies to escalate privileges from a standard user to full Cloud Administrator.
* **Deliverable:** Delivering an architecture-focused security report detailing discovered attack paths alongside ready-to-use configuration patches, followed by a technical walkthrough with the client's Cloud and DevOps teams.

# Role 3: Web Application Security Consultant
Do you enjoy breaking application business logic, dissecting modern APIs, and uncovering vulnerabilities that automated scanners completely miss? Vanguard is looking for a Web Application Security Consultant to test the security of our clients' critical web platforms and guide engineering teams toward cleaner, safer code.

### 1. Positioning & Collaboration
You will serve as a core pillar of our offensive security team, reporting to the Lead Penetration Tester and often providing the initial foothold that enables deeper Infrastructure or Cloud assessments. On engagements, you will work directly with Software Developers, Tech Leads, Software Architects, and Product Owners.

### 2. Scope of Intervention
* **In-Scope:** Modern web applications (Single Page Apps, customer portals), APIs (REST, GraphQL), authentication and session mechanisms (OAuth, JWT), access controls (IDOR/privilege escalation), and complex business logic workflows.
* **Out-of-Scope:** Underlying server operating systems and internal corporate networks (handled by Infrastructure Pentesters), cloud-native IAM configurations (handled by Cloud Assessors), and native mobile binaries (iOS/Android, handled by Mobile Pentesters).

### 3. Key Technical & Soft Skills
* **Technical:** Mastery of HTTP/HTTPS protocols, deep familiarity with the OWASP Top 10, strong code-reading skills across common web stacks (JavaScript, Python, PHP, Java, C#), and advanced proficiency with interception proxies (Burp Suite Pro, Caido) and fuzzing tools (ffuf).
* **Soft Skills:**
  * **Developer Empathy & Pedagogy:** Explaining why a vulnerability exists within a specific codebase and providing practical, secure code snippets without lecturing the engineering team.
  * **Methodical Rigor:** Systematically mapping and testing every user role (unauthenticated, standard user, admin) to uncover subtle logic flaws that require human intuition.

### 4. Relevant Certifications
* **BSCP (Burp Suite Certified Practitioner)**: Validates practical, time-constrained proficiency in identifying and exploiting complex web vulnerabilities.
* **OSWE (Offensive Security Web Expert)** or **CBBH (Certified Bug Bounty Hunter)**: Demonstrates advanced mastery of modern web exploitation, API attacks, and white-box source code review.

### 5. Distinction from Adjacent Roles
* **Vs. Infrastructure Penetration Tester:** While an Infrastructure Pentester targets network services and underlying operating systems, you focus strictly on the application layer (ports 80/443), manipulating application logic, inputs, and session tokens.
* **Vs. Mobile Application Penetration Tester:** Although both roles interact with backend APIs, you limit your testing to web browsers and web HTTP traffic rather than decompiling Android (APK) or iOS (IPA) binaries or testing local mobile device storage.

### 6. Typical Engagement Scenario
* **Scoping:** Defining target URLs (typically staging/UAT environments), obtaining test credentials for each distinct user privilege level, and establishing boundaries (e.g., excluding Denial-of-Service testing).
* **Execution:** Manually mapping all application endpoints using Burp Suite, testing authorization boundaries (such as accessing another tenant's records via IDOR), and chaining an injection flaw (SQLi or XSS) to demonstrate tangible data impact.
* **Deliverable:** Producing a comprehensive report containing exact HTTP requests to reproduce every finding alongside code-level remediation guidance, followed by a collaborative remediation workshop with the client's development team.

## Strategic Rationale - Vanguard Security
I selected these three roles because they cover the core technical stack of any modern organization, spanning from internal systems and networks to cloud environments and application business logic. Almost every offensive engagement relies on at least one of these three foundational pillars. While the remaining four specialties are equally critical, they act as targeted extensions that depend on this core baseline to operate effectively. Prioritizing these hires demonstrates a deliberate, phased growth strategy for Vanguard: building a versatile team to address the primary needs of most clients first, before layering on more specialized capabilities over time.