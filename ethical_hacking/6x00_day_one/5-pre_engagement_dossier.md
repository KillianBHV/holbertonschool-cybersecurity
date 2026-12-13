# Pre-Engagement Dossier: Nexus Financial

Prepared by: Security Assessment Consultant, Vanguard Security
For Review by: Sarah Chen, Vanguard Lead Consultant
Client: Nexus Financial

## 1. Executive Summary
Vanguard Security has been engaged by Nexus Financial—a European digital payments platform processing approximately €2M in daily transactions across three markets—to conduct a comprehensive, independent security assessment ahead of their upcoming Series B funding round. Requested as a mandatory condition of closing by lead investor Meridian Capital, the engagement aims to evaluate the security posture of Nexus Financial's core payment infrastructure, applications, and internal access controls within a strict four-week window (two weeks prior to the investor board meeting in six weeks). Key parties involved include James Okafor (CISO, Nexus Financial), Thomas (CTO & Co-founder), Maria (CFO & Board Liaison), and the Vanguard Security testing team led by Sarah Chen.

## 2. Scope Document

### In-Scope Assets
* **Core Payments API:** Ruby on Rails application hosted on AWS (eu-west-1), utilizing Amazon EKS (Kubernetes), RDS (PostgreSQL), and S3 buckets (Staging and Production environments, subject to tiered rules below).
* **Customer-Facing Web Application:** Primary web portal handling customer payment flows to the core API.
* **Mobile Applications:** Official iOS and Android client applications (API endpoints and client-side binary/storage analysis).
* **Backoffice Admin Panel:** Internal operations portal located at admin.nexus-financial.com (including authorized credentialed testing).
* **Perimeter & Remote Access Infrastructure:** External-facing WireGuard VPN gateway endpoints serving Nexus Financial's ~40 remote employees.
* **VerifyID Integration Endpoints (Nexus-Side Only):** API endpoints owned and hosted by Nexus Financial that initiate requests to and receive callbacks/webhooks from VerifyID.

### Out-of-Scope Assets
* **VerifyID Third-Party Infrastructure:** All servers, APIs, and databases owned or managed by VerifyID. Justification: Nexus Financial does not own this infrastructure, and testing third-party systems without explicit written authorization from VerifyID constitutes unauthorized access (illegal under EU cybercrime statutes).
* **Stripe Payment Gateway Infrastructure:** External Stripe APIs and processing servers. Justification: Third-party PCI-DSS Level 1 infrastructure outside Nexus Financial's legal ownership and authorization.
* **AWS Underlying Cloud Infrastructure:** Physical hardware, hypervisors, and managed service planes belonging to Amazon Web Services. Justification: Prohibited under the AWS Shared Responsibility Model and Acceptable Use Policy.
* **Employee Personal Devices & Home Networks:** BYOD hardware or residential ISPs of the ~40 remote workers. Justification: Legal privacy boundaries under GDPR and lack of corporate ownership.
* **Denial of Service (DoS/DDoS) & Volumetric Stress Testing:** Any automated flooding or resource exhaustion attacks against any environment. Justification: High risk of disrupting €2M/day in live payment processing and jeopardizing the Series B closing.

### Scope Boundaries (Gray Areas & Recommendations)
* **VerifyID KYC Integration:**
  * **Recommendation:** Restrict testing strictly to Nexus Financial's outbound API handlers, input validation, and inbound webhook/callback endpoints using mocked responses or sandboxed test tokens. Do not transmit live or malformed payloads to VerifyID's production API without prior written consent from VerifyID.
  * **Reasoning:** Protects both Vanguard and Nexus from third-party breach liability and avoids polluting VerifyID's compliance audit logs or triggering automated fraud blocks.
* **Production vs. Staging Environments:**
  * **Recommendation:** Adopt a Hybrid Two-Phase Approach: conduct full invasive exploitation, fuzzing, and vulnerability discovery in the Staging environment (which mirrors production), followed by non-destructive, read-only validation (proof-of-concept verification without data modification) on Production.
  * **Reasoning:** Directly resolves the CTO/CFO conflict—satisfying the CTO's need for real-world production assurance while guaranteeing the CFO zero downtime or transaction disruption during investor due diligence.
* **Social Engineering (Phishing Campaign):**
  * **Recommendation:** Exclude from the initial 4-week technical sprint (or defer to a separate, post-closing phase).
  * **Reasoning:** A full-staff phishing campaign across 40 employees introduces significant operational distraction, potential helpdesk panic, and GDPR/HR legal complexities during a critical fundraising window. Additionally, recent accidental exposure of API keys on GitHub suggests higher immediate ROI from auditing secrets management and technical access controls.

