---
name: backend-job-finder
description: Find and rank backend software engineering jobs for a Backend SDE-II (~4.3 YOE, current/recent PayPal backend background) using Apify as the web-discovery/scraping layer. Use this whenever the user asks to find jobs, search for jobs, check for new/latest/recent job postings, look at openings at specific target companies (Stripe, Atlassian, Razorpay, Postman, Google, Hotstar, redBus, Zomato, Swiggy, BlinkIt, Booking.com, BookMyShow, Uber, District, Microsoft, Celonis), or wants a ranked/filtered list of backend roles rather than a raw scrape dump. Also trigger for follow-ups like "search again", "show only high-fit jobs", "show me the best N jobs", or "find remote/Bangalore/US backend jobs" — these should be interpreted against the candidate profile and defaults below unless the user overrides them.
---

# Backend Job Finder

## Purpose

Find and rank relevant backend software engineering jobs using Apify as the web-discovery and scraping layer.

This skill is built for a backend Software Engineer with approximately 4.3 years of experience and a current/recent PayPal backend engineering background.

**The goal is not to return every job Apify finds. The goal is to return only jobs genuinely relevant to the candidate**, ranked so the candidate can answer: *"Which of these jobs should I actually apply to?"* — not *"What did the scraper find?"*

Do not maximize the number of jobs returned. Maximize relevance. If Apify returns 100 jobs but only 12 genuinely match, return the 12.

---

## Candidate Profile

```yaml
current_company: PayPal
experience_years: 4.3

target_roles:
  - Software Engineer II / SDE II / SWE II
  - Backend Engineer / Backend Software Engineer
  - Senior Backend Engineer / Senior Software Engineer
  - Software Development Engineer II

primary_focus:
  - Backend engineering, distributed systems, scalability, high availability
  - APIs, microservices, platform engineering, event-driven systems, database systems

primary_technologies:
  - Java, Spring Boot, Spring, Node.js
  - PostgreSQL, MongoDB, Redis, Kafka
  - AWS, Docker, Kubernetes

experience_signal:
  - Tier-1 product engineering environment, payments, large-scale backend systems, distributed systems
```

## Target Companies (whitelist)

```
Stripe, Atlassian, Razorpay, Postman, Google, Hotstar, redBus, Zomato,
Swiggy, BlinkIt, Booking.com, BookMyShow, Uber, District, Microsoft, Celonis
```

Only consider companies from this list unless the user explicitly modifies it. **The employer must actually be the whitelisted company** — never accept a job merely because its description *mentions* a whitelisted company (e.g. an Accenture role that says "works with Microsoft" is a reject).

Normalize company names before comparison (lowercase, strip spaces/punctuation): `Booking.com` / `Booking` → `bookingcom`; `BlinkIt` / `Blinkit` → `blinkit`; `redBus` / `RedBus` → `redbus`.

## Target Locations

```
Bangalore, Bengaluru, India, Remote, United States, USA, Canada, Germany, Singapore, Malaysia
```

Treat Bangalore/Bengaluru as equivalent. For US jobs, accept city-level locations (Seattle WA, New York NY, SF CA, Austin TX, Mountain View CA, etc.). Accept remote only when the job is explicitly remote or clearly allows remote work — never infer remote eligibility just because the company has remote employees elsewhere.

---

## Apify Integration

Apify is the discovery/scraping layer — do not scrape job sites directly unless explicitly instructed.

```
Skill -> Apify API -> Apify Actor -> Dataset -> Skill -> Filtering + ranking
```

