# Saylani Dastar Khan — AI Restaurant Agent (n8n + Groq + WhatsApp + Google Sheets)

A bilingual (English, Roman Urdu, Urdu script) AI Restaurant Receptionist and Order Management workflow built on **n8n**, **Groq (`openai/gpt-oss-20b`)**, **WhatsApp Business Cloud API**, **n8n Web Chat**, and **Google Sheets**.

## Repository Structure

```text
.
├── workflows/
│   ├── Saylani_Restaurant_Main.json      # Sanitized main customer agent workflow
│   └── Saylani_Restaurant_Admin.json     # Optional admin & error-monitoring workflow
├── prompts/
│   └── Saylani_Restaurant_System_Prompt.txt
├── frontend/
│   └── Saylani_Restaurant_Web_Chat.html  # Standalone branded web chat UI
├── .gitignore
└── README.md