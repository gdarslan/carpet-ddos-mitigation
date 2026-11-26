# Team research and contribution scope

## Shared research question

How can a simulated game-hosting provider detect and defend against distributed traffic disruption while preserving legitimate service access?

The five-person team investigated the fictional client's infrastructure, vulnerability to aggregate traffic pressure, controlled simulations, traffic differentiation and alternative defensive approaches. The research methods included stakeholder discussions, literature review, root-cause analysis, workshops and lab experiments.

## Comparison of approaches

| Approach | Contribution to defense | Limitation |
| --- | --- | --- |
| General monitoring (Grafana/Prometheus) | Infrastructure and service visibility | Metrics alone do not establish malicious intent |
| Suricata IDS/IPS | Detect suspicious traffic patterns and investigate preventive filtering | Rule accuracy and false-positive risk require validation |
| Allowlisting | Restrict access where a known user population is practical | Can exclude legitimate public-game users |
| Edge and host rate limiting | Manage load reaching protected services | Does not eliminate upstream saturation or distinguish every benign flow |
| FastNetMon | Traffic-volume monitoring and anomaly visibility | Detection depends on baselines and response policy |
| Upstream mitigation | Potential escalation if local capacity is exceeded | Provider integration and safe activation required |

## Attribution

The original secure-solution report is a shared group deliverable. Its research and conclusions belong to the team. My individual portfolio records responsibility for stakeholder questions, user stories, mitigation-method research, asset inventory and risk analysis, pfSense and Linux rate-control work, FastNetMon/InfluxDB/Grafana integration and sprint presentations. Other team members contributed to the broader environment and research, including Suricata and other mitigation workstreams; I do not claim sole authorship of those components.

## Source scope

This public portfolio synthesizes three supplied academic documents:

- Secure Solution Report - Carpet-bombing DDoS attack at GameHost Pro (group report, 2025; sections 2.1-2.5 and conclusion).
- Individual DDoS Mitigation Project Portfolio Summary (expanded version, including technical implementation).
- Earlier individual DDoS portfolio summary (requirements, risk analysis and professional collaboration).

The original reports are not reproduced publicly. Unrelated physical security exercises, third-party identifiers, exact network configuration, credentials, raw captures and operational attack-generation procedures are excluded. No production deployment, independently measured mitigation effectiveness or automatic blackholing is claimed.
