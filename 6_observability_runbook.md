# Observability Runbook

## High Latency
1. Check X-Ray traces
2. Review RDS wait events
3. Check container CPU/memory

## RUM JS Errors
1. Correlate with Evidently feature flags
2. Roll back if needed
3. Engage frontend team

## Auto-Remediation
Lambda restarts stuck Fargate tasks via EventBridge.