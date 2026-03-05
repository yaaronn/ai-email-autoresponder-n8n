AI Email Auto-Responder (n8n + OpenRouter)
Overview

This project demonstrates an AI-powered email automation workflow built using n8n.
The system monitors incoming Gmail messages, sends the email content to an LLM via OpenRouter, generates a contextual response, and automatically replies to the sender.

Workflow Architecture

Gmail Trigger → Extract Email → AI Reply Generation → Send Email

Features

• Automatically monitors Gmail inbox
• Generates intelligent responses using LLMs
• Sends automated replies to incoming emails
• Built using low-code automation (n8n)

---Technologies Used
n8n
Gmail API
OpenRouter LLM API
JavaScript (Code nodes)

---Example Automation Flow
New email received
Email content extracted
AI generates contextual response
Automated reply sent to sender

---Use Cases
Automated support replies
Lead response automation
Email triage systems
Customer service assistants
---Setup
Install n8n locally
Import workflow.json
Add Gmail credentials
Add OpenRouter API key
Activate the workflow
---Future Improvements
Email classification (Support / Sales / Other)
Spam filtering

Ticket system integration

Slack/CRM integration
