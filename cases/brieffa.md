# Brieffa — Freelance Design Marketplace (Microfrontends & Dual Payments)

<p align="center">
  <img src="../assets/portfolio/brieffa-01-hero.png" alt="Brieffa Hero Showcase" width="100%" />
</p>

> **Live Platform:** [brieffa.com](https://brieffa.com) · **Status:** Production SaaS (Private Monorepo)  
> **Role:** Full-Stack Product Engineer & Architect (UI/UX, Frontend, Backend, Payments, E2E)

---

## 🎯 The Problem & Product Solution

Hiring freelance designers often breaks down across scattered spreadsheets, manual PIX transfers, unverified portfolios, and zero visibility into project deadlines.

**Brieffa** solves this end-to-end as a production freelance marketplace connecting clients and designers — combining **high-SEO public acquisition (Astro SSR)** with a **realtime interactive platform (React 18 SPA)**, an **isolated moderation admin panel**, and **automated dual-gateway payments (Asaas PIX/Boleto + Stripe)**.

---

## 🔍 Feature Spotlights (Up Close)

<p align="center">
  <img src="../assets/portfolio/brieffa-02-spotlights.png" alt="Brieffa Feature Spotlights" width="100%" />
</p>

### Key Capabilities Built
- **Dual Payment Engine (`PaymentProviderFactory`):** Decoupled payment layer supporting **Asaas** (instant PIX & Boleto in Brazil) and **Stripe** (international cards), with idempotent webhooks and automated status transitions.
- **Realtime Proposals, Forum & Notifications:** Powered by Supabase Realtime with event throttling, Zustand feature stores, and React Query request deduplication.
- **Microfrontend Architecture on Vercel:** Public pages (`/vitrine`, `/designers/[slug]`, `/blog`) served via **Astro SSG/SSR** for maximum SEO, seamlessly paired with **React 18 + Vite** for authenticated workflows (`/painel`, `/projetos`, `/carteira`).
- **Security, Compliance & Quality:** Row Level Security (RLS) across Postgres and Storage buckets, strict Zod validation, LGPD privacy flows, and dedicated **Playwright E2E** suites for payment and core flows.

---

## 🏗️ Engineering Architecture & User Journey

<p align="center">
  <img src="../assets/portfolio/brieffa-03-architecture.png" alt="Brieffa Architecture and User Flow" width="100%" />
</p>

### Tech Stack
`React 18` · `Astro` · `TypeScript` · `Vite` · `Tailwind CSS` · `shadcn/ui` · `Zustand` · `React Query` · `Supabase (Postgres, Auth, Storage, Realtime, RLS)` · `Asaas` · `Stripe` · `React Email` · `Playwright` · `Docker` · `Vercel`

---

<p align="center">
  <a href="../README.md">← Back to Profile</a> · <a href="./jobup.md">Next Case: JobUp →</a>
</p>
