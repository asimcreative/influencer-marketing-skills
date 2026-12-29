---
name: influencer-tracking-setup
description: Sets up measurement for an influencer campaign before anything posts, with UTM links per creator and placement, unique discount codes, landing pages, a naming rule, an insights collection plan and a baseline, so sales and traffic can be counted later. Use when someone asks "how to track influencer sales", "UTM links for influencers", "discount codes for influencers", "influencer attribution", "measure influencer traffic in analytics", or is preparing tracking for a launch.
license: MIT
---

# Influencer Tracking Setup: UTM Links and Discount Codes

If tracking is not in place before the first post, the results can never be rebuilt. This skill builds the measurement kit for a campaign: links, codes, a naming rule, a baseline and a plan to collect platform insights. It also sets honest expectations, because every tracking method misses some of the effect, and the report should say so.

## Start from the goal

Ask what the campaign's primary metric is, then pick the methods that measure it.

| Goal | Methods | What they miss |
| --- | --- | --- |
| Reach and awareness | Creator insights, brand search trend, survey | Hard to tie to sales |
| Traffic | Tagged links | People who search the brand instead of tapping |
| Sales | Unique codes, tagged links, affiliate links | Buyers who use no code or buy later in a store |
| Sign-ups | Tagged links to a form | Sign-ups on another device |

Using both a link and a code for each creator catches more of the effect than either alone.

## Tagged links

Most analytics tools read standard campaign parameters in a link. Agree a naming rule and stick to it, all in lowercase, with no spaces.

```text
https://shop.example/winter?utm_source=instagram&utm_medium=influencer&utm_campaign=winter-launch&utm_content=sam-story-1
```

- `utm_source`: the platform.
- `utm_medium`: a fixed word for all creator traffic, such as `influencer`, so it is easy to group.
- `utm_campaign`: the campaign name.
- `utm_content`: the creator and the placement, so a story link and a bio link can be told apart.

Check how the analytics tool will group the chosen `utm_medium` in its default channel report. A word it does not recognise can land creator traffic in an "unassigned" or "other" bucket. Set a custom channel group if needed, and decide this before launch, because most tools do not regroup old visits. Values are usually case sensitive, so `Instagram` and `instagram` become two sources.

Keep the rule in a sheet with one row per link. Test each link before sending it: open it, check the page loads on mobile, and confirm the visit shows in analytics.

Long links look bad in captions. A link shortener or the platform's own link sticker is fine, as long as the full tagged link sits behind it. If the user's analytics tool uses its own tagging method, follow that instead.

## Discount codes

- One code per creator, easy to say out loud and spell: a name plus a number.
- Decide the discount and limits with the user: single use per customer, minimum order, end date, which products.
- Codes leak to coupon sites. Expect some orders that never saw the creator. Set an end date and check the code's orders for unusual spikes.
- If creators earn commission on code sales, the checkout must record the code reliably. Test a real order with the code.

## Landing page

Send traffic to the page that matches the content, not the home page. If one creator shows one product, link to that product. Check the page is fast on mobile and that the offer in the content is the offer on the page.

## Baseline

Before posting, record normal levels for at least a few weeks: daily sessions, orders, sign-ups, branded search interest, followers. Without a baseline, a rise after the campaign cannot be told apart from a normal busy week. Note any other marketing running at the same time.

## Insights collection plan

Platform numbers such as reach, impressions, saves and story taps are only visible to the creator. Put the request in the contract and the brief:

- Which posts, which numbers, and the date to send them, such as 7 and 30 days after posting.
- Screenshots that show the account name and the date range, or an export.
- If the platform allows a creator to link insights to a brand tool, the creator chooses whether to do that.

## Before launch

```text
[ ] Every creator has a tested link and code
[ ] Naming sheet complete
[ ] Landing pages checked on mobile
[ ] Baseline recorded
[ ] Insights request in contract and brief
[ ] Report template ready with the metric and the dates
```

## Output

Return the naming sheet, the list of links and codes per creator, the baseline table and the checklist. The agent can draft codes and links, but creating discounts in a store or changing analytics settings waits for the user's approval.
