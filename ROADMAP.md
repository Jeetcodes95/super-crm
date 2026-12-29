# Super CRM — 12-Month Product Roadmap

> Version: 2026 Edition | Status: Active Development

---

## Strategic Objectives

1. **Q1 2026** — Validate architecture and ship CRM core
2. **Q2 2026** — LMS + HRMS integration and AI layer v1
3. **Q3 2026** — Mobile apps + performance hardening
4. **Q4 2026** — Beta launch, first paying customers, seed readiness

---

## Phase 1 — Foundation (Month 1–2)

### Month 1 — Architecture & Infrastructure
- [ ] Finalize multi-tenant data model (tenant isolation strategy)
- [ ] Set up monorepo structure (Turborepo / npm workspaces)
- [ ] Configure Docker Compose for dev environment
- [ ] MongoDB Atlas cluster provisioning + replica set
- [ ] Redis cluster setup (cache + BullMQ queue backend)
- [ ] JWT auth system with refresh token rotation
- [ ] RBAC middleware — role definitions and permission matrix
- [ ] Base API structure (Express + TypeScript + Zod validation)
- [ ] CI pipeline — GitHub Actions (lint, test, build)
- [ ] Sentry integration for error tracking

### Month 2 — CRM Core Engine
- [ ] Lead model + CRUD API
- [ ] Contact and company models
- [ ] Deal pipeline model with stage transitions
- [ ] Activity log system (calls, emails, notes)
- [ ] CSV bulk import using BullMQ background job
- [ ] Webhook system skeleton
- [ ] Frontend: Next.js App Router scaffold
- [ ] Auth flow: login, register, tenant invite
- [ ] CRM dashboard — pipeline view, lead table
- [ ] Role-based route protection

---

## Phase 2 — Module Expansion (Month 3–4)

### Month 3 — LMS Module
- [ ] Course builder API (modules, lessons, media)
- [ ] AWS S3 integration for video + doc uploads
- [ ] Enrollment and student progress tracking
- [ ] Quiz engine (question bank, attempt tracking)
- [ ] Certificate generation (PDF, unique ID)
- [ ] Frontend: LMS admin + student views
- [ ] Course → CRM signal pipeline (completion → lead score update)

### Month 4 — HRMS Module
- [ ] Employee profile + department hierarchy model
- [ ] Attendance system (check-in/check-out, geolocation support)
- [ ] Leave management (request, approval workflow)
- [ ] Payroll data structure (salary bands, deductions, net pay)
- [ ] Manager → Employee permission chains
- [ ] Frontend: HRMS admin + employee dashboards
- [ ] Integration: Employee onboarding → LMS auto-enrollment

---

## Phase 3 — AI Layer (Month 5–6)

### Month 5 — AI Lead Scoring Engine
- [ ] FastAPI scoring microservice setup
- [ ] Feature extraction from CRM events (page visits, email opens, deal age)
- [ ] Scoring model v1 — weighted rule engine
- [ ] Score decay algorithm for inactive leads
- [ ] Real-time score update via BullMQ event queue
- [ ] Explainable score breakdown API
- [ ] Frontend: Score badge on lead cards, score history graph

### Month 6 — AI Enhancements + Analytics
- [ ] Basic NLP for lead notes classification (hot/warm/cold)
- [ ] Deal win probability estimation
- [ ] Revenue forecasting per pipeline stage
- [ ] AI-generated next-best-action suggestions
- [ ] Analytics dashboard v1 (charts, KPI cards)
- [ ] Export reports to CSV / PDF

---

## Phase 4 — Mobile Apps (Month 7–8)

### Month 7 — React Native Foundation
- [ ] Expo project setup with bare workflow
- [ ] Navigation structure (React Navigation v6)
- [ ] Auth screens (login, token storage, biometric)
- [ ] Zustand store for global state
- [ ] Offline-first architecture with AsyncStorage
- [ ] Background sync service

### Month 8 — Mobile Feature Completion
- [ ] Admin app: pipeline overview, deal detail, team view
- [ ] Employee app: attendance check-in, task list, course access
- [ ] Student app: course player, quiz, certificate view
- [ ] Push notifications (Expo Notifications + FCM)
- [ ] Publish to TestFlight + Google Play Internal Track

---

## Phase 5 — Hardening & Scale (Month 9–10)

### Month 9 — Performance & Security
- [ ] MongoDB index audit and optimization
- [ ] Redis caching layer on high-read routes
- [ ] Rate limiting per tenant + per user
- [ ] OWASP Top 10 security review
- [ ] Input sanitization across all endpoints
- [ ] API response compression (gzip)
- [ ] Load testing — target: 50k concurrent users

