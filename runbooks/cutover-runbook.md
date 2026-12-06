# Production Cutover Runbook (Brownfield & Greenfield)

1. **Pre-Cutover:** Freeze non-prod/prod changes, verify replication health, and validate Azure Backup & ASR.
2. **Cutover Window:** Switch DNS / Azure Front Door / Traffic Manager to target Azure App Gateway + WAF.
3. **Post-Cutover Validation:** Verify health probes, Log Analytics, Application Insights, and Prometheus/Grafana metrics.
