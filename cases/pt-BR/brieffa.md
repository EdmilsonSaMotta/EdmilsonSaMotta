<p align="right">
  <a href="../brieffa.md">🇺🇸 English</a> · <b>🇧🇷 Português</b>
</p>

# Brieffa — Marketplace de Design (Microfrontends & Pagamento Dual)

<p align="center">
  <img src="../../assets/portfolio/pt-BR/brieffa-01-hero.png" alt="Brieffa Hero Showcase" width="100%" />
</p>

> **Plataforma ao Vivo:** [brieffa.com](https://brieffa.com) · **Status:** SaaS em Produção (Monorepo Privado)  
> **Papel:** Engenheiro de Produto Full-Stack & Arquiteto (UI/UX, Microfrontends, Pagamentos, Realtime, E2E)

---

## 01 · Detalhe do Projeto, Publicações Enviadas & Modal da Proposta

<p align="center">
  <img src="../../assets/portfolio/pt-BR/brieffa-05-project-proposals.png" alt="Brieffa Detalhe do Projeto e Modal de Proposta" width="100%" />
</p>

---

## 02 · Criação de Novo Projeto com IA & Resumo do Checkout

<p align="center">
  <img src="../../assets/portfolio/pt-BR/brieffa-06-create-checkout.png" alt="Brieffa Criação de Projeto com IA e Resumo de Checkout" width="100%" />
</p>

---

## 03 · Vitrine de Propostas Vencedoras & Precificação Transparente

<p align="center">
  <img src="../../assets/portfolio/pt-BR/brieffa-02-spotlights.png" alt="Brieffa Telas Reais — Vitrine e Preços" width="100%" />
</p>

---

## 03 · Jornadas dos Dois Lados do Marketplace (Clientes & Designers)

<p align="center">
  <img src="../../assets/portfolio/pt-BR/brieffa-03-flows.png" alt="Brieffa Telas Reais — Fluxos para Clientes e Designers" width="100%" />
</p>

---

## 04 · Engenharia, Arquitetura & Decisões Técnicas

<p align="center">
  <img src="../../assets/portfolio/pt-BR/brieffa-04-architecture.png" alt="Brieffa Arquitetura" width="100%" />
</p>

- **Monorepo de Microfrontends na Vercel:** páginas públicas de alto SEO (`/vitrine`, `/precos`, `/blog`) em **Astro SSR/SSG**, integradas à plataforma autenticada em **React 18 + Vite**, painel **Admin SPA** isolado e servidor **React Email**.
- **Motor de Pagamento Dual (`PaymentProviderFactory`):** suporta **Asaas (PIX/Boleto instantâneo no Brasil)** e **Stripe (internacional)**, com webhooks idempotentes e suítes E2E dedicadas em Playwright.
- **Tempo Real & Segurança:** Supabase Postgres + Storage protegidos por **Row Level Security (RLS)**, notificações realtime com throttling, canal privado de feedback por proposta, stores Zustand isolados por feature e validação estrita com Zod.

---

<p align="center">
  <a href="../../README.pt-BR.md">← Voltar ao Perfil</a> · <a href="./jobup.md">Próximo Case: JobUp →</a>
</p>
