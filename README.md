# 🏡 AI Real Estate Lead Qualification System

<p align="center">
  <img src="screenshots/workflow-overview.png" alt="AI Real Estate Lead Qualification Workflow" width="900">
</p>

<p align="center">
  <strong>An AI-powered real estate lead qualification and routing system built with n8n, Google Gemini, Tally, HubSpot CRM, and Google Sheets.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Google%20Gemini-AI-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Gemini">
  <img src="https://img.shields.io/badge/Tally-Forms-000000?style=for-the-badge&logo=tally&logoColor=white" alt="Tally">
  <img src="https://img.shields.io/badge/HubSpot-CRM-FF7A59?style=for-the-badge&logo=hubspot&logoColor=white" alt="HubSpot">
  <img src="https://img.shields.io/badge/Google%20Sheets-Data%20Storage-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets">
</p>

---

## ✨ Overview

This project is an **AI-powered real estate lead qualification system** built with **n8n**.

It automatically processes property inquiries submitted through a Tally form, uses Google Gemini to evaluate the lead, assigns a qualification score, and routes the inquiry to the appropriate destination.

The system classifies inquiries into four categories:

- 🔥 **HOT** – High-potential leads with strong buying intent.
- 🟡 **WARM** – Leads showing interest but needing further qualification.
- ❄️ **COLD** – Genuine inquiries with lower buying readiness.
- 🚫 **BAD** – Spam, irrelevant, or invalid inquiries.

HOT, WARM, and COLD leads are stored in **HubSpot CRM**, while BAD leads are recorded separately in **Google Sheets**.

### 🎯 What it can do

- 📝 Capture property inquiries through Tally
- 🤖 Analyze inquiries using Google Gemini
- 📊 Assign a lead qualification score
- 🔥 Classify leads as HOT, WARM, COLD, or BAD
- 🧠 Generate an AI-written lead summary
- 🎯 Determine follow-up priority
- 🚀 Automatically route qualified leads to HubSpot CRM
- 📄 Store BAD leads in Google Sheets with their reason and details
- ⚡ Automate the entire qualification workflow using n8n

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A[📝 Tally Inquiry Form] --> B[🔗 n8n Webhook]
    B --> C[🤖 AI Lead Qualifier]
    C --> D[🧠 Google Gemini]
    D --> E[💻 JavaScript Code Node]
    E --> F[🔀 Switch - Lead Category]

    F -->|🔥 HOT| G[HubSpot CRM]
    F -->|🟡 WARM| G
    F -->|❄️ COLD| G
    F -->|🚫 BAD| H[Google Sheets]

    G --> I[📇 Create or Update Contact]
    H --> J[📄 Append Bad Lead Record]

    style C stroke-width:3px
    style F stroke-width:2px
```

---

## 🚀 Features

### 📝 Tally Property Inquiry Form

The system starts with a Tally form that collects property requirements from potential buyers.

The form captures:

- Full Name
- Email Address
- Phone Number
- Property Type
- Preferred Property Location
- Budget
- Buying Timeline
- Payment Method
- Additional Requirements

The form supports different property preferences, including apartments, villas, plots/land, and commercial property.

---

### 🤖 AI-Powered Lead Qualification

Google Gemini analyzes the submitted inquiry using a predefined system prompt.

The AI evaluates the lead based on:

| Qualification Factor | Maximum Score |
|---|---:|
| Buying Timeline | 30 |
| Property Preference | 20 |
| Budget Readiness | 20 |
| Payment Readiness | 15 |
| Contact Information | 10 |
| Additional Requirements | 5 |
| **Total** | **100** |

The AI generates structured JSON containing:

- `lead_score`
- `lead_category`
- `lead_summary`
- `reasoning`
- `recommended_action`
- `follow_up_priority`
- `bad_lead_reason`
- `bad_lead_details`

The qualification process distinguishes between a genuine low-priority inquiry and an invalid or irrelevant submission.

A low score alone does not make an inquiry a BAD lead.

---

### 📊 Lead Scoring and Classification

The system uses the following score ranges:

| Category | Score Range | Meaning |
|---|---:|---|
| 🔥 HOT | 75–100 | Strong buying intent |
| 🟡 WARM | 45–74 | Moderate buying intent |
| ❄️ COLD | 0–44 | Low buying readiness |
| 🚫 BAD | Separate validity check | Spam, irrelevant, or invalid inquiry |

BAD classification is based on the validity and relevance of the inquiry, not simply its numerical score.

---

### 🔀 Automated Lead Routing

An n8n Switch node routes each qualified inquiry based on its AI-generated category.

```text
              AI Lead Category
                     |
                  Switch
                     |
       ┌─────────────┴─────────────┐
       |                           |
  HOT / WARM / COLD               BAD
       |                           |
       ▼                           ▼
   HubSpot CRM                Google Sheets
       |                           |
   Lead Contact              Bad Lead Record
