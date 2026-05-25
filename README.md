# NexusCRM — Live Deploy

AI-native CRM demo. `index.html` is the marketing site; `app.html` is the full app.
Both call `/api/chat` (a serverless function) which proxies to the Anthropic API.
If the API is unreachable, the pages fall back to built-in simulated AI — no errors.

## File structure (IMPORTANT)

These files must be at the ROOT of your GitHub repo — NOT inside a wrapper folder:

```
index.html      ← homepage (must be at root)
app.html        ← the CRM app
api/chat.js     ← AI backend (serverless function)
vercel.json
package.json
.gitignore
```

If your repo looks like `nexcrm-deploy/index.html`, that extra folder is what
causes a 404. Move the files up so index.html sits at the top level.

## Deploy steps

### 1. GitHub
- Create a repo at github.com/new (name it `nexcrm`, no README)
- Click "uploading an existing file"
- Drag in the CONTENTS of this folder (index.html, app.html, the api folder, etc.)
  — NOT the folder itself
- Commit

### 2. Vercel
- vercel.com → sign in with GitHub
- Add New → Project → import `nexcrm` → keep defaults

### 3. API key
- Settings → Environment Variables
- Name: `ANTHROPIC_API_KEY`   Value: your sk-ant-... key (from console.anthropic.com)

### 4. Deploy
- Click Deploy → live in ~30s at https://nexcrm.vercel.app

## Fixing a 404

A 404 on the homepage means index.html is not at the repo root. Check your repo
on GitHub — you should see index.html in the file list immediately, not inside
another folder. If it's nested, delete the repo files and re-upload the CONTENTS
(not the wrapping folder).

## Updating
Push to GitHub → auto-redeploys on Vercel.

## Making the signup form actually receive submissions

The signup page (signup.html) currently shows a success message but doesn't
send the data anywhere yet. To actually collect signups (free, no code):

1. Go to https://formspree.io and create a free form — you'll get a form ID.
2. In signup.html, find the submitForm() function (the comment marks the spot).
3. Replace the demo success block with a fetch to your Formspree endpoint:

   await fetch('https://formspree.io/f/YOUR_FORM_ID', {
     method:'POST',
     headers:{'Content-Type':'application/json'},
     body: JSON.stringify({ name, email, company, team, plan })
   });

Submissions then arrive in your email automatically. Formspree's free tier
handles 50 submissions/month.

## Signup & Login pages

- `index.html` nav now has **Log in** and **Start free trial** buttons.
- The pricing "Get started" buttons go to `signup.html` with the chosen plan.
- `signup.html` — captures name, email, company, team size, plan.
- `login.html` — the login experience (form, validation, Google SSO button).

### Making signup actually collect leads (free, 5 min)
1. Sign up at https://formspree.io → New Form → copy your form ID.
2. Open `signup.html`, find `const FORMSPREE_ID = "";` near the bottom.
3. Paste your ID between the quotes. Done — submissions now hit your inbox.

### About login
The login page is the full UI/flow, but real accounts with saved per-user data
require a database + auth backend (e.g. Supabase) — that's the product build,
not a static-file feature. The page is built and ready to connect when you take
that step. Right now it validates input and opens the app (demo behavior).
