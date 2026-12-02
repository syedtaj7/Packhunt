<a id="readme-top"></a>

<div align="center">

<a href="https://packhunt.vercel.app"><img src="docs/readme/hero.svg" width="100%" alt="PackHunt: Describe what you need. Get the right Python, npm or Rust library."></a>

<a href="https://packhunt.vercel.app"><img src="https://img.shields.io/badge/Live_demo-f59e0b?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"></a>&nbsp;<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">&nbsp;<img src="https://img.shields.io/badge/React-149ECA?style=for-the-badge&logo=react&logoColor=white" alt="React">&nbsp;<img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express">&nbsp;<img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma">

Type what you want to do, like *"parse CSV fast"*, and PackHunt finds matching libraries across **PyPI, npm and crates.io**, with install commands and code examples.

[**Features**](#-features) · [**How it works**](#-how-it-works) · [**Quick start**](#-quick-start)

</div>

<img src="docs/readme/divider.svg" width="100%" alt="">

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🔎 Search by need
Semantic search with on-device embeddings (Transformers.js), so you don't have to know the package name.

</td>
<td width="50%" valign="top">

### 🧭 Three ecosystems
Python, JavaScript and Rust in one place, with language filters.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📦 Package pages
Install command, examples and details for every result.

</td>
<td width="50%" valign="top">

### ⚡ Fast index
Meilisearch for instant keyword search on top of PostgreSQL via Prisma.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔄 Discovery jobs
Scripts to import, seed and discover new packages, using the GitHub API for repo data.

</td>
<td width="50%" valign="top">

### 🔐 Sign in
Firebase login on the frontend; Helmet, CORS and rate limiting on the API.

</td>
</tr>
</table>

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🧭 How it works

```mermaid
flowchart LR
  U[You: 'parse CSV fast']:::a --> F[React frontend]:::b
  F -->|/api/search| B[Express API]:::a
  B --> E[Embeddings · Transformers.js]:::b
  B --> M[(Meilisearch)]:::b
  B --> P[(PostgreSQL · Prisma)]:::b
  J[import / discover jobs]:::a --> P
  J --> GH[GitHub API]:::a
  classDef a fill:#f59e0b22,stroke:#f59e0b
  classDef b fill:#a855f722,stroke:#a855f7
```

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🚀 Quick start

```bash
git clone https://github.com/syedtaj7/Packhunt
cd Packhunt
npm run install:all          # frontend + backend
# add frontend/.env and backend/.env (see below)
npm run prisma:migrate
npm run backend:seed
npm run dev                  # API on :3001, web on :8080
```

<details>
<summary><b>🔐 Environment variables</b></summary>

<br>

| Variable | What it's for |
|---|---|
| `VITE_API_URL` | frontend: API base, e.g. `http://localhost:3001/api` |
| `VITE_FIREBASE_*` | frontend: Firebase web config for sign-in |
| `DATABASE_URL` | backend: PostgreSQL connection string |
| `MEILISEARCH_HOST / MEILISEARCH_MASTER_KEY` | backend: Meilisearch instance |
| `GITHUB_TOKEN` | backend: GitHub API token for discovery jobs |
| `FRONTEND_URL / PORT` | backend: CORS origin and port |

</details>

<details>
<summary><b>📁 Project structure</b></summary>

<br>

```text
backend/      # Express API, Prisma schema and import jobs
frontend/     # React + Vite app
.env.example
package.json  # scripts that drive both apps
README.md
```

</details>

<details>
<summary><b>🧱 Tech stack</b></summary>

<br>

<p align="center">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/React-149ECA?style=for-the-badge&logo=react&logoColor=white" alt="React">
<img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Meilisearch-FF5CAA?style=for-the-badge&logo=meilisearch&logoColor=white" alt="Meilisearch">
<img src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase">
</p>

</details>


<img src="docs/readme/divider.svg" width="100%" alt="">

<div align="center">
<sub>Made by <a href="https://github.com/syedtaj7">@syedtaj7</a> · <a href="#readme-top">Back to top ↑</a></sub>
</div>
