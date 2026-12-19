---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “FCAJ x FPTU – Cloud Mastery”

**Date:** December 12, 2026, 09:15  
**Location:** Bitexco Financial Tower, 26th Floor, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City  
**Role:** Attendee  

The event was organized by the AWS Study Group (First Cloud Journey) together with FPT University and was built around four presentations, all focused on **CloudOps**. Together they follow one thread: how to **build, ship, break, heal, connect and keep an AWS system alive** at the scale of a large organization (a bank with hundreds of teams is the recurring example).

| # | Topic | Speaker(s) |
|---|-------|------------|
| 1 | From secure code to safe release – *CloudOps: Enterprise in Action* | Duy Khanh (NAB) |
| 2 | Build, Break, Heal – *Beyond Traditional CloudOps on AWS* | Phuc Khang (FCAJ Member) |
| 3 | VPC Peering & Transit Gateway – *Connecting the Sky* | Duy Khiem (DevSecOps Engineer, STYL Solutions) and Le Luc (Cloud Native Engineer, LPC Corporation) |
| 4 | Multi-AZ on paper still goes down – *Advanced High Availability on AWS* | Do Hoang Hieu (LPC Co., Ltd) |

### Event Objectives

- Explain what CloudOps is and the six operating areas every team on a shared platform must follow
- Show how to release software safely: scan code early, deploy gradually, separate *deploy* from *release*
- Present a “Build – Break – Heal” mindset: self-service platforms, chaos testing and self-healing
- Compare **VPC Peering** and **Transit Gateway** for connecting many accounts and VPCs
- Show why “two AZs on a diagram” is not the same as being highly available, and how to prove it

---

### Key Highlights

#### Session 1 – From secure code to safe release (CloudOps: Enterprise in Action)

The session opened with the question *“How do hundreds of teams safely operate cloud at scale?”* and a Friday-5-PM scenario where **one update can break in three places**:

1. A vulnerable library slips into the build (no scanning step) → **Build?**
2. The new version hits 100% of users at once, with no way back → **Deploy?**
3. A broken feature cannot be switched off without a full rebuild and redeploy → **Release?**

The session was organized as **four stages**: A) Cloud Ops – 6 operating areas, B) Build safely with Snyk, C) Deploy safely (Rolling, Blue/green, Canary), D) Release safely with LaunchDarkly.

![Four stages, nine quizzes](/images/4-EventParticipated/4.3-Event3/s1-four-stages.jpg)

**A. The six areas of Cloud Ops** – CloudOps is *running the cloud continuously, automatically and under control*. At enterprise scale many teams share one platform, so every team follows the same rules and tools.

| Area | Meaning | Example on AWS |
|------|---------|----------------|
| Provisioning | Create and allocate infrastructure as code | Terraform builds the same VPC, database and cluster (VPC, RDS, EKS) for every team in minutes |
| Security | Protect infrastructure, applications and data | Least-privilege IAM roles, secrets kept out of code (Secrets Manager), GuardDuty alerts on odd access |
| Governance | Policies, permissions and compliance | An SCP blocks unapproved regions; AWS Config flags resources with no owner tag |
| Cost management | Track who spends what and optimize | Cost Explorer splits the bill by owner tag; Budgets alerts a team at 80% |
| Monitoring | Observe systems through metrics, logs and alerts | A CloudWatch alarm fires when 5xx errors stay above 1% for 5 minutes |
| Incident response | Detect and handle incidents, then learn from them | On-call is paged, follows the runbook (roll back / flag off), then writes a blameless postmortem |

![The six areas on AWS](/images/4-EventParticipated/4.3-Event3/s1-six-areas-on-aws.jpg)

**B. Build safely with Snyk** – Snyk scans **four things before you ship**:

- **Code** (SAST): flaws in the code you write, e.g. SQL injection
- **Dependencies**: known vulnerabilities (CVEs) in open-source libraries
- **Container**: base images and OS packages in Docker images
- **IaC**: misconfigurations in Terraform and Kubernetes (e.g. a public S3 bucket)

![Snyk scans four things](/images/4-EventParticipated/4.3-Event3/s1-snyk-four-scans.jpg)

