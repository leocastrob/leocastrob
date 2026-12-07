<p align="center">
  <img src="./banner.png" alt="Leonardo Castro — Full Stack & Arquitetura" width="100%" />
</p>

<p align="center">
  <a href="https://portifolio-leonardo-castro.vercel.app/">
    <img src="https://img.shields.io/badge/Portf%C3%B3lio-portifolio--leonardo--castro.vercel.app-e98a3b?style=for-the-badge&logo=vercel&logoColor=0b0f14&labelColor=121821" alt="Portfólio" />
  </a>
  <a href="https://www.linkedin.com/in/leonardo-b-castro/">
    <img src="https://img.shields.io/badge/LinkedIn-leonardo--b--castro-49b8b0?style=for-the-badge&logo=linkedin&logoColor=0b0f14&labelColor=121821" alt="LinkedIn" />
  </a>
  <a href="mailto:leonardobarbosadecastro@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contato-e7ecef?style=for-the-badge&logo=gmail&logoColor=e98a3b&labelColor=121821" alt="Email" />
  </a>
</p>

---

### Olá, eu sou o Leonardo Castro

**Desenvolvedor Full Stack** em São José dos Campos, SP — atuando em sistemas de missão crítica para infraestrutura (pagamentos, monitoramento de equipamentos e gestão de incidentes por vídeo). Trabalho de ponta a ponta no ciclo do software: desenho da arquitetura e contratos de API, implementação de regras de negócio, testes automatizados e entrega em produção com Docker e CI/CD.

> **Como penso engenharia de software**
> - **Contrato antes de código:** defino formato de dados, fronteiras da arquitetura e contrato de API antes de implementar.
> - **Refatoro em vez de empilhar:** prefiro atacar a causa raiz e manter o código desacoplado.
> - **Front, back e infra são um sistema só:** decisões de interface impactam o back-end, e decisões de código impactam o servidor.
> - **Qualidade não é etapa final:** testes automatizados (TDD/BDD) e análise estática (SonarQube) fazem parte do desenvolvimento.
> - **Simples resolve; complexo demais é insegurança.**

---

## Projetos em Destaque

