---
layout: post
title: Diving into Meta Ads (and ads in general) for the first time
---

I have been working on [Pictobook](https://pictobook.app/?utm_source=jeremydagorn&utm_medium=blog&utm_campaign=meta-ads-first-time) (a web app that turns family photos into printable PDF coloring books, starting at €4.99 / ~$5) for a while. Originally, it was about figuring out the right pipeline to go from high-res pictures to simplified black-and-white drawings for preschoolers. Early this year, I couldn't get it to work to a satisfactory quality, but around October, I switched to a different approach. In early December, Nano Banana 3 released, and that helped me also add more detailed styles for elementary-age kids.

I had a somewhat working product and I wanted to figure out if there would be demand. In the past, I tried growing organically to no avail. Also, because this product was heavily B2C and close to Christmas, paying for some ads could be a good way to gather real feedback, see interest, and maybe get some sales (spoiler: I only got one).

![My Meta Ads Revenue Curve: $1,000,000 dream vs. $5.34 reality](/assets/img/diving-into-meta-ads-for-the-first-time/revenue-curve.png)

### Getting started with Meta Ads

First, the UI is abysmal. I got lost so many times; it's so bad. Second, creating the different ad sets is very time-consuming if you care about how your creative looks. I used AI to generate some basic creatives to get myself started, and then improved them a bit. I was pretty happy with the results. My budget was pretty limited too because I wanted to see users coming in, but not too many as I wasn't 100% confident about the lack of bugs in the product.

At this point, I was very discouraged by how complex setting up ads is, and was worried about really wasting money. I had two campaigns, one targeting US users and one targeting French users, capped at $20 a day across both ($12 and $8, respectively), because user acquisition is much cheaper in France so I put a bit more money on the US campaign.

*(New to ad jargon like CPM or LPV? There is a quick [glossary](#glossary) at the bottom.)*

| Campaign | Dates | Spend | Impressions | CPM | Link Clicks | Landing Page Views (LPV) | Cost / LPV | Meta-Attributed Purchases |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| US (`Pictobook Christmas 2026`, paused Dec 20) | Dec 18-20 | $41.44 | 575 | $72.07 | 23 | 7 | $5.92 | 0 |
| France (`Pictobook Christmas 2026 - FR`) | Dec 17-27 | $79.28 | 7,647 | $10.37 | 452 | 62 | $1.28 | 1 (€4.99 / $5.34) |
| **Total** | **Dec 17-27** | **$120.72** | **8,222** | **-** | **475** | **69** | **$1.75** | **1** |

### A couple of days in

After two days, I took a look at how my ads were going. I got my first purchase on Dec 18, from a French user, though most people coming to the landing page were not converting. One thing I discovered is that ads going to the Audience Network were resulting in almost no landing page views. Audience Network goes to third-party apps outside of Meta. I was only interested in Facebook and Instagram, so on Dec 19 I opted out of my ads going to the Audience Network. At that point, it was burning 32% of my French budget ($4.27 out of $13.29) for absolutely no exposure or gain as far as I could tell.

On Dec 20, I paused the US campaign (where $72 CPM and $5.92 per landing page view cost more than a book itself, compared to ~$10 CPM and $1.28 in France) to double down on the French campaign, and I also switched the narrative to be more Christmas-themed instead of generic, focusing on the "last-minute gift" approach. It responded well: combined with cutting Audience Network, Cost/LPV in France dropped from $2.36 to $1.20, and overall the Christmas gift ad landed at $1.43 per LPV versus $7.56 for the generic "screen-free" angle.

**Placement breakdown (France campaign only):**

| Placement | Spend | Impressions | Link Clicks | LPVs | Click -> LPV | Cost / LPV |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Audience Network (`an_classic` + `rewarded_video`) | $4.27 | 1,527 | 327 | 1 | 0.3% | $4.27 |
| Facebook Feed | $64.90 | 5,479 | 107 | 57 | 53.3% | $1.14 |
| Facebook Reels | $5.72 | 284 | 8 | 3 | 37.5% | $1.91 |
| Instagram (Feed + Reels + Stories) | $4.30 | 355 | 9 | 0 | 0% | - |

### Learnings

One thing I could see easily was the signup friction. I was very conscious about costs for the page generation, probably too much, because this is just a side project for me at this point so I don't want to overspend on it, but you got to pay to get paid I guess. The flow I created tried to limit the number of unpaid page generations, with what I call a base bundle (5 pages) that you can preview before paying, and then up to 30 pages unlocked and generated after checkout. People would click the ad, and be asked to create an account before even seeing how the product works on one of their pictures, so it was a big deterrent. I decided to implement a `/try` pipeline, which is just a one-photo preview before signing up so you can get an idea of how it could look for one of your real pictures. I then decided to refocus the ad campaigns on pointing to the `/try` pipeline. The results were pretty good:

- Before `/try` (Dec 17–21, PostHog): ~84% of users (16 of 19) dropped off at `/sign-in` before ever seeing a single coloring page.
- After `/try` (Dec 22–27, PostHog, bots & test accounts excluded; higher than Meta's Pixel numbers below due to ad blockers and non-ad traffic):
  - 76 people viewed `/try` (69 FR, 7 EN)
  - 40 (52.6%) picked a real photo from their device
  - 30 (39.5%) started generation
  - 28 (36.8%) saw their finished coloring page (median generation time: ~46–47s)
  - 25 dragged the before/after slider; 5 customized a cover preview
  - 10 (35.7% of reveals) clicked "Save this page & add 4 more"
  - 2 (20% of Save clicks) finished sign-up and claimed their draft

Those numbers are very small, but they show a good picture around that decision. It didn't result in any new purchases though :(

![Removing the Sign-In Wall: Before vs. After /try funnel](/assets/img/diving-into-meta-ads-for-the-first-time/try-funnel.png)

**France campaign by phase:**

| Phase | Dates | What Changed | Spend | Link Clicks | LPVs | Click -> LPV | Cost / LPV | Cost / Preview (`ViewContent`) |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Phase 1: Defaults + Sign-in Wall | Dec 17-19 | Advantage+ placements (Audience Network on), sign-in before preview | $30.68 | 352 | 13 | 3.7% | $2.36 | - |
| Phase 2: Cut Audience Network | Dec 20-21 | Feed & Reels only, US paused, updated copy, still behind sign-in | $18.04 | 23 | 15 | 65.2% | $1.20 | - |
| Phase 3: Removed Sign-in Wall (`/try`) | Dec 22-27 | Anonymous 1-photo `/try` + `ViewContent`/`CompleteRegistration` Pixel + direct-to-`/try` ad | $30.56 | 77 | 34 | 44.2% | $0.90 | $1.53 (20 previews) |

### Some more learnings

Most of the traffic I see is from mobile, which makes sense with people coming from Facebook or Instagram. It means they are also viewing and using Pictobook within an embedded browser in those apps. That brings a lot of friction and issues around navigation, especially when it comes to Back/Forward behavior. I noticed a couple of redirect loops that caused people to get stuck, probably costing me some sales, so I went back to the drawing board for some refactoring from first principles. I was too eager with modifying the browser history instead of approaching it as "every screen should know the current state and display a way to get to the right page easily" so that whatever page back/forward gets you to, you have an easy way to get to the active page you should be on.

I made a mistake trying to get more features and fixes out before Christmas, but that caused more bugs to trickle through because the foundation was not good enough.

So, even if you have agents writing the code for you, you, the human, still need a clear mapping in your head to catch the mistakes an overeager agent would make. Tests didn't catch those issues, so I am also re-approaching this to reduce the number of tests in favor of having the right tests in place.

### Conclusion

Due to some of those bugs, I paused the ad campaigns for now. I am confident that even with a small budget, and for Valentine's Day, I will have something ready with a stronger foundation that will hopefully bring some sales. It might look like for $120 spent and a $5 sale it was wasted money, but I think it really helped in revealing critical bugs and a more realistic user journey than I could have pictured through application logs.

### Glossary

- **Impressions:** Total number of times an ad appeared on someone's screen.
- **CPM (Cost Per Mille):** Cost per 1,000 impressions.
- **LPV (Landing Page View):** A click where the visitor actually waited for the destination page to load (tracked by the Meta Pixel).
- **Cost / LPV:** Total spend divided by Landing Page Views (what you effectively pay per real page visit).
