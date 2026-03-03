# Cloud Architecture: From Monoliths to Modern Systems

**Target audience:** Computer science students with basic cloud awareness.
**Format:** ~25 slides, optimized for gamma.app generation.
**Narrative arc:** Why architecture matters → Monoliths (the right starting point) → Growing pains → SOA & Microservices → Practical trade-offs → Real-world case study.

---

## Slide 1: Title Slide

* **Title:** Cloud Architecture — From Monoliths to Modern Systems
* **Subtitle:** Designing, evolving, and operating applications in the cloud
* **Speaker:** [Name / Organization]

---

## Slide 2: Who Are We?

* Overview of the organization (e.g., 56k.Cloud)
* We've built monoliths, migrated to microservices, and sometimes migrated back
* Real production experience across startups and enterprises

---

## Slide 3: Agenda

* Why architecture decisions matter
* The Well-Architected Framework — principles that outlast products
* The monolith: your best first move
* Growing pains and when to evolve
* Service-Oriented Architecture and its lessons
* Microservices: benefits, trade-offs, and when NOT to use them
* Communication patterns, data ownership, and security
* Real-world case study: MagicLabs
* Monorepo vs. Polyrepo

---

## Slide 4: Why Architecture Matters

* Architecture is about trade-offs, not perfection
* The decisions you make early (how services communicate, where data lives, how you deploy) compound over time
* Bad architecture doesn't break on day one — it breaks at 2 AM six months later when traffic spikes and the on-call engineer can't figure out which service is failing
* **Conway's Law:** The structure of your software will mirror the structure of your organization

---

## Slide 5: Cloud Design Principles (Well-Architected)

* Cloud providers publish Well-Architected Frameworks — these encode hard-won lessons
* **Core principles that are cloud-agnostic:**
  * Operational excellence: operate as code, make small reversible changes, anticipate failure
  * Security: least privilege, defense in depth, automate security controls
  * Reliability: automatically recover, scale horizontally, stop guessing capacity
  * Performance efficiency: use the right tool for the job, experiment often
  * Cost optimization: pay only for what you need, measure and attribute costs
  * Sustainability: minimize environmental impact

---

## Slide 6: Security as Architecture — Not an Afterthought

* Security is a design constraint, not a checkbox
* **Shared Responsibility Model:** The provider secures the infrastructure; you secure your application, data, and access
* **Least Privilege:** Every service, user, and function gets minimum necessary permissions
* **Secrets Management:** Never hardcode passwords or API keys. Use vaults (AWS Secrets Manager, HashiCorp Vault).
* **Encryption:** In transit (TLS) and at rest (managed keys). Non-negotiable.
* **Network Segmentation:** Private subnets for databases, public subnets only for what must face the internet
* 🎯 *War story: passwords found in source code, "SQL query endpoints" exposed to the internet*

---

## Slide 7: Definitions — Services, Web Services, Web Apps

* **Service:** A software component that delivers a specific functionality
* **Web Service:** A service accessible over HTTP/HTTPS, communicating via standard formats (JSON, XML)
* **Web Application:** A complete application with a GUI in the browser, possibly composed of multiple web services
* Understanding these distinctions matters when you start drawing architecture boundaries

---

## Slide 8: Scenario — You're Building a Startup Web App

* Small team: a few frontend and backend developers, a UI/UX designer
* Starting from scratch with a short deadline to ship an MVP
* Limited budget, unclear requirements, market that might pivot
* **Question:** What architecture should you choose?

---

## Slide 9: Phase 1 — Start with a Monolith

* A single application containing all components: UI, business logic, data access, database
* **Why this is the right starting point:**
  * Easy to understand, develop, test, and deploy
  * Single codebase, single deployment, single thing to monitor
  * Perfect for small teams exploring a problem space
  * Helps you discover domain boundaries before you commit to splitting things up
* **Best practice:** "Always start a new idea with a monolith" — Martin Fowler

---

## Slide 10: Monolith Advantages

* Simple mental model: one repo, one build, one deployment
* Easy to test end-to-end
* Refactoring is straightforward — everything is in one place
* Lower operational overhead — one thing to deploy, monitor, and debug
* Good enough for most applications, forever
* Don't let anyone shame you for running a monolith in production

