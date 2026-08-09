# Plan: Reaching ₹1 Crore+ Offers (7 YOE, Java Microservices + React + Python)

## Reality check first

₹1 Cr+ total compensation for a 7-year engineer is achievable but not guaranteed — and it rarely comes from base salary alone. In 2026, total comp at that level almost always requires strong system design skills and a role at a company with real RSU/ESOP vesting, with base salaries rarely crossing ₹50–60 LPA even at senior levels. The rest comes from equity (stock that vests over 4 years) and bonus, not a single cash number. That reframes the goal: you're not hunting for one big number, you're hunting for the **right level at the right company**.

Where ₹1 Cr+ actually shows up for someone at ~7-8 years:
- **FAANG India (Google, Amazon, Meta, Microsoft, Apple, Netflix)** at Senior SDE / L5-equivalent — senior engineers at FAANG India earn ₹60 LPA to ₹1.5 crore in total compensation including equity.
- **Well-funded unicorns / late-stage startups** (Flipkart, PhonePe, Razorpay, Swiggy, Atlassian India) at Staff/Principal level, mostly via ESOPs.
- **Top GCCs (Global Capability Centers)** of US firms at senior/staff bands.
- **Remote roles for US/EU companies**, paid in USD — often the fastest path, since $110-140k paid in USD converts to well above ₹1 Cr even without "FAANG" branding.

Your existing stack (Java microservices, React, Python) is genuinely well-positioned — it's explicitly named as a high-demand combination at top payers like Meta, and Python is your bridge into the highest-growth-premium area right now: AI/ML integration, which is commanding a 20–50% pay premium over plain backend/frontend roles.

---

## Phase 0 (Weeks 1–2): Pick your lane

You cannot prep for "everywhere" — pick 1 primary + 1 backup track:

| Track | Best fit if... | Primary skill gap to close |
|---|---|---|
| **A. Backend/Distributed Systems (Staff SDE)** | You like Java, infra, scale problems | System design depth, DSA sharpness |
| **B. Full-stack Product Engineering** | You like Java + React end-to-end, ownership | System design + frontend architecture at scale |
| **C. AI/ML-adjacent Engineering** | You're willing to lean into Python | LLM/agent tooling, RAG, ML infra basics |
| **D. Engineering Manager track** | You've led people/projects informally | People management narrative, org-level system design |

Given your Java + React + Python mix, **Track A or C** gives you the highest ceiling — they map directly onto what's paying the biggest premiums in 2026.

---

## Phase 1 (Months 1–4): Close the skill gap

### 1. System design — the single highest-leverage skill
This is the #1 differentiator between ₹25-40 LPA and ₹1 Cr+ offers at 7 YOE. Recruiters and panels expect you to design systems at scale, not just build features.
- Study: distributed caching, sharding, message queues (Kafka), consistency models, rate limiting, load balancing, database scaling (you already touch this in microservices — go deeper).
- Do 15-20 mock system design interviews (peer or paid, e.g. Pramp/interviewing.io).
- Be able to design: a URL shortener, a rate limiter, a notification system, a distributed job scheduler, a payments ledger — cold, on a whiteboard, in 40 minutes.

### 2. DSA — don't skip it, even at 7 YOE
Even senior/staff loops at FAANG and top product companies include DSA rounds.
- Target: 150-200 curated LeetCode problems (medium/hard), spaced over 3 months, not last-minute cramming.
- Focus areas: graphs, DP, sliding window, heaps, trees — these show up disproportionately in senior loops.

### 3. Layer AI/ML skills onto Python (high leverage, low effort given your base)
AI-integrated engineers are earning 20-50% more right now, and this is where you're already halfway there via Python.
- Build fluency in: RAG pipelines, vector databases (pgvector/Pinecone), LangChain/LlamaIndex or a raw-API equivalent, prompt engineering, basic agent orchestration.
- You don't need to become an ML researcher — you need to be the engineer who can **productionize AI features** (a rare, well-paid combination of backend + AI literacy).

### 4. Cloud depth
Pick one (AWS most common in Indian product cos) and go deep, not broad: IAM, VPC, ECS/EKS, Lambda, RDS, CloudWatch. Get AWS Solutions Architect – Associate or Professional if you don't already have it — it's a fast credibility signal to recruiters screening resumes.

