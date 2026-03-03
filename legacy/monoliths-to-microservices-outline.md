# Understanding Monolithic and Microservice Architectures

---

## Agenda

- Overview of key concepts related to monolithic and microservice architectures
- Use case of a service built for a client
- Discussion of the architectural choices made developing this service
- Monorepo vs. polyrepo strategies

---

## Definitions

- **Service**: A software component that delivers a specific functionality
- **Web Service**: A service accessible over the web using HTTP/HTTPS, communicates with other web services using standard text-based formats (JSON, XML)
- **Web Application**: A complete application with a GUI accessible via a browser, may be composed of one or more web services

---

## Scenario: Building a Startup Web App

- You've just been hired by a startup to work on development of a web application
- The team is small: a few frontend and backend developers and a UI/UX designer
- Starting from scratch with a short deadline to deploy a Minimum Viable Product (MVP)

---

## Phase 1: Building the Monolith

A single application containing all components:

- User interface
- Business logic (Payment, Orders, Accounts, Inventory, Products)
- Data access layer
- Database

---

## Building a Monolith: Advantages

- Easy to understand, develop and deploy: 1 service on 1 server
- Single codebase
- Simple to test
- Simple to deploy
- Perfect for a small team
- Good for projects in the exploratory phase
- Helps identify domain boundaries

---

## Phase 2: Product Launch

- D-Day of the official public launch arrives
- Marketing campaigns begin and industry journalists test the service
- After some load balancing issues and minor downtime, the service runs smoothly

---

## Phase 3: Growing Pains

Over time, the service grows while the dev team is:

- Fixing bugs
- Implementing new features: dashboard, mobile app, smart search, ML/GenAI
- Continuously improving the app based on user analytics
- Fixing load time issues during peak times
- Refactoring tech debt
- Hiring more team members

---

## Monolith Disadvantages

- **Reliability risk**: A single point of failure can take down the entire service
- **Large codebase**: Tests and deployment pipelines become slower
- **Hard to integrate updates**: Early tech decisions are difficult to reverse
- **Cannot scale independently**: No way to scale different parts of the app separately
- **Unclear boundaries**: Growing team begins stepping on each other's toes
- **Lack of discipline**: Tempting to write "hacks" without real barriers between components

---

## Phase 4: Moving Towards a Service-Oriented Architecture (SOA)

What if the monolith could be divided into small services so that:

- Teams could work on different parts independently
- Strict domain boundaries could be defined
- Services could be reused
- Services can be scaled independently

---

## Service-Oriented Architecture (SOA)

- Term appeared in the late 1990s, peaked in mid to late 2000s
- No clear standard technical definition, just high-level concepts
- SOA integrates reusable software components that are separately deployed and maintained, allowing them to communicate across different systems

---

## SOA and the Enterprise

- Widely adopted at the enterprise level to loosely couple software across departments (Marketing, Accounting, Inventory, Billing, HR, Payroll)
- Companies run legacy software in various languages and frameworks
- Inter-service communication solutions evolved over time: CORBA (1991), DCOM (1996), ESB (2002)

---

## Enterprise Service Bus (ESB)

- Heavy and configurable communication layer for transforming and routing messages between services
- Individual services are not aware of other services, just the ESB
- Sold to companies by large vendors (IBM, Oracle, etc.)
- SOA as a style is interesting, but its enterprise implementation is not suitable for modern apps

---

## 2010 and Onward: Industry Shift

- Smartphones, IoT, social networks, SaaS goes mainstream, cloud computing
- Rise of companies providing single "online experiences" via web/mobile apps (Netflix, Airbnb, Facebook)
- As apps became larger, companies looked for better ways to design their services

---

## Microservices

- Term first appeared in 2012
- An evolution or variant of SOA, focused on the app level
- A large application is implemented as a suite of small services, each focused on a specific business function

---

## Microservice Architecture Principles

- Each microservice is decoupled, has complete ownership of its data, and is deployed independently
- Strong focus on DevOps and Continuous Delivery
- Inter-service communication uses lightweight REST APIs or simple messaging (no heavy ESBs)
- A microservice should not be too big (no strict size limit)
- Freedom to choose technologies that best suit each service's function
- Failure isolation: if one microservice goes down, the others should still run

---

## Microservice Architecture Trade-Offs

- **Lack of observability**: Difficult to get an overview of the entire system when debugging
- **Performance**: Remote inter-service calls can slow down overall performance
- **DevOps costs**: Requires a team with strong DevOps background for deployment and monitoring
- **Overall complexity**

---

## An Active Debate in the Industry

- "Monoliths are the future" — Kelsey Hightower, Google, 2020
- "Don't even consider microservices unless you have a system that's too complex to manage as a monolith" — Martin Fowler, 2015
- "If you can't build a well-structured monolith, what makes you think microservices is the answer?" — Simon Brown, 2016
- Counterpoint: Companies like Spotify and AWS advocate for microservices at scale

---

## Practical Case Study: MagicLabs

The world's first AI-powered photo book design service.

**Technology Adoption Lifecycle**: Idea → Foundations → Acceleration → Optimisation → Reinvention

**Product Evolution**:
1. Photo Scanning
2. Photo Book Design (manual)
3. Photo Book Design (AI)
4. Photo Book Design (GenAI)

---

## The Legacy System

