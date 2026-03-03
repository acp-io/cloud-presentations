# CI/CD and DevOps in Practice

**Target audience:** Computer science students with basic cloud and development awareness.
**Format:** ~25 slides, optimized for gamma.app generation.
**Narrative arc:** Why waterfall failed → Agile mindset → DevOps culture → CI/CD mechanics → IaC → Real-world examples → Hands-on lab.

---

## Slide 1: Title Slide

* **Title:** CI/CD and DevOps in Practice
* **Subtitle:** From "it works on my machine" to reliable, automated software delivery
* **Speaker:** [Name / Organization]

---

## Slide 2: Who Are We?

* Overview of the organization (e.g., 56k.Cloud)
* We've set up CI/CD pipelines for startups, enterprises, mobile apps, serverless systems, and legacy migrations
* We've seen what works — and what explodes at 2 AM

---

## Slide 3: Agenda

* Before Agile: the pain of predictive planning
* The Agile mindset (not just sprints)
* DevOps as culture, not a job title
* Continuous Integration: protecting the main branch
* Continuous Delivery & Deployment: shipping with confidence
* Infrastructure as Code: your environment in Git
* Branching strategies: Git Flow vs. Trunk-Based Development
* Security in the pipeline
* Observability: seeing what you shipped
* Real-world examples
* Hands-on lab: build a GitHub Actions pipeline

---

## Slide 4: Before Agile — Predictive Planning

* Traditional "Waterfall" development: freeze requirements → plan → build → long delay → deploy
* Yearly "heroic" deployment efforts: massive, complex releases pushed by exhausted teams
* **Expectation:** The plan predicts reality. **Reality:** Requirements change, timelines slip, the big release fails catastrophically.
* Feedback arrived months (or years) after decisions were made — too late to course-correct
* 🎯 *War story opportunity: a 2-year project that was obsolete by the time it shipped*

---

## Slide 5: The Agile Mindset

* "Our highest priority is to satisfy the customer through early and continuous delivery of valuable software." — Agile Manifesto, Principle #1
* **Adaptive planning:** Instead of predicting everything upfront, plan in short cycles. Learn. Adjust.
* **Valuable:** Meets customer expectations and improves the product
* **Continuous:** Deliver small increments often, throughout the life of the product
* Agile is NOT "we do sprints." It's a mindset for iterative delivery, learning, and responding to change.
* 🎯 *Anti-pattern: "Agile" teams that do 2-week sprints but still deploy quarterly*

---

## Slide 6: DevOps — Culture, Not a Job Title

* DevOps integrates development and operations to build, test, and release software faster and more reliably
* **It's about breaking down walls:**
  * Developers understand production. Ops understands the code.
  * Shared ownership: "you build it, you run it"
  * Tight feedback loops between writing code and seeing it in production
* **DevOps values:**
  * Transparency, trust, and collaboration within teams
  * More time solving new problems, less time on repetitive tasks
  * Feedback to avoid mistakes; blameless postmortems to learn from them
  * Continuous improvement — the process itself evolves

---

## Slide 7: The Blameless Postmortem

* When something goes wrong in production (and it will), the goal is to learn — not to blame
* **What happened?** Timeline of events
* **What was the impact?** Users affected, duration, revenue lost
* **Why did it happen?** Root cause analysis (often multiple contributing factors)
* **What will we do about it?** Concrete action items to prevent recurrence
* **Document it.** Share it. Never make the same mistake twice.
* 🎯 *This is operational empathy: the system you build is the system someone operates at 2 AM*

---

## Slide 8: Automation — The Technical Foundation

* Automated workflows running from version-controlled codebases are the backbone of DevOps
* **Automate everything:**
  * Build, test, and deployment to dev, staging, production
  * Infrastructure provisioning and database migrations
  * Documentation generation, dependency updates, security scans
* **"If it hurts, do it more often."** — The pain of manual processes is a signal to automate them.
* Manual steps are where errors hide. Every manual step is a future incident.

---

## Slide 9: Continuous Integration (CI) — Protecting the Main Branch

* Developers integrate changes into the main branch frequently (at least daily)
* **Every change triggers automated checks:**
  * Compile / build
  * Unit tests
  * Code quality and formatting checks (linting)
  * Static analysis and security scanning
* **The rule:** Any commit on main should be deployable to production at any time
* Changes must be small. Small changes = lower risk, easier debugging, faster reviews.

---

## Slide 10: What Makes a Good CI Pipeline

