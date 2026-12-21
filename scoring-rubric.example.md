# Scoring rubric (template)

The agent scores every job 0–100 from the **live job page** and quotes the line behind
every deduction. If the page can't be read, the job is capped and marked "not verified".
The categories and weights below are a template; my own weights came from analysing which
past applications led to interviews.

**Step 0: history.** If the same company already turned down the same or a similar role in the
last 9 months, the job is not added.

**Step 1: hard exclusions.** These are not scored, and are logged with the quoted reason:
requirements you can't meet that are stated as a MUST, the wrong location without a hybrid or
remote option, a salary below your floor, and companies with a conflict of interest.
A requirement with "or equivalent", or listed under "nice to have", is never an exclusion.

**Step 2: fit points (max 100)**

| | Category | Points |
|---|---|---|
| A | Role family: how close the role is to what you do best | 0–30 |
| B | Domain: industries where your background counts | 0–20 |
| C | Requirement match: starts at 25; deduct only for quoted MUST lines (skills, years gap, certifications) | 0–25 |
| D | Work style: the mix you want (for example internal vs client-facing) | 0–10 |
| E | Company type: stage and size, direct employer vs agency hiding the client | 0–10 |
| F | Logistics: location and hybrid days stated; temporary contracts penalised | 0–5 |
| G | Bonus: the role asks for something you are unusually strong in | +5 |

Each job's breakdown is saved with it, e.g. `[A30 B20 C21 D10 E10 F3 G5=99]`.

**Priority (0–10)** decides what to act on first among jobs with equal scores:
a named contact at the company, a named recruiter, applying through the company's own site,
how recently the job was posted, and how many people have applied so far.

## Second track: forward-deployed and AI-builder roles

Forward Deployed Engineer (FDE) roles and their neighbours (deployment strategist, AI solutions
engineer, AI enablement / productivity / implementation) are scored on their own rubric. These
roles mix building, customer work and engineering in different amounts, and a program-manager
rubric scores them wrongly: it either rewards "AI" in the title or rejects every role that
mentions code. The scanners tag each job `track: "ai"` or `track: "pm"`, and the agent uses the
matching rubric.

**Hard exclusions (ai track):** model training, ML research or computer vision as the core of
the job; a MUST for years of professional software development above your bar; pre-sales
roles carrying a quota; and anything in the general Step 1 list.

| | Category | Points |
|---|---|---|
| A | Build share: how much of the week is designing and shipping working AI systems (agents, integrations, automations) vs. advising, demoing or managing | 0–30 |
| B | Engineering bar: starts at 25; deduct for quoted MUST lines (years of professional development, a named language as a MUST, CS degree with no "or equivalent") | 0–25 |
| C | Who the "customer" is: internal business teams, the company's own clients, or a consultancy's clients, and how many days a week are on customer sites | 0–15 |
| D | Domain: where your systems, operations or product background counts | 0–10 |
| E | Stack overlap: LLM APIs, agents, MCP, low-code platforms, cloud, the tools you already ship with | 0–10 |
| F | Company type and logistics: stage, size, hybrid days, travel | 0–10 |
| G | Bonus: the ad asks for exactly the proof you can show (a live product, agents in production, AI-native delivery) | +5 |

Each job's breakdown is saved with its track, e.g. `ai [A30 B17 C15 D6 E10 F8 G5=91]`.

**Calibrate it again once outcomes arrive.** The first rubric for a new track is a guess. After
15–20 applications, compare scores with screens and interviews, as was done for the first track.
