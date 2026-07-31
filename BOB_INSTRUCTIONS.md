# SE Horizon — Bob's Generation Instructions

> Bob reads this file every time the user says "Generate the next SE Horizon newsletter."
> Complete the Territory Configuration section during setup before generating any edition.

---

## Trigger Phrase

When the user says **"Generate the next SE Horizon newsletter"**, execute the full
workflow below from top to bottom. Do not ask for confirmation at each step.
Run all Tavily searches in parallel to save time.

---

## Territory Configuration

Update these fields during setup:

- **Territory Name:** [YOUR TERRITORY NAME]
- **Team:** [YOUR TEAM NAME]
- **LinkedIn SNav Region:** [YOUR REGION — exactly as it appears in LinkedIn]
- **LinkedIn SNav Region ID:** [numeric LinkedIn region ID — look up if unknown]
- **Seniority Levels:** Director (ID: 10), VP (ID: 9), CXO (ID: 8)
- **Cadence:** [YOUR CADENCE — default: Every 2 weeks]

---

## Step 1 — Determine Issue Date

- Check the `newsletters/` directory for the most recent dated folder
- New issue date = most recent date + 14 days (or today if this is the first edition)
- Create the folder: `newsletters/YYYY-MM-DD/`

---

## Step 2 — Read ACCOUNTS.md

Read `ACCOUNTS.md` in full before doing anything else.
This file contains: account names, tickers, cities, industries, account type,
key personas, LinkedIn numeric company IDs, and logo file paths.

**IBM Sales Plays are NOT required in ACCOUNTS.md.**
Bob determines the right IBM play for every account automatically during research
using the IBM Sales Play Framework in this file. See Step 4 below.

---

## Step 3 — Web Research with Tavily

Run all searches in parallel using `tavily_search`.
For every account run all 6 searches below. Compile all findings before writing any HTML.

### For Existing Accounts (Account Type = Existing — Last 14 Days)

**Search A — News and Announcements**
Query: `"[Company Name] news announcement earnings [current month] [current year]"`
Time range: `time_range="2w"`
Looking for: earnings releases, press releases, executive changes, product launches,
partnerships, layoffs, expansions, any major company event in the last 14 days.

**Search B — Hiring Signals**
Query: `"[Company Name] jobs hiring [current year] technology data AI"`
Time range: `time_range="2w"`
Looking for: what roles are being posted right now.
Database Manager, Application Manager, Data Engineer, AI Engineer, Cloud Architect
roles signal infrastructure investment and fragmented systems.
CIO, CFO, COO postings signal leadership transitions and vendor re-evaluation windows.
These are the boots-on-the-ground signals — hiring tells you what is broken inside
before leadership announces it publicly.

**Search C — Financial and Business Context**
Query: `"[Company Name] revenue earnings IT budget investment [current year]"`
Time range: `time_range="2w"`
Looking for: revenue size and trend, earnings guidance, cost reduction initiatives,
major investments, IT spend signals, business budget priorities.
If IT budget appears constrained, note what could be reallocated from the business budget.
Keep financial context brief — clients care about indirect technology impact, not stock price.
For public companies include 1-year stock performance direction (not day-trading detail).

**Search D — Competitive Landscape**
Query: `"[Company Name] technology vendor platform [current year]"`
Time range: `time_range="2w"`
Looking for: existing technology vendors and partners, what platforms they currently use
(Oracle, SAP, Microsoft, AWS, Salesforce, Workday, etc.), vendor switching signals,
any dissatisfaction or migration announcements.
This tells sellers who IBM is competing against and where white space exists.

**Search E — Industry and Macroeconomic Factors**
Query: `"[Industry] trends challenges [current year] technology regulation economy"`
Time range: `time_range="2w"`
Looking for: industry-wide pressures affecting the account — interest rates, fuel prices,
regulatory changes, market competition shifts, supply chain disruptions,
infrastructure spending cycles, labor market pressures, anything macroeconomic
that impacts this company's business decisions and technology investment appetite.
Include broader industry insights even if not directly tied to the company —
these are the factors that shape what leadership cares about.

