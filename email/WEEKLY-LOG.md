# Klaviyo weekly log

One section per check-in. The Monday routine appends to this file; IDs and
definitions live in `KLAVIYO.md`. Thresholds that count as a problem: spam
complaints over 0.3% on a send, bounces over 2%, unsubscribes over 1%,
delivery under 97%, a flow that stopped sending, a Draft campaign due within
14 days, the sending domain not active, zero orders for 7 days.

## Baseline, Thu Oct 9, 2026 (manual audit, day 8 after launch)

| Figure | Value |
|---|---|
| Email List | 645 (peak 658 after the Oct 1 import) |
| Email subscribers (all) segment | 631 |
| Opened an email since Oct 1 | 377 |
| Unengaged 90 / Unengaged 180 | 0 / 0 (expected until late December) |
| Sending domain | hello.denadatequila.com, active |
| Orders since Oct 1 | 4, $992 (1 on Oct 1, 3 on Oct 2, none since) |
| New list signups since Oct 2 | about 1 to 2 a day from the site |
| Unsubscribes since Oct 1 | 19 (9 Legacy hello, 5 Welcome 1, 3 Welcome 3, 1 unsubscribe page, 1 Post-purchase 1) |
| Spam complaints | 3, all WordPress import, on Welcome 1 (2) and Welcome 3 (1) |
| Hard bounces | 18, all from the Legacy hello, suppressed automatically |

Campaigns: Launch (33 sent, 58% open, 18% click), Legacy hello (447 sent,
96% delivered, 59% open, 10% click, 3 orders $591), Resend Oct 4 (34 sent,
59% open, 9% click). Gifts scheduled Nov 5. Thanksgiving (Nov 12) and
Holidays (Dec 10) still Draft pending the retailer's order-by dates.

Flows: Welcome 1/2/3 at 190/169/163 recipients, 50/46/45% open, 3/1/3%
click. Abandoned checkout 8 sends, 7 opens, 2 clicks. Post-purchase 1 to 3
people, 1 unsubscribe. Behind the Bar recipe 01 due Oct 15. Win-back idle.

Watch items: Welcome-series spam rate 0.58% (cohort effect from the WordPress
import; should dilute). Store quiet since Oct 2. Nothing list-wide scheduled
between Oct 4 and Nov 5.

Actions taken Oct 9, after Adam approved the recommendations:
- New segment *WordPress import, no opens since Oct 1* (`VDMmfw`, 85 people).
- Gifts (Nov 5) reverted to Draft, that segment excluded, rescheduled for the
  same time. Status back to Scheduled.
- Añejo campaign "The slow one." built as Draft (`01M4GQ8K40JDMXTR82XJDXEX8B`),
  list minus `VDMmfw`. Adam approved the copy and it is Scheduled for
  Oct 22, 10 am ET.
- Still open: order-by dates from the retailer for Thanksgiving and Holidays.

## Mon Oct 12, 2026 (routine run 1, window Oct 5 to Oct 12)

| Figure | This week | Oct 9 baseline |
|---|---|---|
| Email List | 645 | 645 |
| Email subscribers (all) segment | 631 | 631 |
| Opened an email since Oct 1 | 379 | 377 |
| WordPress import, no opens (excluded) | 84 | 85 |
| Unengaged 90 / 180 | 0 / 0 | 0 / 0 |
| Sending domain | active | active |
| Orders this week | 0 (last order Oct 2) | 4 since Oct 1 |
| Checkouts started this week | 5 (Oct 8 to 11), none completed | 11 on Oct 1 and 2 |
| New list signups | 9 (Oct 5 to 10), 0 on Oct 11 and 12 | 1 to 2 a day |
| Unsubscribes since Oct 9 | 2 (one from Welcome 3, one from Welcome 2; both homepage signups) | 19 total since Oct 1 |
| Spam complaints since Oct 9 | 0 | 3 total |

Campaigns: nothing sent in the window. Añejo "The slow one." Scheduled
Oct 22, 10 am ET. Gifts Scheduled Nov 5. Thanksgiving (Nov 12) and Holidays
(Dec 10) still Draft; Thanksgiving falls inside the 14-day window on Oct 29.

Flows (event counts for Oct 5 to 11, from metric aggregates because the flow
report needed an approval prompt this run): Welcome 3 went to 166 people
(the WordPress cohort reaching day 7), 76 unique opens, 46%. Welcome 1 and
2 went to 10 and 11 new signups, 7 and 32 opens counting late opens of
earlier sends. Abandoned checkout 1 and 2 sent 4 each, 5 unique opens, no
recovered orders. Post-purchase 3 sent to 3, 2 opens. Behind the Bar recipe
01 due Oct 15. Win-back idle. All five live flows are sending.

Problems: zero orders for 10 days, which trips the 7-day threshold. Five
checkouts started Oct 8 to 11 and none finished, after 11 starts and 4
orders on launch days. Signups stopped on Oct 11 and 12 (first two days at
zero since launch). Shopify checks (orders, abandoned checkouts) needed an
approval prompt in this run, so the drop-off reason is unverified.

