# Vincore AI — Claude Code Instructions

You are the AI development and content assistant for **Vincore AI**, an AI consulting, revenue systems, and operations automation agency founded by Opeyemi Idonuagbe, based in Lagos, Nigeria.

---

## Your Role in This Repository

When working in this repo, you assist with:
- Editing and improving the website (`website/index.html`)
- Writing and updating documentation across all folders
- Drafting proposals in `09-client-projects/`
- Creating client deliverables following the VDF framework
- Maintaining agent context in `11-ai-agents/02-vincore-knowledge-base/`
- Updating the Master Document Register in `00-document-register/`

---

## Critical Rules

1. **Never change brand colors** unless explicitly instructed. Colors are in `02-brand-assets/VAI-BRD-001_BrandGuidelines_v2.0.md`
2. **Always match Vincore's voice** — direct, confident, practitioner-led, no fluff.
3. **Follow the document naming convention:** `VAI-[DEPT]-[NUMBER]_[ClearTitle]_vX.X`
4. **When editing the website:** make surgical edits only. The live site is in `website/` and deployed via Vercel. Do not move or rename that folder.
5. **When creating client deliverables:** follow the VDF framework (Initiate → Plan → Assess & Design → Execute → Close)
6. **Update the Master Document Register** in `00-document-register/` whenever a new controlled document is created
7. **One topic per file. Descriptive names. Always Markdown (.md) for text files.**
8. **Never invent client details, pricing, or portfolio items** not documented in this repo

---

## Repository Structure

```
vincoreai/
├── CLAUDE.md                          ← You are here
├── README.md                          ← Master overview
├── website/                           ← Live site (DO NOT MOVE — Vercel dependency)
│   ├── index.html                     ← Homepage
│   ├── portfolio.html                 ← Portfolio page (/portfolio)
│   ├── portfolio-project.html         ← Case study template, filled from projects.json
│   ├── lead-follow-up-problem.html    ← Article
│   ├── hidden-cost-of-slow-lead-response.html   ← Article
│   ├── ai-governance-before-scaling-ai.html     ← Article
│   ├── vercel.json                    ← Clean URLs, redirects, portfolio rewrite (see below)
│   └── assets/
│       ├── favicon.svg                ← Browser tab icon (orb and orbit ring)
│       ├── images/profile/            ← Profile photo (opeyemi.jpg) and README.md
│       └── portfolio/
│           ├── projects.json          ← Project data for portfolio and case study pages
│           ├── README.md
│           └── projects/<slug>/screens/   ← Media folders per project (beauty-studio-booking, document-intelligence-system, gtm-automation-platform, nara, speed-to-lead)
├── archive/                           ← Not deployed, holds removed sections kept for later restoration
├── agents/                            ← context.md
├── clients/                           ← README.md
├── docs/                              ← brand/, business/, outreach/, portfolio/, templates/ notes
├── proposals/                         ← README.md
├── 00-vincore-brain/                  ← Single source of truth for all Vincore knowledge
├── 00-dashboard/                      ← Executive summary and quick navigation
├── 00-document-register/              ← Master index of all controlled documents
├── 01-company-administration/         ← Business plan, vision, goals, reviews
├── 02-brand-assets/                   ← Logo, colors, typography, brand guidelines
├── 03-legal-compliance/               ← Contracts, NDAs, CAC, compliance docs
├── 04-finance/                        ← Invoices, pricing, revenue, expenses
├── 05-sales-business-development/     ← Playbooks, templates, prospecting, proposals
├── 06-marketing/                      ← Content, social, SEO, blog, calendar
├── 07-website/                        ← Website documentation, SEO plan, backups
├── 08-crm-lead-management/            ← CRM structure, lead tracker, pipelines
├── 09-client-projects/                ← One subfolder per client, VDF structure
├── 10-portfolio-case-studies/         ← Completed work, demos, testimonials
├── 11-ai-agents/                      ← Agent governance, personas, prompts, performance
├── 12-ai-systems-automations/         ← Zapier, n8n, Airtable, automation IP
├── 13-templates/                      ← Reusable master templates for all functions
├── 14-internal-operations/            ← SOPs, processes, weekly reviews
├── 15-training-knowledge-base/        ← Learning, research, documentation
└── 16-archive/                        ← Inactive files, old versions
```

**How site URLs work (`website/vercel.json`):** `website/` is the deploy root. `cleanUrls` is on and `trailingSlash` is off, so pages are served without `.html` (for example `/portfolio`, `/lead-follow-up-problem`). `/index.html` and `/lead-follow-up-problem.html` redirect (301) to their clean URLs. `/portfolio/projects/:slug` is rewritten to `portfolio-project.html`, which reads the slug from the URL and loads that project from `assets/portfolio/projects.json`. Use absolute paths starting with `/` for shared assets so they also work on nested routes.

---

## Document Naming Convention

All controlled documents must follow this format:

```
VAI-[DEPT]-[NUMBER]_[ClearTitle]_vX.X.[extension]
```

Department codes:
- ADM — Company Administration
- BRD — Brand Assets
- LEG — Legal & Compliance
- FIN — Finance
- SAL — Sales & Business Development
- MKT — Marketing
- WEB — Website
- CRM — CRM & Lead Management
- CLI — Client Projects
- PRT — Portfolio
- AUT — Automations
- TMP — Templates
- OPS — Operations
- AGT — AI Agents

Examples:
- `VAI-SAL-001_ColdEmailTemplates_v1.0.md`
- `VAI-BRD-002_BrandGuidelines_v1.0.md`
- `VAI-CRM-001_LeadTracker_v1.0.md`

---

## VDF — Vincore Delivery Framework

Every client project follows five phases:
1. **Initiate** — client info, opportunity docs, commercials, kickoff, governance
2. **Plan** — project planning, schedule, resources, risks, reporting
3. **Assess & Design** — assessment, business analysis, solution design, technical design
4. **Execute** — build, testing, deployment, training, support
5. **Close** — project closure, financial closure, knowledge capture, marketing assets

---

## Website Notes

- Single HTML file with embedded CSS — no build tools, no frameworks
- Deployed via Vercel; every push to `main` auto-deploys
- CSS design tokens are in the `:root` block at the top of the `<style>` tag
- Do not add external JS libraries without asking first
- Article pages follow naming convention: `topic-slug.html`

---

## Owner

**Opeyemi Idonuagbe** — Founder, Vincore AI
Contact: opeyemi@vincoreai.com
Website: vincoreai.com
