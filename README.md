# Site Reliability Engineering & Full-Stack Observability Strategy  
**For CrownAgent Bank**  
*Prepared: 2025-04-23*  
*Based on AWS COP310-R1: Full-Stack Observability and Application Monitoring with AWS (San Francisco, April 2022)*

---

## 1. Introduction & Executive Summary

CrownAgent Bank delivers mission-critical financial services where **reliability, security, and user experience directly impact customer trust and regulatory compliance**. To achieve operational excellence, this strategy establishes a **full-stack observability framework** grounded in **Site Reliability Engineering (SRE)** principles.

Drawing from AWS Cloud Ops best practices (COP310-R1), we adopt a dual-lens approach:
- **Inside-out**: Monitor internal system health (APIs, databases, containers)  
- **Outside-in**: Monitor end-user digital experience (page load, transactions, errors)

This ensures observability reflects **business outcomes**, not just technical metrics.

> **Why Full-Stack?**  
> A failed fund transfer may stem from a slow database (inside-out) *or* a broken frontend button (outside-in). Only full-stack visibility connects these layers to reduce **Mean Time to Resolution (MTTR)**.

---

## 2. Observability Model: Inside-Out + Outside-In

### 2.1 Inside-Out (System Performance)
Focus: Internal reliability of infrastructure and applications  
**Key Signals**:
- API latency and error rates  
- Container restarts (EKS, Fargate)  
- Lambda cold starts  
- RDS slow queries, CPU wait  
- EC2 disk I/O saturation  

**AWS Tools**:  
CloudWatch Metrics, X-Ray, Container Insights, Lambda Insights, Contributor Insights

### 2.2 Outside-In (User Experience)
Focus: Digital experience of real and synthetic users  
**Key Signals**:
- Web page load time (< 2s target)  
- JavaScript/HTML errors  
- Failed transaction rate  
- Feature adoption (via A/B testing)  

**AWS Tools**:  
CloudWatch RUM (Real User Monitoring), CloudWatch Synthetics, CloudWatch Evidently

### 2.3 Unified Architecture
All telemetry flows through:
- **Instrumentation**: AWS Distro for OpenTelemetry (ADOT)  
- **Storage**:  
  - Metrics → Amazon Managed Service for Prometheus (AMP)  
  - Traces → AWS X-Ray  
  - Logs → CloudWatch Logs + Amazon OpenSearch Service  
- **Visualization**: Amazon Managed Grafana (with native AWS data sources)

This supports **hybrid environments** (on-premises via ADOT Collector over Direct Connect).

---

## 3. SRE Framework

### 3.1 Core Principles
- **SLOs drive decisions**: Balance feature velocity vs. reliability using error budgets  
- **Eliminate toil**: Automate repetitive tasks (target: < 50% engineer time on manual work)  
- **Blameless culture**: Postmortems focus on systemic fixes, not individuals  
- **Automation-first**: Self-healing via Lambda, EventBridge, Systems Manager

### 3.2 Example SLOs for Banking Services

| Service | SLI | SLO Target | Error Budget |
|--------|-----|------------|--------------|
| Fund Transfer API | % successful POST /transfer (HTTP 2xx) | 99.95% monthly | 21.6 minutes downtime |
| Mobile Login | p95 latency < 1.2s | 99% of requests | 43.2 minutes slow logins |
| Account Dashboard | Page load < 2s (RUM) | 95% of sessions | 36 hours degraded UX |

> SLOs are derived from **business outcomes** (e.g., “failed purchases” → fund transfer success rate).

---

## 4. Implementation Guide

### 4.1 Instrumentation
- **EKS**: Deploy ADOT Operator (Helm chart)  
- **Lambda**: Use ADOT Lambda Layer + `AWS_LAMBDA_EXEC_WRAPPER`  
- **EC2/On-Prem**: Run ADOT Collector as systemd service  
- **Web Apps**: Embed CloudWatch RUM script in `<head>`

### 4.2 Telemetry Standards
- **Metrics**: RED method (Rate, Errors, Duration) for services; USE (Utilization, Saturation, Errors) for infra  
- **Logs**: Structured JSON with `service.name`, `trace.id`  
- **Traces**: Auto-instrumentation (OpenTelemetry SDKs for Java/Python/Node.js)

### 4.3 Alerting
- **Avoid threshold alerts**; use **SLO burn-rate alerts** (e.g., “error budget consumed 10x faster than expected”)  
- Route to PagerDuty/Slack via CloudWatch Alarms + SNS

---

## 5. Operational Runbook

### High Latency (API)
1. Check X-Ray service map for bottlenecks  
2. Drill into RDS Enhanced Monitoring for wait events  
3. Review Container Insights for CPU throttling  

### RUM JS Error Spike
1. Correlate with Evidently feature flag rollout  
2. Roll back last deployment if causal  
3. Engage frontend team with RUM session replay  

### Auto-Remediation
- Lambda function restarts stuck Fargate tasks  
- EventBridge rule triggers on `ECS TaskStateChange = STOPPED`

---

## 6. Compliance & Security

- **Region**: All telemetry stored in `eu-west-2` (London)  
- **Encryption**: KMS for data at rest; TLS 1.3 in transit  
- **Access**: IAM roles with least privilege (e.g., `grafana-reader`)  
- **Audit**: CloudTrail logs + OpenSearch for access tracking  
- **Retention**: Logs (365 days), Metrics (180 days), Traces (30 days)  
- **Regulations**: Aligned with GDPR, SOX, PCI-DSS

---

## 7. Training & Enablement

- **Mandatory**: [AWS One Observability Workshop](https://catalog.workshops.aws/observability)  
- **Internal**: SLO design session (2 hours)  
- **Sandbox**: AWS account `ca-sandbox-observability` preloaded with ADOT, AMP, Grafana  
- **Office Hours**: Tues/Thurs 10–11 AM GMT with SRE Champions

---

## 8. Glossary

- **SLO**: Service Level Objective  
- **SLI**: Service Level Indicator  
- **RED**: Rate, Errors, Duration (microservices)  
- **USE**: Utilization, Saturation, Errors (infrastructure)  
- **ADOT**: AWS Distro for OpenTelemetry  
- **AMP**: Amazon Managed Service for Prometheus  
- **RUM**: CloudWatch Real User Monitoring  
- **MTTR**: Mean Time To Recover

---

## 9. Change Log

| Version | Date | Author | Changes |
|--------|------|--------|--------|
| 1.0 | 2025-04-23 | SRE Team | Initial release |

---

## 10. Next Steps

1. Engage AWS Financial Services team for architecture review  
2. Deploy ADOT in sandbox using AWS CDK templates  
3. Define SLOs for top 3 customer-facing services  
4. Enroll engineers in AWS One Observability Workshop  

> **Business Impact**: Based on AWS Cloud Ops research, this strategy can deliver:  
> - **57% decrease in downtime**  
> - **51% lower 5-year operational cost**  
> - **62% more efficient IT staff**

---

This document is a living artifact. Store in Confluence/GitHub and review quarterly.

**Prepared for**: CrownAgent Bank  
**Aligned with**: AWS COP310-R1 (Full-Stack Observability, April 2022)