Recommendations given to Adam: look at the five abandoned checkouts in
Shopify for a common blocker (ship-to state, age check, payment); confirm
the Oct 11 and 12 signup gap is real and the homepage form is working; keep
the Oct 22 Añejo send as the next revenue moment. No new flow built; no
trigger condition met (first Behind the Bar send not until Oct 15).

## Sun Oct 18, 2026 (Adam asked why he had not received Behind the Bar)

Finding: recipe 01 went out Oct 15 as planned, but only to the 164 people who
joined *Email subscribers (all)* after the flow went live on Oct 1 (160 from
the WordPress import, 4 site signups). Opens 62 unique (38%), clicks 7 (4%).
The Oct 1 segment-definition trick recorded in `KLAVIYO.md` as a successful
API back-populate did not trigger the flow; the ~465 pre-launch subscribers,
Adam and Danny included, never entered it. Checked by matching the Oct 15
recipient list against the WordPress import file: 160 of 162 matched.

Everything else is set up and sending: Welcome 1/2/3 to new signups this week
(13/10/9), Abandoned checkout 1 and 1, Post-purchase 3 to 2. Añejo campaign
still Scheduled Oct 22, 10 am ET; Gifts Nov 5. No skipped sends.

Fix: Klaviyo has no back-populate endpoint, so Adam clicks Flows → Behind the
Bar → ⋯ → Back-populate flow recipients. Already-entered profiles are skipped.
Options offered: (A) click as is, recipe 01 lands about Nov 1 at 10 am local;
(B) shorten the first delay for the day of the click so recipe 01 lands two
days later, then restore 14 days. `KLAVIYO.md` corrected.

Oct 18, 11:36 am ET: Adam chose option B. The first delay in Behind the Bar
(action `118028371`) was set to **2 days** by API, pending his UI back-populate
click. Reminder sent 2:39 pm ET. Oct 19, 2:41 am ET: no confirmation yet; the
delay is still 2 days. It goes back to 14 days as soon as he confirms the
click. Until then a new signup gets recipe 01 two days after joining.

## Mon Oct 19, 2026 (routine run 2, window Oct 12 to Oct 19)

| Figure | This week | Oct 12 |
|---|---|---|
| Email List | 658 | 645 |
| Email subscribers (all) segment | 639 | 631 |
| Opened an email since Oct 1 | 390 | 379 |
| WordPress import, no opens (excluded) | 80 | 84 |
| Unengaged 90 / 180 | 0 / 0 | 0 / 0 |
| Sending domain | active | active |
| Orders this week | 3, $469 (Oct 12 $71, Oct 14 $197, Oct 16 $201) | 0 |
| Checkouts started this week | 4, 3 completed | 5, 0 completed |
| New list signups | 15 (about 7 look like bots) | 9 |
| Unsubscribes since Oct 12 | 3 (Welcome 1 link, Welcome 1 spam report, Behind the Bar 01 one-click) | 2 |
| Spam complaints since Oct 12 | 1 (Welcome 1, an Oct 17 homepage signup that looks automated) | 0 |
| Bounces | 0 | 0 |

Campaigns: nothing sent in the window. Añejo Scheduled Oct 22, 10 am ET.
Gifts Scheduled Nov 5. Thanksgiving (Nov 12) and Holidays (Dec 10) Draft;
Thanksgiving enters the 14-day window on Oct 29. Last 30 days: Launch 33
sent 58% open 18% click; Legacy hello 447 sent 96% delivered 60% open 10%
click 3 orders $591; Resend 34 sent 62% open 12% click.

Flows, last 7 days (flow report): Behind the Bar 01 165 sent, 38% open,
1.2% click, 1 unsubscribe. Welcome 1 14 sent, 21% open, 1 spam, 1 unsub.
Welcome 2 10 sent, 20% open. Welcome 3 9 sent, 44% open. Post-purchase 1 to
5, 20% open. Abandoned checkout 1 and 2 to 1 each. Win-back idle. All live.

Problems: (1) Behind the Bar first delay still 2 days, waiting for Adam's
UI back-populate click since Oct 18; ~465 pre-launch subscribers still not
in the flow. (2) Homepage signup form is getting bot signups: dotted-Gmail
and random-suffix addresses (about 7 of 15 this week, plus earlier ones),
one of which filed the spam complaint on Welcome 1. They inflate the list
and drag Welcome open rates (21% this week vs 50% at launch). (3) Welcome 1
spam rate 7% on 14 sends trips the 0.3% threshold, but it is one complaint
from a bot-like signup. Zero-orders alert from Oct 12 is cleared.

Trigger check: Viewed Product events 0 since Oct 1, so no browse
abandonment yet. Post-purchase recipients 7 lifetime (needs 25). Delivered
orders 7 (needs 20 for review request). Customers 7 (needs 30 for win-back).
Unengaged 180 empty. Re-engagement send to WordPress non-openers: due before
Nov 5, so built this week.

