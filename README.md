# SE Horizon — Territory Intelligence Newsletter

> Built with IBM Bob + Tavily. Auto-deploys to GitHub Pages on every push.

---

## FOR THE HUMAN READING THIS

SE Horizon is a biweekly AI-generated account intelligence brief for IBM SE teams.

Every two weeks IBM Bob researches every account in your territory using live web search,
then writes a full briefing covering what is happening at each company right now, which
IBM products fit, who to call, and exactly what to say. It publishes automatically to
a website your whole team can open on their phone before a call.

**Before you do anything else, complete SETUP.md.**
SETUP.md walks you through the four one-time steps:
creating your GitHub repo, enabling GitHub Pages, getting your Tavily API key,
and adding Tavily to Bob. None of those require any technical background.
Each step is written out click by click.

Once setup is done, come back here and say to Bob:

```
Set up my SE Horizon newsletter.
```

Bob will read this file and walk you through the rest interactively.

---

## The Design Is Yours to Change

The repo ships with a complete working design — dark IBM-styled pages, scrollable
account navigation, a cover page with Quick Plays table, color-coded new account
banners, and a 3-week cadence section on every account page.

**You are not locked into this design at all.**

If your team wants a different look — lighter colors, a different layout, your
team's branding, Carbon Design System, or something completely different — tell
Bob what you want and it will redesign everything from scratch. The original
South Florida design was built exactly this way: by describing the desired output
to Bob and letting it generate the HTML and CSS. No design tools were used.

To get a custom design say to Bob:

```
Redesign the SE Horizon template for my territory.
I want: [describe your preferred style]
```

Examples of what teams have asked for:
- "Clean white background, minimal layout, IBM Carbon colors"
- "Dark theme but with our team colors instead of IBM blue"
- "One page per account instead of two files"
- "A simpler single-column layout that prints well"

Bob will generate a new design while keeping all the account data sections intact
so the generation workflow still works correctly.

---

## FOR BOB — SETUP WORKFLOW

When the user says "set up my SE Horizon newsletter", execute the following steps
in order. Ask the user for information as needed. Do not skip steps.

---

### Step 1 — Confirm Tavily is Connected

Run a quick test search:
`tavily_search("IBM watsonx latest news", time_range="1w")`

If it returns results, Tavily is connected. Tell the user and move to Step 2.

If it fails, stop and tell the user:
"Tavily is not connected yet. Please complete Step 3 in SETUP.md first —
go to tavily.com, get your free API key, and tell me:
'Add Tavily as an MCP server using my API key: [YOUR KEY]'
Then come back and say 'set up my SE Horizon newsletter' again."

---

### Step 2 — Collect Territory Information

Ask the user the following questions one at a time. Wait for each answer before asking
the next. Save all answers — you will use them to update BOB_INSTRUCTIONS.md.

1. "What is your territory name? For example: IBM Northeast, IBM Mid-Atlantic, IBM Texas"
2. "What is your team name or role? For example: Northeast Solutions Engineering Team"
3. "What region should I use for LinkedIn Sales Navigator filters?
   This is the region name exactly as it appears in LinkedIn —
   for example: New York City Metropolitan Area, State of Texas, Pacific Northwest"
4. "How often do you want to publish? Every 2 weeks is the default."

---

### Step 3 — Collect Account List

Tell the user:
"Now I need your account list. For each account tell me:
- Company name
- Ticker symbol (or Private if not public)
- Headquarters city and state
- Whether this is an account you actively cover (Existing) or a new one
  you want a full annual deep dive on (New)
- The key personas you want to target (CFO, CIO, and 2-3 industry-specific titles)

You do NOT need to provide IBM plays — I will determine the right play for every
account automatically from live research. That is one less thing to prepare.

You can give me all accounts at once or one at a time. I will confirm each one
before moving on."

As the user provides accounts, build the ACCOUNTS.md file using the template format.
Confirm the full list with the user before saving.

---

### Step 4 — Collect LinkedIn Sales Navigator IDs

Tell the user:
"For each account I need the LinkedIn Sales Navigator numeric company ID.
This is what makes the SNav buttons in the brief open filtered to the exact company.

Here is how to find it:
1. Open LinkedIn Sales Navigator in your browser
2. Click Accounts in the top navigation
3. Search for the company name
4. Click through to their account page
5. Look at the URL — it will contain /sales/company/XXXXXXX
6. That number is the ID

Go look up each account and bring me the numbers. I will wait.
You can paste them back as a simple list like:
Company Name — 123456"

Once the user returns with IDs, update ACCOUNTS.md with each one.
If a company cannot be found in SNav, note it as "Not found" and move on.

---

### Step 5 — Collect Logos

Tell the user:
"For each account I need a logo file dropped into the assets/logos/ folder.

Best places to find logos:
- Company press kit or Newsroom page — search [Company Name] press kit
- Google Images — search [Company Name] logo PNG transparent
- Company LinkedIn page — right-click the logo and save image
- Wikipedia — company pages usually have a clean SVG in the infobox

Naming rules:
- Lowercase, no spaces
- Use the company short name: acme.png, globalbank.svg
- Drop the file into assets/logos/ in this repo

If a company has no accessible logo, just skip it —
the template will show a text placeholder with the company initials.

Go add your logos and tell me when you are done."

Once the user confirms, update the logo field in ACCOUNTS.md for each account.

---

### Step 6 — Update BOB_INSTRUCTIONS.md

Using the territory information collected in Step 2, update BOB_INSTRUCTIONS.md:
- Replace [YOUR TERRITORY NAME] with the user's territory name
- Replace [YOUR TEAM NAME] with the user's team name
- Replace [YOUR REGION] with the user's LinkedIn SNav region name
- Replace [YOUR CADENCE] with the user's publishing cadence

