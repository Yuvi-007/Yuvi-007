<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
  <img src="./assets/architecture-light.svg" alt="Yuvraj Bidarkote, AI Engineer. Animated architecture of NeMo-Shield: a small Claude character carries three requests between the gateway, input rail, LLM and output rail. One is allowed, one is blocked at the gateway and one has an email address masked." width="100%">
</picture>
</p>

Hi, I'm Yuvraj. I build secure, reliable AI applications with LLMs and RAG, mostly in Python and FastAPI. I finished my B.Tech in Computer Science in 2026 and I'm looking for an AI Engineer role. You can reach me on [LinkedIn](https://www.linkedin.com/in/yuvraj-bidarkote-9109043b2/).

### NeMo-Shield and AegisBreach

[NeMo-Shield](https://github.com/Yuvi-007/NeMo-Shield) sits between an app and its LLM. It turns away prompts that look like attacks and hides emails, card numbers and API keys in the replies. [AegisBreach](https://github.com/Yuvi-007/AegisBreach) is how I test it: it disguises attack prompts and counts how many get through.

The first time I ran one against the other, 74% of the attacks got through. I've reworked it since, and now none of them do. But I tuned it on those same prompts, so I also ran it on 8,590 attacks from public collections. It stops about 72% of those, and it still misses most attacks written in other languages.

You can [try to get past it](https://nemo-shield.vercel.app) yourself. It's on a free server, so the first request can take about 50 seconds.

<a href="https://nemo-shield.vercel.app"><img src="https://raw.githubusercontent.com/Yuvi-007/NeMo-Shield/main/docs/assets/preview-3d.webp" alt="A 3D tour of the NeMo-Shield pages" width="100%"></a>

### Other things I've built

- [RetailEdge](https://github.com/Yuvi-007/retailedge) answers questions about Indian company filings and links every sentence to the page it came from. I don't let the LLM do any maths, so growth rates are worked out in code. There's a [short video](https://github.com/Yuvi-007/retailedge/blob/main/docs/media/retailedge-walkthrough.mp4).
- [StreamPulse](https://github.com/Yuvi-007/streampulse) spots buffering in a live stream and moves viewers to a better server. I led the team. We shut down one of our three Kafka brokers in the middle of a load test and didn't lose an event.
- [StocXView](https://github.com/Yuvi-007/stocxview) puts Nifty 20 prices next to the mood of the news. Six of us built it in five days, and I led the team.
- [CareCost](https://github.com/Yuvi-007/carecost-ml-team14) predicts health insurance claims and who is likely to end up in hospital. It was a team project for a C-DAC machine learning hackathon.
- Mimir checks an LLM's answer against evidence and rewrites the parts that don't hold up. The repo is private for now.
- [ShelterX](https://github.com/Yuvi-007/shelter07) warns when an emergency shelter is about to fill up. I built it with a teammate, and there's a [demo](https://shelterx.vercel.app).
- [NestIQ](https://github.com/Yuvi-007/nestiq-real-estate-marketplace) is a property marketplace on the MERN stack.

I've also done two data analysis projects. One looks at [who defaults on loans](https://github.com/Yuvi-007/credit-risk-eda) (credit score tells you a lot, income very little). The other covers [2 million e-commerce orders](https://github.com/Yuvi-007/eda-capstone), where the brief said two states made 60% of the revenue and the data said 27%.

### What I work with

Mostly Python, FastAPI, PostgreSQL, MongoDB and Docker. For AI work, NeMo Guardrails, Hugging Face, FAISS and Qdrant. For data, Kafka, PySpark, Airflow, Redis and pandas. React and TypeScript when a project needs a front end.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yuvi-007/Yuvi-007/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/Yuvi-007/Yuvi-007/output/github-contribution-grid-snake.svg" alt="Snake animation eating my GitHub contribution graph" width="100%">
</picture>