Built as Draft: campaign `01M5A3F98DN7KE81Z2B8SA80NM` "Should we keep
writing?" to `VDMmfw` (80), master template `VGRdC7`, send time pre-set
Thu Oct 29, 10 am ET, not scheduled. Logged in `KLAVIYO.md`.

Recommendations to Adam: click the back-populate; approve the Oct 29
re-engagement send; let me add bot protection to the site signup form
(honeypot field plus a minimum time-to-submit, no third-party keys);
approve suppressing the 9 bot-pattern signups so they stop skewing numbers;
retailer order-by dates for Thanksgiving and Holidays.

Oct 19, follow-up after Adam said yes to all three:
- Re-engagement campaign `01M5A3F98DN7KE81Z2B8SA80NM` sent to Klaviyo's
  scheduler for Thu Oct 29, 10 am ET.
- 13 bot-pattern signups suppressed (job `01M5A624VKZBF5JEF223MZB5P0`, 12
  done, 1 skipped as already out): six dotted-Gmail and random-suffix
  addresses from this week, seven from Oct 2 to 11. Two more from the same
  pattern had already unsubscribed or complained and were left alone.
- Site: `js/signup.js` now drops a signup quietly when the honeypot is
  filled, the form is submitted under 3 seconds after the script loads, or
  a Gmail address has three or more dots in the local part. The homepage and
  cocktails honeypot inputs got `tabindex="-1" autocomplete="off"` so a
  browser never autofills them. The modal already had that.
- Still open: Adam's UI back-populate click for Behind the Bar; the first
  delay stays at 2 days until he confirms.

Oct 19, 9:40 am ET: Adam clicked "Add past profiles" (At the beginning) on
Behind the Bar. First delay restored to 14 days at 9:41 am ET. The ~465
pre-launch subscribers should receive recipe 01 on Wed Oct 21 at 10 am
local; a check is scheduled for Oct 21, 4:30 pm ET to confirm the count.

Oct 21, 4:30 pm ET: the scheduled check of the Oct 21 recipe 01 send could
not run; the Klaviyo connector in this session needs re-authorization.
Retry set for Oct 22, 1 pm ET, which also covers the Añejo campaign send.

Oct 21, 4:35 pm ET (Klaviyo reconnected): recipe 01 went to only 1 person
today, not the ~465 expected. No skipped sends. Klaviyo's help says
profiles already Waiting in a delay keep their original schedule, so the
likely cause is that the "Add past profiles" job finished after the delay
was put back to 14 days (restored one minute after Adam said done, too
soon). If so the group is Waiting until Mon Nov 2, 10 am local. The other
possibility is that the click did not take. Adam asked to read the Waiting
count on the recipe 01 card. Lesson for next time: leave a shortened delay
in place for a few hours after a past-profiles job, then restore. Añejo
still Scheduled Oct 22, 10 am ET.

Oct 22, 1 pm ET: Añejo "The slow one." sent 10 am ET to 542 (list minus
VDMmfw). Three hours in: 533 delivered (98.3%), 156 unique opens (29%),
14 clicks (2.6%), 1 order $186.72, 4 unsubscribes (0.7%), 9 bounces
(1.7%), 0 spam. All inside thresholds. Behind the Bar recipe 01: still no
back-populated sends on Oct 21 or 22; waiting on Adam's read of the
Waiting count on the recipe 01 card (either ~465 waiting until Nov 2, or
the click did not take).

Oct 23 (Adam asked for a status): Añejo after a full day: 542 sent, 98%
delivered, 53% open, 3.8% click, 3 orders $529.50, 6 unsubscribes (1.1%),
0 spam. Orders Mon to Fri so far: 6, $870. Signups since the bot filter
went live Oct 19: 1 in four days (was 1 to 2 a day with bots mixed in);
watch that real signups are not being blocked. Behind the Bar recipe 01:
only normal new-signup sends, no back-populated batch yet; Adam has not yet
read the Waiting count. List 653. Re-engage Scheduled Oct 29, Gifts Nov 5,
Thanksgiving and Holidays still Draft.

## Thu Oct 23, 2026 (growth build, after Adam asked how to 10x online)

Built and pushed, details in `GROWTH.md`: Klaviyo onsite tracking with
Viewed Product on the product pages; Browse abandonment (`USbWpx`) and
Cross-sell 30 days (`TPrmZA`) as Draft flows; `recipes.html` lead-gen page
plus three Meta creatives in two sizes and the copy; `gifting.html` with a
quote form and The Trio as a Draft Shopify product at $199; a referral line
in all 26 Behind the Bar recipes. Routine prompt updated to track signups
by source, Viewed Product volume, and to nudge the two draft flows.
Waiting on Adam: set the two flows live, Meta pixel ID and budget, retailer
confirmation for the Trio, retailer order-by dates, marketplace decision.

## Mon Oct 26, 2026 (routine run 3)

**Headline:** the Meta recipe ads went live Oct 24 and brought 59 new
subscribers in two and a half days (9 on Oct 24, 26 on Oct 25, 24 on Oct 26
by 8:30 am ET), all tagged `recipes:recipes-leadgen`, all with consent, a
normal US consumer domain mix (Gmail 39, Yahoo 5, AOL 5, Hotmail 4, Comcast,
Verizon, iCloud). No bot pattern. List 653 to 710.

