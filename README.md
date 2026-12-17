<div align="center">

<img src="https://capsule-render.vercel.app/api?type=slice&height=230&color=0:1E1B4B,50:6D28D9,100:C084FC&text=NIKUNJ%20MODY&fontColor=F5F3FF&fontSize=64&fontAlignY=42&desc=AI%20%C2%B7%20Data%20%C2%B7%20Full-stack&descAlignY=66&descSize=18&descColor=E9D5FF&animation=fadeIn" width="100%" alt="Nikunj Mody banner"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=C084FC&center=true&vCenter=true&width=760&lines=I+build+systems%2C+then+try+to+break+them;Self-healing+security+%C2%B7+ML+%C2%B7+Analytics;AI+%26+Data+Science+%C2%B7+K.+J.+Somaiya+%C2%B7+Class+of+2027" alt="Typing animation" />
</a>

<p>
  <img src="https://img.shields.io/badge/Open_to-AI%2FML%20%7C%20Data%20%7C%20Product-7C3AED?style=for-the-badge" alt="Open to"/>
  <img src="https://img.shields.io/badge/Location-Mumbai-4C1D95?style=for-the-badge" alt="Mumbai"/>
</p>

</div>

<br/>

<h2 align="center">⚡ Results</h2>

<div align="center">

| Project | Result | Measured on |
|:--|:--|:--|
| 🛡️ **Self-Healing Network Security** | **98.90%** accuracy · **95.63%** recall | 2,000 held-out flows from 9.17M |
| 💸 **Revenue Leakage Detection** | **99K+** orders reconciled · **23** sellers flagged | Public e-commerce dataset |
| 🧾 **AuditLens** | **1,795** control exceptions surfaced | 50K+ synthetic transactions |
| 🛒 **UNISELL** | 18 pages · 60 seeded listings · no frameworks | Live on GitHub Pages |

</div>

<br/>

<h2 align="center">🧠 Projects, including what broke</h2>

<details open>
<summary><h3>🛡️ Self-Healing Network Security System</h3></summary>

<p align="center">A detect → verify → respond pipeline for network attacks, with file-integrity recovery and a six-stage attack simulation.</p>

<p align="center"><img src="pipelines/self-healing.svg" width="100%" alt="Self-healing pipeline"/></p>

- ✅ **Worked:** Random Forest detection, SHA-256 integrity manifests, and a restore path that refused a tampered backup. The simulated campaign is validated by 53 unit tests.
- ❌ **Didn't work:** The Q-learning response policy scored **11,420** against a baseline's **11,550**. I froze it, benchmarked it and wrote down why it lost.

<p align="center"><code>Python</code> <code>scikit-learn</code> <code>SQLite</code> <code>SHA-256</code> · <a href="https://github.com/nikunjmody05/self-healing-network-security-system">Repo →</a></p>
</details>

<details>
<summary><h3>💸 Revenue Leakage Detection</h3></summary>

<p align="center">Order-level reconciliation of payments against expected amounts, with rule-based checks and anomaly ranking.</p>

<p align="center"><img src="pipelines/revenue-leakage.svg" width="100%" alt="Revenue leakage pipeline"/></p>

- Every threshold is documented in code, so each check can be re-run and adjusted.
- Isolation Forest ranks the most unusual 3% of orders for review.

<p align="center"><code>Python</code> <code>Pandas</code> <code>scikit-learn</code> <code>Excel</code> · <a href="https://github.com/nikunjmody05/revenue-leakage-detection-analytics">Repo →</a></p>
</details>

<details>
<summary><h3>🧾 AuditLens</h3></summary>

<p align="center">Automated risk checks over synthetic enterprise data: segregation of duties, duplicates, dormant accounts and more.</p>

<p align="center"><img src="pipelines/auditlens.svg" width="100%" alt="AuditLens pipeline"/></p>

- An independent SQL layer was reconciled against the Python engine, which caught logic errors in both.

<p align="center"><code>Python</code> <code>SQL</code> <code>SQLite</code> <code>Streamlit</code> · <a href="https://github.com/nikunjmody05/auditlens">Repo →</a></p>
</details>

<details>
<summary><h3>🛒 UNISELL</h3></summary>

<p align="center">A student marketplace in vanilla JavaScript: buy, rent, exchange and donate listings, with rental booking that blocks double-booking.</p>

