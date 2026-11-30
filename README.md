# LinkedIn Outreach with Claude

**You name the companies. Claude finds the people and sends the invites.**

```mermaid
flowchart LR
    A["🏢 Your target companies"] --> B["🔍 Claude finds the right people"]
    B --> C["✍️ Writes a short note"]
    C --> D{"👀 You approve"}
    D -->|yes| E["📨 Invites sent"]
    D -->|no| C
```

## Get started

```mermaid
flowchart LR
    A["1. Download<br/>Job-Hunt.zip"] --> B["2. Unzip"]
    B --> C["3. Claude app<br/>→ Code tab<br/>→ pick the folder"]
    C --> D["4. Type your<br/>companies"]
```

**[⬇️ Download Job-Hunt.zip](https://github.com/mene4485/linkedin-outreach/releases/latest/download/Job-Hunt.zip)**

Then try:

> Reach out to people at Stripe and Monzo for product roles in London. Dry run first.

## Which version?

| You use | Download | Who clicks Send |
|---|---|---|
| Claude desktop app (paid plan) | [Job-Hunt.zip](https://github.com/mene4485/linkedin-outreach/releases/latest/download/Job-Hunt.zip) | Claude |
| Claude chat only | [linkedin-outreach.skill](https://github.com/mene4485/linkedin-outreach/releases/latest/download/linkedin-outreach.skill), uploaded in Settings → Capabilities → Skills | You |
| Claude Code | `/plugin marketplace add mene4485/linkedin-outreach` | Claude |

## Safe by default

- ✅ Nothing is sent until you say yes
- ⏸️ Stops at 100 invites a day and at any LinkedIn warning
- 🔒 You log in yourself; your data stays on your computer

*It uses your own LinkedIn account, at your own risk. MIT license.*
