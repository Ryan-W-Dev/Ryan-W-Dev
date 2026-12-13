<h1 align="center">Ryan Wynn</h1>

<p align="center">
  <strong>Full-Stack Software Engineer | Operations & Partnerships</strong><br>
  React · Next.js · TypeScript · Node.js · PostgreSQL · Supabase · Python
</p>

<p align="center">
  Based in St. Petersburg, Florida · Authorized to work in the U.S. without sponsorship<br>
  Open to full-time roles, contract work and project collaborations
</p>

<p align="center">
  <a href="https://ryanwynn.dev/"><img src="https://img.shields.io/badge/Portfolio-ryanwynn.dev-0F172A?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/ryan-wynn-dev"><img src="https://img.shields.io/badge/LinkedIn-ryan--wynn--dev-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:ryan.james.wynn@gmail.com"><img src="https://img.shields.io/badge/Email-Get_in_touch-0F172A?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## About

I build production systems for daily business operations, from data models and role-based permissions to third-party integrations, audit trails, and failure handling. Most of my work covers document extraction, returns and warranty management, CRM pipelines, and human-in-the-loop AI tools.

Before software engineering, I founded and ran a maritime services company and coordinated healthcare project deployments at Aspen Medical. I have also led partnerships and internal operations tooling at Quantum Media ME. Running operations and client delivery myself shapes how I build. I start with the workflow and the edge cases that break in real life, and I treat access control, validation, and recovery paths as core requirements.

I use AI-assisted development daily, backed by code review, automated database and auth tests, and manual verification before anything ships.

## Selected work

Every system below was built and shipped solo.

