# Cloud 101: Introduction to Cloud Computing

**Target audience:** Computer science students with little or no production experience.
**Format:** ~25 slides, optimized for gamma.app generation.
**Narrative arc:** Why cloud exists → How it works → How to use it responsibly → What it costs → What can go wrong.

---

## Slide 1: Title Slide

* **Title:** Cloud 101 — Introduction to Cloud Computing
* **Subtitle:** From physical servers to elastic infrastructure: the what, why, and how
* **Speaker:** [Name / Organization]

---

## Slide 2: Who Are We?

* Overview of the organization (e.g., 56k.Cloud)
* Expertise: Application Development, Cloud Infrastructure, Public Cloud Security, Enterprise Migration
* Why we're qualified to teach this: real production experience, real war stories

---

## Slide 3: Agenda

* Why cloud computing exists (the problem it solves)
* Core concepts and service models
* The economics of cloud
* Security and the shared responsibility model
* Global infrastructure and networking basics
* The "vibe coding" reality check — why fundamentals matter
* Demos and discussion

---

## Slide 4: Before the Cloud — The World of On-Premises

* You want to launch a web app. What do you need?
* Servers, racks, power, cooling, networking, physical security, maintenance staff
* Capacity planning: guess how much traffic you'll get in 6 months, buy hardware now
* **The pain:** over-provision (waste money) or under-provision (crash on launch day)
* 🎯 *War story opportunity: a company that bought $2M in servers for a product that pivoted 3 months later*

---

## Slide 5: The Core Idea — Computing as a Utility

* Electricity analogy: you don't own a power plant, you plug into the grid
* Cloud computing = on-demand delivery of IT resources over the internet
* Someone else owns and operates the data centers; you rent what you need, when you need it
* **Key shift:** from Capital Expenditure (CapEx) to Operational Expenditure (OpEx)

---

## Slide 6: Five Essential Characteristics (NIST Definition)

* **On-demand self-service:** Provision resources without human intervention from the provider
* **Broad network access:** Available over the network, accessible from any device
* **Resource pooling:** Provider serves multiple customers from shared physical resources
* **Rapid elasticity:** Scale up and down quickly — appears unlimited to the consumer
* **Measured service:** Pay only for what you use; usage is monitored and reported

---

## Slide 7: Cloud Service Models — The Stack

* **IaaS (Infrastructure as a Service):** You manage the OS, middleware, and apps. Provider manages hardware and virtualization. (e.g., VMs, block storage, networking)
* **PaaS (Platform as a Service):** You manage your code and data. Provider manages everything below. (e.g., Heroku, Google App Engine)
* **SaaS (Software as a Service):** You just use it. Provider manages everything. (e.g., Gmail, Salesforce, Slack)
* **Mental model:** The higher up the stack, the less you manage — and the less control you have

---

## Slide 8: The Shared Responsibility Model

* Security is NOT "the cloud provider's problem"
* **Provider responsibility (Security OF the cloud):** Physical facilities, hardware, hypervisor, network infrastructure
* **Your responsibility (Security IN the cloud):** Data, access control, application configuration, encryption, firewall rules, identity management
* The split shifts depending on IaaS vs PaaS vs SaaS — more managed = less you control, but you still own your data and access
* 🎯 *War story opportunity: an S3 bucket left public that exposed millions of records*

---

## Slide 9: Principle — Least Privilege

* Every user, service, and application should have the minimum permissions needed to do its job — nothing more
* Example: a function that reads from a database should not have permission to delete the database
* This applies to humans AND to code running in production
* **Practical tip:** Start with zero permissions and add only what's needed. Never use admin/root credentials in application code.

---

## Slide 10: Cloud Deployment Models

* **Public cloud:** Resources shared across multiple customers, managed by a provider (AWS, Azure, GCP)
* **Private cloud:** Dedicated infrastructure for a single organization, on-premises or hosted
* **Hybrid cloud:** Combination — often used during migration or for workloads with strict compliance requirements
* Most modern companies use public cloud or hybrid; pure private cloud is increasingly rare for new projects

---

## Slide 11: Global Infrastructure — Regions, AZs, and Edge

* **Regions:** Geographically isolated locations (e.g., eu-central-1 in Frankfurt). Choose based on latency, compliance, and cost.
* **Availability Zones (AZs):** Independent data centers within a region. Designed so that a failure in one AZ doesn't affect another.
* **Edge Locations:** Caches content close to users for low latency (CDNs like CloudFront, Cloudflare)
* **Why this matters:** Data residency laws (GDPR), disaster recovery, and user experience all depend on where your infrastructure lives

---

## Slide 12: Networking Fundamentals — What You Need to Know

* **VPC (Virtual Private Cloud):** Your own isolated network in the cloud. You control IP ranges, subnets, routing, and access.
* **Subnets:** Public (internet-facing) vs. private (internal only)
* **Load Balancers:** Distribute traffic across multiple instances for availability and performance
* **DNS:** Translates domain names to IP addresses (e.g., Route 53, Cloud DNS)
* Not glamorous, but misconfigured networking is behind many outages and security breaches

---

## Slide 13: Core Compute Options

* **Virtual Machines (IaaS):** Full control, you manage the OS and everything on it. Most flexible, most operational burden.
* **Containers:** Lightweight, portable packages of your app + dependencies. Run on container orchestrators (Kubernetes, ECS).
* **Serverless / Functions (FaaS):** Upload code, it runs on demand. No servers to manage. Pay only for execution time.
* **The trade-off:** More abstraction = less operational burden, but also less control when things go wrong

---

## Slide 14: Storage and Database Options

