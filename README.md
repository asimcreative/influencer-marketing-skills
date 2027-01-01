# Influencer Marketing Skills: 17 agent skills for influencer marketing: finding and vetting creators, fake follower checks, outreach, rates, briefs, contracts, #ad disclosure and campaign ROI

**Influencer Marketing Skills is a free, open-source collection of 17 agent skills for influencer marketing: finding and vetting creators, checking for fake followers, outreach emails and DMs, rate negotiation, briefs, contracts, #ad disclosure, tracking and campaign ROI reports. Each skill is a SKILL.md file that tells an agent what to ask first, the order of work, the traps to avoid and what to confirm with you before anything is sent or spent. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/influencer-marketing-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/influencer-marketing-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/influencer-marketing-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills are for education and planning. They are not legal advice. Advertising disclosure, consumer, contract and data protection rules differ by country and change over time, so check the current official guidance and have a qualified lawyer review contracts.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/influencer-marketing-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/influencer-marketing-skills --skill influencer-campaign-planner
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/influencer-marketing-skills
/plugin install influencer-marketing-skills@influencer-marketing-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [audience-quality-audit](skills/audience-quality-audit/SKILL.md) | Checks whether an influencer's followers and engagement are real and match the buyer, using growth history, median engagement rate, comment quality, audience country and age, and the creator's own insights screenshots. |
| [campaign-operations-tracker](skills/campaign-operations-tracker/SKILL.md) | Builds one tracker for an influencer campaign that follows every creator from shortlist to paid, with stages, owners, due dates, contract, shipping and payment status, links, codes and insights, plus a weekly status update. |
| [creator-ambassador-program](skills/creator-ambassador-program/SKILL.md) | Designs a long-term brand ambassador program for creators with selection rules, tiers, a yearly content calendar, fees, commission and perks, communication, quarterly reviews and fair exit terms. |
| [creator-brand-safety-review](skills/creator-brand-safety-review/SKILL.md) | Vets an influencer before a deal by reviewing past posts, comments, collaborations and public news for content, conflicts and behaviour that would put the brand at risk, and records findings fairly with dates, links and a severity level. |
| [creator-content-ad-amplification](skills/creator-content-ad-amplification/SKILL.md) | Plans paid ads that use creator content, from the brand's account or from the creator's handle through the platform's partnership ad tools, after checking usage rights, access, ad labels, budget, test design and creator approval. |
| [creator-draft-review](skills/creator-draft-review/SKILL.md) | Reviews an influencer's draft video, post or caption against the brief and contract, checks disclosure, claims, facts, links and codes, sorts feedback into must-fix and optional, and writes clear, respectful notes that keep the creator's voice. |
| [creator-fee-negotiation](skills/creator-fee-negotiation/SKILL.md) | Helps a brand judge an influencer's quote and negotiate a fair rate by splitting the price into deliverables, usage rights, exclusivity, timing and fees on top, checking cost per 1,000 views against a target, and trading terms instead of only pushing the number down. |
| [creator-outreach-writer](skills/creator-outreach-writer/SKILL.md) | Writes a short, personal first message to an influencer by email or DM, with a real reason for choosing them, a plain offer and one next step, plus a polite follow-up, while respecting consent and anti-spam law. |
| [creator-shortlist-builder](skills/creator-shortlist-builder/SKILL.md) | Finds and ranks influencers who fit a campaign, using platform search, hashtags, competitor and neighbour brand tags, existing customers and creator databases, then scores each on audience fit, content fit, quality, consistency, engagement and brand safety with evidence. |
| [influencer-campaign-planner](skills/influencer-campaign-planner/SKILL.md) | Turns a vague wish to "work with influencers" into a written influencer marketing plan with one business goal, the metric that proves it, the audience, platforms, creator tiers, a bottom-up budget, a timeline and go or no-go checks. |
| [influencer-contract-review](skills/influencer-contract-review/SKILL.md) | Reviews or outlines an influencer agreement clause by clause, covering deliverables, dates, approvals, payment, usage rights, exclusivity, disclosure duties, conduct, takedown, termination and data, and lists the gaps to raise with a lawyer. |
| [influencer-creative-brief](skills/influencer-creative-brief/SKILL.md) | Writes a one to two page influencer brief that gives creators the goal, the audience, one key message, must-include points, claims to avoid, disclosure instructions, deliverables, dates and the approval process, while leaving room for their own style. |
| [influencer-issue-response](skills/influencer-issue-response/SKILL.md) | Guides a calm response when an influencer campaign goes wrong, such as a missed or wrong post, a false claim, missing disclosure, a comment backlash, a creator scandal or a regulator complaint, with triage, private fixes, holding statements and a record of what happened. |
| [influencer-results-report](skills/influencer-results-report/SKILL.md) | Builds an honest influencer campaign report that measures results against the goal set at the start, per creator and in total, with cost per result, profit after margin, a baseline comparison, the limits of the data and clear rebook decisions. |
| [influencer-tracking-setup](skills/influencer-tracking-setup/SKILL.md) | Sets up measurement for an influencer campaign before anything posts, with UTM links per creator and placement, unique discount codes, landing pages, a naming rule, an insights collection plan and a baseline, so sales and traffic can be counted later. |
| [product-seeding-program](skills/product-seeding-program/SKILL.md) | Runs an influencer gifting or product seeding program where creators receive product with no required post, covering who to send to, the opt-in message, address handling, shipping and customs, follow-up, disclosure if they post, and how to judge it. |
| [sponsored-post-disclosure-check](skills/sponsored-post-disclosure-check/SKILL.md) | Checks that a sponsored, gifted or affiliate post tells viewers clearly that it is advertising, with the right words, place and format for each platform and country, and lists the official regulator guidance the user must confirm. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I want to work with influencers but don't know where to start or how much to spend | [influencer-campaign-planner](skills/influencer-campaign-planner/SKILL.md) |
| How do I find micro influencers in my niche who actually fit my brand? | [creator-shortlist-builder](skills/creator-shortlist-builder/SKILL.md) |
| This creator has lots of followers but I'm not sure they are real | [audience-quality-audit](skills/audience-quality-audit/SKILL.md) |
| Do I need to put #ad on a post if we only sent free product? | [sponsored-post-disclosure-check](skills/sponsored-post-disclosure-check/SKILL.md) |
| A creator sent a contract and I don't know what the usage rights mean | [influencer-contract-review](skills/influencer-contract-review/SKILL.md) |
| The campaign is over and my manager wants to know if it was worth it | [influencer-results-report](skills/influencer-results-report/SKILL.md) |

