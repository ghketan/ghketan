<p align="center">
  <img src="assets/profile-banner.png" alt="Ketan — Backend Development, AI/ML Engineering & Software Development" width="100%" />
</p>

<div align="center">

# Ketan

**B.Tech CSE (AI/ML) · Backend Engineering · Applied ML & Intelligent Systems**

*Learning by building, breaking, and rebuilding.*

<p>
  <a href="#about">About</a> ·
  <a href="#projects">Projects</a> ·
  <a href="#tech-stack">Tech Stack</a> ·
  <a href="#current-focus">Focus</a> ·
  <a href="#engineering-approach">Approach</a> ·
  <a href="#connect">Connect</a>
</p>

</div>

---

## About

I'm a B.Tech Computer Science and Engineering student specialising in Artificial Intelligence and Machine Learning.

I learn primarily by building systems from scratch and working through the parts beneath the surface: backend architecture, relational data modelling, access control, failure handling, and the trade-offs behind design decisions. My current focus is on strengthening core computer science fundamentals and applying machine learning to practical problems where reliability and explainability matter.

| | |
| :--- | :--- |
| **Education** | B.Tech CSE (AI & ML) |
| **Active Work** | Full-stack and applied ML systems ([Edwise](https://github.com/ghketan/Edwise), [UpcharAI](https://github.com/ghketan/UpcharAI)) |
| **Interests** | Backend systems, databases, explainable AI/ML, offline-first architecture |

---

## Projects

### [Edwise](https://github.com/ghketan/Edwise) — Learning Analytics & Academic Intelligence Platform

<p>
  <a href="https://edwise-c2g.pages.dev">
    <img src="https://img.shields.io/badge/Live_Demo-edwise--c2g.pages.dev-0F766E?style=flat-square&logo=cloudflarepages&logoColor=white" alt="Edwise Live Demo" />
  </a>
  <a href="https://edwise-backend-wc1l.onrender.com/docs">
    <img src="https://img.shields.io/badge/API_Docs-Swagger_UI-1F2937?style=flat-square&logo=fastapi&logoColor=2DD4BF" alt="Edwise Swagger Docs" />
  </a>
  <a href="https://github.com/ghketan/Edwise">
    <img src="https://img.shields.io/badge/Repository-ghketan%2FEdwise-0D1117?style=flat-square&logo=github&logoColor=white" alt="Edwise Repository" />
  </a>
</p>

An educational management and predictive analytics platform built for real-time academic tracking, responsible machine learning estimates, and institutional oversight, tuned to run within 512 MB container limits (~223 MB peak RSS).

- **Role-scoped workspaces:** Separate Admin, Teacher, and Student portals with JWT authentication and BOLA-protected class-subject access.
- **Model registry and evaluation:** Live model switching across Linear Regression, Random Forest, and HistGradientBoosting with exposed R², MAE, RMSE, and cross-validation metrics.
- **Ethical AI guardrails:** Keeps predictive risk labels hidden from students to avoid stigma while providing an interactive "What-If" simulator for exploring study habits and attendance impact.
- **Auditability and testing:** Append-only audit log for grade amendments, Excel/PDF exports, and 55/55 passing automated tests.

`Python` · `FastAPI` · `SQLAlchemy` · `PostgreSQL` · `Scikit-Learn` · `React` · `Vite` · `Tailwind CSS` · `Docker`

---

### [UpcharAI](https://github.com/ghketan/UpcharAI) — Offline-First Clinical Triage Prototype

<p>
  <a href="https://upchar-ai-beta.vercel.app/">
    <img src="https://img.shields.io/badge/Live_Demo-upchar--ai--beta.vercel.app-0F766E?style=flat-square&logo=vercel&logoColor=white" alt="UpcharAI Live Demo" />
  </a>
  <a href="https://github.com/ghketan/UpcharAI">
    <img src="https://img.shields.io/badge/Repository-ghketan%2FUpcharAI-0D1117?style=flat-square&logo=github&logoColor=white" alt="UpcharAI Repository" />
  </a>
</p>

An explainable, offline-first clinical decision-support prototype built for rural healthcare settings with unreliable connectivity. Started at CT BuildFest 2.0 and expanded into a more complete engineering build.

- **Explainable triage engine:** Combines NEWS2 physiological scoring with deterministic clinical red-flag rules so priority decisions remain traceable.
- **Offline-first persistence:** Local SQLite storage with store-and-forward synchronisation designed for intermittent network access.
- **Clinical workflows:** Role-based access with clinician finalisation, emergency referral simulation, and a multilingual health-information assistant.
- **Automated test coverage:** 47 passing tests covering the triage engine, API layer, security boundaries, and regressions.

`Python` · `FastAPI` · `React` · `TypeScript` · `Tailwind CSS` · `SQLite`

---

### [SkillForge](https://github.com/ghketan/skillforge) — Technical Skill-Gap Explorer

<p>
  <a href="https://github.com/ghketan/skillforge">
    <img src="https://img.shields.io/badge/Status-Early_Development-0D1117?style=flat-square&logo=github&logoColor=2DD4BF" alt="SkillForge Status" />
  </a>
</p>

An early-stage project around mapping skill gaps and structured learning paths for technical tracks. Kept public as the design develops rather than presented as a finished build.

---

## Tech Stack

| Layer | Technologies | Applied In |
| :--- | :--- | :--- |
| **Languages** | `Python` · `C++` · `TypeScript` · `JavaScript` · `SQL` | Backend services, DSA & problem solving, typed web clients, relational queries |
| **Backend & Testing** | `FastAPI` · `SQLAlchemy` · `Pytest` | REST APIs, JWT auth, RBAC/BOLA scoping, audit trails, automated test suites |
| **Data & ML** | `PostgreSQL` · `SQLite` · `Scikit-Learn` | Relational schema design, offline-first persistence, tabular modelling & evaluation |
| **Frontend** | `React` · `Vite` · `Tailwind CSS` | Role-based web interfaces, dashboards, and interactive data workflows |
| **Infrastructure & Tools** | `Docker` · `Git` · `GitHub` · `Cloudflare Pages` · `Vercel` · `Render` | Containerised deployments, memory-constrained runtime tuning, version control |

---

## Current Focus

| Core Computer Science | Systems & Applied AI |
| :--- | :--- |
| C++ and algorithmic problem solving | Backend architecture, REST APIs, and access control |
| Data Structures & Algorithms (DSA) | System design trade-offs and failure handling |
| Object-Oriented Programming & clean design | Applied machine learning and model evaluation |
| Database Management Systems & schema design | Explainable, reliable AI in practical software |

---

## Engineering Approach

A working interface is usually the easiest milestone to reach, not the finish line. When building a project, I spend most of my effort on the decisions underneath it: how data is modelled and audited, how the system behaves under poor connectivity or tight memory limits, and where access-control boundaries need to be enforced.

I prefer systems whose behaviour can be explained and verified rather than assumed. In practice, that means combining deterministic rules with ML where accountability matters, keeping audit trails for sensitive state changes, and writing automated tests covering core logic, APIs, and security checks.

Right now, I care more about becoming a stronger engineer than accumulating frameworks: reading documentation carefully, debugging thoroughly, writing maintainable code, and taking on progressively harder problems.

---

## Connect

<p>
  <a href="https://github.com/ghketan">
    <img src="https://img.shields.io/badge/GitHub-ghketan-0D1117?style=flat-square&logo=github&logoColor=2DD4BF" alt="GitHub" />
  </a>
  <!-- Uncomment and add your links whenever ready:
  <a href="https://linkedin.com/in/YOUR-HANDLE">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0D1117?style=flat-square&logoColor=2DD4BF" alt="LinkedIn" />
  </a>
  <a href="mailto:YOUR-EMAIL">
    <img src="https://img.shields.io/badge/Email-Contact-0D1117?style=flat-square&logo=gmail&logoColor=2DD4BF" alt="Email" />
  </a>
  <a href="https://x.com/YOUR-HANDLE">
    <img src="https://img.shields.io/badge/X-Follow-0D1117?style=flat-square&logo=x&logoColor=2DD4BF" alt="X" />
  </a>
  -->
</p>
