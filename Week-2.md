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

### Anomaly-based Detection
Observing network occurrences and discerning anomalous traffic through heuristics and statistics

It has the ability to recognize attack patterns that deviate from normal network behaviour
* More powerful, but much more difficult to implement

**Honeypot-based detection mechanism** is a subset of anomaly-based detection.

### Honeypot-Based Detection

Usually it is a system used for **educational purposes** by collecting malware and attack samples for research. but they have detection applications as well.

Works by configuring honeypot systems to mirror production systems and they usually contain knwon vulnerabilities, but have no actual confidential data on them

They are configured for an extensive level of logging, and often paired with other types of NIDS or HIDS.

### What is an IOC