| Project | What it does | Built with | Status |
| :--- | :--- | :--- | :--- |
| **[Snapback](#snapback)** | Receipt capture and expense claims with AI field extraction | React, TanStack Start, Supabase, Azure AI | [Live](https://usesnapback.app/) |
| **[Returns and warranty system](#returns-and-warranty-management-system)** | Returns and warranty management for a private client, from intake to closure | Next.js, Supabase, PostgreSQL | Private client app |
| **[Reason & Render](#reason--render)** | Website and customer support portal (past project) | Next.js, NextAuth, HubSpot | Past project · [Site](https://reasonandrender.com/) |
| **[PartsRelay](#partsrelay)** | React frontend for an automotive parts search platform, plus an Astro marketing site | React, TanStack Router, OpenAPI, Astro | [Live](https://site-mauve-seven-33.vercel.app/) |
| **[Issue triage](#issue-triage)** | Agent, MCP server and review API that triage GitHub issues | Python, FastAPI, PostgreSQL, MCP | [Public](https://github.com/Ryan-W-Dev/issue-triage-agent) |
| **[Portfolio](#portfolio)** | Portfolio and CV site with custom GSAP and Lenis interactions | GSAP, Lenis, Vercel | [Live](https://ryanwynn.dev/) |

### Snapback

Production expense and reimbursement system with automated document extraction, human review queues, and formula-preserving Excel exports.

**Role:** Solo developer · **Status:** Live · [usesnapback.app](https://usesnapback.app/)

- Extracts receipt fields and line items with Azure AI Document Intelligence, flagging uncertain values for human review.
- Exports claims to CSV and into company Excel templates while preserving their formulas and formatting.
- Supabase Auth, PostgreSQL and private file storage, with automated tests covering parsing, PDF handling and exports.

<details>
<summary>More detail</summary>

- Photo and PDF uploads, document previews, and parsing for supported flight tickets.
- Expense folders, submission tracking and currency conversion.
- Postmark authentication emails; deployed through GitHub and Vercel.

</details>

`React` `TypeScript` `TanStack Start` `Supabase` `Azure AI Document Intelligence` `PDF.js` `ExcelJS` `Vercel`

### Returns and warranty management system

Private-client returns and warranty management system running daily operations from intake and inspection through manufacturer review, shipment, and closure.

**Role:** Solo developer · **Status:** Private client application (client identity withheld)

- Manufacturer approval and rejection workflows, staff and reviewer roles, multi-factor authentication and full audit history.
- Authenticated server endpoints, database access rules and private document storage.
- Automated application, database and authentication tests; deployed with GitHub Actions and Vercel.

<details>
<summary>More detail</summary>

- Searchable return records with filters and status tracking.
- Shipment statuses, dates and tracking references.
- Excel and CSV exports for reporting.

</details>

`Next.js` `React` `TypeScript` `Supabase` `PostgreSQL` `ExcelJS` `GitHub Actions` `Vercel`

### Reason & Render

Customer support portal and Umbraco site migration for Reason & Render, integrating SSO, HubSpot ticketing, and validated lead pipelines.

**Role:** Solo developer · **Status:** Past project · [reasonandrender.com](https://reasonandrender.com/)

- Support portal with Google and Microsoft sign-in, HubSpot ticketing and file attachments.
- Validated server-side inquiry forms that send leads to HubSpot with source-page attribution and duplicate protection.
- Migrated the site from Umbraco to repository-managed content and media, deployed on Vercel.

<details>
<summary>More detail</summary>

- Responsive service and industry pages built from reusable components.
- Playwright browser checks for navigation, forms and key interactions.

</details>

`Next.js` `React` `TypeScript` `Tailwind CSS` `HubSpot` `NextAuth` `Playwright` `Vercel`

### PartsRelay

React frontend for an existing automotive parts backend, built from the product design for workshop staff and service advisors. I also built the static Astro marketing site.

**Role:** Solo frontend developer · **Status:** [Live](https://site-mauve-seven-33.vercel.app/)

- Search creation, history and result details, with complete loading and error states.
- Contacts, team management, workspace settings and role-aware access.
- English and Italian interfaces, typed OpenAPI integration, and automated checks for sessions, permissions, forms and responsive layouts.
- Marketing site ([live](https://site-mauve-seven-33.vercel.app/)) in English, German, French, Spanish and Italian, with product pages, a VIN check tool, guides and a journal.

`React` `TypeScript` `TanStack Router` `TanStack Query` `Tailwind CSS` `OpenAPI` `Bun` `Vite` `Astro`

### Portfolio

Static portfolio and CV site on Vercel with custom GSAP and Lenis interactions and automated build-time verification.

**Role:** Solo developer · **Status:** Live · [ryanwynn.dev](https://ryanwynn.dev/)

- Responsive layouts and a downloadable CV, with custom interactions in GSAP and Lenis that respect reduced-motion settings.
- Keyboard controls for the project gallery and visible focus states, plus page metadata and structured data.
- Every Vercel build runs automated checks on the page copy, local assets, the CV and HTTP behavior.

`HTML` `CSS` `JavaScript` `GSAP` `Lenis` `Vercel`

### Issue triage

Public Python tools that label GitHub issues, check for duplicates and draft a first reply. Writes are off by default.

**Role:** Solo developer · **Status:** Public · [issue-triage-agent](https://github.com/Ryan-W-Dev/issue-triage-agent) · [issue-triage-mcp](https://github.com/Ryan-W-Dev/issue-triage-mcp) · [issue-triage-service](https://github.com/Ryan-W-Dev/issue-triage-service)

- Command-line agent that does a dry run by default, with a label allowlist and a ten-case eval set against a fixture repo.
- MCP server that gives any MCP client the same guarded tools.
- FastAPI service that queues GitHub webhooks, stores a proposed decision, and waits for a person to approve it before anything is written to GitHub. A live instance runs in stub mode, with API docs at [issue-triage-service.onrender.com/docs](https://issue-triage-service.onrender.com/docs).

`Python` `FastAPI` `PostgreSQL` `Docker` `MCP` `Anthropic` `GitHub API`

## Currently building

- **Windows quoting and document tool:** desktop app in Tauri, Rust, React and TypeScript with Word and PDF templates, quote calculations, saved drafts, document versioning and PDF/DOCX export.
- **Focus areas:** backend architecture, SQL, and automated testing.

## Tech stack

| Area | Tools |
| :--- | :--- |
| **Languages** | TypeScript, JavaScript, Python, SQL |
| **Frontend** | React, Next.js, TanStack Start, TanStack Router, TanStack Query, Tailwind CSS, shadcn/ui, GSAP, Lenis |
| **Backend and data** | Node.js, FastAPI, REST APIs, OpenAPI, PostgreSQL, Supabase |
| **AI and integrations** | Azure AI Document Intelligence, Anthropic, MCP, LLM integrations, HubSpot, Postmark, PDF.js, ExcelJS |
| **Auth and security** | Supabase Auth, NextAuth, OAuth, role-based access, multi-factor authentication |
| **Testing** | Playwright, Vitest, accessibility checks, database integration tests |
| **Cloud and Microsoft** | Azure, Microsoft 365 |
| **Delivery** | GitHub Actions, Docker Compose, Vite, Bun, Vercel |
| **Also used** | Tauri, Rust, Astro, Umbraco |

## Experience

| Role | Organization | Dates |
| :--- | :--- | :--- |
| **Full-Stack Software Engineer** | Self-employed | Sep 2025 to present |
| **Head of Growth & Partnerships** | Quantum Media ME, Dubai | Apr 2026 to present |
| **Project Manager** | RedFilo Events GROUP | Nov 2024 to Apr 2026 |
| **Founder** | Smooth Sailing | Nov 2021 to Aug 2025 |
| **Project Specialist** | Aspen Medical | Nov 2020 to Aug 2021 |
| **Fitness Class Instructor** | Haddins | Dec 2018 to Nov 2020 |

- **Quantum Media ME:** signed partnerships and built the team's internal operations tooling, which connects the CRM to partner and campaign data. I also wrote the scripts that automate reporting and built the AI tooling the content team uses.
- **RedFilo Events GROUP:** led client meetings and contracts, managed event design and implementation, and coordinated suppliers to keep schedules and setup on track.
- **Smooth Sailing:** founded and ran a maritime services company, scoping client requirements and coordinating technical partners.
- **Aspen Medical:** coordinated healthcare project deployments, timelines, documentation and stakeholder communication.
- **Haddins:** led group fitness classes, planned daily workout sessions, and managed class schedules.

## Get in touch

I'm open to full-time or contract roles in full-stack and AI engineering, operations, project coordination, partnerships, and business development.

[LinkedIn](https://www.linkedin.com/in/ryan-wynn-dev) · [Email](mailto:ryan.james.wynn@gmail.com) · [Portfolio](https://ryanwynn.dev/)
