# Hi, I’m Alex Njoroge 👋

### Agentic AI & LLM Infrastructure Engineer | Software Development Engineer

I build AI agents, RAG systems and self-hosted model services, from GPU workers to the web apps on top of them. Based in Nairobi, Kenya 🇰🇪

[Portfolio](https://alexnjorogewebsite.vercel.app)

---

## 🚀 Featured Projects

### 🔎 Fynd: AI Lead Generation Agent
[Live Demo](https://fynd-agent.vercel.app/sign-in) · [Code](https://github.com/al3xiy/fynd)

<a href="https://fynd-agent.vercel.app/sign-in">
  <img src="screenshots/fynd.png" alt="Fynd landing page" width="700">
</a>

An AI employee that autonomously finds potential customers online.

- Discovers leads using web search and scraping tools
- Lets you analyse, contact and convert leads into paying customers
- Model access through OpenRouter and Groq

### 🎙️ Kenyan Conversational AI Engine
[Live Demo](https://kenyanconversationalaiengine.vercel.app/) · [Code](https://github.com/AlexNjoroge01/Kenyan-Conversational-AI-Engine)

<a href="https://kenyanconversationalaiengine.vercel.app/">
  <img src="screenshots/kenyan-ai.png" alt="Kenyan Conversational AI Engine landing page" width="700">
</a>

Speech-to-text, chat and text-to-speech APIs tuned for Kenyan English, Kiswahili and code-switching.

- Self-hosted **Qwen3.5-4B** and **Sauti V2** (Chatterbox + LoRA) on a FastAPI worker across dual NVIDIA T4s, one model per GPU
- GPU tuning: fp16 vs fp32 trade-offs, an 8K context cap sized to VRAM, latency and real-time factor measurement, graceful CUDA out-of-memory handling
- Reproducible deployments: pinned torch, CUDA, transformers and PEFT versions, pinned model revisions and a manifest-verified weights cache
- Traced cut-off speech to a repetition guard in the model library, fixed it, and added checks so the worker refuses to serve the wrong model
- OpenAI-compatible endpoints, health and readiness checks, Docker Compose and a mocked-provider test suite

### ⚖️ Sheria Bot: Kenyan Legal RAG Assistant
[Live Demo](https://sheriabotke.vercel.app/) · [Code](https://github.com/AlexNjoroge01/Sheria-Bot)

<a href="https://sheriabotke.vercel.app/">
  <img src="screenshots/sheria-bot.png" alt="Sheria Bot landing page" width="700">
</a>

Answers legal questions grounded in the Constitution, Traffic Act, National Police Service Act and related statutes.

- End-to-end pipeline: section-aware chunking, embeddings, pgvector retrieval, grounded generation and citations
- Hallucination control: a calibrated similarity threshold, a refusal path when nothing grounds the answer, and a retrieval spot-check CLI
- Reliable output: JSON-schema structured responses validated with Zod, model fallback chain and streaming

### 📰 Openheim: AI News Agent
[Live Demo](https://openheim.vercel.app) · [Code](https://github.com/al3xiy/openheim)

<a href="https://openheim.vercel.app">
  <img src="screenshots/openheim.png" alt="Openheim landing page" width="700">
</a>

Finds relevant software engineering, AI and tech news from the last 48 hours and sends a report every morning at 7 AM.

- Covers tech companies, software trends and new developer tools
- Full agent execution loop: orchestrator, reasoning and tools such as web search

---

## 🛠️ Tech Stack

**Languages**

[![JavaScript, TypeScript, Python](https://skillicons.dev/icons?i=js,ts,py)](https://skillicons.dev)

**Frameworks**

[![Next.js, React, Electron, FastAPI, Django, Express](https://skillicons.dev/icons?i=nextjs,react,electron,fastapi,django,express)](https://skillicons.dev)

**Tools**

[![Docker, Postman, Linux](https://skillicons.dev/icons?i=docker,postman,linux)](https://skillicons.dev)

---

## 🌱 Currently Learning

Machine learning: training, fine-tuning and going deeper into how models work.
