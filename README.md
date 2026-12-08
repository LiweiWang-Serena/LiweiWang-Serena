# Liwei Wang

MS in Computer Software Engineering at Northeastern University (graduating December 2026). I build LLM applications end to end: fine-tuning, retrieval, agents, evaluation, and deployment.

**Open to new-grad software engineering and AI engineering roles.**

## Featured projects

### [ICD-11 coding cascade](https://github.com/LiweiWang-Serena/Adv-Techniques-with-LLM-final)

Maps approximate disease names, such as “LTBI,” to ICD-11 codes with four confidence-gated stages: a LoRA-fine-tuned Qwen2.5-7B, self-consistency, RAG over a disease knowledge base, and a ReAct agent that searches the WHO ICD API. Targeted refinements raised accuracy from 69% to 86% on the 100-input evaluation set. Because refinements were developed after reviewing this set, 86% is an optimistic result and needs validation on fresh data. A Codex agent runs the evaluation on Colab GPUs through an MCP server.

`Python` `LoRA` `RAG` `ReAct` `MCP` `Google Colab`

### [Merchy-AI](https://github.com/LiweiWang-Serena/Merchy-AI)

Seller platform for an e-commerce company, started during my internship at Paul Eagle Auctions and continued independently: inventory and listing tools, Shopify and eBay sync, and a support chatbot developed into a ReAct agent running on a fine-tuned Qwen2.5-7B (LoRA via Unsloth). Listing search runs on pgvector; the app is containerized with Docker, deployed on Kubernetes, and tested in CI with GitHub Actions.

`Python` `Flask` `PostgreSQL` `pgvector` `Docker` `Kubernetes` `GitHub Actions`

### [Healthcare Plan Management API](https://github.com/LiweiWang-Serena/healthcare-plan-management-api)

REST API built with Flask and Redis, with OAuth 2.0 / JWT authentication and ETag-based concurrency control. Benchmarked at 3,400 requests per second with 23 ms p95 latency.

`Python` `Flask` `Redis` `OAuth 2.0` `JWT`

### [Carpooling platform](https://github.com/LiweiWang-Serena/carpooling-platform)

Full-stack ride-sharing app with a React and TypeScript frontend and Google Maps API integration.

`React` `TypeScript` `Next.js` `Google Maps API`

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