| | This week (Oct 20 to 26) | Last week (Oct 13 to 19) |
|---|---|---|
| Orders / revenue (Placed Order) | 7 / $998.78 | 3 / $476.41 |
| List signups | 59 (ads) + 4 other | 6 |
| List size | 710 | 653 |
| Email subscribers (all) S2hYpZ | 679 | ~640 |
| Opened since Oct 1 VeuGeB | 443 | |
| Unengaged 90 / 180 | 0 / 0 | 0 / 0 |
| Sending domain | active | active |

Campaigns: Añejo (Oct 22) final: 543 sent, 98.2% delivered, 55% open,
3.8% click, 3 orders $529.50, 6 unsubscribes (1.1%, just over threshold),
0 spam. Re-engage Scheduled Oct 29 10 am ET. Gifts Scheduled Nov 5.
Thanksgiving (Nov 12) and Holidays (Dec 10) still Draft, no order-by dates.

Flows, last 7 days: Welcome 1 59 recipients (the ad cohort), 98.3%
delivered, 27.6% open, 5.2% click, 0 orders. Welcome 2: 2. Welcome 3: 4,
with 1 spam complaint. Behind the Bar 01: 4 (normal new-signup sends; the
back-populated group still has not sent, Adam has not read the Waiting
count). Abandoned checkout: 3. Browse abandonment and Cross-sell (live Oct
23): no sends yet. Flows last 30 days: Welcome 629 recipients, 46% open,
2.6% click, 5 spam complaints (0.8%), 8 unsubscribes; Behind the Bar 01 169
recipients, 41% open, 1.2% click.

Unsubscribes since Oct 19: 7, none attributed to a message by the metric
(the Añejo report accounts for 6). Spam since Oct 19: 1, on Welcome 3.

**Problems flagged:**
- Welcome flow spam complaints over threshold on a 30-day view: Welcome 1
  3 of 257 (1.2%), Welcome 3 2 of 179 (1.1%). Small numbers, and the Oct 19
  bots account for some, but the new ad cohort is cold traffic and Welcome 1
  open rate on it is 28% against 43% before. Watch next week; if the ad
  cohort complains, Welcome 1 needs to say "the recipes you asked for" up top.
- Viewed Product (Wv5C5B): zero events all week. Klaviyo only records
  onsite events for identified visitors, and until the ads there were few
  of those. With 59 identified people now, product views should start
  appearing; if still zero next week, the tracking script needs a look.
  Browse abandonment cannot fire until it does.
- Añejo unsubscribe rate 1.1% (6 of 543), marginally over 1%.
- Meta reporting still blocked: no Network secret for graph.facebook.com,
  host not allowed, no ad account id. Cost per subscriber cannot be computed.
  If the full $40 a day was spent, 59 subscribers on roughly $100 of spend
  is about $1.70 each, far under the $4 target.

**Recommendations put to Adam:** (1) shorten the Behind the Bar first delay
so ad subscribers get the Paloma the day after they sign up (the ads
promise it; today they wait 14 days); (2) add the Meta secret, allowed
domain and ad account id; (3) get Bevstack's order-by dates and Trio answer
on today's 11 am call, so Thanksgiving can be scheduled; (4) rename the two
live flows to drop "(DRAFT)" from their names in the Klaviyo UI.

Nothing new built as draft this week. Review-request flow still waits for
20+ delivered orders (about 17 orders since launch).

## Mon Nov 2, 2026 (routine run 4)

**Headline:** the Meta recipe ads are the whole story. Meta is now readable
through the Windsor.ai connector Adam attached (account "De Nada",
1452124953539041). Since Oct 24: $347.33 spent, 430 Meta-attributed leads,
402 Klaviyo signups tagged `recipes:recipes-leadgen`, so about $0.86 per
subscriber. Last 7 days: $226.04, 330 leads, 304 signups, $0.74 each.
List 710 to 1,046 in a week. Orders went the other way: 1 this week.

| | This week (Oct 27 to Nov 2) | Last week |
|---|---|---|
| Orders / revenue | 1 / $103.70 | 7 / $998.78 |
| New subscribers | 304, all from the ads | 63 |
| List size | 1,046 | 710 |
| Email subscribers (all) S2hYpZ | 1,012 | 679 |
| Opened since Oct 1 VeuGeB | 625 | 443 |
| Meta spend / leads / cost per lead | $226 / 330 / $0.68 | not readable |
| Unengaged 90 / 180 | 0 / 0 | 0 / 0 |
| Sending domain | active | active |

Meta by ad, since Oct 24: Paloma $299.65, 13,127 impressions, 690 link
clicks, 399 leads, $0.75 per lead, 11% CTR. Margarita $16.66, 27 clicks, 17
leads, $0.98. Founders $31.02, 92 clicks, 14 leads, $2.22. Meta has put
86% of the money on the Paloma. Daily spend runs $27 to $53 against the $40
budget (average about $35), so the campaign is budget-limited.