## Who it is for

For brand marketers, small business owners, agency staff and founders who work with creators on social platforms, blogs, podcasts or newsletters. You get a clear campaign plan, scored creator shortlists, checks for fake followers and brand safety, outreach drafts that respect consent, fair rate negotiation, briefs, contract and disclosure checklists, tracking set up before launch, and reports that say what the money actually did.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the influencer-campaign-planner skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### How do I know if an influencer has fake followers?

No single number proves it. Look at several signals together: sudden follower jumps, engagement far from similar creators, generic or bot-like comments, and an audience in countries that do not match the content, then ask the creator for screenshots of their own audience insights.

### How do you calculate influencer engagement rate?

A common method is median engagement per post (likes plus comments, and saves and shares where visible) divided by followers, over the last 10 to 15 non-sponsored posts. Engagement divided by reach is more accurate but needs the creator's insights, and you should use the same formula for every creator you compare.

### How much should I pay an influencer?

There is no reliable standard rate: prices depend on platform, country, niche, format, usage rights and exclusivity, and they change. Get quotes for the same deliverables, work out the cost per 1,000 views from the creator's typical results, and compare it with what your goal can afford.

### Do gifted products need to be disclosed as ads?

In many countries, yes: regulators usually treat a free product as a material connection that viewers should be told about, even with no payment. The exact wording and rules differ by country, so check the current guidance from the consumer protection and advertising bodies where the creator and audience are.

### What are usage rights in an influencer contract?

Usage rights say where, for how long and in which countries the brand may reuse the creator's content, such as on its own pages, in paid ads or on its website. They are often priced separately from the post itself, so ask for only the rights you will use.

### How do you measure the ROI of an influencer campaign?

Set one goal and metric before launch, give each creator a tagged link and a unique code, record a baseline, then compare tracked results and total cost after the campaign. Report profit after product margin, not only revenue, and state what the tracking cannot capture.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/influencer-marketing-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
