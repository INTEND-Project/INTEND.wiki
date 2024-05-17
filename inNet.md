AI-powered intent-based networking

### Basics
| Question | Answer |
| -------- | ------ |
| Where can the tool be found (GitHub etc.)? | TBD / OCI images |
| Where are the tool docs (usage and installation)? | Will be available with project deliverables |
| How is the tool licensed (open-source, commercial)? | TBD / open-source |

### Maturity
| Question | Answer |
| -------- | ------ |
| What is the development status of the tool (designed, implemented, released)? | Partially implemented |
| At what Technology Readiness Level (TRL) would you evaluate the tool right now? | 3 |
| What TRL would you find desirable at the end of the project? | 4-5 |
| Do you have a release plan? <br> _Which features are you foreseeing for each release?_ | TBD |

### Tech stack
| Question | Answer |
| -------- | ------ |
| Is the tool stand-alone, or does it consist of multiple applications and services? <br> _Describe the architecture, if applicable._ | Spring-based services |
| How is the tool invoked (CLI, GUI, Web)? | Web API (OpenAPI schema will be available) |
| If the tool is a service, is it deployed and accessible somewhere, or can we deploy it? | Yes, `docker compose` |
| Which OS / distro does the tool require? | Linux (probably Ubuntu) or Docker |
| Does the tool have any special hardware requirements (CPU, RAM, GPU)? | TBD, depends on ML part |
| Which technology stack does the tool use? | N/A |
| Does the tool need a database, and which one? | Postgres |
| What other prerequisites does the tool have (K8s etc.)? | Containers and bare-metal supported |

### Integration within INTEND
| Question | Answer |
| -------- | ------ |
| What are the expected inputs of the tool? | Network performance objectives (latency, data rates, jitter, etc.) <br> Targeted coverage area <br> Network reliability |
| What are the expected outputs of the tool? | Configuration/management of SDN controllers/5G core to match the received intent <br> Intent reports with the metrics/indicators and the targeted objectives <br> Intent validity and syntax verification |
| How does the tool interact with the other tools in INTEND? | TBD |