**Shift-left security** means checking security as early as possible. The earlier a problem is caught, the cheaper the fix: *IDE* (flags issues while you code) → *Pull request* (blocks the merge on serious vulnerabilities) → *CI build* (scans images and IaC) → *Production* (the most expensive place to find a bug).

![Shift-left security](/images/4-EventParticipated/4.3-Event3/s1-shift-left.jpg)

**C. Deploy safely – three strategies**

![Three ways to ship](/images/4-EventParticipated/4.3-Event3/s1-three-deploy-ways.jpg)

| Strategy | Rollback | Extra infrastructure | Best when |
|----------|----------|----------------------|-----------|
| Rolling | Slow: redeploy the old version | Little | Small changes, many instances |
| Blue/green | Instant: switch traffic back to blue | Double during the switch | You need rollback within seconds |
| Canary | Fast: pull traffic off the canary | Little | Risky changes, good monitoring |

- **Rolling**: replace old instances with new ones one by one.
- **Blue/green**: run the old (blue) and new (green) environments side by side, then switch all traffic.
- **Canary**: send a small share of traffic to the new version first (e.g. 10% → 40% → 100%) and grow it if the numbers look good.
- The biggest risk of a **Big Bang** deploy (replacing everything at once): errors hit every user at once, and going back means redeploying.
- All three strategies rely on **Monitoring**: without data you cannot tell when to roll back.

![Pick a strategy by risk and cost](/images/4-EventParticipated/4.3-Event3/s1-strategy-comparison.jpg)

**D. Release safely with LaunchDarkly – Deploy ≠ Release**

- **Deploy** = ship code to production. It is an engineering task that can happen many times a day.
- **Release** = let users see the feature. It is a product decision, switched on or off with a **feature flag**.

![Deploy is not Release](/images/4-EventParticipated/4.3-Event3/s1-deploy-not-release.jpg)

Four ways to use feature flags: **progressive rollout** (open gradually, watching the numbers), **kill switch** (turn a broken feature off in seconds, no deploy), **targeting** (beta testers, internal staff, a region such as VN) and **experiments** (A/B testing with real data).

![Four ways to use feature flags](/images/4-EventParticipated/4.3-Event3/s1-feature-flags.jpg)

**Summary – three questions, three layers of safety:** Can we **build** it safely? (Snyk, 4 scans, shift-left) · Can we **deploy** it safely? (Rolling, Blue/green, Canary) · Can we **release** it safely? (LaunchDarkly, kill switch, Deploy ≠ Release) – with the 6 Cloud Ops areas underneath all three layers.

![Summary of session 1](/images/4-EventParticipated/4.3-Event3/s1-summary.jpg)

---

#### Session 2 – Build, Break, Heal: Beyond Traditional CloudOps on AWS

**Why manual ops do not scale:** the example team has 50 developers, 10 testers, 5 CloudOps engineers and about 20 microservices. Operations must evolve from *Manual → Automated* (human-driven) to *Self-Service → Self-Healing → Autonomous* (machine-driven).

