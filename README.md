<img src="./assets/hero.svg" alt="Yuvraj Bidarkote: animated black hole with orbiting rings and twinkling stars" width="100%">

Hi, I'm Yuvraj. I build secure, reliable AI applications with LLMs and RAG, mostly in Python and FastAPI. I finished my B.Tech in Computer Science in 2026 and I'm looking for an AI Engineer role.

[LinkedIn](https://www.linkedin.com/in/yuvraj-bidarkote-9109043b2/) · [NeMo-Shield live demo](https://nemo-shield.vercel.app)

## LLM security

NeMo-Shield is a security gateway for LLM apps, and AegisBreach is the red-teaming tool I use to test it. In a live run of 80 attacks and 80 ordinary prompts, **74% of the attacks got past** and none of the ordinary prompts were blocked. Leetspeak was the most effective disguise.

| Project | What it does | Links |
| :--- | :--- | :--- |
| **NeMo-Shield** | Checks every prompt before the model reads it and masks personal data in the reply. Refuses known injection attacks in under 1 ms. 488 tests. | [Code](https://github.com/Yuvi-007/NeMo-Shield) · [Demo](https://nemo-shield.vercel.app) · [50-second video](https://github.com/Yuvi-007/NeMo-Shield/blob/main/docs/assets/nemo-shield-walkthrough.mp4) |
| **AegisBreach** | Disguises OWASP-based attack prompts, fires them at a guardrail and reports how many get through. 488 tests, 100% coverage. | [Code](https://github.com/Yuvi-007/AegisBreach) · [Results](https://github.com/Yuvi-007/AegisBreach#visual-tour) |

<a href="https://nemo-shield.vercel.app"><img src="https://raw.githubusercontent.com/Yuvi-007/NeMo-Shield/main/docs/assets/preview-3d.webp" alt="A 3D tour of the NeMo-Shield pages" width="100%"></a>

## Other projects

**[RetailEdge](https://github.com/Yuvi-007/retailedge)** answers questions about Indian company filings. Each sentence links to the page and paragraph it came from, and sentences without a source are dropped. Growth rates are worked out in code, so the LLM never does the maths. [46-second video](https://github.com/Yuvi-007/retailedge/blob/main/docs/media/retailedge-walkthrough.mp4)

**Mimir** checks each claim in an LLM answer against evidence and rewrites the ones that don't hold up. It raised hallucination detection on HaluEval from 0.67 to 0.86 AUROC. The repo is private for now.

**[StreamPulse](https://github.com/Yuvi-007/streampulse)** finds buffering in live video streams and moves viewers to a healthy server. On one laptop it handled more than 5,400 events per second for 10 minutes. I led the team.

**[StocXView](https://github.com/Yuvi-007/stocxview)** streams Nifty 20 prices and news sentiment through Kafka and Spark. I led a team of six.

**Data analysis:** [what drives loan default](https://github.com/Yuvi-007/credit-risk-eda) across 307,511 applications, and [2 million e-commerce transactions](https://github.com/Yuvi-007/eda-capstone).

**Web apps:** [ShelterX](https://github.com/Yuvi-007/shelter07) for emergency shelters ([demo](https://shelterx.vercel.app)) and [NestIQ](https://github.com/Yuvi-007/nestiq-real-estate-marketplace), a property marketplace.

## What I use

| Area | Tools |
| :--- | :--- |
| **AI** | NVIDIA NeMo Guardrails, RAG, Hugging Face, FAISS, Qdrant |
| **Backend** | Python, FastAPI, PostgreSQL, MongoDB |
| **Data** | Kafka, PySpark, Airflow, Redis, pandas |
| **Front end** | React, TypeScript |
| **Dev tools** | Docker, Git, GitHub Actions, pytest |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yuvi-007/Yuvi-007/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/Yuvi-007/Yuvi-007/output/github-contribution-grid-snake.svg" alt="Snake animation eating my GitHub contribution graph" width="100%">
</picture>
