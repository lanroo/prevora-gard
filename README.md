# Prevora Gard — Case Study

**Multi-tenant SaaS for occupational health and safety (SST) management in Brazil.**

Prevora Gard is a production SaaS platform that helps companies manage employees, health & safety trainings, compliance alerts, certificates and digital document signing — with company-level isolation, role-based permissions and a platform-owner back office.

> Source code is private (client data and production infrastructure). This repository documents the product, architecture and technical decisions as a public engineering case study.

**Live product:** [prevoresafe.com](https://prevoresafe.com)  
**Platform admin:** [admin.prevoragard.com](https://admin.prevoragard.com)

---

## The problem

Brazilian companies need to keep employee safety records and mandatory trainings (NRs) up to date, prove compliance and deliver valid certificates. Most teams do this with spreadsheets, PDFs scattered across folders and manual expiry tracking — expensive, error-prone and hard to audit.

## The solution

Prevora Gard centralizes the full SST operation in one multi-tenant platform:

- **Employees** — rich profile (personal, contact, address, employment, contract, emergency contact, notes) and training history.
- **Trainings & participants** — enrollment, attendance, grades, approval, recalculation of class occupancy and per-training validity policies.
- **Certificates** — PDF generation from templates with an automatic default template fallback, visual preview and public certificate validation.
- **Digital signatures** — signatory registry with CPF/council data, configurable placement/appearance, signature manifest, hash/evidence chain and **batch signing** of all approved certificates in a class with a single signer (downloadable ZIP with PDFs and manifests).
- **Alerts** — upcoming/expired training alerts and history for companies and platform owners.
- **Billing** — plan catalog (Essencial, Profissional, Corporativo, Enterprise), subscription limits, simulated checkout gateway ready to swap for a real provider.
- **White-label branding (premium)** — company name, subtitle, color and logo applied to the app shell and public validation pages.
- **Company users & roles** — company admins create and manage their own users with Administrator, Manager and Viewer roles; viewers are read-only at the API layer.
- **Platform administration** — global dashboard, companies, users, audit log, billing, alerts and a native database table/SQL console.

---

## Architecture

```mermaid
flowchart LR
    U[Browser] -->|HTTPS| T[Traefik reverse proxy]
    T -->|prevoresafe.com / admin| F[Angular 17 SPA<br/>Node server.js]
    F -->|/api REST + JWT| B[Spring Boot 3.2 API]
    B --> P[(PostgreSQL 16<br/>Flyway migrations)]
    B --> PDF[iText / PDFBox<br/>PDF & certificates]
    T -->|optional| A[Adminer]
    B --> S3[(Local/S3 storage)]
```

- **Backend:** Java 17, Spring Boot 3.2, Spring Security + JWT, JPA + JdbcTemplate, Flyway, iText/PDFBox, Springdoc OpenAPI.
- **Frontend:** Angular 17, Angular Material, custom design system (`ui-*` components), responsive shell (dark sidebar, mobile drawer), IBM Plex fonts, network-first service worker.
- **Database:** PostgreSQL 16 (Flyway migrations V1–V10).
- **Infra:** Docker Compose on a Linux VPS, Traefik with Let's Encrypt, separate admin host routing, Swagger at `/docs` restricted to admin hosts.
- **Multi-tenancy:** every resource is scoped by `company_id` from the authenticated principal; role filter (`PLATFORM_OWNER`, `COMPANY_ADMIN`, `COMPANY_MANAGER`, `COMPANY_VIEWER`) and plan limits enforced server-side.

---

## Technical highlights

- **Batch certificate signing API** — `POST /api/certificate-templates/sign-batch` resolves approved/unsigned participants (by class or IDs), validates signatory/template, signs each certificate server-side and streams a ZIP containing signed PDFs + manifests + `erros.txt` when needed.
- **Certificate fallback pipeline** — auto-creates a default template per company and generates a built-in certificate PDF when no template file exists, allowing signing to work out of the box.
- **Evidence trail** — each signature stores PDF hash, signer IP, user-agent, actor email and a chained evidence hash; public validation uses a stored certificate hash.
- **Premium plan gating** — white-label branding and self-service user management are available on Profissional/Corporativo/Enterprise plans and blocked on the API for others.
- **Platform owner database console** — allow-listed table browsing and guarded single-statement SQL execution with audit events.
- **Design system v2** — complete visual redesign with tokens, IBM Plex typography, flat hairline surfaces, persistent sidebar, real mobile behavior (390–1440px).

---

## Results

- Production deployment with HTTPS, automated Flyway migrations, healthchecks and documented runbooks.
- End-to-end flows validated in production: employee profile, training certificates, batch signing (9 certificates in a single request, valid ZIP with 18 files), company user roles, white-label branding.
- 76 REST paths / 97 operations documented in OpenAPI/Swagger.

---

## Notes

This repository is a showcase. For code walkthroughs or technical interviews, I can share private repository access, architecture details and screenshots on request.

**Author:** [Lanna](https://github.com/lanroo) · [Deevoy](https://deevoy.com)