* **Fast:** Runs in minutes, not hours. If developers "switch context" while waiting, the pipeline is too slow.
* **Reliable:** Flaky tests that pass/fail randomly erode trust. Fix or remove them.
* **Clear:** Results displayed in a UI that supports peer review (PR checks, status badges)
* **Comprehensive:** Unit tests, linting, type checking, security scanning — catch problems before they reach production
* Tools: GitHub Actions, GitLab CI, Jenkins, CircleCI, Buildkite, and many more

---

## Slide 11: Continuous Delivery vs. Continuous Deployment

* **Continuous Delivery:** Every change to main is *deployable* at any time. Deployment may still require a manual approval.
* **Continuous Deployment:** Every change that passes the pipeline is automatically deployed to production. No human gate.
* Most teams start with Continuous Delivery and graduate to Continuous Deployment as confidence grows
* **CD pipelines often include more expensive tests:** integration tests, load tests, automated acceptance tests, canary deployments
* 🎯 *Key insight: CD is about confidence. The pipeline is your safety net — the more you trust it, the faster you ship.*

---

## Slide 12: The Deployment Pipeline — Anatomy

* **Trigger:** Git event (push to main, tag, pull request)
* **Build stage:** Compile, install dependencies, create artifacts (Docker image, app bundle)
* **Test stage:** Run test suites appropriate to this stage (fast tests first, expensive tests later)
* **Deploy stage:** Push to the target environment (dev → staging → production)
* **Verify stage:** Smoke tests, health checks, monitoring confirms the deployment is healthy
* **Rollback:** If verification fails, automatically or manually roll back to the previous version

---

## Slide 13: Deployment Strategies

* **Rolling deployment:** Gradually replace old instances with new ones. Zero downtime, but two versions coexist briefly.
* **Blue/Green:** Two identical environments. Deploy to the idle one, switch traffic when ready. Easy rollback.
* **Canary:** Route a small percentage of traffic to the new version. Monitor. Gradually increase if healthy.
* **Feature flags:** Deploy code to production but toggle features on/off without redeploying. Decouple deployment from release.
* Choose based on risk tolerance, rollback speed, and infrastructure complexity.

---

## Slide 14: Branching Strategies — Git Flow vs. Trunk-Based

* **Git Flow:** Long-lived feature branches, release branches, hotfix branches. Integration happens late.
  * Pros: Clear release process, good for versioned software (mobile apps, packaged products)
  * Cons: Merge conflicts accumulate, delays CI, "integration hell"
* **Trunk-Based Development:** Short-lived branches (hours to days). Merge to main multiple times a day.
  * Pros: Conflicts caught early, always integrated, enables true CI/CD
  * Cons: Requires discipline, feature flags, good test coverage
* **Recommendation:** Default to trunk-based development for cloud-native applications. Use feature flags to manage incomplete features.

---

## Slide 15: Infrastructure as Code (IaC)

* **The problem:** Clicking through cloud consoles to configure infrastructure is slow, error-prone, undocumented, and unreproducible.
* **The solution:** Define infrastructure in code. Store it in Git. Review changes in PRs. Deploy through pipelines.
* Tools: Terraform, Pulumi, AWS CloudFormation, Azure Bicep, Google Cloud Deployment Manager
* **The Git repository is the single source of truth** for how every environment (dev, staging, prod) is configured
* Same principles as application code: version control, code review, automated testing, CI/CD

---

## Slide 16: GitOps — IaC Meets CI/CD

* GitOps applies CI/CD principles to infrastructure management
* **The flow:** Change IaC code → PR review → Merge → Pipeline provisions/updates infrastructure
* Declarative: you describe the desired state, the tooling converges reality to match
* Audit trail: every infrastructure change is a Git commit
* Rollback: revert the Git commit, the pipeline rolls back the infrastructure
* **No more "who changed the firewall rule?" — Git knows.**

---

## Slide 17: Security in the Pipeline — Shift Left

* "Shift left" = catch security issues earlier in the development process, not after deployment
* **In CI:**
  * Static Application Security Testing (SAST): scan code for vulnerabilities
  * Dependency scanning: check for known vulnerabilities in libraries
  * Secret scanning: catch accidentally committed credentials
  * Container image scanning: check base images for CVEs
* **In CD:**
  * Infrastructure policy checks: ensure IaC follows security baselines
  * Compliance gates: block deployments that violate security policies
* **The pipeline is your last line of defense before production.** Use it.

---

## Slide 18: Observability — Seeing What You Shipped

* Deploying is not the end — it's the beginning of operating
* **The three pillars:**
  * **Logs:** Structured events from your application. Searchable, correlated with request IDs.
  * **Metrics:** Quantitative measures (latency, error rate, throughput, CPU, memory)
  * **Traces:** Follow a request through your system end-to-end