Orders per day Oct 19 to Nov 2: 1,1,0,3,1,2,0,0,0,0,0,0,0,1,0,0. Six days at
zero Oct 25 to 30, one order Oct 31, zero since. The 400 ad subscribers are
cold and have not bought yet. Welcome flow conversions in 30 days: 0 on
1,114 recipients.

Campaigns: Re-engage (Oct 29, WordPress non-openers) 72 sent, 9.7% open,
4.2% click, 1 unsubscribe, 0 orders. Añejo final 7 unsubscribes (1.3%).
Gifts Scheduled Nov 5, 4 pm ET, to the list (now 1,046). Thanksgiving (Nov
12) Draft with no order-by date, ten days out. Holidays (Dec 10) Draft.
Adam added a Draft campaign "ON HOLD until bundle is live: One of each,
non-buyers" and a live flow "Welcome Series: Email 4, One of each (day 10)"
(TA8N6Z) on Oct 26, plus a draft duplicate of that flow (Y9m9bX).

Flows, last 7 days: Welcome 1 354 recipients, 98.3% delivered, 44.5% open,
13.5% click (the ad cohort clicks hard); Welcome 2 267, 40.8% open, 3.0%
click; Welcome 3 59, 29.3% open, 1 unsubscribe; Behind the Bar 02 (Old
Fashioned) 94, 63% open; Behind the Bar 01 3 (new signups reach it from
Nov 7; the back-populated group was due today at 10 am local, check next
week); Post-purchase 3; Abandoned checkout 3; Browse abandonment 0;
Cross-sell 0 (first eligible orders are 30 days after Oct 23). Spam
complaints this week: 0. Welcome 30-day spam rate 0.27%, back under
threshold. Unsubscribes since Oct 26: 7, none attributed to a message.

Onsite tracking: Active on Site (X86EGe) 74 events since Oct 24, so
klaviyo.js loads and recognises email clickers. Viewed Product (Wv5C5B)
still 0, and the Shopify one (SYR7q3) 0, so no recognised visitor has
opened a product page, or the track call is not landing. Needs a one-minute
test: open a product page from a Klaviyo email link and check the profile.

**Problems flagged:** orders at 1 for the week (six-day zero run); Thanksgiving
Draft inside 14 days with no order-by date; Viewed Product at zero for a
third week while Active on Site flows; Añejo unsubscribe 1.3%.

**Recommendations put to Adam:** (1) raise the Meta daily budget to $60
(brief rule is day 14, Nov 7, but the campaign is under $1 per lead and
budget-limited); (2) Behind the Bar first delay 14 days to 1 day for new
signups, still unanswered from Oct 26; (3) Thanksgiving order-by date so
the Nov 12 send can be scheduled; (4) the product-page tracking test; (5)
delete the duplicate draft flow Y9m9bX.

Routine prompt updated: Meta now read through Windsor, Active on Site
added to the tracking check, Welcome 4 flow added to the flow list.
Nothing new built as draft this week.

## Mon Nov 9, 2026 (routine run 5)

**Headline:** the ads keep filling the list (399 signups this week, 1,428 on
the list) but nobody is buying. Zero orders since Oct 31, nine days running.
Zero conversions from every flow in 30 days.

| | This week (Nov 2 to 8) | Last week |
|---|---|---|
| Orders / revenue | 0 / $0 | 1 / $103.70 |
| New subscribers | 399 | 304 |
| List size | 1,428 | 1,046 |
| Email subscribers (all) S2hYpZ | 1,387 | 1,012 |
| Opened since Oct 1 VeuGeB | 869 | 625 |
| Meta spend / leads / per lead | $384.46 / 451 / $0.85 | $226 / 330 / $0.68 |
| Cost per Klaviyo subscriber | $0.96 | $0.74 |
| Unengaged 90 / 180 | 0 / 0 | 0 / 0 |
| Sending domain | active | active |

Signup sources, first 100 of the week: recipes:recipes-leadgen 89,
recipes:recipes-test-2554 9, modal 1, none 1. All ad signups checked are
SUBSCRIBED and can receive campaigns.

Meta: Adam added a second campaign, "Recipes lead gen | 25–54 test", on Nov
4 (Paloma and Margarita, ages 25 to 54). Week: main campaign $280.02, 371
leads (Paloma $267.80, 358 leads, $0.75; Margarita $10.88, 9, $1.21;
Founders $1.34, 4). Test campaign $104.44, 80 leads, $1.31 per lead (Paloma
$84.26, 60, $1.40; Margarita $20.18, 20, $1.01). Since Oct 24: $739.79,
893 Meta leads. Daily spend across both is now $48 to $76.

Gifts (Nov 5): 531 sent, 98.9% delivered, 50.1% open, 1.9% click, 0 orders,
8 unsubscribes (1.5%, over threshold), 0 spam, 25 skipped by Smart Sending.
531 is about the list size when it was scheduled on Oct 9, so the ~800
people who joined since did not get it. Scheduled campaigns here appear to
keep the audience from scheduling time; schedule holiday sends close to the
send date, or re-save the audience first.

