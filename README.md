*This project has been created as part of the 42 curriculum by fgarnier.*

# **NetPractice**

## **Description**

**NetPractice** is a practical project designed to introduce the foundational concepts of computer networking. The goal is to configure small-scale simulated networks by setting up TCP/IP addresses, determining appropriate subnet masks, defining default gateways, and structuring routing tables.  
Through **10 progressive levels** accessed via a web-based training interface, this project helps developers understand how data packets travel across devices, routers, and switches, and how to troubleshoot connectivity issues within a local or wide area network.

## **Instructions**

### **1\. How to Run the Training Interface**

To launch the training simulator, follow these steps:

1. Download the project files provided on the intra page and extract them.  
2. Open your terminal in the extracted folder.  
3. Execute the startup script:  
   sh run.sh

   This script starts a local web server and opens the interface in your default browser.

#### **Fallback (Manual Launch)**

If the run.sh script fails due to security or browser restrictions, you can spin up the server manually using Python:  
python3 \-m http.server 49242

Once the server is running, open your web browser and navigate to:  
[http://localhost:49242](http://localhost:49242)

### **2\. How to Solve and Export Configurations**

1. **Enter Your Login:** It is highly important to input your 42 intranet login in the "Training" tab before starting. This ensures that the configuration matches your specific evaluation profile.  
2. **Solve the Network:** Modify the unshaded, editable input fields (IPs, masks, routes, gateways) on the network diagram until all requirements and goals listed at the top of the page turn green.  
3. **Verify:** Click the **\[Check again\]** button to test your setup. If any packet fails, look at the debugging logs at the bottom of the page to trace where the packet was dropped.  
4. **Export:** Once a level is successfully completed, click the **\[Get my config\]** button. This will download a configuration file for that specific level. Do this for all 10 levels before proceeding.

### **3\. Submission Requirements**

Your final Git repository must be structured as follows:

* You must submit exactly **10 configuration files** (one exported file per level, in the order they were generated).  
* These files **must be placed at the root** of your repository.  
* Ensure your README.md is also at the root of the repository.

## **Resources**

### **Core Networking Concepts**

#### **1\. TCP/IP Addressing & IPv4**

An IPv4 address is a 32-bit numeric address written as four decimal octets separated by periods (e.g., 192.168.1.1). It is divided into two parts:

* **Network Portion:** Identifies the specific network.  
* **Host Portion:** Identifies the specific device on that network.

#### **2\. Subnet Masks & CIDR Notation**

Subnet masks (e.g., 255.255.255.0 or /24 in CIDR notation) define the boundary between the network and host portions of an IP address.

* The number of available host addresses in a subnet with mask prefix n is calculated using the formula:  
  2^(32 \- n) \- 2  
  *(The \- 2 accounts for the Network Address and the Broadcast Address, which cannot be assigned to hosts).*

#### **3\. Default Gateways**

A default gateway is the IP address of a router interface that a host uses to send traffic outside its local subnet. If a destination IP does not match the local network range, the packet is forwarded to this gateway.

#### **4\. Routers and Switches**

* **Switches (Layer 2 of the OSI Model):** Connect multiple devices within the *same* local network (LAN) and forward traffic using MAC addresses.  
* **Routers (Layer 3 of the OSI Model):** Connect *different* subnets together. They read IP headers and make decisions on how to forward packets between networks using routing tables.

#### **5\. OSI Model Layers**

An understanding of the Open Systems Interconnection (OSI) model helps troubleshoot networks by isolating issues to specific functional layers:

* **Layer 1 (Physical):** Cables, signals, and hardware connections.  
* **Layer 2 (Data Link):** MAC addressing, frames, and switches.  
* **Layer 3 (Network):** IP addressing, routing tables, and routers.  
* **Layer 4 (Transport):** TCP/UDP protocols and port numbers.

### **Use of AI Tools**

In alignment with 42's educational guidelines, AI was utilized as a teaching aid during this project:

* **Concept Clarification:** AI was used to explain subnetting calculations, CIDR notation conversions, and routing table lookup priorities.  
* **Validation of Logic:** Before entering configurations, hypotheses about complex routing tables (such as overlapping routes or default route 0.0.0.0/0 mechanics) were discussed with AI.  