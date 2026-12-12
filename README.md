# Rizzado · case study

![Cloudflare](https://img.shields.io/badge/Cloudflare-Pages_%C2%B7_Workers-F38020?style=flat&logo=cloudflare&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-auth_%C2%B7_Postgres-3FCF8E?style=flat&logo=supabase&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![Tests](https://img.shields.io/badge/test_files-170-blue?style=flat)

> A hair-routine app for wavy, curly and coily hair in Latin America, designed, built and operated by one person.

Rizzado turns a hair profile, the products someone already owns, product scans and climate into concrete decisions: **what to use, what to avoid, what to test next, and why.**

**Site:** [rizzado.com](https://rizzado.com) · The source code is private because it is a live product. This repository explains how it is built and how I make sure it works.

## At a glance

| | |
|---|---|
| **Role** | Solo founder: product, design, engineering, go-to-market |
| **Built with** | AI coding agents (Claude Code and Codex CLI) under tests and evaluation sets |
| **History** | 1,200+ commits, May to November 2026 |
| **Quality** | 170 test files, 200+ scripts for build, test and evaluation, ~40-page internal wiki |

## What the product does

- 🧬 **Living hair profile** from a guided quiz: hair type, porosity, scalp, water hardness, goals
- 🔍 **Ingredient (INCI) scanner:** photograph a label and see whether the product fits your profile
- 🗓️ **Daily routine plan** that adapts to your profile and local weather
- 💬 **Cira,** an assistant grounded in Rizzado's own educational material (retrieval over a vector index)

## Architecture

```mermaid
flowchart LR
    U[Browser / PWA] --> P[Cloudflare Pages<br/>static app + Functions]
    P --> S[(Supabase<br/>auth + Postgres)]
    P --> G[Gemini API<br/>scanner · assistant]
    P --> E[Resend · Lemon Squeezy<br/>email · billing]
    U --> W[Cloudflare Worker<br/>api.rizzado.com]
    W --> KV[(KV)]
    W --> AI[Workers AI<br/>bge-m3 embeddings]
    W --> V[(Vectorize<br/>knowledge base)]
```

The landing page is built with Next.js, compiled to static files and served from the same Pages project.

## Three problems worth describing

### 1. An AI scanner you can trust
Users photograph a product label and Rizzado says whether it fits their hair. A model that sounds confident but is wrong is worse than no answer. So I built a **hand-labeled golden set** of real scans, labeled blind before each run, plus **sealed reserve sets** kept apart for honest measurement. The first time I opened a 31-product reserve, ingredient-class detection scored **93.5% precision and 85.3% recall**. Once a reserve has been used to fix something, I report its later numbers as regression checks, not as accuracy.

### 2. A deterministic engine around the AI
The routine comes from a **deterministic engine**; the model is used only where language or images need interpreting. Answers stay reproducible, and they can be tested.

### 3. Shipping safely as a solo builder
- **170 automated test files** covering auth, billing, trials, onboarding and privacy of logs
- A **pre-commit check** that blocks secrets from ever reaching the browser bundle
- A **preflight** that compares local files against production before each deploy
- An **internal wiki** of about 40 pages, so an agent with no prior context can work on the system safely

---
Andrés Kalaesis · [LinkedIn](https://www.linkedin.com/in/akalaesis/) · [More of my work](https://github.com/kalaesis-dev)
