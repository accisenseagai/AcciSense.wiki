# Overall Deployment Cost

Everything it costs to run AcciSense live, in one place: hardware and setup up front, then every monthly cost (sites, servers, team, overhead), then the totals over 1 and 3 years.

It combines [Pricing and Costs](Pricing-and-Costs) (site hardware, team, overhead) and [Live Deployment Pricing](Live-Deployment-Pricing) (paid server plans). Prices are in PHP, VAT excluded, as of November 2026.

**Setup used:** the AI runs on site, on RTX 4060 laptops: 2 per 8-camera site, about 4 cameras each.

## Summary

| | Starter: 32 cameras, 4 sites | City: 64 cameras, 8 sites | Province: 256 cameras, 32 sites |
|---|---|---|---|
| **Up front** | **724,000** | **1,448,000** | **5,792,000** |
| **Every month** | **148,400** | **188,800** | **433,700** |
| **First year** (up front + 12 months) | **≈ 2.51 M** | **≈ 3.71 M** | **≈ 11.00 M** |
| **Three years** (up front + 36 months) | **≈ 6.07 M** | **≈ 8.24 M** | **≈ 21.41 M** |
| Cost per camera per month over 3 years | ≈ 5,270 | ≈ 3,580 | ≈ 2,320 |

## Up front (once)

| Item | Per 8-camera site | Starter | City | Province |
|---|---|---|---|---|
| Hardware: 2 RTX 4060 laptops, 2 UPS units, 1 Android phone | 166,000 | 664,000 | 1,328,000 | 5,312,000 |
| Installation: 2 technician days, transport, cabling | 15,000 | 60,000 | 120,000 | 480,000 |
| **Total up front** | **181,000** | **724,000** | **1,448,000** | **5,792,000** |

The hardware is paid back by the node lease over 36 months. Installation is covered by the PHP 15,000 setup fee.

## Every month

| Item | Starter | City | Province | Basis |
|---|---|---|---|---|
| Site running costs | 29,000 | 58,000 | 232,000 | 7,250 per site: electricity 2,700, internet 1,800, alert SIM 350, repair reserve 1,400, visits 1,000 |
| Servers and online services | 5,535 | 15,830 | 23,320 | Supabase, Vercel, Tailscale, Brevo, domain ([details](Live-Deployment-Pricing)) |
| Team | 92,000 | 92,000 | 146,000 | 1 developer + 1 technician; at 32 sites, 2 more technicians |
| Business overhead | 11,050 | 11,050 | 14,050 | Permits, bookkeeping, team internet, travel (more travel at province size) |
| Contingency (10% of team, servers and overhead) | 10,858 | 11,888 | 18,337 | Price rises, a spare node, surprises |
| **Total per month** | **148,443** | **188,768** | **433,707** | |

The hardware isn't in the monthly figures, because it's counted once up front.

## Against revenue

Revenue uses the government price list: PHP 2,500 per camera plus PHP 4,000 per node lease, so PHP 28,000 per 8-camera site each month, plus the PHP 15,000 setup fee.

| | Starter | City | Province |
|---|---|---|---|
| Revenue per month | 112,000 | 224,000 | 896,000 |
| Cost per month | 148,443 | 188,768 | 433,707 |
| **Monthly result** | **−36,443** | **+35,232** | **+462,293** |
| Revenue over 3 years (incl. setup fees) | 4.09 M | 8.18 M | 32.74 M |
| Cost over 3 years (incl. up front) | 6.07 M | 8.24 M | 21.41 M |
| **3-year result** | **≈ −1.98 M** | **≈ −0.06 M (break-even)** | **≈ +11.33 M** |

**What it means:**
- **Starter** loses money: the team costs the same whatever the size.
- **City** (8 sites) covers its monthly costs and pays back the hardware in about 3 years.
- **Province** is where the business earns.

To reach City size sooner, the free pilot and the setup fees matter more than the per-camera price.

## The same City rollout with the AI on rented GPUs

The AI runs on RunPod RTX 4000 Ada servers instead of laptops, with a mini PC at each site to bring the cameras online ([details](Live-Deployment-Pricing)).

| | On site (laptops) | Cloud GPUs (RunPod) |
|---|---|---|
| Up front | 1,448,000 | 216,000 (8 mini PCs + installation) |
| Every month | 188,768 | 260,466 (7 GPUs ≈ 91,280 a month) |
| Three years | ≈ 8.24 M | ≈ 9.59 M |

Cloud GPUs cost far less up front, but about 1.35 M more over 3 years, and there's no node lease to bill.

## Assumptions

- Hardware lasts 36 months. It's replaced after that, which isn't counted here.
- About 4 cameras per RTX 4060 laptop. This is to be confirmed in the pilot, since the development RTX 3050 does about 3 at 10 frames per second.
- **Team estimates:**
  - team size at province level;
  - extra travel at province level;
  - 60 incidents per camera a month for the server sizing;
  - all other bases are as listed on [Pricing and Costs](Pricing-and-Costs) and [Live Deployment Pricing](Live-Deployment-Pricing).
- Not included:
  - VAT, income tax and financing cost of the up-front hardware;
  - Twilio usage, which is billed to the customer at cost;
  - the free pilot's own costs.
