# CloudServer LowEndBox deals: is the $11.99/year 1GB VPS enough, what do 2GB and 4GB add, and should you pick LA or NY? (full plan table, renewal caveats)

CloudServer's Black Friday page lists three annual VPS plans: 1GB at **$11.99/year**, 2GB at **$25.99/year** and 4GB at **$44.99/year**, in Los Angeles and New York only. The "dollar a month" in the LowEndBox headline is the smallest tier, and the arithmetic holds: $11.99 ÷ 12 = $1.00. Below is what each step up actually buys, how the annual deals compare with CloudServer's own monthly rates, where the two locations sit, and three things the promo page doesn't spell out.

> **Quick pick.** A single small site, a control panel, a VPN endpoint or an uptime monitor: 1GB at $11.99/year. A WordPress install with a database, or two or three containers: 2GB at $25.99. Buy the 4GB only when RAM is what runs out, because the core count doesn't move past two. 👉 [See the three Black Friday plans and the checkout price](https://cloudserver.net/billing/aff.php?aff=344)

## The three Black Friday plans side by side

| Plan | vCPU / RAM / SSD | Bandwidth | Annual price | ≈ Per month | Order |
| --- | --- | --- | --- | --- | --- |
| 1GB VPS (BF 2026) | 1 vCPU / 1GB / 20GB SSD | 5TB | **$11.99/yr** | $1.00 | [ Order the 1GB annual plan](https://cloudserver.net/billing/aff.php?aff=344) |
| 2GB VPS (BF 2026) | 2 vCPU / 2GB / 30GB SSD | 10TB | **$25.99/yr** | $2.17 | [ Order the 2GB annual plan](https://cloudserver.net/billing/aff.php?aff=344) |
| 4GB VPS (BF 2026) | 2 vCPU / 4GB / 50GB SSD | 15TB | **$44.99/yr** | $3.75 | [ Order the 4GB annual plan](https://cloudserver.net/billing/aff.php?aff=344) |

Each plan includes one IPv4 address, and the storage is described as SSD RAID-10. The prices and specs above are the ones the promotion lists; the order page is the only place that shows the final figure with taxes and any add-ons, so treat the table as a starting point rather than a quote.

The promo post went up on 28 November 2026 and carries no end date. Whether it is still running when you read this is something only the cart will tell you.

## What the same specs cost at CloudServer's monthly rates

The Black Friday tiers are separate SKUs from the regular Linux KVM line, and the regular line is priced monthly. That comparison is where the discount becomes concrete.

| Plan | vCPU / RAM / SSD | Bandwidth | Monthly price | Order |
| --- | --- | --- | --- | --- |
| 1GB | 1 vCPU / 1GB / 25GB SSD | 5TB | $4.00/mo | [ Check the monthly 1GB plan](https://cloudserver.net/billing/aff.php?aff=344) |
| 2GB | 1 vCPU / 2GB / 50GB SSD | 5TB | $8.00/mo | [ Check the monthly 2GB plan](https://cloudserver.net/billing/aff.php?aff=344) |
| 3GB | 1 vCPU / 3GB / 60GB SSD | 5TB | $12.00/mo | [ Check the monthly 3GB plan](https://cloudserver.net/billing/aff.php?aff=344) |
| 4GB | 2 vCPU / 4GB / 75GB SSD | 5TB | $15.00/mo | [ Check the monthly 4GB plan](https://cloudserver.net/billing/aff.php?aff=344) |
| 8GB | 4 vCPU / 8GB / 150GB SSD | 10TB | $30.00/mo | [ Check the monthly 8GB plan](https://cloudserver.net/billing/aff.php?aff=344) |
| 4GB Holiday Deal (featured) | 2 vCPU / 4GB / 75GB SSD | 5TB | $7.50/mo | [ Check the featured 4GB deal](https://cloudserver.net/billing/aff.php?aff=344) |

The monthly list also shows 1Gbps port speeds, one IPv4 per plan and no long-term contract.

Run the numbers against the annual deals and the gap is large. A year of the monthly 1GB at $4.00/mo is $48; the Black Friday 1GB is $11.99 for the year, about a quarter of that, with 5GB less disk. A year of the monthly 4GB at $15.00/mo is $180 against $44.99 for the annual 4GB, which also gets 10TB more transfer but 25GB less disk. The trade is consistent: the promo plans hand you more cores and bandwidth on the 2GB and 4GB tiers and take disk away.

If you want a middle option, the 3GB monthly at $12.00/mo has no annual counterpart, and the featured 4GB deal at $7.50/mo sits between the promo 4GB and the standard rate. Neither is annual, so neither gets you the $1-a-month floor.

## What each step up actually buys

Going from 1GB to 2GB costs **$14.00 more per year**, a 117% increase. What arrives for that: a second vCPU, another gigabyte of RAM, 10GB more SSD and 5TB more transfer. The core count doubling matters more than the RAM for anything that runs a database alongside a web server, because MySQL and PHP competing for one core is where cheap VPS setups start to feel slow.

Going from 2GB to 4GB costs **$19.00 more per year**, 73% up. This time the vCPU count stays at two. You get 2GB more RAM, 20GB more SSD and 5TB more transfer, and nothing else. That is the single most useful fact in this whole lineup: the 4GB is a memory upgrade, not a compute upgrade.

Bandwidth per dollar runs the other way. The 1GB returns roughly 417GB of transfer per dollar spent, the 2GB about 385GB, the 4GB about 333GB. Smaller tiers are better value per terabyte, larger tiers are better value per gigabyte of RAM. Pick the axis you actually need.

## Los Angeles or New York?

Those are the only two locations the promotion names, so anyone serving Europe or Asia should ping before paying rather than after. CloudServer publishes a test IPv4 for each site: 23.94.112.150 for Los Angeles and 192.210.233.227 for New York, plus a looking glass for both networks. A ten-second ping from your own connection, and from a monitoring node near your visitors, tells you more than any benchmark chart.

The host nodes behind these plans are listed as dual Intel Xeon E5 CPUs, 256GB of RAM, four 3.84TB drives in software RAID10 and a 10Gbps uplink. The drive type is given as "SSD or NVMe", so which one your VPS lands on depends on the node; do not order expecting NVMe and then feel cheated when `lsblk` shows SATA. Plan-level port speed is 1Gbps on the monthly Linux line, and the Black Friday listings don't state a port speed at all, so the 10Gbps figure describes the host uplink and not your slice of it.

Storage is RAID-10, which protects against a single drive failure but is not a backup. CloudServer's terms put backup responsibility on the customer.

## How the deals compare with other Black Friday VPS offers

Other providers ran promotions in the same window. These are the verified numbers, listed for context only.

| Provider | Plan | Specs | Price |
| --- | --- | --- | --- |
| Servitro | 1GB | 1 vCPU / 10GB NVMe / 1TB transfer / 1Gbps | $12/year |
| RackNerd | KVM VPS | entry configurations | from $15.98/year |
| Godlike.Host | 2GB KVM | EPYC platform | $1.83/mo first year, $3.67/mo after |
| Clouvider | VPS.2 | 1 vCPU / 2GB / 50GB NVMe / 5TB monthly / 10Gbps / 1 IPv4 + /48 IPv6 / KVM, 11 locations | £18.48 first year, renews at £36.96/year |

Read across the 1GB row: Servitro charges $12 a year for the same money and gives you NVMe and a tenth of the transfer. CloudServer's 5TB is the reason to pick it, and the 20GB of SSD against Servitro's 10GB is a smaller edge than the raw numbers suggest once you account for RAID-10 overhead.

The 2GB row is where the decision gets interesting. Godlike.Host's first-year rate of $1.83/mo works out to roughly $22 for twelve months, close to CloudServer's $25.99, and its renewal at $3.67/mo is published. Clouvider's £18.48 first year buys 50GB of NVMe, IPv6 and a choice of eleven cities, and its £36.96 renewal is also published. CloudServer's 2GB counters with 10TB of monthly transfer, double Clouvider's 5TB, and no renewal figure at all. Sterling and dollars aren't converted here because no exchange rate is part of these offers.

If location is the constraint, CloudServer loses outright: two US sites against Clouvider's eleven. If monthly transfer is the constraint, it wins on the 2GB and 4GB tiers.

## Three things to confirm before you pay

**The renewal price.** The promo page lists a single annual figure and nothing about year two. CloudServer's terms say services renew automatically unless you cancel through the client portal first, which means the second invoice arrives whether or not you remembered. Put the plan in the cart and read the renewal line before entering payment details. 👉 [Open the plan list and check the renewal amount at checkout](https://cloudserver.net/billing/aff.php?aff=344)

**The refund position.** There is no published money-back window. The terms state that payments for activated services, renewals, setup fees, licences and IP addresses are non-refundable unless a specific refund policy is published or agreed in writing, and that credits or refunds are granted at CloudServer's discretion. Assume the $11.99 is gone once the VPS is provisioned, and test the network with the free ping IPs first.

**Windows, if you need it.** CloudServer describes itself as offering both Linux and Windows VPS, and a Windows KVM 4GB plan appears in third-party tracking at $16.00/mo with Remote Desktop access and administrator rights. The Windows licence cost isn't broken out in that listing, so ask support what the total is before ordering. Support itself is self-managed: the help desk covers platform access, billing, provisioning and infrastructure, not administration of your OS or applications.

## Which plan fits your workload

A static site, a control panel, a WireGuard endpoint, an uptime monitor or a staging box: the 1GB at $11.99/year. It is the cheapest thing in the lineup and the transfer allowance is generous enough for a small site with room to spare.

WordPress with a database, a Docker host running two or three containers, or a small app with a background worker: the 2GB at $25.99. The second core is the part you'll notice, and $14 a year is a small price for it.

A Java service, a game server, a CI runner or anything with a JVM heap: the 4GB at $44.99, with the caveat that you still get two cores. If your bottleneck is CPU rather than RAM, the Black Friday lineup has nothing for you; the monthly 8GB at $30.00/mo with four vCPU is the next rung up and costs considerably more.

Skip the whole thing if you need a European or Asian location, IPv6, or a guaranteed refund window. None of those are on offer here.

For everyone else, the sensible order is: ping both test IPs, put the 1GB or 2GB in the cart, read the renewal line, then pay. 👉 [Start with the Black Friday plan list on CloudServer's billing page](https://cloudserver.net/billing/aff.php?aff=344)
