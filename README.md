<p align="center"><img src="assets/hero.svg" alt="Pipeline on Autopilot: Signal-based outbound, DMs, tracking, attribution and the stack that moves leads" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/skills-10-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <img src="https://img.shields.io/badge/version-0.5.3-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <img src="https://img.shields.io/badge/license-MIT-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <a href="https://runable.com"><img src="https://img.shields.io/badge/best_on-Runable-6D28D9?style=for-the-badge&labelColor=1a1a2e"></a></p>

<h3 align="center">Signal-based outbound, DMs, tracking, attribution and the stack that moves leads.</h3>
<p align="center">Skills that make the call, show the number behind it,<br>and never publish, send or spend without a person.</p>

<p align="center"><a href="#-install-in-10-seconds"><b>Install</b></a> &nbsp;·&nbsp; <a href="#the-skills"><b>Skills</b></a> &nbsp;·&nbsp; <a href="#see-what-you-get"><b>Sample output</b></a> &nbsp;·&nbsp; <a href="#run-it-on-runable"><b>Runable</b></a> &nbsp;·&nbsp; <a href="#-all-packs"><b>All packs</b></a></p>

<br>

## ⚡ Install in 10 seconds

```bash
npx skills add chetnaio/pipeline-on-autopilot
```

<table>
<tr><td>🟣 <b>Runable</b></td><td>Say <i>"install the skills from github.com/chetnaio/pipeline-on-autopilot"</i> in any chat. They're saved to your account and used everywhere.</td></tr>
<tr><td>🟠 <b>Claude Code</b></td><td><code>/plugin marketplace add chetnaio/pipeline-on-autopilot</code> then <code>/plugin install pipeline-on-autopilot</code></td></tr>
<tr><td>⚪ <b>Cursor · Codex · Gemini CLI</b></td><td><code>npx skills add chetnaio/pipeline-on-autopilot</code>, or copy a folder from <code>skills/</code></td></tr>
</table>

> [!TIP]
> Start with `brand-context`. It writes `./brand/` once and every other skill reads it, so you never explain your product twice.

<br>

<a id="the-skills"></a>
<img src="assets/h-the-skills.svg" width="100%" alt="The skills">

<p align="center"><a href="skills/marketing-ground-rules/SKILL.md"><img src="assets/cards/marketing-ground-rules.svg" width="49%" alt="marketing-ground-rules: Shared rules: claim gate, data labels, count only what you saw, nothing goes live without a person, dated facts"></a> <a href="skills/brand-context/SKILL.md"><img src="assets/cards/brand-context.svg" width="49%" alt="brand-context: Start here. Writes ./brand/ (product, buyer words, voice, proof, competitors) that every other skill reads"></a></p>
<p align="center"><a href="skills/icp-signal-map/SKILL.md"><img src="assets/cards/icp-signal-map.svg" width="49%" alt="icp-signal-map: ICP as gates plus a ladder of public buying signals, points earned from your closed-won deals"></a> <a href="skills/signal-lead-list/SKILL.md"><img src="assets/cards/signal-lead-list.svg" width="49%" alt="signal-lead-list: Accounts pulled from hiring, ad, funding and job-change signals, verified emails, scored and tiered"></a></p>
<p align="center"><a href="skills/cold-email-sequence/SKILL.md"><img src="assets/cards/cold-email-sequence.svg" width="49%" alt="cold-email-sequence: A 4-touch signal-led sequence and the sending plan: domains, inboxes, ramp, SPF/DKIM/DMARC, stop rules"></a> <a href="skills/dm-outreach-system/SKILL.md"><img src="assets/cards/dm-outreach-system.svg" width="49%" alt="dm-outreach-system: Instagram, LinkedIn or X DMs that book calls: 3-message opener, reply to booked, safe daily limits"></a></p>
<p align="center"><a href="skills/community-demand-mining/SKILL.md"><img src="assets/cards/community-demand-mining.svg" width="49%" alt="community-demand-mining: Reddit and forum threads sorted into demand themes with real quotes, plus replies a person posts"></a> <a href="skills/tracking-plan/SKILL.md"><img src="assets/cards/tracking-plan.svg" width="49%" alt="tracking-plan: One UTM convention, a dozen events from visit to paid, server-side money events, a lint check"></a></p>
<p align="center"><a href="skills/attribution-reconcile/SKILL.md"><img src="assets/cards/attribution-reconcile.svg" width="49%" alt="attribution-reconcile: Ad platforms vs analytics vs billing in one gap table, blended CAC and an honest range per channel"></a> <a href="skills/gtm-stack-audit/SKILL.md"><img src="assets/cards/gtm-stack-audit.svg" width="49%" alt="gtm-stack-audit: Trace a real lead through the stack, time every handoff, find leaks, owners and the top 3 fixes"></a></p>

