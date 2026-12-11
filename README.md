# Rizzado · case study

Rizzado is a hair-routine app for people with wavy, curly and coily hair in Latin America. It turns a hair profile, the products someone already owns, product scans and climate into concrete decisions: what to use, what to avoid, what to test next, and why.

I designed, built and operate it alone, working with AI coding agents (Claude Code and Codex CLI). The source code is private because it is a live product; this repository explains how it is built and how I make sure it works.

**Live:** [rizzado.com](https://rizzado.com)

## Architecture

```
Browser (PWA) ──► Cloudflare Pages  ── static app + Pages Functions (rizzado.com)
                        │
                        ├──► Supabase (auth + Postgres)
                        ├──► Gemini API (ingredient scanner, assistant, water hardness)
                        └──► Resend (transactional email) · Lemon Squeezy (billing)

api.rizzado.com ──► Cloudflare Worker
                        ├──► KV (access and session state)
                        ├──► Workers AI (bge-m3 embeddings)
                        └──► Vectorize (knowledge base for the assistant's retrieval)

Landing page: Next.js, compiled to static files and served from the same Pages project.
```

## Three problems worth describing

**1. An ingredient scanner you can trust.** Users photograph a product label and Rizzado says whether it fits their hair. A model that sounds confident but is wrong is worse than no answer, so I built a hand-labeled golden set of real scans, with labels set blind before each run and a held-out test split that is the only number I report. Every change to the scanner is measured against it.

**2. A deterministic engine around the AI.** The routine itself comes from a deterministic engine; the model is used where language or images need interpreting. This keeps answers reproducible and lets me test them.

**3. Shipping safely as a solo builder.** 170 automated test files (auth, billing, trials, onboarding, privacy of logs), a pre-commit check that blocks secrets from reaching the browser bundle, and a preflight that compares local files against production before each deploy. An internal wiki of about 40 pages documents the system so an agent with no context can work on it.

## Numbers

- 1,200+ commits between May and November 2026
- 170 test files, 200+ npm scripts for build, test and evaluation

---
Andrés Kalaesis · [LinkedIn](https://www.linkedin.com/in/akalaesis/)
