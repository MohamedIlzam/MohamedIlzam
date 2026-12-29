<p align="center">
  <img src="./assets/profile-hero-v4.svg" width="100%" alt="Mohamed Ilzam — Computer Science undergraduate at SLIIT; Software Engineering, Artificial Intelligence and Distributed Systems" />
</p>

<p align="center">
  <a href="https://mohamedilzam.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-mohamedilzam.vercel.app-101413?style=flat-square&amp;logo=vercel&amp;logoColor=a4e6c5" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/ilzam-ibrahim"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:mohammedilzam0@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-334155?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Email"/></a>
</p>

## About me

I'm a BSc (Hons) Computer Science undergraduate at SLIIT, building reliable backend and distributed systems, grounded applied-AI features, and tested full-stack applications. I actively contribute to upstream open-source projects across TypeScript, Go, Java, and Python—focusing on end-to-end reproduction, security invariants, and regression coverage.

I'm currently exploring software engineering and applied AI internship opportunities.

## Engineering focus

| Software Engineering | Distributed Systems |
| :--- | :--- |
| Backend APIs, domain workflows, authentication, relational modeling and full-stack development. | Event-driven microservices, replication, consistency levels, idempotency and active read repair. |
| **Artificial Intelligence** | **Cloud & Reliability** |
| LLM tool calling, retrieval-augmented generation, deterministic data processing and classical AI algorithms. | Docker, Azure, CI/CD, browser automation, integration tests and deployment troubleshooting. |

## Selected engineering projects

<p align="center">
  <img src="./assets/engineering-systems-v4.svg" width="100%" alt="Animated conceptual illustrations of Custodian event streaming, distributed messaging replication, CalTrack AI orchestration, and OVERRIDE Expectimax search"/>
</p>

<sub>Conceptual architecture illustrations — not live telemetry or complete deployment diagrams.</sub>

### 01 · Custodian — Client Lifecycle Management

Four-service, event-driven platform for client engagements, documents, approvals and audit reporting. **Team project.**

My contributions include tenant-scoped lifecycle and approval workflows, SHA-256 hash-chain audit verification and PDF reporting, Kafka-compatible Azure Event Hubs integration, and Selenium-backed CI/CD workflows.

`.NET 9` · `C#` · `React` · `MySQL` · `Kafka` · `Azure` · `Selenium`