## 3. Rules of Engagement (RoE)

### Testing Windows & Authorized Hours
* **Staging Environment:** 24/7 authorized testing.
* **Production Environment:** Authorized strictly during EU business hours (09:00–18:00 CET, Monday–Friday).
* **Reasoning:** Although the CTO noted real attackers operate 24/7, Nexus has a lean engineering team (4 backend, 2 frontend, 1 DevOps). Testing production during business hours ensures engineers are immediately available to respond if an anomaly occurs, protecting the CFO's uptime requirement.

### Testing Approach
* **Recommendation:** Gray Box Testing (authenticated and unauthenticated testing with architectural documentation, API schemas, staging access, and standard/admin test accounts provided).
* **Reasoning:** With a strict 4-week deadline (and report delivery required 2 weeks before the investor meeting), pure black-box reconnaissance wastes valuable time. Gray-box testing maximizes vulnerability coverage across the Ruby on Rails API, EKS cluster, and admin panel, directly addressing the CISO's goal of finding flaws before Meridian Capital's auditors do.

### Communication Protocols
* **Routine Testing & Technical Queries:** Vanguard Lead Consultant (Sarah Chen) communicates directly with Nexus CISO (James Okafor) via encrypted messaging (Signal/Wire) or dedicated Slack Connect channel.
* **Production Validation Notices:** Vanguard notifies James Okafor and the designated DevOps lead at least 2 hours prior to executing any production validation checks.

### Emergency Stop Procedures
* **Triggers:** Any degradation in payment API latency, database lockups, service outage, unintended data alteration, or suspicion of third-party interference.
* **Authority to Call:** James Okafor (CISO), Thomas (CTO), Maria (CFO), or Sarah Chen (Vanguard Lead).
* **Execution:** Immediate verbal/phone call to the Emergency Hotlines followed by written confirmation. Vanguard ceases all traffic within 5 minutes and preserves logs for root-cause analysis.

### Data Handling Procedures (GDPR & PII)
* **Minimization:** Testers will use synthetic/dummy customer accounts and test IBANs wherever possible. If real customer PII (names, addresses, bank details) is encountered via a vulnerability, testing on that vector halts immediately after capturing minimal, redacted proof-of-concept evidence (e.g., record count and masked fields).
* **Storage & Encryption:** All engagement artifacts and reports are stored exclusively on encrypted, EU-hosted Vanguard servers (AES-256 at rest, TLS 1.3 in transit) compliant with GDPR.
* **Retention & Destruction:** Any inadvertently captured PII is purged immediately upon PoC verification; all engagement raw data and logs are securely wiped using cryptographic erasure within 30 days of final report acceptance.

### Incident Discovery Protocol
* If Vanguard discovers indicators of active compromise, unauthorized persistence, or remnants from last month's GitHub API key leak, testing on affected systems pauses immediately.
* Sarah Chen will notify James Okafor via out-of-band phone call within 1 hour, providing preserved forensic timestamps and IoCs without tipping off the threat actor, allowing Nexus Financial to initiate their Incident Response plan.

### 4. Communication Plan
* Designated Points of Contact:
  * Nexus Financial:
    * Primary Operational & Technical PoC: James Okafor, CISO (j.okafor@nexus-financial.com)
    * Executive Escalation / Technical Sign-off: Thomas, CTO & Co-founder
    * Executive Escalation / Business Continuity: Maria, CFO & Board Liaison
  * Vanguard Security:
    * Engagement Lead: Sarah Chen, Lead Security Consultant
    * Technical Execution: Assigned Vanguard Penetration Testing Team
* Reporting Cadence:
  * Daily Pulse (Async): Brief end-of-day status update via secure channel summarizing systems tested and progress against timeline.
  * Weekly Checkpoint (Sync): 30-minute video call every Friday between Sarah Chen and James Okafor to review preliminary findings and unblock access issues.
  * Critical / High-Risk Alerts: Immediate notification within 2 hours of validating any Critical/High vulnerability (especially those risking live payment integrity or PII exposure).