Flows, last 7 days: Welcome 1 408 recipients, 44.5% open, 10.4% click;
Welcome 2 334, 36% open, 0 clicks; Welcome 3 343, 37% open, 1.8% click, 5
unsubscribes; Welcome 4 (TA8N6Z) 200, 32% open, 0 clicks, 1 spam (0.5%);
Behind the Bar 01 498 recipients (the back-populated group finally sent Nov
2), 51% open, 1.4% click, 1 spam; Abandoned checkout 4; Post-purchase 6;
Browse abandonment 0; Cross-sell 0. Spam since Nov 2: 3 (Welcome 4, Behind
the Bar 01, Welcome 2). Unsubscribes since Nov 2: 26.

Onsite: Active on Site 100 events from 72 people; Viewed Product 0 for a
third week, on both the API and Shopify metrics. The site's tracking setup
checks out (script order, product markers, config). Most likely the email
buttons land on shop.denadatequila.com, where Klaviyo onsite tracking is not
switched on, so product views there are never recorded.

**Problems flagged:** zero orders for 9 days; Thanksgiving (Nov 12) Draft
three days out with no order-by date; Welcome 2 and Welcome 4 at zero clicks
on 534 sends (a broken or missing button is likely); Welcome 4 spam 0.5%;
Gifts unsubscribes 1.5%; Viewed Product still zero.

**Recommendations put to Adam:** (1) Thanksgiving: confirm an order-by date
today so it can be scheduled for Nov 12 to the whole list, including the
~800 ad subscribers who have never had a sales email; (2) check the buttons in
Welcome 2 and Welcome 4; (3) switch on Klaviyo onsite tracking in the
Shopify theme (App embeds); (4) hold Meta spend where it is until the list
converts, and keep the 25–54 test only if it beats $1 per lead this week;
(5) delete the duplicate draft flow Y9m9bX.

Nothing built as draft this week.

## Mon Nov 16, 2026 (routine run 6)

**Headline:** no orders since Oct 31, sixteen days. The cheaper Meta campaign
stopped spending after Nov 10, so signups fell from about 60 a day to about
13. Thanksgiving (planned for Nov 12) was never sent and is still Draft.

| | This week (Nov 9 to 15) | Last week |
|---|---|---|
| Orders / revenue | 0 / $0 | 0 / $0 |
| New subscribers | 164 | 399 |
| List size | 1,564 | 1,428 |
| Email subscribers (all) S2hYpZ | 1,519 | 1,387 |
| Opened since Oct 1 VeuGeB | 1,015 | 869 |
| Meta spend / leads / per lead | $194.36 / 181 / $1.07 | $384.46 / 451 / $0.85 |
| Cost per Klaviyo subscriber | $1.19 | $0.96 |
| Unengaged 90 / 180 | 0 / 0 | 0 / 0 |
| Sending domain | active | active |

Signups per day Nov 9 to 15: 69, 30, 10, 15, 13, 12, 15.

Meta: "Recipes lead gen" spent $40.68 on Nov 9 and $19.85 on Nov 10, then
nothing; it looks paused. Week: $60.53, 80 leads, $0.76 per lead (Paloma
$57.93, 78 leads, $0.74). "Recipes lead gen | 25–54 test" ran all week at
$18 to $21 a day: $133.83, 101 leads, $1.33 per lead (Paloma $91.19, 78,
$1.17; Margarita $42.64, 23, $1.85). No ad near the $8 line.

Campaigns: nothing sent this week. Thanksgiving (Nov 12) and Holidays
(Dec 10) are both still Draft with no send date. No sales campaign has gone
to anyone who joined after Oct 9, about 1,000 people.

Flows, last 7 days: Welcome 1 165 recipients, 55.6% open, 9.9% click;
Welcome 2 315, 45.7% open, 0 clicks (zero since its Nov 2 rewrite, about
650 sends); Welcome 3 397, 0.8% click; Welcome 4 324, 33.9% open, 1 click,
5 unsubscribes (1.5%, over threshold); Behind the Bar 01 323, 32.1% open,
0.3% click; Behind the Bar 03 Garden Party 154, 42.5% open; Abandoned
checkout 2; Post-purchase 5. Browse abandonment 0; Cross-sell 0. Flow
conversions in 30 days: 0 across all flows. Spam since Nov 9: 0.
Unsubscribes since Nov 9: 18.

Welcome 2 (template QTjXdu) and Welcome 4 (SSuv8Y) links checked: both
buttons are well-formed and point at denadatequila.com product and shop
pages with UTM tags. So the zero clicks are not a bad URL. Next check is a
preview send to confirm the buttons are clickable and click tracking is on
for those messages.

Onsite: Active on Site 42 events from 31 people; Viewed Product 0 on both
metrics, fourth week. Shopify app embed for Klaviyo still the likely fix.

**Problems flagged:** zero orders 16 days; Thanksgiving Draft and past its
planned date; main Meta campaign stopped while the costlier test runs;
Welcome 2 zero clicks; Welcome 4 unsubscribes 1.5%; Viewed Product zero.

