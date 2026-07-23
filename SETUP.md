# SE Horizon — Setup Guide

> Complete these four steps once. After this, Bob handles everything automatically.
> None of these steps require any technical background.

---

## Before You Start

You will need:
- A GitHub account — free at github.com
- IBM Bob open in your browser
- 30 minutes

---

## Step 1 — Create Your GitHub Repo

This is where your newsletter will live. GitHub publishes it as a website automatically.

1. Go to **github.com** and sign in
2. Click the **+** button in the top right corner of the page
3. Click **New repository**
4. Under Repository name type: `se-horizon-[your-territory]`
   For example: `se-horizon-northeast` or `se-horizon-texas`
5. Under Visibility select **Private**
6. Do NOT check any of the initialization boxes
7. Click **Create repository**

You now have an empty repo. Leave this tab open — you will need the URL in a moment.

---

## Step 2 — Get This Template Into Your Repo

In IBM Bob, paste this prompt exactly:

```
Clone the SE Horizon template repo, rename it for my territory,
point it at my new GitHub repo, and push it.
My new repo URL is: https://github.com/[YOUR-USERNAME]/se-horizon-[your-territory]
```

Bob will handle the git commands automatically. It will tell you when it is done.

---

## Step 3 — Enable GitHub Pages

This turns your repo into a live website that updates every time Bob pushes.

1. Go to your repo on GitHub
2. Click **Settings** in the top navigation bar of the repo
   (not your account settings — the repo settings tab)
3. In the left sidebar scroll down and click **Pages**
4. Under the heading **Source** click the dropdown that says **Deploy from a branch**
5. Select **GitHub Actions** from the dropdown
6. Click **Save**

That is it. Your site will be live at:
```
https://[your-username].github.io/se-horizon-[your-territory]/
```

It may take a minute or two for the first deployment. After that every push
from Bob deploys in about 30 seconds automatically.

---

## Step 4 — Connect Tavily to IBM Bob

Tavily is the live web search tool that gives Bob real-time information about
your accounts. Without it Bob is working from training data that can be months old.
With it Bob reads the news right now before writing anything.

**Get your free Tavily API key:**

1. Go to **tavily.com** in your browser
2. Click **Get Started** or **Sign Up** in the top right corner
3. Enter your email address and create a password
4. Check your email and click the confirmation link
5. Once logged in click **Dashboard** in the top navigation
6. Click **API Keys** in the left sidebar
7. Click **Generate New Key**
8. Copy the key — it starts with `tvly-`

**Add Tavily to IBM Bob:**

In IBM Bob paste this prompt — replace the key with your actual key:

```
Add Tavily as an MCP server using my API key: tvly-[YOUR KEY HERE]
```

Bob will update its configuration automatically. It will confirm when done.

**Test that it is working:**

In IBM Bob paste this prompt:

```
Use Tavily to search for IBM news from the last 7 days and give me 3 bullets.
```

If Bob returns current news results, Tavily is connected and working.
If it says it cannot search the web, the API key may have been entered incorrectly —
go back to tavily.com, copy the key again, and repeat the Add Tavily step above.

---

## You Are Ready

All four steps are done. Now go to IBM Bob and say:

```
Set up my SE Horizon newsletter.
```

Bob will read README.md and walk you through adding your accounts, logos,
and LinkedIn IDs interactively. The whole setup conversation takes about 20 minutes.

---

## Optional — Restrict the Site to IBM Emails Only

By default your GitHub Pages site is accessible to anyone with the URL.
If you want to add a login wall so only IBM email addresses can access it,
Cloudflare Access provides this for free for up to 50 users.

1. Go to **one.dash.cloudflare.com** and create a free Zero Trust account
2. Go to **Settings** then **Authentication** then **Add login method**
3. Select **One-time PIN** — this emails a code to anyone who tries to access the site
4. Go to **Access** then **Applications** then **Add an Application**
5. Select **Self-hosted**
6. Under Application domain enter your GitHub Pages URL:
   `[your-username].github.io/se-horizon-[your-territory]`
7. Click Next
8. Under Policy click **Add a rule**
9. Set Action to **Allow**
10. Set Include to **Emails ending in** and type `@ibm.com`
11. Save

From now on anyone opening your site URL sees a Cloudflare login screen.
They enter their IBM email address, receive a one-time code, and are in.
The session lasts 24 hours before they need to authenticate again.

---

*SE Horizon · IBM SE Team · Built with IBM Bob + Tavily*
