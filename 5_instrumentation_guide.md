# Instrumentation Guide

## AWS Distro for OpenTelemetry (ADOT)
- **EKS**: Use ADOT Operator
- **Lambda**: Add ADOT layer, set `AWS_LAMBDA_EXEC_WRAPPER`
- **EC2/On-Prem**: Run ADOT Collector

## Telemetry
- Metrics: RED (Rate, Errors, Duration)
- Logs: Structured JSON with trace_id
- Traces: Auto-instrumentation (Java/Python/Node.js)