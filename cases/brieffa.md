<p align="right">
  <b>🇺🇸 English</b> · <a href="./pt-BR/brieffa.md">🇧🇷 Português</a>
</p>

# Brieffa — Design Marketplace (Microfrontends & Dual Payments)

<p align="center">
  <img src="../assets/portfolio/en/brieffa-01-hero.png" alt="Brieffa Hero Showcase" width="100%" />
</p>

> **Live Platform:** [brieffa.com](https://brieffa.com) · **Status:** Production SaaS (Private Monorepo)  
> **Role:** Full-Stack Product Engineer & Architect (UI/UX, Microfrontends, Payments, Realtime, E2E)

---

## 01 · Live Project Detail, Submitted Proposals & Proposal Modal

<p align="center">
  <img src="../assets/portfolio/en/brieffa-05-project-proposals.png" alt="Brieffa Project Detail and Proposal Detail Modal" width="100%" />
</p>

---

## 02 · AI Project Creation & Live Checkout Summary

<p align="center">
  <img src="../assets/portfolio/en/brieffa-06-create-checkout.png" alt="Brieffa AI Briefing Creation and Checkout Summary" width="100%" />
</p>

---

## 03 · Winning Proposals Showcase & Transparent Pricing

<p align="center">
  <img src="../assets/portfolio/en/brieffa-02-spotlights.png" alt="Brieffa Real Screens — Vitrine & Pricing" width="100%" />
</p>

---

## 03 · Two-Sided Marketplace Flows (Clients & Designers)

<p align="center">
  <img src="../assets/portfolio/en/brieffa-03-flows.png" alt="Brieffa Real Screens — Client & Designer Journeys" width="100%" />
</p>

---

## 04 · Engineering Architecture & Technical Decisions

<p align="center">
  <img src="../assets/portfolio/en/brieffa-04-architecture.png" alt="Brieffa Architecture" width="100%" />
</p>

- **Microfrontend Monorepo on Vercel:** Public SEO pages (`/vitrine`, `/precos`, `/blog`) run on **Astro SSR/SSG** while authenticated product flows (`/painel`, `/projetos`, `/carteira`) run on **React 18 + Vite**, alongside an isolated **Admin SPA** and **React Email** server.
- **Dual Payment Engine (`PaymentProviderFactory`):** Supports instant **Asaas PIX / Boleto** in Brazil and **Stripe** globally, with idempotent webhooks and dedicated Playwright E2E payment suites.
- **Realtime & Security:** Supabase Postgres + Storage protected by **Row Level Security (RLS)**, throttled Supabase Realtime notifications, private client-designer messaging per proposal, Zustand feature stores, and strict Zod schema validation.

---

<p align="center">
  <a href="../README.md">← Back to Profile</a> · <a href="./jobup.md">Next Case: JobUp →</a>
</p>
