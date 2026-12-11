# 🏡 AI Real Estate Lead Qualification System

\<p align="center">
&#x20; \<img src="workflow screenshot.jpg" alt="AI Real Estate Lead Qualification System" width="850">
\</p>

\<p align="center">
&#x20; \<strong>An AI-powered real estate lead qualification and routing system built with n8n, Google Gemini, Tally, HubSpot CRM, and Google Sheets.\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/n8n-Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white](https://img.shields.io/badge/n8n-Automation-FF6D5A?style=for-the-badge\&logo=n8n\&logoColor=white)" alt="n8n">
&#x20; \<img src="[https://img.shields.io/badge/Google%20Gemini-AI-4285F4?style=for-the-badge&logo=google&logoColor=white](https://img.shields.io/badge/Google%20Gemini-AI-4285F4?style=for-the-badge\&logo=google\&logoColor=white)" alt="Google Gemini">
&#x20; \<img src="[https://img.shields.io/badge/Tally-Forms-7C3AED?style=for-the-badge&logoColor=white](https://img.shields.io/badge/Tally-Forms-7C3AED?style=for-the-badge\&logoColor=white)" alt="Tally">
&#x20; \<img src="[https://img.shields.io/badge/HubSpot-CRM-FF7A59?style=for-the-badge&logo=hubspot&logoColor=white](https://img.shields.io/badge/HubSpot-CRM-FF7A59?style=for-the-badge\&logo=hubspot\&logoColor=white)" alt="HubSpot">
&#x20; \<img src="[https://img.shields.io/badge/Google%20Sheets-Data%20Storage-34A853?style=for-the-badge&logo=googlesheets&logoColor=white](https://img.shields.io/badge/Google%20Sheets-Data%20Storage-34A853?style=for-the-badge\&logo=googlesheets\&logoColor=white)" alt="Google Sheets">
\</p>

---

## ✨ Overview

This project is an **AI-powered real estate lead qualification and routing system** built with **n8n**.

It automatically collects property inquiries through a Tally form, analyzes them using Google Gemini, assigns a qualification score, and categorizes each inquiry into HOT, WARM, COLD, or BAD.

The system automatically routes genuine property inquiries to HubSpot CRM while storing BAD or irrelevant leads separately in Google Sheets.

### 🎯 What it can do

- 📝 Collect property inquiries through Tally
- 🧠 Analyze inquiries using Google Gemini
- 📊 Calculate lead qualification scores from 0 to 100
- 🔥 Identify HOT leads
- 🌤️ Identify WARM leads
- ❄️ Identify COLD leads
- 🚫 Detect BAD, spam, or irrelevant inquiries
- 🔀 Automatically route leads using an n8n Switch node
- 🏢 Create or update HOT, WARM, and COLD contacts in HubSpot
- 📄 Store BAD leads separately in Google Sheets
- ⚡ Automate the entire qualification workflow with n8n

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A["📝 Tally Property Inquiry Form"] --> B["🔗 n8n Webhook"]

    B --> C["🤖 AI Agent"]
    C --> D["🧠 Google Gemini"]

    D --> E["💻 JavaScript Code Node"]
    E --> F{"🔀 Switch: Lead Category"}

    F -->|🔥 HOT| G["🏢 HubSpot CRM"]
    F -->|🌤️ WARM| G
    F -->|❄️ COLD| G

    F -->|🚫 BAD| H["📄 Google Sheets"]

    style A stroke-width:2px
    style C stroke-width:3px
    style F stroke-width:2px