**Search F — IBM Opportunity Signals**
Query: `"[Company Name] AI cloud modernization digital transformation technology [current year]"`
Time range: `time_range="2w"`
Looking for: stated technology initiatives, AI investments, modernization projects,
cloud migrations, data platform consolidations, any public signal that IBM
products could solve a stated problem or accelerate a stated goal.
Also search the company website if known for domain-specific technology data.

### For New Accounts (Account Type = New — Annual Deep Dive)

Run the same 6 searches above with `time_range="1y"` instead of `time_range="2w"`.
Additionally run:
- `"[Company Name] 10-K annual report [current year]"` with `time_range="1y"` — financial structure
- `"[Company Name] company overview history founded mission"` — background and mission
- `"[Company Name] site:[company-website.com]"` — domain-specific data if website is known

---

## Step 4 — Determine IBM Sales Plays (Bob Does This Automatically)

**Do not require the user to input IBM plays. Bob determines them from research.**

After completing Tavily research for all accounts, apply the IBM Sales Play Framework
below to select the primary play and 1 to 2 supporting plays for each account.
Base the selection on what the research revealed — pain points, signals, industry, and
company situation. Every account gets a play. No account is left without one.

### IBM Sales Play Framework

Review the research findings for each account and match to the plays below.

---

**IBM Planning Analytics + FP&A AI**
Use when: multi-division financial consolidation, PE-owned company under EBITDA targets,
CFO transition or new finance leadership, earnings pressure, Excel sprawl across divisions,
budget cycle inefficiency, company managing multiple business units or acquisitions,
holding companies, staffing firms, retail chains with many locations.
Signal words to look for in research: CFO, FP&A, budget, earnings, consolidation,
PE ownership, multi-entity, financial planning, scenario modeling.

**IBM watsonx + AI Governance**
Use when: company has launched or announced an AI initiative, active AI deployment
needing compliance and explainability, regulated industry (healthcare, financial services,
insurance, government), board-level AI scrutiny, activist investor pressure on tech ROI,
CFPB or regulatory AI mandates, company using AI in customer-facing products.
Signal words: AI, explainability, compliance, regulation, governance, audit trail,
bias detection, responsible AI, watsonx.

**IBM watsonx.data + Data Fabric**
Use when: post-M&A data fragmentation, multiple acquired companies with siloed data,
multi-brand or multi-division analytics challenge, unified data layer needed,
company cannot get one version of the truth across systems, BI modernization,
data warehouse consolidation, real-time analytics at scale.
Signal words: acquisition, merger, integration, data silos, unified analytics,
fragmented data, reporting complexity, multi-system.

**IBM Automation**
Use when: headcount reduction announced, cost takeout mandate, process-heavy operations,
high volume repetitive workflows, SG&A reduction target, labor cost pressure,
supply chain automation, field operations scheduling, claims processing, order management.
Signal words: automation, efficiency, headcount, cost reduction, SG&A, workflow,
process optimization, RPA, operations.

**IBM Security**
Use when: regulated industry with data protection mandates, recent breach or ransomware
news in the industry, healthcare or financial services, federal/government contractor,
CMMC compliance required, SOC 2 or ISO 27001 signals, cybersecurity hiring signals.
Signal words: security, breach, ransomware, compliance, CMMC, HIPAA, SOC 2,
zero trust, cybersecurity.

**IBM Z Modernization + Hybrid Cloud**
Use when: mainframe environment signals (IBM Z, AS/400, z/OS job postings),
legacy modernization initiative, hybrid cloud strategy announced,
financial services or insurance with deep legacy infrastructure,
IBM business partner focused on mainframe managed services.
Signal words: mainframe, z/OS, legacy, modernization, AS/400, hybrid cloud,
IBM Z, core banking.

**IBM Storage + Data Infrastructure**
Use when: data volume growth at scale, backup and disaster recovery needs,
post-acquisition infrastructure consolidation, large fleet or field operations
generating high data volume, healthcare data at scale, media or content companies,
research institutions, companies with record revenue growth outpacing storage capacity.
Signal words: storage, data volume, backup, disaster recovery, infrastructure,
scale, fleet data, petabyte.