### 5. Leadership/ownership narrative
At 7 YOE, interviewers expect stories of you owning a system, mentoring, driving a cross-team decision, or handling an incident — not just "I wrote code." Prepare 6-8 STAR stories now, in writing, covering: conflict, failure/recovery, technical leadership, ambiguity, mentoring, and impact with numbers.

---

## Phase 2 (Months 2–5, overlapping): Build proof, not just skill

Skills without proof don't move a resume. Build 1-2 visible artifacts:
- A GitHub project showing Java microservices + React + an AI feature (e.g., a RAG-powered support assistant, or an agent that automates a real workflow) — this single project can cover system design, full-stack, and AI in one story.
- Contribute to a well-known open-source project in your stack (Spring, React ecosystem, LangChain) — even a few merged PRs materially strengthen your resume and LinkedIn credibility.
- Write 3-4 technical posts/LinkedIn articles on real problems you solved (search visibility + recruiter inbound).

---

## Phase 3 (Months 3–6): Resume, LinkedIn, and positioning

- **Resume**: one page, quantified impact only ("reduced p99 latency by 40%", "led migration of X microservices serving Y RPS"), no task lists. Tailor per target company archetype (FAANG vs. product co vs. GCC — the framing differs).
- **LinkedIn**: headline should signal seniority + specialization (e.g., "Senior Software Engineer | Distributed Systems, Java/React, AI-integrated backend"). Recruiters search by these keywords.
- **Referrals over cold applications** — referred candidates get interviews at dramatically higher rates. Identify 15-20 target companies, find 2nd-degree connections on LinkedIn, and ask for referrals directly (not just "open to work").

---

## Phase 4 (Months 4-8): The interview funnel

1. **Target list**: 20-25 companies split across FAANG India, top Indian product cos/unicorns, GCCs, and 5-8 US/EU remote-first companies (Track A/C candidates especially — remote USD roles are often the highest-ROI path to ₹1 Cr+ equivalent).
2. **Apply in waves**: don't burn your best-fit companies first — do 5-6 "practice" interviews at mid-tier targets to calibrate before your top choices.
3. **Recruiter outreach**: message company recruiters directly on LinkedIn with a short, specific note — this often works better than portal applications at senior levels.
4. **Interview loop stages to expect**: phone screen (DSA) → system design → hands-on/coding → behavioral/leadership → hiring manager/bar-raiser. Prep each independently.

---

## Phase 5: Negotiation (this is where a big chunk of "1 crore" is actually won)

- Never give your current CTC first if you can avoid it; anchor on market range for the role/level.
- Get 2-3 competing offers running in parallel — this alone is often worth 15-30% more than negotiating a single offer solo.
- Understand the comp structure before comparing: base vs. bonus vs. RSU vesting schedule (4-year cliff/vest matters a lot for real take-home) vs. joining bonus.
- For equity-heavy offers, ask for the vesting schedule and current 409A/last-round valuation context — a headline "₹1 Cr" offer can be very different in year 1 vs. year 4.

---

## Realistic timeline

| Month | Focus |
|---|---|
| 1-2 | Pick track, start system design + DSA, start AI/Python upskilling |
| 3-4 | Build proof project, keep interview prep going, start resume/LinkedIn rework |
| 4-5 | Start referral outreach, apply to warm-up/mid-tier companies |
| 5-7 | Interview loops at top-tier targets, keep multiple pipelines alive |
| 7-8 | Negotiate multiple offers simultaneously, close |

This is an aggressive but realistic 6-8 month plan if you can dedicate 10-15 focused hours/week alongside your job.

---

## The honest caveat

Even with perfect execution, ₹1 Cr+ is a top-percentile outcome at 7 YOE — not the median outcome even for strong engineers. A more probable near-term outcome from this exact plan is landing in the ₹45-80 LPA range at a strong product company or GCC, with ₹1 Cr+ becoming realistic either immediately (if you land FAANG senior or a well-funded unicorn staff role) or within 1-2 further years of growth from there. Treat the plan as maximizing your probability and speed toward that number — not a guarantee, and be wary of anyone (course, "guaranteed placement" program, agency) who promises it as certain.
