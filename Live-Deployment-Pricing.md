# Live Deployment Pricing

What AcciSense costs to run **for real**, on paid production plans, at three sizes. It's a companion to [Pricing and Costs](Pricing-and-Costs), which covers the price list, site hardware and team costs.

All server prices were read from the vendors' own pricing pages in **November 2026**: Supabase, Vercel, Tailscale and Twilio. USD is converted at **PHP 63.8 per USD** (BSP, 16 Nov 2026). Prices exclude VAT and change often, so recheck before a bid.

## Live vendor prices (November 2026)

### Supabase (database, clip storage, staff logins, alerts function)

| Item | Price |
|---|---|
| Pro plan | USD 25 a month, including USD 10 of compute credit (covers Micro) |
| Included | 8 GB database disk, 100 GB file storage, 250 GB egress, 100,000 monthly users |
| Compute: Micro / Small / Medium | USD 10 / 15 / 60 a month (1 / 2 / 4 GB RAM, shared CPU) |
| Compute: Large / XL / 2XL | USD 110 / 210 / 410 a month (2 / 4 / 8 dedicated vCPUs, 8 / 16 / 32 GB RAM) |
| Point-in-Time Recovery | USD 100 a month for 7 days of restore points |
| Over the included amounts | Database disk USD 0.125/GB, file storage USD 0.0213/GB, egress USD 0.09/GB |

### Vercel (dashboard)

| Item | Price |
|---|---|
| Pro | USD 20 a month per deploying seat, with USD 20 of usage credit; viewer seats free |

The dashboard is static files, so the included credit covers its traffic. The Hobby plan is not allowed for commercial use.

### Tailscale (private links between cameras, relays and the gateway PCs)

| Item | Price |
|---|---|
| Personal | Free, up to 6 users, **non-commercial only** |
| Standard | USD 8 per user a month |
| Premium | USD 18 per user a month (adds just-in-time access and network flow logs) |

### Twilio (optional backup for texts and calls)

| Item | Price |
|---|---|
| SMS to a Philippine mobile | USD 0.241 per 160-character segment |
| Call to a Philippine mobile | USD 0.2938 per minute |
| Call to a Philippine landline | USD 0.2066 per minute |
| Philippine local number (caller ID for calls) | USD 17.80 a month |

Philippine SMS through Twilio needs a registered sender ID. The gateway phone with an unlimited text-and-call promo stays the main channel, at about PHP 350 per site a month.

### Other

| Item | Price |
|---|---|
| Brevo email, Starter | USD 9 a month (5,000 emails) |
| .ph domain | About USD 45 a year |
| Google Maps (optional satellite style) | 10,000 map loads a month free; OpenStreetMap stays free |

## Hosting bill at three sizes

The AI runs on the edge GPU laptops at each site, so the cloud only stores incidents and serves the dashboard.

**Assumptions:**
- each camera averages **60 incidents a month** (minor ones included), at about 2.5 MB each;
- incidents are kept for **12 months**;
- live video goes from the gateway PC to the dashboard directly, not through Supabase.

| Monthly, USD | Starter: 32 cameras (4 sites) | City: 64 cameras (8 sites) | Province: 256 cameras (32 sites) |
|---|---|---|---|
| Supabase Pro | 25 | 25 | 25 |
| Supabase compute (minus the USD 10 credit) | Small: 5 | Medium: 50 | Large: 100 |
| Point-in-Time Recovery | not needed | 100 | 100 |
| Extra file storage (12 months of clips) | 0 (≈ 58 GB) | 0.30 (≈ 115 GB) | 7.70 (≈ 460 GB) |
| Vercel Pro | 20 (1 seat) | 20 (1 seat) | 40 (2 seats) |
| Tailscale Standard | 24 (3 users) | 40 (5 users) | 80 (10 users) |
| Brevo Starter | 9 | 9 | 9 |
| Domain | 3.75 | 3.75 | 3.75 |
| **Total, USD** | **86.75** | **248.05** | **365.45** |
| **Total, PHP** | **≈ 5,535** | **≈ 15,830** | **≈ 23,320** |
| **Per camera, PHP** | **≈ 173** | **≈ 247** | **≈ 91** |

