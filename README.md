![Baran Akgül · Computer Engineer](./horizon.svg)

[Portfolio · TR / EN](https://baranakgull.github.io/)  ·  [LinkedIn](https://www.linkedin.com/in/hbaran-akgul)  ·  [Report a security issue](https://github.com/baranakgull/.github/blob/main/SECURITY.md#2-how-to-report)

I build voice assistants, retrieval systems and automation tools. My work spans the models, backend services and deployment pipelines that bring them into everyday use.

## Selected work

| Project | What you can explore |
| --- | --- |
| [Interactive portfolio](https://github.com/baranakgull/baranakgull.github.io) | A bilingual site built around a single 3D scene that changes as you scroll. [View the site](https://baranakgull.github.io/) |
| [Shared CI workflows](https://github.com/baranakgull/.github) | Reusable checks for Python and Node.js projects, including tests, dependency review and secret scanning. |
| [CI sandbox](https://github.com/baranakgull/ci-sandbox) | A small Python project where I try workflow changes before rolling them out across repositories. |

## Architecture & system design

Whether I’m designing a web app, an AI assistant or an automation service, I start with three questions. Who can perform each action? Which component owns the data? What happens if a dependency fails?

<img src="./visuals/architecture.svg" width="100%" alt="An HTTPS API routes requests to application services that use data stores and queue background jobs. Identity, least privilege and audit logs span the system.">

- **Modularity** — I use SOLID principles and explicit contracts to keep business rules independent of databases, frameworks and external APIs. I test those rules in isolation.
- **Scale and performance** — I measure p95 latency and throughput to find bottlenecks before adding caches, queues or more service instances.
- **Reliability** — I set timeouts and limit retries. If a client repeats a request after a timeout, the service should recognize it and avoid doing the work twice.
- **Security by design** — I map trust boundaries and data flows, give each service only the permissions it needs and test what happens when access is denied.

## Project management & cost proposals

- **Planning** — Break the scope into deliverables, identify dependencies and agree on owners and review dates.
- **Estimating** — Compare supplier quotations in Excel using consistent units, quantities and currencies. Record assumptions, exclusions and quote validity.
- **Change control** — Show how a revision affects cost and schedule. A reviewer should be able to trace a changed total back to the quantity or unit price that moved.

## Inside a voice assistant

What should an assistant do when two documents give different answers? That question shapes how I think about retrieval and voice interfaces.

<img src="./visuals/voice.svg" width="100%" alt="Listen to the question, retrieve relevant passages, verify the evidence and reply.">

Suppose a caller asks, “When does the offer expire?” If the original offer and a revision list different dates, I’d have the assistant ask which version the caller means before reading out a deadline.

## Cybersecurity

I follow sensitive data from the first request through storage, background jobs and logs. One test I care about is whether a signed-in user can read another customer’s records by changing an ID. I check that boundary in the API, in exports and in AI retrieval.

| Area | What I focus on |
| --- | --- |
| Identity & access | Least privilege, multi-factor authentication, session expiry and tenant isolation |
| Web & API security | Object-level authorization, parameterized SQL, output encoding against XSS, CSRF protection, secure cookies and rate limits |
| Network security | HTTPS, network segmentation, packet analysis with Wireshark, FortiGate rule reviews and authorized testing with Nmap and Burp Suite |
| Software supply chain | Secret scanning, dependency reviews, restricted CI permissions and signed commits |
| AI & data privacy | Separating document content from instructions, limiting agent permissions and minimizing personal data in logs with KVKK and GDPR in mind |
| Incident response | Recognizing suspicious activity, containing exposure, rotating affected credentials and verifying recovery |

## Tools I use

<img src="./visuals/languages.svg" width="408" alt="Languages — Python, C# and Java"> <img src="./visuals/ml.svg" width="408" alt="Machine learning — PyTorch and OpenCV">

<img src="./visuals/delivery.svg" width="408" alt="Delivery — Docker, Linux and Azure"> <img src="./visuals/security.svg" width="408" alt="Security — Wireshark and Burp Suite">

<img src="./visuals/workflow.svg" width="408" alt="Version control and CI — Git and GitHub Actions"> <img src="./visuals/testing.svg" width="408" alt="Automated testing — pytest and Vitest">

## Currently exploring

I’m exploring multilingual voice interfaces, retrieval with vector databases and how to give AI agents narrowly scoped access to tools through the Model Context Protocol (MCP).

<img src="./visuals/dusk.svg" width="100%" alt="">

[Explore my portfolio](https://baranakgull.github.io/) · [Connect on LinkedIn](https://www.linkedin.com/in/hbaran-akgul)
