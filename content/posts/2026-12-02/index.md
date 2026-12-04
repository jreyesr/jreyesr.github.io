---
title: "Why are cloud providers suddenly messing with payment methods?"
date: 2026-12-02T18:57:00-0500
summary: "The first true blog-ish short post in this blog, prompted by Google Cloud changing accounts to \"Threshold Billing\" and AWS changing accounts to \"Payment Threshold\" less than a month apart."
toc: false
---

Recently (in the past half month), I've received emails from _both_ Google Cloud and AWS that say stuff that concerns payment terms. If I had an Azure account too maybe I'd have received an email from them too about a similar change.

Google Cloud is currently switching accounts to what they call "Threshold Billing" ([docs here](https://docs.cloud.google.com/billing/docs/how-to/billing-cycle#threshold-billing)). In the email that they sent me they say:

> Under threshold billing, you'll be charged whenever your Cloud costs reach your assigned threshold amount, as well as on the 1st of each month. So you may start to see charges on your payment method during the month, in addition to a charge on the 1st of the month for your account's remaining balance.

There's more faffing about in the docs about threshold billing being a "postpay" charging cycle (as opposed to prepay billing which is used in only a few products), but the main change is that before this, you just made a single payment at the start of each month (on day 1 or 2) for everything consumed during the previous month (e.g. Cloud Compute, Cloud Storage, network traffic, etc). Now each account has a "threshold" (I believe it's \\$100 by default), and if your usage as the month goes on crosses that treshold, they immediately charge you for that amount, and the threshold is increased (that part isn't clear, but perhaps it's set to \\$200?). I don't know what happens if you cross the new threshold (maybe they charge the payment method again, e.g. again for \\$100 if the threshold previously went up from \\$100 to \\$200, and then they increase the threshold again to $300). Once the month is over, there's a final charge for whatever is left (whatever usage was accrued between the last threshold increase, or the start of the month if the threshold was never crossed, and the end of the month).

In the email they attempt to provide a semblance of something that evokes the feelings related with an idea of the concept of a possible reason for the change:

> This change is part of an effort to mitigate abuse and ensure a safe ecosystem for Google Cloud.

They also say that this is a change that affects Section 2.1 of the [Google Cloud Terms of Service](https://cloud.google.com/terms), which does mention billing but not "threshold billing", it's way more generic than that. Interestingly, Section 2.1 has seen some activity in recent months, which [the Wayback Machine](https://web.archive.org/web/20260000000000*/https://cloud.google.com/terms) can reveal. Just because I could, I tracked all the versions captured by the Internet Archive (which has snapshots of the GCP Terms and Conditions since 2015). There are a total of 17 different versions captured, here shown with the range of times where each one was public. Note that, especially in the first years, there may be gaps since the page wasn't captured too frequently (in the last years it's normal for it to be captured at least once a day):

1. 2015-03-14 to 2015-03-26 (at least 0.5 months)
2. 2015-06-01 to 2015-07-14 (at least 1.5 months)
3. 2015-09-05 to 2016-04-26 (at least 8 months)
4. 2016-07-25 to 2017-11-09 (at least 15 months)
5. 2018-02-07 to 2020-08-09 (at least 30 months)
6. 2020-08-16 to 2022-03-24 (19 months)
7. 2022-03-31 to 2022-09-01 (5 months)
8. 2022-09-28 to 2023-10-28 (13 months)
9. 2023-11-26 to 2024-09-27 (10 months)
10. 2024-09-30 to 2024-10-16 (0.5 months)
11. 2024-10-19 to 2025-04-21 (6 months)
12. 2025-04-23 to 2025-10-12 (6 months)
13. 2025-10-13 to 2026-02-09 (4 months)
14. 2026-02-10 to 2026-03-23 (1.5 months)
15. 2026-03-24 to 2026-09-02 (5 months)
16. 2026-09-03 to 2026-11-18 (1.5 months)
17. 2026-11-19 to now (0.5 months)

and here's the comparison between each consecutive pair of versions, labeled with the time when the change happened:

{{< gallery instant=true >}}
![](./_resources/g_1-2.png "Somewhen between March and June 2015")
![](./_resources/g_2-3.png "Somewhen between July and September 2015")
![](./_resources/g_3-4.png "Somewhen between April and July 2016")
![](./_resources/g_4-5.png "Somewhen between November 2017 and February 2018")
![](./_resources/g_5-6.png "Somewhen in August 2020")
![](./_resources/g_6-7.png "Somewhen in March 2022")
![](./_resources/g_7-8.png "Somewhen in September 2022")
![](./_resources/g_8-9.png "Somewhen in November 2023")
![](./_resources/g_9-10.png "Somewhen near the end of September 2024")
![](./_resources/g_10-11.png "Somewhen near the middle of October 2024")
![](./_resources/g_11-12.png "Somewhen near the end of April 2024")
![](./_resources/g_12-13.png "October 13, 2025")
![](./_resources/g_13-14.png "February 10, 2026")
![](./_resources/g_14-15.png "March 24, 2026")
![](./_resources/g_15-16.png "September 3, 2026")
![](./_resources/g_16-17.png "November 19, 2026")
{{</ gallery >}}

(It's interesting to observe how the policy gets longer and longer as time goes on)

I received the Google email approx. on November 15th 2026, and today I received an email from AWS too (which is what prompted this post, as one cloud provider changing payment policies could be anything, two in less than a month less so):

> [...] you are part of the new payment method verification experience through Payment Threshold starting December 2026.
> 
> Payment Threshold is an amount AWS sets for your account to ensure your existing payment method can cover the expected usage for this month. If your usage in a billing month goes over it, AWS verifies that your default or backup card (if enabled) has enough funds to cover the expected usage.

This is a different mechanism, which sounds like it would work like a credit card hold (but maybe not? Stripe [only applies holds for up to 7 days](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method#authorization-validity-windows) and that sounds like a limitation imposed by the credit card networks themselves i.e. Visa/Mastercard/American Express/Discover, so if networks only allow holds for a week presumably AWS would be subject to the same limitation and they wouldn't be able to keep a hold for up to a full month? Maybe they get special treatment since they're part of Amazon after all? Or maybe they apply a one-week hold and then refresh it or apply a new one every week until the month ends? Or maybe they use another system that isn't a normal CC hold?). It doesn't sound like AWS would charge through the month, just ensure that the credit card used will be able to pay at the end of the month (which, if they use holds, would work sort-of like paying early because holds remove that amount from the card's credit limit for the month, so it can't be spent anyways so it ends up being the same as paying early?), whereas Google's system sounds like they will actually charge through the month.

I haven't been able to find _people_ online talking about these changes, especially recently, so I don't know, it doesn't appear to have become a huge pile of angry people (yet???). Maybe it's only being applied to a few accounts?

The reason isn't clear either. Are cloud providers under assault by nasty dishonest stealers-of-compute? How does that even work if so? For example, one of the last changes to Google's ToS says things about "avoid incurring Fees" and "circumvent Service-specific usage limits or quotes" (_sic_, do they mean _quotas_?) and "engaging in bad-faith dealing or dishonesty". What form does that take? The classical creating a trial account to get the \\$300 credit, burning that over six months or less, and then abandoning that account and starting again? Or is is giving empty/stolen/canceled credit cards, using as much money as possible over a single month, and then abandoning the account once Google attempts to bill for the month? I really don't know.

Anyhow. That's all I have, now the Internet has an article that says something about the near-simultaneous changes in Google Cloud's and AWS's billing policies that happened around November/December 2026. You're welcome.
