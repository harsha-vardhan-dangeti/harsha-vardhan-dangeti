<h1 align="center">Harsha Vardhan Dangeti</h1>

<p align="center">
  <b>Backend & AI Engineer</b><br/>
  Ruby on Rails · Python · Sidekiq · RabbitMQ · Redis · LangGraph
</p>

<p align="center">
  <a href="https://hvd.works">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/harshavardhandangeti/">LinkedIn</a> ·
  <a href="mailto:harshavardhan.dangeti2001@gmail.com">Email</a> ·
  <a href="https://hvd.works/Harsha_Vardhan_Dangeti_Resume.pdf">Resume</a>
</p>

---

I'm an IT Software Developer at **Qualcomm** in Hyderabad, with 4 years of building production backend systems: Rails services, Sidekiq and RabbitMQ pipelines, and storage automation across regional data centers. I'm now applying the same discipline to LLM workflows: deterministic guardrails, LLM judgment, and a human in the loop.

## What I'm looking for

**Backend + AI Engineer · AI Engineer · Forward Deployed Engineer**

Roles where I own a backend service end to end and build the LLM features that sit on it. Open to Hyderabad (hybrid) or remote within India.

## What I've built at Qualcomm

- **Storage lifecycle:** designed a 3-stage automated lifecycle (archival, rebalancing, promotion) for repositories across regional data centers, run by scheduled Sidekiq workers. Reclaimed **200 TB** of storage and cut manual cleanup by **80%**.
- **Message reliability:** built end-to-end RabbitMQ message-status tracking (received, processing, completed, failed) across publisher and aggregator services, ending silent message loss during broker incidents. I'm on call for these services: **6 message types, 500+ messages a day**.
- **Upgrades and a data-center move:** led the upgrade of 3 production services to Ruby 3.1.6 / Rails 6.1, raising test coverage by **15%** and cutting job processing time by **20%** (Resque to Sidekiq-Cron). Then moved them from San Diego to Las Vegas with blue-green deployments and zero data loss.
- **Git garbage collection at scale:** rebuilt SlimFast on Ruby 3.4.5 / Rails 8.1 with Swagger-documented REST APIs and Sidekiq-Cron jobs on Redis Sentinel, reducing loose objects by **70%** across **8,000+ repositories**.
- **Onboarding and performance:** revamped an LDAP-backed provisioning API that cut manual onboarding by **70%** (about 40 admin hours a month); rebuilt the release cache path (**25%** faster updates) and routed customers to their nearest data center (**35%** faster downloads and clones).
- **Compliance automation:** automated export-compliance reporting, removing about **2 weeks** of manual work per cycle across global teams.

## AI work

- **[Job Hunt HQ](https://github.com/harsha-vardhan-dangeti/job-hunt-hq):** a scheduled Claude Code agent reads job-alert emails each morning, adds roles through a token-authenticated REST API, and tailors resumes from my master resume only. Deterministic checks (an ATS score that counts only keywords my real resume backs, and a fact check) keep it honest, and sending or applying stays my decision.
- **Tech talks** at Qualcomm on AI/ML, vector databases, AWS SageMaker, and agentic AI development.
- **Finalist**, Qualcomm QBUZZ Hackathon 2025.

## Selected projects

| Project | What it is | Stack | Links |
| --- | --- | --- | --- |
| **Tally** | Offline-first expense tracker PWA that logs spends from plain text or receipt photos (in-browser OCR). | React, TypeScript, Supabase | [Code](https://github.com/harsha-vardhan-dangeti/tally-web) · [Live](https://tally-web-kappa.vercel.app) |
| **Turtle Runners** | Platform for a Hyderabad triathlon club: events, RSVPs, training logs, admin console. | Next.js, Supabase, Strava API, Google Maps | [Code](https://github.com/harsha-vardhan-dangeti/turtle-runners) · [Live](https://turtlerunners.vercel.app) |
| **Job Hunt HQ** | Job-search tracker that a scheduled Claude Code agent writes to through a token-authenticated REST API, with resume guardrails. | Next.js, Supabase, REST API | [Code](https://github.com/harsha-vardhan-dangeti/job-hunt-hq) · [Live](https://job-hunt-hq-pi.vercel.app) |
| **hvd.works** | My portfolio: React SPA with serverless GitHub and Credly APIs on Vercel, 200+ tests. | React, Vite, Vercel | [Code](https://github.com/harsha-vardhan-dangeti/portfolio) · [Live](https://hvd.works) |

## Stack

| Area | Tools |
| --- | --- |
| **Backend** | Ruby on Rails, Python, FastAPI, REST APIs, Sidekiq, RabbitMQ |
| **AI** | LangGraph, LangChain, RAG pipelines, agentic workflows, RAGAS, vector databases |
| **Data** | MySQL, PostgreSQL, Redis |
| **Frontend** | React, TypeScript, JavaScript |
| **Cloud & tooling** | AWS (S3, EC2), Docker, Jenkins, CI/CD, Git, RSpec, Vercel |

## Background

- **Qualcomm**, IT Software Developer (Dec 2024 to present) and Associate IT Software Developer (Jul 2022 to Nov 2024), Hyderabad
- **Hewlett Packard Enterprise**, Technical Solution Consultant Intern (Jan to Jul 2022), Pune
- **B.E. Computer Science and Engineering**, Amrita Vishwa Vidyapeetham, Coimbatore (2018 to 2022)

---

<p align="center">
  The fastest way to reach me is <a href="mailto:harshavardhan.dangeti2001@gmail.com">email</a> or <a href="https://www.linkedin.com/in/harshavardhandangeti/">LinkedIn</a>.
</p>
