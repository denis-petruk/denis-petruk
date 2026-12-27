<img src="./assets/header.gif" width="100%" alt="A three-headed paper-cut dragon in black, bone and red">

# Former CTO. Former AI founder. I’m 21.

Applying for jobs is a full-time job. I built an AI to do mine.

At Crowe Audit I build AI tools that auditors use. On my own I build WorkCopilot, the agent that does the applying, and MuscleCuties, an iOS app with its backend on AWS. I live in Toronto.

## WorkCopilot

WorkCopilot searches public job boards, writes a one-page résumé and a cover letter from facts I confirmed, and fills in the application form in Chrome. It stops twice for me: once to read the documents and once before Submit.

The part I like most is how little the model gets to decide. Each run is a LangGraph graph with fixed steps, so code picks what happens next and every model call has one small job. Names, emails and phone numbers are masked before a request leaves my computer.

[Explore WorkCopilot](https://github.com/denis-petruk/WorkCopilot)

## MuscleCuties

I’m building an iOS strength-training and nutrition journal, currently in TestFlight. The public repo contains the ASP.NET Core backend, PostgreSQL storage, tests, and bilingual website. One detail I like is how the food diary handles a lost connection. If the phone retries a meal copy after the database has saved it, the backend returns the original result. Breakfast only shows up once.

[Explore MuscleCuties](https://github.com/denis-petruk/MuscleCuties) · [Read the retry handling](https://github.com/denis-petruk/MuscleCuties/blob/main/src/MuscleCuties.Infrastructure.PostgreSql/Persistence/PostgresIdempotencyExecutor.cs)

## Other work

- **MindClick** was an early research prototype. As a co-founder, I trained a PyTorch LSTM on behavioral sequences and looked closely at recall to understand which examples it missed.
- **Admitted** matches student profiles to program requirements. I was its CTO and built the Pandas pipeline and a weighted score that explains how each factor contributed to a recommendation.
- **Semantic Router** is a small Python example that routes a question to an algorithms, design, or general prompt while preserving the original wording. [Read the implementation](https://github.com/denis-petruk/langchain-semantic-router/blob/main/main.py)

## Experience and contact

At **Crowe Audit**, my work as a full-stack developer intern includes document extraction and audit sampling. I compare extraction approaches, validate structured results in Python, and route exceptions back to auditors for review. My stack for this work includes AWS Textract, Vertex AI, Gemini, and Pydantic.

At **Whoock**, I built Azure-hosted Python services for a website generation product. I worked on splitting a request into files, validating the responses, and retrying failed steps before assembling the site.

I’m open to applied AI, backend, and forward-deployed engineering roles in Canada. [Find me on LinkedIn](https://www.linkedin.com/in/denis-petruk/)
