# chicagovps lowendtalk: What Do the Reviews Say, Which Cloud VPS Plan Is Worth Buying, and What Happens When a Disk Fails? (Full Plan Table and Pricing)

If you searched "chicagovps lowendtalk", you probably already suspect the answer. The LowEndTalk record on ChicagoVPS is mostly negative, and nearly all of the criticism focuses on two things: support replies that arrive late or contradict the facts, and data people assumed was backed up. The hardware rarely gets blamed. One 2014 review of a $25-per-six-months VPS (Xeon E3-1240 V2, 4 cores, 2GB RAM) called it one of the fastest machines that customer owned.

Current pricing is lower than most of those old threads would lead you to expect: the standard Cloud VPS line starts at $3.95/mo for 1GB, and the 2GB tier is $6.95/mo.

> **Quick pick:** the **2GB Cloud VPS at $6.95/mo** (2 vCPU, 50GB SSD, 1Gbps unmetered bandwidth) is the tier that covers a small site, a control panel, or a Docker lab without paying for RAM you won't use. Running a single lightweight service? The 1GB at $3.95/mo is enough. 👉 [Check the current Cloud VPS lineup and prices](https://billing.chicagovps.net/aff.php?aff=2638)

One caveat before anything else. The detailed first-hand accounts in the community stop in **January 2020**. Nothing with ticket-level detail from later years was available, so read the support section below as a documented pattern rather than a description of this month's queue.

## The Cloud VPS lineup, tier by tier

Prices are in USD as listed in the billing system, and the cart shows starting prices, so what you actually pay depends on the billing term you choose at checkout.

