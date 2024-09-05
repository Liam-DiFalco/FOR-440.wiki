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
Any piece of information that can be used to objectively describe a host|network intrusion, expressed in a platform independent manner

**OR** it is an artifact observed on a network or an Operating system that with high confidence indicated a computer intrusion. These Mainly consist of Hash values, Malicious IP's, Malicious Domain names, Host and Network Artifacts.

When an IOC is taken and used in a platform-specific language or format, such as a snort rule, it becomes part of a signature. (**signatures can contain one or more IOCs**)

### Types
* **Simple:** IP address of a command and control (C2) server
* **Complex:** Set of behaviours that indicate that a mail server is being used as a malicious SMTP relay.

### IOC Classification
**Host-based:** A piece of information that is found on a host, and objectively describes an intrusion.
* Such as: **Registry key, File name, Text string, Process Name, Mutex, File Hash, User Account, Directory Path**, etc).

**Network-Based:** A piece of information that can be captured on the network between hosts, and objectively describes and intrusion 
* Such as: **Ip Addresses, X509 Certificate Hash, Domain names, Text strings, Communication protocols, Urls**, Etc

-- Notes taken from Professor Ali's slide deck on 09/02/2024


References:
Applied Network Security Monitoring: Collection, Detection, and Analysis, Chris Sanders and Jason Smith.
http://www.mandiant.com/resources/download/ioc-editor/
https://resources.infosecinstitute.com/category/enterprise/threat-hunting/iocs-and-artifacts/threat-hunting-for-file-hashes-as-an-ioc/#gref
https://www.sumologic.com/glossary/indicators-of-compromise/


## Zeek

### What is Zeek?

Formerly known as "bro"
- Bro is a passive, open-source network traffic analyzer. it is primarily a security monitor that inspects all traffic on a link in depth for signs of suspicious activity
- 1st line of code started in 1995 at Berkley with support of the DoE

### Usage?

Could be used for a variety of things
- NSM
- Intrustion detection
- Networking investigation
- DEveloping soluitions
- Resrearch

### Supported protocols

Zeeks protocols support includes, but not limited too

- Dhcp 
-DNS
- FTP
- HTTP
- IRC
- POP3
- etc

The coding is called Broding


### How it works

It analyses the network that sends packets to the event engine then that sends events to the policy script interpreter which sends logs and notifications to zeek.


### Working Details
By deault, when zeek sees network traffic uinsg an application protocol it knows babout, it will log the details of those transactions to a file witha .log extension

Gives you a mechanism to crate cusom logic

### Quick Configs

$PREFIX/etc/node.cfg
- monitoring

$Prefix/etc/networks.cfg
- Configure the monitored envireoment

zeekctl.cfg
- configure the email address to receive logs and a desired log archival frequency.

### Deployment

Use ZeekControl

#zeekctl
[ZeekControl] > install
[ZeekControl] > start

### Where is my data

Generated and stored logs will be found under $PREFIX/logs/**current**

### Zeek logs

* conn.log
* http.log
* dhcp.log
* dns.log
* ftp.log
* kerberos.log
* mysql.log
* smb_files.log
* smb_mapping.log
* ssh.log
* smtp.log
* ssl.log

* Weird.log
  * Unusual/exceptional activity that can indicate malformed connections, traffic that doesnt conform to a particular protocol
    * Context is your judge

* Notice.log
  * identifies specific activity that Bro recognizes as potentially interesting, odd, or bad

### **Zeek: Conn.log**

The core and "netflow" of zeeks output

It provides a unique ID for each connection. 

This unique identifier for each connection, similar to analyze and follow streams/traffic using Wireshark.

Incredibly important for analysis and investigation.