# 🚀 Revenue OS — AI GTM Automation Engine (n8n) 

⭐ If you find this useful, please **star the repo**
It helps a lot and supports the project.

---

## ⚠️ Most GTM systems are broken

Most teams rely on:

* Zapier chains that break silently
* Manual CRM updates
* No error tracking
* No attribution visibility

This project fixes that.

---

# 💡 What this is

A **production-grade GTM automation system** built with n8n.

It turns raw traffic into a fully tracked revenue pipeline:

> Lead → Enrich → Score → CRM → Store → Notify → Attribute → Monitor

---

# 📦 Folder Structure

```
/workflows
├── Lead Capture & Processing.json
├── CONVERSION TRACKING WORKFLOW.json
├── DLQ WORKFLOW.json
├── GLOBAL ERROR WORKFLOW.json
```

---

# 🧠 System Overview

This system is split into **4 production workflows**:

---

# 1️⃣ Lead Capture & Processing

📄 `Lead Capture & Processing.json`

## Flow

Webhook → Normalize → Validate → Enrich → Score → CRM → Database → Slack

## What it does

* Captures incoming leads via webhook
* Normalizes & cleans data
* Validates email format
* Enriches company/person data (Clearbit)
* Calculates lead scoring
* Pushes to HubSpot CRM
* Stores in Postgres
* Sends Slack alerts for sales visibility

## Output

* Clean structured lead
* Scored & sales-ready
* Persisted in CRM + database

---

# 2️⃣ Conversion Tracking Workflow

📄 `CONVERSION TRACKING WORKFLOW.json`

## Flow

Webhook → Google Ads → Meta Ads → Slack

## What it does

* Tracks conversion events (purchase / signup / closed deal)
* Sends attribution to:

  * Google Ads
  * Meta (Facebook Ads)
* Notifies sales team in real-time

## Output

* Accurate ad attribution
* Real-time revenue tracking

---

# 3️⃣ Dead Letter Queue (DLQ)

📄 `DLQ WORKFLOW.json`

## Flow

Failed lead → Store in Postgres → Slack alert

## What it does

* Captures invalid or failed leads
* Stores raw payload for debugging
* Logs error reason
* Alerts team immediately

## Output

* No lost data
* Debuggable failure pipeline
* System reliability layer

---

# 4️⃣ Global Error Handler

📄 `GLOBAL ERROR WORKFLOW.json`

## Flow

Any workflow failure → Slack alert

## What it does

* Captures ALL n8n workflow errors
* Sends structured alerts:

  * Workflow name
  * Error message
* Enables full system observability

## Output

* No silent failures
* Full production monitoring

---

# ⚙️ Architecture Principles

✔ Modular workflows (no tight coupling)
✔ Observability-first design
✔ CRM + database synchronization
✔ Failure-safe architecture (DLQ + global errors)
✔ Scalable GTM infrastructure

---

# 🧱 Tech Stack

* n8n (automation engine)
* Postgres (data storage)
* HubSpot (CRM)
* Clearbit (enrichment)
* Slack (alerts)
* Google Ads API (attribution)
* Meta Ads API (attribution)

---

# 🚀 How to Use

1. Import all workflows into n8n
2. Configure credentials:

   * HubSpot
   * Postgres
   * Slack
   * Clearbit
   * Google Ads
   * Meta Ads
3. Activate workflows
4. Send leads to:

```
POST /lead-capture
```

---

# 📊 What This Replaces

* Zapier automation chains
* Manual lead processing
* Fragmented GTM tooling
* Basic CRM-only pipelines

---

# 💡 Why this matters

This is not “just automation”.

This is a **revenue infrastructure layer**:

* Every lead is tracked
* Every failure is captured
* Every conversion is attributed
* Every action is observable

---

# 🔥 Contact

📧 Email: **[kevorklepedian1@gmail.com](mailto:kevorklepedian1@gmail.com)**
🔗 LinkedIn: https://www.linkedin.com/in/kevork-lepedjian/

---

# ⭐ Final note

If you’re building GTM systems, automation pipelines, or AI workflows —
this is the foundation most companies are missing.

Star the repo if you want more systems like this.