* **Object Storage (S3, GCS, Blob Storage):** For files, images, backups. Cheap, durable, scalable.
* **Block Storage (EBS, Persistent Disks):** Attached to VMs like a hard drive.
* **Relational Databases (RDS, Cloud SQL):** Managed SQL databases — Postgres, MySQL, etc.
* **NoSQL (DynamoDB, Firestore, Cosmos DB):** Flexible schemas, high throughput.
* **Data Warehouses (BigQuery, Redshift):** Analytical queries over massive datasets.
* Choose based on access patterns, consistency requirements, and cost — not brand loyalty.

---

## Slide 15: The Economics of Cloud — OpEx vs CapEx

* **CapEx (Capital Expenditure):** Buy servers upfront. Depreciate over 3-5 years. Prediction-heavy.
* **OpEx (Operational Expenditure):** Pay monthly for what you use. No upfront investment. Scale with demand.
* **The hidden trap:** Cloud is cheap to start, but costs can spiral without discipline.
* Idle resources, over-provisioned instances, forgotten dev environments — the cloud meter is always running.

---

## Slide 16: Cloud Pricing Models

* **On-Demand:** Pay by the hour/minute. No commitment. Best for variable or experimental workloads.
* **Reserved / Committed Use:** 1-3 year commitment for significant discounts (up to 60-75%). Best for steady-state workloads.
* **Spot / Preemptible:** Deeply discounted spare capacity that can be interrupted. Best for batch processing, CI/CD runners.
* **Serverless:** Pay per invocation and execution duration. Great for infrequent, bursty workloads.
* **Key principle:** The cheapest resource is the one you turn off when you don't need it.

---

## Slide 17: Cost Management — FinOps Basics

* **FinOps** = Financial Operations — bringing financial accountability to cloud spending
* Tag everything: know which team, project, and environment each resource belongs to
* Set budgets and alerts: get notified before costs surprise you
* Right-size regularly: that m5.4xlarge running at 5% CPU should probably be smaller
* Review and clean up: unused Elastic IPs, detached volumes, forgotten snapshots
* 🎯 *War story opportunity: a startup that burned through $50K in a weekend from a misconfigured auto-scaling group*

---

## Slide 18: The "Vibe Coding" Reality Check

* You can spin up infrastructure with a prompt. You can ship features with an AI pair programmer. This is genuinely powerful.
* **But:** AI can generate a Lambda function in minutes — it won't warn you about cold starts, concurrency limits, or retry storms.
* **When abstractions leak** — and they will — you need to reason from first principles.
* The cloud doesn't care about your intent. It does exactly what you configured. If you didn't understand the configuration, production will teach you at 2 AM.
* **Fundamentals are not optional.** They're what separate "it works on my machine" from "it works in production."

---

## Slide 19: Principle — Cattle, Not Pets

* **Pets:** Servers you name, nurture, and manually fix when they're sick. If "db-server-01" goes down, everyone panics.
* **Cattle:** Interchangeable, numbered instances. If one dies, you replace it automatically.
* Cloud-native systems treat infrastructure as disposable and reproducible.
* This requires: automation, infrastructure as code, stateless design, externalized state.

---

## Slide 20: Principle — Design for Failure

* Everything fails. Hardware, software, networks, people. Cloud providers publish this in their SLAs.
* **Assume failure, design for resilience:**
  * Run across multiple Availability Zones
  * Use health checks and auto-replacement
  * Implement retries with backoff (but beware retry storms)
  * Test failure scenarios deliberately (chaos engineering)
* 🎯 *War story opportunity: an AZ outage that took down a service because it wasn't multi-AZ*

---

## Slide 21: Principle — Infrastructure as Code (IaC)

* Never configure infrastructure by clicking in a console. It's not reproducible, not auditable, not reviewable.
* Define your infrastructure in code (Terraform, Pulumi, CloudFormation, Bicep).
* Store it in version control. Review changes in pull requests. Deploy through automation.
* **Benefits:** Reproducible environments, audit trail, disaster recovery, onboarding new team members.
* IaC is where cloud operations and software engineering meet.

---

## Slide 22: Observability — More Than Monitoring

* **Monitoring** tells you something is wrong. **Observability** helps you understand why.
* The three pillars:
  * **Logs:** What happened (structured, searchable events)
  * **Metrics:** What's happening now (CPU, latency, error rates, request counts)
  * **Traces:** How a request flows through your system (distributed tracing)
* You can't fix what you can't see. Observability is not a nice-to-have — it's how you operate.

---

## Slide 23: Disaster Recovery and Compliance Basics

* **RPO (Recovery Point Objective):** How much data can you afford to lose? (backups frequency)
* **RTO (Recovery Time Objective):** How fast must you recover? (failover speed)
* **Multi-region:** For critical workloads, run in more than one region
* **Compliance:** Data residency (GDPR: EU data stays in EU), industry regulations (HIPAA, PCI-DSS), audit requirements
* These aren't just enterprise concerns — they affect any app that handles user data

---

## Slide 24: Key Takeaways

* Cloud computing trades upfront capital for elastic, pay-as-you-go operations
* Understand the shared responsibility model — security is YOUR job too
* Learn the principles (elasticity, least privilege, cattle-not-pets, IaC, design for failure) before memorizing service names
* The economics are powerful but require discipline — cost management is a skill
* Fundamentals matter more, not less, in the age of AI-assisted development
* The system you build is the system someone operates at 2 AM — build with empathy

---

## Slide 25: Q&A and Resources

* Questions?
* **Recommended reading:**
  * The NIST Definition of Cloud Computing
  * AWS / Azure / GCP Well-Architected Frameworks (cloud-agnostic principles, vendor-specific guidance)
  * "The Phoenix Project" by Gene Kim (DevOps novel)
* Contact: [Speaker info]
