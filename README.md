<p align="center">
  <img src="assets/header.svg" alt="Ankita Kumari, software developer and CSE undergrad at IIT Patna" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/annywaysss/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:ankita2401cs07@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://codeforces.com/profile/cisfire7"><img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces"></a>
</p>

<p align="center">
  <a href="#-experience">Experience</a> ·
  <a href="#-projects">Projects</a> ·
  <a href="#-toolbox">Toolbox</a> ·
  <a href="#-arena">Arena</a> ·
  <a href="#-one-puzzle-before-you-go">Puzzle</a>
</p>

<p align="center">
  <img src="assets/terminal-v2.svg" alt="Terminal introducing Ankita" width="100%">
</p>

<p align="center">
  <img src="assets/stats-v2.svg" alt="1200+ problems solved, Adobe Hackathon Top 8, CGPA 8.43" width="100%">
</p>

## 💼 Experience

**Software Development Engineer Intern · [SwasthiQ](https://www.swasthiq.com/)** · *Sep 2026 – Present* · Kaagazy EMR

## 🚀 Projects

<sub>Click a project to open it.</sub>

<details open>
<summary>🔎 <b>Brand AI-Readiness Audit</b>: Adobe University Hackathon 2026, National Finalist (Top 8)</summary>
<br>

An agent-skill marketplace that audits a website for AI discoverability.

- 8 modular skills, with an orchestrator producing a schema-validated JSON report of prioritized fixes
- 40+ checks: crawl access, schema.org markup, answer clarity, on-page engagement
- robots.txt-aware crawling and prompt-injection detection

```mermaid
flowchart LR
    U[Website URL] --> O[audit-orchestrator]
    O --> S[Specialist skills]
    S --> M[Merge and rank findings]
    M --> R[JSON report of fixes]
```

`Python` · [Code](https://github.com/annywaysss/brand-ai-readiness-audit) · [Presentation](https://lnkd.in/p/dAJqm76E)

</details>

<details>
<summary>🏠 <b>Hostel Management System</b>: rooms, complaints, outpasses, fees and visitors</summary>
<br>

- Student and warden/admin roles with JWT auth
- Razorpay with an HMAC-verified, idempotent webhook
- Redis for caching, rate limiting and hashed OTPs; BullMQ for scheduled fee and reminder jobs

`React` `Node.js` `Express` `MongoDB` `Redis` `BullMQ` `Socket.IO` `Docker`

[Live demo](https://hostella-grip.onrender.com/) · [Code](https://github.com/annywaysss/hostella)

</details>

<details>
<summary>🛒 <b>Shoporaaa</b>: type what you need, get a filled cart</summary>
<br>

- Full-stack MERN store with 500+ products, JWT auth, role-based access, Cloudinary media and Razorpay payments
- Agentic AI workflow that turns a natural-language prompt into a cart, validated against real products on the server

`React` `Redux Toolkit` `Node.js` `Express` `MongoDB` `Mistral AI`

[Live demo](https://shoporaaa.onrender.com/) · [Code](https://github.com/annywaysss/shoporaaa)

</details>

<details>
<summary>📉 <b>Churn Risk Detection Agent</b>: who is about to leave, and why</summary>
<br>

- XGBoost classifier (ROC-AUC 0.881, 25 engineered features) with SHAP explanations
- Cross-checked by a deterministic health score, using agreement as a confidence signal
- RAG playbook retrieval, P0–P3 action rules and human review before any customer contact

`Python` `FastAPI` `XGBoost` `SHAP` `Gemini` `Ollama` `Docker` · [Code](https://github.com/AdityaKuranjekar/Churn-risk-detection-agent)

</details>

<details>
<summary>📊 <b>Olist E-Commerce Analytics</b>: from raw orders to business marts</summary>
<br>

- ELT pipeline in dbt on 99K orders and 112K items, with bronze, silver and gold layers
- Star schema (4 dimensions, 2 marts) and 35+ automated data-quality tests

`dbt` `DuckDB` `SQL` · [Code](https://github.com/annywaysss/Olist-Ecommerce-analytics)

</details>

<details>
<summary>🧪 <b>More from the lab</b></summary>
<br>

- 🐋 [WhaleWalk](https://github.com/annywaysss/WhaleWalk): walk to earn, then trade in a virtual stock market
- ✂️ [SAM segmentation for editing](https://github.com/annywaysss/SAM-segmentation-for-editing)
- 🤖 [Chatbot](https://github.com/annywaysss/chatbot)
- 📈 ML practice: [loan approval](https://github.com/annywaysss/loan-approval-prediction-model), [life expectancy](https://github.com/annywaysss/WHO-life-expectancy-pred), [regression models](https://github.com/annywaysss/Supervised-regression-models)

</details>

## 🧰 Toolbox

<table>
<tr><td><b>Languages</b></td><td>
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
</td></tr>
<tr><td><b>Web and APIs</b></td><td>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" alt="React">
<img src="https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white" alt="Redux">
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
<img src="https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white" alt="GraphQL">
</td></tr>
<tr><td><b>Data</b></td><td>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
<img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white" alt="dbt">
<img src="https://img.shields.io/badge/DuckDB-1B1B1B?style=flat-square&logo=duckdb&logoColor=white" alt="DuckDB">
</td></tr>
<tr><td><b>Cloud and tools</b></td><td>
<img src="https://img.shields.io/badge/AWS%20Lambda-232F3E?style=flat-square" alt="AWS Lambda">
<img src="https://img.shields.io/badge/S3-569A31?style=flat-square" alt="S3">
<img src="https://img.shields.io/badge/AWS%20CDK-232F3E?style=flat-square" alt="AWS CDK">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white" alt="Linux">
<img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white" alt="Postman">
</td></tr>
</table>

<sub>Foundations: DSA · OOP · DBMS · Operating Systems · Computer Architecture · Machine Learning</sub>

## ⚔️ Arena

| | Highlight |
|---|---|
| 🥇 | **ICPC Algoqueens 2026 Winner** |
| 🏅 | **Adobe University Hackathon** National Finalist (Top 8) |
| 🥉 | **3rd rank** among 100 women selected for the OOPS Bodhitree Bootcamp, IIT Bombay (C++) |
| 🔵 | [**Codeforces Pupil**](https://codeforces.com/profile/cisfire7), max 1383, best rank 819 of 14k+ |
| 🟠 | **LeetCode 1605** |
| ⭐ | **CodeChef 3★** |
| 🎓 | **JEE Advanced AIR 6980** · **WBJEE 2024 Rank 298** of 1.42L |

## 🧩 One puzzle before you go

You have a sorted array that was rotated at an unknown point, with all values distinct. How fast can you find the minimum?

<details>
<summary>💡 Hint</summary>
<br>

Compare the middle element with the rightmost one.

</details>

<details>
<summary>✅ Answer</summary>
<br>

**O(log n)** with binary search: if `a[mid] > a[hi]` the minimum is to the right of `mid`, otherwise it is at `mid` or to its left.

```cpp
int findMin(const vector<int>& a) {
    int lo = 0, hi = a.size() - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] > a[hi]) lo = mid + 1;
        else hi = mid;
    }
    return a[lo];
}
```

</details>

---

<p align="center">
  <b>Open to SDE and backend roles.</b> <a href="mailto:ankita2401cs07@gmail.com">Say hello</a> 👋
</p>
