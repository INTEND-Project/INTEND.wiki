Intelligent data placement and storage management in cloud and edge

### Basics
| Question | Answer |
| -------- | ------ |
| Where can the tool be found (GitHub etc.)? | GitHub / Docker / TBD |
| Where are the tool docs (usage and installation)? | GitHub / TBD |
| How is the tool licensed (open-source, commercial)? | Open-source / TBD|

### Maturity
| Question | Answer |
| -------- | ------ |
| What is the development status of the tool (designed, implemented, released)? | Designed |
| At what Technology Readiness Level (TRL) would you evaluate the tool right now? | 2 |
| What TRL would you find desirable at the end of the project? | 4 |
| Do you have a release plan? <br> _Which features are you foreseeing for each release?_ | TBD |

### Tech stack
| Question | Answer |
| -------- | ------ |
| Is the tool stand-alone, or does it consist of multiple applications and services? <br> _Describe the architecture, if applicable._ | Multiple components |
| How is the tool invoked (CLI, GUI, Web)? | REST API |
| If the tool is a service, is it deployed and accessible somewhere, or can we deploy it? | Deployable |
| Which OS / distro does the tool require? | Ubuntu |
| Does the tool have any special hardware requirements (CPU, RAM, GPU)? | TBD |
| Which technology stack does the tool use? | TBD |
| Does the tool need a database, and which one? | Neo4j |
| What other prerequisites does the tool have (K8s etc.)? | Flexible / depends on the use-case |

### Integration within INTEND
| Question | Answer |
| -------- | ------ |
| What are the expected inputs of the tool? | User intent, requirements, policies, system state (e.g., storage spaces/locations) |
| What are the expected outputs of the tool? | A solution providing the best configuration of storage system (object stores) given the current system state. <br> A set of instructions to carry out as a result. |
| How does the tool interact with the other tools in INTEND? | Possible interactions with inChat, inGraph, inGen, inOrch |
