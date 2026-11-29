# Ahmed Elghrabawy

**Full-Stack .NET Developer — Backend Architecture, Performance & Cloud**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/ahmed-elghrabawy)
[![Email](https://img.shields.io/badge/Email-333333?style=flat-square&logo=gmail&logoColor=white)](mailto:ahmedelghrabawy28@gmail.com)
[![Article](https://img.shields.io/badge/Article-Execution%20Plans-0A66C2?style=flat-square)](https://www.linkedin.com/posts/ahmed-elghrabawy_how-to-read-execution-plan-part1-activity-7305247473713762305-UX0h)

I build production systems on .NET and SQL Server, with a focus on performance, reliability, and clean architecture. I currently own the backend architecture of a multi-tenant B2B SaaS product, built as a DDD modular monolith on .NET 10.

📍 Cairo, Egypt · Open to remote, and to relocation across Egypt and the GCC

### Selected impact

| | |
|---|---|
| **90%** | lower QR check-in latency (1,000ms → 60ms) by caching guest records in Redis |
| **~73%** | faster multi-table JOIN query (~1.5s → ~400ms) via execution-plan tuning and read replicas |
| **60–70%** | faster bulk invitation processing with RabbitMQ and Hangfire |
| **50%** | lower monthly Azure costs by moving to memory-optimized SKUs |
| **~48%** | faster integration-test suite (636s → ~330s) with zero flaky failures |
| **1,000+** | concurrent users served in production |

---

## Tech Stack

**Backend**
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![.NET 10](https://img.shields.io/badge/.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-5C2D91?style=flat-square&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)

**Data**
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Architecture**
Clean Architecture · DDD · Modular Monolith · Multi-tenancy · Transactional Outbox/Inbox · ADRs

**Messaging & Background Processing**
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Hangfire](https://img.shields.io/badge/Hangfire-0091EA?style=flat-square)
![SignalR](https://img.shields.io/badge/SignalR-512BD4?style=flat-square)

**Cloud & DevOps**
![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Azure Pipelines](https://img.shields.io/badge/Azure%20Pipelines-2560E0?style=flat-square&logo=azurepipelines&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Testing**
![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=flat-square)
![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?style=flat-square)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)

**Integrations**
![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=flat-square&logo=twilio&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![Authorize.Net](https://img.shields.io/badge/Authorize.Net-1C3F94?style=flat-square)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)

**Frontend & Mobile**
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

---

## Experience

### Special Cards — Full-Stack .NET Developer
*Jan 2026 – Present · Remote, Saudi Arabia · [specialcards.net](https://specialcards.net)*

**Multi-tenant B2B SaaS platform** *(in development)*
- Own the backend architecture: a modular monolith on .NET 10 and SQL Server with DDD bounded contexts, module boundaries enforced by architecture tests in CI, and decisions recorded as ADRs
- Built 3-layer tenant isolation: EF Core query filters, SQL Server Row-Level Security, and composite tenant foreign keys
- Implemented a transactional outbox/inbox for reliable cross-module events with idempotent consumers
- Fixed a race condition that could silently revert role changes by applying pessimistic locking
- Cut integration-test time from 636s to ~330s and eliminated flaky failures by restoring a template database on real SQL Server (Testcontainers)

**Event invitation platform** *(in production)*
- Built the platform end to end on ASP.NET Core MVC and SQL Server for 1,000+ concurrent users
- Cut QR check-in latency from 1,000ms to 60ms by caching guest records in Redis
- Cut a multi-table JOIN query from ~1.5s to ~400ms via execution-plan tuning and SQL Server read replicas
- Cut bulk invitation processing by 60–70% with RabbitMQ and Hangfire, sending via WhatsApp Cloud API and Twilio
- Cut monthly Azure costs by 50% by moving to memory-optimized SKUs while holding performance targets
- Built Azure DevOps CI/CD pipelines (YAML) for test and production; monitored with Azure Monitor, load-tested with k6
- Shipped the Flutter companion app to the App Store and Google Play, with Firebase Cloud Messaging push notifications

### SpaceTech Solutions — Full-Stack .NET Developer
*Jun 2025 – Jan 2026 · Remote, Egypt · Enterprise CRM for a US-based services business*

- Delivered core CRM modules end to end and into production: Sales, Leads, Operations, Invoicing, Payments
- Led a phased, module-by-module migration of a 16,000+ LOC legacy codebase to a standardized architecture
- Integrated Authorize.Net from sandbox to live payment processing, and added a Stripe integration
- Built responsive CRM screens with Razor, JavaScript, and Bootstrap, covering dashboards and the lead-to-payment flow
- Reviewed pull requests in a 5-developer Scrum team, tracking work in Jira

---

## Featured Project

### [GoKid](https://github.com/graducationProject-goKid/gokid-api) — Gamified Child Task & Education Platform
*Tech Lead & Backend Developer · ASP.NET Core 8, EF Core, SQL Server*

- Architected the backend: 20 REST controllers serving 5 user roles, with JWT auth and password-less QR login for children
- Designed a points-and-levels engine with an auditable transaction ledger and 15-tier progression
- Built dual-channel real-time notifications (SignalR + Firebase Cloud Messaging) across 20 notification types
- Integrated Whisper speech-to-text to grade voice tasks, and Kokoro TTS to narrate bilingual stories
- Automated daily operations with Hangfire; tested core logic with xUnit

---

## Writing
- [How to Read an Execution Plan — Part 1](https://www.linkedin.com/posts/ahmed-elghrabawy_how-to-read-execution-plan-part1-activity-7305247473713762305-UX0h) (LinkedIn)

## Education
**Zagazig University** — B.Sc. Computer & Informatics, Information Technology
Graduated Jul 2026 · GPA: 3.94 / 4.0

## Beyond Code
- NASA Space Apps Challenge 2025 — Local 1st Place & Global Nominee
- IEEE Zagazig — Tech Lead (2024–2025), organized workshops and technical events for 100+ student members
- Designed and taught an Advanced .NET Workshop for junior developers (2025)