Why these sizes:
- **Compute:** Small handles a few operators. Medium gives room for many dashboards open at once, the alerts function and the gateways' 10-second check-ins. Large is for a province with many sites writing at once.
- **Point-in-Time Recovery:** once a city relies on the incident records as evidence, being able to restore to any minute of the last 7 days is worth the USD 100.
- **Tailscale users:** the team admins plus each person running a camera relay.

## Optional: Twilio as a backup channel

Per alert, assuming 3 recipients and texts of about 2 segments (the alert plus a clip link):

| Alert | Twilio cost | PHP |
|---|---|---|
| Minor or moderate: SMS to 3 people | 6 segments × 0.241 = USD 1.45 | ≈ 92 |
| Severe: the same SMS plus a 1-minute call to a mobile | USD 1.45 + 0.29 = USD 1.74 | ≈ 111 |
| Philippine number for calls | USD 17.80 a month | ≈ 1,136 a month |

At 60 incidents per camera a month, Twilio for every alert would cost about **PHP 5,500 per camera a month**, more than twice the service price. So Twilio is for backup only, for example when the gateway phone's load runs out, and is billed to the customer **at cost**, as the price list already says.

## Why the AI runs on site, not in the cloud

| Per node of about 4 cameras, per month | PHP |
|---|---|
| Edge laptop (RTX 4060 + UPS, over 36 months: 2,225) + about 120 W of power (1,350) + repair reserve (700) | ≈ 4,300 |
| Cloud GPU, AWS g4dn.xlarge (NVIDIA T4), Singapore, on demand, USD 0.74/hr × 730 h | ≈ 34,500 |
| Cloud GPU, AWS g6.xlarge (NVIDIA L4), US East, on demand, USD 0.80/hr × 730 h | ≈ 37,500 |

On top of that, a cloud GPU needs every camera streamed to the cloud: about 2–4 Mbit/s each, all day. A cloud GPU costs **about 8 times more** than the edge node, so on-site GPUs stay.

## What it means for the price

| Per camera, per month (City size, 64 cameras) | PHP |
|---|---|
| Site costs (node, power, internet, SIM, phone, repairs, visits ÷ 8 cameras) | ≈ 1,484 |
| Live hosting | ≈ 247 |
| **Cost before team and overhead** | **≈ 1,731** |
| Government price | 2,500 |
| **Left per camera for the team and overhead** | **≈ 769** |

With live hosting at City size (PHP 15,830 instead of the 5,530 estimate), fixed costs rise to about **PHP 130,800 a month**:
- people: 92,000
- hosting: 15,830
- overhead: 11,050 plus 10% contingency

Break-even moves from 8 to **9 paying sites, about 72 cameras**. Hosting gets cheaper per camera as sites are added (PHP 91 at 256 cameras), so the PHP 2,500 government price holds. A larger rollout mainly improves the margin.

## Sources

- [Supabase pricing](https://supabase.com/pricing) and [compute and disk](https://supabase.com/docs/guides/platform/compute-and-disk)
- [Vercel pricing](https://vercel.com/pricing)
- [Tailscale pricing](https://tailscale.com/pricing)
- [Twilio SMS pricing, Philippines](https://www.twilio.com/en-us/sms/pricing/ph) (current as of November 2026) and [Twilio voice pricing, Philippines](https://www.twilio.com/en-us/voice/pricing/ph) (current as of October 2026)
- AWS GPU prices from trackers, not AWS itself: [g4dn.xlarge by region](https://gpuledger.dev/instances/aws/g4dn-xlarge/) and [g6.xlarge](https://calculator.holori.com/aws/ec2/g6.xlarge). Check the AWS price list before relying on them.
- Exchange rate, site costs and team costs: see [Pricing and Costs](Pricing-and-Costs).

**Team estimates, not measured:**
- 60 incidents per camera a month;
- 12-month clip retention;
- the compute size and Tailscale user count chosen for each tier;
- 3 recipients and 2 segments per alert;
- 2–4 Mbit/s per camera stream.
