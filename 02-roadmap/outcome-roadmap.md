# Outcome Roadmap & Trade-off Memo

> Module 2 · Turn Your Strategy into an Outcome Roadmap

## 1. Trade-off memo

> **Rock 1:** *The pain:* a superintendent finds a leak on site, takes a photo and sends it to the group chat, because that is fastest. The photo disappears among the other messages, and the answer comes days later while the crew waits or has to redo work (A). Whoever sees the problem must choose between reporting it fast and reporting it right. *Our bet:* capture as fast as the phone camera, with a photo or a button to speak, also offline. Ambient voice (just talking while walking the site) follows once a prototype proves it works. Linked to KR1 (daily field use from ~10% to 50% (A)). If Meridian is slower than a photo and a text, the field stays in the group chat and the strategy fails.
>
> **Rock 2:** *The pain:* in the evening the superintendent retypes what already happened that day, or the office chases them for it (A). *Our bet:* every capture gets to the right place with one tap: AI suggests the right RFI, cost code and subcontractor, and the superintendent confirms. Linked to KR3 (field issue to logged RFI from ~3 days to under 8 hours (A)). A chat app cannot do this.
>
> **Rock 3:** *The pain:* the buyer pays for a platform that the field barely uses, and does not see what the waiting and retyping cost (A). *Our bet:* proof of value, with a field report for project managers that shows the hours saved. Linked to KR2 (pilot accounts that renew and add field seats from 0 to 3 of 5 (A)). It starts now, because we cannot measure the baseline afterwards.
>
> **Hard no 1:** Deeper ERP integrations. This one hurts, because large customers ask and pay for them. It waits because it helps finance, who already use Meridian, and would take most of our 10 people for several quarters without bringing one foreman to the platform.
>
> **Hard no 2:** Executive dashboard and enterprise analytics. It waits because a dashboard on top of missing site data only shows an incomplete picture faster. The one exception is reporting on the new field features themselves (rock 3).
>
> **Hard no 3:** Features for the top-10 push. It waits because new logos do not solve the field problem: we would sell the same gap to bigger customers. We revisit all three hard nos after 2 quarters if weekly field use in pilot accounts is still under 20% (A), or if a pilot renewal is at real risk because of a missing integration.

## 2. Outcome roadmap

| Horizon | Outcome / bet | Owning team(s) | Success signal |
|---|---|---|---|
| Now (0 to 3 mo) | We bet a small working version that captures a site issue in seconds, by photo or with a button to speak, and also offline, will stop site issues from getting lost in the group chat for superintendents and foremen on a few pilot projects at 2 accounts. (KR1) | Mobile engineering, UX research | Half of the test users at these 2 accounts still use it every working day after 4 weeks (A) |
| Now (0 to 3 mo) | We bet letting AI suggest the right RFI, cost code and subcontractor for each capture, which the superintendent confirms with one tap, will end the retyping in the evening and get issues to the office the same day for superintendents and project managers. We start with RFIs only, on the same pilot projects, and the superintendent gets a notice on the phone when the RFI is answered. (KR3) | Product, mobile engineering | 90% of AI suggestions are confirmed without a change, and the median time from issue to logged RFI is under 24 hours (A) |
| Now (0 to 3 mo) | We bet showing the hours of waiting and retyping saved on each pilot project will turn field use into renewals with extra field seats for the buyers at our pilot accounts. (KR2) | Customer success, product | Baseline measured at all 5 pilot accounts, and first report discussed with 2 buyers (A) |
| Next (3 to 6 mo) | Superintendents read the full answer to their RFI on the same phone, without calling the office. Comes next because RFIs must start from the phone first; until then, they get a notice that the answer is there. (KR1) | Mobile engineering, product | Half of the answers are read on the phone within 1 hour (A) |
| Next (3 to 6 mo) | Superintendents no longer write the daily log (the daily report of work, crew and issues on site) themselves in the evening. AI drafts it from the photos and voice notes of that day, and the superintendent checks, completes and confirms it. Comes next because the draft is only useful once superintendents capture enough during the day and the AI suggestions have proven correct. (KR1) | Product, UX research | Superintendents need under 5 minutes for the daily log, and 20% of field users at the pilot accounts use Meridian daily by month 6 (A) |
| Next (3 to 6 mo) | Superintendents record issues by just talking while they walk the site, without touching the phone (ambient voice). Comes next because a prototype in the first 3 months must first show that it works with site noise and that people on site agree to being recorded. (KR1) | UX research, mobile engineering | 1 in 3 captures is made hands-free (A) |
| Next (3 to 6 mo) | Project managers and finance see the budget and compliance impact of a site issue the same day. Comes next because it needs reliable cost codes. (KR2) | Product, with advice from the enterprise team | First pilot account renews with extra field seats (A) |
| Later (6 to 12 mo) | Subcontractors report site issues without a full license. Possible once the contractor's own team works in Meridian. | Product, customer success | 50% daily field use at pilot accounts, so the core works first (A) |
| Later (6 to 12 mo) | Project teams see a delay risk before it becomes a delay. Possible once we have months of reliable site data. | Product, mobile engineering | 6 months of site data from at least 3 pilot accounts (A) |
| Later (6 to 12 mo) | Mid-market firms ($5M-$50M) get the field experience without the enterprise complexity. Possible only after the field is won at our existing customers. | Product, customer success | 3 of 5 pilot accounts renewed with extra field seats (A) |