```

---

## 🚀 Features

### 📝 Automated Lead Collection

The system uses a **Tally property inquiry form** to collect information from potential buyers.

The form collects:

- Full Name
- Email Address
- Phone Number
- Property Type
- Preferred Property Location
- Budget
- Buying Timeline
- Payment Method
- Additional Requirements

The submitted information is automatically sent to n8n through a POST webhook.

---

### 🧠 AI-Powered Lead Qualification

The AI Agent uses **Google Gemini** to analyze the submitted property inquiry.

It evaluates the lead based on six qualification criteria:

| Qualification Criteria  | Maximum Score |
| ----------------------- | ------------: |
| Buying Timeline         |            30 |
| Property Preference     |            20 |
| Budget Readiness        |            20 |
| Payment Readiness       |            15 |
| Contact Information     |            10 |
| Additional Requirements |             5 |
| **Total**               |       **100** |

The AI generates structured JSON containing:

- Lead Score
- Lead Category
- Lead Summary
- Reasoning
- Recommended Action
- Follow-up Priority
- BAD Lead Reason
- BAD Lead Details

---

### 📊 Lead Scoring and Categorization

The system categorizes genuine property inquiries according to their qualification score.

| Lead Category |                   Score Range | Description                          |
| ------------- | ----------------------------: | ------------------------------------ |
| 🔥 HOT        |                        75–100 | High-priority potential buyers       |
| 🌤️ WARM      |                         45–74 | Potential buyers requiring follow-up |
| ❄️ COLD       |                          0–44 | Genuine buyers with lower readiness  |
| 🚫 BAD        | Invalid or irrelevant inquiry | Spam, fake, or non-buying inquiries  |

**Important:** BAD is a separate validity classification, not simply a low-scoring lead. A genuine buyer with a low score is categorized as COLD rather than BAD.

---

### 🔀 Automated Lead Routing

An n8n **Switch node** checks the AI-generated lead category and automatically sends each lead to the correct destination.

```text
             AI Qualification
                    |
                    ▼
             Switch Node
                    |
       ┌────────────┴────────────┐
       │                         │
   HOT / WARM / COLD            BAD
       │                         │
       ▼                         ▼
   HubSpot CRM              Google Sheets
```

- HOT leads → HubSpot CRM
- WARM leads → HubSpot CRM
- COLD leads → HubSpot CRM
- BAD leads → Google Sheets

BAD leads are not sent to HubSpot.

---

### 🏢 HubSpot CRM Integration

The system uses HubSpot's **Create or Update Contact** action to store qualified property inquiries.

It sends:

- HOT leads
- WARM leads
- COLD leads

This allows genuine property inquiries to be organized in one CRM platform.

---

### 📄 Google Sheets BAD Lead Storage

BAD leads are stored separately in Google Sheets instead of HubSpot CRM.

The spreadsheet stores information such as:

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
- BAD Lead Reason
- BAD Lead Details
- Lead Summary
- Received Date

This keeps irrelevant and invalid inquiries separate from genuine property leads.

---

## 🛠️ Tech Stack

| Technology        | Purpose                                    |
| ----------------- | ------------------------------------------ |
| **n8n**           | Workflow automation                        |
| **Google Gemini** | AI-powered lead analysis and qualification |
| **Tally**         | Property inquiry form                      |
| **HubSpot CRM**   | Storage of HOT, WARM, and COLD leads       |
| **Google Sheets** | Separate storage for BAD leads             |
| **JavaScript**    | Parsing AI-generated JSON                  |
| **Webhooks**      | Connecting Tally with n8n                  |
| **ngrok**         | Exposing local n8n webhooks for testing    |

---

## 🔄 Workflow

```text
             ┌──────────────────────┐
             │     Tally Form       │
             │  Property Inquiry   │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │     n8n Webhook      │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │      AI Agent        │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │   Google Gemini      │
             │  Lead Qualification  │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │  JavaScript Code     │
             │    JSON Parsing      │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │     Switch Node      │
             │  Lead Categorization │
             └──────────┬───────────┘
                        │
              ┌─────────┴─────────┐
              │                   │
              ▼                   ▼
       HOT / WARM / COLD         BAD
              │                   │
              ▼                   ▼
       ┌──────────────┐    ┌──────────────┐
       │   HubSpot    │    │ Google Sheets│
       │     CRM      │    │  BAD Leads   │
       └──────────────┘    └──────────────┘
