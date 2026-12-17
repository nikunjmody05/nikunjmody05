# Nikunj Mody

**I build systems, then try to break them. The failures go in the README too.**

AI & Data Science, K. J. Somaiya, Mumbai · Class of 2027 · Looking for AI/ML, data and product internships

---

## Results at a glance

| Project | Result | Checked on |
|---|---|---|
| Self-Healing Network Security System | 98.90% accuracy, 95.63% recall | 2,000 held-out flows from 9.17M |
| Revenue Leakage Detection | 99K+ orders reconciled, 23 sellers flagged | Public e-commerce dataset |
| AuditLens | 1,795 control exceptions surfaced | 50K+ synthetic transactions |
| UNISELL | 18 pages, 60 seeded listings, no frameworks | Live on GitHub Pages |

---

## Projects, with what went wrong

### Self-Healing Network Security System
A detect, verify and respond pipeline for network attacks, with file-integrity recovery and a six-stage attack simulation.
- **Worked:** Random Forest detection, SHA-256 integrity manifests, and a restore path that refused a tampered backup. The simulated campaign was validated by 53 unit tests.
- **Didn't work:** My Q-learning response policy scored 11,420 against a baseline's 11,550. I froze it, benchmarked it, and wrote down why it lost.
- **Stack:** Python, scikit-learn, SQLite, SHA-256 · [Repo](https://github.com/nikunjmody05/self-healing-network-security-system)

### Revenue Leakage Detection
Order-level reconciliation of payments against expected amounts, with rule-based checks and anomaly ranking.
- Thresholds are documented in code, so each check can be re-run and adjusted.
- Isolation Forest ranks the most unusual 3% of orders for review.
- **Stack:** Python, Pandas, scikit-learn, Excel · [Repo](https://github.com/nikunjmody05/revenue-leakage-detection-analytics)

### AuditLens
Automated risk checks over synthetic enterprise data: segregation of duties, duplicates, dormant accounts and more.
- An independent SQL layer was reconciled against the Python engine, which caught logic errors in both.
- **Stack:** Python, SQL, SQLite, Streamlit · [Repo](https://github.com/nikunjmody05/auditlens)

### UNISELL
A student marketplace in vanilla JavaScript: buy, rent, exchange and donate listings, with rental booking that blocks double-booking.
- **Stack:** HTML, CSS, JavaScript · [Live](https://nikunjmody05.github.io/UNISELL/)

---

## How I work

- I test my own output before I trust it. The LLM never invents a number in Rate My GitHub, and the policy comparison in the security project is reported even where it loses.
- I write the limits down next to the results.

## Currently

Building agents from scratch to understand how they fail, without relying on a coding assistant to write them.

## Contact

[Email](mailto:nikunjmody0505@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nikunj-mody-450422192/)
