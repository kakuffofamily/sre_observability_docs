# Observability Strategy
Apertusdatum Ltd uses a dual approach:

## Inside-Out
Monitor internal health: API latency, errors, container restarts  
Tools: CloudWatch, X-Ray, Container Insights

## Outside-In
Monitor user experience: page load, JS errors, transaction success  
Tools: CloudWatch RUM, Synthetics, Evidently

## Architecture
Telemetry → AWS Distro for OpenTelemetry → AMP/X-Ray → Amazon Managed Grafana