# LinkedIn Outreach for your job search

Tell Claude which companies you'd love to work at. It finds the right people there on LinkedIn, writes a short, honest connection note in your voice, and sends the invitations from your account. It never sends anything until you've approved the plan.

> "Contact people at Monzo, Revolut and Wise for product manager roles in London. Dry run first."

## What it does

1. **Reads your LinkedIn profile** so it knows your background (schools, past jobs, whether you've founded something) and never invents anything about you.
2. **Writes your note**, or keeps yours word for word. It fits LinkedIn's limit: 200 characters on a free account, 300 on Premium.
3. **Sizes each company and picks the right people.** That means 15–20 people at mid-sized and large companies, 5–8 at small ones, and the founders at tiny ones. People in the role you want, in your city, come first, then the likely hiring manager, founders and recruiters. For recruitment agencies, it contacts only the person who posted the job.
4. **Shows you the plan**, with every person and every note, and waits for your "go".
5. **Sends the invitations one by one,** at a safe pace, and stops at the first LinkedIn warning. It keeps a list so nobody gets contacted twice, and writes a recap you can come back to.

## Set it up (about 5 minutes, no technical skills needed)

### Option A: the Claude desktop app (recommended: Claude does the clicking)

You need the [Claude desktop app](https://claude.ai/download) (Mac or Windows) and a paid Claude plan that includes Claude Code.

1. Download **Job-Hunt.zip** from the [latest release](https://github.com/mene4485/linkedin-outreach/releases/latest) and unzip it anywhere, for example in Documents.
2. Open the Claude desktop app and click the **Code** tab.
3. Choose the **Job Hunt** folder you just unzipped.
4. Type what you want, for example: *"Help me reach out to people at Stripe and Monzo for product roles in London. Dry run first."*
5. When Claude opens LinkedIn in its browser panel, log in as usual. Claude never sees or types your password.

Next time, open the same folder and say *"continue my outreach"* or give it new companies.

### Option B: regular Claude chat (Claude prepares everything, you click Send)

Regular Claude chat can't control a browser, so Claude gives you a ready-made pack instead: search links for each company, who to pick, the exact note to paste, and a checklist. It takes about 10 minutes per company.

1. Download **linkedin-outreach.skill** from the [latest release](https://github.com/mene4485/linkedin-outreach/releases/latest).
2. In Claude, go to **Settings → Capabilities → Skills** and upload it.
3. Ask: *"Prepare my LinkedIn outreach for Stripe and Monzo, product roles in London."*

### Option C: Claude Code users

```
/plugin marketplace add mene4485/linkedin-outreach
/plugin install linkedin-outreach@linkedin-outreach
```

It works with the desktop app's built-in browser, or with the Claude in Chrome extension.

## Good to know

- **You're in control.** Say "dry run" to see the full plan without sending anything. Nothing goes out without your yes.
- **Pace yourself.** The skill stops at about 100 invitations a day and 200 a week. LinkedIn restricts accounts that send too many, so after a big batch, wait about a week.
- **Free accounts** only get a few personalized notes per month. Premium removes that limit.
- **Your data stays on your computer.** Your profile summary, plans and the list of people contacted are saved in an `outreach` folder inside your project folder.
- **Use it responsibly.** It acts on your own LinkedIn account, at your request. LinkedIn's terms discourage automated activity, so use it at your own risk, keep the volume reasonable, and write notes you'd be happy to send by hand.

## License

MIT
