---
title: "Blog 4"
date: 2026-12-16
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# AWS Continuum - When AI Joins Code Security

**Author:** Khánh Duy (Võ Lê Khánh Duy - teammate)  
**Post link:** [https://www.facebook.com/share/p/1EDBABYSQi/](https://www.facebook.com/share/p/1EDBABYSQi/)

---

In the era of AI Coding Agents, software development speed is skyrocketing. However, on the flip side, AI also helps attackers discover and exploit vulnerabilities faster. So how can security keep pace with the speed of software development?

AWS Continuum is one of AWS's answers to this challenge.

## What Is AWS Continuum?

AWS Continuum is an automated, AI-powered security service that discovers, prioritizes, validates, and remediates security risks across the entire software lifecycle, from development through production operations.

Instead of merely detecting vulnerabilities and sending alerts, Continuum aims for a closed-loop security workflow:

**Discover -> Prioritize -> Validate -> Remediate**

Notably, these activities are carried out based on the actual context of the system and within guardrails defined by the enterprise.

## What Capabilities Does AWS Continuum Offer?

### 1. Continuum for Code Vulnerabilities

More than just a source code scanner, Continuum builds a Context Graph to connect source code with AWS resources, network paths, identity chains, dependencies, and runtime environment context.

Based on this, the service can:

- Detect vulnerabilities in source code.
- Validate exploitability in an isolated sandbox environment.
- Assess blast radius and business impact.
- Prioritize vulnerabilities that actually need to be addressed.
- Propose patches via Pull Requests for developers to review.

AWS also uses multiple Frontier AI Models specialized in cybersecurity and selects the right model for each task, rather than requiring customers to build and manage their own AI systems.

### 2. Continuum for Penetration Testing

The service uses specialized AI Agents to perform on-demand penetration testing, analyze application context, and construct multi-step attack scenarios.

Testing scope is not limited to OWASP Top 10, but also includes vulnerabilities related to business logic.

Results provide proof of exploitability, reproduction steps, impact assessment, and remediation recommendations.

Interestingly, the application under test does not necessarily have to run on AWS. The service supports on-premises, hybrid cloud, and multicloud environments.

![Pipeline gate architecture: change-scoped penetration testing](/images/3-BlogsPosted/3.4-Blog4/pipeline-gate-penetration-testing.jpeg)

*Figure 1. Pipeline gate architecture: change-scoped penetration testing*

### 3. Continuum for Software Supply Chain

Focuses on protecting the software supply chain by inspecting and blocking malicious open-source packages or packages with known actively exploited vulnerabilities before they are installed.

AWS also provides runtime container images patched for high and critical vulnerabilities.

This capability is especially relevant as AI Coding Agents increasingly participate in selecting and installing dependencies.

### 4. Continuum for Agents

Helps enterprises discover AI Agents running across AWS, Microsoft Azure, and Google Cloud, including Shadow Agents that have not been formally registered or managed.

Agents discovered on Amazon EKS can be brought into the AWS Agent Registry for centralized management.

As enterprises deploy more and more AI Agents, knowing how many Agents exist and who owns them becomes a crucial part of AI Governance policy.

### 5. Continuum for Threats

Focuses on detecting, investigating, and responding to active threats.

Continuum combines data from Amazon GuardDuty, enterprise telemetry, and Amazon threat intelligence to build a comprehensive picture of an attack.

Initial response actions require human approval. Enterprises can decide the level of automation that fits their security policies.

## What Makes AWS Continuum Different?

Imagine your Security Scanner detects two vulnerabilities:

- Vulnerability A has Critical severity, but resides in an experimental app with no external access path.
- Vulnerability B has Medium severity, but can be chained into an attack path leading to the payment system or customer data.

Looking only at severity scores, the Security team might prioritize Vulnerability A.

However, considering exploitability, network paths, access permissions, and real business impact, Vulnerability B needs to be addressed first.

That is the approach AWS Continuum pursues: shifting from managing a list of vulnerabilities to managing real-world risk.

## AWS Continuum Pricing

AWS applies a Pay-as-you-go model with no upfront fees or minimum commitments.

Pricing as of December 15, 2026:

- Code Vulnerabilities: Context fee starting at $200/month per 1 million lines of code for the first 10 million lines of code.
- Penetration Testing: $50/task-hour.

Note that a task-hour is the total processing time of tasks, not the wall-clock time from start to finish of a pentest session. Multiple tasks can run in parallel, making total task-hours higher than the user's waiting time.

## References

- [1] AWS Continuum - Overview
<https://aws.amazon.com/continuum/>
- [2] AWS Continuum - Features
<https://aws.amazon.com/continuum/features/>
- [3] AWS Continuum - Pricing
<https://aws.amazon.com/continuum/pricing/>
- [4] AWS Continuum - FAQs
<https://aws.amazon.com/continuum/faqs/>
- [5] AWS Continuum - User Guide
<https://docs.aws.amazon.com/continuum/latest/userguide/what-is-continuum.html>
