# AI Email Auto-Responder (n8n + OpenRouter)

An AI-powered email automation workflow built using **n8n, Gmail API, and OpenRouter**.

The workflow monitors incoming Gmail messages, extracts email content, sends it to an LLM through OpenRouter, generates a contextual response, and automatically replies to the sender.

## Key Features

- **Gmail Monitoring:** Automatically monitors incoming Gmail messages.
- **Email Content Extraction:** Extracts relevant content from received emails.
- **AI-Powered Responses:** Uses OpenRouter LLMs to generate contextual email replies.
- **Automated Email Replies:** Sends generated responses to the original sender.
- **Low-Code Automation:** Connects services and automates the workflow using n8n.
- **JavaScript Integration:** Uses JavaScript Code nodes where required.

## Technology Stack

| Category | Technology |
|---|---|
| Workflow Automation | n8n |
| Email Integration | Gmail API |
| LLM Integration | OpenRouter API |
| Custom Logic | JavaScript (Code nodes) |

## Workflow Architecture

```text
       Gmail Trigger
             |
             v
    Extract Email Content
             |
             v
    OpenRouter LLM API
             |
             v
    Generate AI Response
             |
             v
       Send Email
```

## How It Works

1. **New Email Received:** The Gmail Trigger detects an incoming message.
2. **Extract Email:** The workflow retrieves the email content.
3. **AI Response Generation:** The extracted content is sent to an LLM through OpenRouter.
4. **Generate Reply:** The LLM produces a contextual response.
5. **Send Automated Reply:** The generated response is sent to the original sender.

## Example Use Cases

- Automated customer support replies.
- Lead response automation.
- Email triage workflows.
- AI-assisted customer service.

## Setup Instructions

1. Install and configure n8n locally.
2. Import the `workflow.json` file into n8n.
3. Configure Gmail credentials.
4. Add your OpenRouter API key.
5. Activate the workflow.

## Future Improvements

- Email classification (Support / Sales / Other).
- Spam filtering.
- Ticket management system integration.
- Slack and CRM integrations.

## Project Highlights

- Integrated Gmail with an external LLM provider.
- Built an automated email response pipeline.
- Connected multiple services using n8n.
- Used JavaScript Code nodes for custom workflow logic.

## Author

**Yeshwanth Aaron**

- GitHub: https://github.com/yaaronn
- Portfolio: https://yaaron.site
- LinkedIn: https://www.linkedin.com/in/yeshwanth-aaron-7441a1205/
