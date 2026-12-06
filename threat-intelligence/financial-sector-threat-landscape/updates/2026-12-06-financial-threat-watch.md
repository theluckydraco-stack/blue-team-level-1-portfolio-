# Financial Threat Watch — 6 December 2026

Review: selected material reporting since the repository's 3 August checkpoint, including 1 December research. This is a verified consolidation, not an exhaustive weekly archive.

## Decision

Retain the existing ranked profiles: DPRK financial theft, Scattered Spider / UNC3944 and CL0P. The evidence reinforces DPRK's direct-theft relevance but does not provide a comparable European incidence dataset or a full rescore. Add the following attack-model extensions and detection-validation candidates. None is a validated SIEM rule.

## 1. A valid transaction can still be fraudulent

**Problem.** A payment system can accept a cryptographically valid request even when the business owner never intended the payment.

**Observed evidence.** The FBI's 31 October alert attributes theft of over USD 6 billion from Binance on 29 October to DPRK TraderTraitor. Chainalysis independently describes unauthorised transfers across chains, including valid signed Ethereum delegation authorisations and ordinary signed transfers. The signing-system intrusion route is not established by those observations.

Mandiant's 1 September BREEZE COMET report documents a separate Brazilian banking campaign: stolen privileged accounts, searches for payment authentication certificates and access to financial applications preceding hundreds of fraudulent transactions. GTIG formerly called the cluster UNC5669; Plump Spider and SHADOW-AETHER-064 overlap with its reporting, not necessarily with every incident.

**Analyst question:** Did a trusted identity or signing service authorise an action outside the approved business workflow?

| Evidence | Pivot |
|---|---|
| Signing or payment API audit | Request ID, signer/service identity, destination, amount, approval ID |
| Identity and developer logs | Principal, session, host, deployment/change ID |
| Payment ledger or blockchain | Transaction ID/hash, beneficiary, asset, timestamp |
| Fraud and approval records | Independent approval, expected transaction limits and reconciliation |

**Illustrative investigation:** A new service-identity session precedes an unusual batch of withdrawals. Join the signing requests to approval records and ledger entries; compare to normal batch jobs and approved changes. A valid signature proves cryptographic authorisation, not business intent. A missing approval is a lead, not by itself proof of theft.

**Decision:** Extend the developer-to-transaction and payment-operator models to include signing/delegation, payment API authentication and cross-chain fraud monitoring. High confidence in reported incidents; unknown complete initial-access chain for Binance. Do not equate TraderTraitor with all DPRK clusters.

