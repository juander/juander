<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/nome-escuro.svg">
  <img src="assets/nome-claro.svg" alt="Juan Paes" width="100%">
</picture>

**Software engineer.** PHP and TypeScript, architecture, modernizing legacy systems and building systems that use AI.

[Portfolio (in Portuguese)](https://juanpaes.pages.dev) | [LinkedIn](https://www.linkedin.com/in/juan-henrique-0588a0325) | [Email](mailto:juan.henrique.paes@gmail.com) | [Português](README.md)

## Process comes before technology

Before choosing a solution, I try to understand the problem, find where the flow gets stuck, learn the business rules and work out what cannot change. Improving anything outside the bottleneck does not change the result, no matter how new the tool is.

## Current work

**Tech Lead at a UFPE software lab**
- I lead the design and development of a service for a public-sector educational institution: a modular NestJS backend, a React frontend and a Moodle plugin in PHP.
- I designed the integration between Moodle and the backend with signed webhooks, idempotent processing and event reconciliation.
- I define the architecture, the team standards and the infrastructure with Docker, Kubernetes and Nginx. Decisions are recorded in ADRs.

**Back-end engineer at a software company**
- I migrate a PHP monolith piece by piece with the Strangler Fig pattern, without interrupting production.
- I integrated AI features through LLM APIs with the Saga pattern: if the provider goes down, the steps are compensated and the system keeps working.
- I set up a K3s cluster with ingress and monitoring, and decoupled critical modules into services that scale with HPA.
- I restructured directories with over 1 million files, reducing slow first reads on Ext4 and improving rsync backups.

## Projects

| Project | What it is |
|---|---|
| [FitCore](https://github.com/juander/user-service) | Gym management in microservices with RabbitMQ events. I wrote the user, training, finance, analytics and AI services. Academic, team project. |
| Voting over [TCP](https://github.com/yLukas077/tcp-vote), [UDP](https://github.com/juander/udp-vote) and [RabbitMQ](https://github.com/yLukas077/rabbit-net) | The same problem over three protocols, in Go, to compare what each choice costs. Academic, two-person project. |
| [CInbora Transparecer](https://github.com/juander/cinbora-impactar-transparencia) | API for an NGO transparency portal, a partnership between CIn-UFPE and Recife City Hall. I was a developer and the Product Owner. |
| [Redis Applications](https://github.com/juander/redis-applications) | Ranking, chat and locking in Python, to understand when Redis is the right answer. |
| [MedicalSoft](https://github.com/juander/medicalsoft) | Desktop clinic management in C++ with Qt. Academic, two-person project. |

## AI and agents

- **In use:** an MCP server in Python with 32 tools that lets me track my expenses by talking to an assistant.
- **Open source:** ten [merged pull requests in ARTEX](https://github.com/BaaRai/ARTEX/pulls?q=is%3Apr+author%3Ajuander), a multi-agent security testing platform. I contribute to the web interface.
- **Day to day:** agents with separate roles for research, implementation and review, with human approval before any external action.
- **Studying:** Evals, to measure whether an agent actually got better.

## Technologies

- **At work:** PHP, TypeScript, NestJS, React, Python, Shell, Oracle, MariaDB, Docker, Kubernetes, Nginx, Linux and OpenStack.
- **In projects:** Kotlin with Spring Boot, FastAPI, Laravel, Fastify, Go, C++ with Qt, RabbitMQ, Redis, PostgreSQL, MongoDB, Prometheus and Grafana.

## Education

BSc in Information Systems at the UFPE Center for Informatics, since 2024. I was a teaching assistant for Discrete Mathematics.

<img src="github-metrics.svg" alt="Contribution calendar for the past year">