![Manual ops don't scale](/images/4-EventParticipated/4.3-Event3/s2-manual-ops.jpg)

The agenda had four parts: **Build, Break, Heal and the Panoramic (Big Picture) view**.

**01 – Build: self-service platforms and on-demand environments**

- **Platform engineering**: a developer uses a portal (Backstage) and a *golden path* that ends in a standard runtime (ECS Fargate). *“Infrastructure is a product, not a ticket.”*
- **Ephemeral environments**: every pull request (PR #01, #02, #03…) gets its own environment, which is cleaned up automatically on merge or close. *“Disposable, not permanent.”*

![Build](/images/4-EventParticipated/4.3-Event3/s2-build.jpg)

**02 – Break: can your infrastructure survive its own failure?**

- *Resilience is not assumed. It is proven.* Example: **AWS Fault Injection Service (FIS)** stops one task of an ECS service behind an ALB; the load balancer routes around it and a replacement task starts.
- Chaos-testing loop: **Steady state → Hypothesis → Inject fault → Observe**.

![Break](/images/4-EventParticipated/4.3-Event3/s2-break.jpg)

**03 – Heal: from monitoring to self-healing**

A closed loop of four steps: **Detect** (CloudWatch Alarm) → **Decide** (EventBridge, Step Functions) → **Act** (Lambda, SSM Automation) → **Verify** (health checks + SLO). The demo chart showed a payment service’s error rate (simulated data) rising, then falling after the automatic fix.

![Self-healing](/images/4-EventParticipated/4.3-Event3/s2-self-healing.jpg)

**04 – Big Picture: one architecture and what comes next**

- **One architecture**: *Build* (Backstage, GitHub Actions, Terraform, ECR, ALB, Fargate) → *Break* (steady state, hypothesis, controlled experiment with FIS) → *Heal* (CloudWatch, EventBridge, Step Functions, Lambda, SSM Automation), all inside **guardrails**: least privilege, human approval and an audit trail.

![One architecture](/images/4-EventParticipated/4.3-Event3/s2-one-architecture.jpg)

- **Bounded autonomy**: *Automation* (follows rules) → *AIOps* (analyzes signals) → *Agentic Ops* (acts within limits) – always bounded by **policy · IAM · human approval · audit**.

![Bounded autonomy](/images/4-EventParticipated/4.3-Event3/s2-bounded-autonomy.jpg)

**Key takeaways of the session:** **1. Standardize** (self-service, golden paths) · **2. Prove** (break it on purpose, safely) · **3. Automate** (observe, then self-heal).

![Key takeaways](/images/4-EventParticipated/4.3-Event3/s2-takeaways.jpg)

---

#### Session 3 – VPC Peering & Transit Gateway: Connecting the Sky

The story is told through a fictional bank (*SkyBank*). In labs, everything lives in **one account and one VPC**, which is normal while learning. A real bank gives **every team its own AWS account** (Mobile App, Payments, Fraud, Lending, Data) – one shared account would cause conflicts – so the accounts need a safe way to talk to each other.

**1. VPC basics**

- A VPC is a private network inside a Region, split into public/private subnets across AZs. The **slash number** of a CIDR block says how many addresses you get: /16 = 65,536 · /20 = 4,096 · /24 = 256 · /28 = 16. A VPC can use /16 to /28, and AWS keeps **5 addresses** in every subnet (the first four and the last one).
- A **route table** decides where packets leave a subnet (10.0.0.0/16 → local, 0.0.0.0/0 → igw), and **the most specific route wins**.
- A VPC is **private and isolated by default** – *no route, no talk*.

![CIDR prefixes](/images/4-EventParticipated/4.3-Event3/s3-cidr-prefix.jpg)

**2. VPC Peering**

- Two VPCs in different accounts cannot talk by default. A **peering connection joins two VPCs like one network**: private IPs, same or different account, same or different Region, and traffic stays on the **AWS backbone**.
- Going over the internet also works but exposes Payments: it needs public IPs and an open door to the world, and costs 0.005 USD per public IPv4 per hour plus 0.01 USD per GB each way (Singapore). Peering uses private IPs and never touches the internet.

![Internet vs peering](/images/4-EventParticipated/4.3-Event3/s3-internet-vs-peering.jpg)

- **Under the hood:** the “bridge” is not a cable. VPC networking runs on the **Nitro card**, not on the host CPU. The Nitro card encrypts traffic between peered VPCs, but **not** traffic going through a transit gateway.

![Nitro card](/images/4-EventParticipated/4.3-Event3/s3-nitro-card.jpg)

- **Three steps:** *Request → Accept → Route*. Peering only works once **both sides add a route** (e.g. 10.1.0.0/16 → pcx-…).

![Both sides add a route](/images/4-EventParticipated/4.3-Event3/s3-route-both-sides.jpg)

- **Pitfalls:** the Payments hostname still resolves to the internet unless *DNS resolution on the peering* is enabled (off by default); **overlapping CIDR ranges make peering impossible**, so plan CIDR blocks first (Mobile App 10.0.0.0/16, Payments 10.1.0.0/16, Fraud 10.2.0.0/16, Lending 10.3.0.0/16, Data 10.4.0.0/16).

![Overlapping CIDR](/images/4-EventParticipated/4.3-Event3/s3-overlapping-cidr.jpg)

- **Cost:** same-AZ peering data is free; cross-AZ costs 0.01 USD/GB out + 0.01 USD/GB in (10,000 GB a month across AZs ≈ 200 USD). AZ names differ per account, so **match by AZ ID**. When a call still fails, **Reachability Analyzer** names the blocking hop (route table, security group, DNS, network ACL).

![Cross-AZ cost](/images/4-EventParticipated/4.3-Event3/s3-cross-az-cost.jpg)

**3. Limits of peering**

- **Not transitive:** App ↔ Payments and Payments ↔ Fraud do not give App ↔ Fraud.
- **No edge-to-edge routing:** a peer cannot borrow your NAT gateway, internet gateway, VPN or Direct Connect.
- **Does not scale:** connections grow as **n(n−1)/2** – 4 VPCs need 6, 10 VPCs need 45, 20 VPCs need 190. AWS Well-Architected (REL02-BP04) calls peering more than two VPCs an **anti-pattern**; the limit is 50 peerings per VPC (up to 125).

![Peering is not transitive](/images/4-EventParticipated/4.3-Event3/s3-not-transitive.jpg)
![45 peerings for 10 VPCs](/images/4-EventParticipated/4.3-Event3/s3-45-peerings.jpg)

**4. Transit Gateway (TGW)**

- **One hub, one attachment per VPC:** 10 VPCs need only 10 attachments (up to 5,000 per Region). Routing becomes **transitive** – the app reaches Fraud through the hub, and all routes live in one place.

![TGW attachments](/images/4-EventParticipated/4.3-Event3/s3-tgw-attachments.jpg)

- **Sharing the hub:** the network team builds one hub and shares it with every team through **AWS RAM** (shared with the organization); the network team accepts each attachment.

![RAM share](/images/4-EventParticipated/4.3-Event3/s3-ram-share.jpg)

- **Route tables keep dev and prod apart on one hub:** *association* picks the table for an attachment and *propagation* fills it; a packet reads only the table of its **entry attachment** (e.g. dev ↔ shared services is allowed, dev ↔ prod is not).

![Association and propagation](/images/4-EventParticipated/4.3-Event3/s3-association-propagation.jpg)

- **Shared way out:** one **egress VPC** (in the Network account) with a firewall, two NAT gateways (one per AZ) and an internet gateway serves every team; each team VPC sends 0.0.0.0/0 to the hub.
- **Hybrid connectivity:** one hub link (Site-to-Site VPN or Direct Connect) joins on-premises core banking (172.16.0.0/16) to every team. **VPN** is encrypted over the internet, ready in hours, 1.25 Gbps per tunnel; **Direct Connect** is private through a colocation, 1/10/100 Gbps, steady latency, but takes weeks to deliver.

![VPN vs Direct Connect](/images/4-EventParticipated/4.3-Event3/s3-vpn-vs-dx.jpg)

- **Account separation:** every way in and out (customers, partners, data center, office network) has its own account, and every flow passes the **Security account’s inspection VPC**. *The network team routes; the security team decides what passes* – separate permissions, logs and a small blast radius.

![Network and security accounts](/images/4-EventParticipated/4.3-Event3/s3-network-security-accounts.jpg)

- **Inspection:** a **Gateway Load Balancer (GWLB)** spreads flows over several firewalls and each flow stays on one firewall. Without **appliance mode**, the reply can reach a firewall that never saw the request and gets dropped; appliance mode keeps both directions on the same firewall.

![Appliance mode](/images/4-EventParticipated/4.3-Event3/s3-appliance-mode.jpg)

**5. Cost and how to choose**

- The hub adds one extra hop and costs **0.07 USD per attachment per hour + 0.02 USD per GB processed** (Singapore). In the example, 3 VPCs cost about 10 USD with peering vs. 183 USD with a hub; 10 VPCs cost 10 USD vs. 541 USD. *Peering costs less in dollars; the hub pays back in effort as the number of VPCs grows.*

![Cost comparison](/images/4-EventParticipated/4.3-Event3/s3-cost-compare.jpg)

| Your situation | Pick |
|----------------|------|
| 2 or 3 VPCs, no transit needed | VPC Peering |
| Many VPCs, or traffic must pass through | Transit Gateway |
| Keep dev and prod apart | Transit Gateway route tables |
| A shared way out, or your own data center | Transit Gateway |
| A bank: every flow must be inspected | Transit Gateway first |

![Decision table](/images/4-EventParticipated/4.3-Event3/s3-decision-table.jpg)

---

#### Session 4 – “Multi-AZ on paper still goes down” (Advanced High Availability on AWS)

Started with a mini game, **“Sập hay Sống?” (Down or Alive?)** – guess whether a system survives the loss of an AZ – and argued that **having HA components does not mean you survive losing an AZ**.

- **Foundation:** VPC across 2 AZs, ALB, Auto Scaling, RDS Multi-AZ, Parameter Store and Route 53 failover are necessary but not sufficient. Incidents come in three levels, from easy to hard: *turning off 1 instance* (health check sees it immediately), *losing a whole AZ* (many things fail together) and *gray failure* (still passes the health check).
- **The math of HA:** in a **serial** chain, all 5 dependencies (ALB, App, DB, Cache, NAT, each 99.9%) must run, so availability falls to about **99.5%** (≈ 43.7 hours of downtime a year). **Parallel** AZs of 99.5% each give 1 − 0.005² = **99.9975%**, but only when failures are *independent* – shared NAT, control plane or shared configuration break that assumption.

![Serial vs parallel availability](/images/4-EventParticipated/4.3-Event3/s4-serial-parallel.jpg)

- **Agree on numbers first:** **RTO** (maximum recovery time), **RPO** (maximum data loss measured in time), **SLO** (internal availability target) and the **error budget** (1 − SLO; 99.9% ≈ 43.2 minutes per 30 days). *Availability = MTBF / (MTBF + MTTR)* – most failures come from software and operations, so detecting and recovering faster (lower **MTTR**) is usually the cheapest lever.
- **Static stability – provision N/(N−1) in advance, do not wait for scaling:** with a 600 req/s peak over 3 AZs, each AZ runs 200 but has capacity for 300, so losing one AZ needs no new launches. Capacity needed: 2 AZ = 200% of peak, 3 AZ = 150%, 4 AZ ≈ 133%.

![Static stability](/images/4-EventParticipated/4.3-Event3/s4-static-stability.jpg)
![N/(N-1) table](/images/4-EventParticipated/4.3-Event3/s4-n-minus-1-table.jpg)

- **Rely on the data plane, not the control plane** during recovery. Avoid: RunInstances/ASG scale-out, editing Route 53 records or health checks (us-east-1), creating or editing IAM, creating a new ELB. Rely on: ALB routing and health checks, Route 53 DNS answers and health checks, IAM authentication/authorization and regional STS, and ARC (zonal shift, routing control).

![Control plane vs data plane](/images/4-EventParticipated/4.3-Event3/s4-control-data-plane.jpg)

- **Keep health checks shallow:** if /health calls the database, a 20-minute DB slowdown makes every EC2 look unhealthy and the ASG replaces the whole fleet. A health check that only tests the instance keeps the fleet and the app recovers as soon as the DB does. **ALB defaults:** about 60 s to remove a target (interval 30 s × unhealthy 2) and 150 s to bring it back (30 s × healthy 5); the matcher 200–499 lets 4xx through; grace period is 300 s in the console but 0 s via CLI/SDK; deregistration delay is 300 s.

![Shallow health check](/images/4-EventParticipated/4.3-Event3/s4-health-check.jpg)

- **Gray failure:** an overall error rate of 0.37% looks green, but per AZ it is 0.1%, 0.1% and **0.9%** – so measure **per AZ**. Tools: ALB *Automatic Target Weights*, metrics by AZ ID combined with a *composite alarm*, and a target-group healthy-% threshold to fail over early.

![Gray failure](/images/4-EventParticipated/4.3-Event3/s4-gray-failure.jpg)

- **Operate and verify:** evacuate an AZ with **ARC zonal shift** (ALB, NLB, ASG, EKS; enabled per resource, by AZ ID, up to 72 hours, ineffective when the ALB is failing open) and **verify it with AWS FIS** (*AZ Power Interruption*: stop EC2, block launches, cut subnet network, fail over RDS, pause EBS, add a stop condition) and **Resilience Hub**’s “Availability Zone: recovery” test.

![Zonal shift and FIS](/images/4-EventParticipated/4.3-Event3/s4-zonal-shift-fis.jpg)

- **One-page summary – “Verified”:** HA is how the system behaves when an AZ really disappears, not a two-AZ diagram. Remember: 99.5% for 5 serial dependencies, MTTR, 200% capacity with 2 AZ, data plane over control plane, shallow health checks, 60 s ALB default, 40 TPS default Parameter Store limit per account, and zonal shift verified with FIS.

![Summary of session 4](/images/4-EventParticipated/4.3-Event3/s4-summary.jpg)

---

#### Closing game – “Defeat the boss together”

The event ended with an interactive game on a platform developed by the FCAJ internal team. Instead of a dry test, nearly **200 students** teamed up to answer tough questions and defeat a boss, cheering each other on to pick the right answers. The **top 5 players** received prizes from the program.

---

### Key Takeaways

#### Design Mindset

- **Safety is built in layers**: secure the build, deploy gradually, release behind flags – and monitor all of it.
- **Standardize first**: golden paths and self-service platforms let hundreds of teams move fast under the same rules.
- **Prove, don’t assume**: resilience, multi-AZ and recovery claims must be tested (chaos experiments, FIS, zonal shift).

#### Technical Architecture

- Use **Snyk-style scanning with shift-left**, **Blue/green or Canary** for risky changes, and **feature flags** to separate deploy from release.
- For networking, **peering for 2–3 VPCs, Transit Gateway when VPCs multiply**, traffic must be inspected, or a shared exit / on-premises link is needed; plan non-overlapping CIDR blocks from day one.
- For HA, **calculate availability, provision N/(N−1) capacity, depend on the data plane, and keep health checks shallow**.

#### Operating Strategy

- Move step by step: **Manual → Automated → Self-service → Self-healing → Autonomous**, always with guardrails (least privilege, human approval, audit trail).
- Measure **per AZ** to catch gray failures and reduce **MTTR**.
- Compare **cost vs. effort** (peering vs. Transit Gateway) before choosing.

### Applying to Work

- Add a security scan (dependencies, containers, IaC) to the CI pipeline and treat pull requests as a gate.
- Try a **canary or blue/green** release for the next risky change and use a **feature flag** as a kill switch.
- Review the VPC CIDR plan of the current project and decide whether peering is still enough or a Transit Gateway is needed.
- Review health-check endpoints, ALB settings and capacity per AZ of the current system, then test an AZ failure with FIS in a lab account.

### Event Experience

Attending **Cloud Mastery** gave me a connected view of CloudOps – from writing secure code, through shipping and breaking things on purpose, to networking many accounts together and surviving the loss of an AZ.

#### Learning from practitioners
- Each speaker used a concrete story (a bank with many teams, SkyBank, a Friday-5-PM release) that made abstract concepts easy to remember.
- The quizzes in session 1 and the “Down or Alive?” game in session 4 kept the audience active and helped me check my own understanding.

#### Technical exposure
- Seeing numbers behind the concepts (peering counts, cost comparison, availability math, ALB timings) showed that architecture choices can be calculated, not only guessed.

#### Lessons learned
- Automation without guardrails is risky; guardrails without automation do not scale.
- “Multi-AZ” is a claim that must be verified, and the cheapest improvement is often faster detection and recovery.

#### Some event photos

![Attending the event](/images/4-EventParticipated/4.3-Event3/attendees-photo.jpg)
![Ảnh chụp chung](/images/4-EventParticipated/4.3-Event3/group-photo.jpg)

> Overall, the event helped me connect separate AWS topics – security, deployment, resilience, networking and availability – into one way of thinking about operating the cloud at scale.
