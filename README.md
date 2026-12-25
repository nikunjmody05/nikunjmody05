<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:1E1B4B,50:6D28D9,100:C084FC&text=NIKUNJ%20MODY&fontColor=F5F3FF&fontSize=64&fontAlignY=42&desc=AI%20%C2%B7%20Data%20%C2%B7%20Full-stack&descAlignY=66&descSize=18&descColor=E9D5FF&animation=fadeIn" width="100%" alt="Nikunj Mody banner"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=C084FC&center=true&vCenter=true&width=760&lines=I+build+systems%2C+then+try+to+break+them;Self-healing+security+%C2%B7+ML+%C2%B7+Analytics;AI+%26+Data+Science+%C2%B7+K.+J.+Somaiya+%C2%B7+Class+of+2027" alt="Typing animation" />
</a>

</div>

---

## 🛠 Results

| Project | Result | Measured on |
|:--|:--|:--|
| FinSight AI | 9 of 9 answerable questions retrieved the correct page in the top five | 10-question test over a 7-page document |
| Self-Healing Network Security | 98.90% accuracy, 95.63% recall | 2,000 held-out flows from 9.17M |
| Revenue Leakage Detection | 99K+ orders reconciled, 23 sellers flagged | Public e-commerce dataset |
| AuditLens | 1,795 control exceptions surfaced | 50K+ synthetic transactions |
| UNISELL | 18 pages, 60 seeded listings, no frameworks | Live on GitHub Pages |

---

## 🧠 Projects, including what broke

### 📄 FinSight AI

Document question answering that answers only from an uploaded document and cites the page for each answer.

<p align="center"><img src="pipelines/finsight.svg" width="100%" alt="FinSight AI pipeline"/></p>

- Hybrid retrieval combines dense embeddings with TF-IDF, fused with Reciprocal Rank Fusion. It averages 14.49 ms.
- Gemini answers were checked by hand on 10 of 10 test questions, with a 1.54 s average generation time.
- 40 automated tests cover the pipeline, using mocked LLM providers.

Python, FastAPI, React, TypeScript, Gemini API, Sentence-Transformers, TF-IDF · [Repo](https://github.com/nikunjmody05/finsight-ai)

### 🛡️ Self-Healing Network Security System

A detect, verify and respond pipeline for network attacks, with file-integrity recovery and a six-stage attack simulation.

<p align="center"><img src="pipelines/self-healing.svg" width="100%" alt="Self-healing pipeline"/></p>

- **Worked:** Random Forest detection, SHA-256 integrity manifests, and a restore path that refused a tampered backup. The simulated campaign is validated by 53 unit tests.
- **Didn't work:** The Q-learning response policy scored 11,420 against a baseline's 11,550. I froze it, benchmarked it and wrote down why it lost.

Python, scikit-learn, SQLite, SHA-256 · [Repo](https://github.com/nikunjmody05/self-healing-network-security-system)

### 💸 Revenue Leakage Detection

Order-level reconciliation of payments against expected amounts, with rule-based checks and anomaly ranking.

<p align="center"><img src="pipelines/revenue-leakage.svg" width="100%" alt="Revenue leakage pipeline"/></p>

- Every threshold is documented in code, so each check can be re-run and adjusted.
- Isolation Forest ranks the most unusual 3% of orders for review.

Python, Pandas, scikit-learn, Excel · [Repo](https://github.com/nikunjmody05/revenue-leakage-detection-analytics)

### 🧾 AuditLens

Automated risk checks over synthetic enterprise data: segregation of duties, duplicates, dormant accounts and more.

<p align="center"><img src="pipelines/auditlens.svg" width="100%" alt="AuditLens pipeline"/></p>

- An independent SQL layer was reconciled against the Python engine, which caught logic errors in both.

Python, SQL, SQLite, Streamlit · [Repo](https://github.com/nikunjmody05/auditlens)

### 🛒 UNISELL

A student marketplace in vanilla JavaScript: buy, rent, exchange and donate listings, with rental booking that blocks double-booking.

<p align="center"><img src="pipelines/unisell.svg" width="100%" alt="UNISELL pipeline"/></p>

HTML, CSS, JavaScript · [Live](https://nikunjmody05.github.io/UNISELL/)

---

## 🧰 Tech Stack

**Languages**

<p align="center">
<img src="https://skillicons.dev/icons?i=python,js,ts"/>
</p>

**Web**

<p align="center">
<img src="https://skillicons.dev/icons?i=nextjs,react,tailwind,nodejs,flask"/>
</p>

**Databases**

<p align="center">
<img src="https://skillicons.dev/icons?i=postgres,sqlite,supabase"/>
</p>

**Tools**

<p align="center">
<img src="https://skillicons.dev/icons?i=git,github,linux,vercel"/>
</p>

**AI and Data:** scikit-learn, Pandas, NumPy, Streamlit, Random Forest, Isolation Forest, Gemini API

---

## 🧭 How I work

- I test my own output before I trust it.
- The security comparison is reported even where it loses.
- I write the limits down next to the results.

---

## 🔧 Currently Working On

- **InternIQ:** AI-powered internship platform (in progress)
- **Foundry:** multimodal AI agent for Instagram management (planned)
- **TechPulse:** developer-technology dashboard (rebuilding)

---

## 🌱 Currently Learning

- Agentic AI
- AI systems
- Cybersecurity: network threat detection

---

### 🌐 Portfolio

Explore my projects in data engineering, machine learning,
analytics and software development.

[Visit my interactive portfolio →](https://nikunjmody.pages.dev/)

---

# 🤝 Connect With Me

<p align="center">

<a href="https://www.linkedin.com/in/nikunj-mody-450422192/">
<img src="https://skillicons.dev/icons?i=linkedin"/>
</a>

<a href="mailto:nikunjmody0505@gmail.com">
<img src="https://skillicons.dev/icons?i=gmail"/>
</a>

</p>