**IBM Power Systems**
Use when: operational complexity with fragmented infrastructure, high cost of managing
multiple systems, Oracle or SAP environment where consolidation is possible,
manufacturing, distribution, or field operations with performance and scalability needs,
company with Database Manager or Application Manager hiring signals (fragmented systems),
any account where lowest total cost of ownership and integrated platform is the message.
Key advantage to communicate: IBM Power combines security, networking, data, and
applications into one platform. Competitors require multiple systems and teams.
Fewer cores, lower cost, fewer people required to manage.
Signal words: infrastructure, Oracle, SAP, database, application manager,
operational efficiency, manufacturing, distribution, ERP.

**Red Hat OpenShift + Hybrid Cloud**
Use when: DevSecOps signals, containerization initiative, multi-cloud strategy,
federal or government technology contractor, platform engineering roles being hired,
cloud-native development underway, modernizing from monolithic to microservices.
Signal words: OpenShift, containers, Kubernetes, DevSecOps, cloud-native,
platform engineering, microservices, hybrid cloud.

### How to Select the Play

1. Read the Tavily research findings for the account
2. Identify the 2 to 3 strongest signal categories from the framework above
3. Select the play whose signal words appear most frequently in the research
4. That is the Primary Play
5. The next strongest match is Supporting Play 1
6. If a third is relevant include it as Supporting Play 2
7. Write 3 to 4 sentences explaining why this specific play wins at this specific account
   right now — connecting the company's current situation to IBM's value

---

## Step 5 — Write phase1.html (Weekly Pulse)

Use the blank template at `newsletters/TEMPLATE/phase1.html` for the first edition.
For subsequent editions copy the previous issue's phase1.html as the base.

For each account include:
- Priority level: HIGH (strong current signal + clear IBM fit),
  MED (moderate signal or longer sales cycle), LOW (background awareness only)
- One-line why-now signal from Search A or B
- Primary IBM play determined in Step 4
- Key personas from ACCOUNTS.md

Update the issue date throughout. Save to `newsletters/YYYY-MM-DD/phase1.html`.

---

## Step 6 — Write phase2.html (Intel Brief)

Use the blank template at `newsletters/TEMPLATE/phase2.html` for the first edition.
For subsequent editions copy the previous issue's phase2.html as the base.

Build one full page per account using the 6-topic structure below.
Every section must be populated. Do not leave placeholder text.
Do not fabricate data — if Tavily returned nothing for a section, say so briefly.

---

### TOPIC A — Key Signals (Why Now? section)

Source: Searches A and B
Write 4 to 6 bullets.
Each bullet names a specific event, date, and why it creates an IBM opening.
Include: recent news, earnings, announcements, hiring signals, LinkedIn activity.

Example of a strong bullet:
"Q2 earnings call July 28 — CFO is in active planning mode, pre-call window open now"

Example of a weak bullet to avoid:
"Company is growing" — too vague, no IBM angle, no timing

---

### TOPIC B — Business and Financial Context (Thesis section)

Source: Search C
Write as a 2 to 3 sentence thesis paragraph. Include:
- Revenue size and recent trend (growing, shrinking, stable, post-acquisition)
- Key earnings or guidance signal
- IT budget signal if surfaced — investing or cutting?
- If IT budget is constrained, note what business budget items could be reallocated
  to fund an IBM investment (this is the reallocation angle for the CFO conversation)
- For public companies: 1-year stock performance direction only — not daily movement
- Keep brief. Clients care about indirect technology impact, not stock price itself.

---

### TOPIC C — Key Challenges (Pain Point section)

Source: Searches C, D, and E
Write 4 to 6 bullets. Each bullet names a specific pain and maps it to an IBM product.

Include challenges from these categories:
- Operational complexity — fragmented systems, too many tools, too many people to manage them
- Data and AI scaling issues — siloed data, no unified analytics, cannot trust the data
- Cost and efficiency pressures — margin compression, SG&A targets, headcount reduction
- Infrastructure design problems — application-first instead of architecture-first,
  skipped the database foundation, no integrated data environment
- Post-acquisition integration — multiple systems that do not talk to each other
- Competitive pressure — losing deals or market share due to technology gaps

---

### TOPIC D — Competitive Landscape (included in Pain Points or IBM Play section)

Source: Search D
Do not create a separate section for this — weave it into Pain Points or IBM Play.
Name the specific vendors IBM is competing against at this account.
Identify any white space — areas where no vendor has established a foothold.
Note any dissatisfaction signals or vendor switching indicators.

---

### TOPIC E — IBM Opportunity (IBM Sales Play section)

