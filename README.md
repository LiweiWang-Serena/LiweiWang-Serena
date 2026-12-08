# Liwei Wang

MS in Computer Software Engineering at Northeastern University (graduating December 2026). I build LLM applications end to end: fine-tuning, retrieval, agents, evaluation, and deployment.

**Open to new-grad software engineering and AI engineering roles.**

## ✨ Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <p align="center"><a href="https://github.com/LiweiWang-Serena/Adv-Techniques-with-LLM-final"><img src="https://img.shields.io/badge/%F0%9F%A7%A0_ICD--11_Coding_Cascade-OPEN-4b2a24?style=for-the-badge&labelColor=4b2a24&logo=github&logoColor=ff5b45" alt="ICD-11 coding cascade project"></a></p>
      <p>Maps approximate disease names, such as “LTBI,” to ICD-11 codes with four confidence-gated stages: a LoRA-fine-tuned Qwen2.5-7B, self-consistency, RAG over a disease knowledge base, and a ReAct agent that searches the WHO ICD API. Targeted refinements raised accuracy from 69% to 86% on the 100-input evaluation set. Because refinements were developed after reviewing this set, 86% is an optimistic result and needs validation on fresh data. A Codex agent runs the evaluation on Colab GPUs through an MCP server.</p>
      <p><code>Python</code> <code>LoRA</code> <code>RAG</code> <code>ReAct</code> <code>MCP</code> <code>Google Colab</code></p>
    </td>
    <td width="50%" valign="top">
      <p align="center"><a href="https://github.com/LiweiWang-Serena/Merchy-AI"><img src="https://img.shields.io/badge/%F0%9F%9B%8D%EF%B8%8F_Merchy--AI-OPEN-4b2a24?style=for-the-badge&labelColor=4b2a24&logo=github&logoColor=ff5b45" alt="Merchy-AI project"></a></p>
      <p>Seller platform for an e-commerce company, started during my internship at Paul Eagle Auctions and continued independently: inventory and listing tools, Shopify and eBay sync, and a support chatbot developed into a ReAct agent running on a fine-tuned Qwen2.5-7B (LoRA via Unsloth). Listing search runs on pgvector; the app is containerized with Docker, deployed on Kubernetes, and tested in CI with GitHub Actions.</p>
      <p><code>Python</code> <code>Flask</code> <code>PostgreSQL</code> <code>pgvector</code> <code>Docker</code> <code>Kubernetes</code> <code>GitHub Actions</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p align="center"><a href="https://github.com/LiweiWang-Serena/healthcare-plan-management-api"><img src="https://img.shields.io/badge/%F0%9F%8F%A5_Healthcare_Plan_API-OPEN-4b2a24?style=for-the-badge&labelColor=4b2a24&logo=github&logoColor=ff5b45" alt="Healthcare Plan Management API project"></a></p>
      <p>REST API built with Flask and Redis, with OAuth 2.0 / JWT authentication and ETag-based concurrency control. Benchmarked at 3,400 requests per second with 23 ms p95 latency.</p>
      <p><code>Python</code> <code>Flask</code> <code>Redis</code> <code>OAuth 2.0</code> <code>JWT</code></p>
    </td>
    <td width="50%" valign="top">
      <p align="center"><a href="https://github.com/LiweiWang-Serena/carpooling-platform"><img src="https://img.shields.io/badge/%F0%9F%9A%97_Carpooling_Platform-OPEN-4b2a24?style=for-the-badge&labelColor=4b2a24&logo=github&logoColor=ff5b45" alt="Carpooling platform project"></a></p>
      <p>Full-stack ride-sharing app with a React and TypeScript frontend and Google Maps API integration.</p>
      <p><code>React</code> <code>TypeScript</code> <code>Next.js</code> <code>Google Maps API</code></p>
    </td>
  </tr>
</table>

## Architecture flows

### ICD-11 coding cascade

```mermaid
flowchart LR
    A["Approximate disease name"] --> B["LoRA fine-tuned Qwen2.5-7B"]
    B --> C["Self-consistency: 5 sampled answers"]
    C --> D{"At least 4 agree and code exists?"}
    D -- Yes --> Z["ICD-11 code"]
    D -- No --> E["RAG over disease knowledge base"]
    E --> F{"Code found and name similar?"}
    F -- Yes --> Z
    F -- No --> G["ReAct agent: WHO ICD API search"]
    G --> H{"Code appears in tool result?"}
    H -- Yes --> Z
    H -- No --> I["Best remaining candidate: fallback"]
    I --> Z
    J["Codex evaluation agent"] --> K["MCP server"] --> L["Google Colab GPU"]
```

### Merchy-AI

```mermaid
flowchart LR
    Seller --> App["Flask seller platform"]
    App --> Ops["Inventory and listing tools"]
    Ops --> Sync["Shopify and eBay sync"]
    App --> Chat["Support chatbot / ReAct agent"]
    Chat --> Model["Fine-tuned Qwen2.5-7B<br/>LoRA via Unsloth"]
    App --> Search["Listing search"]
    Search --> DB["PostgreSQL + pgvector"]
    CI["GitHub Actions CI"] --> Test["Tests"] --> Image["Docker container"] --> Deploy["Kubernetes deployment"]
```

### Healthcare Plan Management API

```mermaid
flowchart LR
    Client --> Auth["OAuth 2.0 / JWT authentication"]
    Auth --> API["Flask REST API"]
    API <--> Redis
    Client <-->|"ETag concurrency control"| API
    API --> Result["API response"]
    Note["Benchmark: 3,400 req/s<br/>23 ms p95"] -.-> API
```

### Carpooling platform

```mermaid
flowchart LR
    Rider --> UI["Next.js frontend<br/>React + TypeScript"]
    UI <--> Maps["Google Maps API integration"]
    UI --> Rides["Ride-sharing app"]
```

### More projects

- [PawPal+](https://github.com/studyinghardfoever/applied-ai-system-project-PawPal-): agentic pet-care assistant using Gemini function calling across seven tools, with session state shared between the AI chat and Streamlit forms, rate-limit retries, and a cap on tool steps.
- [DocuBot](https://github.com/LiweiWang-Serena/ai110-module4tinker-docubot-starter): retrieval-augmented question answering over documents.

## Tech stack

- **Languages:** Python, TypeScript, JavaScript, SQL
- **LLM and AI:** LoRA fine-tuning (Unsloth), RAG, ReAct agents, MCP, self-consistency, evaluation
- **Backend and data:** Flask, PostgreSQL, pgvector, Redis, Elasticsearch
- **Frontend:** React, Next.js, Tailwind CSS
- **DevOps:** Docker, Kubernetes, GitHub Actions
- **Testing:** pytest, Postman, ApacheBench

## Background

Before moving into software, I was a sales manager at Lexus in China, leading a 20-person team.
