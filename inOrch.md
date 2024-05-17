Hardware-aware intelligent orchestration of data processing services

### Basics
| Question | Answer |
| -------- | ------ |
| Where can the tool be found (GitHub etc.)? | <https://github.com/intel/intent-driven-orchestration> |
| Where are the tool docs (usage and installation)? | <https://github.com/intel/intent-driven-orchestration/blob/main/docs> |
| How is the tool licensed (open-source, commercial)? | Apache-2.0 |

### Maturity
| Question | Answer |
| -------- | ------ |
| What is the development status of the tool (designed, implemented, released)? | Released |
| At what Technology Readiness Level (TRL) would you evaluate the tool right now? | 3-4 |
| What TRL would you find desirable at the end of the project? | 5-6 |
| Do you have a release plan? <br> _Which features are you foreseeing for each release?_ | No, due to legal reasons |

### Tech stack
| Question | Answer |
| -------- | ------ |
| Is the tool stand-alone, or does it consist of multiple applications and services? <br> _Describe the architecture, if applicable._ | K8s CRD |
| How is the tool invoked (CLI, GUI, Web)? | API, CLI or GUI |
| If the tool is a service, is it deployed and accessible somewhere, or can we deploy it? | K8s control plane extension |
| Which OS / distro does the tool require? | See K8s |
| Does the tool have any special hardware requirements (CPU, RAM, GPU)? | See K8s, Planner needs 2-4 CPUs, 2 GB RAM |
| Which technology stack does the tool use? | K8s / K3s |
| Does the tool need a database, and which one? | MongoDB |
| What other prerequisites does the tool have (K8s etc.)? | N/A |

### Integration within INTEND
| Question | Answer |
| -------- | ------ |
| What are the expected inputs of the tool? | Expects per app/service intent declarations from higher layers; works best with cloud-native apps that follow a 15-factor design principle. <br> (Optional) upload of models describing workload behavior <br> (Optional) can pass on information to e.g. inStorage etc. |
| What are the expected outputs of the tool? | Modifies K8s objects to ensure efficient operation |
| How does the tool interact with the other tools in INTEND? | N/A |
