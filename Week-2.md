## Detection Mechanisms, IOCs and Signatures

### Detection Phases
When the incident has happened, the IR teams first action is to collect the data to identify the anomalies and from where the incident came from.

The detection phase breaks up to:
- Knowing your detection capabilities
- Understanding adersarial tactics
- And then applying those capabilities to detect when an adversary acts.

### Detection Mechanisms
- The **detection mechanism** is the process of parsing through the data in order to detect the abnormal behavior, whether in a system or in a particular network.
- **OR** a function of software that parses through collected data in order to generate alert data is referred to as "detection mechanism".
- The analyst must be careful with the detection mechanisms that can be placed on the system and feeding them appropriately
- It is useless if they are not properly fed and cared for ( **Development, Maintenence, Implementation** of IOCs and signatures)

### Types of detection machanisms
1. Signature-based detection
  * Reputation-based detection
2. Anomaly-based Detection
  * Honey pot based detection

Mostly start with a signature-based mechanism and then move to something more advanced like an anomaly-based mechanism

### Signature-based Detection

The oldest form of intrusion detection, and it works by combing through data to find matches for specified patterns

Patterns might be
* **simple patterns** like an IP address or a text string.
* **Complex patterns** such as a particular number of null bytes occurring after a specific string while utilizing a specific protocol.