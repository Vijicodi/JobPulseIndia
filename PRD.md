# JobPulse India — Product Requirements Document

## 1. Problem & Context

### The Problem
Job seekers in India waste hours every day visiting multiple job portals — Naukri, Shine, Indeed, Foundit — searching the same keywords, scrolling through duplicates, and losing track of what they've already seen. There is no single place to see all Indian job openings in one view.

### Why It Matters Now
- India has 75M+ registered job seekers on Naukri alone, with millions more across other portals
- The Indian job market is booming across IT, manufacturing, healthcare, and services
- Job seekers currently need 4+ browser tabs open and repeat the same search on each site
- No existing tool consolidates Indian job portals into one simple dashboard
- The rise of remote/hybrid work post-COVID has made job searching even more fragmented

### Who Is the Customer?
Indian job seekers — from fresh graduates ("freshers") to experienced professionals — who are actively looking for jobs and are tired of checking multiple websites. They want a single dashboard to search, filter, and bookmark jobs from all major Indian portals.

**After this ships**, a job seeker opens one website, types their search, and instantly sees relevant jobs from Naukri, Shine, Indeed, and Foundit — all in one place, with no duplicates.

---

## 2. Solution: JobPulse India

A **public website** that aggregates job listings from India's top job portals into a single, searchable dashboard.

### Core Value Proposition
> "Search once. See every job in India."

---

## 3. Success Metrics

| Metric | Target | How We Measure |
|--------|--------|----------------|
| Jobs indexed | 10,000+ active listings | Count of unique jobs in database |
| Portal coverage | 4 portals (Naukri, Shine, Indeed, Foundit) | Number of sources with active scrapers |
| Search speed | < 2 seconds for any query | Server response time monitoring |
| De-duplication accuracy | < 5% duplicate listings shown | Manual spot-checks + automated similarity detection |
| User engagement | Users view 5+ jobs per session | Analytics tracking |
| Daily active users | 100+ within first month of launch | Analytics tracking |

---

## 4. Features

### P0 — Must Have (Launch)

#### 4.1 User Authentication & Profiles
- **Sign up** with email and password
- **Log in / Log out** functionality
- Passwords stored securely using Argon2id hashing (never in plain text)
- User profile stored in backend with:
  - Name
  - Email
  - Preferred job categories (optional)
  - Preferred locations (optional)
  - Experience level (optional)
- Profile page where users can update their preferences
- All user-specific features (bookmarks, saved searches) tied to their account
- Session management using secure JWT tokens

#### 4.2 Unified Job Search
- Single search bar on homepage
- Search by: **keyword, job title, company name, or skill**
- Results show jobs from ALL portals in one list
- Each result clearly shows which portal it came from (Naukri, Indeed, etc.)

#### 4.3 Smart Filters
- **Location** — City-level filtering (Mumbai, Bangalore, Delhi, Hyderabad, Chennai, Pune, etc.)
- **Experience** — Fresher, 1-3 years, 3-5 years, 5-10 years, 10+ years
- **Salary Range** — In LPA (Lakhs Per Annum): 0-3, 3-6, 6-10, 10-15, 15-25, 25+
- **Work Mode** — Remote, Hybrid, Work from Office
- **Industry** — IT, BPO, Engineering, Sales, Finance, Healthcare, Manufacturing, etc.
- **Posted Within** — Last 24 hours, 3 days, 7 days, 14 days, 30 days

#### 4.4 Job Listing Cards
Each job card displays:
- Job title
- Company name (with logo if available)
- Location
- Salary range (in LPA)
- Experience required
- Key skills (as tags)
- Source portal badge (e.g., "via Naukri")
- Posting date (relative: "2 days ago")
- Work mode badge (Remote / Hybrid / WFO)

#### 4.5 Job Detail View
Clicking a job card opens a detail panel showing:
- Full job description
- All metadata (skills, qualifications, experience, salary)
- **"Apply on [Portal Name]" button** — opens the original job listing in a new tab
- Similar jobs section

#### 4.6 De-duplication
- Same job posted on multiple portals should appear only once
- Show "Also on: Naukri, Indeed" badges to indicate cross-posting
- De-duplicate using job title + company + location similarity matching