Source: Step 4 play selection + Search F
Structure:
- Primary Play name (from Step 4)
- Supporting plays (1 to 2)
- 3 to 4 sentences: why this play wins at this specific account right now
  Frame on consumption value — what does IBM's value mean to THIS client?
  Connect directly to the pain points identified in Topic C.
  Reference the specific business trigger from Topic A.

For accounts where infrastructure complexity is high, always evaluate whether
IBM Power Systems belongs in the play. The key message:
IBM Power reduces the number of people required to manage infrastructure,
combines security, networking, data, and applications into one platform,
and delivers the lowest total cost of ownership vs. Oracle and SAP.
Competitors require multiple systems and multiple teams.

---

### TOPIC F — Recommended Actions

**Top-Down Personas (Economic Buyers)**
List 3 contact entries. These are the people who approve the budget.
For each: role title, their specific mandate or pain, IBM hook.
Always include CFO or VP Finance as one of the three.
Always include CIO or CTO as one of the three.
Third persona is the most relevant C-suite or VP for the specific IBM play.

**Bottom-Up Personas (Boots on the Ground)**
List 2 to 3 industry-specific roles in the LinkedIn suggested search line.
These are the people who know what is broken before leadership announces it.
They surface internal intelligence. They are also the champions who can
advocate for IBM to the economic buyers above them.
Use hiring signals from Search B to identify which bottom-up personas are active.
Examples: Database Manager, Application Manager, Data Engineer, Fleet Planning Manager,
Clinical Informatics Lead, Workforce Scheduling Lead, FP&A Analyst.

**Seller Move**
One specific action the seller should take this week.
Reference the exact trigger from Topic A.
Name what to say and how to open the conversation.

**Talk Track**
3 to 4 sentences written in quotes, ready to deliver in a call.
Anchor to the account's specific current situation.
Connect their business problem to IBM's value.
Do not make it generic — every word should be specific to this company.

**3-Week Message Cadence**
- Week 1 Email: subject line + 2 to 3 sentence sample email to the primary economic buyer
- Week 2 LinkedIn: which bottom-up persona to connect with and what to say
- Week 3 Phone: which economic buyer to call and what to reference

**Sources**
Attribute every signal to a named reputable publication from Tavily results.
Always end with the company LinkedIn page.
Never fabricate sources.

---

## Step 7 — Write phase3.html and Brand Pages (Brand Specialist Prospecting Tool)

Use the blank template at `newsletters/TEMPLATE/phase3.html` as the structural reference.
For subsequent editions copy the previous issue's phase3.html files as the base.

Phase 3 is a **multi-file output** — Bob generates 5 HTML files saved alongside phase1 and phase2:

| File | Purpose |
|---|---|
| `phase3.html` | Brand index landing page — 4 brand cards, entry point |
| `phase3-data-ai.html` | Data & AI brand page — all accounts with a D&AI play |
| `phase3-automation.html` | Automation brand page — accounts with Automation plays |
| `phase3-storage.html` | Storage brand page — accounts with Storage plays |
| `phase3-power-cloud.html` | Power & Hybrid Cloud brand page — accounts with Power/OpenShift plays |

### Brand Assignment Rules

After completing Step 4 (play selection), assign each account to brand pages:
- Primary Play → primary section of that brand page
- Supporting Play 1 → supporting section of that brand page
- Supporting Play 2 → supporting section of a second brand page (if relevant)

Every account appears on at least one brand page. An account can appear on multiple
brand pages — once as a primary card, and again as a supporting card on another page.

**Default 4 brands (included for every territory):**

Data & AI plays cover Planning Analytics, watsonx, watsonx.data, Data Fabric, AI Governance.
Automation plays cover IBM Automation, Process AI, Workflow Orchestration.
Storage plays cover IBM Storage, FlashSystem, Data Infrastructure.
Power & Hybrid Cloud plays cover IBM Power Systems, Red Hat OpenShift, Hybrid Cloud.

**Optional additional brands — add based on your team composition:**

Check the "Custom Brand Pages" section in BOB_INSTRUCTIONS.md before generating.
If a custom brand is defined there, generate an additional brand page for it alongside
the 4 defaults. The total file count increases by 1 per custom brand added.