```

---

## 📸 Project Screenshots

The following screenshots demonstrate the workflow and its lead-routing results.

### 1. Complete n8n Workflow

\<p align="center">   \<img src="workflow screenshot.jpg" alt="Complete AI Real Estate Lead Qualification Workflow" width="900"> \</p>

### 2. HOT Lead in HubSpot CRM

\<p align="center">   \<img src="hot lead.jpg" alt="HOT Lead Stored in HubSpot CRM" width="850"> \</p>

### 3. WARM Lead in HubSpot CRM

\<p align="center">   \<img src="warm lead.jpg" alt="WARM Lead Stored in HubSpot CRM" width="850"> \</p>

### 4. COLD Lead in HubSpot CRM

\<p align="center">   \<img src="cold lead.jpg" alt="COLD Lead Stored in HubSpot CRM" width="850"> \</p>

### 5. BAD Leads in Google Sheets

\<p align="center">   \<img src="bad lead.jpg" alt="BAD Leads Stored in Google Sheets" width="850"> \</p>

---

## ⚙️ Setup

### 1. Install n8n

Set up a self-hosted n8n instance.

### 2. Create the Tally Form

Create a real estate property inquiry form with the required buyer information fields.

### 3. Configure the required credentials

Connect:

- Google Gemini
- HubSpot CRM
- Google Sheets

Configure the Tally webhook to send form submissions to n8n.

### 4. Import the workflow

Import the exported n8n workflow JSON file into your n8n instance.

### 5. Configure the AI Agent

- Connect the Google Gemini Chat Model.
- Add the lead qualification instructions.
- Configure the scoring criteria.
- Define the required JSON response fields.

### 6. Configure lead routing

Set up the Switch node with four conditions:

- HOT
- WARM
- COLD
- BAD

Connect the appropriate outputs to HubSpot and Google Sheets.

### 7. Configure environment-specific settings

Update:

- Google Gemini credentials
- HubSpot credentials
- Google Sheets credentials
- Webhook configuration
- Spreadsheet column mappings

### 8. Test the workflow

Test all four lead categories and verify:

```text
Tally Form
    ↓
n8n Webhook
    ↓
AI Agent
    ↓
Google Gemini
    ↓
JavaScript JSON Parsing
    ↓
Switch Node
    │
    ├── HOT  → HubSpot CRM
    ├── WARM → HubSpot CRM
    ├── COLD → HubSpot CRM
    └── BAD  → Google Sheets
```

---

## 🔐 Security

Never commit API keys, OAuth secrets, passwords, webhook secrets, or private credentials to GitHub.

Use:

- n8n credentials
- Environment variables
- Secure API key storage
- `.gitignore`

Example:

```gitignore
.env
*.key
credentials.json
```

Before uploading the exported workflow JSON, inspect it and remove any sensitive values.

---

## 🎯 Project Goal

The goal of this project is to demonstrate how AI and workflow automation can simplify real estate lead qualification.

Instead of manually reviewing every property inquiry, the system uses Google Gemini to analyze buyer information, calculate qualification scores, categorize leads, and automatically route them to the appropriate storage platform.

It demonstrates how AI agents, APIs, CRM integrations, and workflow automation can work together to improve lead management.

---

## 🔮 Future Improvements

- 📧 Email notifications for newly qualified HOT leads
- 📊 Lead qualification analytics dashboard
- 📈 Improved scoring accuracy
- 🔍 More advanced spam and invalid lead detection
- 🔗 Additional CRM integrations
- 📄 Automated lead reports
- ⚡ Improved workflow performance and error handling

---

## 📌 Project Status

**Status:** ✅ Completed

The core workflow has been implemented and tested for all four lead categories:

- 🔥 HOT → HubSpot CRM
- 🌤️ WARM → HubSpot CRM
- ❄️ COLD → HubSpot CRM
- 🚫 BAD → Google Sheets

---

## 👨‍💻 Author

**Vishnu S.R.**

Building practical AI automation systems with **n8n, AI agents, APIs, and modern AI tools**.

---

\<p align="center">
&#x20; ⭐ If you find this project interesting, consider giving it a star!
\</p>
