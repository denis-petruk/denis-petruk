<picture>
  <source media="(max-width: 640px)" srcset="./assets/hero-mobile.webp">
  <img src="./assets/hero-banner.webp" width="100%" alt="Denis Petruk, full-stack developer">
</picture>

# Hi, I’m Denis

I’m a software engineer in Toronto. At Crowe Audit, I build document workflows with the auditors who use them. On my own time I’m building WorkCopilot, where I can turn a question like “did the retry actually help?” into a test anyone can run.

## WorkCopilot

WorkCopilot reads a résumé and a job posting locally. It extracts requirements, keeps the wording that supports each one, and flags qualifications that still need a person to review them.

One of my favourite benchmark cases is a posting with two requirements. Java is required and Terraform is a nice-to-have. The first recorded answer identifies Java but backs it up with “Python is a must.” It also drops Terraform. The second answer fixes both. On this one synthetic case the first pass scores 50% and the retry reaches 100%. Keeping both scores lets me see whether a change improved the first answer or just left the retry to clean it up.

[Explore WorkCopilot](https://github.com/denis-petruk/WorkCopilot) · [Read the test case](https://github.com/denis-petruk/WorkCopilot/blob/9b7aaa8c4f322737a754207a07f55af4874a0b37/benchmarks/02-match/held-out/cases-v1.json#L154-L260) · [See the scoring code](https://github.com/denis-petruk/WorkCopilot/blob/9b7aaa8c4f322737a754207a07f55af4874a0b37/src/job_automation/match_benchmark.py#L220-L229)

## MuscleCuties

I’m building an iOS strength-training and nutrition journal, currently in TestFlight. The public repo contains the ASP.NET Core backend, PostgreSQL storage, tests, and bilingual website. One detail I like is how the food diary handles a lost connection. If the phone retries a meal copy after the database has saved it, the backend returns the original result. Breakfast only shows up once.

[Explore MuscleCuties](https://github.com/denis-petruk/MuscleCuties) · [Read the retry handling](https://github.com/denis-petruk/MuscleCuties/blob/main/src/MuscleCuties.Infrastructure.PostgreSql/Persistence/PostgresIdempotencyExecutor.cs)

## Other work

- **MindClick** taught me to look past overall accuracy. My PyTorch sequence classifier scored about 95% overall in the project evaluation, yet caught only about six in ten burnout-risk examples.
- **Admitted** matches student profiles to program requirements. I built the Pandas pipeline and a weighted score that explains how each factor contributed to a recommendation.
- **Semantic Router** is a small Python example that routes a question to an algorithms, design, or general prompt while preserving the original wording. [Read the implementation](https://github.com/denis-petruk/langchain-semantic-router/blob/main/main.py)

## Experience and contact

At **Crowe Audit KZ**, I built three workflows used by roughly 160 people handling about 300 documents a month. Across that work, processing time fell 58% and inference costs fell 39%. Earlier, at **Whoock**, I built Python services on Azure and handled response validation, retries, and logging at the API boundary.

I’m open to backend and forward-deployed engineering roles in Canada. [Find me on LinkedIn](https://www.linkedin.com/in/denis-petruk/)
