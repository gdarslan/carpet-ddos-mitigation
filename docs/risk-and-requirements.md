# Risk analysis and requirements

## Stakeholder requirements

I prepared structured technical and non-technical interview questions and participated in client meetings for the simulated hosting case. The topics included service availability, existing infrastructure, budget, allowable testing disruptions, privacy and communication expectations.

| Stakeholder | Need | Resulting design consideration |
| --- | --- | --- |
| Players | Stable connections and acceptable latency | Preserve legitimate gaming traffic and monitor service health |
| Administrators | Visibility into interruptions and abnormal traffic | Dashboard and alert review capability |
| Network engineers | Capacity-aware controls and response options | Traffic shaping, detection and escalation policy |
| Management | Clear risks and justified decisions | Document alternatives, limitations and stakeholder impact |

I translated these needs into user stories and maintained sprint backlog items. This helped connect technical choices to the intended user experience.

## Qualitative risk assessment

| Risk | Likelihood | Impact | Mitigation and response considerations |
| --- | --- | --- | --- |
| Insufficient capacity | High | High | Baseline monitoring, capacity planning and provider escalation |
| False positives affecting legitimate players | Medium | High | Staged enforcement, tuning, rollback and user communication |
| Misconfigured protective controls | Medium | High | Review changes, preserve known-good configuration and restore when needed |
| Firewall or server resource exhaustion | Medium | High | Monitor resources and review traffic policy and capacity |
| Slow detection | Medium | Medium | Review alerts and define response responsibilities |
| Inadequate testing | High | High | Controlled validation before deployment |
| Loss of evidence | Low | Medium | Centralized logging, backups and documentation |
| Unclear testing permission | Medium | High | Establish authorized scope and testing constraints |

The ratings are qualitative project assessments, not statistical probabilities or independently verified enterprise risks.

## NIST CSF asset management

My individual contribution included hardware and software inventory classification. The project documentation used the original NIST CSF asset-management identifiers ID.AM-1 and ID.AM-2. This records the project's historical mapping rather than certifying compliance with a framework.

| Inventory category | Examples from the project | Why it matters |
| --- | --- | --- |
| Systems and network assets | Firewall, Linux monitoring and service hosts, virtual network | Identify dependencies, capacity and ownership |
| Applications and platforms | pfSense, FastNetMon, InfluxDB, Grafana, operating systems | Understand software dependencies and configuration responsibility |
| Monitoring dependencies | Collection, storage and dashboard services | Identify failures that could reduce visibility |

Asset visibility supports risk assessment and incident recovery. A complete operational program would also establish asset ownership, lifecycle, software versions, access policy and change history.

## Professional collaboration

I presented user stories, monitoring architecture, upcoming plans and implemented mitigations across sprint deliveries. The work helped me connect client needs with technical decisions and explain security limitations to a non-specialist audience. My retrospective improvement was to start practical experimentation earlier rather than spending too long on planning before testing.
