# 🏥 MediBot — RAG Medical Chatbot

An n8n workflow that powers a bilingual (English/Urdu) medical information chatbot with emergency detection, Retrieval-Augmented Generation (RAG), and conversation memory. Built for educational health information based on WHO guidelines and trusted medical sources.

> ⚠️ **Disclaimer:** MediBot is NOT a replacement for professional medical advice. Always consult a licensed healthcare provider for medical decisions.

---

## Features

- ✅ **Emergency detection & safety routing** — instantly redirects life-threatening queries to emergency services
- ✅ **Multilingual support** — auto-detects Urdu script and translates bidirectionally (Urdu ↔ English)
- ✅ **RAG pipeline** — retrieves relevant context from a Pinecone vector store before generating answers
- ✅ **Conversation memory** — retains the last 6 exchanges per session
- ✅ **Query enhancement** — rewrites user questions into optimised medical search queries
- ✅ **Category classification** — tags queries as `emergency`, `mental_health`, `general_health`, `nutrition`, or `chronic_disease`

---

## Tech Stack

| Component | Tool / Service |
|---|---|
| Workflow engine | [n8n](https://n8n.io) |
| LLM (safety check, query enhancement, RAG) | Groq — `llama-3.3-70b-versatile` |
| Vector store | Pinecone |
| Embeddings / final generation | OpenAI GPT-4o |
| Translation | Google Translate API |
| Memory | n8n Buffer Window Memory (window = 6) |
| Chat interface | n8n Chat Trigger (public, web-embedded) |

---

## Workflow Architecture

```
User Message
    │
    ▼
[Detect Language]  ──── Is Urdu? ──── (Translate Urdu→English)
    │                                          │
    └──────────── Merge Language Paths ────────┘
                          │
                          ▼
               [Prepare Emergency Check]
                          │
                          ▼
               [Emergency Safety Check]   ← Groq LLM + Structured Parser
                          │
                  [Extract Emergency Flag]
                          │
               ┌──────────┴──────────┐
           isEmergency            not emergency
               │                       │
      [Emergency Response]    [Enhance Query for Retrieval]
               │                       │
    (Translate if Urdu)       [MediBot RAG Agent]  ← Groq + Pinecone
               │                       │
               │                  [Add Metadata]
               │                       │
               └──── Merge All Response Types ────▶  Final Output
```

---

## Node-by-Node Breakdown

### 1. MediBot Chat (Chat Trigger)
The public-facing chat interface. Displays a welcome message, subtitle, and start button. Sessions are preserved via memory.

### 2. Detect Language
A JavaScript code node that checks the input for Unicode Urdu characters (`\u0600–\u06FF`) and flags the message as Urdu or English.

### 3. Is Urdu? / Merge Language Paths
Routes Urdu messages through a translation step (Google Translate, Urdu → English), then merges both paths back together before processing.

### 4. Emergency Safety Check
Uses the Groq LLM with a structured output parser to classify whether the message contains emergency indicators (chest pain, difficulty breathing, stroke symptoms, unconsciousness, severe bleeding, suicidal thoughts). Returns:
```json
{ "isEmergency": false, "category": "general_health", "confidence": 0.95 }
```

### 5. Is Emergency? → Emergency Response
If an emergency is detected, the workflow skips the RAG pipeline entirely and immediately returns a hardcoded emergency response with Pakistani and international emergency numbers (115, 1122, 911) and the Pakistan Mental Health Helpline (`0317-4288665`). The response is translated back to Urdu if needed.

### 6. Enhance Query for Retrieval
For non-emergency queries, a Groq LLM agent rewrites the user's question into a precise, medically-specific search query (expanding abbreviations, adding terminology) to improve vector retrieval quality.

### 7. MediBot RAG Agent
The core agent. Takes the enhanced query, retrieves relevant chunks from Pinecone, and generates a response following strict rules:
- Answers only from retrieved context
- Never diagnoses conditions
- Never recommends specific prescription medications or dosages
- Always includes a mental health helpline reference for relevant topics
- Always appends: *"Always consult a licensed healthcare professional before making medical decisions."*

### 8. Add Metadata
Enriches the RAG response with session ID, topic category, Urdu flag, and an ISO timestamp.

### 9. Format Final Response / Format Emergency Final
Normalises the output field to `output` for downstream merging. Uses translated text when the original query was in Urdu.

### 10. Merge All Response Types
Combines the emergency and RAG response paths into a single output sent back to the chat interface.

### 11. Conversation Memory
A sliding buffer window of 6 messages, shared between the chat trigger and the RAG agent so MediBot can follow multi-turn conversations.

---

## Setup & Configuration

### Prerequisites
- n8n instance (self-hosted or cloud)
- Groq API key
- OpenAI API key (for GPT-4o and embeddings)
- Pinecone index populated with medical knowledge documents
- Google Translate API key (for Urdu support)

### Steps

1. **Import the workflow** — Upload `MediBot_-_RAG_Medical_Chatbot.json` into your n8n instance via *Workflows → Import*.

2. **Add credentials** — In n8n's credential manager, add:
   - `Groq` → your Groq API key (used by the node named *Groq account 3*)
   - `OpenAI` → your OpenAI API key
   - `Google Translate` → your Google Cloud API key
   - `Pinecone` → your Pinecone API key + index name

3. **Populate the vector store** — Chunk and embed your medical source documents (WHO guidelines, clinical references, etc.) and upsert them into Pinecone. The RAG agent expects top-5 retrieved results.

4. **Activate the workflow** — Toggle the workflow to *Active*. The chat trigger will generate a public webhook URL you can embed in any website.

---

## Emergency Numbers (Hardcoded)

| Service | Number |
|---|---|
| Pakistan Emergency | 115 or 1122 |
| International | 911 |
| Pakistan Mental Health Helpline | 0317-4288665 |

These numbers are baked into the *Emergency Response* node. Update them if deploying in a different region.

---

## Customisation

- **Window memory size** — Change `contextWindowLength` in the *Conversation Memory* node (default: 6 messages).
- **Emergency keywords** — Edit the system prompt in *Emergency Safety Check* to add or remove trigger conditions.
- **Response tone / rules** — Edit the system prompt in *MediBot RAG Agent* to adjust disclaimers, formatting, or citation style.
- **Language support** — Additional languages can be added by duplicating the Urdu detection/translation pattern and adding new IF branches.
- **Vector retrieval** — Adjust the number of results (`top_k`) in the Pinecone tool configuration inside the RAG agent.

---

## Limitations

- MediBot will decline to answer if the retrieved context does not contain relevant information.
- It does not make diagnoses or prescribe medications by design.
- Translation quality depends on the Google Translate API and may not be perfect for highly technical medical terms in Urdu.
- The Pinecone knowledge base must be kept up to date manually; MediBot has no self-updating mechanism.

---

## License

This workflow is provided as-is for educational and informational purposes. Use responsibly and ensure compliance with healthcare data regulations (e.g. HIPAA, PDPA) in your jurisdiction before deploying in a production environment.