* **Alerts:** Automated, actionable notifications when metrics breach thresholds. No alert fatigue.
* **Dashboards:** Team-visible displays of system health
* 🎯 *Operational empathy: if you can't see it, you can't fix it. If you can't fix it fast, your users suffer.*

---

## Slide 19: Self-Hosted vs. Provider-Hosted Runners

* **Provider-hosted (e.g., GitHub-hosted runners):**
  * Managed by the CI provider, standardized environment
  * Billed per minute of usage
  * Need explicit permissions to access your cloud resources
  * Easy to start, limited customization
* **Self-hosted runners:**
  * Run inside your VPC with access to internal resources
  * You control the machine, software, and security
  * You pay for the infrastructure
  * More setup, more flexibility, better for heavy or specialized workloads

---

## Slide 20: The "Vibe Coding" Reality Check for CI/CD

* AI can generate a GitHub Actions workflow in seconds. But:
  * Will it cache dependencies properly? Will it handle secrets securely?
  * Does it know your deployment strategy, rollback procedure, or compliance requirements?
  * Will it set up proper test isolation, or will tests interfere with each other?
* **AI is a powerful accelerator — but the human must understand what the pipeline does and why.**
* A broken pipeline is a broken safety net. When the pipeline lies to you, you deploy bugs to production.
* 🎯 *Fundamentals: understand YAML, understand Git events, understand what each step does. Then use AI to go faster.*

---

## Slide 21: Example 1 — Serverless App (Aviator.club)

* Flight club application: 250+ members, 7 aircraft, built on AWS serverless
* **Stack:** AWS Lambda, DynamoDB, Cognito, Pulumi for IaC
* **CI/CD:** GitHub Actions deploys in ~25 seconds
* Code change → push → pipeline runs tests → deploys infrastructure + code → live in production
* **Lesson:** Serverless + IaC + fast pipelines = a small team can operate a production system with minimal overhead

---

## Slide 22: Example 2 — Mobile App CI/CD (Tenure Health)

* Cross-platform healthcare app built in Flutter
* **CI pipeline (PRs):** Test, lint, code coverage with Codecov — runs on Linux (cheaper)
* **CD pipeline (releases):** Triggered by version tags
  * Parses tag for environment, version, build number
  * Uses Fastlane to build, sign, and upload to Apple TestFlight and Firebase App Distribution
  * Sends notification to team Slack channel
* **Lesson:** Mobile CI/CD is uniquely painful (code signing, multiple platforms). Automation eliminates "Apple code signing hell."

---

## Slide 23: Example 3 — Legacy Migration (Enterprise .NET)

* Massive legacy .NET application: high tech debt, poor testing culture, long build times
* Moving from Git Flow to Trunk-Based Development — a cultural shift, not just a tooling change
* **Improvements:** Integrated SonarQube into Bitbucket/Jenkins pipeline for PR diff analysis. Blocked merges on quality/security gate failures.
* **Reality check:** The company still has a long road — CI is not just about tooling, it requires DevOps culture and discipline
* 🎯 *Lesson: You can't automate your way out of a culture problem. Tools enable good practices — they don't replace them.*

---

## Slide 24: Key Takeaways

* **Agile** is a mindset for iterative delivery, not a ceremony framework
* **DevOps** is a culture of shared ownership, not a job title or a toolchain
* **CI** protects the main branch — every commit must be deployable
* **CD** gives you confidence to ship — the pipeline is your safety net
* **IaC** makes infrastructure reproducible, reviewable, and recoverable
* **Security** belongs in the pipeline, not after deployment
* **Observability** is how you know what you shipped actually works
* The system you build is the system someone operates at 2 AM. Automate with empathy.

---

## Slide 25: Hands-on Lab — Build a GitHub Actions Pipeline

* **Goal:** Build a CI/CD pipeline to deploy a web app to GitHub Pages
* **Steps:**
  1. Fork the React.js demo counter-app to your personal GitHub account
  2. Configure GitHub Pages (Settings → Pages → select gh-pages branch)
  3. Create `.github/workflows/deploy.yml`
  4. Define trigger (`on: push` to main), runner (`ubuntu-latest`), and steps:
     * Checkout code (`actions/checkout`)
     * Set up Node.js (`actions/setup-node`)
     * Install dependencies (`npm ci`)
     * Build the project (`npm run build`)
     * Deploy to GitHub Pages
  5. Commit, push, and iterate until all steps pass
  6. Make a visible change to the app and verify it deploys automatically
* **You'll experience:** The feedback loop of CI/CD firsthand — break it, fix it, ship it.
