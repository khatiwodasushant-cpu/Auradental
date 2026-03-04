# Day-1 Setup Checklist (Dental MIS MVP)

This checklist is designed for a non-developer owner building a **multi-branch dental MIS MVP** with AI-assisted coding.

## Goal for Day 1

Set up your core tools and project foundation so real feature development can start on Day 2.

---

## 1) Create Accounts (Required)

- [ ] GitHub account (code repository)
- [ ] Vercel account (web hosting)
- [ ] Supabase account (database, auth, file storage)
- [ ] Domain/DNS access (optional for Day 1, needed before go-live)

---

## 2) Create the Project Repositories

- [ ] Create one GitHub repository (example: `auradental-mis`)
- [ ] Add a short `README.md` describing MVP scope
- [ ] Protect the `main` branch (require pull request merges)
- [ ] Create environment placeholders file: `.env.example`

Recommended Day-1 branch strategy:
- `main` → production-ready only
- `develop` → integration branch
- feature branches → one feature each

---

## 3) Initialize Web App (Next.js)

- [ ] Create a new Next.js app
- [ ] Push initial code to GitHub
- [ ] Confirm app runs locally
- [ ] Deploy first empty app to Vercel
- [ ] Confirm Vercel auto-deploy works from GitHub commits

Minimum checks:
- [ ] Home page loads
- [ ] Build succeeds
- [ ] Vercel preview URL is available

---

## 4) Set Up Supabase Project

- [ ] Create new Supabase project
- [ ] Save project URL and API keys safely
- [ ] Connect app to Supabase with environment variables
- [ ] Create first DB connection test from app

Create these environment variables:
- [ ] `NEXT_PUBLIC_SUPABASE_URL`
- [ ] `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- [ ] `SUPABASE_SERVICE_ROLE_KEY` (server-side only)

---

## 5) Security Baseline (Do Not Skip)

- [ ] Enable 2FA on GitHub, Vercel, Supabase
- [ ] Use a password manager
- [ ] Ensure `.env*` files are gitignored
- [ ] Do not expose service-role key in frontend code
- [ ] Restrict production access to owner/admin accounts

---

## 6) Database Foundation (MVP Schema v1)

Create initial tables only (minimal, stable):

- [ ] `branches`
- [ ] `users`
- [ ] `user_branch_roles`
- [ ] `patients`
- [ ] `appointments`
- [ ] `treatment_plans`
- [ ] `treatment_visits`
- [ ] `billing_invoices`
- [ ] `billing_payments`
- [ ] `lab_cases`

Rules for Day 1:
- [ ] Add `created_at` / `updated_at` columns in every table
- [ ] Add branch linkage where needed
- [ ] Avoid deep/complex schema before testing real workflows

---

## 7) Authentication + Role Model (Skeleton Only)

Define roles now (implement full permissions in Day 2+):

- [ ] Owner / Super Admin
- [ ] Branch Admin
- [ ] Reception
- [ ] Dentist
- [ ] Billing

Day-1 output:
- [ ] Users can sign in
- [ ] App can read signed-in user role
- [ ] Role text appears on screen (basic proof)

---

## 8) File Storage Buckets (For EMR Attachments)

Create storage buckets in Supabase:
- [ ] `xrays`
- [ ] `photos`
- [ ] `consents`

Day-1 test:
- [ ] Upload one sample file
- [ ] Access control prevents public leakage

---

## 9) Backups + Recovery Readiness

- [ ] Enable automated database backups
- [ ] Document where backups are stored
- [ ] Create a simple “restore plan” note
- [ ] Assign owner responsibility for backup checks

Minimum policy suggestion:
- Daily backups + weekly verification

---

## 10) CI/CD and Quality Guardrails

- [ ] Add basic lint + build checks in CI
- [ ] Ensure pull request checks run before merge
- [ ] Add PR template with “scope + test checklist + rollback note”

---

## 11) Day-1 Definition of Done

You are done with Day 1 only if all are true:

- [ ] App is deployed on Vercel
- [ ] App connects to Supabase
- [ ] Auth works for at least one test user
- [ ] Role is visible for signed-in user
- [ ] Core schema tables exist
- [ ] File upload test succeeded
- [ ] Backup policy documented
- [ ] Code is committed and pushed

---

## 12) Day-2 Starting Point

Start feature development in this strict order:
1. Branch setup + role enforcement
2. Patient registration + EMR basics
3. Appointment calendar + queue
4. Treatment plans + multi-visit tracking
5. Billing with split payments
6. Lab case tracking
7. Dashboard + exports

Do not proceed to the next item until the current one is tested with realistic clinic scenarios.

---

## Suggested Prompt to Use with AI Tool on Day 2

> Build the Branch setup and role enforcement module in a Next.js + Supabase app.
> Constraints: multi-branch data isolation, role-based access, no unrelated refactors.
> Return: SQL migrations, server-side access checks, UI pages, and test checklist.
> Include negative test cases (unauthorized access) and rollback notes.

