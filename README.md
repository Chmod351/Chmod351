<div align="center">

# Full Stack Developer

**TypeScript · React / Next.js · Node.js / Bun · Docker · AWS**

📍 Argentina (UTC-3), 1–2 hours ahead of the US East Coast · Remote-ready

[![Email](https://img.shields.io/badge/Email-8B89CC?style=for-the-badge&logo=protonmail&logoColor=white)](mailto:8634t0djp@mozmail.com)
[![Radar org](https://img.shields.io/badge/GitHub-radar--asm-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/radar-asm)
[![Live demo](https://img.shields.io/badge/Live_demo-Radar-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://radar-dashboard-plum.vercel.app)

</div>

---

## About

Full stack developer with 18 months of professional experience at a software factory, building web products for international clients and working with them directly in English.

Since April 2026 I've been building **Radar** on my own, an attack surface monitoring platform, to go deeper into backend design, security and distributed systems.

**Open to:** Full Stack and Backend (TypeScript) roles, remote.

---

## Featured project: Radar

A multi-tenant platform that maps an organization's public-facing assets, tracks how they change between scans, and scores their exposure. Three components, built and deployed solo:

| Component | Stack |
| :--- | :--- |
| **Dashboard** | Next.js (App Router), React, React Query, Tailwind CSS, Recharts |
| **API** | Bun, TypeScript, domain modules: `users`, `organizations`, `scanner`, `delta` |
| **Recon worker** | Bun/TypeScript CLI orchestrating Subfinder, Assetfinder, dnsx, Nmap and WhatWeb; published as a Docker image ([source](https://github.com/radar-asm/radar-worker)) |

```mermaid
flowchart LR
    U([User]) --> D[Dashboard<br/>Next.js]
    D -->|REST + SSE| A[API<br/>Bun / TypeScript]
    A -->|one task per scan| W[Recon worker<br/>AWS ECS/Fargate]
    W -->|webhook events| A
    A --> DB[(PostgreSQL)]
```

### What it does

- **Scan pipeline in three stages:** subdomain discovery → DNS/CDN enrichment → service fingerprinting. Results stream to the API as they arrive.
- **Isolated execution:** each scan runs as its own AWS ECS/Fargate task, launched by the API. The worker has no inbound port and no Docker socket.
- **Multi-tenant access model:** tenant → organization → role (`internal_owner`, `external_auditor`, `viewer`). Authorization is enforced in the API, not in the UI.
- **Authenticated, replay-resistant messaging:** timestamped HMAC-SHA256 signatures between the API and the worker.
- **Real-time updates:** webhooks for ingestion and Server-Sent Events for live scan telemetry in the dashboard.
- **Scan history:** change detection between scans (`ADDED`, `REMOVED`, `MUTATION`).
- **Contextual risk scoring (0–100):** exposure, asset impact, web weaknesses and correlated signals, mapped to Critical / High / Medium / Low.

### Design principles

Rules I wrote down and enforce in the code:

- Collection is not interpretation.
- Infrastructure intelligence (per IP) is not host-specific HTTP evidence (per hostname).
- A risk score is a contextual temperature, not a probability of compromise.
- A CVE match for a detected version is an indicator, not a confirmed vulnerability.
- A historical "mutation" must be a real observed change, not an artifact of enrichment or serialization.

### Roadmap

Deterministic remediation recommendations for each finding, followed by an on-demand, LLM-assisted view of how an exposure could be abused, aimed at CTOs and CISOs.

> Radar is a personal project for authorized, defensive asset inventory and external attack surface reviews.



## Stack

| Category | Technologies |
| :--- | :--- |
| **Languages** | TypeScript, JavaScript (ES6+), SQL, HTML5/CSS3 |
| **Frontend** | React, Next.js (App Router), React Query, Tailwind CSS, Shadcn UI, Recharts |
| **Backend** | Bun, Node.js, REST APIs, webhooks, Server-Sent Events, HMAC authentication, RBAC |
| **Data & infrastructure** | PostgreSQL, SQLite, Docker, AWS (ECS/Fargate), Vercel |
| **Testing & tools** | Jest, Cypress, Git, CI/CD, Linux |

**How I work:** Arch Linux + Sway, Neovim, Docker-first. Working English (B2), used daily with international clients.

---

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=Chmod351&theme=transparent&hide_border=true&mode=weekly)](https://git.io/streak-stats)

</div>
