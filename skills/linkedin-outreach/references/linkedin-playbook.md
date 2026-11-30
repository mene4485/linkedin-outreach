# LinkedIn playbook

The mechanics that worked across 150+ real invitations with no warnings, and the traps found along the way. LinkedIn changes its markup now and then. If a snippet stops matching, take a screenshot, look at what changed, and adapt the selector. Don't fall back to clicking blindly.

## Contents
1. Browser setup
2. URLs
3. Company research
4. People search
5. Agencies and job posters
6. Per-person send sequence
7. Gotchas

## 1. Browser setup

- Use whichever browser tool is available. Prefer the built-in pane (`mcp__Claude_Browser__*`) and fall back to Claude in Chrome (`mcp__claude-in-chrome__*`). Both have `navigate`, a JavaScript tool, `computer` (screenshot, type) and `browser_batch`. Load deferred tools in one ToolSearch call.
- **Keep the browser visible to the user.** In the built-in pane, start with `preview_start` and `url` = `https://www.linkedin.com/feed/`, which opens the panel beside the chat. Check `tabs_context`: if the pane is hidden, ask the user to show it before going on. Do everything in that one fronted tab, so the user sees each page as you open it. With Claude in Chrome, ask the user to keep the Chrome window visible.
- If LinkedIn shows a login or checkpoint page, ask the user to sign in themselves in that browser, then continue.
- **A hidden pane also breaks reading.** A hidden pane runs as a background page, and LinkedIn lazy-renders, so job pages and long lists come back empty. That's one more reason to keep it visible. If text still comes back empty or very short, take a screenshot (that forces a render), then scroll with JS and read again.
- In JavaScript, use `await new Promise(r=>setTimeout(r,ms))` for waits. The last expression is returned, so end with `JSON.stringify({...})` to get compact output.

## 2. URLs

| Purpose | URL |
|---|---|
| Own profile | `https://www.linkedin.com/in/me/` |
| Company about page | `https://www.linkedin.com/company/<slug>/about/` |
| Company search (when the slug is ambiguous) | `https://www.linkedin.com/search/results/companies/?keywords=<name>` |
| People at a company in a location | `https://www.linkedin.com/search/results/people/?currentCompany=%5B%22<companyId>%22%5D&geoUrn=%5B%22<geoId>%22%5D` |
| Same, with keywords | add `&keywords=forward%20deployed` (or `engineer`, `talent`, `founder`) |
| Next page of results | add `&page=2` |
| Company jobs in a location | `https://www.linkedin.com/jobs/search/?f_C=<companyId>&geoId=<geoId>&keywords=<role>` |
| A job posting | `https://www.linkedin.com/jobs/view/<jobId>/` |
| Invite dialog for one person | `https://www.linkedin.com/preload/custom-invite/?vanityName=<slug>` |

**Known geo ids:** London 90009496 and United Kingdom 101165590. For any other place, open a people search, set the Locations filter in the UI, then read the `geoUrn` value from the resulting URL. Save it in `profile.md`.

Always pass a geo id on job searches. Without it, LinkedIn defaults to the United States.

## 3. Company research

Find the numeric company id on the company page (the `/about/` page works):

```js
await new Promise(r=>setTimeout(r,2500));
const h=document.documentElement.innerHTML;
JSON.stringify([...new Set((h.match(/f_C=(\d+)|fsd_company:(\d+)|currentCompany=%5B%22(\d+)|company\/(\d{5,})/g)||[]))].slice(0,6))
```

**Verify the id.** The HTML can also contain ids for other companies (for example, the "similar pages" block). Open a people search with the id and check that the people really work at the target company. One real case: the first id matched on fonio.ai's page belonged to Legora.

Read size, industry and HQ:

```js
await new Promise(r=>setTimeout(r,3000));
const t=document.body.innerText;
const g=k=>{const i=t.indexOf(k);return i>=0?t.slice(i,i+120).replace(/\s+/g,' '):null};
JSON.stringify({url:location.href,size:g('Company size'),industry:g('Industry'),hq:g('Headquarters'),members:(t.match(/[\d,]+ associated members?/)||[''])[0]})
```

Company names collide: Nevis and Invisible both first resolved to the wrong page. If the website or industry doesn't match what the user means, use company search and pick the right one.

## 4. People search

Extract the result cards after the page settles:

```js
await new Promise(r=>setTimeout(r,3000));
for(let i=0;i<5;i++){window.scrollBy(0,2000);await new Promise(r=>setTimeout(r,700));}
const seen={},rows=[];
document.querySelectorAll('a[href*="/in/"]').forEach(a=>{
  const h=a.href.split('?')[0]; if(seen[h])return;
  const card=a.closest('li')||a.parentElement.parentElement;
  const t=card.innerText.replace(/\n+/g,' | ').slice(0,160);
  if(t.length>10){seen[h]=1;rows.push(h.replace('https://www.linkedin.com/in/','').replace(/\/$/,'')+' :: '+t);}
});
(document.querySelector('main').innerText.match(/[\d,]+ results?/)||[''])[0]+'\n'+rows.join('\n')
```

Each row gives the slug (for the invite URL), the name, the degree (`1st`/`2nd`/`3rd`), the headline and the location. Cards that show "Pending" are already invited, so skip them. "LinkedIn Member" cards are out of network and have no usable slug, so skip them too.

Search order: the company plus the target city with role keywords, then the company plus the city without keywords, then the company plus the wider region or no location (to find role leads, founders and talent). Look at two or three pages before concluding someone isn't there.

To get common ground for a promising person, open their profile and read the experience and education sections:

