# Haven 2.0 Build Plan

## Salary Transparency + Reviews Job Board

**Timeline:** 4-6 months (part-time, you coding with Claude)
**Target Launch:** MVP with core features

-----

## PHASE 1: Foundation (Weeks 1-3)

### Step 1: Database Schema Redesign

- Existing: Jobs, users, resumes
- New tables needed:
  - `job_offers` (salary, benefits, start_date, verified)
  - `company_reviews` (rating, culture_score, pay_fairness)
  - `salary_data` (role, location, min/max salary, count)
  - `user_verification` (offer_letter upload, verification_status)
- Claude task: Design schema, create migrations, set up Supabase/PostgreSQL

### Step 2: User Auth Overhaul

- Add offer verification flow (upload offer letter proof)
- Track user anonymity (can post salary without revealing name)
- Claude task: Build auth pages, offer upload system, email verification

### Step 3: Job Scraping Pipeline (Revised)

- Keep existing Indeed scraping
- Add: salary extraction from job postings
- Add: company extraction (standardize “First Bank” vs “FirstBank” etc.)
- Claude task: Update scraper, normalize company names, store salary ranges from postings

-----

## PHASE 2: Core Features (Weeks 4-8)

### Step 4: Salary Submission Form

- User applies → gets hired → enters actual salary data
- Fields: Role, company, location, salary, benefits, start date, offer date
- Verification: Auto-flag suspicious data (outliers)
- Claude task: Build submission UI, backend validation, outlier detection

### Step 5: Salary Data Aggregation

- Query: “AP Clerk in Kentucky” → show avg $28-35k, median, range, count of submissions
- Visualizations: Salary ranges by role/location/company
- Claude task: Build salary aggregate queries, chart components (recharts)

### Step 6: Company Reviews System

- Users post: culture score (1-5), pay fairness (1-5), hiring process feedback
- Link to jobs posted (show company reviews on job listing)
- Claude task: Build review form, rating system, aggregate scores

### Step 7: Enhanced Job Search

- Filter by: salary range, company rating, benefits keywords
- Show: “Average salary for this role is $X”
- Show: Company review avg on job card
- Claude task: Update search UI, add filters, display salary intel

-----

## PHASE 3: Data Quality (Weeks 9-11)

### Step 8: Salary Verification System

- Users upload offer letter (PDF proof)
- Manual review for first N submissions
- Flag: outliers, duplicate submissions from same user
- Claude task: File upload handler, verification dashboard, flagging logic

### Step 9: Data Cleaning

- Standardize company names (regex rules)
- Deduplicate locations (“Kentucky” vs “KY” vs “Bowling Green, KY”)
- Remove spam/fake submissions
- Claude task: Data cleanup scripts, deduplication logic

### Step 10: Privacy/Anonymity

- Users can hide name, show only role/location/salary
- No way to reverse-engineer identity
- Claude task: Anonymization layer, privacy controls

-----

## PHASE 4: Employer Features (Weeks 12-14)

### Step 11: Employer Dashboard

- Employers claim company profile
- View: salary data for their roles, review scores
- See: how they compare to competitors
- Claude task: Employer signup, company claim flow, dashboard

### Step 12: Employer Subscription Model

- Free: view public salary data for their company
- Pro ($200-500/mo): detailed analytics, review management, salary benchmarking
- Claude task: Stripe integration, subscription pages, gated features

### Step 13: Employer Job Posting

- Post jobs → include verified salary range from Haven data
- Increases credibility (candidates trust posted salary)
- Claude task: Employer posting form, salary suggestions from data

-----

## PHASE 5: Polish (Weeks 15-18)

### Step 14: Performance Optimization

- Index salary queries (aggregations are slow on large datasets)
- Cache salary ranges (update daily, not real-time)
- Lazy load reviews on job cards
- Claude task: Database indexing, query optimization, caching layer

### Step 15: Mobile Responsiveness

- Ensure filters, forms, charts work on mobile
- Salary cards scannable on phone
- Claude task: Responsive design pass, mobile testing

### Step 16: SEO + Marketing Pages

- Static pages: “Salary for AP Clerk in Kentucky” (indexed by Google)
- Blog: “Average salary trends for finance roles”
- Claude task: SEO-friendly pages, static generation (Next.js)

### Step 17: Analytics

- Track: users submitting salaries, employers viewing data, feature usage
- Claude task: Analytics events, dashboard

-----

## PHASE 6: Launch & Iteration (Week 19+)

### Step 18: MVP Launch

- Deploy to production
- Invite users to submit salary data (offer incentive: free resume review?)
- Claude task: Final bug fixes, deployment, monitoring

### Step 19: Feedback Loop

- Iterate on review system, salary ranges, UI
- Add features based on user demand
- Claude task: Ongoing maintenance, feature requests

-----

## Key Technical Decisions

**Frontend:** React (existing) + Recharts (salary charts)
**Backend:** Node.js + Express (existing)
**Database:** PostgreSQL with proper indexing
**File uploads:** AWS S3 or Supabase Storage (offer letters)
**Auth:** Supabase Auth (anonymous + email)
**Payments:** Stripe (employer subscriptions)
**Hosting:** Vercel (frontend) + Railway/Render (backend)

-----

## Success Metrics (First 3 months)

- 500+ salary submissions
- 100+ company reviews
- 50+ employers viewing data
- 5+ employer subscriptions = $1k/mo MRR

-----

## Realistic Time Breakdown

|Phase               |Time   |Priority|
|--------------------|-------|--------|
|Phase 1 (Foundation)|3 weeks|CRITICAL|
|Phase 2 (Core)      |5 weeks|CRITICAL|
|Phase 3 (Quality)   |3 weeks|HIGH    |
|Phase 4 (Employer)  |3 weeks|MEDIUM  |
|Phase 5 (Polish)    |4 weeks|LOW     |
|Phase 6 (Launch)    |Ongoing|HIGH    |

**Total:** 18 weeks part-time ≈ 4-5 months

-----

## What You Do (Ethan)

1. Collect real salary data (share from your job offers/research)
1. Test features, give feedback
1. Handle marketing/outreach to employers
1. Verify edge cases in salary submissions
1. Deploy + monitor production

## What Claude Does (Me)

1. Write all code
1. Design database schema
1. Build UI components
1. Set up backend APIs
1. Handle integrations (Stripe, S3, etc.)
1. Debug and optimize

-----

## Funding Needs

- Supabase/PostgreSQL: $25/mo
- S3 or Supabase Storage: $10/mo
- Vercel: Free tier works initially
- Stripe: Free until payment
- Total: ~$35/mo to start

-----

## Risk Factors

1. **User adoption:** Getting first 500 salary submissions is hard
1. **Data quality:** Fake submissions could poison dataset
1. **Employer interest:** Why would they pay when data is public?
1. **Legal:** Employment law around salary disclosure (varies by state)
1. **Competition:** Indeed/LinkedIn could add this feature anytime

**Mitigations:**

- Launch in finance/banking first (niche)
- Strict verification of salaries
- Employer value: benchmarking + recruitment
- Keep data anonymized
- Move fast before incumbents notice