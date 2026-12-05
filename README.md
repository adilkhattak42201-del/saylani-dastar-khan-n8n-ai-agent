<p align="center">
  <img src="banner.svg" width="100%" alt="Saylani Dastar Khan — bilingual AI restaurant agent built with n8n, Groq, WhatsApp and Google Sheets" />
</p>

# Saylani Dastar Khan — AI Restaurant Agent

A bilingual (**English · Roman Urdu · Urdu script**) AI restaurant receptionist and order-management workflow built on **n8n**, **Groq**, **WhatsApp Business Cloud API** and **Google Sheets**.
## Demo Video

<p align="center">
  <a href="saylani-restaurant-demo.mp4">
    <img src="1.png" width="85%" alt="Watch the Saylani Dastar Khan restaurant agent demo" />
  </a>
</p>

<p align="center">
  <a href="saylani-restaurant-demo.mp4"><b>&#9654; Watch the full demo video</b></a>
  &nbsp;&middot;&nbsp; 2 min 42 sec &nbsp;&middot;&nbsp; Bilingual WhatsApp ordering and Google Sheets logging
</p>

## What it does

- Answers menu and price questions from a single system prompt
- Takes orders in natural language and confirms the total
- Logs every order to Google Sheets for the kitchen and admin
- Works on WhatsApp and the n8n web chat
- Understands English, Roman Urdu and Urdu script

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="1.png" alt="Conversation example 1" /></td>
    <td width="50%"><img src="2.png" alt="Conversation example 2" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="3.png" alt="Conversation example 3" /></td>
    <td width="50%"><img src="4.png" alt="Conversation example 4" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="5.png" alt="Conversation example 5" /></td>
    <td width="50%"><img src="sheets.png" alt="Orders logged in Google Sheets" /></td>
  </tr>
</table>

<p align="center"><img src="workflow.png" width="100%" alt="n8n workflow overview" /></p>

## Repository contents

| File | Description |
|---|---|
| `Saylani_Restaurant_Main.json` | n8n workflow — sanitized, add your own credentials |
| `workflow.png` | Workflow overview |
| `1.png` – `5.png` | Conversation examples |
| `sheets.png` | Order log in Google Sheets |

## Tech stack

`n8n` · `Groq (openai/gpt-oss-20b)` · `WhatsApp Business Cloud API` · `Google Sheets API` · `n8n Web Chat`

## Getting started

1. Import `Saylani_Restaurant_Main.json` into n8n.
2. Add credentials for Groq, WhatsApp Business Cloud API and Google Sheets.
3. Update the menu and system prompt inside the agent node.
4. Activate the workflow and connect your WhatsApp number.

> The workflow file is sanitized — no API keys or tokens are included.

## Author

**Muhammad Adil** — AI & Data Science, SZABIST ZABTech, Karachi
[GitHub](https://github.com/adilkhattak42201-del) · [LinkedIn](https://www.linkedin.com/in/muhammad-adil-744b2a35a/) · [Email](mailto:adilkhattak42201@gmail.com)