#### 4.7 Job Scraping Engine (Backend)
- Scheduled scrapers for each portal that run every 6 hours
- Indeed: Use RSS feed (legitimate programmatic access)
- Other portals: HTML scraping with rate limiting and respectful crawling
- Store normalized job data in a unified schema
- Handle salary normalization (all converted to LPA)
- Respect robots.txt directives
- Rotate user agents and implement delays between requests

### P1 — Should Have (Post-Launch)

#### 4.8 Bookmark / Shortlist
- Logged-in users can bookmark jobs they're interested in
- Bookmarks stored in the backend, synced across devices
- "My Shortlist" page to review all saved jobs
- Remove bookmarks with one click
- Bookmarks persist across sessions and devices since user is authenticated

#### 4.9 Job Market Insights Dashboard
- Top hiring companies this week
- Trending skills in demand
- Jobs by city (heat map or bar chart)
- Average salary by role category
- Total jobs available by portal

#### 4.10 Saved Searches
- Save a search query + filters
- Re-run saved searches with one click
- Badge showing "X new jobs since last search"

### P2 — Nice to Have (Future)

#### 4.11 Mobile App
- Progressive Web App (PWA) for mobile-first experience

#### 4.12 Resume Builder
- Simple resume builder integrated with job applications

---

---

## 5. Design & Visual Identity

### Dark Professional Theme (Mandatory)
The entire application uses a **dark theme** as the default and only theme. The design must feel **premium, modern, and professional** — not generic or "template-like."

