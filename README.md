# AI Gmail Email Summarizer Agent

An intelligent AI-powered email assistant built using **n8n**, **Google Gemini**, and the **Gmail API**.

The workflow automatically reads Gmail messages, generates an AI summary, formats it into a professional HTML report, and sends the report back to the user's inbox on a scheduled basis.

---

##  Features

- 📧 Read latest Gmail emails
- 🤖 AI-powered summarization using Google Gemini
- 🎨 Beautiful HTML email reports
- ⏰ Daily automated execution using Schedule Trigger
- 📬 Automatically sends summaries back to Gmail
- 🔐 Secure OAuth2 authentication with Gmail API

---

##  Technologies

- n8n
- Google Gemini API
- Gmail API
- OAuth 2.0
- HTML Email Templates

---

## Implementations

### Workflow

<img width="1917" height="966" alt="workflow" src="https://github.com/user-attachments/assets/955511a4-31c1-4df6-9f01-e2670841db7e" />

### HTML Report

<img width="1901" height="910" alt="html_email_n8n" src="https://github.com/user-attachments/assets/f16dd076-49f3-43d5-a9a1-c9bd80916714" />
<img width="1897" height="902" alt="html_email_n8n1" src="https://github.com/user-attachments/assets/b6dca377-9a5e-40e9-af6d-d3c13704346e" />

### Execution

<img width="1917" height="902" alt="execution_n8n" src="https://github.com/user-attachments/assets/8bf02af8-ea7d-4039-891a-966346539dad" />

---

## Workflow Architecture

Schedule Trigger
↓
Edit Fields
↓
AI Agent
├── Gmail Read Tool
├── Gemini Chat Model
└── Gmail Send Tool

---

## Future Improvements

- AI-based email categorization
- PDF attachment summarization
- Calendar integration
- Priority detection
- Job opportunity tracker
- Groq/OpenAI support

---
