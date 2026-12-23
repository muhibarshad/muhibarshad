<p align="center">
  <img src="./assets/header.svg" alt="Muhib Arshad, AI Engineer building secure, cost-optimized AI agents" width="100%">
</p>

<h3 align="center">I build AI agents that do real work: safely, cheaply, and in production.</h3>

<p align="center">
  <a href="https://muhibarshad.xyz/"><img src="https://img.shields.io/badge/Portfolio-0d1b3d?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/muhibarshad"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://medium.com/@muhibarshad"><img src="https://img.shields.io/badge/Medium-111111?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://muhibarshad.vercel.app"><img src="https://img.shields.io/badge/Docs-2563eb?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Docs"></a>
  <a href="mailto:muhibarshad123@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

### ⚡ What I build

Most AI demos stop at a chat box. I build the part after that: agents that **plan, retrieve, call tools, check their own work and stay inside a budget**, wrapped in the backend, UI, auth and tracing that make them safe to put in front of real users.

```yaml
building:
  - multi-agent workflows that plan, act and hand off to each other
  - RAG over crawled docs, files and databases (hybrid search + pgvector)
  - vision and voice agents streamed live to the browser
principles:
  secure:     least-privilege tools, auth on every service, no secrets in code
  cheap:      cache, route and right-size models so token bills stay small
  observable: every agent step traced, measured and replayable
going_deeper: [evals, tool-use reliability, MCP, model routing, ML math]
based_in: Lahore, Pakistan
```

### 🧠 How my agents work

```mermaid
flowchart LR
    U([User / trigger]) --> P[Planner]
    P --> R[(Retrieval<br/>pgvector + hybrid search)]
    P --> T{{Guarded tools<br/>APIs · DB · browser}}
    R --> A[Act + reason]
    T --> A
    A --> C{Check:<br/>guardrails + budget}
    C -- retry --> P
    C -- pass --> O([Answer / action])
    A -. traces .-> L[(Langfuse)]
```

---

### 🚀 Featured builds

<table>
<tr>
<td valign="top" width="50%">

#### [AI Agency OS](https://github.com/muhibarshad/Agentic-Workflows)
A multi-service AI platform: crawls documentation sites and answers questions over them, plus a vision service that runs **live camera object detection over WebSocket**. Background workers, ticket-based auth and full tracing.

`FastAPI` `LlamaIndex` `pgvector` `Redis/ARQ` `Langfuse` `Next.js`

</td>
<td valign="top" width="50%">

#### [OS Soul](https://github.com/muhibarshad/OS-SOUL)
Teleports a Linux dev machine to another one. Packages, dotfiles and desktop settings become **content-addressed snapshots synced through git**, secrets sealed in an encrypted vault, with a live dashboard.

`Rust` `Argon2id` `XChaCha20-Poly1305` `WebSocket` `Next.js`

</td>
</tr>
<tr>
<td valign="top" width="50%">

#### [Business Intelligence Agent](https://github.com/muhibarshad/biz-intel-agent)
Talk to your company database in plain English. The agent **researches companies, embeds them and manages records through tool calls** instead of SQL.

`LangChain` `OpenAI` `PostgreSQL + pgvector` `Prisma` `Zod`

</td>
<td valign="top" width="50%">

#### [Commerce Engine](https://github.com/muhibarshad/commerce-engine)
Full-stack store with a visual chart builder, theme engine, **abandoned-cart recovery** and payments through Stripe, JazzCash and EasyPaisa.

`Next.js` `Express` `TypeScript` `Prisma` `PostgreSQL`

</td>
</tr>
<tr>
<td valign="top" width="50%">

#### [tafrigh](https://github.com/muhibarshad/tafrigh)
Reel in, transcript out. Turns Instagram, YouTube, TikTok and X videos into timestamped transcripts **entirely on your own machine**: no API keys, no uploads.

`Whisper` `Ollama` `yt-dlp` `Bash`

</td>
<td valign="top" width="50%">

#### [Document AI Assistant](https://github.com/muhibarshad/Document-AI-Assistant)
Chat with your PDFs, Word files and text files. A RAG pipeline that **parses, embeds and retrieves before it answers**.

`LangChain` `OpenAI` `pgvector` `Prisma` `TypeScript`

</td>
</tr>
</table>

### 🧪 In the lab

| Project | What it does |
|---|---|
| **Shanakht** | Early warning for fake government websites and scam SMS in Punjab, built on public data: a domain radar, page and SMS checks, and an evidence agent behind a dashboard. |
| **Saans** | Real-time PM2.5 and AQI forecaster for Lahore and Punjab, with ML models, an agent, an API and a web app. |
| **Sakina** | An Islamic prayer companion with a backend, a web beta and an Android app. |
| **Agent Lab** | 20 agentic AI projects in one monorepo, one pattern at a time. |
| **Impact Lab** | An automated daily research loop that finds a real problem people face and drafts a solution. |

<sub>Private for now. Ask me for a walkthrough.</sub>

---

### 🛠️ Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,nodejs,fastapi,nextjs,react,postgres,mongodb,redis,docker,aws,vercel,rust,pytorch,tensorflow&perline=15" alt="Python, TypeScript, Node.js, FastAPI, Next.js, React, PostgreSQL, MongoDB, Redis, Docker, AWS, Vercel, Rust, PyTorch, TensorFlow">
</p>

<p align="center">
  <b>Agents and LLMs:</b> LangChain · LangGraph · LlamaIndex · OpenAI · Anthropic · Whisper · ElevenLabs · Langfuse
</p>

---

<p align="center">
  <sub>B.S. Software Engineering, University of the Punjab (2021–2025) · Aspire Institute Leadership Training (2024)</sub>
</p>
