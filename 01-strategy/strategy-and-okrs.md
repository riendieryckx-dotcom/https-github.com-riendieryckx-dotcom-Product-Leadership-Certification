# Product Strategy & OKRs

> Module 1 · Write a Strategy That Can Survive a Test

## 1. Playing to Win cascade

| Question | Your choice |
|---|---|
| **Winning aspiration** | A superintendent on a $50M+ project logs a site issue in seconds instead of texting it, and gets the answer back on the same phone, so the whole project team works from what is really happening on site. |
| **Where to play** | **Moment of misery:** a superintendent finds a problem on site, such as a leak, and sends a photo to the group chat because that is fastest. The photo gets lost among other messages, they retype it in the evening or the office chases them for it, and the answer comes days later while the crew waits or redoes work (A). We play exactly there: superintendents and foremen of our existing enterprise customers, on active $50M+ projects, at the moment something happens on site: a photo, a daily log, an issue or an RFI. Mid-market ($5M-$50M) only after this is proven; until then, mid-market churn is our early warning that simple mobile tools can reach our core. Not now: new top-10 pursuits, back-office users. |
| **How to win** | We win on three things together. (1) Capture is as fast as the phone: a photo, or simply talking while walking the site (ambient voice recognition), and AI turns it into an issue, daily log entry or RFI. (2) Meridian files it in the right place by itself, under the right RFI, cost code and subcontractor, because it already knows the project; a chat app can't do that. (3) Both sides gain: the superintendent does less back-office work (nothing to retype at the end of the day, answers come back on the phone), and the PM and finance see site reality the same day, linked to budget and compliance. A mobile-first rival can copy a fast app, but not the project data of 38 of the top 100 contractors that already lives in Meridian. |
| **Capabilities required** | Each capability supports one part of How to win. (1) Fast capture, build: a mobile layer on top of the existing platform and APIs, not a rebuild. It works offline, because many sites have bad signal, and is designed for gloves, sun and one-handed use. (2) Automatic filing, build with AI: AI turns a photo or what ambient voice recognition picks up into a structured issue, daily log entry or RFI, and suggests the right cost code and subcontractor from Meridian's project data. We partner for the ambient voice and image models, which any rival can buy, and build the project logic ourselves, because that is our advantage. (3) Value for both sides, partner and build: import photos and messages from the phone and existing chats instead of building our own chat app, and send answers and updates back to the field. Skills we must add: regular research on job sites with superintendents and foremen, and testing that AI suggestions are correct before they reach the system of record. |
| **Management systems** | • **Weekly:** field-use and issue-to-RFI dashboard (KR1, KR3). If use drops two weeks in a row, the team visits that site the next week.<br>• **Before each new feature:** test prototypes with superintendents and foremen on site, and build only the option they find most useful.<br>• **Monthly:** field panel meeting with 6-8 superintendents and foremen (A) on what works and what doesn't, a job-site visit by the team and a check of AI suggestions (% correct). Below 90% (A), suggestions are saved only after the superintendent confirms them.<br>• **Quarterly:** review of the hard no and its revisit trigger with the enterprise team, and of renewals and extra field seats at pilot accounts (KR2). |

## 2. Your one hard no

> **Hard no:** For the next 12 months the Foundations team builds no analytics, ERP integrations or features for the top-10 push. The only exception is analytics on the new field features themselves: field use, issue-to-RFI time and field reports for project managers. No general enterprise dashboards or BI. None of our 10 people or our budget goes to anything else, even when a key account asks. Existing enterprise features and contract commitments stay with the teams that own them. We revisit after 2 quarters if weekly field use in pilot accounts is still under 20% (A), or if a pilot account's renewal is at real risk because of a missing integration.

## 3. OKR cascade

> **Objective:** Field teams at our enterprise customers choose Meridian over the phone camera and the group chat, and that makes Meridian harder to replace. (Period: 12 months, in 5 pilot accounts (A).)
>
> - **KR1:** Superintendents and foremen in pilot accounts who use Meridian as their daily tool rise from ~10% to 50% (A, baseline to measure first).
>   - *Assumption (A):* a superintendent takes about 25 site photos a week. To verify in field research.
>   - *Measured as:* the share of superintendents and foremen on pilot projects who log something in Meridian on at least 4 of 5 working days, and put at least 15 photos a week (60% of the assumed 25) into Meridian.
>   - *Satisfaction check:* field users rate Meridian at least 7 out of 10 (A) in a short quarterly in-app survey, so we know they use it because it helps them, not because they are told to.
>   - *Why it matters:* it shows the field chooses Meridian over the group chat (How to win, point 1).
> - **KR2:** Pilot accounts that renew and add field seats rise from 0 to 3 of 5 (A).
>   - *Measured as:* pilot accounts with a signed renewal or contract change that adds paid field seats.
>   - *Why it matters:* it shows the buyer pays for field use, which answers the most valid challenge from the pressure-test.
> - **KR3:** Median time from a field issue to a logged RFI drops from ~3 days to under 8 hours (A, baseline to measure first).
>   - *Measured as:* time between the moment an issue is captured on site and the moment the RFI is logged in Meridian.
>   - *Why it matters:* it shows value for both sides: less back-office work for the superintendent, and the PM sees site reality the same day (How to win, point 3).

## 4. AI pressure-test

**Most valid challenge:** The strategy assumes large customers value field use enough to renew or expand. The buyers sit in finance and project management, and they already use Meridian. A board will ask: "If half of the foremen use Meridian daily, what is that worth to Meridian, and by when?"

**What I will change and what I will defend:** I defend that field use has value for the buyer, because it brings efficiency: less retyping, less time chasing information and faster RFIs, so more work with the same staff. I will make that efficiency measurable: at 5 pilot accounts I measure the time saved per week (A) and present it to the buyers. I changed KR2 to a business result (renewals with extra field seats), so we see whether the customer pays for it. I also defend the field-first bet with an additive approach: with 10 people we cannot grow enterprise depth and win the field at the same time.