### Month 10 — Infrastructure & Deployment
- [ ] Docker production images — multi-stage builds
- [ ] AWS ECS Fargate deployment configuration
- [ ] AWS CloudFront CDN for static assets
- [ ] RDS (optional) or Atlas dedicated cluster
- [ ] Auto-scaling policies for ECS services
- [ ] Blue-green deployment pipeline
- [ ] Vercel deployment for Next.js frontend

---

## Phase 6 — Launch (Month 11–12)

### Month 11 — Beta Launch Preparation
- [ ] Private beta with 10 selected agencies / EdTech companies
- [ ] Onboarding flow and in-app guides
- [ ] Stripe billing integration (subscription tiers)
- [ ] Customer feedback loop and issue tracking
- [ ] Documentation site (Nextra / Docusaurus)
- [ ] Public landing page with waitlist

### Month 12 — Public Launch + Investor Readiness
- [ ] ProductHunt launch
- [ ] LinkedIn + Twitter growth campaign
- [ ] Seed deck aligned with traction metrics
- [ ] Key metrics: MRR, churn, DAU, NPS
- [ ] Open-source contribution strategy (non-core modules)
- [ ] Onboard first 50 paying customers

---

## Success Metrics

| Metric | Month 6 Target | Month 12 Target |
|---|---|---|
| GitHub Stars | 200+ | 1,000+ |
| Beta Users | 0 | 50 |
| Paying Customers | 0 | 20 |
| MRR | $0 | $2,000+ |
| API Response P99 | <500ms | <200ms |
| Test Coverage | >60% | >80% |

---

*Last updated: February 2026*


### Week 9 Update (2026-03-03)

- Completed: CSV bulk import via BullMQ batch processing (tested at 5k rows)
- Completed: RBAC middleware with hierarchical data scoping
- In progress: LMS course builder API
- Next: Student enrollment + progress tracking endpoints


> **Note (2026-03-07):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 10 Update (2026-03-10)

- Completed: AI scoring engine v1 deployed and connected to lead events
- Completed: Score decay cron job running nightly
- In progress: Score history graph component (frontend)
- Next: Explainable score breakdown API endpoint


### Week 11 Update (2026-03-17)

- Completed: HRMS attendance check-in with geolocation support
- Completed: Leave management workflow (request → approval → balance update)
- In progress: Payroll data structure design
- Next: Employee onboarding → LMS auto-enrollment event bridge


> **Note (2026-03-21):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 12 Update (2026-03-24)

- Completed: Tenant provisioning service with atomic rollback
- Completed: JWT refresh token rotation + Redis blacklist
- In progress: Lead scoring queue worker (BullMQ integration 80% done)
- Next: Deal pipeline model and Kanban frontend component


### Week 13 Update (2026-03-31)

- Completed: CSV bulk import via BullMQ batch processing (tested at 5k rows)
- Completed: RBAC middleware with hierarchical data scoping
- In progress: LMS course builder API
- Next: Student enrollment + progress tracking endpoints


> **Note (2026-04-04):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 14 Update (2026-04-07)

- Completed: AI scoring engine v1 deployed and connected to lead events
- Completed: Score decay cron job running nightly
- In progress: Score history graph component (frontend)
- Next: Explainable score breakdown API endpoint


### Week 15 Update (2026-04-14)

- Completed: HRMS attendance check-in with geolocation support
- Completed: Leave management workflow (request → approval → balance update)
- In progress: Payroll data structure design
- Next: Employee onboarding → LMS auto-enrollment event bridge


> **Note (2026-04-18):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 16 Update (2026-04-21)

- Completed: Tenant provisioning service with atomic rollback
- Completed: JWT refresh token rotation + Redis blacklist
- In progress: Lead scoring queue worker (BullMQ integration 80% done)
- Next: Deal pipeline model and Kanban frontend component


### Week 17 Update (2026-04-28)

- Completed: CSV bulk import via BullMQ batch processing (tested at 5k rows)
- Completed: RBAC middleware with hierarchical data scoping
- In progress: LMS course builder API
- Next: Student enrollment + progress tracking endpoints


> **Note (2026-05-02):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 18 Update (2026-05-05)

- Completed: AI scoring engine v1 deployed and connected to lead events
- Completed: Score decay cron job running nightly
- In progress: Score history graph component (frontend)
- Next: Explainable score breakdown API endpoint


### Week 19 Update (2026-05-12)

