# Pricing and Costs

The data needed to price AcciSense. Prices are in Philippine pesos (PHP), VAT excluded, at **November 2026** costs. USD costs use PHP 63.8 per USD (BSP reference rate, 16 Nov 2026). Hardware and promo prices change often, so recheck before a bid.

For the same system on paid production server plans, see [Live Deployment Pricing](Live-Deployment-Pricing).

## Model

A **monthly per-camera service** for LGUs and road operators, on CCTV they already own. Hardware is **leased**, so a city can start without buying anything. The first buyer is a city (Batangas City pilot). Private sites follow once a public pilot proves the response time.

## Price list

| Item | Price (PHP) | Billed | Includes |
|---|---|---|---|
| Pilot | Free, up to 4 cameras | 3 months | Converts to a paid plan or ends |
| Detection service, government | 2,500 per camera | Monthly | AI detection, dashboard, alerts, map, staff accounts |
| Detection service, private sites | 3,500 per camera | Monthly | Same, plus an uptime SLA and priority support |
| Edge AI node lease | 4,000 per node (about 4 cameras) | Monthly | GPU laptop, UPS, camera gateway, power and repairs; or bought outright |
| Setup and integration | 15,000 per site | Once | Survey, camera links, relays, responder list, staff training (2 technician days, transport, cabling) |
| Alert messaging | At cost | Monthly | Own SIM and load through the gateway phone; Twilio voice at cost if wanted |
| Hotspot and safety report | 25,000 per report | Yearly | Crash heat map, peak hours, severity trends |

## Unit economics: one 8-camera site, per month

| Line | PHP | Basis |
|---|---|---|
| **Revenue** | **28,000** | 8 cameras × 2,500 + 2 node leases × 4,000 |
| Edge nodes | 4,450 | 2 RTX 4060 laptops ≈ 75,000 + a UPS each ≈ 5,000, over 36 months |
| Electricity | 2,700 | 2 nodes × ≈120 W all day (86 kWh each) × Meralco 15.55 per kWh |
| Site internet | 1,800 | Converge 400 Mbps fiber |
| Alert SIM | 350 | Unlimited calls and texts promo, 30 days |
| Gateway phone | 170 | Budget Android ≈ 6,000 over 36 months |
| Repair reserve | 1,400 | 10% of hardware value a year |
| Site visits | 1,000 | About 2 visits a month |
| **Total cost** | **11,870** | |
| **Left for fixed costs** | **16,130 (58%)** | |

Up front, each site needs about **PHP 166,000** of hardware (2 laptops, 2 UPS units, 1 phone). The node lease pays it back over 36 months.

## Fixed costs, per month

| Group | PHP | Detail |
|---|---|---|
| People | 92,000 | Mid-level developer 65,000 (debugging, updates, model retraining) and field technician 27,000. Both include about 18% for 13th-month pay, SSS, PhilHealth and Pag-IBIG |
| Hosting and online services | 5,530 | Paid plans at 8 sites (below). Free tiers today |
| Overhead with 10% contingency | 21,910 | Permits 1,250, bookkeeping 5,000, team internet 1,800, travel and pitches 3,000, contingency 10,860 |
| **Total** | **119,440** | |

**Break-even: 8 paying sites, about 64 cameras** (119,440 ÷ 16,130 per site).

## Hosting

| Service | Runs | Now | Paid at 8 sites (PHP/month) |
|---|---|---|---|
| Supabase | Database, clip storage, alerts function | Free tier | 1,910 (Pro USD 25 + small compute USD 15 − USD 10 credit) |
| Vercel | Dashboard | Free (Hobby, not for commercial use) | 1,280 (Pro USD 20) |
| Tailscale | Private links to cameras and relays | Free (Personal) | 1,530 (Standard USD 8 × 3 admins) |
| Brevo | Staff and alert emails | Free (300 a day) | 570 (Starter USD 9) |
| .ph domain | Web address | vercel.app address | 240 (about USD 45 a year) |
| Google Maps (optional) | Satellite map style | Free | 0 (10,000 loads a month free; OpenStreetMap stays free) |
| GitHub | Code and app builds | Free | 0 (public repo) |
| **Total** | | **0** | **5,530** |

The AI runs on the edge laptops at each site, already counted in the site costs, so no GPU servers are rented.

## Capacity facts that drive the price

From [Performance and Stats](Performance-and-Stats):

| Fact | Value | Price impact |
|---|---|---|
| Cameras per node | Development laptop (RTX 3050): 1 at full rate or about 3 at 10 frames per second. Planned RTX 4060 node: about 4 (to confirm) | Sets the 4,000 node lease per about 4 cameras |
| Storage per incident | About 2.5 MB; 1,000 incidents ≈ 2.5 GB | Storage cost is negligible |
| Node power | About 120 W (estimate) | 1,350 PHP per node per month at Meralco rates |
| Messaging | Own SIM, unlimited promo | No per-alert fee; 350 PHP per site per month |
| Accuracy | 35 of 43 crashes, 0 false alarms on the test sets | Basis for an SLA; confirm on local footage in the pilot |

## Numbers to track in a pilot

- Time from crash to first alert (target: under 30 s)
- Time from alert to responder dispatch
- Detection precision and recall on local footage
- Camera uptime per site
- Paying cameras and monthly recurring revenue
- Pilot-to-paid conversion

## Open questions before pricing a bid

- How many cameras can one GPU node scan in real time? 4 per node is to be confirmed in the pilot.
- Which office owns the budget: CDRRMO, the traffic management office, or the city ICT office?
- Per-camera pricing, or a yearly site license?
- What false-alarm rate will dispatchers accept?
- Who owns the footage and incident data, and how long may clips be kept?

**Sources (checked 29 Nov 2026):**

- BSP reference rate
- Meralco November 2026 rate
- RTX 4060 laptop prices (Unbox PH, PC Express)
- Supabase, Vercel, Tailscale, Brevo and Google Maps Platform pricing
- Globe GoUNLI350
- Converge fiber plans
- Developer and IT-support pay (Second Talent, Indeed)
- .ph domain prices (NameSilo)
- Business registration costs (Globe Business)
- Bookkeeping costs (Triple i Consulting)

**Team estimates, not sourced:**

- UPS and phone prices
- 120 W node draw
- 10% repair reserve
- Site-visit costs
- 18% employer add-on

All costs added up, up front and over 1 and 3 years: [Overall Deployment Cost](Overall-Deployment-Cost).
