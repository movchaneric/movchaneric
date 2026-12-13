## Hi, I'm Eric 👋

Software Engineer with a B.Sc. in Computer Science, based in Tel Aviv 🇮🇱,
building LLM applications end to end in TypeScript: LangGraph workflows with
human-in-the-loop review, RAG agents with cited answers, and the evals,
tracing, and CI/CD that keep them reliable.

---

**Stack:**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=20232A)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

---

## AI Projects

- 📝 **[Resume AI](https://github.com/movchaneric/resumeai)** —
  Tailors a CV to a specific job description without inventing facts. A
  LangGraph workflow extracts, scores, tailors, and fact-checks each change,
  pausing for the user to answer questions and review the edits. Postgres
  checkpoints let runs resume after a crash, progress streams live over SSE,
  and the result exports as a one-page PDF or DOCX.
  *LangGraph · OpenAI · Express · Prisma · React*
- 📄 **[Policy Agent](https://github.com/movchaneric/policy_agent_vecdb)** —
  RAG chat agent over your own documents, with expandable citations. It decides
  per message whether to search the knowledge base, and keeps conversation
  memory server-side. Includes faithfulness evals on Phoenix traces and
  GitHub Actions deploys to Render and Cloudflare Workers.
  *LangChain · MongoDB Atlas Vector Search · Express · Next.js*
- 🔎 **[Search Tool + Light RAG](https://github.com/movchaneric/Langchain-search-tool)** —
  Two pipelines side by side: a router that answers directly or searches the
  web and cites its sources, and an in-memory RAG knowledge base for grounded
  questions. OpenAPI docs and flow diagrams included.
  *LangChain · Tavily · Express · Next.js*

## Claude Code Tooling

- 🏭 **Software Factory** 🚧 *building now* —
  A Claude Code plugin designed to take a GitHub issue to a pull request through
  isolated, short-lived agent steps. Agents do the work, scripts enforce the
  rules, and only a human can merge.
  - **Built:** issue intake with risk rating, spec writing, a builder agent
    working in its own git worktree, a gate that runs the repo's own checks,
    and a live read-only dashboard.
  - **Next:** the first full end-to-end run, then every step in its own
    Kubernetes pod, automated reviews, and a final approver agent.
- 🧰 **claude-skills** *(private repo)* —
  My personal Claude Code plugin of skills and hooks. A hook tracks context
  usage and, past a set threshold, triggers a skill that writes a handover
  file, so a fresh session can pick up where the last one stopped.

---

## What I'm Doing

- 💻 ![Software Engineer](https://img.shields.io/badge/Software_Engineer-Full_Stack_%26_Backend-4285F4?style=flat&logo=googlechrome&logoColor=white) — building backend systems, distributed messaging, and full-stack apps
- 🎓 ![B.Sc. Computer Science](https://img.shields.io/badge/B.Sc.-Computer_Science-B3A369?style=flat&logo=googlescholar&logoColor=white)
- 🤖 ![AI](https://img.shields.io/badge/Building-AI_Agent_Systems-10A37F?style=flat&logo=openai&logoColor=white) — LangGraph workflows, RAG agents, evals, and tracing

---

[![GitHub Streak](https://streak-stats.demolab.com?user=movchaneric&theme=dark&hide_border=true)](https://github.com/movchaneric)