---

## Slide 11: Phase 2 — Launch and Early Success

* Product launches, marketing campaigns begin, users arrive
* Some load balancing issues, minor downtime — but the monolith handles it
* The team is shipping features fast, iterating based on user feedback
* Life is good... for now

---

## Slide 12: Phase 3 — Growing Pains

* The team grows. The codebase grows. The problems grow:
  * **Reliability risk:** A bug in one module can crash the entire application
  * **Slow pipelines:** Tests and builds take longer as the codebase expands
  * **Hard to change:** Early tech decisions become expensive to reverse
  * **Can't scale independently:** The image processing bottleneck forces you to scale everything
  * **Stepping on toes:** Multiple teams editing the same files, merge conflicts daily
  * **Discipline erodes:** "Quick hacks" bypass the architecture because there are no hard boundaries
* 🎯 *War story: MagicLabs' monolith — slow photobook creation pipeline, manual deployments, too many devs in one codebase*

---

## Slide 13: Service-Oriented Architecture (SOA) — A History Lesson

* Emerged in the late 1990s to integrate reusable software components across enterprise systems
* Goal: loosely couple software across departments (Marketing, Billing, HR, Inventory)
* Companies ran legacy software in many languages and frameworks — SOA tried to unify communication
* **The Enterprise Service Bus (ESB):** Heavy middleware for transforming and routing messages between services
* Problem: ESBs became complex bottlenecks. Individual services were unaware of each other — only the bus.
* SOA as a concept was sound. Its enterprise implementation was often a disaster.

---

## Slide 14: Microservices — An Evolution of SOA

* Term first appeared ~2012, driven by companies like Netflix, Amazon, and Spotify
* A large application implemented as a suite of small services, each focused on a specific business function
* **Key principles:**
  * Each service is decoupled and independently deployable
  * Each service owns its own data
  * Communication via lightweight REST APIs or asynchronous messaging — no heavy ESBs
  * Freedom to choose the best technology per service
  * Failure isolation: one service going down shouldn't cascade

---

## Slide 15: Microservices — The Trade-Offs Nobody Mentions First

* **Observability nightmare:** Debugging a request that flows through 12 services requires distributed tracing
* **Network is not free:** Remote calls add latency, and networks fail
* **Data consistency:** No more single database transactions across your entire domain
* **Operational cost:** Each service needs deployment pipelines, monitoring, alerting, on-call rotation
* **Organizational cost:** Requires strong DevOps culture, automated infrastructure, mature teams
* **Testing complexity:** End-to-end testing across services is genuinely hard
* "If you can't build a well-structured monolith, what makes you think microservices is the answer?" — Simon Brown

---

## Slide 16: The Debate — Industry Voices

* "Monoliths are the future" — Kelsey Hightower (Google), 2020
* "Don't even consider microservices unless you have a system too complex to manage as a monolith" — Martin Fowler, 2015
* Amazon Prime Video moved a microservice back to a monolith (2023) — reduced costs 90%
* **The truth:** Architecture is context-dependent. Microservices solve specific problems at specific scales. They are not inherently better.

---

## Slide 17: When to Transition — Decision Framework

