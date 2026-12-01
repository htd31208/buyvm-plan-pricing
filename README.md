# BuyVM plans: every listed price from $2.00/mo, which slice fits your workload, and what the sticker price leaves out

BuyVM's cheapest listed plan is **SLICE 512 at $2.00/mo** (1 core, 512MB RAM, 10GB SSD). Most people reading this should skip it and take **SLICE 1024 at $3.50/mo**, which doubles the RAM and the disk for $1.50 more per month. The $2.00 figure is real, but the small plans are the ones that go out of stock first, and the two smallest entry points are sold on a one-year invoice rather than month to month.

Below is the full price ladder as published on BuyVM's own plan pages in late 2026, split into the two product pages it actually comes from, plus the billing terms, the paid add-ons that sit outside every price in the table, and the refund question that two third-party records answer differently.

## Quick picks before the tables

> - **Most readers:** SLICE 1024, $3.50/mo, 1 core, 1GB RAM, 20GB SSD. Enough for a small site, a VPN, a bot or a staging box.
> - **One lightweight job only** (DNS resolver, WireGuard endpoint, uptime monitor): SLICE 512, $2.00/mo, billed as $24.00/yr.
> - **Disk over CPU:** STORAGE 250 costs the same $7.00/mo as SLICE 2048 and gives you 250GB instead of 40GB, with 1GB RAM instead of 2GB.
> - **4GB RAM and up:** SLICE 4096 at $15.00/mo, or jump to the Dedicated KVM Slice 8GB High Volume at $30.00/mo if you need a bigger slice of a dedicated core allocation.

