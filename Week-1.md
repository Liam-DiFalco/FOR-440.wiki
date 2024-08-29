# **Week 1**

## **“There are only two types of companies: those that have been hacked and those that will be.”** -Robert Mueller

### **Average steps a threat actor MAY take**

- Initial recon - Identify exploitable vulnerabilities
- Initial compromise - gain initial access into target
- Establish foothold - Strengthen Position within target
- Escalate privileges - Steal valid user credentials
- Internal recon - Identify target data- (Lateral Movement - Maintain presence - Escalate privileges - Internal recon(it loops))
- Complete mission - Package and steal target data

### **Traffic analysis and storage**
**Where, what and how much?**
**Traffic acquisition**
- CIRTs decide what type of traffic is to be monitor
- CIRTs decide the location on the network to collect network traffic ←– First NSM sensor
Understand network traffic flow.

**NSM Locations**
- Network security monitoring sensors
- No direct or one answer to such a question
- Traffic flow to be monitored influenced the location to install the NSM
- Goal is to identify computers and apps that might be compromised
- Even if we are dealing with encrypted traffic, we should always analyze it all. 
- These sensors are expensive, so where you put it is very important

**Interesting traffic activity**
-Lan to Wan
-Lan to DMZ
-WiFi to DMZ
-DMZ to Wan
-Wan to DMZ
-Wifi to WAN

**Importance of network addressing**
**very important aspect when setting your NSM **
-Potential Issues
-Network blocks
-Ip addresses assigned
-Network Devices used and how they see and change IP addresses
-Address translations (Nat, Pat)

**Physical Access to Traffic**
**Two main options:**
 * Use features provided by existing network devices
 * Add new network devices
**Other options:**
 * Directly from the network Device (router, firewall, etc (routers today have netflow built in most of the time which can give you the metadata of a packet without the packet so you can cut out a lot of space.)
 * Client Computer
 * Server (cloud)
**Issues:**
 * Brining your own device to a network of an incident can disrupt the network and cause issues. 

**Option#1: Using Switches**
* Enabling the switch to send copies of traffic to an unused port ←- NSM sensor plugged here
* Feature called: 
  * Switched port analyzer (SPAN) - Cisco
  * Port Mirroring - Dell and Juniper
  * This can be used for both traffic capture but also IDS (intrusion detection systems)

**Option#2: Using Network Taps:**
* Adding a new hardware to the network
* Infrastructure called a “Network TAP”
  * Device designed for just network traffic capturing.
  * You can make your own for 20$ but not as good as say like a gigamon G-TAP
  * This is better than switch since it cannot be turned off by a threat actor while the switch that is compromised can be manipulated

**NSM Platform Specs…**
* Large amount of hard dish space (RAID, SAN, etc)
* Min is 4gb of RAM
* Plus extra at least 1gb of ram for every interface connect to a span port or Network Tap
* One CPU core for every monitored interface
* Multiple network interfaces… (Why???, So you can monitor multiple networks)
* All of this scales with the size of the network if the network is bigger you need more resources
**Hardest decision**
* The Budget
* Max Hard Drive Disk Drive
* Max Ram
* Type of data stored

**Traffic Storage**
* Use "Richard Bijtlich” formula
* Storage:
* HD storage for one day = average network utilization in MBPS x 1 byte/8 bits x 60 seconds/minute x 60 minutes/ hour x 24 hours/day Basically 1 tb a day

**Sensor recommendations:**
* Limited shell access admins only
* Never share or directly login using root
* Basic IT stuff

**TCPDUMP**
* Use TCPdump or Tshark instead of wireshark since wireshark GUI is heavy and slow.

* **Promiscuous mode** - reads everything that's on a network and shows it to you, and not just what is getting sent to that one device