#### Design Principles
- **Dark background** — Deep charcoal/near-black backgrounds (#0a0a0f to #1a1a2e range), NOT pure black
- **High contrast text** — Clean white and light grey text for readability
- **Accent color** — A single bold accent color (electric blue, emerald green, or amber) used sparingly for CTAs, active states, and highlights
- **Card-based layout** — Job cards use slightly elevated dark surfaces with subtle borders or shadows to create depth
- **Professional typography** — Clean, modern sans-serif fonts; large headings, comfortable reading size for job descriptions
- **Subtle glow effects** — Soft glows on hover states and active elements to create a premium feel
- **Smooth animations** — Fade-ins, slide-ups, and micro-interactions that feel polished but not distracting
- **Source portal badges** — Color-coded badges (e.g., Naukri in blue, Indeed in purple, Shine in green, Foundit in orange) that pop against the dark background

#### Key UI Moments
- **Landing page** — Bold hero section with the search bar front and center; animated job count ticker
- **Search results** — Clean grid/list of job cards with clear visual hierarchy
- **Job detail panel** — Slide-in panel or modal with the full job description, well-formatted
- **Login / Sign-up** — Simple, clean auth forms with the dark theme
- **Profile page** — Minimal, focused on user preferences
- **Insights dashboard** — Dark charts and data visualizations with glowing accent colors

#### What to Avoid
- White/light backgrounds anywhere
- Generic template aesthetics
- Cluttered layouts with too many elements competing for attention
- Overly colorful or "playful" design — this is a professional tool

---

## 6. What Is Explicitly Out of Scope

- **Direct job applications** — We link to the original portal; we do NOT accept applications
- **Recruiter / employer accounts** — This is a job seeker tool only
- **Paid job postings** — We aggregate, we don't sell job slots
- **Collecting sensitive PII** — We store email/password for auth, but no resumes, phone numbers, or Aadhaar numbers
- **Non-Indian job markets** — India only for v1

---

## 7. Technical Architecture (High Level)

### Frontend
- **Framework**: Next.js (React) with TypeScript
- **Styling**: Tailwind CSS with dark theme design system (CSS variables for dark palette)
- **Hosting**: Vercel or similar
- **Key pages**: Landing/Search, Sign Up, Log In, Search Results, Job Detail, My Shortlist, Profile, Insights Dashboard

### Backend
- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js or NestJS
- **Database**: PostgreSQL (structured job data, full-text search, user accounts)
- **Authentication**: Email/password with Argon2id hashing, JWT tokens (access + refresh)
- **Caching**: Redis (cache search results, reduce DB load)
- **Scraping**: Puppeteer/Playwright for dynamic sites, Cheerio for static HTML, RSS parser for Indeed
- **Job Queue**: Bull (Redis-based) for scheduled scraping jobs
- **API**: REST API serving the frontend

### Data Flow
```
[Job Portals] → [Scrapers (scheduled every 6hrs)] → [Data Normalization] → [PostgreSQL]
                                                                                ↓
[User Browser] ← [Next.js Frontend] ← [REST API] ← [Redis Cache] ← [PostgreSQL]
                                          ↕
                                [Auth: JWT tokens]
                                          ↕
                              [User accounts in PostgreSQL]
```

### Data Schema (Core)
```
User {
  id: UUID
  name: string
  email: string (unique)
  password_hash: string (Argon2id)
  preferred_locations: string[]?
  preferred_categories: string[]?
  experience_level: string?
  created_at: timestamp
  updated_at: timestamp
}

Job {
  id: UUID
  title: string
  company: string
  company_logo_url: string?
  location: string[]
  experience_min: number (years)
  experience_max: number (years)
  salary_min: number (LPA)
  salary_max: number (LPA)
  skills: string[]
  description: text
  work_mode: "remote" | "hybrid" | "office"
  source_portal: "naukri" | "indeed" | "shine" | "foundit"
  source_url: string
  posted_at: timestamp
  scraped_at: timestamp
  industry: string
  is_active: boolean
  duplicate_group_id: UUID?
}

Bookmark {
  id: UUID
  user_id: UUID (FK → User)
  job_id: UUID (FK → Job)
  created_at: timestamp
}

SavedSearch {
  id: UUID
  user_id: UUID (FK → User)
  query: string
  filters: JSON
  last_run_at: timestamp
  created_at: timestamp
}
```

---

## 8. Legal & Compliance Considerations

- **Indeed**: Use official RSS feed — only legitimate programmatic source
- **Other portals**: Scrape publicly visible data only; no login-wall content
- **Rate limiting**: Maximum 1 request per 5 seconds per portal
- **robots.txt**: Respect all directives
- **No PII collection**: Do not scrape recruiter names, emails, or phone numbers
- **Attribution**: Clearly show source portal for every job listing
- **Terms of Service**: Portal ToS prohibit scraping; this is a legal grey area in India. Consider reaching out for data partnerships for production use.
- **DPDP Act 2023**: User email/password stored securely with consent; no sensitive personal data collected beyond what's needed for authentication

---

## 9. Key Decisions Still to Be Made

| Decision | Options | Recommendation |
|----------|---------|----------------|
| Hosting | Vercel (easy) vs. AWS (scalable) vs. Railway (simple) | Start with Railway or Vercel for simplicity |
| Database hosting | Supabase (free tier) vs. Neon vs. self-hosted | Supabase — free PostgreSQL with good free tier |
| How often to scrape | Every 2hrs vs. 6hrs vs. 12hrs | 6 hours — balances freshness with respectful crawling |
| Authentication | Email/password with JWT | Decided — email/password auth with Argon2id hashing |

---

## 10. Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Portals block our scrapers | No data from that source | Multiple user agents, rate limiting, IP rotation, fallback to RSS/APIs |
| Legal action from portals | Shutdown | Clearly attribute sources, explore data partnerships, consult legal counsel |
| Data goes stale | Bad user experience | Frequent scraping, mark jobs older than 30 days as potentially expired |
| High server costs at scale | Unsustainable | Start with free tiers, cache aggressively, optimize queries |

---

## 11. Launch Plan

**Phase 1 (MVP — 2 weeks)**
- Backend: User auth (sign up / login) + Scrapers for all 4 portals + REST API + PostgreSQL
- Frontend: Dark theme design system + Landing page + Sign up/Login + Search results + Job detail
- Deploy to production

**Phase 2 (Polish — 1 week)**
- De-duplication logic
- Bookmarks (backend-stored, synced across devices)
- User profile & preferences page
- Mobile-responsive design
- Performance optimization

**Phase 3 (Insights — 1 week)**
- Job market insights dashboard (dark charts & visualizations)
- Saved searches
- Analytics integration
