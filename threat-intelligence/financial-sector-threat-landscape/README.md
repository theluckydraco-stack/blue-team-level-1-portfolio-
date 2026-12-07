# Digital Financial Services Threat Landscape

> **Project moved:** Active research, documentation and future updates now live in the [standalone repository](https://github.com/theluckydraco-stack/financial-sector-threat-landscape). This directory is retained as a historical snapshot for existing links.

## Project Status

**Research, strategic assessment and vendor-neutral detection design complete — laboratory validation is the next phase**

The project is maintained through a weekly financial-threat watch so credible new reporting can change actor rankings, attack models and detection priorities.

[View the current project status and validation checkpoint](PROJECT-STATUS.md).

## Problem Statement

Modern financial services are not contained inside traditional bank servers. Banks, payment processors, fintech platforms and cryptocurrency services depend on cloud accounts, SaaS applications, virtualisation, APIs, developers, outsourced support teams, software vendors, open-source packages and other third parties. [ENISA notes that the finance sector increasingly relies on ICT infrastructure, providers and their supply chains.](https://www.enisa.europa.eu/topics/cybersecurity-of-critical-sectors/finance)

Attackers therefore do not always begin by attacking the system that holds the money. They may first compromise a **trusted relationship** capable of influencing money, customer data or financial operations, such as:

```text
A help desk that can reset MFA
A developer who can modify transaction software
A cloud session that can access production systems
A support agent who can view customer information
A supplier that stores financial records
A SaaS integration connected to several applications
A payment-approval or beneficiary-change process
```

The [2024 DMM Bitcoin theft](https://www.fbi.gov/news/press-releases/fbi-dc3-and-npa-identification-of-north-korean-cyber-actors-tracked-as-tradertraitor-responsible-for-theft-of-308-million-from-bitcoindmmcom) demonstrates this problem. North Korean actors first targeted an employee of Ginco, a wallet-software provider, through a fake LinkedIn recruitment approach and malicious Python code. They later used stolen session information to impersonate the trusted employee and likely manipulate a legitimate transaction request, resulting in the theft of approximately USD 308 million. The initial target was not the exchange holding the funds; it was a trusted employee and supplier positioned inside the transaction process.

This means that evidence must be collected from the places where trust is granted and exercised—not only from endpoint antivirus or firewall logs:

```text
Identity and MFA records
Help-desk and account-recovery tickets
Cloud and SaaS audit logs
Developer, repository and CI/CD activity
Supplier and application logs
Customer-support access records
Payment, beneficiary and transaction events
Fraud, AML and sanctions-monitoring systems
```

I therefore analyse each threat by asking:

1. Which financial asset, service or transaction is at risk?
2. Which person, system, supplier or process is trusted to influence it?
3. How could an attacker abuse that trust?
4. What evidence would the abuse leave behind?
5. How could a financial SOC detect, investigate and contain it?
6. What control should the organisation change to prevent the same attack path from succeeding again?

The project is therefore not only asking, *“Which threat actor is dangerous?”* It is asking:

> **Which trusted relationship gives an attacker a path to money, customer data or financial operations; where would the evidence appear; and how should the financial institution detect and stop that abuse?**

## Who This Is Written For

The project is designed for two audiences:

1. **SOC and incident-response readers** — people who need attack paths, logs, detections, hunting ideas and containment priorities.
2. **Security leaders and business stakeholders** — people who need to understand motivation, financial exposure, third-party consequences and the confidence behind each assessment.

Technical terms are explained briefly when they first appear. A fuller glossary is available in the [Reader Guide](methodology/reader-guide.md).

## How to Read the Actor Names

Security companies often assign different names to partly overlapping activity. These names are working intelligence labels, not automatically the legal names of fixed organisations.

For this project:

- an **actor or activity cluster** is a set of incidents researchers believe are related;
- an **actor family** groups related source-specific labels without claiming they are identical;
- an **extortion brand** is a public name used to threaten victims or publish stolen data and may be used by changing operators.

I preserve the name used by each source and explain uncertainty where definitions differ.

## Why Each Profile Is Included

| Priority | Profile | Plain-language reason for inclusion | Financial-sector relevance |
|---:|---|---|---|
| 1 | [DPRK financial-theft activity](actor-profiles/dprk-financial-theft.md) | North Korean operations have directly stolen money and virtual assets from banks, payment systems, cryptocurrency exchanges and their technology providers | Direct theft, cloud compromise, developer targeting, laundering, sanctions, software supply chains and remote-worker risk |
| 2 | [Scattered Spider / UNC3944](actor-profiles/scattered-spider.md) | This financially motivated cluster often persuades help desks to reset accounts and MFA, then uses the stolen identity to access cloud and SaaS systems | Financial-services targeting, identity recovery, outsourced support, customer data and extortion |
| 3 | [CL0P-branded mass exploitation](actor-profiles/clop.md) | These campaigns exploit widely used enterprise software, steal concentrated business data and extort many organisations at scale | Third-party exposure, managed file transfer, ERP systems, data theft and systemic supplier risk |
| 4 | [APT41](actor-profiles/apt41.md) | I first encountered APT41 in a Blue Team Level 1 training exercise. I retained it as a comparison case because it shows how espionage, surveillance, public-facing exploitation and financially motivated activity can overlap | Useful comparison for strategic targeting, supply-chain risk and broad exploitation, but not ranked as the most active direct financial thief |
| 5 | [Cobalt Group](actor-profiles/cobalt-group.md) | This historical cybercriminal operation moved from employee phishing into ATM, card-processing, payment and SWIFT-connected systems | Shows the complete path from workstation compromise to organised bank cash-out |
| 6 | [Silence](actor-profiles/silence.md) | This historical banking actor recorded employee activity to learn how legitimate financial procedures worked before stealing money | Shows why process reconnaissance, screen recording and valid-account monitoring matter |

The ranking is supported by a [documented relevance-scoring method](methodology/relevance-scoring.md) and [machine-readable score set](data/relevance-scoring.csv). Cobalt Group and Silence are retained as historical comparators because their strongest detailed public reporting is older than the selected 2023–2026 period.

## Intelligence Requirements

I aimed to answer:

1. Which threat actors or attack models are most relevant to digital financial services during 2023–2026?
2. Which parts of the ecosystem do they target: banks, payments, fintech, cryptocurrency, cloud identity, SaaS or third parties?
3. What financial, criminal or strategic outcome are they pursuing?
4. What does the timing and choice of victims suggest?
5. Which real-world organisations, public events, government interests or criminal systems are credibly connected to the activity?
6. Which attack behaviours recur across the profiles?
7. Which logs would allow a financial SOC to detect those behaviours?
8. Which controls reduce risk across several attack models?
9. Where do sources disagree, and how confident should the assessment be?

## Scope

- **Financial ecosystem:** Banks, payment processors, fintech platforms, cryptocurrency exchanges and services, card-processing environments, SWIFT-connected organisations and financial technology providers
- **Modern attack surface:** Cloud identity, SaaS, APIs, third-party integrations, outsourced IT and business-process services, virtualisation, edge devices, open-source dependencies, software supply chains and Web3 infrastructure
- **Geography:** Europe, with Eastern Europe used as regional context without allowing geography to override stronger current evidence
- **Current period:** 2023–2026
- **Historical activity:** Included when it explains an actor's development, a sponsor relationship or a recurring financial attack model

## Analytical Model

Each major claim moves through the following chain:

```text
Technical observation
        ↓
Victim, asset and campaign context
        ↓
Source assessment of motive or attribution
        ↓
My confidence-qualified assessment
        ↓
Operational and strategic implications
```

For example, targeting a hotel reservation database is not recorded only as database access. The analysis also asks who was expected to stay there, why travel information was valuable, what the publisher assessed, which alternative explanations remain and what the case teaches decision-makers.

## Research Rules

- I separate **observed fact**, **publisher assessment** and **my judgement**.
- I describe the evidence and source quality behind important conclusions.
- I assign confidence and consider alternative explanations.
- I explain new concepts in plain language.
- I prioritise current financial-sector relevance over the order used in the training course.
- I use MITRE ATT&CK to organise behaviour, not to prove attribution.
- I name people and companies only when reliable public sources do so and preserve legal wording such as `alleged`, `charged` or `assessed`.
- I do not merge overlapping actor labels without source-specific evidence.
- I do not publish live malicious files, credentials, personal data or course assessment material.

The detailed method is documented in the [Analytic Framework](methodology/analytic-framework.md).

## Completed Analysis

### Final and sector-wide assessments

- [European financial-sector threat baseline](analysis/sector-threat-baseline.md)
- [Executive assessment](analysis/executive-assessment.md)
- [Financial attack-model comparison](analysis/attack-model-comparison.md)
- [Cross-actor detection priorities for a financial SOC](analysis/cross-actor-detection-priorities.md)
- [Financial SOC telemetry catalogue](analysis/financial-soc-telemetry-catalogue.md)
- [Payment fraud and business email compromise](analysis/payment-fraud-and-bec.md)
- [AI-enabled fraud and impersonation](analysis/ai-enabled-fraud-and-impersonation.md)
- [Malicious traffic distribution systems](analysis/malicious-traffic-distribution-systems.md)
- [DDoS and operational resilience](analysis/ddos-and-operational-resilience.md)
- [Exploitation before a patch exists](analysis/exploitation-before-patch.md)
- [From threat intelligence to detection](analysis/intelligence-to-detection-workflow.md)
- [DORA operational alignment](analysis/dora-operational-alignment.md)
- [Modern parallels, updates and deprecated concepts](analysis/modern-parallels-and-updates.md)
- [Financial threat timeline — 2023 to 2026](analysis/campaign-timeline-2023-2026.md)
- [Skills demonstrated and honest limitations](analysis/skills-demonstrated.md)

### Current profiles

- [DPRK financial-theft profile](actor-profiles/dprk-financial-theft.md)
- [Scattered Spider / UNC3944 profile](actor-profiles/scattered-spider.md)
- [CL0P-branded mass exploitation profile](actor-profiles/clop.md)
- [APT41 comparison profile](actor-profiles/apt41.md)

### Historical banking profiles

- [Cobalt Group](actor-profiles/cobalt-group.md)
- [Silence](actor-profiles/silence.md)
- [Historical Eastern European bank-intrusion comparison](campaign-analysis/eastern-european-bank-intrusions.md)

### Campaign and incident analysis

- [DMM Bitcoin 2024 attack path](campaign-analysis/dmm-bitcoin-2024.md)
- [Bybit 2025 theft and laundering context](campaign-analysis/bybit-2025.md)
- [UNC1069 cryptocurrency social engineering and Axios supply-chain compromise — 2026](campaign-analysis/unc1069-crypto-social-engineering-and-axios-2026.md)
- [Kali365 Microsoft 365 token phishing — 2026](campaign-analysis/kali365-microsoft-365-token-phishing-2026.md)
- [UNC3944 help-desk-to-SaaS attack path](campaign-analysis/unc3944-helpdesk-to-saas.md)
- [MOVEit 2023 mass data-theft campaign](campaign-analysis/moveit-2023.md)
- [Oracle E-Business Suite 2025 extortion campaign](campaign-analysis/oracle-ebs-2025.md)
- [Coinbase 2025 support-insider and customer-social-engineering case](campaign-analysis/coinbase-2025-support-insider-extortion.md)

### Detection engineering

- [Financial SOC detection specifications](detections/README.md)
- [Experimental Sigma rules](detections/sigma/README.md)
- [Identity reset followed by SaaS exfiltration](detections/identity-reset-to-saas-exfiltration.md)
- [Device-code OAuth token abuse](detections/device-code-oauth-token-abuse.md)
- [Public application exploitation followed by a web shell](detections/public-app-exploitation-to-web-shell.md)
- [Suspicious support-agent customer-data access](detections/support-insider-data-access.md)
- [Payment-detail change and BEC correlation](detections/payment-change-bec.md)
- [Voice or video impersonation followed by a high-risk payment](detections/voice-deepfake-payment-request.md)
- [Developer compromise leading to transaction manipulation](detections/developer-to-transaction-compromise.md)
- [Malicious redirect chain and financial brand impersonation](detections/malicious-redirect-brand-impersonation.md)
- [Bulk data collection followed by cloud exfiltration](detections/bulk-data-to-cloud-exfiltration.md)
- [Virtualisation and recovery-control compromise](detections/virtualisation-and-recovery-control.md)
- [Payment-system reconnaissance and operator imitation](detections/payment-system-operator-imitation.md)
- [DDoS traffic correlated with service degradation](detections/ddos-service-degradation.md)

### Threat-intelligence platform and implementation design

- [MISP design for the financial threat landscape](platform-design/misp-financial-threat-model.md)
- [Detection-validation roadmap](lab-plans/detection-validation-roadmap.md)
- [Windows identity correlation lab](lab-plans/windows-identity-correlation/README.md)

### Supporting data and methodology

- [Actor comparison dataset](data/actor-comparison.csv)
- [Actor relevance scoring](data/relevance-scoring.csv)
- [Financial attack-model dataset](data/attack-model-comparison.csv)
- [Research source log](data/source-log.csv)
- [Operational extension source log](data/operational-extension-source-log.csv)
- [Strategic context register](data/strategic-context-register.csv)
- [Operational context register](data/operational-context-register.csv)
- [Detection coverage matrix](data/detection-coverage-matrix.csv)
- [Telemetry requirements dataset](data/telemetry-requirements.csv)
- [Common ATT&CK techniques](attack-mapping/common-techniques.md)
- [Reader Guide](methodology/reader-guide.md)
- [Relevance Scoring Method](methodology/relevance-scoring.md)

## Final Finding

The strongest financial-sector risks are not limited to malware on bank workstations:

```text
Direct theft of funds and virtual assets
Identity recovery, device-code and session-token compromise
Cloud and SaaS account takeover
Trusted developer, open-source package and supplier access
Mass exploitation of internet-facing enterprise software
Data theft followed by extortion
Business email compromise and payment diversion
AI-assisted voice, video and identity impersonation
Support-insider access used for customer fraud
Selective redirect infrastructure delivering financial phishing
Movement from employee systems into ATM and payment infrastructure
Observation of legitimate employee procedures before fraud
Attacks on virtualisation, identity and recovery systems
DDoS and geopolitically linked disruption
```

The practical goal is not to predict the exact actor name that will attack next. It is to ensure that a financial institution can detect and contain the access paths that the most relevant attackers repeatedly use.

## Current Implementation Gap

The intelligence research, telemetry requirements and detection specifications are complete, but the detections have not yet been validated against a live or laboratory SIEM dataset.

The next hands-on phase is defined in the [Detection Validation Roadmap](lab-plans/detection-validation-roadmap.md). The first practical target is the [Windows identity correlation lab](lab-plans/windows-identity-correlation/README.md), which uses the existing Windows Server and Windows 11 environment before later cloud identity and SaaS testing.

## Maintenance

[Material update index](updates/README.md) · [Latest verified consolidation — 6 December 2026](updates/2026-12-06-financial-threat-watch.md).

A weekly threat watch reviews authoritative reporting for developments that could change the actor ranking, attack models, detection priorities or strategic conclusions. Material changes will be incorporated with source and confidence notes.