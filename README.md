# ShopEase — Week 4: Cost Estimation and Optimization

What the Week 3 architecture actually costs, what can be cut from that bill, and how the same shop
would be priced on Azure.

**Year 4 submission of the cloud computing internship.** Architecture: [ShopEase-AWS-Cloud-Architecture](https://github.com/jasminecilviya/ShopEase-AWS-Cloud-Architecture).

| Estimate | Region | Monthly | 12 months |
|---|---|---|---|
| **AWS** | Asia Pacific (Mumbai), `ap-south-1` | **$263.72** | $3,164.64 |
| **Azure** | Central India | **$534.03** | $6,408.36 |
| **AWS after the three largest savings** | `ap-south-1` | **$146.06** | $1,752.72 |

List prices, on-demand, no commitments, 730 hours a month, priced 20 December 2026 in the AWS and
Azure Pricing Calculators. The saved AWS estimate is read-only:
<https://calculator.aws/#/estimate?id=bba45fbf4c2698ea89fc6391e77386fdfb179efc>

- **Submission write-up:** [`Week4_Cost_Estimation.docx`](Week4_Cost_Estimation.docx) — the AWS estimate, five cost measures, the owner's benefits-and-risks note, the Azure comparison, all twelve figures and the rate checks.
- **AWS, line by line:** [docs/cost-estimate.md](docs/cost-estimate.md)
- **The same shop on Azure:** [docs/cost-estimate-azure.md](docs/cost-estimate-azure.md)
- **Five ways to cut the bill:** [docs/cost-optimisation.md](docs/cost-optimisation.md)
- **One page for the shop owner:** [docs/cloud-for-a-small-business.md](docs/cloud-for-a-small-business.md)

![AWS Pricing Calculator — monthly estimate summary: 263.72 USD, 3,164.64 USD over 12 months](assets/week4/aws-01-estimate-summary.png)

---

## 1. The architecture being priced

![ShopEase AWS architecture from Week 3](assets/architecture-week3.png)

One Region (Mumbai), two Availability Zones. An Application Load Balancer in front of three
`t3.small` instances in an Auto Scaling group, Amazon RDS for MySQL as the only stateful
component, S3 for product images and invoice PDFs, AWS Backup for the vault, and two NAT gateways —
one per AZ — for outbound traffic from the private subnets. The Week 4 estimate prices exactly
these services, nothing more: no CloudFront, no WAF, no second Region.

## 2. The AWS bill, in five lines

| Group | Service and configuration | Monthly | Share |
|---|---|---|---|
| Network | 2 NAT gateways (50 GB processed) + 50 GB internet egress | **$92.96** | 35.2% |
| Data | RDS for MySQL, `db.t4g.medium`, Single-AZ, 100 GiB gp3 | **$74.42** | 28.2% |
| Compute | 3 × `t3.small`, Linux, 730 h, 20 GiB gp3 each | **$49.06** | 18.6% |
| Edge | 1 Application Load Balancer, 730 h, 5 GB/h processed | **$46.65** | 17.7% |
| Storage | S3 Standard, 20 GB, 10k PUT + 200k GET | **$0.63** | 0.2% |
| **Total** | | **$263.72** | |

The shape of that table is the finding: **the egress path and the database are ~63% of the bill,
while the web tier that everyone worries about scaling is under a fifth.** So the cheap wins are
in the NAT path, the database size and commitments — not in removing servers.

## 3. Five ways to cut it

| # | Measure | Monthly saving |
|---|---|---|
| 1 | 1-year Compute Savings Plan + RDS Reserved Instance on the baseline | ≈ $33.78 |
| 2 | S3 gateway endpoint, then one NAT gateway instead of two | ≈ $46.67 |
| 3 | `db.t4g.small` + 50 GiB gp3 instead of `db.t4g.medium` + 100 GiB | ≈ $37.21 |
| 4 | Graviton `t4g` instances, Spot for interruptible batch work | ≈ $9–18 |
| 5 | Off-hours schedule for non-prod, budgets, tags, S3 lifecycle rules | 20–70% of dev spend |

Measures 1–3 take $263.72 down to **$146.06** without removing anything from the design:

```
263.72  current
 −33.78  commitments on the baseline
 −46.67  one NAT gateway + S3 gateway endpoint
 −37.21  db.t4g.small with 50 GiB
=146.06  (about 45% lower)
```

One caveat stated in both the doc and the report: measures 1 and 3 overlap. The $21.57 reservation
saving assumes `db.t4g.medium`; after right-sizing to `db.t4g.small` the same discount is worth
about half that, so the realistic combined figure is nearer $10–11 than $21.57.

## 4. AWS against Azure

| Component | AWS, Mumbai | Azure, Central India | Difference |
|---|---|---|---|
| Compute (3 servers) | $49.06 | $98.11 | Azure +$49.05 |
| Load balancing (L7) | $46.65 | $210.24 | Azure +$163.59 |
| Managed MySQL | $74.42 | $189.03 | Azure +$114.61 |
| Object storage (20 GB) | $0.63 | $1.55 | Azure +$0.92 |
| Egress path | $92.96 | $35.10 | AWS +$57.86 |
| **Total** | **$263.72** | **$534.03** | Azure ≈ 2.0× |

Azure is about **51% more expensive** for this exact shape, but the gap is not a verdict on the
cloud — it sits in two configuration choices. Application Gateway Standard v2 charges $204.40/month
in fixed gateway hours before routing a byte; the managed MySQL tier bought (`D2ds v4`, 8 GiB) is
nearly three times the hourly rate of `db.t4g.medium`. Swap to an L4 Azure Load Balancer and a
Burstable B2s database and the same workload lands near **$192/month**, below the AWS figure. The
architecture is portable; the service tier is what is actually being chosen.

## 5. What the twelve screenshots show

Six per cloud, each showing the region and the calculator's own figure.

| AWS | Azure |
|---|---|
| [Summary](assets/week4/aws-01-estimate-summary.png) — $263.72 total, five group subtotals | [Summary](assets/week4/azure-01-estimate-summary.png) — $534.03, five lines |
| [Amazon EC2](assets/week4/aws-02-ec2.png) — 3 × `t3.small`, $49.06 | [Virtual machines](assets/week4/azure-02-virtual-machines.png) — 3 × `B2s`, $98.11 |
| [Elastic Load Balancing](assets/week4/aws-03-load-balancer.png) — ALB, $46.65 | [Application Gateway](assets/week4/azure-03-app-gateway.png) — Standard v2, $210.24 |
| [Amazon RDS for MySQL](assets/week4/aws-04-rds-mysql.png) — `db.t4g.medium`, $74.42 | [Azure Database for MySQL](assets/week4/azure-04-mysql.png) — `D2ds v4`, $189.03 |
| [Amazon S3](assets/week4/aws-05-s3.png) — 20 GB Standard | [Storage account](assets/week4/azure-05-blob-storage.png) — Blob Hot LRS, $1.55 |
| [NAT + data transfer](assets/week4/aws-06-network.png) — $92.96 | [NAT Gateway](assets/week4/azure-06-nat-gateway.png) — 730 h + 50 GB, $35.10 |

One reading note, visible in the AWS screenshots: the shared read-only estimate view renders the
per-service monthly column as `0.00 USD` for the two grouped services (Elastic Load Balancing and
the VPC/NAT gateway) while still counting their cost in the group subtotal. The Edge group totals
$46.65 and the Network group $92.96; those are the numbers that add up to $263.72.

## 6. What the estimates leave out

Both figures are the calculator's total for the services priced, not a complete operating budget.

| Excluded | AWS | Azure |
|---|---|---|
| AWS Backup / Azure Backup (≈50 GB) | ≈ $2.50 | ≈ $1.25 |
| Monitoring (alarms, log ingestion) | ≈ $4.15 | ≈ $4.00 |
| Managed OS disks | included in gp3 | ≈ $4.61 |
| DNS + domain | Route 53 $0.50, domain ~$12/year | not priced |
| Support plan | Business: $100/month minimum or 10% of usage | Standard: $100/month and up |

Adding the small lines: **≈ $271/month on AWS, ≈ $544/month on Azure.**

## 7. Caveats the report states explicitly

- The comparison is **not exactly like for like**: the Azure VMs were sized at 4 GiB and the AWS
  instances at 2 GiB; the database tiers differ in both vCPU and RAM.
- The EC2 line ($49.06) works out to 3 × 730 × $0.0224, which is below the published `t3.small`
  on-demand rate, so the 60 GB of gp3 may not be inside it.
- The $87.36 NAT portion matches two gateways plus ~100 GB processed, so part of the "one NAT"
  saving may already be a double count.
- The ALB was priced at 5 GB/hour processed — about 3,650 GB a month, far above the 50 GB of
  internet transfer assumed elsewhere. Worth reviewing before quoting the bill as final.
- Prices move. **The saved calculator link is the authority**, not these tables; they are the
  arithmetic behind it so the numbers can be checked line by line.

## Repository layout

```
README.md                              this file
Week4_Cost_Estimation.docx             submission write-up, 12 figures, references
docs/cost-estimate.md                  AWS: the bill in five lines, what is excluded, sensitivity
docs/cost-estimate-azure.md            Azure: the same shop, priced and compared side by side
docs/cost-optimisation.md              five measures, $263.72 -> $146.06, with the arithmetic
docs/cloud-for-a-small-business.md     one page for the owner: benefits, costs, two risks
assets/week4/                          twelve calculator screenshots (6 AWS, 6 Azure)
assets/architecture-week3.png          the Week 3 diagram these prices are for
assets/architecture-week3.pdf          same, for printing
assets/architecture-week3.drawio       same, editable source
```

## How the estimates were built

1. **AWS Pricing Calculator** → *Create estimate*, named `ShopEase — Week 4 (Mumbai, ap-south-1)`.
2. Region set to **Asia Pacific (Mumbai)** on every service — the calculator defaults to N. Virginia
   and will silently price the wrong region.
3. Six services added, each in its own group so the bill reads by role: EC2, Elastic Load
   Balancing, RDS for MySQL, S3, VPC NAT gateway, AWS Data Transfer.
4. Quantities entered as *730 hours* or *per month* per the calculator's own labels.
5. *Export / Share* → the read-only link at the top of this file.
6. **Azure Pricing Calculator** → new estimate, locale `en-US`, region **Central India** in every
   service panel, same 730 hours and pay-as-you-go rates, five services.

No resources were provisioned in either cloud to produce these numbers.

---

**Author:** Jasmine Cilviya J · YUVA Cloud Computing Internship, Week 4 · December 2026