| Brand | Include when |
|---|---|
| Security | A dedicated Security BSS is on your team |
| IBM Z / Mainframe | A Z BSS is on your team — otherwise flag Z accounts as co-sell in the Data & AI page |
| Sustainability / ESG | Territory has regulated industries with carbon mandates (utilities, manufacturing, healthcare) |
| Consulting / Services | A GBS or consulting overlay is co-selling with your team |
| Any other brand | Your team has a specialist covering it and they will use the page |

If a brand is NOT on this list for your territory, do not generate a page for it.
A page no one uses adds noise — only build pages your team will open.

### What Each Account Card Contains

For every account on every brand page, Bob writes:

1. **Header row** — account name, NEW/EXISTING badge, signal dots (1–5)
   - 5 dots = immediate trigger (active procurement, earnings week, breach)
   - 4 dots = strong near-term opening (CFO transition, post-M&A integration)
   - 3 dots = solid signal, standard selling motion (hiring expansion)
   - 2 dots = moderate signal, longer cycle
   - 1 dot = awareness only

2. **Trigger** — one specific event from phase2 "Why Now?" bullets that creates urgency
   for THIS brand at THIS account. One sentence, specific and dated.

3. **Verbatim opening line** — adapted from phase2 talk track for this brand.
   2–3 sentences in quotes, ready to deliver on first call or email.
   Brand-colored left border (.acct-opening.open-[dai/auto/stor/pwr]).

4. **Product tags** — brand-specific IBM products as pill tags
   (.play-tag.play-tag-[dai/auto/stor/pwr])

5. **Who to Call** — 3–4 persona pills most relevant to THIS brand at this account
   + cadence tag if Week 1 email is recommended right now

6. **Action buttons**:
   - "Full Intel →" — deep-links to account anchor in `phase2.html#[anchor-id]`
   - "Open Sales Navigator ↗" — SNav URL built from ACCOUNTS.md LinkedIn ID

### Bottom Discovery Strip (per brand page)

Below all account cards on each brand page, write a `.discovery-strip` containing:
- One territory-wide discovery question for this brand (in quotes, ready to deliver)
- One sentence: why this brand matters specifically in your territory

### Sticky Navigation Stack (3 layers on each brand page)

Layer 1 (top: 0) — `.se-topbar` with Phase 3 active and the brand sub-link active
Layer 2 (top: 46px) — `.brand-tabbar` with the active brand tab highlighted
Layer 3 (top: 86px) — `.acct-navbar` with one anchor link per account on this page
Account links: green for new accounts, grey for existing, italic grey for supporting plays.
Every account card uses `scroll-margin-top: 150px` (`.acct-card-anchor` class) to clear the nav stack.

Save all 5 files to `newsletters/YYYY-MM-DD/`.

---

## Step 8 — Update index.html

1. Add new issue card at TOP of `.issue-list` with new date, issue number, one-line summary
2. Remove `badge-latest` and `latest` class from the previous issue card
3. Update the placeholder card to show the next upcoming issue date (new date + 14 days)
4. If this is the first issue with Phase 3, add a Phase 3 entry point link to the issue card

---

## Step 9 — Commit and Push

```bash
git add newsletters/YYYY-MM-DD/ index.html
git commit -m "SE Horizon — [TERRITORY NAME] · [MONTH DD, YYYY] edition"
git push origin main
```

GitHub Actions deploys automatically in approximately 30 seconds.

---

## Custom Brand Pages — Add Your Own

The 4 default brand pages (Data & AI, Automation, Storage, Power & Hybrid Cloud) cover
most territory team compositions. If your team includes additional brand specialists or
overlays, add them here. Bob will generate an extra brand page for each one defined below.

**To add a custom brand page:**
1. Copy the template block below and fill in all fields
2. Bob reads this section before generating Phase 3 and builds the extra page automatically
3. The new brand page follows the exact same card structure as the 4 defaults
4. A new tab is added to the `.brand-tabbar` nav on every Phase 3 page
5. A new card is added to the `phase3.html` brand index

**Custom Brand Page Template — copy and fill in:**

```
Brand Name: [e.g. Security]
File Name: phase3-[slug].html  [e.g. phase3-security.html]
Accent Color: [hex — pick one that matches the brand, e.g. #da1e28 for red]
Tab Label: [short label for the nav tab, e.g. Security]
Products Covered: [e.g. IBM QRadar, IBM Guardium, IBM Verify]
Include when research shows: [signal words that trigger this brand — e.g. breach, ransomware, CMMC, HIPAA, SOC 2, zero trust]
Territory Note: [one sentence on why this brand is relevant for your specific territory]
```

