<!-- HEADER BANNER -->
<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0d1f2d,40:208096,70:1a6578,100:0a0a0f&height=240&section=header&text=🎬%20CrewHub&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Where%20Content%20Creators%20Meet%20Opportunity%20%7C%20Two-Sided%20Freelance%20Marketplace&descAlignY=62&descColor=f97316&animation=fadeIn)

<br/>

[![HTML5](https://img.shields.io/badge/HTML5-0a0a0f?style=for-the-badge&logo=html5&logoColor=ff6347)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-0a0a0f?style=for-the-badge&logo=css3&logoColor=208096)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-0a0a0f?style=for-the-badge&logo=javascript&logoColor=f97316)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Supabase](https://img.shields.io/badge/Supabase-0a0a0f?style=for-the-badge&logo=supabase&logoColor=3ecf8e)](https://supabase.com)
[![Single File](https://img.shields.io/badge/Single%20File-1653%20lines%20%C2%B7%2063.9%20KB-0a0a0f?style=for-the-badge&logoColor=208096)](https://github.com/sreyoshmajumder/CrewHub)
[![License](https://img.shields.io/badge/License-MIT-0a0a0f?style=for-the-badge&logoColor=f97316)](LICENSE)

<br/>

> **🎬 A full-stack, two-sided freelance marketplace built in a single HTML file — connecting video editors, motion graphics designers, content creators, and scriptwriters with companies, agencies, and brands that need creative talent. Powered by Supabase for real authentication, real-time database, and live job management.**

<br/>

![Type](https://img.shields.io/badge/Type-Two--Sided%20Marketplace-208096?style=flat-square&labelColor=0a0a0f)
![Backend](https://img.shields.io/badge/Backend-Supabase%20(Auth%20%2B%20DB)-3ecf8e?style=flat-square&labelColor=0a0a0f)
![Users](https://img.shields.io/badge/Users-Creators%20%26%20Companies-f97316?style=flat-square&labelColor=0a0a0f)
![Size](https://img.shields.io/badge/Size-1653%20lines%20%C2%B7%2063.9%20KB-ff2d78?style=flat-square&labelColor=0a0a0f)

</div>

---

## 📋 Table of Contents

| | Section |
|---|---|
| 🎯 | [Problem Statement](#-problem-statement) |
| ✨ | [Key Features](#-key-features) |
| 🏗️ | [System Architecture](#-system-architecture) |
| 👥 | [Two-Sided Marketplace Model](#-two-sided-marketplace-model) |
| 🔄 | [User Flows](#-user-flows) |
| 🗄️ | [Database Schema](#-database-schema) |
| 🎨 | [UI Architecture & Pages](#-ui-architecture--pages) |
| ⚙️ | [CSS Design System](#-css-design-system) |
| 🔐 | [Auth System](#-auth-system-supabase) |
| 💼 | [Job & Application Lifecycle](#-job--application-lifecycle) |
| 🗂️ | [Project Structure](#-project-structure) |
| 🚀 | [Quick Start](#-quick-start) |
| 🔭 | [Roadmap](#-future-roadmap) |

---

## 🎯 Problem Statement

<div align="center">

```
╔══════════════════════════════════════════════════════════════════════════╗
║                                                                          ║
║   The creator economy is booming — but connecting the right video        ║
║   talent with the right brand is still frustratingly broken:             ║
║                                                                          ║
║   ❌  General freelance platforms (Fiverr, Upwork) drown video           ║
║       creators in irrelevant categories                                  ║
║   ❌  No specialised platform for video editors, motion graphics,        ║
║       thumbnail designers, and scriptwriters                             ║
║   ❌  Companies spend hours filtering unqualified applicants             ║
║   ❌  Creators have no focused space to discover relevant brand gigs     ║
║                                                                          ║
║   ► CrewHub fixes this with a laser-focused two-sided marketplace:       ║
║                                                                          ║
║   🎬  Creators  ──  post profiles  ──  browse & apply to jobs           ║
║   🏢  Companies ──  post jobs      ──  review applications & hire       ║
║                                                                          ║
║   Backed by Supabase: real auth, real database, real-time updates       ║
║                                                                          ║
╚══════════════════════════════════════════════════════════════════════════╝
```

</div>

---

## ✨ Key Features

| ⚡ Feature | 📋 Description |
|---|---|
| 🔐 **Real Auth** | Supabase Auth — email/password signup & login, session persistence |
| 👤 **Dual User Types** | Separate signup flows for Creators and Companies with different fields |
| 📋 **Job Posting** | Companies post jobs with title, description, skills, budget (₹), and type |
| 🔍 **Job Discovery** | Creators browse all live jobs with search + filter by type and budget |
| 📝 **Applications** | Creators apply with a cover letter; companies see all applicants per job |
| 📊 **Dashboard** | Role-aware dashboard: companies see job stats; creators see application stats |
| 🏷️ **Application Status** | Pending → Shortlisted → Hired / Rejected lifecycle with colour badges |
| 👤 **Profile Management** | Creators set specialty, hourly rate, portfolio links, and skills |
| 💬 **Messages Section** | In-app messaging scaffold ready for implementation |
| 📱 **Fully Responsive** | CSS Grid + Flexbox — seamlessly adapts from mobile to desktop |
| 🎨 **CSS Variables** | Complete design system with `--primary`, `--secondary`, `--success`, `--error` |
| ⚡ **Loading States** | Spinner animation and empty state components for all async operations |
| 🪟 **Modal System** | Job detail modal + application modal with backdrop click-to-close |

---

## 🏗️ System Architecture

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                      CREWHUB — FULL SYSTEM ARCHITECTURE                       ║
╚═══════════════════════════════════════════════════════════════════════════════╝

  ┌──────────────────────────────────────────────────────────────────────────┐
  │                         BROWSER (Client)                                 │
  │                    index.html  —  1653 lines · 63.9 KB                  │
  │                                                                          │
  │  ┌──────────────┐  ┌──────────────────────┐  ┌────────────────────┐    │
  │  │  <style>     │  │       <body>          │  │    <script>        │    │
  │  │  CSS Design  │  │  Multi-Page SPA       │  │  Vanilla JS App    │    │
  │  │  System      │  │  (div.page toggling)  │  │  Logic Layer       │    │
  │  │  ~300 lines  │  │  ~900 lines HTML      │  │  ~400 lines JS     │    │
  │  └──────────────┘  └──────────────────────┘  └────────────────────┘    │
  └──────────────────────────────────┬───────────────────────────────────────┘
                                     │  Supabase JS Client (CDN)
                                     │  cdn.jsdelivr.net/@supabase/supabase-js@2
                                     ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │                        SUPABASE BACKEND (BaaS)                           │
  │                                                                          │
  │  ┌─────────────────────┐   ┌──────────────────────────────────────────┐ │
  │  │   AUTH SERVICE      │   │         POSTGRES DATABASE                │ │
  │  │                     │   │                                          │ │
  │  │  supabase.auth      │   │  profiles     ← user metadata           │ │
  │  │  .signUp()          │   │  jobs         ← job postings            │ │
  │  │  .signInWithPassword│   │  applications ← creator applications    │ │
  │  │  .signOut()         │   │  messages     ← (scaffold)              │ │
  │  │  .getUser()         │   │                                          │ │
  │  │  .onAuthStateChange │   │  Row Level Security (RLS) policies       │ │
  │  └─────────────────────┘   └──────────────────────────────────────────┘ │
  │                                                                          │
  │  ┌─────────────────────┐   ┌──────────────────────────────────────────┐ │
  │  │   REALTIME          │   │         STORAGE                          │ │
  │  │                     │   │                                          │ │
  │  │  Live job updates   │   │  Portfolio uploads (future)              │ │
  │  │  Application status │   │  Avatar images (future)                  │ │
  │  └─────────────────────┘   └──────────────────────────────────────────┘ │
  └──────────────────────────────────────────────────────────────────────────┘
```

---

## 👥 Two-Sided Marketplace Model

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                     TWO-SIDED MARKETPLACE — USER TYPES                        ║
╠═══════════════════════════════════════════════════════════════════════════════╣
║                                                                               ║
║  SIDE A — CREATORS                    SIDE B — COMPANIES                      ║
║  ─────────────────────────────────────────────────────────────────────────   ║
║                                                                               ║
║  Who they are:                         Who they are:                          ║
║  • Video Editors                       • Tech Startups                        ║
║  • Motion Graphics Designers           • Creative Agencies                    ║
║  • Content Creators                    • Brands / E-commerce                  ║
║  • Thumbnail Designers                 • Media / Production houses            ║
║  • Scriptwriters                       • Education companies                  ║
║  • Sound Designers                                                            ║
║                                                                               ║
║  Signup fields:                        Signup fields:                         ║
║  ✅  Full Name                         ✅  Full Name                          ║
║  ✅  Email + Password                  ✅  Email + Password                   ║
║  ✅  Specialty (dropdown)              ✅  Company Name                       ║
║                                        ✅  Industry (dropdown)                ║
║                                                                               ║
║  Dashboard shows:                      Dashboard shows:                       ║
║  • Jobs Applied                        • Jobs Posted                          ║
║  • Shortlisted count                   • Applications received                ║
║  • Hired count                         • Successful Hires                     ║
║  • "Complete Your Profile" CTA         • "Post a Job" CTA                     ║
║                                                                               ║
║  Sidebar nav:                          Sidebar nav:                           ║
║  • Overview                            • Overview                             ║
║  • Applications (my submitted)         • My Jobs (posted)                     ║
║  • Profile (edit)                      • Applications (received)              ║
║  • Messages                            • Profile                              ║
║                                        • Messages                             ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

---

## 🔄 User Flows

### 🎬 Creator Flow

```
  Landing Page
       │
       ├── Click "I'm a Creator"  ──▶  Signup page (creator fields)
       │                                  │
       │   Form: Name · Email · Password  │
       │         Specialty dropdown       │
       │                                  ▼
       │                          supabase.auth.signUp()
       │                                  │
       │                          Profile created in DB
       │                                  │
       │                          Redirect to Dashboard
       │                                  │
       │              ┌───────────────────┴────────────────────┐
       │              ▼                                        ▼
       │       Browse Jobs page                     Profile section
       │       (search + filter)                    Fill: bio, rate,
       │              │                             portfolio, skills
       │              ▼
       │       Click job card  ──▶  Job Detail Modal
       │              │               • Title, company, budget
       │              │               • Skills required
       │              │               • Description
       │              │               • "Apply Now" button
       │              ▼
       │       Application Modal
       │       • Cover letter textarea
       │       • Portfolio link
       │       • Submit  ──▶  supabase.insert(applications)
       │              │
       │              ▼
       │       Applications section of Dashboard
       │       Shows: Job Title · Status badge · Portfolio
       │       Status: PENDING → SHORTLISTED → HIRED / REJECTED
```

### 🏢 Company Flow

```
  Landing Page
       │
       ├── Click "I'm Hiring"  ──▶  Signup page (company fields)
       │                                  │
       │   Form: Name · Email · Password  │
       │         Company Name · Industry  │
       │                                  ▼
       │                          supabase.auth.signUp()
       │                                  │
       │                          Redirect to Dashboard
       │                                  │
       │              ┌───────────────────┴────────────────────┐
       │              ▼                                        ▼
       │       Post a Job section                   My Jobs table
       │       • Job Title                          • All posted jobs
       │       • Description                        • Application count
       │       • Required Skills                    • Status (Active)
       │       • Budget (₹)                         • View Applications btn
       │       • Job Type dropdown                        │
       │       Submit  ──▶  supabase.insert(jobs)         ▼
       │                                          Applications section
       │                                          • Creator name
       │                                          • Status badge
       │                                          • Portfolio link
       │                                          • Actions:
       │                                            Shortlist / Hire / Reject
```

---

## 🗄️ Database Schema

```
  SUPABASE POSTGRES TABLES
  ════════════════════════════════════════════════════════════════════════

  ┌──────────────────────────────────────────────────────────────────────┐
  │                           profiles                                   │
  ├──────────────────────┬───────────┬──────────────────────────────────┤
  │  id                  │  uuid     │  FK → auth.users.id (PK)         │
  │  name                │  text     │  Full name from signup            │
  │  email               │  text     │  User email                      │
  │  role                │  text     │  'creator' | 'company'           │
  │  bio                 │  text     │  About / bio section             │
  │  specialty           │  text     │  Creator: video-editor etc.      │
  │  hourly_rate         │  integer  │  Creator: rate in ₹              │
  │  portfolio_links     │  text     │  Comma-separated URLs            │
  │  skills              │  text     │  Comma-separated skill tags      │
  │  company_name        │  text     │  Company: org name               │
  │  industry            │  text     │  Company: tech/agency/brand etc. │
  │  created_at          │  timestamp│  Auto-set on insert              │
  └──────────────────────┴───────────┴──────────────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────────┐
  │                             jobs                                     │
  ├──────────────────────┬───────────┬──────────────────────────────────┤
  │  id                  │  uuid     │  PK (auto-generated)             │
  │  company_id          │  uuid     │  FK → profiles.id (poster)       │
  │  company_name        │  text     │  Denormalized for display        │
  │  title               │  text     │  Job title heading               │
  │  description         │  text     │  Full job description            │
  │  skills              │  text     │  Required skills (comma-sep)     │
  │  budget              │  integer  │  Budget in ₹                     │
  │  job_type            │  text     │  short-term | long-term | part-time│
  │  status              │  text     │  'active' | 'closed'             │
  │  created_at          │  timestamp│  Auto-set on insert              │
  └──────────────────────┴───────────┴──────────────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────────┐
  │                          applications                                │
  ├──────────────────────┬───────────┬──────────────────────────────────┤
  │  id                  │  uuid     │  PK (auto-generated)             │
  │  job_id              │  uuid     │  FK → jobs.id                    │
  │  creator_id          │  uuid     │  FK → profiles.id (applicant)    │
  │  creator_name        │  text     │  Denormalized for display        │
  │  cover_letter        │  text     │  Creator's application message   │
  │  portfolio_link      │  text     │  Link to creator's work          │
  │  status              │  text     │  pending → shortlisted → hired   │
  │                      │           │                       → rejected  │
  │  created_at          │  timestamp│  Auto-set on insert              │
  └──────────────────────┴───────────┴──────────────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────────┐
  │                           messages                                   │
  ├──────────────────────┬───────────┬──────────────────────────────────┤
  │  id                  │  uuid     │  PK                              │
  │  sender_id           │  uuid     │  FK → profiles.id                │
  │  receiver_id         │  uuid     │  FK → profiles.id                │
  │  content             │  text     │  Message body                    │
  │  created_at          │  timestamp│  Send time                       │
  └──────────────────────┴───────────┴──────────────────────────────────┘

  RELATIONSHIPS:
  ────────────────────────────────────────────────────────────────────────
  auth.users  1──1  profiles
  profiles    1──N  jobs           (company posts many jobs)
  jobs        1──N  applications   (job has many applicants)
  profiles    1──N  applications   (creator sends many applications)
  profiles    N──N  messages       (via sender_id + receiver_id)
```

---

## 🎨 UI Architecture & Pages

```
  SINGLE-PAGE APPLICATION — PAGE SYSTEM
  ════════════════════════════════════════════════════════════════════════

  All pages are <div id="page-name" class="page"> elements.
  showPage(name) function toggles .active class to switch between them.

  ┌─────────────────────────────────────────────────────────────────────┐
  │  STICKY NAV  (position: sticky; top: 0; z-index: 100)               │
  │  Logo "Crew[Hub]"  ·  Nav Links  ·  Sign Up  ·  Log In / Logout     │
  └─────────────────────────────────────────────────────────────────────┘

  PAGE 1: #landing  (default active)
  ┌─────────────────────────────────────────────────────────────────────┐
  │  HERO SECTION                                                        │
  │  gradient: #208096 → #1a6578                                         │
  │  "Where Content Creators Meet Opportunity"  (h1, 48px)              │
  │  "Find the perfect video editors..."        (p, 20px)               │
  │  [ I'm Hiring 🟠 ]  [ I'm a Creator ⬜ ]                            │
  ├─────────────────────────────────────────────────────────────────────┤
  │  WHY CHOOSE CREWHUB?  (3-column grid)                                │
  │  🎬 Specialized Talent  ⚡ Fast Hiring  ✨ Quality Assured          │
  └─────────────────────────────────────────────────────────────────────┘

  PAGE 2: #signup
  ┌─────────────────────────────────────────────────────────────────────┐
  │  Auth card (max-width: 450px, centered, box-shadow)                  │
  │  Radio: ⦿ I'm a Creator  ○ I'm Hiring   ← toggles form fields       │
  │  Creator fields: Name · Email · Password · Specialty                 │
  │  Company fields: Name · Email · Password · Company · Industry        │
  └─────────────────────────────────────────────────────────────────────┘

  PAGE 3: #login
  ┌─────────────────────────────────────────────────────────────────────┐
  │  Auth card · Email · Password · Submit                               │
  └─────────────────────────────────────────────────────────────────────┘

  PAGE 4: #jobs  (public browse)
  ┌─────────────────────────────────────────────────────────────────────┐
  │  Search bar  ·  Filter by Type  ·  Filter by Budget (₹)             │
  │  CSS Grid: auto-fill, minmax(300px, 1fr)                            │
  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐           │
  │  │  JOB CARD     │  │  JOB CARD     │  │  JOB CARD     │           │
  │  │  Title (teal) │  │               │  │               │           │
  │  │  Company name │  │               │  │               │           │
  │  │  [type badge] │  │               │  │               │           │
  │  │  ₹ Budget 🟠  │  │               │  │               │           │
  │  │  Skill tags   │  │               │  │               │           │
  │  │  Description  │  │               │  │               │           │
  │  │  [View] [Apply│  │               │  │               │           │
  │  └───────────────┘  └───────────────┘  └───────────────┘           │
  └─────────────────────────────────────────────────────────────────────┘

  PAGE 5: #dashboard  (authenticated only)
  ┌─────────────────────────────────────────────────────────────────────┐
  │  Grid: 250px sidebar  |  1fr main panel                             │
  │  ┌───────────────┐   ┌────────────────────────────────────────────┐ │
  │  │  SIDEBAR      │   │  MAIN PANEL                                │ │
  │  │  • Overview   │   │  Section toggled by sidebar click:         │ │
  │  │  • My Jobs    │   │  • overview-section   (stats cards)        │ │
  │  │  • Applications│  │  • post-job-section   (job form)           │ │
  │  │  • Profile    │   │  • jobs-section       (my jobs table)      │ │
  │  │  • Messages   │   │  • applications-section (applicants table) │ │
  │  └───────────────┘   │  • profile-section    (edit form)          │ │
  │                       │  • messages-section   (chat scaffold)      │ │
  │                       └────────────────────────────────────────────┘ │
  └─────────────────────────────────────────────────────────────────────┘
```

---

## ⚙️ CSS Design System

```
  CSS CUSTOM PROPERTIES  (:root variables)
  ════════════════════════════════════════════════════════════════════════

  ┌──────────────────────────────────────────────────────────────────┐
  │  Variable            Value          Usage                        │
  ├──────────────────────┬─────────────┬──────────────────────────── │
  │  --primary           │  #208096    │  Brand teal — nav, buttons  │
  │  --primary-hover     │  #1a6578    │  Hover state of primary     │
  │  --secondary         │  #f97316    │  Orange — CTAs, budgets     │
  │  --success           │  #22c55e    │  Green — hired / success    │
  │  --error             │  #ef4444    │  Red — rejected / error     │
  │  --border            │  #e5e7eb    │  Light grey borders         │
  │  --bg-light          │  #f9fafb    │  Page background            │
  │  --text-dark         │  #1f2937    │  Primary text               │
  │  --text-light        │  #6b7280    │  Muted / secondary text     │
  │  --radius            │  8px        │  Global border-radius       │
  └──────────────────────┴─────────────┴─────────────────────────────┘

  APPLICATION STATUS BADGES:
  ┌──────────────────────────────────────────────────────────────────┐
  │  .status-pending     → orange bg · #f97316 text                  │
  │  .status-shortlisted → green bg  · #22c55e text                  │
  │  .status-rejected    → red bg    · #ef4444 text                  │
  │  .status-hired       → teal bg   · #208096 text                  │
  └──────────────────────────────────────────────────────────────────┘

  LOADING SPINNER:
  .loading {
    width: 20px; height: 20px;
    border: 3px solid var(--border);
    border-top-color: var(--primary);
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
  }

  RESPONSIVE BREAKPOINTS:
  @media (max-width: 768px)
  ├── dashboard-layout → grid-template-columns: 1fr  (stacked)
  ├── sidebar          → display: flex; overflow-x: auto  (horizontal scroll)
  ├── hero h1          → font-size: 32px
  ├── jobs-grid        → grid-template-columns: 1fr
  └── hero .btn-group  → flex-direction: column
```

---

## 🔐 Auth System (Supabase)

```
  SUPABASE AUTH INTEGRATION
  ════════════════════════════════════════════════════════════════════════

  Library:  @supabase/supabase-js@2  (loaded via CDN on page load)
  Client:   const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY)

  ┌─────────────────────────────────────────────────────────────────────┐
  │  handleSignup(event)                                                │
  │  ─────────────────────────────────────────────────────────────────  │
  │  1. Read form: name, email, password, role, specialty/company       │
  │  2. supabase.auth.signUp({ email, password, options: { data: {...}}})│
  │  3. On success: insert profile row into profiles table              │
  │  4. Redirect to dashboard → showDashboard()                         │
  └─────────────────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────────────────┐
  │  handleLogin(event)                                                 │
  │  ─────────────────────────────────────────────────────────────────  │
  │  1. supabase.auth.signInWithPassword({ email, password })          │
  │  2. Fetch profile from profiles table by user.id                   │
  │  3. Set currentUser, currentProfile global state                   │
  │  4. showDashboard() with role-aware UI                             │
  └─────────────────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────────────────┐
  │  logout()                                                           │
  │  ─────────────────────────────────────────────────────────────────  │
  │  1. supabase.auth.signOut()                                        │
  │  2. Clear currentUser, currentProfile                              │
  │  3. showPage('landing')                                            │
  │  4. Reset nav button visibility                                     │
  └─────────────────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────────────────┐
  │  Auth State Observer (onAuthStateChange)                            │
  │  ─────────────────────────────────────────────────────────────────  │
  │  Runs on page load — detects existing session                      │
  │  If session active → auto-login → showDashboard()                  │
  │  If no session → show landing page                                 │
  └─────────────────────────────────────────────────────────────────────┘

  NAV VISIBILITY (controlled by auth state):
  ┌──────────────────────────┬───────────────┬───────────────────────┐
  │  Element                 │  Logged OUT   │  Logged IN            │
  ├──────────────────────────┼───────────────┼───────────────────────┤
  │  #btn-nav-signup         │  visible      │  hidden               │
  │  #btn-nav-login          │  visible      │  hidden               │
  │  #btn-logout             │  hidden       │  visible              │
  │  #nav-browse             │  hidden       │  visible              │
  │  #nav-dashboard          │  hidden       │  visible              │
  └──────────────────────────┴───────────────┴───────────────────────┘
```

---

## 💼 Job & Application Lifecycle

```
  JOB LIFECYCLE
  ════════════════════════════════════════════════════════════════════════

  Company posts job via form
         │
         ▼  supabase.from('jobs').insert({...})
  Job stored in DB (status: 'active')
         │
         ▼  Appears in Browse Jobs grid for all creators
  Creator views job card → clicks → opens Job Detail Modal
         │
         ▼  Clicks "Apply Now" → opens Application Modal
  Creator submits cover letter + portfolio
         │
         ▼  supabase.from('applications').insert({...})
  Application stored (status: 'pending')
         │
         ▼  Appears in Company's Applications section
  Company reviews applicant
         │
         ├──▶  Click "Shortlist"  →  status = 'shortlisted'  🟢
         ├──▶  Click "Hire"       →  status = 'hired'         🔵
         └──▶  Click "Reject"     →  status = 'rejected'      🔴

  STATUS BADGE COLOURS:
  ──────────────────────────────────────────────────────────────────────
  pending      → 🟠 Orange  rgba(249,115,22,0.1)  #f97316
  shortlisted  → 🟢 Green   rgba(34,197,94,0.1)   #22c55e
  rejected     → 🔴 Red     rgba(239,68,68,0.1)   #ef4444
  hired        → 🔵 Teal    rgba(32,128,150,0.1)  #208096
```

---

## 🗂️ Project Structure

```
CrewHub/
│
└── 🌐 index.html                    # The complete app — 1653 lines · 63.9 KB
    │
    ├── <head>
    │   ├── charset, viewport, title
    │   ├── Supabase CDN:  @supabase/supabase-js@2
    │   └── <style>  (~300 lines inline CSS)
    │       ├── CSS Variables (:root)
    │       ├── Global reset (*, body)
    │       ├── Nav styles
    │       ├── Hero section
    │       ├── Auth forms (.auth-container)
    │       ├── Dashboard layout (grid: 250px 1fr)
    │       ├── Job cards (.job-card, .jobs-grid)
    │       ├── Tables (th, td, tr:hover)
    │       ├── Status badges (.status-*)
    │       ├── Modal system (.modal, .modal-content)
    │       ├── Alert components (.alert-success/error/info)
    │       ├── Loading spinner (@keyframes spin)
    │       └── Responsive (@media max-width: 768px)
    │
    ├── <body>  (~900 lines HTML)
    │   ├── <nav>                    Sticky header with logo + auth buttons
    │   ├── #landing .page.active   Hero + "Why CrewHub" features section
    │   ├── #signup  .page          Creator / Company dual signup form
    │   ├── #login   .page          Email + password login form
    │   ├── #jobs    .page          Public job browse with search + filters
    │   ├── #dashboard .page        Role-aware SPA dashboard
    │   │   ├── .sidebar            Overview / Jobs / Applications / Profile / Messages
    │   │   └── .main-panel
    │   │       ├── #overview-section      Stats cards + role CTA
    │   │       ├── #post-job-section      Job posting form
    │   │       ├── #jobs-section          My jobs table
    │   │       ├── #applications-section  Applicants management table
    │   │       ├── #profile-section       Profile edit form
    │   │       └── #messages-section      Messages scaffold
    │   ├── #job-detail-modal        Full job info + apply button
    │   └── #application-modal       Cover letter + portfolio submission
    │
    └── <script>  (~400 lines Vanilla JS)
        ├── Supabase client init (createClient)
        ├── currentUser / currentProfile globals
        ├── showPage(name)           SPA page switcher
        ├── showDashboard()          Role-aware dashboard loader
        ├── showDashboardSection()   Sidebar navigation handler
        ├── updateSignupForm()       Toggle creator/company fields
        ├── handleSignup(event)      Supabase signUp + profile insert
        ├── handleLogin(event)       Supabase signIn + profile fetch
        ├── logout()                 Supabase signOut + state clear
        ├── loadJobs()               Fetch + render job cards grid
        ├── handlePostJob(event)     Supabase jobs.insert()
        ├── loadMyJobs()             Company: fetch own job listings
        ├── loadApplications()       Company: fetch received applications
        ├── applyToJob(jobId)        Creator: open application modal
        ├── handleApplicationSubmit  Creator: submit cover letter
        ├── updateApplicationStatus  Company: shortlist/hire/reject
        ├── handleProfileUpdate()    Supabase profiles.update()
        ├── openModal() / closeModal()
        └── goToSignup(type)         Landing CTA → signup with preset role
```

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/sreyoshmajumder/CrewHub.git
cd CrewHub
```

### 2. Set Up Supabase

```bash
# 1. Go to https://supabase.com → Create new project
# 2. Go to SQL Editor and run the schema:
```

```sql
-- profiles table
CREATE TABLE profiles (
  id            uuid PRIMARY KEY REFERENCES auth.users(id),
  name          text,
  email         text,
  role          text CHECK (role IN ('creator', 'company')),
  bio           text,
  specialty     text,
  hourly_rate   integer,
  portfolio_links text,
  skills        text,
  company_name  text,
  industry      text,
  created_at    timestamptz DEFAULT now()
);

-- jobs table
CREATE TABLE jobs (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id   uuid REFERENCES profiles(id),
  company_name text,
  title        text NOT NULL,
  description  text,
  skills       text,
  budget       integer,
  job_type     text,
  status       text DEFAULT 'active',
  created_at   timestamptz DEFAULT now()
);

-- applications table
CREATE TABLE applications (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  job_id         uuid REFERENCES jobs(id),
  creator_id     uuid REFERENCES profiles(id),
  creator_name   text,
  cover_letter   text,
  portfolio_link text,
  status         text DEFAULT 'pending',
  created_at     timestamptz DEFAULT now()
);

-- Enable Row Level Security
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE jobs ENABLE ROW LEVEL SECURITY;
ALTER TABLE applications ENABLE ROW LEVEL SECURITY;
```

### 3. Add Your Supabase Keys

```javascript
// In index.html, find and replace:
const SUPABASE_URL = 'YOUR_SUPABASE_PROJECT_URL';
const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';

// Find both in: Supabase Dashboard → Settings → API
```

### 4. Open & Run

```bash
# Just open in browser — no build step needed!
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux

# OR serve with any static host:
python -m http.server 8000
# Open: http://localhost:8000
```

### 5. Deploy to GitHub Pages

```
Settings → Pages → Source: main → / (root) → Save
Live at: https://sreyoshmajumder.github.io/CrewHub/
```

---

## 🔭 Future Roadmap

```
v1.0 ── CURRENT ─────────────────────────────────────────────────────────
  ✅  Two-sided marketplace: Creators + Companies
  ✅  Supabase Auth: real email/password signup & login
  ✅  Job posting by companies with full details
  ✅  Job browsing with search + filter for creators
  ✅  Application system with cover letter + portfolio
  ✅  Application status lifecycle (pending → shortlisted → hired)
  ✅  Role-aware dashboard with stats
  ✅  Profile management for both user types
  ✅  Responsive design (mobile + desktop)
  ✅  Modal system for job details and applications
  ✅  CSS design system with variables

v2.0 ── REAL-TIME & COMMUNICATION ──────────────────────────────────────
  🔲  In-app messaging between creators and companies (Supabase Realtime)
  🔲  Real-time application status notifications
  🔲  Email notifications on application updates (Supabase Edge Functions)
  🔲  Job saved / bookmarked for later

v3.0 ── DISCOVERY & TRUST ───────────────────────────────────────────────
  🔲  Creator public portfolio pages
  🔲  Star ratings and reviews after project completion
  🔲  Verified badge for top creators
  🔲  Featured job listings (premium placement)
  🔲  Skill endorsements between users

v4.0 ── PLATFORM SCALE ──────────────────────────────────────────────────
  🔲  Escrow payment system (Razorpay / Stripe integration)
  🔲  Contract / milestone based projects
  🔲  Admin panel for content moderation
  🔲  Analytics dashboard for companies (views, application rate)
  🔲  Mobile app (React Native or Flutter)
```

---

## 🛠️ Tech Stack

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-0a0a0f?style=for-the-badge&logo=html5&logoColor=ff6347)
![CSS3](https://img.shields.io/badge/CSS3-0a0a0f?style=for-the-badge&logo=css3&logoColor=208096)
![JavaScript](https://img.shields.io/badge/Vanilla%20JavaScript-0a0a0f?style=for-the-badge&logo=javascript&logoColor=f97316)
![Supabase](https://img.shields.io/badge/Supabase-0a0a0f?style=for-the-badge&logo=supabase&logoColor=3ecf8e)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0a0a0f?style=for-the-badge&logo=postgresql&logoColor=336791)
![CSS Grid](https://img.shields.io/badge/CSS%20Grid-0a0a0f?style=for-the-badge&logo=css3&logoColor=00f5ff)
![Flexbox](https://img.shields.io/badge/Flexbox-0a0a0f?style=for-the-badge&logo=css3&logoColor=c084fc)

</div>

---

## 👨‍💻 Author

<div align="center">

**Built with 🎬 + 🚀 + ❤️ by [Sreyosh Majumder](https://github.com/sreyoshmajumder)**

[![GitHub](https://img.shields.io/badge/GitHub-sreyoshmajumder-0a0a0f?style=for-the-badge&logo=github&logoColor=208096)](https://github.com/sreyoshmajumder)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a0a0f?style=for-the-badge&logo=linkedin&logoColor=0077b5)](https://linkedin.com/in/YOUR_LINKEDIN)

> *"Every great video starts with the right creator — and every creator deserves the right opportunity."*

</div>

---

## ⭐ Show Some Love

```
★  Star this repository
🍴  Fork it and add the real-time messaging feature
🐛  Open issues with bugs or feature suggestions
📢  Share with video creators and brands looking for talent
```

---

<div align="center">

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:1a6578,50:208096,100:0d1f2d&height=120&section=footer&text=Where%20Creators%20Meet%20Opportunity.&fontSize=18&fontColor=f97316&fontAlignY=65)

</div>
