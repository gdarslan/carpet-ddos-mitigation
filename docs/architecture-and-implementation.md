# Architecture and implementation

## Design objective

The simulated game-hosting environment required low latency and stable connectivity under distributed traffic stress. A single-address view of traffic was insufficient for the stated problem. My responsibility was to provide a complementary rate-control and traffic-monitoring workstream within the team's layered design.

## Edge and host controls

I configured a global pfSense WAN limiter using the aggregate bandwidth scope rather than independent per-source allocation. The intent was to manage total incoming load and leave capacity for ordinary application use. The individual portfolio records link-capacity measurements and a selected limiter value, but not a complete independent sizing validation for both directions. Exact live values and configuration identifiers are omitted from the public edition.

On Linux hosts, I configured Layer 4 rate controls and protocol filtering intended to allow the required game-service traffic while restricting unrelated traffic. The source refers to Linux packet-filtering tools (iptables/nftables). These controls complemented the edge policy rather than replacing it.

| Decision | Reason | Operational consideration |
| --- | --- | --- |
| Aggregate rather than only per-source shaping | Traffic spread across sources or destinations can produce harmful cumulative load | Aggregate limits may also queue or drop legitimate traffic |
| Service-specific filtering | Reduce exposure to unnecessary protocols and ports | Validate legitimate service dependencies before enforcement |
| Edge and host defense | Protect both network and server resources | Local controls cannot prevent congestion on a saturated upstream link |
| Reserve capacity | Avoid allocating the full nominal link rate to one traffic class | Calibrate against real workload and directional capacity |

## Monitoring stack

```mermaid
flowchart TD
    C["Traffic counters and flow observations"] --> F["FastNetMon on Ubuntu"]
    F --> I["InfluxDB time-series storage"]
    I --> G["Grafana visualization"]
    F --> L["Detection logs"]
    G --> A["Analyst review"]
    L --> A
    A --> R["Manual escalation if warranted"]
```

I installed and configured FastNetMon Community Edition on a dedicated Ubuntu server. The documented client interface displayed incoming, outgoing and internal traffic counters. I enabled the InfluxDB integration to store the metrics and configured Grafana to visualize bandwidth and packet rates. The original portfolio includes screenshots of the client, database connection, configuration and dashboard.

| Metric | Purpose |
| --- | --- |
| Bandwidth (bits per second) | See overall link utilization and changes in load |
| Packets per second | Observe packet-processing pressure that bandwidth alone may not reveal |
| Flow observations | Review changes in traffic behavior |
| Incoming/outgoing/internal traffic | Compare traffic direction and scope |

The dashboard is an operational visibility layer, not a substitute for accurate classification. A spike may be a legitimate workload change, a configuration issue or suspicious activity. Context from service health and detection logs is needed to interpret it.

## Response boundary

FastNetMon blackholing was available as a potential response option, but automatic blackholing was not enabled in the final proof of concept. This avoided unintended interruption while the detection policy remained unvalidated. The reports do not demonstrate an automated upstream scrubbing or BGP response pipeline.

A production design should use approved escalation policies, staged changes, rollback procedures and provider coordination. Rate controls and host filtering are useful layers, but they cannot guarantee availability when upstream capacity is exhausted.

## Relationship to team architecture

Other team workstreams examined Suricata detection and inline prevention, general monitoring with Prometheus/Grafana, and allowlisting for suitable services. The tools address different layers of the problem. This document focuses on my own rate-control and FastNetMon/InfluxDB/Grafana work.