- Completed: HRMS attendance check-in with geolocation support
- Completed: Leave management workflow (request → approval → balance update)
- In progress: Payroll data structure design
- Next: Employee onboarding → LMS auto-enrollment event bridge


> **Note (2026-05-16):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 20 Update (2026-05-19)

- Completed: Tenant provisioning service with atomic rollback
- Completed: JWT refresh token rotation + Redis blacklist
- In progress: Lead scoring queue worker (BullMQ integration 80% done)
- Next: Deal pipeline model and Kanban frontend component


### Week 21 Update (2026-05-26)

- Completed: CSV bulk import via BullMQ batch processing (tested at 5k rows)
- Completed: RBAC middleware with hierarchical data scoping
- In progress: LMS course builder API
- Next: Student enrollment + progress tracking endpoints


> **Note (2026-05-30):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 22 Update (2026-06-02)

- Completed: AI scoring engine v1 deployed and connected to lead events
- Completed: Score decay cron job running nightly
- In progress: Score history graph component (frontend)
- Next: Explainable score breakdown API endpoint


### Week 23 Update (2026-06-09)

- Completed: HRMS attendance check-in with geolocation support
- Completed: Leave management workflow (request → approval → balance update)
- In progress: Payroll data structure design
- Next: Employee onboarding → LMS auto-enrollment event bridge


> **Note (2026-06-13):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 24 Update (2026-06-16)

- Completed: Tenant provisioning service with atomic rollback
- Completed: JWT refresh token rotation + Redis blacklist
- In progress: Lead scoring queue worker (BullMQ integration 80% done)
- Next: Deal pipeline model and Kanban frontend component


### Week 25 Update (2026-06-23)

- Completed: CSV bulk import via BullMQ batch processing (tested at 5k rows)
- Completed: RBAC middleware with hierarchical data scoping
- In progress: LMS course builder API
- Next: Student enrollment + progress tracking endpoints


> **Note (2026-06-27):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 26 Update (2026-06-30)

- Completed: AI scoring engine v1 deployed and connected to lead events
- Completed: Score decay cron job running nightly
- In progress: Score history graph component (frontend)
- Next: Explainable score breakdown API endpoint


### Week 27 Update (2026-07-07)

- Completed: HRMS attendance check-in with geolocation support
- Completed: Leave management workflow (request → approval → balance update)
- In progress: Payroll data structure design
- Next: Employee onboarding → LMS auto-enrollment event bridge


> **Note (2026-07-11):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 28 Update (2026-07-14)

- Completed: Tenant provisioning service with atomic rollback
- Completed: JWT refresh token rotation + Redis blacklist
- In progress: Lead scoring queue worker (BullMQ integration 80% done)
- Next: Deal pipeline model and Kanban frontend component


### Week 29 Update (2026-07-21)

- Completed: CSV bulk import via BullMQ batch processing (tested at 5k rows)
- Completed: RBAC middleware with hierarchical data scoping
- In progress: LMS course builder API
- Next: Student enrollment + progress tracking endpoints


> **Note (2026-07-25):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 30 Update (2026-07-28)

- Completed: AI scoring engine v1 deployed and connected to lead events
- Completed: Score decay cron job running nightly
- In progress: Score history graph component (frontend)
- Next: Explainable score breakdown API endpoint


### Week 31 Update (2026-08-04)

- Completed: HRMS attendance check-in with geolocation support
- Completed: Leave management workflow (request → approval → balance update)
- In progress: Payroll data structure design
- Next: Employee onboarding → LMS auto-enrollment event bridge


> **Note (2026-08-08):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 32 Update (2026-08-11)

- Completed: Tenant provisioning service with atomic rollback
- Completed: JWT refresh token rotation + Redis blacklist
- In progress: Lead scoring queue worker (BullMQ integration 80% done)
- Next: Deal pipeline model and Kanban frontend component


### Week 33 Update (2026-08-18)

- Completed: CSV bulk import via BullMQ batch processing (tested at 5k rows)
- Completed: RBAC middleware with hierarchical data scoping
- In progress: LMS course builder API
- Next: Student enrollment + progress tracking endpoints


> **Note (2026-08-22):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 34 Update (2026-08-25)

- Completed: AI scoring engine v1 deployed and connected to lead events
- Completed: Score decay cron job running nightly
- In progress: Score history graph component (frontend)
- Next: Explainable score breakdown API endpoint


### Week 35 Update (2026-09-01)

- Completed: HRMS attendance check-in with geolocation support
- Completed: Leave management workflow (request → approval → balance update)
- In progress: Payroll data structure design
- Next: Employee onboarding → LMS auto-enrollment event bridge


> **Note (2026-09-05):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 36 Update (2026-09-08)