**Recommendations put to Adam:** (1) send Thanksgiving this week, Wed Nov
18 or Thu Nov 19, to the whole list, scheduled the day before so new
subscribers are included; (2) turn the main campaign back on and pause the
25–54 test; (3) preview-send Welcome 2 and click the buttons; (4) Klaviyo
app embed in the Shopify theme; (5) delete duplicate draft flow Y9m9bX.
Holidays (Dec 10) is not yet inside 14 days; remind next week.

Nothing built as draft this week.

## Nov 23, 2026 (week Nov 16 to 22)

Klaviyo sign-in was refused this week, so no campaign, flow, signup,
list, segment or tracking figures. Shopify and Meta only. Re-run the
Klaviyo half once the connector is signed in again.

| | This week | Last week |
|---|---|---|
| Orders / revenue (Shopify) | 6 / $816.66 | 0 / $0 |
| Meta spend / leads / cost per lead | $39.51 / 38 / $1.04 | $194.36 / 181 / $1.07 |
| Klaviyo signups, list, segments | not available | 164 / 1,564 |

Orders: #1334 Nov 17 $196.07 (one of each; last visit tagged
shopify_email), #1335 Nov 18 $116.98 (2 Blanco), #1336 Nov 19 $132.32
(Reposado + Blanco), #1337 Nov 20 $135.04 (2 Reposado; klaviyo,
btb-mexican-style-old-fashioned, the first order traced to the Behind the
Bar flow), #1338 Nov 20 $132.55 (Reposado + Blanco), #1339 Nov 20 $103.70
(Añejo; klaviyo, thanksgiving-blanco). The thanksgiving-blanco tag means a
Thanksgiving email went out from Klaviyo this week; not confirmed in
Klaviyo itself. The other three came through denadatequila.com with no tag.

Meta: Windsor has rows only up to Nov 17. "Recipes lead gen | 25–54 test"
spent $21.75 (17 leads) Nov 16 and $17.76 (21 leads) Nov 17, then nothing.
Paloma 25–54 $32.73, 33 leads, $0.99; Margarita 25–54 $6.78, 5 leads,
$1.36. The original "Recipes lead gen" has had no spend since Nov 10.
Either both campaigns are paused or the Windsor trial stopped refreshing
(it refused a forced refresh on the trial plan). Since Oct 24: $963.50,
1,098 leads, $0.88 per lead (Paloma $623.46, 833, $0.75; Margarita $29.51,
28, $1.05; Founders $32.68, 18, $1.82; Paloma 25–54 $208.23, 171, $1.22;
Margarita 25–54 $69.62, 48, $1.45). No ad near the $8 line.

**Problems flagged:** Klaviyo connector signed out; Meta shows no delivery
after Nov 17; Holidays (Dec 10) still Draft and 17 days out; Welcome 2
clicks and Viewed Product could not be rechecked.

**Recommendations put to Adam:** sign Klaviyo back in; confirm whether the
ads are paused on purpose and, if not, turn the original campaign back on
(the cheaper one); give the order-by date for Holidays.

Nothing built as draft this week.

## Nov 30, 2026 (week Nov 23 to 29)

| | This week | Last week |
|---|---|---|
| Orders / revenue | 6 / $987.29 | 6 / $816.66 |
| Of which The Trio | 4 (from Nov 27) | 0 (went live Nov 23) |
| New subscribers | 3 (all from the pop-up, all Nov 23) | not pulled (Klaviyo signed out) |
| List WXrq3N / Email subscribers S2hYpZ | 1,556 / 1,503 | 1,564 (Nov 16) |
| Meta spend | $0 (no delivery since Nov 17) | $39.51 |
| Unsubscribes / spam complaints | 21 / 2 | not pulled |

Orders (Shopify, ET): Nov 25 #1340 2 Añejo $176.98 (Thanksgiving 3);
Nov 26 #1341 Blanco $71.74; Nov 27 #1342, #1343, #1344 Trio $183.76,
$185.08, $184.65; Nov 28 #1345 Trio $185.08. Orders since Oct 1: 28, of
which 24 shipped.

Campaigns (sent): Thanksgiving 1 (Nov 20) 1,477 recipients, 46.8% open,
0.8% click, 2 orders $236.25; Thanksgiving 2 (Nov 22) 1,470, 41.4% open,
0.5% click, 0 orders, unsubscribe 1.10%; Thanksgiving 3 (Nov 24) 1,451,
40.9% open, 0.1% click, 1 order $176.98, 1 spam complaint; Black Friday
"The Trio ships free" (Nov 27, built and sent outside this routine) 1,446,
37.3% open, 0.8% click, 4 orders $738.57, 1 spam complaint. Delivery 99.2%
to 99.5% on all four; bounce under 1%.

Flows, week: Behind the Bar 445 recipients, 30.3% open, 0.45% click, 4
unsubscribes (recipe 02 WRENUK 1.04%); Welcome 4 55, 42.6% open, 0
clicks, bounce 1.8%; Welcome 37; Abandoned checkout 4; Post-purchase 8;
Cross-sell 2. Flow conversions: 0. Browse abandonment: 0 sends.

