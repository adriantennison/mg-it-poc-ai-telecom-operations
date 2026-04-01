# AI Telecom Operations Intelligence Platform

**MG IT Solutions — Serverless AWS POC**

> **Target Market:** UK telecom operators, MVNOs, ISPs  
> **Market Size:** UK telecom cloud market £7.5bn by 2033 (19.6% CAGR)  
> **Cost:** ~£55–180/month vs £190k–430k/year traditional NOC + OSS/BSS team

## Lambda Functions (8 total, ARM64)
| Function | Memory | Purpose |
|----------|--------|---------|
| network-ingestor | 1GB | SNMP/API ingestion, normalisation |
| fault-classifier | 4GB | AI triage using Claude Haiku + rule engine |
| anomaly-detector | 8GB | Statistical + AI anomaly detection across network KPIs |
| billing-analytics | 16GB | CDR analysis, revenue assurance, roaming fraud detection |
| churn-predictor | 16GB | ML churn scoring, Bedrock narrative generation |
| capacity-forecaster | 16GB | 12-week demand forecasting, CapEx modelling |
| compliance-checker | 4GB | Ofcom/PECR checklist automation |
| report-generator | 8GB | HTML executive reports, dashboard API |

## Key Capabilities
1. **Network Anomaly Detection** — SNMP trap ingestion, Z-score/IQR, AI root cause, 60% MTTR reduction target
2. **CDR Analytics & Revenue Assurance** — Revenue leakage detection, roaming fraud, ARPU analysis
3. **Customer Churn Prediction** — 90-day churn risk scoring, proactive retention campaign triggers
4. **Capacity Forecasting** — 12-week rolling demand, CapEx planning, peak traffic analysis
5. **Regulatory Compliance** — Ofcom General Conditions, PECR 2003, OTS SLA monitoring, Consumer Duty

## UK Regulatory Coverage
Ofcom General Conditions (C1-C9), PECR 2003, One-Touch Switching, Consumer Duty, GDPR

## Deployment
```bash
npm install
sam build
sam deploy --guided --stack-name ai-telecom-ops --region eu-west-2
```

---
*Built by MG IT Solutions — AI & Cloud Services, Northampton, UK*
