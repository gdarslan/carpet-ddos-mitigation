# Carpet-Bombing DDoS Mitigation

### Layered network defense and traffic monitoring for game-server hosting

**Görkem Deniz Arslan** · Fontys University of Applied Sciences · Cybersecurity team project (2025)

`pfSense` · `Linux` · `FastNetMon` · `InfluxDB` · `Grafana` · `Suricata` · `NIST CSF`

## Project overview

Our team investigated how a game-hosting provider could detect and reduce the impact of a carpet-bombing distributed denial-of-service (DDoS) attack without unnecessarily disrupting legitimate players. The fictional client, GameHost Pro, experienced intermittent latency, packet loss and connection failures across its simulated hosting network.

Unlike a conventional single-target flood, this case distributed abnormal traffic across many destination addresses. A monitoring system that evaluates each host independently may therefore miss a harmful aggregate load. We researched this problem, built a controlled virtual proof of concept, evaluated defensive controls and delivered recommendations.

> **My focus:** implementing aggregate rate limiting and protocol filtering, configuring the FastNetMon monitoring stack with InfluxDB and Grafana, and translating customer requirements into risk and asset-management documentation.

## Logical defense architecture

```mermaid
flowchart LR
    T["Incoming traffic"] --> E["pfSense edge: traffic policy and aggregate limiter"]
    E --> H["Linux hosts: service filtering and rate controls"]
    H --> G["Game services"]
    E -. Traffic measurements .-> F["FastNetMon"]
    F --> I["InfluxDB"]
    I --> D["Grafana dashboards"]
    D --> O["Operator review and response"]
```

This diagram summarizes my implementation workstream. The broader team also evaluated Suricata intrusion detection/prevention, Prometheus monitoring and allowlisting. It is a logical representation, not an exported production network configuration.

## My individual contribution

| Area | Work I performed |
| --- | --- |
| Edge defense | Configured pfSense WAN aggregate bandwidth limiting and reviewed available capacity |
| Host defense | Configured Linux Layer 4 filtering and rate controls for intended services |
| Traffic monitoring | Installed and configured FastNetMon on Ubuntu; verified incoming, outgoing and internal metrics |
| Data pipeline | Integrated InfluxDB for time-series storage and Grafana for visualization |
| Requirements | Prepared stakeholder interview questions and user stories for players, administrators and engineers |
| Risk and governance | Contributed to risk analysis and mapped hardware/software inventory to NIST CSF asset-management categories |
| Communication | Presented monitoring design, implementation progress and mitigation decisions during sprint deliveries |

## Results and evidence

| Validation area | Reported outcome |
| --- | --- |
| Monitoring service | FastNetMon client active; traffic counters visible |
| Metrics pipeline | Grafana displayed incoming/outgoing bandwidth and packet-rate metrics |
| Service connectivity | Test HTTP endpoint returned a redirect response, confirming reachability |
| Rate limiting | Edge and host limits configured; the group report describes normal and abnormal traffic scenarios |
| Automatic blackholing | **Not enabled** in the final setup; retained as a possible escalation option |
| Performance evaluation | No complete comparative latency, packet-loss or false-positive dataset available in the reports |

The team report describes qualitative mitigation and detection benefits, but presents expected behavior for several tests rather than a complete measured benchmark. The monitoring dashboard demonstrated data visibility; it did not by itself establish attack classification accuracy or guaranteed service availability.

## Defense strategy

| Control | Purpose | Main trade-off |
| --- | --- | --- |
| Aggregate rate limiting | Bound incoming traffic across the monitored scope | Excess traffic may include legitimate users; local shaping cannot restore an already saturated upstream link |
| Host protocol filtering | Reduce unnecessary service exposure | Requires accurate knowledge of permitted service traffic |
| FastNetMon and Grafana | Identify traffic anomalies and provide operational visibility | Requires representative baselines and operator investigation |
| Suricata (team workstream) | Detect suspicious patterns and evaluate inline prevention | Rules need tuning to avoid false positives |
| Allowlisting (team research) | Limit access to known clients where appropriate | Less suitable for open public game services |
| Upstream mitigation (recommendation) | Reduce traffic before it reaches a constrained link | Requires provider coordination and careful response policy |

## Technical documentation

| Document | Contents |
| --- | --- |
| [Architecture and implementation](docs/architecture-and-implementation.md) | Individual defensive configuration, monitoring pipeline and integration |
| [Validation and limitations](docs/validation-and-limitations.md) | Observations, evidence quality, troubleshooting and future test design |
| [Risk and requirements](docs/risk-and-requirements.md) | Stakeholder needs, asset management and risk controls |
| [Team research and contribution scope](docs/team-research.md) | Group research methodology and comparison of mitigation approaches |

## Key learning outcomes

I gained hands-on experience connecting network policy, traffic analysis, time-series data storage and visualization. The project also reinforced that DDoS mitigation is not a single-tool problem: capacity, detection, traffic controls, response coordination and the user experience all matter. My main improvement for future projects is to begin technical experiments earlier and collect comparable measurements throughout implementation.

## Scope and attribution

This is my personal portfolio summary of a five-person academic team project in 2025, based on the group secure-solution report and my individual portfolio. GameHost Pro was a simulated client. Team findings are explicitly distinguished from my own contributions. This repository contains defensive documentation rather than runnable attack tooling. Original shared reports, credentials, internal addresses, identifying screenshots and attack-generation procedures are not published. No real customer deployment or production-grade mitigation is claimed.