[Source code](https://github.com/Shajeeve567/Custodian---Client-Life-Cycle-Management-Platform) · [Live demo](https://custodian-client-life-cycle-managem.vercel.app/)

### 02 · Distributed Messaging System

Three-node replicated messaging cluster built around consistency and failure recovery. **Team project.**

I implemented tunable ONE / QUORUM / ALL consistency, HLC-ordered asynchronous active read repair, pooled MySQL persistence for messages and idempotency records, and an in-memory LRU cache.

`Java` · `gRPC` · `Protocol Buffers` · `MySQL` · `HikariCP`

[Source code](https://github.com/aruns-ue25/DS-Messaging-System) · [Live demo](https://ds-messaging-system.onrender.com/)

### 03 · CalTrack — AI-assisted nutrition

A nutrition and progress-tracking platform tailored to Sri Lankan food. **Personal project, in active development.**

Built meal tracking with deterministic nutrition calculations, Gemini function calling against authenticated backend tools, pgvector retrieval, and Redis-backed rate limiting. The architecture separates factual computations from model-generated responses.

`Next.js` · `NestJS` · `TypeScript` · `Gemini` · `PostgreSQL / pgvector` · `Redis` · `Prisma`

[Source code](https://github.com/MohamedIlzam/CalTrack) · [Staging demo](https://caltrack-staging-web.vercel.app/)

### 04 · OVERRIDE — Adaptive game AI

Collaborative sci-fi FPS exploring intelligent agent behavior in Unity.

My main contribution is the Warden's depth-2 Expectimax decision system, including probabilistic player-response modeling and integration with perception and gameplay logic. I also created Blender assets for the Warden, Wisp drone, Seeker, gun and terminal.

`Unity` · `C#` · `Expectimax` · `Blender`

[Source code](https://github.com/Shajeeve567/OVERRIDE)

### 05 · Kodikara Bake House — Operations platform

Full-stack bakery management application covering inventory, deliveries, sales and reporting.

Contributed secured account workflows, REST modules, driver–vehicle relationship redesign, Cypress browser checks, and Docker/cloud deployment troubleshooting.

`Java` · `Spring Boot` · `Spring Security` · `React` · `MySQL` · `Docker`

[Source code](https://github.com/MohamedIlzam/Bakery-Management-System-Project) · [Live demo](https://bakery-management-system-project.vercel.app/)

## Open-source contributions

### Merged

<table>
  <thead>
    <tr>
      <th align="left">Project</th>
      <th align="left">Contribution</th>
      <th align="center">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap>
        <img src="./assets/logos/openclaw.svg" width="26" height="26" align="absmiddle" alt="OpenClaw logo" />&nbsp;&nbsp;<strong>OpenClaw</strong><br/>
        <sub><a href="https://github.com/openclaw/openclaw/pull/232153">PR #232153</a></sub>
      </td>
      <td>Stopped unsolicited <code>subagent_settle</code> creator wakes when async follow-ups finish in independent <code>sessions_create</code> sessions (closes <code>#232078</code>), with unit and Gateway E2E coverage.</td>
      <td align="center"><img src="https://img.shields.io/badge/Merged-2da44e?style=flat-square" alt="Merged" /></td>
    </tr>
    <tr>
      <td nowrap>
        <img src="./assets/logos/openclaw.svg" width="26" height="26" align="absmiddle" alt="OpenClaw logo" />&nbsp;&nbsp;<strong>OpenClaw</strong><br/>
        <sub><a href="https://github.com/openclaw/openclaw/pull/229292">PR #229292</a> · <a href="https://github.com/openclaw/openclaw/pull/226249">orig. #226249</a></sub>
      </td>
      <td>Diagnosed a missing-credential crash in scoped auth-profile lookups (<code>#226056</code>), supplied a compiled CLI reproduction, and co-authored the regression test landed in the prepared-reader fix on <code>main</code>.</td>
      <td align="center"><img src="https://img.shields.io/badge/Merged-Co--authored-2da44e?style=flat-square" alt="Merged, co-authored" /></td>
    </tr>
    <tr>
      <td nowrap>
        <img src="./assets/logos/wso2.png" width="26" height="26" align="absmiddle" alt="WSO2 logo" />&nbsp;&nbsp;<strong>WSO2 Gateway Controllers</strong><br/>
        <sub><a href="https://github.com/wso2/gateway-controllers/pull/498">PR #498</a></sub>
      </td>
      <td>Fixed whitespace-only segments between punctuation marks being counted as phantom sentences in Go <code>sentence-count-guardrail</code> validation (<code>wso2/api-platform#4600</code>), with regression tests.</td>
      <td align="center"><img src="https://img.shields.io/badge/Merged-2da44e?style=flat-square" alt="Merged" /></td>
    </tr>
    <tr>
      <td nowrap>
        <img src="./assets/logos/wso2.png" width="26" height="26" align="absmiddle" alt="WSO2 logo" />&nbsp;&nbsp;<strong>WSO2 Gateway Controllers</strong><br/>
        <sub><a href="https://github.com/wso2/gateway-controllers/pull/537">PR #537</a></sub>
      </td>
      <td>Updated <code>host-rewrite</code> v1.0 &amp; v1.1 docs to document <code>:</code> in allowed host characters, matching the validation schema for <code>host:port</code> values (<code>wso2/api-platform#4355</code>).</td>
      <td align="center"><img src="https://img.shields.io/badge/Merged-2da44e?style=flat-square" alt="Merged" /></td>
    </tr>
    <tr>
      <td nowrap>
        <img src="./assets/logos/opencourtvision.svg" width="26" height="26" align="absmiddle" alt="OpenCourtVision logo" />&nbsp;&nbsp;<strong>OpenCourtVision</strong><br/>
        <sub><a href="https://github.com/voantony/OpenCourtVision/pull/96">PR #96</a></sub>
      </td>
      <td>Implemented regression tests protecting human-corrected scores during AI rescoring, validating input immutability and model-write restrictions through mutation testing.</td>
      <td align="center"><img src="https://img.shields.io/badge/Merged-2da44e?style=flat-square" alt="Merged" /></td>
    </tr>
  </tbody>
</table>

### Open / under review

<table>
  <thead>
    <tr>
      <th align="left">Project</th>
      <th align="left">Submitted contribution</th>
      <th align="center">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap>
        <img src="./assets/logos/wso2.png" width="26" height="26" align="absmiddle" alt="WSO2 logo" />&nbsp;&nbsp;<strong>WSO2 Carbon API Management</strong><br/>
        <sub><a href="https://github.com/wso2/carbon-apimgt/pull/14099">PR #14099</a> · <a href="https://github.com/wso2/carbon-apimgt/pull/14075">PR #14075</a></sub>
      </td>
      <td>Fixed Model Failover reusing stale AWS SigV4 headers on retry (<code>#14099</code>) and MCP server endpoint-security custom parameter handling &amp; credential validation (<code>#14075</code>).</td>
      <td align="center"><img src="https://img.shields.io/badge/Open-334155?style=flat-square" alt="Open" /></td>
    </tr>
    <tr>
      <td nowrap>
        <img src="./assets/logos/wso2.png" width="26" height="26" align="absmiddle" alt="WSO2 logo" />&nbsp;&nbsp;<strong>WSO2 Carbon Identity Framework</strong><br/>
        <sub><a href="https://github.com/wso2/carbon-identity-framework/pull/8480">PR #8480</a></sub>
      </td>
      <td>Fixed missing deleted users in role-membership audit logs while preserving username masking, verified with regression tests and live SOAP reproduction.</td>
      <td align="center"><img src="https://img.shields.io/badge/Open-334155?style=flat-square" alt="Open" /></td>
    </tr>
    <tr>
      <td nowrap>
        <img src="./assets/logos/pylint.png" width="26" height="26" align="absmiddle" alt="Pylint logo" />&nbsp;&nbsp;<strong>Pylint / Pyreverse</strong><br/>
        <sub><a href="https://github.com/pylint-dev/pylint/pull/11834">PR #11834</a></sub>
      </td>
      <td>Recursive subclass visualization via <code>--all-derived</code>, including multiple/diamond inheritance cases, regression tests, and docs.</td>
      <td align="center"><img src="https://img.shields.io/badge/Open-334155?style=flat-square" alt="Open" /></td>
    </tr>
    <tr>
      <td nowrap>
        <img src="./assets/logos/cognee.png" width="26" height="26" align="absmiddle" alt="Cognee Community logo" />&nbsp;&nbsp;<strong>Cognee Community</strong><br/>
        <sub><a href="https://github.com/topoteretes/cognee-community/pull/196">PR #196</a></sub>
      </td>
      <td>Nuclino data-source connector with workspace discovery, incremental synchronization, and upstream deletion propagation.</td>
      <td align="center"><img src="https://img.shields.io/badge/Open-334155?style=flat-square" alt="Open" /></td>
    </tr>
  </tbody>
</table>

## Technologies

**Languages**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C%23](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-334155?style=flat-square)

| Area | Tools and frameworks |
| :--- | :--- |
| Backend | ASP.NET Core, Spring Boot, NestJS, Node.js, REST, gRPC |
| Frontend | React, Next.js, Tailwind CSS |
| Data & messaging | PostgreSQL, MySQL, Redis, pgvector, Kafka, Azure Event Hubs, Prisma, JPA |
| AI & algorithms | Gemini, LLM tool calling, RAG, Expectimax |
| Cloud & delivery | Docker, Azure, GitHub Actions, Vercel, Render |
| Testing | Selenium, Cypress, Jest, pytest |
| CS foundations | C, Flex/Bison, OpenMP, MPI, CUDA |

<details>
<summary><b>More projects &amp; computer science experiments</b></summary>

| Project | Focus |
| :--- | :--- |
| [SkillShare](https://github.com/aruns-ue25/Skill-Share) | Dynamic multi-criteria search using Spring Data JPA Specifications |
| [TaskLang++](https://github.com/MohamedIlzam/TaskLang-Assignment) | Task-oriented DSL, lexical analysis, parsing and validation in C |
| [BrandForge](https://github.com/MohamedIlzam/BrandForge-app) | Interactive React workspace, typed state and live design previews |
| [Phone Transfer](https://github.com/MohamedIlzam/phone-transfer) | Flask-based local-network file transfer and QR pairing |
| [POD Phrase Checker](https://github.com/MohamedIlzam/pod-phrase-check) | Hybrid rule-based and AI-assisted phrase screening |

</details>

---

<p align="center"><sub>Build with purpose. Engineer with precision.</sub></p>
