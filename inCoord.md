Decentralized and federated decision coordinator for global adaptation

### Basics
| Question | Answer |
| -------- | ------ |
| Where can the tool be found (GitHub etc.)? | GitHub / GitLab |
| Where are the tool docs (usage and installation)? | GitHub / GitLab |
| How is the tool licensed (open-source, commercial)? | Open-source (Apache-2.0) |

### Maturity
| Question | Answer |
| -------- | ------ |
| What is the development status of the tool (designed, implemented, released)? | Designed |
| At what Technology Readiness Level (TRL) would you evaluate the tool right now? | 1/2 |
| What TRL would you find desirable at the end of the project? | 3 |
| Do you have a release plan? <br> _Which features are you foreseeing for each release?_ | TBD |

### Tech stack
| Question | Answer |
| -------- | ------ |
| Is the tool stand-alone, or does it consist of multiple applications and services? <br> _Describe the architecture, if applicable._ | Composition of various services and agents |
| How is the tool invoked (CLI, GUI, Web)? | Probably mix of CLI and Web APIs |
| If the tool is a service, is it deployed and accessible somewhere, or can we deploy it? | Can be statically deployed, or dynamically |
| Which OS / distro does the tool require? | Linux |
| Does the tool have any special hardware requirements (CPU, RAM, GPU)? | TBD |
| Which technology stack does the tool use? | TBD |
| Does the tool need a database, and which one? | Probably KV storage and Knowledge Graph |
| What other prerequisites does the tool have (k8s etc.)? | Containers and bare-metal supported |

### Integration within INTEND
| Question | Answer |
| -------- | ------ |
| What are the expected inputs of the tool? | Observable measures of infrastructure, network, and usage, plus metrics regarding the data pipeline and its intents |
| What are the expected outputs of the tool? | Metrics for managing the infrastructures, networks, and usage, e.g., new CPU usage threshold for scaling/migrating. |
| How does the tool interact with the other tools in INTEND? | TBD |