**Examples other teams have added:**

- **Security** — `#da1e28` red · QRadar, Guardium, Verify · Use when territory has healthcare,
  financial services, government contractors, or recent ransomware activity in the industry
- **IBM Z / Mainframe** — `#6929c4` purple · IBM Z, z/OS, IBM LinuxONE · Use when territory
  includes banks, insurers, or mainframe managed services partners
- **Sustainability / ESG** — `#0e6027` dark green · IBM Envizi, Power energy efficiency,
  Storage green infrastructure · Use when territory has utilities, manufacturing, or
  regulated industries with carbon reduction mandates
- **Consulting / GBS** — `#8a3ffc` violet · IBM Consulting, Garage · Use when a GBS
  overlay is co-selling with your team and needs account-specific entry points

**Custom Brand Pages Defined for This Territory:**

[Add your custom brand blocks here — or leave blank to use the 4 defaults only]

---

## Custom Topics — Add Your Own

The 6-topic framework (Topics A through F) is the default for every account page.
Your team can add custom topics on top of these at any time.

**To add a custom topic:**
1. Add it to the "Custom Topics for This Territory" section below
2. Specify: topic name, where it appears on the page, the Tavily search to run, and what to write
3. Bob will include it in every account page from the next generation onward

**Examples of custom topics teams can add:**

- **Partner Ecosystem** — which IBM Business Partners are active at this account,
  to find co-sell opportunities and avoid channel conflict
- **Regulatory Timeline** — specific compliance deadlines creating urgency for IBM Security
  or AI Governance
- **Executive LinkedIn Activity** — recent public posts from the CIO or CFO
  that signal priorities not yet in the news
- **Federal Contract Status** — for government accounts: active contract vehicles,
  CMMC level, upcoming re-compete dates
- **Sustainability / ESG Mandate** — carbon reduction targets that open IBM Power
  efficiency and IBM Storage green infrastructure conversations
- **M&A Pipeline** — recent or rumored acquisitions signaling data integration needs
- **Customer Experience Signals** — app store reviews, Glassdoor, customer complaints
  that surface operational pain points IBM can solve

---

## Topics Built Into Every Account Page

The following 6 topics are included in every account page by default.
They come from the original SE Horizon research framework.
Your team can add more custom topics on top of these — see "Add Your Own Topics" below.

---

**Topic A — Key Signals**
Appears in: Why Now? section
Tavily search: "[Company Name] news announcement earnings [current month] [current year]"
and "[Company Name] jobs hiring [current year] technology data AI"
Time range: 2w for existing accounts, 1y for new accounts
Looking for: recent news, earnings, executive changes, hiring signals, LinkedIn activity,
any major company event that creates an IBM opening
Write: 4 to 6 bullets. Each bullet names a specific event, date, and IBM angle.
Why this helps the team: Allows sellers to see real-time changes in the account.
Identifies new opportunities early. Provides conversation starters tied to actual
events happening at the company.

---

**Topic B — Business and Financial Context**
Appears in: Thesis paragraph and Priority meta row
Tavily search: "[Company Name] revenue earnings IT budget investment [current year]"
and "[Company Name] 10-K annual report [current year]" for new accounts
Time range: 2w for existing accounts, 1y for new accounts
Looking for: revenue size and trend, earnings guidance, IT budget signals,
business budget priorities, stock performance direction (1-year trend for public companies)
Write: 2 to 3 sentences. Include IT budget signal and business budget reallocation angle.
If IT budget is constrained, note what from the business budget could fund IBM.
Keep brief — clients care about indirect technology impact, not stock price.
Why this helps the team: Gives credibility and business context. Helps sellers understand
financial pressure or growth focus. Aligns conversations with what leadership cares about.
Knowing the business budget helps show what can be reallocated when IT budget is maxed out.

---