👉 [Check current BuyVM plan availability and open an order](https://my.frantech.ca/aff.php?aff=7343)

## The full BuyVM plan list as published

Prices below are the monthly equivalents BuyVM publishes. The billing term and the amount due up front are shown on the individual plan page, so a $2.00/mo line does not automatically mean you can pay $2.00 this month.

| Plan | vCPU · RAM · Storage | Listed price | Order |
| --- | --- | --- | --- |
| SLICE 512 | 1 core · 512MB · 10GB SSD | $2.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 1024 | 1 core · 1GB · 20GB SSD | $3.50/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 2048 | 1 core · 2GB · 40GB SSD | $7.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| STORAGE 250 | 1 core · 1GB · 250GB | $7.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 4096 | 1 core · 4GB · 80GB SSD | $15.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| STORAGE 500 | 2 cores · 2GB · 500GB | $15.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| STORAGE 1000 | 4 cores · 4GB · 1000GB | $30.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Dedicated KVM Slice 8GB High Volume | 2 cores · 8GB · 160GB SSD | $30.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Dedicated KVM Slice 12GB High Volume | 3 cores · 12GB · 240GB SSD | $45.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| STORAGE 2000 | 4 cores · 2GB · 2.0TB | $60.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Dedicated KVM Slice 16GB High Volume | 4 cores · 16GB · 320GB SSD | $60.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Dedicated KVM Slice 20GB High Volume | 5 cores · 20GB · 400GB SSD | $75.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Dedicated KVM Slice 24GB High Volume | 6 cores · 24GB · 480GB SSD | $90.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Storage VPS 3000GB High Volume | 8 cores · 12GB · 2.9TB | $90.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Dedicated KVM Slice 28GB High Volume | 7 cores · 28GB · 560GB SSD | $105.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Storage VPS 4000GB High Volume | 8 cores · 16GB · 3.9TB | $120.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |

Two things worth noticing in that table. STORAGE 2000 asks $60.00/mo for 2.0TB and only 2GB of RAM, so it is a disk product with a small CPU allowance; if your job is database work rather than archiving, the Dedicated KVM 16GB at the same $60.00/mo is the better trade. The High Volume line also scales cores alongside RAM (2 cores at 8GB up to 7 cores at 28GB), so the higher tiers are not simply the same machine with more memory bolted on.

## The OpenVZ and KVM budget line

BuyVM's OpenVZ and KVM pages carry a separate set of small plans that does not overlap with the list above. These were read from those pages on 24 September 2026.

| Plan | Specs as captured | Price | Term | Order |
| --- | --- | --- | --- | --- |
| OpenVZ 128 | 1 vCPU · 133MB · 15GB · 500GB transfer | $1.25/mo ($15.00/yr ÷ 12) | 1-year | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 512 | 1 vCPU · 512MB · 10GB SSD · unmetered | $2.00/mo ($24.00/yr) | 1-year | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 128 | 1 vCPU · 133MB · 15GB · 500GB transfer | $2.08/mo ($25.00/yr ÷ 12) | 1-year | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 256 | 2 vCPU · 30GB SSD · 1TB transfer | $3.50/mo | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 | 1 vCPU · 1GB · 20GB SSD · unmetered | $3.50/mo | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 256 | 2 vCPU · 30GB · 1TB transfer | $5.00/mo | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 512 | 2 vCPU · 50GB SSD · 2TB transfer | $5.95/mo | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 | 1 vCPU · 2GB · 40GB SSD · unmetered | $7.00/mo | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 512 | 2 vCPU · 50GB · 2TB transfer | $10.00/mo | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 1024 | 4 vCPU · 100GB SSD · 5TB transfer | $12.95/mo | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 1024 | 4 vCPU · 100GB · 5TB transfer | $20.00/mo | Monthly | [ Order](https://my.frantech.ca/aff.php?aff=7343) |

The RAM figures for the mid-range OpenVZ and KVM plans are not printed on that page capture, which is why several rows list CPU, disk and transfer only. Nothing here should be ordered without opening the plan page and reading the specification block.

## Monthly price, annual invoice: how the small plans are actually billed

The $1.25, $2.00 and $2.08 figures are yearly invoices divided by twelve. OpenVZ 128 is $15.00 per year, Slice 512 is $24.00 per year, KVM 128 is $25.00 per year, and all three are sold on a one-year term. You cannot pay $2.00 to try Slice 512 for a month. The other eight plans in that table are listed month to month.

That difference matters more than it looks. A $24.00 annual commitment on a 512MB box is fine if you already know what you're putting on it. If you're testing an idea, you're spending a year's worth of budget to find out.

Renewal pricing is the murkier part. One pricing tracker, updated 20 October 2026, states that all 16 plans renew at the same rate as the intro price. A separate review published 24 September 2026 states that no renewal price is published for any of the 11 plans it read. Those are contradictory, and neither is a renewal table you can read on the plan page yourself. BuyVM publishes promotions and pricing changes on its own schedule, so treat any promise of a fixed renewal rate as unverified and read the invoice before you pay.

👉 [Open the order page and read the billing term on your chosen plan](https://my.frantech.ca/aff.php?aff=7343)

## What is not in the price

BuyVM is unmanaged, and several things people assume are included are either missing or billed separately. These are the ones that show up in reviews and on BuyVM's own product pages:

- **No hourly billing.** You commit to a term, not to an afternoon of testing.
- **Backups are a paid add-on**, priced at 10% of the instance price, which works out to about $0.50/mo on the 512MB and 1GB plans.
- **DDoS filtering costs extra.** The KVM product page lists it at **$3.00/month per IP address**. The same page also carries a footnote quoting $10.00/month for a 10Gbps tier, so confirm the current add-on price before you rely on it.
- **Block Storage Slabs** are **$0.005/GB/month** with a **256GB minimum** (about $1.25/mo). You must already own a Slice, the slab can be attached or moved to any Slice in the same facility, and availability is intermittent.
- **No firewall in the control panel, no preset SSH keys, no admin REST API.** A 2024 feature review also notes the absence of monitoring charts and the use of BuyVM's own Stallion panel rather than a mainstream commercial one. Treat that list as a 2024 snapshot and check the current panel if those features decide the purchase.
- **Payments accepted:** credit and debit cards, PayPal, Alipay, and cryptocurrency.

Support runs on 24/7 tickets plus a knowledge base. There is no live chat in any of the records reviewed.

## Locations and reachability

BuyVM sells from the United States and Luxembourg. The city list is not consistent across sources: one lists Las Vegas, Piscataway and Roost in Luxembourg; another adds Miami. What is consistent is the 99.9% uptime SLA and a two-country footprint.

For a latency reference, a third-party monitor ran four checks from Ashburn against a BuyVM server in September 2026 and got **100% reachability with a median first byte of 247 ms**. That is a single vantage point over a handful of checks, not a network-quality verdict.

Directory scores are a different thing entirely. One comparison site ranks BuyVM #102 of 107 in its cheap VPS category with a 3.0/10 score, and places it #296 of 392 in its general VPS list. Those numbers score the provider against that directory's criteria, and they should not be read as benchmark results or as a summary of customer sentiment. Actual performance testing is older and thinner: VPSBenchmarks scored Slice 2048 at 29/100 in May 2024 and Slice 1024 at 34/100 in May 2023 on a relative scale where 50 is the median of everything it tested. Both are historical and neither describes the hardware you'd get today.

## Who these plans suit, and who should look elsewhere

**Buy these if you** are comfortable on a Linux command line, want unmetered bandwidth on the Slice line, need cheap bulk disk in the STORAGE or High Volume tiers, pay in crypto or Alipay, and can live without a support contract.

**Skip them if you** need panel-level firewalls and one-click snapshots bundled in, want preset SSH keys at deploy time, want to bill by the hour while you experiment, expect managed support to fix an application problem, or need the 512MB and 1GB tiers to be in stock the moment you decide. Those requirements point to a different class of host, and paying BuyVM prices while expecting them leads to a refund request, which brings up the next problem.

Refund terms are recorded inconsistently. Two review sites state a 3-day money-back window; a pricing tracker states there is no money-back guarantee on any of the 16 plans. A third source adds that the 3-day window applies to card and PayPal payments only, with crypto and Alipay non-refundable. Confirm the current policy on the checkout page or with billing before you pay a year up front.

## FAQ

**Which BuyVM plan is the cheapest?**
OpenVZ 128 at $15.00/yr works out to $1.25/mo, and Slice 512 at $24.00/yr works out to $2.00/mo. Both are annual invoices. SLICE 512 on the main KVM list is also $2.00/mo. The monthly-billed floor is SLICE 1024 and OpenVZ 256 at $3.50/mo.

**What can I actually run on 512MB?**
A DNS resolver, a WireGuard endpoint, a monitoring agent, a small IRC or chat bot, a static site behind a cache. Not a control panel, not a JVM application, not a build server. If you're unsure, the $1.50 step up to 1GB removes most of the guesswork.

**Will the price change when it renews?**
The published records disagree, with one stating renewal matches the intro price on all 16 plans and another stating no renewal price is published at all. Check the invoice or ask billing before committing to an annual term.

**Is there a refund?**
Records conflict between a 3-day window and no guarantee on the listed plans, with one source restricting the 3-day window to card and PayPal. Get it in writing from billing before paying annually.

**Why are the small plans often out of stock?**
Third-party reports note that small configurations sell out frequently, and the legacy Slice 512 at $24/yr has been listed as out of stock. One source mentions a Ryzen line around $3.00/mo as the current small-plan option. Treat the Ryzen pricing as unverified and check the order page for what is actually orderable.

## How to decide

Match the plan to the job rather than to the price:

- One lightweight service, and you're fine paying a year up front → SLICE 512 at $24.00/yr.
- A normal small VPS you'll actually log into → SLICE 1024 at $3.50/mo.
- Needing 2GB but not much disk → SLICE 2048 at $7.00/mo.
- Needing disk, not CPU → STORAGE 250 at $7.00/mo, then STORAGE 500 at $15.00/mo.
- Needing memory and dedicated-core allocation → Dedicated KVM Slice 8GB at $30.00/mo and up.
- Archiving terabytes → Storage VPS 4000GB at $120.00/mo.

Before you pay, confirm two things on the order screen: the billing term with the renewal amount, and whether the plan you picked is in stock in the location you want. Everything else in this article is a published number you can check against the cart.

👉 [Compare the current BuyVM plans and place your order](https://my.frantech.ca/aff.php?aff=7343)
