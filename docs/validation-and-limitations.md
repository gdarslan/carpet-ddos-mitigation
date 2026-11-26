# Validation and limitations

## Evidence and observed results

The individual portfolio documents the monitoring system, integration and endpoint connectivity. The final group report describes the intended normal, rate-limit and detection scenarios and summarizes the team's qualitative findings.

| Check | Recorded evidence | Interpretation |
| --- | --- | --- |
| FastNetMon service | Active client with traffic counters | Monitoring application operating |
| InfluxDB integration | Database connection and configured metric integration | Storage connection available |
| Grafana dashboard | Incoming and outgoing traffic graphs, including a small observed traffic peak | Metrics reached the visualization layer; not an efficacy benchmark |
| Test service | HTTP redirect response during a connectivity check | Endpoint reachable; not a full game-client performance test |
| Edge and host filtering | Documented configuration and qualitative group findings | Defensive controls configured; no measured reduction in attack impact established |
| Automatic response | Blackholing reported as disabled | No demonstrated automatic blackhole workflow |

Some group-test descriptions are explicitly marked expected behavior. They should not be interpreted as quantitative measured outcomes. The individual portfolio describes a global limiter, whereas the shared report uses broader per-source and flow language; this portfolio preserves my documented aggregate configuration and does not claim that the two were identical.

## Troubleshooting

A Grafana public-dashboard lookup returned an error during configuration. I documented the problem, which suggested an issue with the dashboard identifier or public-access configuration. It did not establish a failure of the underlying metrics integration and the source does not record a definitive fix for the public access issue.

The service connectivity check and the displayed metrics supported different conclusions: the former established that an endpoint responded, while the latter established traffic visibility. Neither alone proved that legitimate gameplay remained within a latency target under stress.

## Proposed future verification

These are follow-up tests, not completed measurements.

| Test objective | Evidence to collect |
| --- | --- |
| Establish legitimate baseline | Response time, latency, loss, traffic and resource usage |
| Assess defensive controls | Comparable service-health measurements under authorized laboratory workloads with and without controls |
| Check classification | Label known benign and abnormal lab events; calculate false-positive and false-negative rates |
| Evaluate response safety | Verify approval, rollback, scope and restoration of legitimate access |
| Review capacity limits | Measure upstream and local resource constraints separately |

The project was academic and completed in a controlled lab. No public traffic generation, attack scripts, exact network details or private monitoring logs are provided.
