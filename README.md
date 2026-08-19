# ALEXANDER DITTO

**Lead Full-Stack Engineer** · Laravel · TypeScript · React

St. Louis, MO | 636-253-2628 | alexdittocareer@gmail.com | [github.com/alexditto](https://github.com/alexditto) | [linkedin.com/in/alexdittodev](https://linkedin.com/in/alexdittodev) | [coffer-dnd.com](https://coffer-dnd.com)

---

## SUMMARY

Full-stack engineer with 6+ years building and operating production Laravel applications end to end — schema and API design through Livewire, React, and TypeScript interfaces. Final technical decision-maker for the Laravel portfolio on a three-developer team, owning architecture, test strategy, CI/CD, and security. Production systems process $400K per month in payments and serve 3,600 users.

---

## TECHNICAL SKILLS

**Languages:** PHP 8+, JavaScript, TypeScript, Go, Python, SQL

**Backend:** Laravel, Livewire, Filament, Eloquent, Reverb, REST API design & versioning, event-driven architecture, queues/Horizon, MySQL, Node.js/Express

**Frontend:** React, Tailwind CSS, Alpine.js, Vite

**Testing:** Pest, PHPUnit, Laravel Dusk, integration testing with mocks and faked vendor responses

**Infrastructure:** DigitalOcean, Laravel Forge, GitHub Actions CI/CD, Linux/Ubuntu, Nginx, Redis, Docker, Laravel Nightwatch

**Integrations & Platforms:** Oracle NetSuite (SuiteScript 2.1, SuiteQL, Suitelets, RESTlets), Dwolla ACH, PayTrace, Google Maps, Anthropic & OpenAI APIs

---

## EXPERIENCE

### Lead Software Developer | Buildingstars International — St. Louis, MO
*Jul 2022 – Present*

- Final technical authority for the Laravel portfolio: own architecture, code review standards, and release approval across 25+ projects while writing production code daily. Lead two-week Scrum sprints and mentor two developers through architecture review and rollout planning.
- Architected the Customer Portal autopay system processing **$400K/month in ACH** via Dwolla (60% autopay) plus PayTrace. Duplicate charges are blocked at three independent layers — unique-instance job locks on queued autopay events, Dwolla metadata keyed to the originating invoice, and an initiated-payment state in NetSuite — while a webhook pipeline tracks each transaction through settlement and reconciles it against the invoice in NetSuite, eliminating manual posting.
- Designed and shipped the **Operations Sales App** in React, TypeScript, and Tailwind — a field tool used daily by ~70 employees that surfaces nearby leads on a Google Maps interface, captures activity, and integrates directly with NetSuite.
- Led Buildingstars' first **Cobalt penetration test** as sole responsible engineer — provisioned staging and sandbox environments, documented every API and route, coordinated testers, and remediated all 10 findings (8 low, 2 medium) within 36 hours.
- Introduced Pest as the organization-wide testing standard and built a **600-test suite** across the portfolio covering payment, authentication, and third-party webhook paths with realistic fixtures, mocks, and faked vendor responses — enabling daily deploys and a **60% reduction in weekly error reports**.
- Own the deployment pipeline end to end: DigitalOcean provisioning, Forge + GitHub Actions CI/CD with automated test gates, zero-downtime releases, and one-command rollback. Migrated observability from Flare to Laravel Nightwatch for real-time error, traffic, and security monitoring.
- Architected and operate the **Customer and Franchise Portals** serving 3,600 users and 1,500 Franchise Owners, and built **Infinite Pipeline**, an event-driven Laravel application for a sister company where appointment-created events fan out to listeners that process payments and notify users unattended — growing recurring revenue from $300 to $2,000 per month.
- Shipped a **retrieval-augmented (RAG) assistant** inside the NetSuite Maps platform, letting non-technical staff query map functionality in natural language instead of consulting documentation — increasing adoption and reducing help desk inquiries.

### Software Developer | ATIS Elevator Inspections — St. Louis, MO
*Feb 2020 – Jul 2022*

- Built an automated proposal platform combining 1,000+ data points across five NetSuite record types, scaling output from under 40 to **3,000+ proposals per month** — an estimated $1.8M in added sales.
- Created a Node.js and Express signature-capture API integrated with NetSuite, deployed on EC2 behind Nginx with PM2 process management.
- Developed NetSuite applications, integrations, and data workflows using SuiteScript 2.1, RESTlets, TypeScript, SuiteQL, and CSV import pipelines.

---

## PROJECTS

**Coffers** — coffer-dnd.com | Laravel, Livewire, Reverb, Tailwind, MySQL

- Solo-built companion app for tabletop campaigns: DMs stock shops, players purchase from them, and transactions post to character inventory in real time over **Laravel Reverb** websockets. Role-scoped authorization across DM and player views, transactional integrity on a closed in-game currency ledger, and a full Pest suite — deployed to DigitalOcean via GitHub Actions and Forge on the same pipeline used in production work.

**GeoElastic** — Go, Elasticsearch

- Address fuzzy-matching and reconciliation API, sub-second matching against a normalized address index.

**Mead Fermentation Dashboard** — TypeScript, Node

- Recipe management, fermentation tracking, and cellar inventory for home brewing.

---

## EDUCATION

**The Southern Baptist Theological Seminary** — Th.M. in Philosophy, 2017 | Advanced M.Div., 2016

**Missouri Baptist University** — B.A. in Biblical Studies, 2013

**LaunchCode** — Software Development Mentorship Program, 2020