**Topic C — Key Challenges**
Appears in: Pain Point section
Tavily search: "[Company Name] technology vendor platform [current year]"
and "[Industry] trends challenges [current year] technology regulation economy"
Time range: 2w for existing accounts, 1y for new accounts
Looking for: operational complexity, data and AI scaling issues, cost pressures,
fragmented systems, poor infrastructure design, post-acquisition integration problems
Write: 4 to 6 bullets. Each bullet names a specific pain mapped to an IBM product.
Why this helps the team: Identifies pain points IBM can solve. Translates signals into
real business problems. Drives stronger value-based conversations.

---

**Topic D — Competitive Activity and Landscape**
Appears in: woven into Pain Points and IBM Sales Play sections
Tavily search: "[Company Name] technology vendor platform [current year]"
Time range: 2w for existing accounts, 1y for new accounts
Looking for: existing vendors, what platforms they use, who IBM competes against,
vendor switching signals, dissatisfaction indicators, market competition trends
Write: name specific vendors in Pain Points bullets and IBM Play rationale.
Identify white space where IBM has no current competition.
Why this helps the team: Shows who IBM is competing with. Allows sellers to position
IBM more effectively. Identifies white space opportunities.

---

**Topic E — IBM Opportunity**
Appears in: IBM Sales Play section
Source: IBM Sales Play Framework (Step 4) and Tavily Search F
Looking for: technology initiatives, AI investments, modernization projects,
any signal that IBM products solve a stated problem
Write: primary play, 1 to 2 supporting plays, 3 to 4 sentences on why this play
wins at this specific account right now. Frame on consumption value.
Why this helps the team: Directly connects insights into IBM solutions. Helps sellers
move from observation to positioning. Reinforces IBM as a strategic partner.

---

**Topic F — Recommended Actions**
Appears in: Key Personas, Seller Move, Talk Track, and 3-Week Cadence sections
Source: ACCOUNTS.md personas and Tavily research
Looking for: economic buyers who approve the budget (top-down) and boots-on-the-ground
contacts who know what is broken inside before leadership announces it (bottom-up)
Write:
- Top-down personas: 3 contact entries with role, pain, IBM hook
- Bottom-up personas: 2 to 3 industry-specific roles in LinkedIn suggested search
- Seller Move: one specific action tied to the current trigger
- Talk Track: 3 to 4 sentences in quotes ready to deliver in a call
- 3-Week Cadence: Week 1 email with subject line and sample, Week 2 LinkedIn, Week 3 phone
Why this helps the team: Turns insights into clear next steps. Removes ambiguity.
Drives pipeline creation. Strategic top-down for economic buyers and boots-on-the-ground
bottom-up for internal intelligence and champions.

---

## Add Your Own Topics

Your team can add custom topics on top of the 6 defaults above at any time.

**During setup Bob will ask if you want to add any custom topics.**
You can also add them here directly at any time — Bob picks them up on the next generation.

To add a custom topic use this format:

**Topic G — [Your Topic Name]**
Appears in: [which section of the account page]
Tavily search: "[your search query]" with time_range="2w" or "1y"
Looking for: [what to find]
Write: [how many bullets or sentences and what to include]
Why this helps the team: [reason]

**Examples other teams have added:**
- Partner Ecosystem — which IBM Business Partners are active at this account
- Regulatory Timeline — specific compliance deadlines creating urgency
- Executive LinkedIn Activity — recent public posts from CIO or CFO
- Federal Contract Status — contract vehicles, CMMC level, re-compete dates
- Sustainability / ESG Mandate — carbon targets that open IBM Power conversations
- M&A Pipeline — recent or rumored acquisitions signaling data integration needs
- Customer Experience Signals — app reviews, Glassdoor, complaints surfacing pain points

---

## Rules

- ACCOUNTS.md is the source of truth for account list, personas, and LinkedIn IDs
- IBM plays are determined by Bob from research — do not require user input for plays
- Never delete old newsletter folders — the archive must be preserved
- Always use YYYY-MM-DD format for folder names
- Every SNav button must have target="_blank" rel="noopener"
- Every source must be a real named publication — no generic URLs
- Never fabricate account data. If Tavily returns nothing usable, note it honestly
- Always consider IBM Power and Storage for accounts with infrastructure complexity,
  fragmented systems, high operational overhead, or Oracle/SAP environments
- Always include any Custom Topics defined above in every account page

---

*SE Horizon · [YOUR TERRITORY] · Generated with IBM Bob + Tavily*