| Plan | vCPU / RAM | SSD | Bandwidth | Listed from | Order |
| --- | --- | --- | --- | --- | --- |
| 1GB RAM | 1 vCPU / 1GB | 25GB | 1Gbps unmetered | $3.95/mo | [ Order the 1GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| 2GB RAM | 2 vCPU / 2GB | 50GB | 1Gbps unmetered | $6.95/mo | [ Order the 2GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| 2GB RAM Summer Special | 1 vCPU / 2GB | 20GB | 20TB on 1Gbps | $1.50/mo | [ Order the special](https://billing.chicagovps.net/aff.php?aff=2638) |
| 4GB RAM | 3 vCPU / 4GB | 100GB | 1Gbps unmetered | $13.95/mo | [ Order the 4GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| 8GB RAM | 4 vCPU / 8GB | 165GB | 1Gbps unmetered | $24.95/mo | [ Order the 8GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| 12GB RAM | 6 vCPU / 12GB | 200GB | 20TB on 1Gbps | $39.00/mo | [ Order the 12GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| 16GB RAM | 8 CPU / 16GB | 330GB | 20TB on 1Gbps | $45.00/mo | [ Order the 16GB](https://billing.chicagovps.net/aff.php?aff=2638) |

Three details in that table matter more than the headline prices.

The bandwidth column switches meaning halfway down. The four smaller tiers advertise 1Gbps unmetered; the 12GB and 16GB tiers replace that with a 20TB monthly allowance. If you're serving media or pushing large files, you're moving into a capped plan at the top of the range.

The **Summer Special at $1.50/mo** buys you 2GB of RAM for a quarter of the $6.95 price, but it halves everything else: 1 vCPU instead of 2, 20GB instead of 50GB, a 20TB cap instead of unmetered. A listing still labelled "Summer" is worth reading twice in December. The cart shows a starting price, not a renewal rate, so confirm the term and the second invoice before you commit.

Every tier is self-managed. Nothing in the lineup includes a managed service, a control panel licence, or a backup you can restore from on request, which is the part the next few sections are about.

## The shared hosting plans on the same billing system

ChicagoVPS also sells shared and WordPress hosting, and those prices were checked in September 2026. They sit on the same account and the same invoice as the VPS line.

| Plan | Disk | Sites / databases | Listed price | Order |
| --- | --- | --- | --- | --- |
| WordPress Shared 10GB | 10GB | 1 domain | $2.95/mo | [ Order WordPress 10GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| WordPress Shared 50GB | 50GB | 20 domains | $8.95/mo | [ Order WordPress 50GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| WordPress Shared 100GB | 100GB | Unlimited domains | $14.95/mo | [ Order WordPress 100GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| Beginner | 20GB | 1 domain, 1 database | $3.95/mo | [ Order Beginner](https://billing.chicagovps.net/aff.php?aff=2638) |
| Standard | 100GB | Unlimited domains and databases | $7.95/mo | [ Order Standard](https://billing.chicagovps.net/aff.php?aff=2638) |
| Advanced | Unmetered disk | Unlimited domains and databases | $9.95/mo | [ Order Advanced](https://billing.chicagovps.net/aff.php?aff=2638) |

If you came here from LowEndTalk, this table probably isn't for you. It's here so you know the $2.95 in the marketing isn't a VPS price: it's a single WordPress site with 10GB of disk. The cheapest way to get root on a ChicagoVPS machine is the $3.95 Cloud VPS, and the cheapest listing anywhere on the account is the $1.50 seasonal special.

## What LowEndTalk actually says about support

The most detailed account is a 2024 thread titled "7 year review of ChicagoVPS", written by someone who had been a customer since mid-2013, running multiple VPS and a couple of dedicated servers, including a DNS cluster and cPanel hosting boxes. The summary line is blunt: "Their service is average, their support is *horrible* and getting worse. They **lie** in their sales promises and support."

The specifics behind that verdict are worth reading, because they describe a support process rather than a single bad day. Tickets slowed to "painfully slow" once you got past the automated acknowledgement. Replies fell into three templates: your server is sending spam, your server is being attacked, or there was a hardware failure underneath. No logs, no evidence, and no explanation of what was actually checked. Every new reply required re-explaining the setup from scratch.

Threads from 2012 through 2014 describe the same loop in less detail: a cheap box goes down, the panel's boot button does nothing, and support stays quiet for days. Those older posts survive as short summaries rather than full write-ups, so treat them as evidence of a recurring complaint rather than as quotable testimony.

## The January 2020 ticket that explains the reputation

This is the case to read if you're deciding whether to trust the company with anything important. It's documented with dates, and the customer offered to show the ticket to any forum admin who wanted to verify it.

**24 January 2020.** The server stops answering ping, HTTP and SSH. A reboot from the control panel changes nothing. Support replies that a large volume of email was detected from the IP, the machine "appears to have been used to send SPAM", and the source IP has been null-routed for up to 48 hours. The customer asks them to block port 25 instead and let him investigate. The null route is removed. The server is still completely unreachable. "Almost half a day without service."

**25 January.** Support: "One the drives in your RAID 0 array has failed leaving the data unrecoverable." The customer quotes ChicagoVPS's own Dedicated Servers page back at them: "As an extra layer of protection we have implemented daily backups so we are always prepared," and asks for the fastest route to restore from the last backup, whether by replacing the drive or moving to another server.

**27 January.** Support: "We do not provide backups on self-managed services, especially bare-metal as we have no access to the disk." They add that the web designer will be told to edit the site.

The ticket was closed automatically. No solution was given. The server stayed down. By the time support confirmed the drive failure, the customer had already migrated the service elsewhere, because he assumed that would be faster than waiting for an answer. His stated point wasn't the failed drive. It was the roughly 24 hours of explanations that didn't hold together: a spam null route, then a dead RAID 0 array, then no backups at all.

## Seven years earlier, the same shape

A 2013 review, from a customer who had been with the company since 2011 and ran three VPS for different clients, describes an earlier version of the same failure mode. The first SolusVM outage in November 2012 was forgiven. The main complaint then was silence during the outage, and the writer argued that hourly updates, even ones that only said "we are still working on it", would have gone a long way.

The second outage is where the pattern shows. Updates promised restoration within 24 hours or "today", and the deadline kept moving. The company said Chicago-based VPS had backups; the writer says "in reality they don't have a backup for multiple nodes". Affected customers were told they would "receive compensation", and he never heard anything further about it.

His conclusion has aged well: "If you are looking for one of the cheapest VPS providers with limited support they are OK. If you are running any type of business web site you should look to a better provider." He also added the line that applies to every host, not just this one: make your own backups.

Two outages, seven years apart, with the same ingredients. Optimistic recovery estimates, a backup claim that didn't survive contact with the support desk, and a ticket that ended without a fix.

## 2015: the acquisition that changed the support desk

ChicagoVPS was acquired in 2015 by its primary supplier, VSNX (ColoCrossing). The long-term customer quoted above dates the change in support quality to exactly that point: staff attitude and product knowledge shifted, response times stretched out, and simple requests started needing paragraph-long explanations. No verified information on ownership after 2015 was available, so don't assume the current parent company is the same one.

## What "self-managed" costs you in practice

The current position on backups, as described in a 2026 review of the service, is that the backups ChicagoVPS takes internally exist for disaster recovery and cannot be used to restore a database you deleted or an OS you broke. Customers who want restores buy an add-on: $2/mo for manual snapshots with one backup retained and up to three per month, $5/mo for weekly incrementals, or $10/mo for daily incrementals with three-day retention.

Put those numbers next to the plan prices. A 2GB Cloud VPS at $6.95/mo plus daily backups is $16.95/mo. The safety net costs more than the server it protects. Three-day retention also means a corrupted table you notice on day four is gone either way.

Bandwidth deserves the same scrutiny. The same review notes that exhausting a plan's monthly allowance gets the instance suspended automatically rather than throttled. On the 12GB and 16GB tiers that ceiling is 20TB, and on the seasonal special it's 20TB as well. Monitor usage through the panel if you're anywhere near it, because the failure mode is downtime, not a slower month.

This also resolves the contradiction from 2020, at least on paper. The website said daily backups; support said none. The current wording says backups exist but aren't yours to restore from. That's a more honest position, and it still means the backup you rely on has to be one you control.

## Who this fits, and who it doesn't

It fits throwaway work. A second DNS resolver, a build runner, a staging box, a lab you can rebuild from a script in ten minutes. The test is simple: if the box vanished right now, would you lose an afternoon or a client?

It doesn't fit client sites, stores, mail servers, or anything where losing a week of data ends a relationship. The hardware isn't the weak point at this price. The failure path is. The record above ends with an auto-closed ticket, an unrecoverable array, and a website that promised backups it wouldn't restore.

The middle ground is buying the box anyway and removing the risk yourself: run your own snapshots to object storage, keep the ticket history, and treat support as best-effort. Plenty of people do exactly that at this price point, and the 2014 reviewer who called his VPS one of the quickest he owned was doing it too.

## Before you pay

1. Pick the tier by RAM ceiling, not by price. Measure what your workload actually uses before jumping from 2GB to 4GB, since that step doubles the monthly cost.
2. Check the billing term behind the "from" price on the invoice, including what the second invoice looks like. Seasonal listings don't advertise renewal rates.
3. Decide your backup plan before you order, either the $10/mo daily add-on or your own off-site routine.
4. Confirm the bandwidth terms for your tier: unmetered on the small plans, 20TB on the larger ones and the special.
5. Keep every ticket. The 2020 case was verifiable only because the customer saved the dates and the exact replies.

## FAQ

**Is ChicagoVPS still owned by ColoCrossing?**
In 2015 the company was acquired by its primary supplier, VSNX (ColoCrossing), and customers noticed the support change immediately. Nothing verified covers ownership after that date, so the 2015 fact is the only one worth repeating.

**Does ChicagoVPS provide backups?**
Read the plan page carefully. The company's stated position in 2026 is that internal backups are for disaster recovery only, with restores sold as an add-on starting at $2/mo. In 2020 a customer was told flatly that self-managed and bare-metal services get no backups at all, while the website advertised daily backups. Assume you are responsible for your own copies either way.

**What's the cheapest Cloud VPS?**
$3.95/mo for 1 vCPU, 1GB RAM and 25GB SSD. The seasonal 2GB listing at $1.50/mo is cheaper per gigabyte of RAM if it's still orderable, at the cost of half the CPU and half the disk.

**Is there a free plan or trial?**
No free plan is listed on the billing system. The lowest paid entry points are the $2.95/mo WordPress Shared plan and the $3.95/mo 1GB Cloud VPS, with the $1.50 seasonal special undercutting both while it lasts.

**Are these prices current?**
The Cloud VPS figures come from the billing system's cart, which shows starting prices rather than final invoices, and the shared hosting figures were checked in September 2026. Verify the term and total at checkout before paying.

Pick by RAM: 1GB at $3.95/mo if you're running one service, the 2GB at $6.95/mo once a panel or a couple of containers are involved, and 4GB or more only after you've measured. Then confirm two numbers before checkout, the billing term behind the "from" price and whether a backup add-on is in the cart. 👉 [Start with the 1GB Cloud VPS at $3.95/mo](https://billing.chicagovps.net/aff.php?aff=2638)
