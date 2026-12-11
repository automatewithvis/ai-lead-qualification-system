# 🏡 AI Real Estate Lead Qualification System

\<p align="center">   \<img src="workflow screenshot.jpg" alt="AI Real Estate Lead Qualification Workflow" width="850"> \</p>

\<p align="center">   An AI-powered real estate lead qualification and routing system built with n8n, Google Gemini, Tally, HubSpot CRM, and Google Sheets. \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/n8n-Automation-orange](https://img.shields.io/badge/n8n-Automation-orange)" alt="n8n">   \<img src="[https://img.shields.io/badge/Google%20Gemini-AI-blue](https://img.shields.io/badge/Google%20Gemini-AI-blue)" alt="Google Gemini">   \<img src="[https://img.shields.io/badge/Tally-Forms-purple](https://img.shields.io/badge/Tally-Forms-purple)" alt="Tally">   \<img src="[https://img.shields.io/badge/HubSpot-CRM-orange](https://img.shields.io/badge/HubSpot-CRM-orange)" alt="HubSpot">   \<img src="[https://img.shields.io/badge/Google%20Sheets-Data%20Storage-green](https://img.shields.io/badge/Google%20Sheets-Data%20Storage-green)" alt="Google Sheets"> \</p>

---

## 📌 Overview

The **AI Real Estate Lead Qualification System** automates the process of collecting, analyzing, scoring, and categorizing real estate inquiries.

When a potential buyer submits a property inquiry through a Tally form, the workflow receives the information through an n8n webhook. Google Gemini analyzes the submitted details and evaluates the lead based on buying timeline, property preference, budget, payment readiness, contact information, and additional requirements.

Based on the AI-generated qualification result, the system automatically routes the lead:

- **HOT, WARM, and COLD leads** are stored in HubSpot CRM.
- **BAD leads** are stored separately in Google Sheets.

This helps organize genuine property inquiries while keeping irrelevant or invalid submissions out of the CRM.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["Tally Property Inquiry Form"] --> B["n8n Webhook"]
    B --> C["AI Agent"]
    C --> D["Google Gemini"]
    D --> E["JavaScript Code Node"]
    E --> F{"Switch: Lead Category"}
    F -->|HOT| G["HubSpot CRM"]
    F -->|WARM| G
    F -->|COLD| G
    F -->|BAD| H["Google Sheets"]
```

## ✨ Features

- **Automated Lead Collection:** Collects property inquiries through a Tally form.
- **AI-Powered Qualification:** Uses Google Gemini to analyze submitted information.
- **Lead Scoring:** Assigns a score between 0 and 100 based on defined qualification criteria.
- **Lead Categorization:** Classifies inquiries as HOT, WARM, COLD, or BAD.
- **Automated CRM Integration:** Sends HOT, WARM, and COLD leads to HubSpot.
- **Separate BAD Lead Storage:** Stores BAD leads in Google Sheets instead of HubSpot.
- **Structured AI Output:** Uses JavaScript to parse the AI-generated JSON response.
- **Automated Routing:** Uses an n8n Switch node to direct leads to the correct destination.

## 📊 Lead Scoring System

Each genuine inquiry is evaluated using six qualification criteria.

| Qualification Criteria  | Maximum Score |
| ----------------------- | ------------: |
| Buying Timeline         |            30 |
| Property Preference     |            20 |
| Budget Readiness        |            20 |
| Payment Readiness       |            15 |
| Contact Information     |            10 |
| Additional Requirements |             5 |
| **Total**               |       **100** |

### Lead Categories

| Lead Category |                   Score Range | Destination   |
| ------------- | ----------------------------: | ------------- |
| HOT           |                        75–100 | HubSpot CRM   |
| WARM          |                         45–74 | HubSpot CRM   |
| COLD          |                          0–44 | HubSpot CRM   |
| BAD           | Invalid or irrelevant inquiry | Google Sheets |

**Note:** BAD is a separate validity classification, not simply a low-scoring lead. A genuine buyer with a low score is still categorized as COLD. BAD is reserved for clearly irrelevant, spam, fake, or explicitly non-buying inquiries.

## 🔄 Workflow Process

1. **Lead Submission:** A potential buyer submits the Tally real estate property inquiry form.
2. **Webhook Trigger:** n8n receives the submitted form data through a POST webhook.
3. **AI Analysis:** The AI Agent sends the inquiry details to Google Gemini for qualification.
4. **Lead Scoring:** Gemini evaluates the inquiry and generates a score, category, summary, reasoning, and recommended action.
5. **JSON Processing:** A JavaScript Code node parses the AI response into structured data.
6. **Lead Routing:** The Switch node checks the lead category and selects the appropriate route.
7. **CRM Storage:** HOT, WARM, and COLD leads are created or updated in HubSpot.
8. **BAD Lead Storage:** BAD leads are recorded separately in Google Sheets.

## 🧰 Tech Stack

| Technology    | Purpose                                    |
| ------------- | ------------------------------------------ |
| n8n           | Workflow automation                        |
| Google Gemini | AI-powered lead analysis and qualification |
| Tally         | Property inquiry form                      |
| HubSpot CRM   | Storage of HOT, WARM, and COLD leads       |
| Google Sheets | Separate storage for BAD leads             |
| JavaScript    | Parsing and processing AI-generated JSON   |
| Webhooks      | Connecting Tally with n8n                  |

## 📸 Project Screenshots

### 1. Complete Workflow

\<p align="center">
&#x20; \<img src="workflow screenshot.jpg" alt="Complete n8n Workflow" width="900">
\</p>

### 2. HOT Lead in HubSpot CRM

\<p align="center">
&#x20; \<img src="hot lead.jpg" alt="HOT Lead in HubSpot CRM" width="850">
\</p>

### 3. WARM Lead in HubSpot CRM

\<p align="center">
&#x20; \<img src="warm lead.jpg" alt="WARM Lead in HubSpot CRM" width="850">
\</p>

### 4. COLD Lead in HubSpot CRM

\<p align="center">
&#x20; \<img src="cold lead.jpg" alt="COLD Lead in HubSpot CRM" width="850">
\</p>

### 5. BAD Leads in Google Sheets

\<p align="center">
&#x20; \<img src="bad lead.jpg" alt="BAD Leads Stored in Google Sheets" width="850">
\</p>

## ⚙️ Setup and Configuration

Follow these steps to configure the project:

1. **Create a Tally Form**

   - Create a real estate property inquiry form.
   - Include fields for name, email, phone, property type, location, budget, buying timeline, payment method, and additional requirements.

2. **Configure n8n**

   - Create a new workflow.
   - Add a Webhook node with the POST method.
   - Connect the Tally form to the webhook.

3. **Configure Google Gemini**

   - Add the Google Gemini Chat Model to the AI Agent.
   - Configure the AI Agent with the lead qualification instructions and scoring criteria.

4. **Process the AI Response**

   - Add a JavaScript Code node.
   - Parse the AI-generated JSON response into structured fields.

5. **Configure Lead Routing**

   - Add a Switch node.
   - Create four routing conditions: HOT, WARM, COLD, and BAD.

6. **Connect HubSpot CRM**

   - Configure HubSpot credentials in n8n.
   - Set up the Create or Update Contact action for HOT, WARM, and COLD leads.

7. **Connect Google Sheets**

   - Configure Google Sheets credentials in n8n.
   - Set up an Append Row action for BAD leads.
   - Map the lead information and AI qualification details to the spreadsheet columns.

8. **Test and Activate**

   - Test all four lead categories.
   - Verify that HOT, WARM, and COLD leads reach HubSpot.
   - Verify that BAD leads reach Google Sheets.
   - Activate the workflow and configure the production webhook URL.

## 🔐 Security

- Store API keys and credentials securely in n8n credentials.
- Never upload private API keys, access tokens, or credentials to GitHub.
- Keep sensitive configuration files out of version control.
- Use a `.gitignore` file to exclude sensitive files.

Example `.gitignore`:

```gitignore
.env
*.key
credentials.json
```

## 🎯 Project Goal

The goal of this project is to demonstrate how AI and workflow automation can simplify real estate lead qualification.

By combining AI-based analysis with automated CRM routing, the system reduces manual lead evaluation and helps organize property inquiries more efficiently.

## 🚀 Future Improvements

- Email notifications for newly qualified HOT leads.
- Improved lead qualification prompts and scoring accuracy.
- Enhanced reporting and lead analytics.
- Additional CRM and communication platform integrations.

## 📌 Project Status

\<badge color="success">Completed\</badge>

The core workflow has been implemented and tested for all four lead categories:

- HOT → HubSpot CRM
- WARM → HubSpot CRM
- COLD → HubSpot CRM
- BAD → Google Sheets

## 👨‍💻 Author

**Vishnu S.R.**

Building practical AI automation systems with n8n, AI agents, APIs, and modern AI tools.

---

⭐ If you find this project useful, consider giving the repository a star!
