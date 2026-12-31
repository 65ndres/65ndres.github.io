---
title: "AI as My Marketing Team and My Security Team"
description: "The plan and every command from the video: an AI marketing audit, a quick front-end fix, and securing a login with Cloudflare's AI skill and Rails."
date: 2026-12-30 12:00:00 -0500
categories: [AI]
tags: [Claude Code, Rails, Cloudflare, Marketing, Security, Tutorial]
permalink: /videos/ai-marketing-and-security/
---

<style>
  .vp { --vp-accent: #8a6d2b; }
  html[data-mode="dark"] .vp, html:not([data-mode="light"]) .vp { --vp-accent: #C6B27D; }
  .vp-lead { font-size: 1.25rem; line-height: 1.6; }
  .vp-cards { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; margin: 1.5rem 0 1rem; }
  .vp-cards.two { grid-template-columns: repeat(2, 1fr); }
  .vp-card { display: block; border: 1px solid var(--main-border-color, rgba(128,128,128,.25)); border-radius: .75rem; padding: 1.25rem 1.25rem 1.1rem; background: var(--card-bg, transparent); color: inherit !important; text-decoration: none !important; border-bottom: 1px solid var(--main-border-color, rgba(128,128,128,.25)) !important; transition: border-color .2s; }
  a.vp-card:hover { border-color: var(--vp-accent) !important; }
  .vp-card strong { display: block; font-family: Lato, sans-serif; font-size: 1.15rem; margin-bottom: .35rem; color: var(--heading-color, inherit); }
  .vp-card span { font-size: 1rem; color: var(--text-color, inherit) !important; opacity: .85; }
  .vp-num { display: inline-flex; align-items: center; justify-content: center; width: 2.1rem; height: 2.1rem; flex: none; border: 1.5px solid var(--vp-accent); border-radius: 999px; color: var(--vp-accent); font-family: Lato, sans-serif; font-weight: 700; font-size: 1.05rem; margin-bottom: .75rem; }
  .vp-steps { list-style: none; padding: 0 !important; margin: 1.25rem 0 1.75rem; }
  .vp-steps li { display: flex; gap: 1rem; align-items: flex-start; margin-bottom: 1.1rem; padding: 0 !important; }
  .vp-steps li::before { content: none !important; }
  .vp-steps .vp-num { margin: .1rem 0 0; }
  .vp-steps strong { display: block; font-family: Lato, sans-serif; font-size: 1.15rem; color: var(--heading-color, inherit); }
  .vp-after { font-size: 1.15rem; font-style: italic; color: var(--vp-accent); margin-top: .5rem; }
  .vp-ba { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin: 1.25rem 0 1.5rem; }
  .vp-tag { font-size: .8rem; font-weight: 700; letter-spacing: .15em; text-transform: uppercase; opacity: .7; margin-bottom: .4rem; }
  .vp-ba code { font-size: 1rem !important; background: none !important; padding: 0 !important; }
  .vp-hit { color: var(--vp-accent); font-weight: 700; }
  @media (max-width: 768px) { .vp-cards, .vp-cards.two, .vp-ba { grid-template-columns: 1fr; } }
</style>

<div class="vp">

<p class="vp-lead">I’m a solo founder. No marketing team, no security person. So I handed both jobs to Claude Code and two skills, on my real app, <a href="https://www.tiny-rest-app.com">Tiny Rest</a>, a baby sleep tracker for iPhone. Here’s the plan from the video and every command, ready to copy.</p>

<h2 id="the-plan">The plan</h2>

<div class="vp-cards">
  <a class="vp-card" href="#part-1-ai-marketing-audit"><div class="vp-num">1</div><strong>Marketing audit</strong><span>AI reviews my website like an agency would: a score and the top fixes.</span></a>
  <a class="vp-card" href="#a-quick-front-end-update-live"><div class="vp-num">2</div><strong>Quick front-end update</strong><span>I fix one thing on the website live, so you see how it’s done.</span></a>
  <a class="vp-card" href="#part-2-secure-the-login"><div class="vp-num">3</div><strong>Secure the login</strong><span>I close a real hole in my backend with Cloudflare’s AI skill.</span></a>
</div>

<p class="vp-after">Then: what the AI got wrong, and what it all cost.</p>

</div>

## Set up the tools

You need Claude Code and two skills. A skill is a playbook that teaches the AI one job.

Install Claude Code (other ways to install are in the [Claude Code docs](https://code.claude.com/docs)):

```bash
curl -fsSL https://claude.ai/install.sh | bash
```
{: .nolineno }

Install the [AI Marketing Suite](https://github.com/zubair-trabzada/ai-marketing-claude). It’s open source, so read the script first if you like:

```bash
curl -fsSL https://raw.githubusercontent.com/zubair-trabzada/ai-marketing-claude/main/install.sh | bash
```
{: .nolineno }

Add [Cloudflare’s official skills](https://github.com/cloudflare/skills). These two go inside Claude Code, one at a time:

```text
/plugin marketplace add cloudflare/skills
```
{: .nolineno }

```text
/plugin install cloudflare@cloudflare
```
{: .nolineno }

Start a new Claude Code session after installing.

## Part 1: AI marketing audit

You built the thing, so you can’t see it the way a stranger does. The audit does that for you.

<div class="vp">
<ol class="vp-steps">
  <li><div class="vp-num">1</div><div><strong>Run one command</strong>Give the marketing suite your website’s address. It sends several agents at once: copy, conversion, SEO, competitors and brand.</div></li>
  <li><div class="vp-num">2</div><div><strong>Read the score</strong>Each area gets a score, plus the top 3 things to fix first.</div></li>
  <li><div class="vp-num">3</div><div><strong>Check one claim yourself</strong>The report sounds sure. Some of it is a guess, like revenue estimates based on traffic it can’t see.</div></li>
</ol>
</div>

Inside Claude Code (use your own site’s address):

```text
/market-audit https://www.tiny-rest-app.com
```
{: .nolineno }

> It takes a while and uses a lot of your Claude usage, so don’t run it ten times in a row. Run it twice and the score can move a few points: use it for direction, not as an exact grade.
{: .prompt-tip }

### A quick front-end update, live

<div class="vp">
<ol class="vp-steps">
  <li><div class="vp-num">1</div><div><strong>Pick one quick win</strong>The smallest fix the audit found.</div></li>
  <li><div class="vp-num">2</div><div><strong>Claude edits the website</strong>The live pages, in your own project files.</div></li>
  <li><div class="vp-num">3</div><div><strong>Read the change first</strong>Nothing saves until you’ve seen the diff.</div></li>
</ol>
</div>

Inside Claude Code (change `public/` to the folder your website lives in):

```text
Apply the top quick win from the audit to the website in public/. Show me the diff before saving.
```
{: .nolineno }

## Part 2: Secure the login

My Rails API had no limit on login attempts, and the 6-digit password-reset codes could be guessed forever. A million combinations sounds like a lot. To a script, it isn’t.

<div class="vp">
<ol class="vp-steps">
  <li><div class="vp-num">1</div><div><strong>Show the hole</strong>Send 15 wrong passwords to your <em>local</em> server. Every one goes through.</div></li>
  <li><div class="vp-num">2</div><div><strong>Ask Cloudflare’s AI skill</strong>Tell it the truth about your setup, including that you don’t want to move your domain to Cloudflare.</div></li>
  <li><div class="vp-num">3</div><div><strong>Fix it in the app</strong>Limits per IP address with Rails’ built-in <code>rate_limit</code>, and 5 guesses per emailed code.</div></li>
  <li><div class="vp-num">4</div><div><strong>Prove it</strong>Run the same attack again. The 401s turn into 429s.</div></li>
</ol>
</div>

### The attack

Run this in your terminal while your app runs locally. Change the path to your own login endpoint.

```bash
for i in $(seq 1 15); do curl -s -o /dev/null -w "%{http_code} " -X POST http://localhost:3000/api/v1/auth/login -d "email=test@example.com&password=wrong-$i"; done; echo
```
{: .nolineno }

> Only run this against your own app on your own computer, with an email that isn’t a real user.
{: .prompt-warning }

<div class="vp">
<div class="vp-ba">
  <div class="vp-card"><div class="vp-tag">Before</div><code>401 401 401 401 401 401</code><br><span>401 means “wrong password, try again,” forever.</span></div>
  <div class="vp-card"><div class="vp-tag">After</div><code>401 401 <span class="vp-hit">429 429 429</span></code><br><span>429 means “too many tries, slow down.”</span></div>
</div>
</div>

### Ask the Cloudflare skill

Inside Claude Code. Describe your own setup:

```text
/cloudflare:cloudflare My Rails API on Heroku has no limit on login or password-reset attempts. My app calls my own domain, but its DNS is at GoDaddy and I don't want to move it to Cloudflare. What should I do, and which of your recommendations need my DNS on Cloudflare?
```
{: .nolineno }

The honest answer: Cloudflare’s rate limiting needs your DNS on Cloudflare, because it works by standing in front of your server. Without that, the fix goes in your app.

### The fix

Same Claude Code session:

```text
Do the "today" part. Find every login and emailed-code endpoint in config/routes.rb. Limit each one per IP address, and make an emailed code stop working after 5 wrong guesses. Explain each change before you make it, then run the tests.
```
{: .nolineno }

### Gotchas I hit

- **Your tests share one IP.** Once you add limits, unrelated tests start getting 429s. Reset the counts before each test.
- **Rails 7.2 counts per controller, not per action.** Two limits in one controller share one counter unless the key includes the action. Rails 8 adds a `name:` option.
- **Where the counts live matters.** In memory is free and fine for one server, but it resets on restart and two servers count separately. Move to Redis when you grow.
- **This doesn’t replace Cloudflare.** Blocked requests still reach your server. And if you later put Cloudflare in front, Rails sees Cloudflare’s address instead of each user’s, so per-IP limits need a setting change.

## How I keep this safe

<div class="vp">
<div class="vp-cards two">
  <div class="vp-card"><strong>A local copy only</strong><span>The demo runs on my laptop with a test account. No real users.</span></div>
  <div class="vp-card"><strong>The real fix is already live</strong><span>I closed this hole in production before publishing the video.</span></div>
  <div class="vp-card"><strong>I review every change</strong><span>Claude explains each change first, then I read the diff.</span></div>
  <div class="vp-card"><strong>Mistakes stay in</strong><span>The video shows where the AI got it wrong, and what it all cost.</span></div>
</div>
</div>

## Everything I used

- [Claude Code](https://code.claude.com/docs)
- [AI Marketing Suite](https://github.com/zubair-trabzada/ai-marketing-claude) (open source)
- [Cloudflare’s official skills for Claude](https://github.com/cloudflare/skills)
- [Rails `rate_limit`](https://api.rubyonrails.org/classes/ActionController/RateLimiting/ClassMethods.html)
- [Tiny Rest](https://www.tiny-rest-app.com)
