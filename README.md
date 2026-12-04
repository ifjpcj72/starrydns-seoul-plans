# StarryDNS Korea VPS: Which of the Four Seoul Plans Fits, Why Korea Gets 100 Mbps While Tokyo Gets 200, and What $10/Month Doesn't Cover

StarryDNS sells four KVM plans in Seoul at **$10, $19, $28 and $40 per month**, all on a 100 Mbps port with between 500 GB and 2,000 GB of monthly traffic. For most readers the answer is the $10 KR-KVM-1GB: the workloads that justify a Korean box (a small site, a bot, a tunnel endpoint, a monitoring node) rarely need more than 1 GB of RAM, and the pricier tiers buy CPU, memory and disk rather than a faster port or a bigger traffic allowance.

Three things decide whether Seoul is the right buy, and none of them appear in the plan table. Korea is the one location where you pay Tokyo or Hong Kong prices for half the port speed and half the traffic. The discount codes that circulate for this provider don't apply to Korea. The refund window is three days and covers your first VPS only.

## Quick pick

> **Light, always-on workload** (a site, a bot, a tunnel endpoint, uptime checks): **KR-KVM-1GB, $10/mo** with 1 vCPU, 1 GB RAM, 20 GB disk and 500 GB of traffic.
>
> **A game server or anything with concurrent players**: **KR-KVM-3GB, $28/mo** with 2 vCPU, 3 GB RAM, 100 GB disk and 1,500 GB. Budget the traffic first: 1,500 GB is roughly 50 GB a day, which a busy server can burn through.
>
> **More RAM without more disk**: KR-KVM-2GB at $19. **4 vCPU and 200 GB of disk on a 100 Mbps port**: KR-KVM-6GB at $40.
>
> 👉 [Check the current Seoul plan prices and stock](https://my.starrydns.com/aff.php?aff=1046)

## All four Seoul plans

| Plan | vCPU / RAM / Disk | Traffic / Port | Price | Order |
| --- | --- | --- | --- | --- |
| KR-KVM-1GB | 1 / 1 GB / 20 GB | 500 GB / 100 Mbps | **$10.00/mo** (HK$77) | [Order KR-KVM-1GB](https://my.starrydns.com/aff.php?aff=1046) |
| KR-KVM-2GB | 2 / 2 GB / 50 GB | 1,000 GB / 100 Mbps | **$19.00/mo** (HK$148) | [Order KR-KVM-2GB](https://my.starrydns.com/aff.php?aff=1046) |
| KR-KVM-3GB | 2 / 3 GB / 100 GB | 1,500 GB / 100 Mbps | **$28.00/mo** (HK$218) | [Order KR-KVM-3GB](https://my.starrydns.com/aff.php?aff=1046) |
| KR-KVM-6GB | 4 / 6 GB / 200 GB | 2,000 GB / 100 Mbps | **$40.00/mo** (HK$310) | [Order KR-KVM-6GB](https://my.starrydns.com/aff.php?aff=1046) |

Prices are listed in US dollars; the cart opens in Hong Kong dollars and can be switched to USD, CNY, EUR or KRW, and billing is supported in USD and HKD. All four plans are monthly. No annual price or annual discount is published, so there is no prepay saving to weigh. Stock moves around, so confirm the plan is available in the cart before you enter payment details rather than trusting a plan list.

KVM virtualisation, full root, your own OS install from the panel, and IPv6 on most plans. The Korea listings don't specify the drive type, so don't plan around an SSD assumption.

## The same $10 buys twice the port and twice the traffic elsewhere

This is the part worth reading twice. StarryDNS uses one price ladder across Hong Kong, Japan, Singapore and Korea, and the Korean configuration is the trimmed version at every tier.

| Location | Entry plan (1 vCPU / 1 GB / 20 GB) | Port / Traffic | Price |
| --- | --- | --- | --- |
| Seoul | 1 vCPU / 1 GB / 20 GB | 100 Mbps / 500 GB | $10.00/mo |
| Hong Kong, Tokyo, Osaka, Singapore | 1 vCPU / 1 GB / 20 GB | 200 Mbps / 1,000 GB | $10.00/mo |
| Los Angeles | 1 vCPU / 1 GB / 30 GB | 1 Gbps / 1,000 GB | $7.50/mo |
| Netherlands | 1 vCPU / 1 GB / 20 GB | 1 Gbps / 1,000 GB | $4.50/mo |

The gap widens as you climb. The $28 tier gets 2,500 GB in Tokyo and 2,000 GB in Hong Kong or Singapore; Seoul gives 1,500 GB. At $40 the Japanese plan carries 3,000 GB against Korea's 2,000 GB. A terabyte a month is not a rounding difference if you're serving media, running game instances with map downloads, or proxying anything sustained.

So the question isn't "is $10 cheap", it's "is Seoul worth giving up 100 Mbps of port and 500 GB of traffic compared with Tokyo at the same price". That answer depends on where your users are. If your players or customers are in Korea, the Seoul box saves a hop and a few milliseconds and the traffic ceiling is the price of admission. If they're spread across East Asia, Tokyo or Osaka gives you more headroom for the same money.

## What the Seoul network actually is

StarryDNS's own datacentre page for Seoul 1 lists a single IP transit carrier, Korea Telecom, and the peering exchange field is empty. Put that next to the other locations and the contrast is obvious: Hong Kong runs PCCW, TATA, NTT and Hurricane Electric with peering at HKIX and Equinix; Tokyo runs NTT, KDDI, IIJ and Softbank with JPIX; Singapore runs PCCW, TATA and Singtel with SGIX; the Netherlands peers at AMS-IX, NL-IX and DE-CIX.

One upstream means one path in and out. If KT has a bad hour on the route you care about, there is no second carrier to fall over to, and no local peering to shortcut traffic that stays inside Korea. That's a normal trade for a budget Seoul box, but it's the kind of detail the plan tables leave out.

You will find Korean VPS listings elsewhere promising "three-network direct" routing or a "native IP". Nothing on StarryDNS's own Seoul page backs either claim, and the only carrier it names is KT. Treat the 100 Mbps port and the single upstream as the known quantities. Buy the cheapest plan, test the latency from your actual users' networks during the three-day refund window, and decide from your own measurements.

## Discount codes skip Korea, so budget the list price

The codes that circulate for this provider cover Hong Kong, Singapore and Japan. A third-party review page lists **WHT30** (30% off, recurring for the life of the service, Hong Kong/Singapore/Japan KVM VPS) and **AQB50** (50% off special VPS plans in those same three locations), plus 25% recurring on Netherlands KVM if you ask support. Korea is not in any of them.

Codes like these change without notice, and this one comes from a review page rather than an official promotion page, so confirm it in the cart before paying. Assume it won't work and you won't be disappointed.

The arithmetic matters. Seoul at list price is **$10 × 12 = $120 a year**. A Tokyo or Hong Kong plan at $10 with a 30% recurring code is $7 a month, $84 a year, with double the traffic and 200 Mbps instead of 100. If your users aren't specifically in Korea, that comparison should be the deciding factor.

👉 [See what the Seoul plans cost today before you compare](https://my.starrydns.com/aff.php?aff=1046)

## Six things that decide whether you keep the box

**1. The refund is three days and covers one VPS.** The money-back guarantee applies to your first VPS only. Past three days you're looking at a pro-rata refund for unused days, minus 10% and payment processing fees. If you exhaust the traffic allowance, or get suspended for a terms violation, there's no refund at all. Three days is enough to run a latency test and a disk benchmark. It is not enough to migrate a live service, so plan the test before you order, not after.

**2. StarryDNS doesn't back up your VPS.** Unless your service agreement says otherwise, backups are your job and they should sit on a different provider. This is standard for the price bracket and still catches people out.

**3. Sign-up assumes a home connection.** The terms require registration from a residential broadband network, one account per customer, and the process combines automated checks with manual review. A high risk score can mean a request for identification documents. Provisioning happens after the order and payment are verified, which typically takes up to 24 hours. If you need a box in the next hour, that day matters.

**4. Public proxies, Tor, mining and scanning are banned.** The acceptable use policy prohibits public proxies, public P2P, Tor relay or exit nodes, cryptocurrency mining, spam and network scanning, with a 24-hour response requirement on abuse complaints. A lot of people buy a Seoul VPS for cross-border networking, and the line here is between a private tunnel you use yourself and a proxy service you offer to others. The second one gets you suspended.

**5. A DDoS gets your IP null-routed for 24 hours.** The IP is pulled rather than scrubbed, so an attack takes you offline for a day. If your project attracts attention, that's a real outage, not a mitigation.

**6. Shared plans come with a fair-use clause.** You can't peg the CPU or the port continuously unless the plan is explicitly dedicated. Upgrades are available at any time with minimal downtime, and custom configurations go through support.

Two billing details to know before you're late: invoices go out 10 days before the due date and service is suspended when they aren't paid, and a chargeback means immediate suspension plus a possible entry in FraudRecord. Cancellation is self-service in the client area, either immediate (taking effect at 23:00 Hong Kong time that day) or at the end of the term, and cancelled data is deleted and the IP returned to the pool. The advertised SLA is 99%.

One more thing worth knowing before you hand over documents: the site doesn't publish its registered company name, number or address, and the terms of service page carries a December 2020 date. A Hong Kong phone number, an email address and a ticket queue are the contact channels. None of that makes it a bad buy, but it tells you how much paperwork you should expect if something goes wrong.

👉 [Start with the $10 Seoul plan and test it inside the refund window](https://my.starrydns.com/aff.php?aff=1046)

## Who should rent a Seoul box, and who should book Tokyo instead

Take Seoul when your audience or your players are in Korea and the extra hop through Tokyo costs you something you can measure. Take the 1 GB plan for a single lightweight service with predictable traffic, and take the 3 GB plan when real users connect at the same time. The 2 GB tier is the awkward middle: it doubles RAM and disk but only doubles traffic to 1,000 GB, and the 3 GB plan adds another 500 GB for $9 more.

Skip Seoul, and the whole question of which tier, if any of these apply:

- **You need throughput more than geography.** Tokyo, Osaka, Hong Kong and Singapore all give 200 Mbps and 1,000 GB at the $10 entry point, and Japan goes to 2,500 GB at $28.
- **You want the cheapest box on the ladder.** The Netherlands starts at $4.50 with a 1 Gbps port, and Los Angeles starts at $7.50 with 1 Gbps.
- **You need managed hosting, cPanel, or a one-click WordPress stack.** This is unmanaged KVM with root access and nothing on top.
- **Your users are in North America or Europe.** Seoul is the wrong side of the world for them, and the price buys you nothing.

## Questions people ask before ordering

**How fast is the Seoul port?**
100 Mbps, the lowest of StarryDNS's seven locations. Hong Kong, Tokyo, Osaka and Singapore are listed at 200 Mbps, Los Angeles and the Netherlands at 1 Gbps.

**What happens if I go over the traffic allowance?**
No overage pricing is published for these plans, so ask support before you buy rather than assuming a soft cap. If your project is anywhere near 500 GB a month, price the 2 GB tier from the start.

**Can I get a refund if it doesn't work out?**
Three days from order, first VPS only. After that it's a pro-rata refund on unused days minus 10% and processing fees, and nothing if the traffic is used up or the service was suspended for abuse.

**Which payment methods work?**
PayPal, credit cards processed through PayPal or Stripe, and bank transfer with the fees on your side. A third-party review also lists Alipay; StarryDNS's own order pages we looked at list the first three, so check the cart if Alipay is how you need to pay.

**Do I need to order during business hours?**
No, but plan for up to 24 hours of verification before deployment, particularly on a new account.

Two things to confirm at checkout, whatever you decide: that the plan you want is actually in stock, and whether any code you found still applies to your chosen location. Then run your own latency test from a Korean network in the first three days, because that measurement is worth more than any plan table, including this one.

👉 [Compare the four Seoul plans and pick your tier](https://my.starrydns.com/aff.php?aff=1046)
