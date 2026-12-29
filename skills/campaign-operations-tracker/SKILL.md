---
name: campaign-operations-tracker
description: Builds one tracker for an influencer campaign that follows every creator from shortlist to paid, with stages, owners, due dates, contract, shipping and payment status, links, codes and insights, plus a weekly status update. Use when someone asks for an "influencer campaign tracker", "influencer CRM spreadsheet", "track all my influencers in one sheet", "manage many creators at once", "what is the status of each influencer", or is losing track of drafts, deadlines and invoices.
license: MIT
---

# Influencer Campaign Tracker for Managing Many Creators

When a campaign has more than a handful of creators, things slip through the gaps between email, direct messages and spreadsheets: a draft nobody reviewed, a product that never shipped, an invoice that sat unpaid for two months. This skill builds one tracker where every creator has a row and a stage, and every next action has an owner and a date. It also produces a short weekly update the user can share with their team.

## Set up the columns

Agree with the user where the tracker lives (a spreadsheet, a project tool, a creator platform) and who can see it. Then use columns like these. Keep personal data such as addresses in a separate, restricted sheet.

```text
creator | platform | profile link | tier | owner | stage | next action | due date
offer type | agreed fee | currency | contract status | product shipped | tracking no.
brief sent | draft due | draft received | review round | approved by | approved date
posting window | live link | disclosure checked | link | code
insights due | insights received | invoice received | invoice due | paid date | notes
```

## Stages

Use a fixed list so the tracker can be filtered and counted:

1. Shortlisted
2. Vetted (audience and brand safety done)
3. Contacted
4. Negotiating
5. Contract signed
6. Product shipped
7. Brief sent
8. Draft in review
9. Approved
10. Live
11. Insights received
12. Paid
13. Closed, or Dropped with a reason

A creator moves forward only when the stage's condition is met. "Contract signed" means signed by both sides, not "agreed in chat".

## Rules that prevent the usual misses

- **Every row has a next action and a date.** A row without one is stuck.
- **One owner per creator.** Two owners means nobody follows up.
- **Dates in one format** such as YYYY-MM-DD, and one time zone stated at the top.
- **Money in one currency per column,** with the currency named.
- **Do not post a live link as "done" until disclosure is checked.**
- **Payment dates come from the contract.** Flag any invoice that is close to or past its due date. Late payment is the fastest way to lose good creators.

## Weekly review

Once a week, sort by due date and stage, then write a short update:

```text
Campaign: winter-launch            Week of 2027-01-11

Live: 6 of 12   Approved, waiting to post: 2   In review: 3   Dropped: 1
Overdue:
- @sam: draft 3 days late, owner Priya chasing today
- @lee: invoice past due date, finance asked to pay by Friday
Decisions needed:
- Replace dropped creator, or move budget to ads on top posts?
Next week:
- Collect 7-day insights from the first 4 live posts
```

Keep it to what needs attention. A list of everything that is fine is not useful.

## Traps

- Tracking only in the creator platform's inbox. If the user leaves the tool, the history goes with it. Export regularly.
- Editing the tracker in several copies. Keep one source.
- Forgetting dropped creators. Record the reason: it guides the next shortlist.
- Leaving addresses and bank details in a widely shared sheet. Restrict and delete them when no longer needed.

## Output

Return the tracker structure with the stage list, any filled rows from the information the user gives, and the first weekly update. The agent can update the tracker when the user shares new information, but it does not message creators, change payment records or mark invoices paid without the user saying so.
