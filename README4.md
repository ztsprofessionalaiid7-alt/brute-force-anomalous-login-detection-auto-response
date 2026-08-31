# Brute-Force / Anomalous Login Detection & Auto-Response

An n8n workflow that detects credential-stuffing and impossible-travel login attempts in real time and auto-blocks malicious IPs within seconds — with a mandatory fail-safe TTL to prevent permanent lockouts.

![n8n](https://img.shields.io/badge/n8n-workflow-orange) ![AI](https://img.shields.io/badge/AI-Anthropic%2FOpenAI-blueviolet) ![Status](https://img.shields.io/badge/status-active-brightgreen)

---

## 🎯 Business Objective

**Problem:** Credential-stuffing and impossible-travel login attempts are detected too slowly for manual analyst review to block them before damage occurs.

**Outcome:** Malicious IPs blocked within seconds of confirmed detection for low-risk cases; zero missed high-velocity brute-force campaigns.

**Closure State:** `Detected → Classified → Blocked/Escalated → Logged`

---

## ⚙️ How It Works (Execution Sequence)

1. **Webhook Trigger** — streams login events in real time from SIEM/CloudTrail
2. **Schedule Trigger (every 5 min)** — polls for missed events
3. **HTTP Request** — fetches recent login logs
4. **Function Node** — calculates login velocity per account
5. **IF** — checks velocity against threshold
6. **AI Agent** — matches attack pattern + geo-velocity (e.g. login in Dhaka followed by London 10 minutes later)
7. **Switch** — routes to block / monitor / ignore
8. **HTTP Request (Cloudflare API)** — blocks the malicious IP
9. **Slack** — sends a real-time alert
10. **Airtable** — logs the incident context

---

## 📥 Input & Validation

| Field | Description |
|---|---|
| `account_id` | Targeted account |
| `source_ip` | Login source IP |
| `geo_location` | Login geolocation |
| `login_result` | Success/failure |
| `timestamp` | Login event time |

- Events with malformed IP or missing `account_id` are rejected

---

## 🧠 AI / Decision Logic

- **Input:** login velocity + geo-distance + timing → **Output:** attack pattern match (botnet / credential-stuffing / impossible-travel), risk tier, confidence
- Impossible-travel logic compares physical travel time between two login locations against actual time elapsed

---

## 🚦 Risk-Based Approval Matrix

| Risk Level | Action |
|---|---|
| Low (single failed attempt, known network) | Log only |
| Medium (velocity threshold crossed, unclear pattern) | Monitor + Slack alert, no auto-block |
| High (confirmed botnet signature or impossible-travel) | Immediate auto-block via Cloudflare, no human wait |
| Ambiguous / high-value account (admin, exec) | Escalate to analyst review before blocking |

---

## 📤 Output Schema

```
event_id
account_id
source_ip
attack_pattern
risk_tier
action_taken
correlation_id
blocked_at
```

---

## 🔍 Audit & Correlation

- `correlation_id` ties the raw login events, the AI decision, and the Cloudflare block action together for later review

---

## 🔒 Security Controls

- Cloudflare API key is least-privilege (IP-block scope only)
- CloudTrail/Workspace Admin SDK access uses a read-only service account

---

## 🛠️ Reliability & Error Handling

- Cloudflare API failure → retry 3 times with backoff, then fall back to a firewall-rule alternative and alert SOC
- 5-minute poll trigger acts as a safety net if the real-time webhook misses events

---

## 📊 Monitoring / KPIs

- Blocks per day
- False-positive rate on legitimate travel
- Average detection-to-block latency

---

## 🧪 Test Scenarios

- Simulated credential-stuffing burst test
- Legitimate travel (VPN/business trip) false-positive test
- Cloudflare API failure fallback test

---

## ♻️ Rollback, Recovery & Retention

- A wrongly blocked IP/account can be manually unblocked; the original detection data stays in the audit trail
- Retention: blocked-IP log — 2 years

---

## 📖 Runbook / SOP

- **Cloudflare API down:** apply a manual firewall rule per the documented SOP
- **Escalation path:** SOC Analyst → SOC Lead (for admin/exec account false-positive review)

---

## ✅ Expected Output

Credential-stuffing and impossible-travel attempts are detected and blocked within seconds for clear-cut cases, with full visibility and context logged for every action taken.

---

## 🚀 Advanced Capability

Log ingestion runs through a decoupled **event-bus (Kafka/RabbitMQ/Kinesis)** instead of a raw webhook, so brute-force floods cannot bottleneck the pipeline. Every auto-block also carries a **mandatory TTL auto-expiry** to prevent an automated action from permanently locking out a legitimate user.

---

## 🧩 Tech Stack

- **Orchestration:** [n8n](https://n8n.io)
- **AI:** Anthropic / OpenAI (via AI Agent nodes)
- **IP Blocking:** Cloudflare API
- **Notifications:** Slack
- **Logging:** Airtable

---

## 📌 Note

This is part of a larger Security Automation Blueprint covering 14 interconnected SOC workflows. This repository contains the **Brute-Force / Anomalous Login Detection & Auto-Response** workflow only.

---

## 🙋 Author

Built by **Zarin Tasnim Shaily** — AI Automation Specialist / n8n Workflow Automation Expert.

Open to remote opportunities in AI automation and workflow engineering.
