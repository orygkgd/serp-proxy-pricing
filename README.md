# SERP Tracking Proxy: Rotating GB, Static IP Rental, or Your Own Residential VPS? Three Pricing Units Compared (Plus a $25/Month Fixed-Exit Setup)

Most people who search for a SERP tracking proxy end up buying rotating residential bandwidth by the gigabyte, and if you need exits in a dozen cities, that is still the correct purchase. If your checks are US-only and you want the same exit IP every morning with your own parser on the other end, a residential-IP VPS does the same job for a flat $25.00 USD a month: Sixtynet's Residential-STARTER, one AT&T Mobility residential address in Los Angeles, 5 TB of traffic, ports 80 and 443 closed at the firewall. The constraint is not bandwidth. It is that you get one IP, and one IP has a daily query ceiling before Google starts serving challenge pages.

Below: what each Sixtynet residential plan includes, why per-GB, per-IP and per-request pricing cannot be compared by headline number, and the settings that decide whether a run returns rankings or CAPTCHAs.

> **Quick pick.** US-only tracking across one to three markets, running your own scraper: **Residential-STARTER, $25.00 USD/month**. Parsing and rendering on the same box: **Residential-MICRO, $45.00 USD/month** for 4 cores and 4 GB RAM. Ten or more cities checked daily: buy a rotating pool, because a VPS gives you a single address.
> 👉 [Check Sixtynet's residential VPS plans and current stock](https://sixtynet.net/aff.php?aff=39)

## Sixtynet's residential IP VPS lineup

Sixtynet is a VPS host in Los Angeles, not a proxy network, so it does not sell traffic by the gigabyte with a pool of millions of addresses behind it. The residential line is the part that matters for rank checks, because those instances come with a carrier-assigned IP instead of a datacenter range. That single property is what makes an exit usable against Google at all.

| Plan | vCPU / RAM / NVMe | Traffic | Price | Order |
| --- | --- | --- | --- | --- |
| Residential-STARTER | 2 / 2 GB / 40 GB | 5 TB | $25.00 USD / month | [Start with STARTER](https://sixtynet.net/aff.php?aff=39) |
| Residential-MICRO | 4 / 4 GB / 80 GB | 10 TB | $45.00 USD / month | [Order MICRO](https://sixtynet.net/aff.php?aff=39) |
| Residential-MEDIUM | 8 / 8 GB / 160 GB | 20 TB | $85.00 USD / month | [Order MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| Residential-LARGE | 16 / 16 GB / 320 GB | 40 TB | $165.00 USD / month | [Order LARGE](https://sixtynet.net/aff.php?aff=39) |

All four sit in Los Angeles, each ships one residential IP, and each carries the same product-page warning: ports 80 and 443 stay closed for IP risk-control reasons. The two smaller plans list a 2G premium network port and 12,500 IOPS of disk; the two larger ones step up to 10G and 25,000 IOPS. Prices are the monthly starting rates shown in the cart, which labels them "starting from", so check whether an annual option appears at checkout before you commit.

Two conditions worth knowing before you design around this line. At the time of writing, all four residential plans showed 0 units available in the cart, so confirm stock first. And because 80/443 are shut, you cannot serve a public dashboard from the box; a proxy you install yourself can listen on any other port, which is all a scraper needs.

Sixtynet also lists a datacenter line with DDoS protection, billed annually. Same Los Angeles location, ports open, no residential IP:

| Plan | vCPU / RAM / NVMe | Traffic | Price (annual) | Order |
| --- | --- | --- | --- | --- |
| LAX-STARTER | 2 / 2 GB / 40 GB | 5 TB | $200.00 USD / yr (list $240.00) | [LAX-STARTER](https://sixtynet.net/aff.php?aff=39) |
| LAX-MICRO | 4 / 4 GB / 80 GB | 10 TB | $400.00 USD / yr (list $480.00) | [LAX-MICRO](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 / 8 GB / 160 GB | 20 TB | $800.00 USD / yr (list $960.00) | [LAX-MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | 8 / 16 GB / 320 GB | 40 TB | $1,600.00 USD / yr (list $1,920.00) | [LAX-LARGE](https://sixtynet.net/aff.php?aff=39) |

Those are datacenter IPs, which is exactly the traffic class search engines discount hardest, so they are the wrong exit for rank checks and a reasonable host for the dashboard, database and scheduler sitting next to your crawler. A China Unicom premium line with AS9929 routing appears on the same page for buyers who need China-optimized routes; it has nothing to do with SERP work.

## Why a single office IP fails as a SERP tracking proxy

Three things break, and all three are measurable.

**Google answers differently by city.** The local pack can shift within a few miles, so one office connection shows one version of the page rather than the version your client's customers see. A rank is only true for the location and network it was measured from, which is why country, city and device all belong in the query setup rather than in a note somewhere.

**Repeated queries from one address get throttled.** The same IP sending search after search hits the unusual-traffic page and CAPTCHAs within a short run. Your tracker then returns gaps, and gaps in a daily history are hard to explain to a client.

**Volume grows faster than budget.** Keywords × locations × devices × days compounds. Tracking 2,000 keywords across 10 cities once a day is 20,000 result pages daily, or 600,000 a month. The cost of a single check is what decides how much coverage you can afford.

## Three pricing units that don't line up

Vendors quote rank-tracking infrastructure in three different currencies, and picking the smallest number is how people end up with the wrong product.

| Billing unit | What you actually buy | Verified example |
| --- | --- | --- |
| Per GB of traffic | Rotating residential bandwidth; you pay for page weight | $1.00/GB at a 5 GB entry bundle, falling to $0.80/GB at a 1,000 GB bundle over 360 days; another vendor lists residential from $1/GB, and a third advertises from $0.60/GB |
| Per IP per month | A reserved address, usually with unlimited traffic | Static ISP from $1.80 per IP/month with unlimited bandwidth; elsewhere $2 per IP/month for static ISP and $1 per IP/month for static datacenter |
| Per 1,000 requests | Parsed results from a SERP API; no proxy client at all | $0.16 per 1,000 SERP API requests |

Two patterns in that table matter more than the numbers.

The "from" rate almost always belongs to the largest commitment. That $0.60/GB is explicitly the 10,000 GB package rate; the $0.80/GB figure needs 1,000 GB over 360 days, while the smallest bundle costs $1.00/GB. If you are testing with 5 GB, the headline price is not your price.

Per-GB billing also hides your cost per check until you measure it. A results page is small once images are skipped, and it gets expensive when you render it in a full browser, but nobody quotes bytes per SERP, so you cannot convert GB to checks in advance. The request model is arithmetic you can do before paying: 600,000 result pages is 600,000 API requests, about $96 a month at $0.16 per 1,000. Checking the top 20 for one keyword in one city takes two requests, which doubles that to roughly $192. A flat $25 VPS is a third model again: the cost is fixed, and 5 TB works out to about 5 million page loads at a generous 1 MB each, so traffic never becomes the binding limit.

That is the trade you are making. Pools sell coverage and charge by consumption. A residential VPS sells one stable exit and charges by the month.

## What the $25 box does, and where it stops

Install a proxy server on the instance, point your crawler at it, and you have a US residential exit you control end to end: your own user agent, your own retry logic, your own storage, no per-request meter. The IP stays the same between runs, which is the property that makes week-over-week comparisons clean.

Where it stops is equally specific. The address is carrier-assigned, so you do not pick the city, and geolocation for mobility IPs can be approximate. There is no pool to rotate through, no built-in parser, no SERP API, no city-level targeting, and one datacenter location. If you need to check 15 metros daily, a single IP is the wrong shape of tool and no amount of optimizing will fix it.

The practical ceiling is query rate, not disk or bandwidth. Push hundreds of searches an hour through one address and the challenge pages arrive; keep the pace human and the run finishes.

👉 [See what the STARTER instance includes](https://sixtynet.net/aff.php?aff=39)

## Rotating or sticky: pick by what you're measuring

Vendors disagree on this, and both sides are describing real jobs.

The rotating argument: each query leaves from a fresh residential IP, so no single address builds up the query history that triggers throttling, and each check samples what a different real user in that market sees. One large residential provider recommends rotating on every query for SERP tracking, with sessions available up to 120 minutes on its basic tier and 24 hours on its premium tier.

The sticky argument: rank position is sensitive to personalization signals tied to the IP, and different IPs in the same region can return different positions. Pinning one static ISP address across runs gives clean deltas instead of rotation noise. The same vendor that sells both says static is the better tool for rank tracking and residential for ranking sample diversity.

The rule that follows: if the deliverable is a weekly position curve for a fixed market, keep the exit fixed, and that is what a residential VPS gives you. If the deliverable is "what do searchers in these 20 cities see this morning", you need rotation and a pool. Mixing the two gives you a chart nobody can defend.

## Settings that decide whether you get data or CAPTCHAs

None of this is vendor-specific, and all of it is cheaper to fix before the first run than after.

- Match the `gl` and `hl` query parameters and the `Accept-Language` header to the IP's location, so the engine returns one consistent locale.
- Run at the same time every day. Positions taken at 3 a.m. and 3 p.m. are not comparable.
- Keep one sticky session per keyword when you need page two and beyond, so the follow-up request doesn't land on a different exit mid-SERP.
- Treat a redirect to the `/sorry/` page as a signal to slow down and retry later, not as a parsing error.
- Block images, fonts and media in the browser. Both per-GB and per-request billing punish rendering the full page.
- Send a mobile user agent for a share of checks. Mobile and desktop layouts diverge, and a client asking about mobile rankings wants the mobile page.

Search results themselves are public and rank tracking is an old SEO practice, but Google's terms still restrict automated querying. A proxy changes where a request comes from; it does not change the engine's rules or your obligation to keep volumes reasonable.

## Who shouldn't buy this

If you track a few dozen keywords in one country, Google Search Console's performance report already gives you the official average position for free, and no proxy improves on that number for your own site. Add a proxy when you need competitor positions, city-level results, or a second engine.

If you need mobile-carrier IPs specifically, check whether the residential line's AT&T Mobility addresses fit before ordering, since carrier IPs behave differently from home broadband in some markets.

And if you need ten countries tomorrow, start with a rotating pool. A VPS is a one-address product; buying four of them to fake a pool costs $100 a month and still gives you four addresses.

## Before you order

Match the plan to the job rather than to the spec sheet. One to three US markets with your own scraper: **Residential-STARTER at $25.00 USD/month** covers it, and the 2 cores are enough because the parsing happens on text. Running headless Chromium on the same box for screenshots or JavaScript-heavy pages: **MICRO at $45.00 USD/month** for the extra 2 GB of RAM, since a single browser instance will eat most of what STARTER has. Parallel browser sessions or several crawlers: MEDIUM. LARGE is for people who already know why they need 16 cores.

Four things to confirm at checkout, in order: stock on the residential line (it has read 0 available), the exact refund terms for the product you pick, since policy differs by line and one page states refunds are issued as site balance rather than back to the card, the payment methods currently accepted, and that Los Angeles is acceptable as your only exit location.

👉 [Open Sixtynet's residential plan page and check availability](https://sixtynet.net/aff.php?aff=39)