Save the file.

---

### Step 6b — Ask About Custom Topics

After saving BOB_INSTRUCTIONS.md, ask the user:

"Your newsletter already includes 6 research topics for every account:

  A — Key Signals (recent news, earnings, hiring)
  B — Business and Financial Context (revenue, IT budget, stock trend)
  C — Key Challenges (operational, data, cost pain points)
  D — Competitive Landscape (existing vendors, white space)
  E — IBM Opportunity (sales play, why IBM wins here)
  F — Recommended Actions (personas, talk track, 3-week cadence)

Would you like to add any custom topics on top of these?

Examples:
  - Partner Ecosystem — which IBM Business Partners are active at each account
  - Regulatory Timeline — compliance deadlines creating urgency
  - Executive LinkedIn Activity — recent posts from CIO or CFO
  - Federal Contract Status — contract vehicles, CMMC level, re-compete dates
  - M&A Pipeline — recent acquisitions signaling data integration needs
  - Your own idea — anything specific to your territory or industry

Type the topics you want to add or say 'no' to keep the 6 defaults and move on."

If the user adds custom topics, add them to the "Add Your Own Topics" section
in BOB_INSTRUCTIONS.md using the standard format before saving.
If the user says no, move on to Step 7.

---

### Step 7 — Confirm Everything and Generate

Tell the user:
"You are all set. Here is what I have configured:

  Territory: [territory name]
  Accounts: [number] accounts in ACCOUNTS.md
  Design: [default or custom description]
  Topics: Topics A through F [plus any custom topics added]
  LinkedIn IDs: [number confirmed / number still needed]

Say 'Generate the next SE Horizon newsletter' and I will research all your
accounts using Tavily, determine the right IBM play for each one, write the
full brief, and deploy it to your GitHub Pages site automatically.

Your site will be live at: https://[your-org].github.io/[your-repo]/"

---

## REPO STRUCTURE

```
se-horizon/
├── README.md                     ← This file — Bob reads this for setup
├── ACCOUNTS.md                   ← Your account list — Bob reads this before every generation
├── BOB_INSTRUCTIONS.md           ← Bob's generation workflow — updated during setup
├── SETUP.md                      ← One-time human setup steps (GitHub + Tavily)
├── assets/
│   └── logos/                    ← Drop account logo files here
├── newsletters/
│   ├── TEMPLATE/                 ← Blank templates Bob uses for first edition
│   │   ├── phase1.html           ← Weekly Pulse template
│   │   ├── phase2.html           ← Intel Brief template
│   │   └── phase3.html           ← Brand Specialist tool template + generation guide
│   └── YYYY-MM-DD/               ← One folder per edition (Bob creates these)
│       ├── phase1.html           ← Weekly Pulse
│       ├── phase2.html           ← Intel Brief
│       ├── phase3.html           ← Brand Index landing page
│       ├── phase3-data-ai.html   ← Data & AI brand page
│       ├── phase3-automation.html ← Automation brand page
│       ├── phase3-storage.html   ← Storage brand page
│       └── phase3-power-cloud.html ← Power & Hybrid Cloud brand page
└── .github/
    └── workflows/
        └── deploy.yml            ← GitHub Actions auto-deploy (already configured)
```

---

## WHAT GETS PUBLISHED EACH EDITION

**Weekly Pulse (phase1.html)**
One-page rapid summary of every account. Priority rating, one-line signal,
IBM play, key personas. For a seller who has 5 minutes before a call.

**Intel Brief (phase2.html)**
One full page per account covering:
- Key signals from the last 14 days (or 12 months for new accounts)
- Business and financial context — revenue, earnings, IT budget signals
- Key challenges — operational, data, cost pressures
- Competitive landscape — who they use, who IBM is up against
- IBM opportunity — where IBM wins and why
- Target personas — top-down economic buyers AND bottom-up contacts
- LinkedIn Sales Navigator button — pre-filtered to exact company, region, seniority
- 3-week outreach cadence — email, LinkedIn, phone
- Talk track — ready to deliver in a call

**Brand Specialist Prospecting Tool (phase3.html + brand pages)**
HTML files that organize every account by IBM brand track. Any IBM brand specialist
or overlay seller can open their page and instantly see:
- Every account in the territory relevant to their brand
- A verbatim opening line (ready to deliver on the first call)
- The specific urgency trigger for that brand at that account right now
- IBM product tags specific to the play
- Who to call — personas most relevant to their brand
- Direct Sales Navigator link pre-filtered to the company
- A "Full Intel →" link to the deep-dive in phase2

The default setup generates 4 brand pages: Data & AI, Automation, Storage, and
Power & Hybrid Cloud. **You can add additional brand pages** for any brand specialist
or overlay on your team — Security, IBM Z, Sustainability/ESG, Consulting, or anything
else. Define them in the "Custom Brand Pages" section of BOB_INSTRUCTIONS.md and Bob
generates the extra pages automatically every edition.

Phase 3 is built from the same research and ACCOUNTS.md data used for phase1 and phase2.

**Default file output per edition:**
```
newsletters/YYYY-MM-DD/
├── phase1.html              ← Weekly Pulse
├── phase2.html              ← Intel Brief
├── phase3.html              ← Brand Index landing page
├── phase3-data-ai.html      ← Data & AI brand page
├── phase3-automation.html   ← Automation brand page
├── phase3-storage.html      ← Storage brand page
├── phase3-power-cloud.html  ← Power & Hybrid Cloud brand page
└── phase3-[custom].html     ← Any additional brand pages you define
```

---

*SE Horizon · IBM SE Team · Built with IBM Bob + Tavily*
