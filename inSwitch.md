Code-switching between intent knowledge graph and decision-making contexts

### Basics
| Question | Answer |
| -------- | ------ |
| Where can the tool be found (GitHub etc.)? | TBD / GitHub |
| Where are the tool docs (usage and installation)? | TBD / GitHub |
| How is the tool licensed (open-source, commercial)? | TBD / Open-source (MIT) |

### Maturity
| Question | Answer |
| -------- | ------ |
| What is the development status of the tool (designed, implemented, released)? | Designed |
| At what Technology Readiness Level (TRL) would you evaluate the tool right now? | 2 |
| What TRL would you find desirable at the end of the project? | 5 |
| Do you have a release plan? <br> _Which features are you foreseeing for each release?_ | TBD |

### Tech stack
| Question | Answer |
| -------- | ------ |
| Is the tool stand-alone, or does it consist of multiple applications and services? <br> _Describe the architecture, if applicable._ | Two versions, stand-alone and integrated with inChat |
| How is the tool invoked (CLI, GUI, Web)? | CLI / Web App |
| If the tool is a service, is it deployed and accessible somewhere, or can we deploy it? | Both, but not yet available |
| Which OS / distro does the tool require? | Ubuntu |
| Does the tool have any special hardware requirements (CPU, RAM, GPU)? | TBD |
| Which technology stack does the tool use? | Python |
| Does the tool need a database, and which one? | TBD, probably yes for stand-alone version |
| What other prerequisites does the tool have (k8s etc.)? | TBD |

### Integration within INTEND
| Question | Answer |
| -------- | ------ |
| What are the expected inputs of the tool? | A stakeholder's intent expressed in natural language either directly or from inChat  |
| What are the expected outputs of the tool? | The retrieved context related to the stakeholder's intent that is sent to inChat / An instruction generated from the stakeholder’s intent based on the relevant context  |
| How does the tool interact with the other tools in INTEND? | TBD, possible interactions with inChat, inGraph and inGen |