| Projeto | Descrição & Engenharia | Stack | Links |
| :--- | :--- | :--- | :--- |
| **CRM para Gestão de Clínicas** | CRM multi-tenant para clínicas de psicologia cobrindo o ciclo completo (*Agenda → Prontuário LGPD/CFP → Financeiro → Recibo/Prontuário em PDF em memória* + WhatsApp Assistido 1 clique). Multi-tenancy por JWT, constraints anti-concorrência e **418 testes automatizados** (67 suítes). | `Vue 3` `TypeScript` `Node.js` `Express` `Prisma` `PostgreSQL` `Docker` | [Ver no Portfólio](https://portifolio-leonardo-castro.vercel.app/#projetos) |
| **Gestor Financeiro & Assistente IA** | Orquestrador edge 24/7 rodando em um Moto G6 Plus (~3W, ~35 MB RAM no bot): controle financeiro via WhatsApp (Baileys), cadeia **Multi-Cloud de IA** (`Gemini → NVIDIA NIM → OpenRouter`) com circuit-breaker, visão para cupons, áudio (STT/TTS), memória persistente e **26/26 testes**. | `Node.js` `Fastify` `Vue 3` `MariaDB` `IA Multi-Cloud` `Termux` | [Web](https://github.com/leocastrob/gestor-financeiro-web) · [API](https://github.com/leocastrob/gestor-financeiro-api) |
| **Homelab Distribuído & Go/Docker** | Infraestrutura self-hosted em dois nós (Mini PC Linux 100% isolado na LAN + Edge Android 24/7) com 12+ containers, microserviços próprios em **Go** (`distroless` ~16 MB / ~8 MiB RAM), trava de disco `systemd/udev`, hardlinks e proxy Docker somente leitura. | `Go` `Docker` `Linux` `Systemd/udev` `Python` `Observabilidade` | [Ver no Portfólio](https://portifolio-leonardo-castro.vercel.app/#projetos) |
| **Sistemas de Infraestrutura (Produção)** | Atuação profissional em plataformas rodoviárias: pagamentos de pedágio (PIX/cartão, wizard, RBAC granular, CI/CD Docker), migração de painel de monitoramento React → Vue 3 e modernização de portal de incidentes por vídeo com Design System próprio. | `React` `Vue 3` `TypeScript` `TanStack Query` `Pinia` `Docker` | [Detalhes](https://portifolio-leonardo-castro.vercel.app/#projetos) |
| **Portfólio Interativo** | Portfólio autoral com animações GPU em Framer Motion, mockup de notebook 3D interativo, experiência em scrollytelling e currículo PDF atualizado. | `React` `TypeScript` `Tailwind CSS` `Framer Motion` `Vitest` | [Online](https://portifolio-leonardo-castro.vercel.app/) · [Repo](https://github.com/leocastrob/portifolio-leonardo-castro) |

---

## Stack & Ecossistema

**Front-end**  
![TypeScript](https://img.shields.io/badge/TypeScript-121821?style=for-the-badge&logo=typescript&logoColor=49b8b0)
![Vue.js](https://img.shields.io/badge/Vue.js_3-121821?style=for-the-badge&logo=vuedotjs&logoColor=49b8b0)
![React](https://img.shields.io/badge/React-121821?style=for-the-badge&logo=react&logoColor=49b8b0)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-121821?style=for-the-badge&logo=tailwindcss&logoColor=49b8b0)
![Pinia](https://img.shields.io/badge/Pinia-121821?style=for-the-badge&logo=vuedotjs&logoColor=e98a3b)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-121821?style=for-the-badge&logo=reactquery&logoColor=e98a3b)

**Back-end, Dados & Arquitetura**  
![Node.js](https://img.shields.io/badge/Node.js-121821?style=for-the-badge&logo=nodedotjs&logoColor=49b8b0)
![Go](https://img.shields.io/badge/Go-121821?style=for-the-badge&logo=go&logoColor=49b8b0)
![Python](https://img.shields.io/badge/Python-121821?style=for-the-badge&logo=python&logoColor=e98a3b)
![Fastify](https://img.shields.io/badge/Fastify-121821?style=for-the-badge&logo=fastify&logoColor=e7ecef)
![Express](https://img.shields.io/badge/Express-121821?style=for-the-badge&logo=express&logoColor=e7ecef)
![Prisma](https://img.shields.io/badge/Prisma_ORM-121821?style=for-the-badge&logo=prisma&logoColor=49b8b0)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-121821?style=for-the-badge&logo=postgresql&logoColor=49b8b0)
![MariaDB](https://img.shields.io/badge/MariaDB_/_MySQL-121821?style=for-the-badge&logo=mariadb&logoColor=e98a3b)

**Infraestrutura, Qualidade & IA**  
![Docker](https://img.shields.io/badge/Docker-121821?style=for-the-badge&logo=docker&logoColor=49b8b0)
![Linux](https://img.shields.io/badge/Linux-121821?style=for-the-badge&logo=linux&logoColor=e98a3b)
![Nginx](https://img.shields.io/badge/Nginx-121821?style=for-the-badge&logo=nginx&logoColor=49b8b0)
![Jenkins](https://img.shields.io/badge/Jenkins_CI/CD-121821?style=for-the-badge&logo=jenkins&logoColor=e98a3b)
![Vitest](https://img.shields.io/badge/Vitest_/_TDD-121821?style=for-the-badge&logo=vitest&logoColor=49b8b0)
![SonarQube](https://img.shields.io/badge/SonarQube-121821?style=for-the-badge&logo=sonarqube&logoColor=49b8b0)
![IA Multi-Cloud](https://img.shields.io/badge/IA_Multi--Cloud-121821?style=for-the-badge&logo=googlegemini&logoColor=e98a3b)

---

## Formação & Certificações Verificáveis

**Formação Acadêmica & Técnica**
- **Graduação em Análise e Desenvolvimento de Sistemas** — Anhanguera Educacional *(Jan 2025 – Ago 2027)*
- **Desenvolvimento em Python** — SENAI São Paulo *(2025)*
- **Desenvolvimento Front-end** — SENAI São Paulo *(2024)*
- **Gestão de Projetos de TI & Projeto de Sistemas Web** — IFRS Campus Sertão *(2024)*
- **Técnico Integrado em Redes de Sistemas e Telecomunicações** — SENAI São Paulo *(2018 – 2019)*

**Certificações**
- [Arquitetura de Soluções: papel do arquiteto e pensamento sistêmico — Alura](https://cursos.alura.com.br/formalCertificate/072bb415-f35d-427b-b2ad-ce6573674ae3)
- [Auditoria e Arquitetura Computacionais — Anhanguera](https://sada.cogna.com.br)
- [Ciclo de vida de aplicações (Modelagem, Implantação, Monitoramento e Evolução) — Alura](https://cursos.alura.com.br/certificate/d6e7da51-217c-475d-84b8-f91a3162d0ff)
- [Vue 3: componentes, diretivas e reatividade — Alura](https://cursos.alura.com.br/certificate/b13c64ad-69a8-4e6f-8be8-1c1d0cd6422d)
- [Microsoft AI-900 — Serviços de IA em Nuvem (SENAI-SP)](https://www.sp.senai.br/consulta-certificado?qrcode=30224293535/14691065) · [Microsoft PL-900 — Power Platform Fundamentals (SENAI-SP)](https://www.sp.senai.br/consulta-certificado?qrcode=30224293509/14690983)

---

<p align="center">
  Disponível para oportunidades como <strong>Desenvolvedor Full Stack</strong> e conversas sobre arquitetura, sistemas críticos, CI/CD e integrações com IA.
</p>
