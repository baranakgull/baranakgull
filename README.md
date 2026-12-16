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

I start with a question about failure. If a supplier updates a price while a proposal is under review, what should change?

<img src="./visuals/architecture.svg" width="100%" alt="Example design. A proposal API sends revisions to a pricing module. The module saves a versioned estimate and queues an Excel export.">

I’d keep the approved estimate intact and calculate a new revision. The pricing rules stay independent of the API and Excel. If an export fails, a worker can retry it using the same revision without recalculating prices.

**Engineering principles** · Security first, least privilege, SOLID and loosely coupled modules. I like to write a failing test for a business rule before implementing it.

## Project management & cost proposals

- **Planning** — Break the scope into deliverables, identify dependencies and agree on owners and review dates.
- **Estimating** — Compare supplier quotations in Excel using consistent units, quantities and currencies. Record assumptions, exclusions and quote validity.
- **Change control** — Show how a revision affects cost and schedule. A reviewer should be able to trace a changed total back to the quantity or unit price that moved.

## Inside a voice assistant

What should an assistant do when two documents give different answers? That question shapes how I think about retrieval and voice interfaces.

<img src="./visuals/voice.svg" width="100%" alt="Listen to the question, retrieve relevant passages, verify the evidence and reply.">

Suppose a caller asks, “When does the offer expire?” If the original offer and a revision list different dates, I’d have the assistant ask which version the caller means before reading out a deadline.

## Cybersecurity

For the voice assistant, my first security question is whether the caller may access the offer at all. I’d check permissions before retrieving any text and test that another customer’s documents stay out of the answer.

| Area | What I focus on |
| --- | --- |
| Web & API security | Object-level authorization, parameterized SQL, output encoding against XSS, CSRF protection, secure cookies and rate limits |
| Network security | Packet analysis with Wireshark, FortiGate rule reviews and authorized testing with Nmap and Burp Suite |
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