<p align="center"><img src="pipelines/unisell.svg" width="100%" alt="UNISELL pipeline"/></p>

<p align="center"><code>HTML</code> <code>CSS</code> <code>JavaScript</code> · <a href="https://nikunjmody05.github.io/UNISELL/">Live →</a></p>
</details>

<br/>

<h2 align="center">🧰 Tech Stack</h2>

<div align="center">

| Area | Tools |
|:--|:--|
| **Languages** | <img src="https://img.shields.io/badge/Python-7C3AED?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/SQL-7C3AED?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/JavaScript-7C3AED?style=flat-square&logo=javascript&logoColor=white"/> <img src="https://img.shields.io/badge/TypeScript-7C3AED?style=flat-square&logo=typescript&logoColor=white"/> |
| **AI / ML** | <img src="https://img.shields.io/badge/scikit--learn-7C3AED?style=flat-square&logo=scikitlearn&logoColor=white"/> <img src="https://img.shields.io/badge/Random%20Forest-7C3AED?style=flat-square"/> <img src="https://img.shields.io/badge/Isolation%20Forest-7C3AED?style=flat-square"/> <img src="https://img.shields.io/badge/Gemini%20API-7C3AED?style=flat-square"/> |
| **Data & BI** | <img src="https://img.shields.io/badge/Pandas-7C3AED?style=flat-square&logo=pandas&logoColor=white"/> <img src="https://img.shields.io/badge/NumPy-7C3AED?style=flat-square&logo=numpy&logoColor=white"/> <img src="https://img.shields.io/badge/Streamlit-7C3AED?style=flat-square&logo=streamlit&logoColor=white"/> <img src="https://img.shields.io/badge/Tableau-7C3AED?style=flat-square&logo=tableau&logoColor=white"/> |
| **Web** | <img src="https://img.shields.io/badge/Next.js-7C3AED?style=flat-square&logo=nextdotjs&logoColor=white"/> <img src="https://img.shields.io/badge/React-7C3AED?style=flat-square&logo=react&logoColor=white"/> <img src="https://img.shields.io/badge/Tailwind%20CSS-7C3AED?style=flat-square&logo=tailwindcss&logoColor=white"/> <img src="https://img.shields.io/badge/Node.js-7C3AED?style=flat-square&logo=nodedotjs&logoColor=white"/> |
| **Databases** | <img src="https://img.shields.io/badge/PostgreSQL-7C3AED?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/SQLite-7C3AED?style=flat-square&logo=sqlite&logoColor=white"/> <img src="https://img.shields.io/badge/Supabase-7C3AED?style=flat-square&logo=supabase&logoColor=white"/> |
| **Tools** | <img src="https://img.shields.io/badge/Git-7C3AED?style=flat-square&logo=git&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub-7C3AED?style=flat-square&logo=github&logoColor=white"/> <img src="https://img.shields.io/badge/Linux-7C3AED?style=flat-square&logo=linux&logoColor=white"/> <img src="https://img.shields.io/badge/Vercel-7C3AED?style=flat-square&logo=vercel&logoColor=white"/> |

</div>

<br/>

<h2 align="center">🧭 How I work</h2>

<p align="center">
I test my own output before I trust it.<br/>
The security comparison is reported even where it loses.<br/>
I write the limits down next to the results.
</p>

<br/>

<h2 align="center">🔧 Currently working on &amp; learning</h2>

<div align="center">

| 🚧 Working on | 🌱 Learning |
|:--|:--|
| **InternIQ**: AI-powered internship platform (in progress) | Agentic AI |
| **Foundry**: multimodal AI agent for Instagram management (planned) | AI systems |
| **TechPulse**: developer-technology dashboard (rebuilding) | Cybersecurity: network threat detection |

</div>

<br/>

<h1 align="center">🤝 Connect With Me</h1>

<p align="center">

<a href="https://www.linkedin.com/in/nikunj-mody-450422192/">
<img src="https://skillicons.dev/icons?i=linkedin"/>
</a>

<a href="mailto:nikunjmody0505@gmail.com">
<img src="https://skillicons.dev/icons?i=gmail"/>
</a>

</p>

<br/>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:1E1B4B,50:6D28D9,100:C084FC" width="100%" alt="footer"/>

</div>