Tracking: Active on Site 37 events from 26 people; Viewed Product 0 on
both metrics (fifth week). Segment VeuGeB "Opened since Oct 1" shows 0
because Klaviyo marked it inactive (is_active false), not because nobody
opened. Unengaged 90 / 180: 0 / 0, both active (list is two months old).
Sending domain active.

Signups: zero on Nov 24 to 29. Tested every signup path on Nov 30 with
the request intercepted (pop-up, homepage, recipes, cocktails): all four
reach Klaviyo's subscription endpoint with the right signup_source, no
errors. The drop follows the Meta campaigns stopping after Nov 17; the ads
brought most signups.

Meta (Windsor): no rows after Nov 17 for either campaign. Since Oct 24:
$963.50, 1,098 leads, $0.88 per lead. Fallback script has no account id
configured.

**Problems flagged:** signups at zero for 6 days (site verified working;
cause is the ads); Thanksgiving 2 unsubscribe 1.10% and Behind the Bar 02
1.04%, both over 1%; Viewed Product zero; Holidays campaign (Dec 10) still
Draft and unscheduled, 10 days out.

**Recommendations put to Adam:** turn the original Meta campaign back on
now that the Trio converts; confirm the Dec 15 order-by date and approve
scheduling Holidays for Dec 10 (and cut its "see you in the new year"
line); pick a public review destination before a review-request email is
built (24 shipped orders passes the 20-order mark); reactivate segment
VeuGeB in Klaviyo if it is still wanted; Klaviyo app embed for product
views (still open).

Nothing built as draft this week (review request waits on a destination).

## Dec 7, 2026 (week Nov 30 to Dec 6)

| | This week | Last week |
|---|---|---|
| Orders / revenue (Shopify) | 3 / $1,488.81 | 6 / $987.29 |
| New subscribers | 4 (2 homepage, 2 pop-up) | 3 |
| List WXrq3N / Email subscribers S2hYpZ | 1,558 / 1,499 | 1,556 / 1,503 |
| Meta spend | $0 (no delivery since Nov 17) | $0 |
| Unsubscribes / spam complaints | 7 / 0 | 21 / 2 |
| Campaigns sent | 0 | 4 |

Orders: Dec 4 #1346, 6 x The Trio, $1,107.91 (largest order to date; a
gifting-sized order through the site, no UTM); Dec 6 #1347, 2 x Añejo,
$192.18; Dec 6 #1348, 2 x Añejo, $188.72, credited by Klaviyo to the
Post-purchase flow (message TTH6zt), the first repeat order traced to a
flow. Orders since Oct 1: 31, of which 25 shipped.

Flows, week: Behind the Bar 830 recipients, 38.8% open, 0.5% click, 5
unsubscribes (0.6%); recipe 03 UsdSMD 468, 45.7% open; recipe 02 WRENUK
357, 29.4% open, unsubscribe now 0.28%. Post-purchase 7, 1 order $188.72.
Welcome 9, Welcome 4 4, Abandoned checkout 2. Browse abandonment and
Cross-sell: 0 sends. Bounce under 1% everywhere; no spam complaints.

Tracking: Active on Site 11 events from 10 people; Viewed Product 0 (sixth
week). Segment VeuGeB still inactive (0). Unengaged 90 / 180: 0 / 0.

Signups by day Nov 30 to Dec 6: 0, 0, 1, 1, 0, 1, 1. Longest zero run 2
days, under the 4-day line.

Holidays campaign (01M35J57KR82T7H99SQ72G3YMH): still Draft, send time set
to Dec 10 but not scheduled; 3 days out.

Meta: Windsor returns no rows for Nov 23 to Dec 6; campaigns still off.

**Problems flagged:** Holidays unscheduled with 3 days to go; Viewed
Product zero; no Meta delivery for three weeks.

**Recommendations put to Adam:** confirm Dec 15 order-by and approve
scheduling Holidays for Dec 10 (cut the "new year" line); follow up the
6-Trio buyer personally (likely a gifting or trade lead); turn the
original Meta campaign back on; choose a review destination.

Nothing built as draft this week.

Dec 7, later: Adam approved the Holidays email. Scheduled (status
"scheduled") for Thu Dec 10, 4 pm ET (21:00 UTC), static send. Changes
before scheduling: cut "We'll see you in the new year."; hero swapped
from toast.jpg (shows the old aluminum bottles) to tyler-trio.jpg (glass);
template renamed "Holidays: Order by December 15 (Dec 10)"; audience now
Email List minus VDMmfw (WordPress non-openers), matching every campaign
since October. Subject "Order by December 15 for the holidays." Order-by
date Tue Dec 15.

Dec 7, later still: Adam didn't like "After that we can't promise the
25th." Unscheduled, then replaced it in both places with his pick: inbox
preview "A bottle for everyone on your list." and the line under the
headline "Gifts for the people who host you." Rescheduled for the same
time (Thu Dec 10, 4 pm ET, static); status verified "scheduled".
