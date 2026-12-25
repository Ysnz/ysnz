<h1 align="center">Yasin Zehir</h1>
<p align="center"><b>Senior AI &amp; Full-Stack Engineer</b> · Execution AI · Çankaya, Ankara 🇹🇷</p>

<p align="center">
  I build <b>multi-tenant SaaS products</b>, <b>production AI systems</b> and <b>autonomous SRE agents</b> with Django and Next.js.<br/>
  7+ years in web &amp; AI engineering on AWS, backed by 10+ years in operations management and Fractional CIO advisory.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yasinzhr/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:zehir.yasin@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/ysnz"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

---

## About

- 🚀 At **Execution AI**, I lead engineering for CRM automation (**45+ B2B orgs**), document analysis, audiobook production (**100,000+ books**), and corporate compliance portals.
- 🤖 I build **production AI & agentic workflows** — from multi-provider LLM gateways with tenant metering to an autonomous Sentry-to-PR AI SRE agent (**ViviBookSRE**) and a 7-language storytelling & voice-cloning SaaS (**Nori Tales**).
- 💳 I’ve worked extensively on **payments, ERP & compliance** — Stripe & Paddle idempotent webhooks, Xero/Scoro reconciliation, FatturaPro VAT e-invoicing, Shopify Apps, and Hyperledger Fabric.
- 🧪 I’ve contributed to **6,000+ automated tests** covering duplicate payments, interrupted narration, tenant provisioning, and billing across production systems.
- 🐍 I’ve mentored **500+ learners** in Python, Django, SQL, Git, Docker, and Linux, and advised e-commerce SaaS teams as **Fractional CIO**.

---

## Currently Building

### [Svolgo AI](https://svolgo.ai/) · Multi-tenant vertical AI CRM

- Architected a white-labeled multi-tenant CRM on **Frappe v16 + custom SPA fork** with dedicated sites for **45+ active organizations**, immutable AWS ECR images, and schema-as-code migrations.
- Built a centralized **AI gateway** routing across OpenAI, Gemini, Vertex AI, and OpenRouter with per-tenant usage metering for billing, plus Django/Next.js OCR document-analysis tools, **NIST SP 800-63B** auth compliance, Zapier OAuth, FirstPromoter attribution, and **2,200+ automated tests**.

## More Work at Execution AI

### [ViviBook](https://www.vivibook.ai/en) · Personalized books, audiobooks & autonomous SRE

- Led backend & AI engineering for a **Gemini text-to-speech pipeline** with a Vertex AI fallback (**100,000+ books created**). Added duration-vs-word-count QA to catch silent mid-chapter truncations, stalled-job recovery, and isolated Celery audio queues on **Amazon EKS via Argo CD**.
- Made **Stripe and Paddle** webhooks idempotent, built a PostgreSQL-cached **Paddle churn & revenue KPI dashboard**, and engineered **ViviBookSRE** — an autonomous TypeScript SRE agent (**Sentry → Gemini AI → GitHub PR → Slack approvals + read-only billing RCA**).

### [CLA Malta](https://app.clamalta.com/) · Corporate compliance & accounting automation

- Built an end-to-end Django/PostgreSQL/Celery compliance portal automating Maltese Annual Return & BO filings, live **MBR vs. Inscope AML** reconciliation, autosaved PDF/DOCX/Outlook client packs, and immutable audit trails.
- Automated dual-channel **Xero** payment reconciliation (real-time Zapier webhook + nightly Celery Beat batch safety net) and nightly **Scoro** invoice pre-sync with HTTP 429 rate-limit protection.

## Independent Products & Technical Advisory

### [Nori Tales](https://noritales.com/) · 7-language AI storytelling & voice cloning *(Co-Founder & Lead Architect)*

- Built a 7-language (TR, EN, ES, DE, FR, PT-BR, AR) AI children's picture-book and narration SaaS on **Django 5.2, Next.js 16, Celery/Redbeat, FFmpeg, Cloudflare R2, and Stripe Checkout**.
- Engineered a `plan → write → review → repair` AI state machine with per-attempt cost ledger, failover circuit breakers, **zero-retention parent voice cloning**, Generation Lab (A/B testing), offline-first PWA reading, and **~3,600 automated tests**.

### [Wisersell](https://wisersell.com/) · Cross-border e-commerce SaaS *(Fractional CIO & Solutions Architect)*

- Directed AWS EKS/Terraform/Argo CD cloud governance for a platform serving **1,000+ users across 100+ organizations** and **100,000+ orders/month**.
- Built Wisersell's **AI Service** & FastAPI vector-embedding services automating FedEx/UPS XML/Excel carrier invoice auditing, alongside a containerized **Shopify App** (Node.js/Prisma) and **JTL-Wawi ERP** connector.

---

## Tech Stack

