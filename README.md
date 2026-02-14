# 🚀 AI Lead Intake Intelligence System

## 📋 Project Overview
This project demonstrates an **intelligent lead intake system** that leverages AI to automatically classify messages, extract key metadata (Name, Company, Intent), and generate personalized responses. Data is persisted in Google Sheets, providing a real-time CRM-like experience via a modern web portal.



---

## ✨ Key Features
* **🤖 AI Classification:** High-accuracy intent detection (Sales, Support, Spam) using LLMs.
* **📂 Data Extraction:** Automatic entity recognition for names and organizations.
* **✍️ Auto-Response:** Dynamic generation of context-aware replies.
* **📊 Cloud Storage:** Native integration with Google Sheets for data persistence.
* **💻 Modern UI:** A responsive, glassmorphism interface built with Tailwind CSS.

---

## 📺 Demo

### 1. User Interface (UI)
The clean, industrial-themed web interface provides a seamless experience for submitting and viewing lead classifications.

**Web interface:**
![UI Web interface](assets/webform.png) 

**n8n interface:**
![UI n8n interface](assets/n8n.png) 

**Google sheet interface:**
![UI google sheet interface](assets/googlesheet.png) 

### 2. n8n Workflow Execution
The n8n workflow processes the lead end-to-end. Each green checkmark indicates a successful step.


---

## 🛠 Technical Implementation

### n8n Workflow
The system uses a sequential pipeline to ensure data integrity:
1. **Webhook:** Entry point for raw lead data.
2. **AI Agent:** Classification and entity extraction.
3. **Format Data (JS):** Normalizes JSON and adds metadata.
4. **Google Sheets:** Appends row to the cloud ledger.
5. **Webhook Response:** Returns final data to the UI.


## 🛠️ Setup and Installation

### 1. n8n Workflow Configuration
* **Import:** Download the `workflow.json` from this repository and import it into your n8n instance.
* **AI Credentials:** * Open the **AI Agent** node.
    * Add your API keys (OpenAI, Anthropic, or Ollama).
* **Google Sheets Integration:** * Create a Google Sheet with headers: `Name`, `Company`, `Intent`, `Reply`, `Date`.
    * Authenticate your Google account in the **Google Sheets** node.
    * Select your spreadsheet and sheet name.
* **Activation:** Toggle the workflow to **Active** (Top right).

### 2. Web Interface Setup
* **Download:** Save the `index.html` provided in this repo to your local machine.
* **Update Webhook:** * Copy the **Production Webhook URL** from your n8n Webhook node.
    * Update line 67 in `index.html`: 
    ```javascript
    const webhookUrl = 'YOUR_PRODUCTION_WEBHOOK_URL_HERE';
    ```
* **Launch:** Open `index.html` in any modern web browser.


## 🧠 Technical Challenges & Solutions

| Challenge | Solution |
| :--- | :--- |
| **Localhost Isolation** | Migrated from local MySQL to **Google Sheets API** to allow cloud-to-cloud connectivity without needing a complex VPN/Tunnel. |
| **Data Consistency** | Implemented a **JavaScript Code Node** to standardize AI outputs (handling JSON parsing errors and case-sensitivity). |
| **Race Conditions** | Sequenced nodes so the **Webhook Response** only triggers *after* the database confirmation is received, preventing "undefined" errors on the UI. |

---

## 🔮 Future Enhancements
* **Multi-Channel Support:** Add WhatsApp and Email triggers.
* **CRM Sync:** Push "Hot Leads" directly into Salesforce or HubSpot.
* **Auto-Responder:** Integrate an email node to send the generated `Reply` back to the customer instantly.

---

## 📜 License
Distributed under the MIT License. See `LICENSE` for more information.