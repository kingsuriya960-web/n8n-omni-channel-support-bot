# Setup & Credential Guide: n8n Unified Omni-Channel AI Support Agent Workflow

This document details all required API keys, environment variables, and authentication configurations needed to run this n8n automation.

## 🗝️ Required Credentials

| Service / API | Environment Variable / Credential Name | Description |
| :--- | :--- | :--- |
| **PINECONE** | `PINECONE_API_KEY` | Pinecone API key for knowledge base search. |
| **OPENAI** | `OPENAI_API_KEY` | OpenAI key for RAG response generation. |
| **ZENDESK** | `ZENDESK_API_TOKEN` | Zendesk API Token for escalation ticket creation. |
| **WHATSAPP** | `WHATSAPP_CLOUD_API_TOKEN` | Meta WhatsApp Cloud API Token. |
| **TELEGRAM** | `TELEGRAM_BOT_TOKEN` | Telegram Bot Token. |

---

## ⚙️ Step-by-Step Configuration

1. **Create API Keys**: Obtain credentials for each service listed above.
2. **Add Credentials in n8n**:
   - Go to **Credentials** in n8n.
   - Add new credentials matching the service types.
3. **Testing**:
   - Execute each node individually to verify payload responses.
   - Trigger the workflow via test payload.