Sources: [FBI, 31 Oct](https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack), [Chainalysis, 30 Oct](https://www.chainalysis.com/blog/binance-exploit-latest-findings-and-response/), [GTIG, 1 Sep](https://cloud.google.com/blog/topics/threat-intelligence/financially-motivated-threat-actor-breeze-comet-targets-brazil).

## 2. Application access can become identity and data compromise within minutes

**Problem.** An alert on a web server or leaked secret may be the beginning of a rapidly progressing incident, not an isolated endpoint event.

**Observed evidence.** Microsoft (5 November) describes a case where discovery of exposed application credentials progressed to Azure Key Vault exfiltration in five minutes. Its 6 November reporting identifies Storm-3358 using ARTEX alongside conventional tools against financial organisations. On 1 December Microsoft describes an ISP intrusion linked to CyberStrikeAI infrastructure and seven additional incidents with similar adaptive behaviour, including a telecommunications/payments provider. The latter involved application-origin execution and access to credential material. Microsoft could not establish common attribution or complete autonomy across the eight cases.

Microsoft's 25 September Storm-3168 investigation also documents destructive Azure operations using compromised service principals, including storage and recovery resources. A previously exposed secret was found, but its use as the entry point was not confirmed.

**Analyst question:** What did the compromised application or workload identity access next?

| Evidence | Pivot |
|---|---|
| EDR process events | Host, parent application, process ID, execution time |
| Entra service principal sign-ins | Application/client ID, service principal object ID, tenant, IP, correlation ID |
| Azure Activity and resource audit | Principal, operation, resource ID, result, timestamp |
| Key Vault and database audit | Secret or object access, caller identity, query or request ID |

**Illustrative investigation:** A web-service process launches an unexpected shell; minutes later a workload identity reads secrets and accesses a database. Establish whether the host could use that identity, compare timestamps in UTC, inspect the application and vault logs, and check scheduled administrative jobs. Correlation suggests a possible chain; it does not establish AI use, exfiltration or actor identity without additional evidence. Missing resource logs are a visibility gap, not proof of no access.

**Decision:** Prioritise application-origin execution, workload identity use, rapid cross-resource access and recovery-control changes. Revoke exposed credentials and investigate downstream usage; deletion from a repository alone is not containment. High confidence in observed behaviours; moderate confidence in AI assistance where Microsoft assesses it; no shared actor assigned to all cases. Storm-3168 is Microsoft's label for activity associated with JADEPUFFER; Storm-3358 is distinct.

Sources: [Microsoft, 25 Sep](https://www.microsoft.com/en-us/security/blog/2026/09/25/storm-3168-agentic-driven-cloud-attacks-using-compromised-service-principals/), [5 Nov](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/), [6 Nov](https://www.microsoft.com/en-us/security/blog/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/), [1 Dec](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/).

## 3. Administrative and integration platforms are themselves attack targets

**Problem.** A compromised platform can retain access to many downstream systems even after the original vulnerability is fixed.

**Observed evidence.** Microsoft (13 November) confirmed abuse of ScreenConnect MSP instances and deployment of SCKit; its RelayTrap component targets connecting technicians. Norway's NSM (20 November, updated 23 November) reported an unknown actor targeting Azure API Management tokens and stored secrets, advised rotation and noted uncertainty about exploitation extent. GreyNoise reported GT13 activity against Check Point management servers during October–November, affecting at least 22 organisations across sectors including finance; it did not establish actor motivation or identity.

**Analyst question:** Which systems trust the affected platform, and what credentials or privileged actions remain available after remediation?

- Remote support: correlate technician session ID, managed endpoint ID, installation events and management-console jobs; investigate both technician and customer endpoints.
- API gateway: inventory backend credentials and map each to issuing system and downstream API audit records. Search for unexpected use before and after rotation.
- Firewall management: compare administrative audit, policy revisions, certificate operations and approved change tickets; verify independent network and log-forwarding evidence.

**Illustrative investigation:** A support platform distributes an unapproved client to several hosts. Compare job initiator and target list with the maintenance ticket, then inspect technician sessions and downstream persistence. Legitimate remote-support software alone is not malicious. Provider remediation does not prove customer credentials were unused or revoked.

**Decision:** Extend third-party and edge-device models to cover bidirectional technician trust, gateway-held credentials and security-management integrity. High confidence in reported activity; downstream financial loss and common actor attribution are not established.

Sources: [Microsoft, 13 Nov](https://www.microsoft.com/en-us/security/blog/2026/11/13/sckit-abuses-screenconnect-deploy-remote-access-target-technician-sessions/), [NSM, updated 23 Nov](https://nsm.no/aktuelt/nsm-deler-tiltak-mot-sarbarhet-i-azure-api-management), [GreyNoise research](https://www.greynoise.io/blog).

## 4. A clean update server today does not prove yesterday's delivery was safe

**Observed evidence.** GTIG describes UNC7017 manipulating AOMEI update configuration for brief periods in May and July 2026, then restoring legitimate content. Clients polling during those windows could receive malicious payloads.

**Analyst question:** What did this endpoint actually retrieve and execute at the time?

Preserve updater logs, network timestamps, file hashes, package versions and process ancestry. Compare the downloaded artifact with the expected release and investigate subsequent persistence. A clean current vendor configuration cannot exclude past exposure. The source does not establish a named sponsor or financial-sector-specific impact.

**Decision:** Add historical delivery evidence to software supply-chain investigations. High confidence in documented tampering; attribution beyond UNC7017 unknown.

Source: [GTIG — Investigating Ephemeral Supply Chain Tampering](https://cloud.google.com/blog/topics/threat-intelligence/investigating-ephemeral-supply-chain-tampering/).

## 5. Track behaviour separately from the extortion brand

MITRE's 6 August v19.2 release added ShinyHunters (G1057), TeamPCP (G1056) and Kali365 (S9044). Its TeamPCP entry lists UNC6780 as an associated group. Okta's 23 November advisory reports that O-UNC-053 targets began appearing on the INCEPTION leak site rather than the earlier ShinyHunters site; voice phishing and account takeover continued. A brand affiliation is not proof of identical operators, and ATT&CK associations do not prove attribution in an individual case.

**Decision:** Retain source-specific labels and continue correlating identity recovery, factor changes, session use and SaaS access. Prefer phishing-resistant authentication and investigate account recovery separately. High confidence in published tracking changes; operator equivalence remains uncertain.

Sources: [MITRE v19.2](https://attack.mitre.org/resources/updates/updates-august-2026/), [TeamPCP](https://attack.mitre.org/groups/G1056/), [Okta, 23 Nov](https://www.okta.com/en-se/blog/threat-intelligence/former-shinyhunters-cluster-moves-to-new-inception-site/).

## Validation and limits

All investigation examples above are hypothetical, not collected lab evidence. Validate field availability and join keys in the selected SIEM, generate authorised synthetic events, test normal administrative activity as a negative control, and document alert latency and missing logs. The existing Windows identity lab remains pending. This consolidation deliberately excludes earlier chat claims that have not been reverified; it is not a complete August–December incident inventory. No numerical actor scores were recomputed.

**Mental model:** Identify the trusted capability, observe its use, pivot to the affected business service, and distinguish technical access from authorised business intent.