A complex system with multiple frontends and backends:

- Public Website, Mobile App (Viewer), Mobile App (Editor), Designer WebApp, Storyboarding WebApp, Designer Backend
- APIs: Design Request API, "Not So Private" API
- Rendering Engine, Layout Engine
- Databases: MySQL, MongoDB
- Storage: AWS S3

---

## Technical Debt

- PHP 5 on self-managed AWS EC2 instances
- Huge self-hosted MySQL and MongoDB databases
- Massive SQL queries
- Hacked features, passwords in code, "SQL query endpoints"
- Cron jobs everywhere
- Zero tests, no CI/CD pipeline, complex manual deployment
- Improper use of VCS, poor documentation, unused running instances

---

## The Problem

- The old system had basically every problem one can think of
- Many outages, difficulty meeting deadlines during peak periods
- Frustration, unhappy management, exhausted developers
- More time spent fixing bugs in PROD than improving the service
- How to continue and meet the business objectives?

---

## Transition to Monolith: Why?

1. We didn't work on the legacy system's development — we need to understand application boundaries
2. The legacy system is a castle of cards — better not touch it
3. Migrating or rewriting the modules will be faster and make them testable

---

## Transition to Monolith: Technology Stack

- **Python**: Preferred language for server code, most popular for AI
- **Django**: The web framework for perfectionists with deadlines
- **PostgreSQL**: Relational database with JSON field support
- **Redis**: In-memory cache and message broker
- **Celery**: Distributed task queue for background processing
- **AWS S3**: File storage for static and user content

---

## The Monolith Architecture

A centralized "MagicBook Engine" monolith containing:

- User Accounts, Image Algorithms, Design Algorithms
- Messaging, Payment, Printing
- Backed by PostgreSQL, Redis, AWS S3, SES
- Hosted on Heroku PaaS

---

## Monolith Pain Points

- Difficult to maintain and deploy to different brand environments
- Too many developers working on the same codebase
- Slow photobook creation pipeline (sequential processing)
- Infrastructure created manually (Heroku + AWS console)

---

## Should We Transition to Microservices?

**Pros:**
- Smaller pieces, smaller independent teams
- Easier to scale, aligned with Cloud strategy
- Increased performance (use the best tool for the task)

**Cons:**
- Increased complexity, coordination and communication
- Distributed data
- Harder to automate end-to-end testing

---

## Transition Strategies

- **Ice cream scoop**: "Scoop out" components from the Monolith
- **Lego**: Microservices only for new modules
- **Nuclear**: Rewrite the entire application into microservices

---

## Communication / Networking

**Synchronous** (service-to-service calls):
- Immediate response required, low response time expected, high availability required

**Asynchronous** (messaging systems like Kafka, SQS):
- No immediate response required, long processing time possible, "part-time" availability possible

---

## Security / Authentication

- Public APIs secured using oAuth and JSON Web Tokens (JWT)
- JWTs allow stateless, cross-domain authentication
- Service-to-service communication can be "open" on private networks
- Having a way to identify a user for each request has proven useful

---

## Database Considerations

- Each microservice should own its own database
- During migration, data migration is a hard problem, especially with zero downtime
- Strategies: 2-way replication, private Query API in front of old database, incremental data copy scripts

---

## Monitoring

- **Observability**: Apps produce metrics, events, logs
- **Health checks**: Verify apps respond within specified time
- **Alerts**: Automated alerts to detect or predict incidents
- **Dashboards**: Collect and display important metrics
- **Circuit breakers**: Stop calling unresponsive services

---

## Which Service to "Scoop" First?

Three criteria:
- Most bang for the buck
- The right size
- Adopt new technologies

---

## Case: Image Processing — Monolith vs Serverless

**Monolith**: Fixed instances, slow scaling, server always on, slow under load
- Celery tasks on Heroku: 10s/image, 1M images = 10 days ($250)

**Serverless Microservice**: Infinite scaling, fast scaling, pay-per-use
- AWS Lambda: 1.5s/image, 1M images = 5 minutes ($50)

---

## Modern Architecture and Tooling

- **Serverless Framework**: Full serverless app lifecycle management, open source CLI, YAML service definition, multiple cloud providers and languages
- **Reference Architecture by Gruntwork**: Infrastructure as Code in Terraform, designed for high availability, scalability, security, and maintainability

---

## Monorepo vs Polyrepo

A monorepo is a version-controlled repository holding many projects — often logically independent and run by different teams.

**Benefits**: Visibility, dependency management, consistency, shared timeline, implicit CI, unified CI/CD

**Drawbacks**: Performance at scale, broken main affects everyone, steeper learning curve, large data volumes, noisy code reviews

---

## Monorepo Tooling

- **Bazel** (Google): Multi-language, builds and tests at scale
- **Pants** (Twitter/Foursquare/Square): Python-focused
- **RushJS** (Microsoft): JavaScript monorepo manager
- **Nx**: Next-generation build system with monorepo support
- **Turbo** (Vercel): Frontend toolchain, written in Rust

---

## Final Thoughts

- Always start a new idea with a Monolith (for most apps, a monolithic architecture is sufficient)
- Transition to Microservices once you have identified clear application boundaries and have a business or technical goal
- Manage your codebase (packages, libraries, apps, IaC) in a Monorepo, using appropriate tooling and developer culture
