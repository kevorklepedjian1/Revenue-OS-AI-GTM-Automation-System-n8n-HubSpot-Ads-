# 🚀 AI GTM Automation Engine (n8n Workflows)

⭐ If you like this project, please star the repo  
👉 It helps a lot and supports the work

---

A production-grade **Lead-to-Revenue automation system** built with n8n.  
This system automates the full GTM pipeline:

- Lead capture → enrichment → scoring → CRM sync → storage → alerts  
- Conversion tracking → ad platform attribution  
- Dead Letter Queue (DLQ) for failed leads  
- Global error monitoring across all workflows  

---

# 📦 Folder Structure
/workflows
├── Lead Capture & Processing.json
├── CONVERSION TRACKING WORKFLOW.json
├── DLQ WORKFLOW.json
├── GLOBAL ERROR WORKFLOW.json


---

# 🧠 System Overview

This system is split into **4 independent production workflows**:

---

# 1️⃣ Lead Capture & Processing

📄 `Lead Capture & Processing.json`

### Flow

Webhook → Normalize → Validate → Enrich → Score → CRM → Database → Slack

### What it does

- Captures incoming leads via webhook
- Normalizes & cleans data
- Validates email format
- Enriches company/person data (Clearbit)
- Calculates lead scoring
- Pushes to HubSpot CRM
- Stores in Postgres
- Sends Slack alerts for sales visibility

### Output

- Clean structured lead
- Scored and ready for sales
- Persisted in database + CRM

---

# 2️⃣ Conversion Tracking Workflow

📄 `CONVERSION TRACKING WORKFLOW.json`

### Flow

Webhook → Google Ads + Meta → Slack alert

### What it does

- Receives conversion events (purchase / signup / deal closed)
- Sends attribution data to:
  - Google Ads
  - Meta (Facebook Ads)
- Notifies team in Slack

### Output

- Ad platform conversion tracking
- Real-time revenue visibility

---

# 3️⃣ Dead Letter Queue (DLQ)

📄 `DLQ WORKFLOW.json`

### Flow

Failed lead → Store in Postgres → Slack alert

### What it does

- Captures invalid or failed leads
- Stores raw payload for debugging
- Logs error reason
- Sends alert to team channel

### Purpose

- Prevents data loss
- Enables debugging of bad inputs
- Acts as system safety net

---

# 4️⃣ Global Error Handler

📄 `GLOBAL ERROR WORKFLOW.json`

### Flow

Any workflow failure → Slack alert

### What it does

- Captures ALL workflow errors in n8n
- Sends structured alerts:
  - Workflow name
  - Error message
- Provides full system observability

### Purpose

- Production monitoring layer
- Prevents silent failures

---

# ⚙️ Architecture Principles

### ✅ Separation of concerns
Each workflow is independent

### ✅ Observability first
Errors + DLQ fully tracked

### ✅ CRM + Database sync
Single source of truth

### ✅ Scalable design
Each workflow can scale independently

### ✅ Production safety
No silent failures in the system

---

# 🧱 Tech Stack

- n8n (workflow orchestration)
- Postgres (data storage)
- HubSpot (CRM)
- Clearbit (enrichment)
- Slack (alerts)
- Google Ads API (conversion tracking)
- Meta Ads API (conversion tracking)

---

# 🚀 How to Use

1. Import all workflows into n8n
2. Configure credentials:
   - HubSpot
   - Postgres
   - Slack
   - Clearbit
   - Google Ads
   - Meta API
3. Activate workflows
4. Start sending leads:

POST /lead-capture


---

# 📊 What This System Replaces

- Zapier automation chains  
- Manual lead handling  
- Fragmented GTM tools  
- Basic CRM pipelines  

---

# 💡 Why This Matters

This is a **real GTM automation engine**, not just workflows:

- Every lead is tracked
- Every failure is captured
- Every conversion is attributed
- Every action is observable

---

# 🔥 Contact

📧 Email: **kevorklepedian1@gmail.com**  
🔗 LinkedIn: https://www.linkedin.com/in/kevork-lepedjian/

---

Built as part of a scalable GTM automation system using n8n.