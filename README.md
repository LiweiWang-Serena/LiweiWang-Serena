# Liwei Wang

MS in Computer Software Engineering at Northeastern University (graduating December 2026). I build LLM applications end to end: fine-tuning, retrieval, agents, evaluation, and deployment.

**Open to new-grad software engineering and AI engineering roles.**

## ✨ Featured projects

### <a href="https://github.com/LiweiWang-Serena/Adv-Techniques-with-LLM-final"><img src="https://img.shields.io/badge/%F0%9F%A7%A0_ICD--11_Coding_Cascade-OPEN-4b2a24?style=for-the-badge&labelColor=4b2a24&logo=github&logoColor=ff5b45" alt="ICD-11 coding cascade project"></a>

Maps approximate disease names, such as “LTBI,” to ICD-11 codes with four confidence-gated stages: a LoRA-fine-tuned Qwen2.5-7B, self-consistency, RAG over a disease knowledge base, and a ReAct agent that searches the WHO ICD API. Targeted refinements raised accuracy from 69% to 86% on the 100-input evaluation set. Because refinements were developed after reviewing this set, 86% is an optimistic result and needs validation on fresh data. A Codex agent runs the evaluation on Colab GPUs through an MCP server.

`Python` `LoRA` `RAG` `ReAct` `MCP` `Google Colab`

<img src="https://raw.githubusercontent.com/LiweiWang-Serena/LiweiWang-Serena/main/assets/icd11-cascade.svg" alt="ICD-11 coding cascade architecture flow" width="100%" />

---

### <a href="https://github.com/LiweiWang-Serena/Merchy-AI"><img src="https://img.shields.io/badge/%F0%9F%9B%8D%EF%B8%8F_Merchy--AI-OPEN-4b2a24?style=for-the-badge&labelColor=4b2a24&logo=github&logoColor=ff5b45" alt="Merchy-AI project"></a>

Seller platform for an e-commerce company, started during my internship at Paul Eagle Auctions and continued independently: inventory and listing tools, Shopify and eBay sync, and a support chatbot developed into a ReAct agent running on a fine-tuned Qwen2.5-7B (LoRA via Unsloth). Listing search runs on pgvector; the app is containerized with Docker, deployed on Kubernetes, and tested in CI with GitHub Actions.

`Python` `Flask` `PostgreSQL` `pgvector` `Docker` `Kubernetes` `GitHub Actions`

<img src="https://raw.githubusercontent.com/LiweiWang-Serena/LiweiWang-Serena/main/assets/merchy-ai.svg" alt="Merchy-AI architecture flow" width="100%" />

---

### <a href="https://github.com/LiweiWang-Serena/healthcare-plan-management-api"><img src="https://img.shields.io/badge/%F0%9F%8F%A5_Healthcare_Plan_API-OPEN-4b2a24?style=for-the-badge&labelColor=4b2a24&logo=github&logoColor=ff5b45" alt="Healthcare Plan Management API project"></a>

REST API built with Flask and Redis, with OAuth 2.0 / JWT authentication and ETag-based concurrency control. Benchmarked at 3,400 requests per second with 23 ms p95 latency.

`Python` `Flask` `Redis` `OAuth 2.0` `JWT`

<img src="https://raw.githubusercontent.com/LiweiWang-Serena/LiweiWang-Serena/main/assets/healthcare-api.svg" alt="Healthcare Plan API architecture flow" width="100%" />

---

### <a href="https://github.com/LiweiWang-Serena/carpooling-platform"><img src="https://img.shields.io/badge/%F0%9F%9A%97_Carpooling_Platform-OPEN-4b2a24?style=for-the-badge&labelColor=4b2a24&logo=github&logoColor=ff5b45" alt="Carpooling platform project"></a>

Full-stack ride-sharing app with a React and TypeScript frontend and Google Maps API integration.

`React` `TypeScript` `Next.js` `Google Maps API`

<img src="https://raw.githubusercontent.com/LiweiWang-Serena/LiweiWang-Serena/main/assets/carpooling-platform.svg" alt="Carpooling platform architecture flow" width="100%" />

## 🧩 Featured algorithms

### <a href="https://github.com/LiweiWang-Serena/code/tree/main/Data%20Structures%20%26%20Algorithms"><img src="https://img.shields.io/badge/%F0%9F%A7%A9_Data_Structures_%26_Algorithms-OPEN-4b2a24?style=for-the-badge&labelColor=4b2a24&logo=github&logoColor=ff5b45" alt="Data Structures and Algorithms solutions"></a>

300 problem folders with NeetCode interview solutions, covering arrays and hash maps, two pointers, sliding windows, stacks, binary search, linked lists, trees, heaps, graphs, intervals, greedy methods, and backtracking.

`Algorithms` `Data Structures` `NeetCode` `Problem Solving`



### More projects

- [Diet and Fitness Tracker](https://github.com/LiweiWang-Serena/Diet-and-Fitness-Tracker): Java app for tracking nutrition and activity.
- [PawPal+](https://github.com/studyinghardfoever/applied-ai-system-project-PawPal-): agentic pet-care assistant using Gemini function calling across seven tools, with session state shared between the AI chat and Streamlit forms, rate-limit retries, and a cap on tool steps.
- [DocuBot](https://github.com/LiweiWang-Serena/ai110-module4tinker-docubot-starter): retrieval-augmented question answering over documents.

## Tech stack

- **Languages:** Python, TypeScript, JavaScript, Java, SQL
- **LLM and AI:** LoRA fine-tuning (Unsloth), RAG, ReAct agents, MCP, self-consistency, evaluation
- **Backend and data:** Flask, PostgreSQL, pgvector, Redis, Elasticsearch, Apache Kafka
- **Frontend:** React, Next.js, Tailwind CSS
- **DevOps:** Docker, Kubernetes, GitHub Actions
- **Testing:** pytest, Postman, ApacheBench

## Background

Before moving into software, I was a sales manager at Lexus in China, leading a 20-person team.