```js
for(let i=0;i<6;i++){window.scrollBy(0,1500);await new Promise(r=>setTimeout(r,500));}
const t=document.querySelector('main').innerText;
t.slice(0,700)+' ||| '+(t.match(/(Experience|Education)[\s\S]{0,1500}/)||[''])[0]
```

Only do this for people where it could change the note (possible same school, a founder past, an unclear role). It costs time, and the template works fine without it.

## 5. Agencies and job posters

1. Run a jobs search with the agency's `f_C` id, the target `geoId` and the role keywords. Collect the job ids:

```js
await new Promise(r=>setTimeout(r,3000));
JSON.stringify([...new Set([...document.querySelectorAll('a[href*="/jobs/view/"], [data-job-id], [data-occludable-job-id]')].map(a=>(a.getAttribute('data-job-id')||a.getAttribute('data-occludable-job-id')||a.href?.match(/view\/(?:[^/]*-)?(\d+)/)?.[1])+' | '+(a.closest('li')||a).innerText.replace(/\s+/g,' ').slice(0,120)))].slice(0,10))
```

2. Open each relevant `jobs/view/<id>/`. Take a screenshot first if the pane is hidden. Then scroll and read the hiring team and the description:

```js
await new Promise(r=>setTimeout(r,2500));
for(let y=400;y<=2400;y+=400){window.scrollTo(0,y);await new Promise(r=>setTimeout(r,1000));}
const t=document.body.innerText; const i=t.search(/Meet the hiring team/i);
JSON.stringify({team:i>=0?t.slice(i,i+200).replace(/\s+/g,' '):null,
  people:[...new Set([...document.querySelectorAll('a[href*="/in/"]')].map(a=>a.href.split('?')[0]))].slice(0,3),
  about:(t.match(/About the job[\s\S]{0,900}/)||[''])[0].replace(/\s+/g,' ')})
```

If the job description scrolls inside its own container, scroll the elements whose `scrollHeight > clientHeight` as well as the window.

3. Contact only the poster, one note per role. Record the salary, location and client hints for the user. Two agencies can be advertising the same anonymous startup, so say so when it looks that way.

## 6. Per-person send sequence

This is a four-step loop. It fits 4–5 people per `browser_batch` call (each person is about 5 actions; keep a batch under 25).

**a. Open the invite dialog**

`navigate` → `https://www.linkedin.com/preload/custom-invite/?vanityName=<slug>`. Then `computer` `wait` 3–4 seconds.

**b. Prep: click "Add a note" and focus the textarea**

```js
await new Promise(r=>setTimeout(r,800));
const d=document.querySelector('[role=dialog]');
const b=d&&[...d.querySelectorAll('button')].find(b=>/Add a note/i.test(b.innerText));
if(b){b.click();await new Promise(r=>setTimeout(r,1500));}
const ta=document.querySelector('[role=dialog] textarea'); if(ta) ta.focus();
JSON.stringify({dialog:d?d.innerText.slice(0,90):null,ta:!!ta,max:ta?ta.maxLength:null})
```

`max` tells you the account's note limit: 300 for Premium, 200 for free. If `dialog` mentions an email address, or there is no dialog, skip the person and log why.

**c. Type the note**

Use `computer` `type` with the full note text. Real keystrokes update LinkedIn's form state. Setting `textarea.value` from JS does not, so the Send button stays disabled or sends an empty note.

**d. Verify, send, check for warnings**

Replace `Louis` with the person's first name:

```js
const ta=document.querySelector('[role=dialog] textarea');
const ok=ta&&ta.value.startsWith('Hi Louis,');
let sent=false;
if(ok){const b=[...document.querySelectorAll('[role=dialog] button')].find(b=>/Send invitation/i.test(b.getAttribute('aria-label')||'')||/^Send$/i.test(b.innerText.trim()));
  if(b&&!b.disabled){b.click();sent=true}}
await new Promise(r=>setTimeout(r,2500));
JSON.stringify({ok,sent,len:ta&&ta.value.length,open:!!document.querySelector('[role=dialog] textarea'),
  warn:/invitation limit|weekly limit|reached the limit|restricted|unusual activity/i.test(document.body.innerText)})
```

How to read the result:
- `ok:true, sent:true, open:false, warn:false`: success. Log it as sent.
- `ok:false`: the typed text didn't land, or the wrong person's dialog is open. Don't send. Retry once, then log it as failed.
- `open:true` after sending: something blocked the send. Take a screenshot and read it.
- `warn:true`: **stop the whole run.** Log what happened and tell the user. No more sends today.

The batch tool stops at the first error. If a batch dies midway, check which people were actually sent (using the last result) before re-running, so nobody gets a second invite.

**1st-degree connections:** the invite dialog won't open, because you're already connected. If the plan says to message them, open their profile, click Message, type the note, and send it. Otherwise log them as `skipped-connected`.

## 7. Gotchas

- **Browser batches over about 25 actions are rejected.** Split them.
- **Empty pages in the hidden pane:** take a screenshot, then scroll, then read again (see section 1).
- **Job search defaults to the US** when there is no `geoId`.
- **Wrong company page or id:** always verify (see section 3).
- **Spot-checking "Pending":** open the profile. The top card shows "Pending" in place of "Connect".
- **Clipboard:** a synthetic click once made the LinkedIn page write to the clipboard. It was harmless, but mention it if you see it, so the user checks before pasting.
- **Pacing:** about 100 invitations a day for two days went through without warnings, but that's near the top of what LinkedIn tolerates. After a heavy batch, recommend a pause of about a week.
