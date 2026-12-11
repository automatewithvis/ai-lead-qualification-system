# 🏡 AI Real Estate Lead Qualification System

<p align="center">
  <img src="workflow screenshot.jpg" alt="AI Real Estate Lead Qualification Workflow" width="900">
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

It automatically processes property inquiries submitted through a Tally form, uses Google Gemini to evaluate each lead, assigns a qualification score, and routes the inquiry to the appropriate destination.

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
- `bad_lead