<details>
<summary><b>🧮 4 scripts do the maths</b>, plain Python with nothing to install</summary>

<br>

| Script | Does |
|---|---|
| `scripts/signal_score.py` | Scores and tiers a lead CSV from dated buying signals, with decay |
| `scripts/inbox_math.py` | Domains, inboxes and warm-up ramp for a cold email volume |
| `scripts/utm_lint.py` | Checks links against your UTM convention and allowed values |
| `scripts/claim_check.py` | Opens every linked source in a draft and checks the quote and numbers are really there |

</details>

<br>

<a id="see-what-you-get"></a>
<img src="assets/h-see-what-you-get.svg" width="100%" alt="See what you get">

```markdown
## Lead list · agencies running Meta ads · 12 Dec 2026

The read: 412 pulled, 188 pass the gates, 31 tier A. Hiring signals produced 22 of the 31.

| Tier | Rule | Accounts | Gets |
|---|---|---|---|
| A | gates + 50 pts | 31 | hand-written first line, DM + email |
| B | gates + 25 pts | 96 | signal-led 4-touch sequence |
| C | gates only | 61 | nurture, wait for a signal |

Sending plan: 1,200 a day = 40 inboxes on 14 domains, 3-week ramp.
Next move: work the 31 tier A by hand today, sequence tier B from Monday.
```

**Say this to your agent:**

| | |
|:-:|---|
| 1 | *Build a lead list of agencies that started running Meta ads this month* |
| 2 | *How many inboxes and domains do I need to send 1,200 cold emails a day?* |
| 3 | *Meta says 140 sales, Google says 95, Stripe says 180. Which channel actually works?* |
| 4 | *Audit our GTM stack: why do demo requests wait 6 hours for a reply?* |

<br>

<a id="run-it-on-runable"></a>
<img src="assets/h-run-it-on-runable.svg" width="100%" alt="Run it on Runable">

<p align="center"><a href="https://runable.com"><img src="assets/runable.svg" width="100%" alt="Best on Runable: every top model, 3,000+ plugins, a real browser, ad launches, creative and schedules"></a></p>

The skills work in any agent. On [Runable](https://runable.com) they go further: it reads your live ad accounts, checks real AI answers in a browser, launches the campaign it planned, makes the creative straight from the test matrix, and re-runs the monitors every week without you asking.

<br>

<img src="assets/h-how-they-think.svg" width="100%" alt="How they think">

| | Rule | In practice |
|:-:|---|---|
| 🎯 | **Decide, don't list** | Every skill ends with one read and one move, not 40 best practices |
| 🏷️ | **Every number is labelled** | `OBSERVED` from your data · `ESTIMATED` from a tool · `MODEL KNOWLEDGE` unverified |
| 📅 | **Facts expire** | Platform facts carry a `checked` date and a `good-for` window, and stale ones get refreshed first |
| ✋ | **A person ships it** | Campaigns built paused, posts as drafts, fixes proposed. Nothing goes live alone |
| 📁 | **Files, not chat** | Output lands in `./campaigns/` and `./brand/` so the next skill builds on it |

<br>

## 🧩 All packs

<table><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/one-person-marketing-team"><b>🧩 one-person-marketing-team</b></a><br><sub>Everything, 33 skills</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/get-cited-by-chatgpt"><b>🤖 get-cited-by-chatgpt</b></a><br><sub>Get named and cited by ChatGPT, Perplexity, Gemini and AI Overviews</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/outrank-anyone"><b>🗺️ outrank-anyone</b></a><br><sub>Keyword plans, briefs, programmatic pages and technical checks that make a decision</sub></td></tr><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/google-ads-autopilot"><b>🔎 google-ads-autopilot</b></a><br><sub>Audit, mine search terms, diagnose CPA and build campaigns that can learn</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/meta-ads-autopilot"><b>📱 meta-ads-autopilot</b></a><br><sub>Facebook and Instagram ads where the creative does the targeting</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/fix-my-landing-page"><b>⚖️ fix-my-landing-page</b></a><br><sub>Positioning, landing pages, A/B maths and posts that earn the click</sub></td></tr><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/pipeline-on-autopilot"><b>🧲 pipeline-on-autopilot</b></a><br><sub>Signal-based outbound, DMs, tracking, attribution and the stack that moves leads</sub><br><sub><b>← you are here</b></sub></td></tr></table>

## 🔄 Updating

This pack is built from [one-person-marketing-team](https://github.com/chetnaio/one-person-marketing-team), so changes land there first. I use these on real work every week. When one gets something wrong, I fix it, bump its `version`, add a changelog line and commit as `skill-name: what changed`. ⭐ Star or watch to get updates.

<br>

<p align="center"><sub>Made by <a href="https://github.com/chetnaio"><b>Chetna Sharma</b></a> · MIT License</sub></p>
