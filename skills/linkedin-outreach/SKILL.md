---
name: linkedin-outreach
description: Runs LinkedIn networking for a job search on the user's own account. Takes the companies they want to join (typed, a file, or a tracker screenshot) and an optional connection note, or proposes one (200 characters free, 300 Premium). Sizes each company, picks the right people (target role in their city, hiring managers, founders, recruiters, agency job posters), personalizes only on real common ground, and sends invitations after one plan approval, logging everyone so nobody is contacted twice. Without a browser, it builds a manual pack (search links, notes, checklist). Use whenever the user wants to reach out to, connect with or message people at target companies on LinkedIn, wants coffee chats or referrals, says "do the outreach for these companies" or "contact people at X", or asks for a LinkedIn note for a job search, even without saying "skill".
compatibility: Works best with a browser the agent can drive (the Claude desktop app's built-in browser, or the Claude in Chrome extension) and the user logged in to LinkedIn in it. Without a browser, it falls back to a manual pack the user follows themselves. No code or packages needed.
---

# LinkedIn outreach for a job search

You act as the user's hands on LinkedIn: research each target company, choose who to contact, write a short note that sounds like the user wrote it, and send connection invitations from their account. The user's goal is conversations (10–15 minute chats, referrals, a warm path to a hiring manager), so quality and believability matter more than volume, and the account must never get restricted.

Many people using this skill are not technical. They installed it because a friend sent it to them, and they want job-search help, not a tour of the machinery.

Everything is saved in an `outreach/` folder in the current project folder, so the skill picks up where it left off next time:

```
outreach/
  profile.md     # who the user is, target role and city, note, account type
  contacted.csv  # one row per person ever contacted (opens in Excel or Numbers)
  recap.md       # human-readable summary, one section per batch
  plan-<date>.md # the plan shown for approval (and the full output of a dry run)
  manual-pack-<date>.md # only in no-browser mode
```

Read `references/linkedin-playbook.md` before touching the browser: it has the exact URLs, the JavaScript snippets that work, and the gotchas that cost time. Read `references/message-guide.md` before writing or proposing any note.

## How to talk to the user

Write to the user like a helpful friend who knows LinkedIn, not like a developer:

- Use plain words. Don't mention JavaScript, selectors, company ids, geo ids, CSV columns, tool names or batches. Say "I'm looking for people at Monzo in London", not "running people search with currentCompany filter".
- Keep progress updates short and occasional: one line per company is plenty ("Monzo: found 18 people, moving on to Revolut").
- When something needs the user (logging in, a security check, a choice), say exactly what to do and where to click, in one or two sentences, then wait.
- Explain the safety rules once, briefly, the first time they come up: "I'll show you everything before sending, and I'll stop if LinkedIn shows any warning."
- Refer to files by what they are ("your plan", "the list of people contacted") and give the path only when the user might open it.

## Ground rules

These exist because breaking them costs the user something real: their account, their reputation with a company, or their trust in you.

- **Only the user logs in.** If LinkedIn shows a login, two-step code, CAPTCHA or "verify it's you" page, ask the user to handle it in the browser and tell you when it's done. Never type a password or code.
- **One approval, then send.** Sending an invitation is sending a message on the user's behalf. Show the plan (step 5) and send nothing until the user says go. The approval covers exactly the people and notes in that plan; anyone you add later needs a new yes.
- **Stop at the first warning.** After every send, check the page for limit or restriction wording (see the playbook). If it appears, stop immediately, save where you stopped, and tell the user. Never try to work around a limit.
- **Pace.** Default ceiling is 100 invitations per day and about 200 per rolling 7 days, counted from `contacted.csv`. If a run would cross it, send up to the ceiling, then stop and say how many are left and when it's safe to resume. The user can raise the ceiling explicitly, but warn them that LinkedIn restricts accounts that send too many.
- **Never contact anyone twice.** Skip anyone already in `contacted.csv`, already "Pending", or already connected (people already connected get a message instead, only if they are in the approved plan).
- **Dry run means dry run.** If the user says "dry run", "just plan", "don't send", or "preview", do steps 1–5 and stop. Do not click Connect, Send, or Message.
- **Don't change the user's profile, settings, or connections.** No withdrawing invites, no removing connections, no follows, no likes.

## Workflow

### 1. Get set up (guided on the first run)

**Find a browser.** Check which browser tools you have: the built-in browser (`mcp__Claude_Browser__*`) or Claude in Chrome (`mcp__claude-in-chrome__*`). Load deferred tools with one ToolSearch call. If neither is available, tell the user in one sentence that you can't open LinkedIn from here, so you'll prepare everything for them to click through themselves, and switch to **No-browser mode** (end of this file). If they'd rather have it done for them, tell them it works in the Claude desktop app's Code tab, which has a built-in browser.

**Open the browser where the user can see it.** The user should be able to watch every step live: it builds trust, lets them stop you at any moment, and lets them handle logins. So before any LinkedIn work, put the browser on their screen:

- Built-in browser: open LinkedIn with `preview_start` and `url` set to `https://www.linkedin.com/feed/`. That opens the browser panel beside the chat. Then call `tabs_context`. If it says the panel is hidden, ask the user to show it ("Click the browser icon at the top right so you can watch along") and wait until it's visible. Work in that one visible tab: don't open background tabs, and if you ever must, bring your tab to the front with `tabs_select`.
- Claude in Chrome: open LinkedIn in a new tab of their Chrome, and ask them to keep that Chrome window visible next to Claude.

Then tell the user, in one line, that they can follow along live and stop you anytime. For example: "LinkedIn is open in the browser panel on the right. You can watch everything I do, and tell me to stop at any time."

**Log in.** If LinkedIn isn't logged in, say something like: "Please log in to LinkedIn in the browser panel as you normally would, then tell me when you're done." Wait, then continue.

**Build or load the profile.** If `outreach/profile.md` exists, read it and briefly confirm it is still right ("Still looking for product roles in London, with the same note?"). If it doesn't, build it:

1. Go to `https://www.linkedin.com/in/me/` and read the user's own profile: name, headline, location, education (schools, degrees, whether finished), experience (did they found a company? which employers?), languages. This is the raw material for common ground and for an honest note, so record schools, degrees and past employers precisely.
2. Work out the account type: open any invite dialog with "Add a note" (step 6 mechanics, without sending) and read the note limit (`/300` means Premium, `/200` means free). If you can't tell, ask. Free accounts also get only a handful of personalized notes per month; tell the user, and if LinkedIn blocks further notes, stop and ask whether to send invites without a note.
3. Ask the user only for what you couldn't read, in one message: the kind of role they want (e.g. product manager, forward deployed engineer), the city or region, and any companies to leave out.
4. Write `outreach/profile.md` using the template at the end of this file. Create `contacted.csv` with the header `date,company,name,profile_url,headline,location,degree,kind,note_variant,status` if missing.

### 2. Collect the company list and the message

- Accept companies in any form: a typed list, a pasted table, a spreadsheet or document, a screenshot of a tracker (read it carefully, including statuses), or "the rest of my list". Apply exclusions the user gives ("skip Google and Meta") and drop companies already done in `recap.md` unless asked to redo them.
- If the user gave a base note, keep it nearly word for word. Only fill in the name, role phrase and company, and check its length against the account limit with long names. If it can go over, propose the smallest cut and show it. If the note claims something the profile contradicts (a degree not finished yet, a different school), point it out gently and offer an accurate version, but let the user decide.
- If there is no note, propose one with `references/message-guide.md`: one version that fits 200 characters and one that fits 300, using the user's two strongest true credentials. Let the user pick or edit. Save the final note in `profile.md`.

### 3. Size and classify every company

For each company, open its LinkedIn company page, then its `/about/` page, and record: the exact company page (names collide; check website and industry match), the numeric company id (needed for filtered searches), the "Company size" band, the number of associated members, HQ, and the industry.

Classify, because size decides how many people to contact:

| Class | Signal | People to contact |
|---|---|---|
| Mid-sized | 51–500 employees | 15–20 |
| Large | 501+ employees | 15–20, concentrated in the target city and the target team |
| Small | 11–50 employees | 5–8 |
| Tiny | 2–10 employees | the founders and anyone building the product (often 2–4) |
| Recruitment agency | industry "Staffing and Recruiting", or the job ad hides the employer | only the person who posted each relevant job |

LinkedIn's size band is self-declared and often stale for fast-growing startups. If the associated-members count clearly points to a bigger class (say an "11–50" company with 180 members), classify by the members count and say so in the plan.

Order the run as: mid-sized first, then large, then small and tiny, then agencies, unless the user sets another order. Mid-sized companies are where an outside candidate has the best odds: big enough to be hiring, small enough that a note reaches someone who matters.

### 4. Pick the people

Use the filtered people search (company plus target location, then wider) described in the playbook. Rank candidates in this order, and fill the quota from the top:

1. People in the target role in the target city.
2. Leads and managers of that team: the likely hiring manager.
3. People in the target role elsewhere.
4. Adjacent roles in the target city (for an engineering role: solutions and deployment engineers, engineers on the relevant product; for a business role: the teams it works with).
5. Founders, CEO and CTO (always worth including at companies under ~500 people).
6. One or two talent or recruiting people, ideally the ones hiring for the target role.

Skip anyone already in `contacted.csv`, already pending, or clearly irrelevant to the target role (interns, unrelated departments), and avoid stacking ten people from one sub-team. For each person, capture: name, profile link (vanity slug), headline, location, connection degree, and anything that could be real common ground (same school, both ex-founders, same former employer).

For agencies: search the agency's jobs in the target city with the role keywords, open each relevant job ad, and read "Meet the hiring team" for the poster. Note the role title, salary and any hints about the real employer; those details are useful to the user even if nobody replies.

### 5. Write the plan and get one approval

Write `outreach/plan-<YYYY-MM-DD>.md` with, per company: class and size, the people (name, role, location, degree, note version), and the exact note for anyone whose note differs from the main one. Then show the user a short, readable summary in chat:

- the companies in order, with size and how many people each
- the main note, with its character count, and each personalized version with the reason ("you both studied at Politecnico di Milano")
- the total, and how it fits within the safe daily and weekly pace
- anything odd (two company pages with the same name, an agency whose client looks like a company already on the list)

Ask one question: send all of these? On a yes, go to step 6. On changes, update the plan and confirm again. In a dry run, stop here and tell the user where the plan is.

### 6. Send, one person at a time

For each person, follow the per-person sequence in the playbook: open the invite page, wait, click "Add a note", type the note with real keystrokes (not by setting `.value`, which LinkedIn's form ignores), check that the text starts with `Hi <FirstName>,`, click Send, then check that the dialog closed and that no warning appeared. Group 4–5 people per browser batch call to save round trips (batches over about 25 actions get rejected).

After each company, add its rows to `contacted.csv` with `status` = `sent`, `skipped-pending`, `skipped-connected`, `messaged`, or `failed` (with a reason). Saving as you go means a crash or a warning never loses track of who was contacted. Give the user a one-line update per company.

If a person's dialog asks for an email address to connect, or offers only Follow, skip them and log `failed: email required` or `failed: no connect option`.

### 7. Check and report

- Open three of the profiles you sent to, from different companies, and confirm each shows "Pending".
- Add a batch section to `outreach/recap.md` (format below).
- Tell the user, briefly and in plain words: how many invitations per company, which notes were personalized and why, anything interesting you found (agency roles, salaries, hints about who is hiring), anyone skipped or failed, where they stand against the safe pace and when to continue, and where the recap is.
- Suggest the next useful move: replying to people who accept (and offering to draft those replies), or the remaining companies after a pause.

## No-browser mode

Use this when no browser tool is available (for example in a regular Claude chat), or when the user asks to do the clicking themselves. You can't see LinkedIn, so don't guess at who works where. Instead, give the user everything needed to do it quickly.

1. Ask for what you'd normally read from their profile, in one message: the role they want, the city, their schools and degrees, past employers, whether they've founded something, and whether they have LinkedIn Premium. If they paste their LinkedIn "About" and "Experience" text, use that.
2. Write or adapt the note as in step 2.
3. For each company, use what you know (and web search if available) to estimate the size class, and say it's an estimate. Then build `outreach/manual-pack-<YYYY-MM-DD>.md` (or, if you can't write files, put it in the chat), with for each company:
   - how many people to contact and which kinds, in priority order (from step 4)
   - ready-to-click LinkedIn search links: `https://www.linkedin.com/search/results/people/?keywords=<Company>%20<role words>%20<city>` for the target role, plus one for the team lead, one for founders, and one for recruiters
   - for agencies: a jobs search link `https://www.linkedin.com/jobs/search/?keywords=<role>%20<agency>&location=<city>` and the instruction to contact only the poster shown under "Meet the hiring team"
   - the exact note to paste for each kind of person, with `{first name}` left for them to fill in
4. Add a short checklist at the top:
   - Open the link, pick people from the list, and check their current job is at that company.
   - Click Connect (or More, then Connect), then "Add a note", paste the note, change the first name, and click Send.
   - Skip anyone showing "Pending" or already connected.
   - Stay under about 100 invitations a day and stop if LinkedIn shows any warning.
   - Add each person to `contacted.csv` (or a simple list) so nobody gets two invites.
5. Tell the user the pack is ready, roughly how long it will take (about 10 minutes per company), and that in the Claude desktop app's Code tab you could do the clicking for them.

## Templates

### outreach/profile.md

```markdown
# Outreach profile
- Name: <full name> (first name used in notes: <first>)
- LinkedIn: <profile URL>
- Account: Premium | Free (note limit: 300 | 200 characters)
- Target role: <e.g. Product Manager>
- Target location: <city>, LinkedIn geoUrn <id> (wider fallback: <region>, geoUrn <id>)
- Exclude companies: <list>
- Background for common ground:
  - Schools: <school, degree, years, finished or in progress>
  - Founder: <yes/no, company, outcome>
  - Past employers: <list>
- Note (<N> characters with a long first name and company):
  > Hi {first}, ...
- Note versions in use: <ex-founder, same school, founder, talent, agency poster>
- Pace ceiling: 100/day, 200/7 days
```

### recap.md batch section

```markdown
## Batch <YYYY-MM-DD>: <companies, in order>
Note = the one in profile.md unless stated.

### <Company> (<size band>, <class>): <N> invitations
<Name> (<role>, <city>) · <Name> (<role>) — note: "I'm also an ex-founder" · ...
Skipped: <name> (already pending)

Total: <N> invitations, <M> messages. Warnings: none | <what and when>. Checked Pending: <names>.
```