* **Transition to microservices when you have:**
  * Clear, stable domain boundaries (you've run the monolith long enough to know)
  * A specific technical goal: independent scaling, independent deployment, technology diversity
  * Teams large enough to own individual services end-to-end
  * Mature CI/CD, monitoring, and infrastructure automation
* **Stay with a monolith when:**
  * You're still exploring the problem space
  * Your team is small
  * You don't have strong DevOps practices yet
  * "Because Netflix does it" is your only reason

---

## Slide 18: Transition Strategies

* **Ice cream scoop:** Extract one component at a time from the monolith. Start with the one that gives the most benefit.
* **Lego:** Keep the monolith, but build all new features as separate services.
* **Nuclear:** Rewrite everything from scratch as microservices. (Almost always a mistake.)
* **How to choose what to extract first:**
  * Most bang for the buck (performance bottleneck, scaling need)
  * Right size (well-defined boundary, limited dependencies)
  * Opportunity to adopt new technology

---

## Slide 19: Communication Patterns

* **Synchronous (request/response):**
  * REST APIs, gRPC
  * Immediate response required, low latency expected
  * Simple to understand, but creates coupling and cascading failures
* **Asynchronous (event-driven):**
  * Message queues (SQS, RabbitMQ), event buses (EventBridge, Kafka)
  * No immediate response required, resilient to downstream slowness
  * More complex to reason about, but better isolation
* **Choose based on:** Does the caller need to wait for the result?

---

## Slide 20: Data Ownership and Database Patterns

* **Principle:** Each microservice owns its own data store
* No shared databases — this is the hardest rule to follow and the most important
* **Migration strategies:**
  * Two-way replication during transition
  * Private Query API in front of the legacy database
  * Incremental data copy with dual-write patterns
* **The hard truth:** Data migration with zero downtime is one of the hardest problems in software engineering

---

## Slide 21: Security in a Distributed Architecture

* **Public APIs:** Secured with OAuth 2.0 and JWT tokens for stateless, cross-domain authentication
* **Service-to-service:** Can use mutual TLS or run on private networks — but always authenticate, even internally
* **Identity propagation:** Every request should carry user identity for audit and authorization
* **Secrets management:** More services = more secrets to manage. Use centralized vaults, rotate credentials automatically.
* **Attack surface:** More services = more network endpoints = more things to secure

---

## Slide 22: Observability for Distributed Systems

* **Logs:** Structured, correlated with request IDs, centralized (ELK, CloudWatch, Datadog)
* **Metrics:** Service-level indicators (latency, error rate, throughput) per service
* **Distributed Traces:** Follow a request across services (Jaeger, X-Ray, Honeycomb)
* **Health checks:** Every service exposes a health endpoint; orchestrator replaces unhealthy instances
* **Alerts:** Automated, actionable, routed to the right team. No alert fatigue.
* **Circuit breakers:** Stop calling a failing downstream service — fail fast, recover gracefully

---

## Slide 23: Case Study — MagicLabs (PhotoTales)

* **Phase 1 — Legacy mess:** PHP 5 on self-managed EC2, huge databases, passwords in code, zero tests, no CI/CD, manual deployments. Constant outages.
* **Phase 2 — Monolith:** Rewrote in Python/Django/PostgreSQL on Heroku. Stable, testable, deployable. But: slow image pipeline, manual infrastructure, growing team friction.
* **Phase 3 — Selective microservices:** "Scooped out" image processing to serverless (AWS Lambda). Result: 1M images processed in 5 minutes instead of 10 days. Cost dropped from $250 to $50.
* **Phase 4 — Event-driven architecture:** API Gateway + Lambda + DynamoDB (sync) → EventBridge triggers fleet of ML Lambdas + Kinesis/Athena analytics (async)
* **Lesson:** The monolith was the right first step. Microservices were the right next step — for the components that needed it.

---

## Slide 24: Monorepo vs. Polyrepo

* **Monorepo:** All projects in one repository. One timeline, unified CI/CD, easy cross-project refactoring.
  * Benefits: visibility, dependency management, consistency, shared tooling
  * Drawbacks: performance at scale, broken main affects everyone, noisy reviews
  * Requires strong tooling: Bazel, Nx, Turbo, Pants
* **Polyrepo:** One repo per service. Clear ownership, independent releases, smaller repos.
  * Benefits: autonomy, isolation, simpler per-repo CI
  * Drawbacks: dependency hell, inconsistent tooling, harder cross-cutting changes
* **Neither is universally better.** Choose based on team size, culture, and tooling maturity.

---

## Slide 25: Key Takeaways and Q&A

* **Start with a monolith.** For most apps, it's sufficient forever.
* **Transition to microservices** only when you have clear boundaries, a specific goal, and mature operations.
* **Architecture is about trade-offs**, not trends. Don't adopt microservices because of hype.
* **Security, observability, and data ownership** are harder in distributed systems — plan for them upfront.
* **Conway's Law is real:** Your architecture will mirror your org. Design both deliberately.
* Questions?
* Contact: [Speaker info]
