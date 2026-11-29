<picture>
  <source media="(max-width: 640px)" srcset="./assets/hero-mobile.webp">
  <img src="./assets/hero-banner.webp" width="100%" alt="Denis Petruk — Full-Stack Developer focused on Applied AI">
</picture>

# Full-Stack Developer | Applied AI Engineering

**LLM Systems / Agentic AI / Intelligent Automation**

Toronto, Canada · Crowe Audit KZ · Open to AI engineering opportunities

I’m Denis. I build software around the parts of a problem that need a language model. At Whoock, I put an OpenAI integration behind a production API and validated its responses before the app used them. In my own projects, I build local agents that can pause when the evidence for a decision runs out.

[Selected projects](#user-content-intelligence-systems) · [Agent architecture](#user-content-agentic-architecture) · [Contact on LinkedIn](https://www.linkedin.com/in/denis-petruk/)

## Intelligence systems

### Autonomous Job Intelligence
Job postings often list several ways to meet a requirement. I built a local workflow that extracts those alternatives, compares them with a candidate’s profile, and flags unresolved qualifications for review. It ranks supporting experience before drafting a résumé, then checks the draft for unsupported skills and numbers.

**Python · LangGraph · Ollama · Pydantic** | Local project

### MindClick
I trained a PyTorch LSTM to estimate burnout risk from sequences of keyboard and mouse activity, then served its predictions through an API. In my project evaluation, overall accuracy was about 95%, while recall for the burnout-risk class was about 60%. The model missed roughly four in ten examples in the class it was built to detect.

**Python · PyTorch · LSTM** | Research project

### Admitted
I built a Pandas ETL pipeline to match student profiles with program requirements. A weighted score explains each recommendation factor by factor. Malformed records and low-confidence matches go to a human reviewer.

**Python · Pandas · Yandex Cloud** | Data engineering project

### LangChain Semantic Router
I built a two-step local router. Mistral Nemo classifies a question, then a LangChain branch sends the original question to an algorithms prompt, a design prompt, or a general fallback. The same model handles all three paths.

**Python · LangChain · Ollama** | [Read the router](https://github.com/denis-petruk/langchain-semantic-router/blob/main/main.py)

### MuscleCuties
I modeled planned workouts and completed sessions separately so the next plan can reflect what actually happened. Rules use schedule and recovery inputs to personalize the plan. The backend records write results in PostgreSQL so a retried command can reuse its first result.

**C# · ASP.NET Core · EF Core · PostgreSQL** | [Explore the backend and tests](https://github.com/denis-petruk/MuscleCuties)

## Model arsenal

| Where I use it | Models and engineering choices |
| --- | --- |
| Production | **OpenAI API** for cloud inference. I designed the prompt contract, parsed the response, and validated it at the API boundary. |
| Personal projects | **Ollama** for local inference. My job workflow is configured for **Qwen** extraction and drafting. My router uses **Mistral Nemo** to choose a prompt by intent. |
| Development tools | **Claude Code** from Anthropic for coding workflows with project instructions and MCP tooling. |
| Exploring | **Claude API**, **Gemini** (Google), **DeepSeek**, and **Kimi** (Moonshot AI). I’m interested in how well each follows a tool schema and how model choice changes latency and token use. |

## Agentic architecture

![Representative architecture. A request enters an orchestrator, which calls tools or models. Validation routes output to a result or human review.](./assets/agentic-architecture.svg)

*Representative architecture for a tool-using application.*

In my job workflow, **LangGraph** keeps track of the current step and can interrupt for a human decision. **MCP** exposes tools, **Pydantic** checks extracted records, and Python rules decide which qualifications still need evidence. In the semantic router, **LangChain** preserves the original question when it selects a branch.

## Knowledge and retrieval systems

Today I rank candidate experience against job requirements with explicit weights. I can trace a selected item back to the source profile.

**My next retrieval experiment** is a RAG pipeline in PostgreSQL with pgvector. I want to compare keyword, embedding-based semantic, and hybrid search on the same questions, then measure what chunking, metadata filters, and reranking add under a fixed context budget.

## Engineering stack

<img src="./assets/engineering-stack.svg" width="480" alt="Python, PostgreSQL, Docker, and GitHub Actions">

| Domain | Experience |
| --- | --- |
| Languages | Python, SQL, TypeScript, C#, JavaScript |
| API and service development | Python microservices, REST APIs, FastAPI, Flask, Pydantic |
| ML and data | PyTorch sequence classification, model evaluation, Pandas ETL |
| Persistence | PostgreSQL, SQLite, SQL Server, relational schema design |
| Cloud and delivery | Azure microservices, Docker, Git, CI/CD. Project work with AWS Lambda, API Gateway, CloudFormation, and GitHub Actions. |
| Supporting application work | React, ASP.NET Core, .NET MAUI, EF Core |

I’m learning **NumPy and scikit-learn** to build baselines and compare model performance.

## Reliability protocol / LLMOps

- **In production** I validated structured responses, retried failed upstream calls with exponential backoff, and used structured logs to diagnose failures.
- **In projects** I use Pytest for workflow and validation tests, Ruff for linting, and GitHub Actions for repeatable checks. In résumé tailoring, schema validation checks the shape of a claim and a separate rule checks it against candidate evidence.
- **For my next evaluation** I want to keep a fixed prompt regression set, including untrusted input and unsupported claims, and compare guardrails and fallbacks by failure rate, latency, and token cost. Tools I’m studying include Promptfoo, Ragas, LangSmith, and OpenTelemetry.

## Professional experience

**Crowe Audit KZ · Full-Stack Developer (Intern) · 2025 – Present**  
I work directly with auditors and analysts to turn manual steps into software. I build API integrations, validate incoming data against a documented contract, and maintain the tools as business users flag issues.

**Whoock · Back-End Developer · 2021 – 2022**  
I built Python microservices on Azure, integrated third-party APIs, and served validated OpenAI responses through a production REST endpoint. I defined error-handling and logging conventions across the services.

## Current research and learning

I’m working on local model selection, agent interruption and recovery, and reproducible RAG evaluation. On the infrastructure side, I’m studying Amazon Bedrock, AI observability, and Terraform.

**Education** · Niagara College, Welland, ON · Advanced Diploma, Computer Programming & Analysis · 2024 – 2026

**Certification preparation** · AWS Certified AI Practitioner (exam scheduled December 2026) and AWS Certified Generative AI Developer – Professional (exam scheduled February 2027).

## Engineering philosophy

**Architecture before complexity.**  
**Deterministic where possible.**  
**AI reasoning where necessary.**  
**Validation throughout the system.**

*Intelligence requires structure.*

## Activity and contact

My public repositories and contribution history are on GitHub. For applied AI, LLM application, automation, or forward-deployed engineering roles in Canada, reach me on LinkedIn.

[GitHub](https://github.com/denis-petruk) · [LinkedIn](https://www.linkedin.com/in/denis-petruk/)
