<!-- Futuristic profile README for Yuvi-007 -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:070B16,45:172554,100:6D28D9&height=220&section=header&text=YUVRAJ%20BIDARKOTE&fontSize=39&fontColor=F8FAFC&fontAlignY=37&animation=twinkling&desc=AI%20%2F%20GenAI%20%20%E2%80%A2%20%20LLM%20SYSTEMS%20%20%E2%80%A2%20%20BUILDER&descSize=15&descAlignY=59" alt="Yuvraj Bidarkote — AI and GenAI developer" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&pause=900&color=67E8F9&center=true&vCenter=true&width=850&lines=Building+useful+AI+systems%2C+not+just+demos.;Exploring+LLM+reliability+%26+AI+security.;Retrieval.+Evaluation.+Guardrails.+Engineering.;Curiosity+in+%E2%86%92+Code+out." alt="Animated developer introduction" />
</p>

<p align="center">
  <a href="https://github.com/Yuvi-007"><img src="https://img.shields.io/badge/GitHub-Yuvi--007-111827?style=for-the-badge&logo=github&logoColor=white" alt="GitHub profile" /></a>
  <img src="https://img.shields.io/badge/FOCUS-AI%20%2F%20GenAI-6D28D9?style=for-the-badge" alt="AI and GenAI" />
  <img src="https://img.shields.io/badge/INTERESTS-LLMs%20%7C%20RAG%20%7C%20AI%20Security-0E7490?style=for-the-badge" alt="LLMs, RAG and AI security" />
</p>

<p align="center">
  <a href="https://github.com/Yuvi-007?tab=repositories"><img src="https://img.shields.io/badge/Explore-Repositories-7C3AED?style=flat-square&logo=github" alt="Explore repositories" /></a>
  &nbsp;
  <a href="https://github.com/Yuvi-007?tab=overview"><img src="https://img.shields.io/badge/View-Profile-0891B2?style=flat-square&logo=github" alt="View GitHub profile" /></a>
</p>

---

## 01 / ABOUT 👋

I'm **Yuvraj Bidarkote**, a Computer Science graduate (B.Tech, 2026), currently pursuing **PGCP in Big Data Analytics at C-DAC**. I'm interested in building practical software at the intersection of **Generative AI, LLM reliability, security, and full-stack engineering**.

I enjoy taking an idea from problem definition to a working system: designing the API, connecting the data layer, building the interface, writing tests, and investigating the edge cases that expose weaknesses.

- 🧠 **AI engineering:** LLM applications, prompt design, RAG, and answer verification.
- 🛡️ **AI security:** adversarial testing, prompt-injection defenses, and guardrails.
- 🔎 **Retrieval & evaluation:** evidence quality, claim checking, and hybrid-search concepts.
- 🧰 **Product engineering:** Python APIs, React interfaces, databases, containers, and CI.
- ☁️ **Currently exploring:** AWS fundamentals and data-engineering workflows.

> I like systems that can explain what they did, show where they can fail, and improve through testing.

## 02 / WHAT I'M EXPLORING ⚡

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 LLM Reliability</h3>
      <p>Turning model answers into claims, retrieving evidence, checking support, and making uncertainty visible.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ AI Security</h3>
      <p>Testing prompt injection and jailbreak attempts, evaluating guardrails, and learning from failure cases.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔍 Retrieval & Search</h3>
      <p>Exploring semantic retrieval, BM25, hybrid search, vector indexes, and evidence-grounded generation.</p>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ Full-Stack Systems</h3>
      <p>Connecting Python and FastAPI backends with React/TypeScript interfaces, databases, Docker, and CI.</p>
    </td>
  </tr>
</table>

## 03 / SELECTED PROJECTS 🚀