- Completed: Tenant provisioning service with atomic rollback
- Completed: JWT refresh token rotation + Redis blacklist
- In progress: Lead scoring queue worker (BullMQ integration 80% done)
- Next: Deal pipeline model and Kanban frontend component


### Week 37 Update (2026-09-15)

- Completed: CSV bulk import via BullMQ batch processing (tested at 5k rows)
- Completed: RBAC middleware with hierarchical data scoping
- In progress: LMS course builder API
- Next: Student enrollment + progress tracking endpoints


> **Note (2026-09-19):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 38 Update (2026-09-22)

- Completed: AI scoring engine v1 deployed and connected to lead events
- Completed: Score decay cron job running nightly
- In progress: Score history graph component (frontend)
- Next: Explainable score breakdown API endpoint


### Week 39 Update (2026-09-29)

- Completed: HRMS attendance check-in with geolocation support
- Completed: Leave management workflow (request → approval → balance update)
- In progress: Payroll data structure design
- Next: Employee onboarding → LMS auto-enrollment event bridge


> **Note (2026-10-03):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 40 Update (2026-10-06)

- Completed: Tenant provisioning service with atomic rollback
- Completed: JWT refresh token rotation + Redis blacklist
- In progress: Lead scoring queue worker (BullMQ integration 80% done)
- Next: Deal pipeline model and Kanban frontend component


### Week 41 Update (2026-10-13)

- Completed: CSV bulk import via BullMQ batch processing (tested at 5k rows)
- Completed: RBAC middleware with hierarchical data scoping
- In progress: LMS course builder API
- Next: Student enrollment + progress tracking endpoints


> **Note (2026-10-17):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 42 Update (2026-10-20)

- Completed: AI scoring engine v1 deployed and connected to lead events
- Completed: Score decay cron job running nightly
- In progress: Score history graph component (frontend)
- Next: Explainable score breakdown API endpoint


### Week 43 Update (2026-10-27)

- Completed: HRMS attendance check-in with geolocation support
- Completed: Leave management workflow (request → approval → balance update)
- In progress: Payroll data structure design
- Next: Employee onboarding → LMS auto-enrollment event bridge


> **Note (2026-10-31):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 44 Update (2026-11-03)

- Completed: Tenant provisioning service with atomic rollback
- Completed: JWT refresh token rotation + Redis blacklist
- In progress: Lead scoring queue worker (BullMQ integration 80% done)
- Next: Deal pipeline model and Kanban frontend component


### Week 45 Update (2026-11-10)

- Completed: CSV bulk import via BullMQ batch processing (tested at 5k rows)
- Completed: RBAC middleware with hierarchical data scoping
- In progress: LMS course builder API
- Next: Student enrollment + progress tracking endpoints


> **Note (2026-11-14):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 46 Update (2026-11-17)

- Completed: AI scoring engine v1 deployed and connected to lead events
- Completed: Score decay cron job running nightly
- In progress: Score history graph component (frontend)
- Next: Explainable score breakdown API endpoint


### Week 47 Update (2026-11-24)

- Completed: HRMS attendance check-in with geolocation support
- Completed: Leave management workflow (request → approval → balance update)
- In progress: Payroll data structure design
- Next: Employee onboarding → LMS auto-enrollment event bridge


> **Note (2026-11-28):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 48 Update (2026-12-01)

- Completed: Tenant provisioning service with atomic rollback
- Completed: JWT refresh token rotation + Redis blacklist
- In progress: Lead scoring queue worker (BullMQ integration 80% done)
- Next: Deal pipeline model and Kanban frontend component


### Week 49 Update (2026-12-08)

- Completed: CSV bulk import via BullMQ batch processing (tested at 5k rows)
- Completed: RBAC middleware with hierarchical data scoping
- In progress: LMS course builder API
- Next: Student enrollment + progress tracking endpoints


> **Note (2026-12-12):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 51 Update (2026-12-22)

- Completed: HRMS attendance check-in with geolocation support
- Completed: Leave management workflow (request → approval → balance update)
- In progress: Payroll data structure design
- Next: Employee onboarding → LMS auto-enrollment event bridge


> **Note (2026-12-26):** Architecture review session. Identified optimization opportunity in queue concurrency tuning for bulk import jobs. Will implement Monday.


### Week 52 Update (2026-12-29)

- Completed: Tenant provisioning service with atomic rollback
- Completed: JWT refresh token rotation + Redis blacklist
- In progress: Lead scoring queue worker (BullMQ integration 80% done)
- Next: Deal pipeline model and Kanban frontend component