* Draft & Final Reports: Draft report delivered at end of Week 3; final executive and technical report delivered at end of Week 4 (providing a full 2-week buffer prior to the Meridian Capital investor meeting).
* Stakeholder Management (Resolving CTO vs. CFO Disagreement):
  * Frame the Staging-First + Controlled Production Validation model as a win-win tailored to both executives' mandates:
    * For Thomas (CTO): Emphasize that Gray-Box testing on a production-mirror staging environment plus live configuration/PoC verification gives deeper, more realistic attack coverage in 4 weeks than noisy blind attacks.
    * For Maria (CFO): Guarantee zero production stress-testing, business-hours-only production validation with DevOps standby, and an instant kill-switch—ensuring zero revenue loss or investor disruption.
  * Require joint sign-off from both the CTO and CFO (alongside the CISO) on the Scope Document before kickoff.
* Secure Communication Channels:
  * Real-time coordination: Signal or dedicated, encrypted Slack channel restricted to named personnel.
  * Sensitive deliverables & credentials: PGP-encrypted email or Vanguard's zero-knowledge encrypted client portal.

## 5. Risk Register
|Risk ID|Risk Description|Likelihood|Impact|Mitigation Strategy|
|---|---|:---:|:---:|---|
|**R-01**|**Production Payment Outage:** Invasive testing triggers a crash or latency spike in the Ruby on Rails API or RDS database, halting €2M/day in transactions during investor due diligence.|Medium|Critical|Conduct all invasive/automated testing on Staging; limit Production to manual, read-only PoC validation during EU business hours (09:00–18:00 CET) with DevOps on standby.|
|**R-02**|**Invalid Legal Authorization:** CISO James Okafor (hired 3 months ago) signs the contract without formal board/co-founder sign-off, exposing Vanguard to legal liability if CTO or CFO objects.|**Medium**|**Critical**|Require countersignatures from at least two corporate officers/board members (CTO Thomas and CFO Maria) alongside the CISO on the Statement of Work and RoE prior to starting.|
|**R-03**|**Unauthorized Third-Party Testing (VerifyID / Stripe):** Testing payloads leak across API integrations into VerifyID or Stripe environments, violating third-party terms and cyber laws.|**Medium**|**High**|Explicitly exclude external VerifyID/Stripe hosts; enforce outbound proxy filtering/mocking on staging; obtain written confirmation from Nexus regarding sandbox boundaries.|
|**R-04**|**Timeline Compression & Delayed Kickoff:** Prolonged debate between CTO and CFO or delays in provisioning staging/VPN credentials eats into the strict 4-week window before the investor deadline.|**High**|**High**|Present the compromise scope immediately; enforce a hard Go/No-Go gate where the 4-week clock starts only upon receipt of signed RoE and working credentials.|
|**R-05**|**GDPR Breach via PII Exposure:** Testers access unmasked production customer bank details or KYC documents and store them insecurely on testing laptops.|**Low**|**High**|Use synthetic test data; prohibit bulk data exfiltration; mandate immediate redaction and encrypted EU-only storage with 30-day cryptographic destruction.|
|**R-06**|**Remnant Compromise from Past GitHub Leak:** Attackers who harvested the leaked API keys last month remain dormant in AWS/EKS and disrupt the environment during testing.|**Low**|**High**|Include a targeted secrets/IAM audit in Week 1 and follow the Incident Discovery Protocol to isolate and escalate any pre-existing indicators of compromise immediately.|

## 6. Go / No-Go Checklist
Testing must not commence until every condition below is verified and checked off by the Vanguard Lead Consultant:
* **Dual Executive Authorization Signed:** Formal Statement of Work (SoW) and Rules of Engagement signed by James Okafor (CISO) and co-signed by CTO (Thomas) and CFO (Maria) confirming board-level legal authority.
* **Scope Compromise Ratified:** Written agreement from CTO and CFO on the Staging-first / Production-validation boundary and deferral of employee phishing.
* **VerifyID Boundary Confirmed:** Written confirmation from Nexus Financial defining exact Nexus-owned API endpoints and confirming no live traffic will be routed to VerifyID production systems.
* **Asset Inventory & IP Whitelisting Complete:** Exact hostnames, AWS account IDs, CIDR ranges, and staging URLs confirmed, with Vanguard testing IPs whitelisted in Nexus WAF/security groups.
* **Test Accounts & Environment Access Provisioned:** Valid WireGuard VPN profiles, staging environment access, and role-based test credentials (standard user + https://nexus-financial.com operations account) verified working.
* **Emergency Contacts & Escalation Tested:** 24/7 phone numbers and encrypted communication channels verified with James Okafor and Nexus DevOps lead.
* **GDPR Data Processing Addendum (DPA) Executed:** Signed DPA in place governing synthetic test data usage and PII handling/destruction rules.