A few projects that reflect the systems I enjoy building. These are evolving projects and prototypes; implementation details and current status live in their respective repositories.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔍 MIMIR</h3>
      <p><strong>Local LLM Answer Verification & Repair</strong></p>
      <p>A local-first pipeline that checks generated answers against retrieved evidence.</p>
      <ul>
        <li>Draft → claim extraction → evidence retrieval.</li>
        <li>Labels claims Supported, Contradicted, or Unverifiable.</li>
        <li>Uses evidence to revise an answer and re-check it.</li>
      </ul>
      <sub><strong>Stack:</strong> Python · FastAPI · Ollama · PostgreSQL · Wikipedia retrieval</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ <a href="https://github.com/Yuvi-007/AegisBreach">AegisBreach</a></h3>
      <p><strong>Adversarial LLM Security Evaluation</strong></p>
      <p>An automated red-teaming benchmark that stress-tests LLM guardrails with adversarial prompt mutations.</p>
      <ul>
        <li>Tests attacks mapped to the OWASP Top 10 for LLM Applications.</li>
        <li>Measures bypass, defense, false-positive, error, and latency metrics.</li>
        <li>The repository currently reports 474 passing tests and 100% coverage.</li>
      </ul>
      <sub><strong>Stack:</strong> Python · FastAPI · NeMo Guardrails · React · TypeScript · Docker · GitHub Actions</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 <a href="https://github.com/Yuvi-007/NeMo-Shield">NeMo-Shield</a></h3>
      <p><strong>LLM Security Gateway</strong></p>
      <p>A runtime security gateway built with NVIDIA NeMo Guardrails (Colang 2.x) and FastAPI.</p>
      <ul>
        <li>Canonicalizes and screens incoming prompts before model calls.</li>
        <li>Applies input, dialog, and output rails; scans sensitive output.</li>
        <li>The repository documents 243 automated tests and an approximately 40 µs deterministic fast path.</li>
      </ul>
      <sub><strong>Stack:</strong> FastAPI · NVIDIA NeMo Guardrails · Colang · MongoDB · JWT · React</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🎓 ShikshaPath</h3>
      <p><strong>AI Academic Navigation Platform</strong></p>
      <p>An academic guidance platform concept designed around student, teacher, and admin workflows.</p>
      <ul>
        <li>MVP workflows for students, teachers, and admins.</li>
        <li>Gemini integration with fallback behavior.</li>
        <li>Modern full-stack app architecture.</li>
      </ul>
      <sub><strong>Stack:</strong> Next.js · TypeScript · Tailwind CSS · Neon · Prisma · Upstash · NextAuth · Gemini</sub>
    </td>
  </tr>
</table>

### 📈 <a href="https://github.com/Yuvi-007/stocxview">StocXView</a> — Real-Time Indian Stock & News Sentiment Dashboard

A six-person, five-day Big Data streaming project tracking the Nifty 20. The pipeline brings together Kafka KRaft, PySpark Structured Streaming, MinIO, PostgreSQL, Airflow, FastAPI, and React.

<p align="center">
  <a href="https://github.com/Yuvi-007?tab=repositories"><img src="https://img.shields.io/badge/More%20on-GitHub-181717?style=for-the-badge&logo=github" alt="More projects on GitHub" /></a>
</p>

## 04 / TECH STACK 🧩

<p align="center"><strong>LANGUAGES & WEB</strong></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=python,java,js,ts,react,nextjs,tailwind&perline=7" alt="Python, Java, JavaScript, TypeScript, React, Next.js and Tailwind CSS" />
</p>

<p align="center"><strong>BACKEND, DATA & TOOLING</strong></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,docker,git,githubactions,linux,vscode&perline=7" alt="PostgreSQL, MongoDB, Docker, Git, GitHub Actions, Linux and VS Code" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/Ollama-111827?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/NeMo%20Guardrails-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NVIDIA NeMo Guardrails" />
  <img src="https://img.shields.io/badge/FAISS-2563EB?style=flat-square" alt="FAISS" />
  <img src="https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=google&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="SQL" />
</p>

## 05 / GITHUB ACTIVITY 📊

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Yuvi-007&theme=tokyonight&hide_border=true&background=0D1117&ring=8B5CF6&fire=22D3EE&currStreakLabel=67E8F9" alt="GitHub contribution streak" width="70%" />
</p>

<p align="center"><sub>The native GitHub contribution graph is shown below this profile README. This section keeps just one compact activity card rather than relying on multiple external statistics embeds.</sub></p>

## 06 / CONTRIBUTION SNAKE 🐍

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yuvi-007/Yuvi-007/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Yuvi-007/Yuvi-007/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/Yuvi-007/Yuvi-007/output/github-contribution-grid-snake.svg" alt="Animated snake following my GitHub contribution graph" width="100%" />
  </picture>
</p>

<p align="center"><sub>Generated daily by GitHub Actions. The image appears after the first successful contribution-snake workflow run.</sub></p>

## 07 / BEYOND THE CODE 🏁

- **Symbiq Hackathon 2025** — 1st Runner-Up among 105 teams.
- **B.Tech in Computer Science** — 2026 · **PGCP in Big Data Analytics** — C-DAC.

## 08 / CONNECT 🤝

<p align="center">
  <a href="https://github.com/Yuvi-007"><img src="https://img.shields.io/badge/GitHub-Follow%20%40Yuvi--007-181717?style=for-the-badge&logo=github" alt="Follow on GitHub" /></a>
  <a href="https://github.com/Yuvi-007?tab=repositories"><img src="https://img.shields.io/badge/Repositories-Explore-6D28D9?style=for-the-badge&logo=github" alt="Explore repositories" /></a>
</p>

<p align="center"><em>Build thoughtfully. Test aggressively. Keep learning.</em></p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6D28D9,55:172554,100:070B16&height=115&section=footer&animation=twinkling" alt="Purple and blue animated footer" width="100%" />
</p>