```

This keeps genuine property inquiries in the CRM while separating invalid or irrelevant submissions.

---

### 📇 HubSpot CRM Integration

HOT, WARM, and COLD leads are automatically created or updated as HubSpot contacts.

The CRM stores relevant qualification information, including:

- Lead Score
- Lead Category
- Lead Summary
- Follow-up Priority
- Contact Information

This allows a sales or real estate team to review qualified inquiries in one place.

---

### 📄 Google Sheets Integration

BAD leads are sent to a separate Google Sheet.

The sheet records information such as:

- Lead Name
- Email
- Phone
- Property Type
- Preferred Location
- Budget
- Buying Timeline
- Payment Method
- Lead Score
- Lead Category
- Bad Lead Reason
- Bad Lead Details
- Lead Summary
- Received Date

This provides a separate record of invalid or irrelevant inquiries without adding them to the main CRM.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **n8n** | Workflow automation |
| **Google Gemini** | AI-powered lead analysis |
| **Tally** | Property inquiry form |
| **HubSpot CRM** | Qualified lead management |
| **Google Sheets** | BAD lead record storage |
| **JavaScript** | Parse and structure AI output |
| **ngrok** | Local webhook exposure during development |

---

## 🔄 Workflow

```text
                  ┌────────────────────┐
                  │   Tally Form       │
                  │ Property Inquiry   │
                  └─────────┬──────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │   n8n Webhook      │
                  └─────────┬──────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │  AI Lead Qualifier │
                  └─────────┬──────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │   Google Gemini    │
                  │   Lead Analysis    │
                  └─────────┬──────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │ JavaScript Code    │
                  │ Parse JSON Output  │
                  └─────────┬──────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │   Switch Node      │
                  │  Lead Category     │
                  └─────────┬──────────┘
                            │
                  ┌─────────┴──────────┐
                  │                   │
             HOT/WARM/COLD           BAD
                  │                   │
                  ▼                   ▼
          ┌──────────────┐    ┌────────────────┐
          │ HubSpot CRM  │    │ Google Sheets  │
          │ Create/Update│    │ Append Row     │
          └──────────────┘    └────────────────┘
```

---

## 📸 Project Screenshots

### Workflow Overview

<p align="center">
  <img src="screenshots/workflow-overview.png" alt="n8n Workflow Overview" width="900">
</p>

### HubSpot CRM – Qualified Leads

**🔥 HOT Lead**

<p align="center">
  <img src="hot lead.jpg" alt="HOT Lead in HubSpot CRM" width="900">
</p>

**🟡 WARM Lead**

<p align="center">
  <img src="warm lead.jpg" alt="WARM Lead in HubSpot CRM" width="900">
</p>

**❄️ COLD Lead**

<p align="center">
  <img src="cold lead.jpg" alt="COLD Lead in HubSpot CRM" width="900">
</p>

### Google Sheets – BAD Leads

<p align="center">
  <img src="screenshots/bad-leads-google-sheets.png" alt="BAD Leads in Google Sheets" width="900">
</p>

---

## ⚙️ Setup

### 1. Install n8n

Set up a self-hosted n8n instance or use an n8n cloud instance.

### 2. Create the Tally Form

Create a property inquiry form with the required fields:

- Full Name
- Email Address
- Phone Number
- Property Type
- Preferred Property Location
- Budget
- Buying Timeline
- Payment Method
- Additional Requirements

### 3. Configure the Required Credentials

Connect the following services:

- Google Gemini API
- HubSpot CRM
- Google Sheets

### 4. Import the n8n Workflow

Import the exported n8n workflow JSON into your n8n instance.

Configure the webhook and connect the Tally form to the webhook URL.

### 5. Configure the AI Agent

Add the lead qualification system prompt to the AI Agent.

Connect the Google Gemini Chat Model and configure the scoring and classification rules.

### 6. Configure the Routing

Set up the Switch node to route:

- HOT → HubSpot
- WARM → HubSpot
- COLD → HubSpot
- BAD → Google Sheets

### 7. Test the Workflow

Submit sample inquiries through the Tally form and verify that:

```text
Tally Submission
       ↓
AI Qualification
       ↓
Lead Scoring
       ↓
Category Classification
       ↓
Automated Routing
       ↓
HubSpot / Google Sheets
```

---

## 🔐 Security

Never commit API keys, OAuth secrets, passwords, personal information, or private credentials to GitHub.

Use n8n credentials and environment variables to manage sensitive information.

Example `.gitignore`:

```gitignore
.env
*.key
credentials.json
```

Before uploading the n8n workflow JSON, make sure it does not contain credentials, webhook secrets, or real customer data.

Use anonymized screenshots and sample inquiries in the public repository.

---

## 🎯 Project Goal

The goal of this project is to demonstrate how AI and workflow automation can simplify the initial real estate lead qualification process.

Instead of manually reviewing every property inquiry, the system automatically analyzes the submitted information, assigns a qualification score, identifies the lead category, and routes the inquiry to the appropriate destination.

This helps reduce manual lead sorting and gives real estate teams a more organized way to review incoming inquiries.

---

## 🔮 Future Improvements

- 📧 Email notifications for high-priority leads
- 🔔 Real-time lead alerts
- 📊 Lead analytics dashboard
- 📈 Qualification performance reports
- 🧪 More advanced lead validation
- 🌍 Support for additional form sources
- 🧾 Improved audit and error logging

---

## 📌 Project Status

**Status:** ✅ Core Workflow Completed

The core qualification and routing workflow has been built and tested with HOT, WARM, COLD, and BAD sample inquiries.

---

## 👨‍💻 Author

**Vishnu S.R.**

Building practical AI automation systems with **n8n, AI agents, APIs, and modern AI tools**.

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>