**AI & LLMs**
<p>
<img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" />
<img alt="Gemini" src="https://img.shields.io/badge/Gemini-385EBA?style=for-the-badge&logo=googlegemini&logoColor=white" />
<img alt="Vertex AI" src="https://img.shields.io/badge/Vertex_AI-1967D2?style=for-the-badge&logo=googlecloud&logoColor=white" />
<img alt="OpenRouter" src="https://img.shields.io/badge/OpenRouter-000000?style=for-the-badge&logo=openai&logoColor=white" />
<img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img alt="LlamaIndex" src="https://img.shields.io/badge/LlamaIndex-1A73E8?style=for-the-badge&logo=llama&logoColor=white" />
<img alt="Pinecone" src="https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logo=pinecone&logoColor=white" />
<img alt="Weaviate" src="https://img.shields.io/badge/Weaviate-00B4A6?style=for-the-badge&logo=weaviate&logoColor=white" />
<img alt="FAISS" src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white" />
<img alt="n8n" src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" />
</p>

**Backend & APIs**
<p>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img alt="Django" src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" />
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img alt="Frappe" src="https://img.shields.io/badge/Frappe_v16-0089FF?style=for-the-badge&logo=frappe&logoColor=white" />
<img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
<img alt="Celery" src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white" />
<img alt="GraphQL" src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white" />
<img alt="REST" src="https://img.shields.io/badge/REST-02569B?style=for-the-badge&logo=fastapi&logoColor=white" />
</p>

**Frontend**
<p>
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img alt="React" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img alt="Vue.js" src="https://img.shields.io/badge/Vue.js-266A54?style=for-the-badge&logo=vuedotjs&logoColor=white" />
<img alt="HTMX" src="https://img.shields.io/badge/HTMX-3366CC?style=for-the-badge&logo=htmx&logoColor=white" />
<img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
<img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
</p>

**Data & Databases**
<p>
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
<img alt="Typesense" src="https://img.shields.io/badge/Typesense-D5206A?style=for-the-badge&logo=typesense&logoColor=white" />
<img alt="SQL" src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
</p>

**Cloud & DevOps**
<p>
<img alt="AWS EC2" src="https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white" />
<img alt="AWS EKS" src="https://img.shields.io/badge/AWS_EKS-FF9900?style=for-the-badge&logo=amazoneks&logoColor=white" />
<img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" />
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
<img alt="Helm" src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" />
<img alt="Argo CD" src="https://img.shields.io/badge/Argo_CD-BB482B?style=for-the-badge&logo=argo&logoColor=white" />
<img alt="Terraform" src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" />
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img alt="GitLab CI" src="https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" />
<img alt="Sentry" src="https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white" />
<img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
</p>

**Integrations**
<p>
<img alt="Stripe" src="https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white" />
<img alt="Paddle" src="https://img.shields.io/badge/Paddle-272727?style=for-the-badge&logo=paddle&logoColor=white" />
<img alt="Xero" src="https://img.shields.io/badge/Xero-087C9F?style=for-the-badge&logo=xero&logoColor=white" />
<img alt="Shopify" src="https://img.shields.io/badge/Shopify-7AB55C?style=for-the-badge&logo=shopify&logoColor=white" />
<img alt="Zapier" src="https://img.shields.io/badge/Zapier-FF4A00?style=for-the-badge&logo=zapier&logoColor=white" />
<img alt="Zoho" src="https://img.shields.io/badge/Zoho-C8202F?style=for-the-badge&logo=zoho&logoColor=white" />
<img alt="Hyperledger Fabric" src="https://img.shields.io/badge/Hyperledger_Fabric-121D33?style=for-the-badge&logo=hyperledger&logoColor=white" />
</p>

---

## Selected Experience

| Company | Role | Selected work |
|---|---|---|
| **Execution AI** · 2025–present | Senior AI & Full-Stack Engineer | Svolgo AI (45+ tenants), ViviBook (100K+ books) + ViviBookSRE autonomous agent, CLA Malta compliance portal; 3,500+ automated tests. |
| **Wisersell** · 2023–2026 | Fractional CIO & Solutions Architect | Cloud & AI architecture for a cross-border commerce platform handling **100,000+ orders/month** across 100+ orgs; carrier-auditing AI service & Shopify/ERP apps. |
| **Nori Tales** · 2026 | Co-Founder & Lead Architect | 7-language AI storytelling & zero-retention voice-cloning SaaS with deterministic state machine, cost ledger, and **~3,600 tests**. |
| **TrustMeUp** · 2023–2025 | Senior Backend Engineer | Django REST/GraphQL APIs, Hyperledger Fabric, Stripe, FatturaPro VAT e-invoicing, Remix Shopify App, and CFIAI prototype (430+ PRs). |
| **Nioya** · 2021–2023 | Backend Developer | Backend services for LLM fine-tuning on ML Hub; mobile API and dashboard for **1,000+ users** across three countries. |
| **Moodus** · 2021 | Backend Developer | Integrated online payments and resolved transaction errors on a donation platform. |
| **Nexi** · 2020–2021 | Software Developer | Built APIs and a dashboard to sync inventory and **50,000+ orders per month** across sales channels. |
| **Online Edu** · 2019–2020 | Programming Mentor | Taught Python, Django, SQL, Git, Docker and Linux to **500+ learners** through hands-on projects. |
| **TN Group** · 2008–2019 | Operations Manager | Led operations planning and used SQL to prepare management reports over a 10+ year tenure. |

---

<p align="center"><i>Build systems that outlive the hype.</i></p>
