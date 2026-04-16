# AI in Microsoft Defender XDR Portal

A reference guide mapping every AI capability in the Microsoft Defender XDR unified portal — how it works, what type of AI is involved, and where to find the authoritative documentation.

All content sourced exclusively from **public Microsoft Learn documentation**. No Microsoft Confidential material.

---

## Quick Reference

| # | Capability | AI Type | Copilot Required? |
|---|-----------|---------|-------------------|
| 1 | [Attack Disruption](#1-automatic-attack-disruption) | ML (ensemble models) | No |
| 2 | [Automated Investigation (AIR)](#2-automated-investigation-and-response-air) | Automation/logic | No |
| 3 | [Incident Correlation](#3-incident-correlation) | Proprietary logic | No |
| 4 | [Incident Summaries](#4-incident-summaries) | LLM (Copilot) | Yes |
| 5 | [Guided Response](#5-guided-response) | AI/ML + LLM | Yes |
| 6 | [NL→KQL](#6-natural-language-to-kql) | LLM (Copilot) | Yes |
| 7 | [Threat Hunting Agent](#7-threat-hunting-agent) | Agent (LLM-backed) | Yes |
| 8 | [Dynamic Threat Detection Agent](#8-dynamic-threat-detection-agent) | Agent (AI backend) | Yes |
| 9 | [Phishing Triage Agent](#9-phishing-triage-agent) | Agent (LLM) | Yes |
| 10 | [Threat Intel Briefing Agent](#10-threat-intelligence-briefing-agent) | Agent (generative AI) | Yes |
| 11 | [Incident Reports](#11-incident-reports) | LLM (Copilot) | Yes |

> **Key distinction:** Items 1-3 are **baked-in AI/ML** (included with Defender XDR licensing). Items 4-11 require a **Security Copilot** license (embedded or standalone).

---

## Detailed Breakdown

### 1. Automatic Attack Disruption

**How AI is involved:**
Correlates millions of signals using an **ensemble of purpose-built models**: graph models, boosted decision trees, neural networks, and dedicated small language models (SLMs). Combines ML outputs with cross-workload correlation and expert-led incident classification to automatically contain compromised entities (users, devices, sessions) without manual intervention.

**AI Type:** ML (ensemble — graph models, boosted decision trees, neural networks, SLMs)

**What it does:**
- Evaluates full attack context (not single IoCs)
- Auto-disables compromised user accounts
- Auto-isolates compromised devices
- Operates at incident level, not alert level

**Source:** [Automatic attack disruption in Microsoft Defender XDR](https://learn.microsoft.com/en-us/defender-xdr/automatic-attack-disruption)

**Configuration:** [Configure automatic attack disruption](https://learn.microsoft.com/en-us/defender-xdr/configure-attack-disruption)

---

### 2. Automated Investigation and Response (AIR)

**How AI is involved:**
Acts as a **"virtual analyst"** that mimics ideal investigation steps. Determines whether a threat requires action, returns verdicts (malicious/suspicious/clean), and correlates signals across Defender services to select remediation actions automatically.

**AI Type:** Automation/logic-based (mimics analyst workflow; no explicit ML/LLM named in documentation)

**What it does:**
- Triages alerts automatically
- Performs self-healing remediation
- Returns investigation verdicts
- Actions visible in Action Center for approval

**Source:** [Automated investigation and response in Microsoft Defender XDR](https://learn.microsoft.com/en-us/defender-xdr/m365d-autoir)

**Action Center:** [View and approve remediation tasks](https://learn.microsoft.com/en-us/defender-xdr/m365d-action-center)

---

### 3. Incident Correlation

**How AI is involved:**
Uses **proprietary internal correlation logic** with "deep knowledge of the data and the attack behavior" to aggregate alerts into incidents. Recognizes common elements across identity, endpoint, email, and cloud app signals to stitch together multi-stage attacks.

**AI Type:** Rule/logic-based (proprietary correlation engine; not explicitly described as ML)

**What it does:**
- Merges related alerts into unified incidents
- Correlates across identity, endpoint, email, and cloud apps
- Recognizes multi-stage attack patterns
- Centrally controlled by Defender XDR (even when alerts originate in Sentinel)

**Source:** [Alert correlation and incident merging](https://learn.microsoft.com/en-us/defender-xdr/alerts-incidents-correlation)

---

### 4. Incident Summaries

**How AI is involved:**
Security Copilot's **LLM-powered data processing and contextualization** auto-generates natural language summaries of incidents covering up to 100 alerts. Explains what happened, identifies impacted entities, describes attack flow, and suggests follow-up prompts.

**AI Type:** LLM (Security Copilot)

**What it does:**
- Generates natural language incident explanations
- Covers attack timeline, scope, and impacted entities
- Suggests follow-up investigation prompts
- Created automatically when analyst opens an incident

**Source:** [Summarize incidents with Microsoft Copilot in Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/security-copilot-m365d-incident-summary)

---

### 5. Guided Response

**How AI is involved:**
Copilot **"uses AI and machine learning to contextualize an incident and learn from previous investigations to generate appropriate response actions."** Organizations can upload custom guidebooks/SOPs, and Copilot prioritizes org-specific playbooks over default recommendations.

**AI Type:** AI/ML + LLM (learns from prior investigations + accepts custom SOPs)

**What it does:**
- Recommends response actions tailored to incident context
- Learns from historical investigation patterns
- Supports custom SOP/guidebook upload
- Prioritizes org-specific playbooks over defaults

**Source:** [Customize Copilot guided response](https://learn.microsoft.com/en-us/defender-xdr/security-upload-guide)

---

### 6. Natural Language to KQL

**How AI is involved:**
User asks a question in natural language; Copilot's LLM **generates a KQL query** matching the request using the advanced hunting schema and shows "the logic behind the query" so analysts can learn and validate.

**AI Type:** LLM (Security Copilot — natural language understanding → query generation)

**What it does:**
- Translates plain English questions into executable KQL
- Uses awareness of the advanced hunting schema
- Explains query logic for analyst learning
- Supports iterative refinement

**Source:** [Microsoft Security Copilot advanced hunting query assistant](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-security-copilot-query-assistant)

---

### 7. Threat Hunting Agent

**How AI is involved:**
Goes beyond query generation — **interprets results, surfaces insights**, maintains session context across multiple conversational turns, provides observations and charts, and recommends next questions and actions. Operates as a multi-step reasoning agent.

**AI Type:** Agent-based (LLM-backed, multi-turn conversational)

**What it does:**
- Generates hunting hypotheses
- Builds and executes queries
- Interprets results and surfaces patterns
- Maintains context across conversation turns
- Recommends next investigation steps

**Source:** [Microsoft Security Copilot Threat Hunting Agent](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-security-copilot-threat-hunting-agent)

---

### 8. Dynamic Threat Detection Agent

**How AI is involved:**
An **always-on, adaptive backend service** that uses AI to find detection gaps and false negatives by correlating alerts, events, anomalies, and threat intelligence. Emits dynamic alerts with AI-generated explanations, MITRE ATT&CK mapping, and remediation steps.

**AI Type:** Agent-based (always-on backend AI service)

**What it does:**
- Runs continuously without analyst prompting
- Identifies detection gaps and false negatives
- Correlates alerts, events, anomalies, and threat intel
- Generates alerts with explanations and MITRE mapping
- Suggests remediation actions

**Source:** [Dynamic Threat Detection Agent](https://learn.microsoft.com/en-us/defender-xdr/dynamic-threat-detection-agent)

---

### 9. Phishing Triage Agent

**How AI is involved:**
**LLM-based analysis** assesses reported phishing emails, determines sender intent, and classifies each as threat or false positive. Uses email content analysis, file/URL detonation, screenshot analysis, threat intelligence, and advanced hunting correlation. **Learns from analyst feedback** to improve over time.

**AI Type:** Agent-based (LLM with feedback learning)

**What it does:**
- Autonomously investigates reported phishing emails
- Analyzes email content, attachments, URLs, and screenshots
- Classifies as threat or false positive
- Learns from analyst corrections
- Provides detailed reasoning for each decision

**Source:** [Phishing Triage Agent](https://learn.microsoft.com/en-us/defender-xdr/phishing-triage-agent)

---

### 10. Threat Intelligence Briefing Agent

**How AI is involved:**
Uses **"dynamic automation and deep generative AI"** — chooses the next step based on the outcome of the previous step, synthesizes latest threat actor activity and vulnerability data, then generates digestible briefing reports.

**AI Type:** Agent-based (generative AI with dynamic step selection)

**What it does:**
- Generates threat intelligence briefings automatically
- Synthesizes latest threat actor activity
- Incorporates internal and external vulnerability data
- Produces analyst-ready or leadership-ready reports
- Adapts investigation path dynamically

**Source:** [Threat Intelligence Briefing Agent](https://learn.microsoft.com/en-us/defender-xdr/threat-intel-briefing-agent-defender)

---

### 11. Incident Reports

**How AI is involved:**
Security Copilot's **LLM-powered data processing** consolidates incident data from both Sentinel and Defender XDR — including analyst actions, comments, and investigation notes — then generates a full post-incident report suitable for leadership or compliance review.

**AI Type:** LLM (Security Copilot)

**What it does:**
- Generates comprehensive post-incident reports
- Incorporates analyst actions and comments
- Pulls from both Sentinel and Defender XDR data
- Suitable for leadership briefings and compliance

**Source:** [Create incident reports with Microsoft Copilot in Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/security-copilot-m365d-create-incident-report)

---

## Architecture: Three Layers of AI in Defender XDR

```
┌─────────────────────────────────────────────────────┐
│           AGENTIC AI (Copilot Agents)               │
│  Threat Hunting · Dynamic Detection · Phishing      │
│  Triage · Threat Intel Briefing                     │
│  → Autonomous, multi-step, learns from feedback     │
├─────────────────────────────────────────────────────┤
│           COPILOT AI (Embedded LLM)                 │
│  Incident Summaries · Guided Response · NL→KQL ·    │
│  Incident Reports                                   │
│  → Analyst-prompted, contextual, conversational     │
├─────────────────────────────────────────────────────┤
│           BUILT-IN AI/ML (No Copilot needed)        │
│  Attack Disruption · AIR · Incident Correlation     │
│  → Always-on, ensemble ML, proprietary logic        │
└─────────────────────────────────────────────────────┘
```

## Additional Resources

### Training Modules
- [Describe Copilot in Microsoft Defender XDR](https://learn.microsoft.com/en-us/training/modules/describe-threat-protection-with-microsoft-365-defender/7a-describe-copilot-in-defender-xdr)
- [Explore Copilot capabilities in Microsoft Defender XDR](https://learn.microsoft.com/en-us/training/modules/security-copilot-exercises/8-explore-embedded-defender-xdr)
- [Describe Security Copilot agents in Microsoft Defender](https://learn.microsoft.com/en-us/training/modules/security-copilot-describe-agents/5-describe-phishing-triage-agent)

### Core Documentation
- [Microsoft Security Copilot in Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/security-copilot-in-microsoft-365-defender)
- [Microsoft Security Copilot documentation hub](https://learn.microsoft.com/en-us/copilot/security/)
- [Deploy AI agents in Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/security-copilot-agents-defender)
- [Responsible AI FAQs for Copilot in Defender](https://learn.microsoft.com/en-us/defender-xdr/responsible-ai-copilot-defender)

### Research
- [Microsoft 365 Defender Research](https://www.microsoft.com/en-us/research/group/m365-defender-research/)
- [Project Ire: Autonomous malware identification at scale](https://www.microsoft.com/en-us/research/blog/project-ire-autonomously-identifies-malware-at-scale/)

---

## License

MIT

## Disclaimer

This document references publicly available Microsoft documentation. All links point to [Microsoft Learn](https://learn.microsoft.com). No Microsoft Confidential or NDA-restricted content is included. Information is current as of April 2026 and may change as features evolve.
