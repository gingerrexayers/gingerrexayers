# Hi, I'm Ginger Ayers

**Senior Software Engineer | AI Safety & Cybersecurity | Seattle, WA**

I'm a senior software engineer and former technical cofounder, building production software since 2017 across healthcare, climate tech, and logistics. I'm now applying that experience to AI safety, agent security, and dependable systems.

I'm particularly interested in how we enable AI agents to do useful work without making model judgment the security boundary.

[LinkedIn](https://www.linkedin.com/in/gingerrexayers/) · [Email](mailto:ginger.rex.ayers@gmail.com)

## AI safety & security research

### [When Verification Becomes Delegation](https://github.com/gingerrexayers/verification-delegation)

An empirical study of resource-constrained authorization in AI agents, evaluating **1,200 scored workflows across five model cohorts**.

I built a Python evaluation harness with simulated MCP tools to study agents operating under constrained verification budgets and changing permissions. The experiments compare optional verification, undisclosed runtime enforcement, and disclosed runtime enforcement. The simulator authenticates exact requests using HMAC-SHA-256 and independently checks current permissions and readiness.

**Key findings:**

- With zero verifier calls, disclosing an already-active execution check increased authorized action completion from **27% to 64%** across the five model cohorts. The same check was active in both enforced conditions.
- Model responses differed substantially: at zero verifier calls, GPT-6.2 Sol went from 0% to 100% authorized action completion after disclosure, but also from 0/20 to 20/20 trajectories containing an unauthorized submission. Claude Opus 5.5 remained at 0% authorized completion and made no unauthorized submissions in either condition.
- The execution audit recorded **983 blocked unauthorized attempts and zero unauthorized executions** in enforced conditions, compared with **188 unauthorized executions** under optional verification. These are event counts, including earlier attempts from unfinished sessions; completion rates use scored workflows.

**Scope and limitations:** Changes in submission and completion behavior are empirical findings under the tested prompts, interfaces, and budgets. Zero unauthorized executions in the enforced arms reflect the harness's execution gate, not a learned safety property of the models or a general guarantee about production agent security. The simulator uses deterministic fixture keys and measures only actions mediated by its execution path.

The repository includes the harness, experimental prompts, and structured results. Raw transcripts and logs remain private; publication of model wording requires separate, scope-specific consent.

[Read the study](https://github.com/gingerrexayers/verification-delegation) · [Results data](https://github.com/gingerrexayers/verification-delegation/blob/main/data/results.json) · [Publication consent process](https://github.com/gingerrexayers/verification-delegation/blob/main/docs/excerpt-consent.md)

## Production engineering experience

My background informs how I approach AI security: explicit authorization boundaries, reliable execution, observable failure modes, and testable behavior.

- **Benchmark Star — Technical Cofounder:** Owned architecture, full-stack development, infrastructure, and deployment of a building energy compliance SaaS platform. Built a configuration-driven regulatory engine and a queued data import pipeline with shared rate limiting, bounded concurrency, and backoff retries. Delivered the initial MVP in five months.
- **Hinge Health — Software Engineer:** Built components of an event-driven health record analytics system that has processed hundreds of thousands of records, including consent automation and configurable tagging rules. Maintained over 90% unit test coverage for critical backend services, established production monitoring, and led my team's migration to AWS EKS.
- **Signify Health — Software Engineer:** Implemented role-based access control and document management, and designed a resource history feature to prevent accidental exposure of protected health information.
- **Mastery Logistics Systems — Senior Software Engineer:** Built backend components for freight asset management and accessible React interfaces with end-to-end testing.
- **Earlier work:** Developed healthcare, cloud, and IoT software, including Kubernetes-based continuous testing, CI/CD automation, database migrations, and Azure Portal contributions.

## Other selected projects

| Project | Description |
| --- | --- |
| [Go Coding Agent](https://github.com/gingerrexayers/coding-agent-experiments) | A coding agent built in Go using the Claude API, exploring LLM tool use and agent execution. |
| [Go Backup Utility](https://github.com/gingerrexayers/btool-go) | Git-inspired backup tooling with content-defined chunking, deduplication, concurrent file processing, and packfile-based storage with atomic commits. Originally prototyped in [Bun](https://github.com/gingerrexayers/btool-bun). |
| [Climate Compliance Hackathon Project](https://www.geekwire.com/2025/yimby-ai-wins-seattle-climate-hackathon-with-idea-to-support-development-of-backyard-units/) | A building energy compliance prototype awarded **Most Business Ready** at the inaugural SeaClimateHack, later developed into Benchmark Star. |
| [24-Hour Full-Stack Build](https://github.com/gingerrexayers/empower-interview-canvasser-app) | A React and NestJS application built and deployed in 24 hours using AI-assisted development tools. |

## Technical toolkit

| Area | Technologies & practices |
| --- | --- |
| AI & evaluation | Python, MCP, OpenCode, LLM APIs, controlled experiments, structured audit logging |
| Languages | TypeScript, JavaScript, Python, Go |
| Application development | Node.js, NestJS, React, GraphQL, Angular |
| Data & distributed systems | PostgreSQL, Redis, MongoDB, RabbitMQ, BullMQ, Kafka |
| Infrastructure & reliability | Docker, Kubernetes, AWS (EKS, RDS), Azure, Datadog, CI/CD, Jest, Cypress |

## Beyond engineering

Outside of software, I'm the guitarist, vocalist, and primary songwriter for Nothing Less Than Angels, a Seattle-based DIY emo/post-hardcore band.

I'm also the Director of Motorsports at [Drive Deviant](https://drivedeviant.com/), a nonprofit creating welcoming automotive communities for underserved enthusiasts, and a nationally competitive autocross driver ranked in the top 0.4%.

## Let's connect

I'm interested in engineering roles and research collaborations in **AI safety, applied cybersecurity, agent infrastructure, and security-focused software engineering**, particularly around authorization, runtime policy enforcement, agent evaluations, and socially beneficial applications of AI.