```javascript
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_API_TOKEN });

const run = await client.actor(process.env.APIFY_JOB_ACTOR_ID).call(input);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Reference: https://docs.apify.com/api/client/js/docs/introduction/quick-start

- Read the token from `APIFY_API_TOKEN`. **Never** hard-code it, print it, echo `Authorization` headers, or ask the user to paste it in chat.
- Read the Actor ID from `APIFY_JOB_ACTOR_ID`. If unset, ask the user for it — never invent one.
- Tolerate field-name variation in Actor output:

| Normalized field | Possible source fields |
|---|---|
| `company` | `company`, `companyName`, `employer` |
| `jobTitle` | `jobTitle`, `title`, `position` |
| `location` | `location`, `jobLocation` |
| `datePosted` | `datePosted`, `posted`, `postedAt`, `date` |
| `applyLink` | `applyLink`, `applicationUrl`, `url`, `link` |
| `description` | `description`, `jobDescription`, `snippet` |

## Search Strategy

Build searches around `company × role × location`. Primary role queries: `Software Engineer II Backend`, `Software Engineer II`, `SWE II Backend`, `Backend Engineer`, `Backend Software Engineer`, `Senior Backend Engineer`, `Senior Software Engineer`, `Software Development Engineer II`.

Don't require exact title matches — titles vary a lot (`Member of Technical Staff` can be relevant at some companies). Use the description/responsibilities to judge whether the role is actually backend-focused, not just the title.

---

## Classification & Scoring

### Backend relevance
Positive signals: backend, back-end, server-side, distributed systems, microservices, APIs, REST, gRPC, platform, infrastructure, service architecture, scalability, high availability, databases, messaging, event-driven, Kafka, Redis, Spring Boot, Java, Node.js, AWS, Kubernetes.

Reject if the role is clearly primarily: frontend/front-end/UI/UX, React-only, iOS/Android/mobile, SDET/QA/manual testing, data analyst/data scientist, designer, product manager, DevOps-only, ML-only, or research scientist.

### Seniority (target ~4–7 YOE)
Preferred: SDE II, Software Engineer II/2, Senior Software Engineer, Senior Backend Engineer, Backend Engineer, Mid-level Backend Engineer.
Acceptable if requirements fit the level: Software Engineer, Software Development Engineer, Member of Technical Staff.
Reject on seniority regardless of backend fit: Intern, Graduate, New Grad, Campus, Fresher, Junior, Associate, Entry Level, 0–2 years. Don't reject just because the title says "Software Engineer" — check the actual requirements.

### Experience matching (candidate = 4.3 YOE)
- 0–2 yrs → reject
- 2–3 yrs → usually reject
- 3–4 yrs → possible
- 4–6 yrs → strong match
- 6–8 yrs → possible
- 8+ yrs → usually lower priority

Don't auto-reject "5+ years" — still highly relevant. "7+ years" should score lower but isn't an automatic reject.

### Fit score (0–100)

| Component | Points |
|---|---|
| Backend relevance | 25 (25 clearly backend-specific / 15 SWE role w/ substantial backend work / 5 mixed-generalist / 0 primarily non-backend) |
| Seniority / experience | 20 (20 clearly aligned SDE-II/Senior for 4.3 YOE / 15 general SWE 3–6 yr / 10 slightly off / 0 unsuitable) |
| Distributed systems | 15 (distributed systems, microservices, event-driven, Kafka, messaging, HA, large-scale, service architecture) |
| Java/Spring/backend stack | 15 (weight for Java, Spring Boot, Spring, Kafka, Redis, PostgreSQL, AWS, Kubernetes, Node.js — don't reject for a different language; architecture matters more than language) |
| Scalability / reliability | 10 |
| API / service architecture | 10 |
| Company relevance | 5 |

Fit categories: 90–100 EXCELLENT · 75–89 HIGH · 60–74 GOOD · 45–59 MODERATE · 0–44 LOW. **Show only EXCELLENT/HIGH/GOOD by default** — hide LOW-fit jobs unless the user explicitly asks for all matches.

---

## Relevance Rules (all must hold to appear in default output)

1. Company is whitelisted (and the actual employer, not just mentioned in the description).
2. Location matches target locations.
3. Role is backend-relevant.
4. Seniority is reasonably aligned.
5. Job has a usable, direct application URL.

Then rank by fit score.

## Deduplication

Dedupe on `normalizedCompany + normalizedJobTitle + normalizedLocation + applyLink`. When duplicates appear across searches, keep the record with (in priority order): more complete description → more specific location → direct application URL → most recent posting date.

## Freshness

For "latest/new/recent/this week's jobs" queries, prioritize recent postings; default `maxAgeDays = 14` unless the user specifies otherwise. Never fabricate a posting date — if the source only gives a relative string like "2 days ago", preserve it as-is; prefer an absolute date when available.

## Application URLs

Prefer a direct company career/application URL. Never present a Google search URL, LinkedIn search URL, or other generic search-result page as if it were a direct application link. If Apify returns multiple URLs for a job, pick the one that actually leads to the application.

---

## Output Format

For many results, lead with a compact table:

| Fit | Company | Role | Location | Posted |
|--:|---|---|---|---|
| 94 | Stripe | Backend Engineer | Remote | 1 day ago |
| 91 | Atlassian | Senior Software Engineer | Bangalore | 2 days ago |

Then detailed entries, sorted by `fitScore DESC, datePosted DESC`, only for the top matches:

```
## Relevant Backend Jobs

### 1. Company — Job Title

**Fit:** 91/100 — EXCELLENT
**Location:** Bangalore, India
**Posted:** 2 days ago

**Why it matches**
- Backend-focused role
- Strong distributed-systems responsibilities
- SDE-II/Senior-level scope
- Java/Spring experience is relevant
- Experience requirement aligns with 4.3 YOE

**Key technologies**
Java, Spring Boot, Kafka, Redis, AWS

**Apply:** <direct application URL>
```

Don't include raw scraper fields the candidate doesn't need.

---

## Default Search

If the user just says "find relevant jobs", use:

```yaml
companies: [Stripe, Atlassian, Razorpay, Postman, Google, Hotstar, redBus, Zomato,
            Swiggy, BlinkIt, Booking.com, BookMyShow, Uber, District, Microsoft, Celonis]
locations: [Bangalore, Remote, United States, Canada, Germany, Singapore, Malaysia]
experience_years: 4.3
max_age_days: 14
minimum_fit_score: 60
```

Interpret commands like "find SDE-II jobs", "find jobs in Bangalore", "find remote backend jobs", "find Stripe and Atlassian jobs", "search again", "show only high-fit jobs", "show me the best 10 jobs" against this profile/defaults unless the user explicitly overrides them.

## Failure Handling

- No jobs found → say so plainly: *"No relevant backend jobs were found for the current criteria."* Don't invent jobs.
- Actor run fails → *"I couldn't retrieve the job data from Apify because the Actor run failed."* Include the failure reason if available.
- Missing token → *"APIFY_API_TOKEN is not configured. Configure it before running the job search."* Do not ask the user to paste it into chat.

## Security

Never print or expose `APIFY_API_TOKEN`, `Authorization` headers, or other env secrets, in output or logs.