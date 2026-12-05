# Zenlayer Pricing: How Much Do VPS, Bare Metal and Bandwidth Cost? (Full Plan Table + Discount Rules)

Zenlayer's public price list is short. Elastic Compute starts at **$8.72/mo** for 1 vCPU, 1 GB RAM, 20 GB NVMe and one dedicated IPv4, down from a $15.5 list price. The cheapest bare metal configuration on the same page is **$139.20/mo** for 4 cores and 16 GB after a 40% discount (list $232), and a 4-core/32 GB machine is listed at **$103.20/mo**. Every one of those numbers excludes public traffic, which Zenlayer meters separately.

That last point decides most bills. Below is the full set of plans the official price page shows, what traffic actually costs, which discounts apply to a new account, and the billing rules that are easy to miss until the invoice arrives.

## The short version: which plan fits which reader

> **Light workloads** (a small site, an API, a staging box, a jump host): 1 vCPU / 1 GB Elastic Compute at **$8.72/mo**. It is billed by the second, so you can delete it when the project ends.
> **Single-tenant work, Windows images, or anything that needs a whole physical machine**: 4 cores / 16 GB bare metal at **$139.20/mo**.
> 👉 [See the current Zenlayer plan prices and sign-up discount](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

## Full plan table: everything on Zenlayer's price page

Zenlayer publishes three plans on its public pricing page. Anything else (2 vCPU, 4 vCPU, memory-optimized shapes, GPU nodes) is configured inside the console after sign-up, so there is no public price to quote for those.

| Plan | What you get | Price (list → discounted) | Billing | Order |
| --- | --- | --- | --- | --- |
| Elastic Compute (VPS) | 1 vCPU, 1 GB RAM, 20 GB NVMe SSD, 1 dedicated IPv4, public traffic metered per GB | $15.5/mo → **$8.72/mo** (−44%), $0.0121/h | Pay-as-you-go, billed by the second; monthly figure assumes 720 hours | [Start with the 1 vCPU / 1 GB plan](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| Bare Metal (BMC), 16 GB | 4 cores, 16 GB RAM, 1×2 TB SATA HDD, 1 dedicated IPv4, bandwidth billed separately | $232/mo → **$139.20/mo** (−40%), ≈$0.1933/h equivalent | Monthly subscription, prepaid by the month | [Check the 4-core / 16 GB bare metal price](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| Bare Metal (BMC), 32 GB | 4 cores, 32 GB RAM, 1×2 TB SATA HDD, 1 dedicated IPv4, bandwidth billed separately | $172/mo → **$103.20/mo** (−40%), ≈$0.1433/h equivalent | Monthly subscription, prepaid by the month | [Check the 4-core / 32 GB bare metal price](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |

Two things in that table need a flag.

The 32 GB bare metal box lists at $172, which is *less* than the $232 list price of the 16 GB box with the same core count and same disk. The page does not explain the gap; it likely reflects different regions or different chassis, but Zenlayer does not say. Treat the console price for your chosen city as the real one before you commit.

The bare metal hourly figures are 720-hour equivalents, not an hourly billing option. Zenlayer's own pricing FAQ states that bare metal is a monthly subscription and the monthly price is what you pay. One product page uses "billed per second" language for bare metal, which contradicts the FAQ. The FAQ is the more specific document, and the monthly prepaid model is what shows up in the order flow.

Separately, the Elastic Compute product page quotes "from $30/month" for 2 vCPU and 4 GB including disk and IPv4. That is a different configuration, not a conflicting price. The $8.72 plan is 1 vCPU and 1 GB only.

## What the monthly price does not include: traffic and bandwidth

Public data transfer sits outside every price above. Elastic Compute meters it per GB. Bare metal requires either a committed bandwidth rate or pay-per-use billing, quoted when you order.

For VMs, the official product page states data transfer **from $0.002/GB in the US**, which works out to about **$2 per TB**. Regional rates vary, and the page only publishes the US starting point. If your workload pushes several terabytes a month out of Singapore or Frankfurt, get the regional number from the console before you size the plan; $8.72 of compute with 5 TB of egress is no longer an $8.72 server.

Zenlayer's CDN is a separate product with its own subscription pricing, and its numbers are much easier to pin down:

- Data transfer packages cost **$25 per TB per month** at every tier: 1 TB for $25, 10 TB for $250, 50 TB for $1,250, 100 TB for $2,500. Above 100 TB you contact sales.
- Overage is priced by region: **$0.025/GB** in North America and the EU, **$0.048/GB** in AP1 (Hong Kong, Singapore, Japan, Malaysia, Vietnam, Thailand and neighbours), **$0.072/GB** in AP2 (Indonesia, India, Korea, Taiwan), **$0.064/GB** in Australia, **$0.06/GB** in the Middle East, Africa and South America.

The spread between those two numbers is the useful part. One terabyte inside a CDN package costs $25. The same terabyte billed as overage in AP2 costs 1,000 × $0.072 = **$72**, close to three times the package rate. If you expect steady CDN traffic in Asia, size the package up front rather than paying overage later. Package changes are allowed mid-term, but a cancellation only takes effect in the next subscription period and the current period is not refunded.

Do not fold VM egress and CDN packages into one figure. They are different products with different meters. A third-party review site estimates Zenlayer egress at $4.50/TB; that is an estimate built on a common configuration, not a published rate, and it should not be read alongside the $0.002/GB starting price.

👉 [Price out a VM with your own traffic estimate](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

## Discounts: the 30% sign-up rate, and the one that already expired

Accounts created through the referral landing page get **30% off every order**. The discount is bound to the account at sign-up and applies automatically at checkout, with no code to type. If a regional promotion beats 30%, you get the regional promotion instead. The plan prices in the table above already reflect whichever of the two is better, which is why the VPS shows −44% rather than −30%.

That mechanism explains why the same plan can look cheaper in one city than another: local infrastructure, bandwidth and power costs differ, and the percentage badge is the current promotion for that region.

The Black Friday flash sale (select servers 50% off, traffic and bandwidth 40% off, single-tenant, monthly billing, renewals at the same price) ran **November 23 to December 1**. It has ended. Anyone citing it as a live offer is reading a stale page; the countdown component on that page was already inconsistent with its own date range while the sale was running.

Zenlayer does not publish coupon codes. The discount you can actually count on today is the sign-up rate plus whatever regional promotion is active in your target city.

## Billing rules that change your real monthly cost

**VPS: delete it and billing stops.** Elastic Compute instances are on-demand. Delete one and charges stop immediately, with no cancellation fee. This is the plan to use for short-lived projects and load tests.

**Bare metal: prepaid by the month.** Releasing a bare metal server does not stop billing the way deleting a VM does. Charges follow the monthly term. Plan the term, not the hour.

**Per-second or per-hour?** The price page says Elastic Compute is billed by the second. Zenlayer's documentation centre describes VM billing as two modes: subscription (prepay 1, 3, 6 or 12 months) and pay-as-you-go (charged hourly in arrears). The two pages may cover different products or simply be out of sync. For a cost model, assume the console invoice is authoritative and check which mode your order uses.

**Payment methods.** Credit card, Alipay, Google Pay, Klarna, ACH and USDC through Stripe. Wire transfer works but offline transfers can take up to two days to clear. Payments top up a console balance, and usage draws down from it, so the first invoice is usually a top-up rather than an exact charge.

👉 [Create the account first so the 30% discount binds to it](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

## Where you can actually deploy

Zenlayer lists **59 locations** available to resellers and customers, and they are not all equal:

- **23 locations deploy self-serve** from the plan page. Examples include Hanoi, Ho Chi Minh City, Hong Kong, Jakarta, Kuala Lumpur, Manila, Mumbai, Singapore, Frankfurt, Istanbul, Marseille, Riyadh, Bogotá, Buenos Aires, Dallas, Lima, Miami, Santiago and Washington D.C.
- **34 more run on the Virtual Machine platform and require activation on request.** That list includes Tokyo, Seoul, Sydney, London, Paris and New York.

If your target city is on the second list, you cannot sign up and launch in the next five minutes; you need the region enabled for your account first. Check this before you build a deployment plan around Tokyo or London.

The product page frames the VM footprint as "20+ countries and 25+ cities," which is the deployable-VM view rather than the full 59-location count. A third-party directory puts Zenlayer at 350+ points of presence across 50+ countries, a network-level figure that includes PoPs not sold as compute locations. All three numbers describe real things; none of them substitutes for the other.

Provisioning speed is part of the pitch: Elastic Compute comes up in about 30 seconds, and in-stock bare metal in minutes, including in harder-to-serve regions. Bare metal stock varies by city, so only sizes actually available there appear in the order flow.

## GPU and larger configurations

Zenlayer's official pricing and product pages confirm NVIDIA GPUs "in select regions" but publish no GPU model list, memory sizes, availability by city, or price. Anything more specific than that has to come from the console or a sales conversation.

The one external data point worth noting: a third-party comparison site tracking Zenlayer as of **December 1, 2026** lists a **T4 at $0.56/GPU/hr on demand**, with quarterly billing for GPU resources rather than multi-year commitments. That is the site's data, not Zenlayer's published rate, and it should be verified in the console before you budget against it.

For CPU instances the ceiling is higher than the price page suggests: general-purpose and memory-optimized shapes up to **64 vCPU**, latest-generation AMD CPUs, all-NVMe storage, up to 16 data disks per instance and up to 10 Gbps NICs depending on size. Networking is the other differentiator: a Global VPC spans regions as one private network with no peering, riding Zenlayer's 150+ Tbps Tier-1 backbone instead of the public internet. BYOIP and BYOASN are supported. Automation covers API, CLI, Terraform provider and SDKs including Python, with batch creation of up to 100 instances per call and cloud-init support.

Support terms are published: **99.975%** monthly availability commitment, 24/7 technical support, under **15 minutes** response time, and **95%** of tickets resolved within **4 hours**. A published case study describes a high-traffic access platform running 1,600 Elastic Compute instances across Asia and the Middle East.

## Who Zenlayer fits, and who should look elsewhere

**Good fit:** teams that need compute in Southeast Asia, India, South America, the Middle East or Africa, where the large clouds are thinner or pricier; anyone who wants a single private network across regions without building peering; workloads that need a whole physical machine, Windows Server images (Windows Server, CentOS, Debian, Ubuntu, Rocky and AlmaLinux are supported on bare metal), or per-second VM billing they can switch off.

**Poor fit:** teams that want managed databases, object storage and a full PaaS from one vendor; anyone who needs a published refund policy or free trial before committing (Zenlayer's public pages describe neither); heavy egress users who need rock-bottom outbound pricing, since traffic is billed on top and regional rates are not all published; and anyone whose target city sits on the on-request list and needs it live today.

Compliance deserves a caveat. Third-party directories list SOC 2 and ISO 27001 for Zenlayer, sourced to the company's about page. Neither the scope nor which services and regions are covered is stated, so confirm that with Zenlayer directly if you are buying against an audit requirement.

## FAQ

**Is bandwidth included in the monthly price?** No. Elastic Compute meters public traffic per GB; bare metal adds a committed rate or per-use bandwidth charge. The plan price covers compute, the system disk and one IPv4.

**Can I delete an instance whenever I want?** Yes for Elastic Compute: delete it, billing stops, no cancellation fee. Bare metal is prepaid monthly and releasing it does not refund the term.

**Will the price go up after the first month?** The discounted prices shown are tied to accounts created through the referral page and apply to every order, not just the first. Regional promotions can change, so the effective rate in a given city may move.

**Why is the 32 GB bare metal box listed cheaper than the 16 GB one?** The page does not say. Different regions or chassis are the likely explanation, but treat it as unconfirmed and check the console price for your city.

**How do I pay?** Card, Alipay, Google Pay, Klarna, ACH or USDC through Stripe; wire transfer clears in up to two days. Funds land in a console balance that usage draws from.

**Is there a free trial or a refund policy?** Neither is published on the pricing or product pages. CDN subscriptions are explicitly non-refundable within the current term. Ask sales before prepaying a long bare metal term.

**Can I run Windows?** Bare metal supports Windows Server images. Windows licensing cost is not shown on the public price pages.

## How to choose

Run a small site, an API, a CI runner or a test environment: take the **1 vCPU / 1 GB Elastic Compute at $8.72/mo** and delete it when you are done. The per-second meter makes it the lowest-risk entry point.

Need a whole machine, a Windows image, or predictable single-tenant performance: compare the **4-core / 16 GB at $139.20/mo** against the **4-core / 32 GB at $103.20/mo** in the console for your city, since the list-price anomaly means the bigger box may genuinely be the cheaper order.

Before you pay, confirm three things: whether your target city is one of the 23 self-serve locations, what your monthly egress looks like at the regional rate rather than the US starting price, and that your bare metal order is on a monthly term you can live with.

👉 [Open a Zenlayer account with the 30% discount applied](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)
