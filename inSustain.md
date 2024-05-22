End-to-end sustainability measurement of data processing

### Basics
| Question | Answer |
| -------- | ------ |
| Where can the tool be found (GitHub etc.)? | GitLab |
| Where are the tool docs (usage and installation)? | GitLab |
| How is the tool licensed (open-source, commercial)? | TBD |

### Maturity
| Question | Answer |
| -------- | ------ |
| What is the development status of the tool (designed, implemented, released)? | Under design |
| At what Technology Readiness Level (TRL) would you evaluate the tool right now? | 1 |
| What TRL would you find desirable at the end of the project? | 4/5 |
| Do you have a release plan? <br> _Which features are you foreseeing for each release?_ | TBD |

### Tech stack
| Question | Answer |
| -------- | ------ |
| Is the tool stand-alone, or does it consist of multiple applications and services? <br> _Describe the architecture, if applicable._ | Central deployment? + Local agents |
| How is the tool invoked (CLI, GUI, Web)? | Web API |
| If the tool is a service, is it deployed and accessible somewhere, or can we deploy it? | Deployable |
| Which OS / distro does the tool require? | Docker / K8s |
| Does the tool have any special hardware requirements (CPU, RAM, GPU)? | bursty CPU, RAM, GPU usage for model training and inference |
| Which technology stack does the tool use? | Python, sklearn, pandas, TensorFlow |
| Does the tool need a database, and which one? | Vertica / Prometheus / InfluxDB |
| What other prerequisites does the tool have (K8s etc.)? | K8s, Prometheus |

### Integration within INTEND
| Question | Answer |
| -------- | ------ |
| What are the expected inputs of the tool? | Load / performance metrics <br> Energy consumption <br> Mobility <br> Tenant/slice context |
| What are the expected outputs of the tool? | Energy consumption statistics, predictions at various granularity levels |
| How does the tool interact with the other tools in INTEND? | Publish data to be used by the other services |
