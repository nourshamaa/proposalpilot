<div align="center">

# 🤖 ProposalPilot

### An agentic lead-to-proposal engine, built on n8n

**Inbound lead → AI research → RAG-grounded proposal → human approval → PDF → CRM → automated nurture**

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-LLM%20%2B%20embeddings-4285F4?logo=googlegemini&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-vector%20DB-000000)
![Tavily](https://img.shields.io/badge/Tavily-web%20research-5A3FFF)
![Odoo](https://img.shields.io/badge/Odoo-CRM-714B67?logo=odoo&logoColor=white)
![HITL](https://img.shields.io/badge/human--in--the--loop-required-success)

</div>

---

## ✨ What it does

A consulting firm gets a discovery form from a prospect. Instead of a consultant spending hours researching the company and writing a proposal, **ProposalPilot**:

1. 🔎 **Researches the prospect** on the web (Tavily) to understand their industry and position.
2. 📚 **Grounds every recommendation** in the firm's own service catalog via RAG (Pinecone + Gemini embeddings), so it can't invent services.
3. ✍️ **Drafts a tailored HTML proposal** with a Gemini-powered AI agent.
4. 🙋 **Pauses for a human.** A consultant approves or rejects the draft from Gmail. A rejection sends their notes back to the agent, which **revises its own draft** and resubmits.
5. 📄 **Renders a polished PDF** (APITemplate.io), drafts the client email, and **logs the lead in Odoo CRM**.
6. 🔁 **Nurtures existing leads automatically**, sending follow-ups at exactly **3, 6 and 9 days** after a lead was created.

> Built as the final project of the ZAKA Agentic AI Bootcamp, as a proof of concept for a fictional firm, *Advisory & Business (A&B)*.

## 🧭 Architecture

```mermaid
flowchart LR
    subgraph IN[" Inbound "]
        WH[/"POST webhook<br/>(header auth)"/] --> VAL{"Required<br/>fields?"}
        VAL -- missing --> E400["400 Bad Request"]
        VAL -- ok --> ROUTE{"lead_type"}
    end

    subgraph GROWTH[" 🌱 Growth path "]
        ROUTE -- growth --> AGENT["🤖 AI Agent<br/>Gemini"]
        AGENT <-. tool .-> TAV["🔎 Tavily<br/>web research"]
        AGENT <-. tool .-> RAG["📚 Pinecone RAG<br/>service catalog"]
        AGENT --> HITL{"🙋 Consultant<br/>approves?"}
        HITL -- "rejected + notes" --> AGENT
        HITL -- approved --> PDF["📄 PDF<br/>APITemplate.io"]
        PDF --> DRAFT["✉️ Gmail draft<br/>to client"]
        DRAFT --> CRM1[("Odoo:<br/>create lead")]
    end

    subgraph NURTURE[" 🔁 Nurture path "]
        CRON(["⏰ Daily schedule"]) --> CRM2[("Odoo:<br/>retrieve leads")]
        ROUTE -- nurture --> CRM2
        CRM2 --> AGE["🧮 Filter: exactly<br/>3 / 6 / 9 days old"]
        AGE --> FUP["✉️ Gmail<br/>follow-up"]
    end
```

## 🛡️ Guardrails

| Guardrail | How |
|---|---|
| **Input validation** | Requests missing `firstname`, `lastname` or `email` are rejected with `400`. |
| **Human-in-the-loop** | No proposal ever reaches a client without a consultant's approval. |
| **Self-correcting loop** | Rejection notes are fed back with the previous draft; the agent edits it rather than starting over. |
| **Grounded output** | The agent may only recommend services found in the RAG catalog. |
| **Strict format** | The system prompt forces clean HTML output, no markdown fences. |

## 🧠 Design decisions

- **One webhook, many lead types.** A `Switch` on `lead_type` routes `growth` and `nurture` through a single authenticated endpoint.
- **Precise follow-up timing in code.** Instead of Odoo's API filters, a small JavaScript node computes each lead's exact age, so follow-ups land at 72h / 144h / 216h.
- **Recursive feedback loop.** The agent sees its previous draft plus the reviewer's notes on each retry, so it converges on what the human wants.

## 🧰 Stack

| Layer | Tool |
|---|---|
| Orchestration | **n8n** |
| Reasoning, generation, embeddings | **Google Gemini** |
| Knowledge base (RAG) | **Pinecone** |
| External research | **Tavily** |
| CRM | **Odoo** |
| Approvals & email | **Gmail API** |
| PDF rendering | **APITemplate.io** |

## 🚀 Run it yourself

1. In n8n, go to **Workflows → Import from file** and choose [`workflow/proposal-pipeline.json`](workflow/proposal-pipeline.json).
2. Create credentials for Gemini, Pinecone, Tavily, Odoo, Gmail (OAuth2), APITemplate.io and a header-auth token for the webhook, then attach them to the matching nodes.
3. Load your service catalog into a Pinecone index and point the **Pinecone Vector Store** node at it.
4. In **Create a pdf**, replace `YOUR_APITEMPLATE_ID` with your own template ID.
5. Activate the workflow and send a test lead (see [`examples/growth-lead.json`](examples/growth-lead.json)):

```bash
curl -X POST "https://<your-n8n>/webhook/lead-webform" \
  -H "Content-Type: application/json" \
  -H "<your-header-name>: <your-token>" \
  -d @examples/growth-lead.json
```

## 📸 Screenshots

### The workflow in n8n

The blue lane is the **nurture path**; the green lane is the **growth path**, with the AI agent, its tools (Gemini, Tavily, Pinecone) and the approval loop.

![ProposalPilot workflow canvas in n8n](docs/screenshots/1797627371153_image.png)

_More screenshots (approval email, sample generated proposal) coming soon._

## 👤 Author

**Nour AlShamaa**, Staff DevOps Engineer and AI consultant · [LinkedIn](https://www.linkedin.com/in/nourshamaa) · [GitHub](https://github.com/nourshamaa)

## 📄 License

[MIT](LICENSE)
