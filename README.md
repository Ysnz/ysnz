<h1 align="center">Yasin Zehir</h1>
<p align="center"><b>Senior AI &amp; Full-Stack Engineer</b> · Execution AI · Çankaya, Ankara 🇹🇷</p>

<p align="center">
  I build <b>multi-tenant SaaS products</b> and <b>AI applications</b> with Django and Next.js.<br/>
  6+ years in web development, from API design to production deployments on AWS.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yasinzhr/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:zehir.yasin@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/ysnz"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

---

## About

- 🚀 At **Execution AI**, I build tools for CRM automation, document analysis and audiobook production.
- 💳 I’ve worked on **payments and donations**, from Stripe webhooks to transaction tracking with Hyperledger Fabric.
- 🧪 I write **automated tests** for the cases that are easy to miss, like duplicate payments, interrupted narration and billing across tenants.
- 🐍 I’ve taught **500+ learners** how to build and deploy Python and Django applications.

---

## Currently Building

### [Svolgo AI](https://svolgo.ai/) · Multi-tenant CRM

- Designed the CRM so each organization has its own site. Built an **AI gateway** that routes requests across language models and measures each tenant’s usage for billing.
- Built document analysis tools with **Django and Next.js** and automated email and SMS follow-ups in Frappe.

## More Work at Execution AI

### [ViviBook](https://www.vivibook.ai/en) · Personalized audiobooks

- Built a **Gemini text-to-speech pipeline** with a Vertex AI fallback. A recording can end mid-chapter and still be a valid audio file, so I compare its duration with the word count to flag incomplete narration.
- Made **Stripe and Paddle** webhook handling idempotent so retries don’t create duplicate audiobook jobs. Added recovery for stalled jobs and deployed workers on Amazon EKS with Argo CD.

### CLA Malta · Accounting automation

- Scheduled nightly **Scoro** invoice updates and **Xero** payment reconciliation with Celery Beat. Handled API rate limits and made open invoices available through Zapier.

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
<img alt="Celery" src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white" />
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img alt="GraphQL" src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white" />
<img alt="REST" src="https://img.shields.io/badge/REST-02569B?style=for-the-badge&logo=fastapi&logoColor=white" />
</p>

**Frontend**
<p>
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img alt="Vue.js" src="https://img.shields.io/badge/Vue.js-266A54?style=for-the-badge&logo=vuedotjs&logoColor=white" />
<img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
<img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
</p>

**Data & Databases**
<p>
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
<img alt="SQL" src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
</p>

**Cloud & DevOps**
<p>
<img alt="AWS EC2" src="https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white" />
<img alt="AWS EKS" src="https://img.shields.io/badge/AWS_EKS-FF9900?style=for-the-badge&logo=amazoneks&logoColor=white" />
<img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" />
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
<img alt="Argo CD" src="https://img.shields.io/badge/Argo_CD-BB482B?style=for-the-badge&logo=argo&logoColor=white" />
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img alt="GitLab CI" src="https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" />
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
| **Execution AI** · 2025–present | Senior AI & Full-Stack Engineer | Svolgo AI, ViviBook and CLA Malta. Contributed to test suites covering tenant setup, usage billing, audio quality and payments. |
| **TrustMeUp** · 2023–2025 | Backend Developer | Built Django REST and GraphQL APIs, optimized PostgreSQL queries and managed Hyperledger Fabric for donation tracking. |
| **Wisersell** · 2023–2024 | CIO Consultant | Advised on technology strategy for a cross-border commerce platform handling **100,000+ orders per month**. |
| **Nioya** · 2021–2023 | Backend Developer | Built backend services for language model fine-tuning on ML Hub and a mobile app and dashboard for **1,000+ users** across three countries. |
| **Moodus** · 2021 | Backend Developer | Integrated online payments and resolved transaction errors on a donation platform. |
| **Nexi** · 2020–2021 | Software Developer | Built APIs and a dashboard to sync inventory and **50,000+ orders per month** across sales channels. |
| **Online Edu** · 2019–2020 | Programming Mentor | Taught Python, Django, SQL, Git, Docker and Linux through hands-on projects. |
| **Freelance** · 2019–2020 | Full-Stack Developer | Built web applications and backend services for remote clients. |
| **TN Group** · 2008–2019 | Operations Manager | Led operations planning and used SQL to prepare management reports. |

---

<p align="center"><i>Build systems that outlive the hype.</i></p>
