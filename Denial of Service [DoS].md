# Denial of Service [DoS]

## Core Concept: DoS vs. DDoS

The fundamental goal of a DoS attack is to exhaust **Availability** (from the CIA Triad).

- **DoS:** A single attacker targeting a single victim. Easy to block by IP.
- **DDoS:** Multiple compromised systems (a **Botnet**) attacking a single victim. Much harder to block due to the distributed nature.

## Top 5 high-yield Attack Types

### SYN Flood (The Half-Open Attack)

- **Mechanism:** Exploits the TCP 3-Way Handshake. The attacker sends thousands of **SYN** packets but never sends the final **ACK**.
- **Result:** The server’s "SYN Queue" fills up with half-open connections, and it stops accepting legitimate users.
- **Key Countermeasure:** **SYN Cookies** (allows the server to keep track of connections without filling the queue).

### ICMP Flood (Ping Flood)

- **Mechanism:** Overwhelming the target with ICMP Echo Request (ping) packets.
- **Result:** Bandwidth exhaustion.
- **Note:** Often uses **spoofed source IPs** to make the "Echo Reply" go somewhere else or nowhere at all.

### Application Layer Attacks (Layer 7)

- **Example: HTTP Flood:** Sending massive amounts of GET or POST requests.
- **Example: Slowloris:** Opens many connections to a web server and keeps them open as long as possible by sending partial HTTP requests. It never completes the request, exhausting the server's maximum concurrent connection limit.
- **Why they are dangerous:** They look like legitimate traffic and require very little bandwidth from the attacker.

### Amplification Attacks (The Force Multiplier)

- **DNS Amplification:** Attacker sends a small DNS query with a **spoofed victim IP**. The DNS server sends a massive response to the victim.
- **NTP/SNMP Amplification:** Works similarly to DNS.
- **Key Exam Fact:** These use **UDP** because it doesn't require a handshake (easy to spoof).

### Smurf & Fraggle Attacks (Old but Gold for CEH)

- **Smurf:** Uses **ICMP** directed at a network's broadcast address with a spoofed victim IP.
- **Fraggle:** The exact same as Smurf, but uses **UDP** (Port 7 Echo and Port 19 Chargen).

## Essential Tools to Know

| **Tool** | **Primary Use Case** |
| --- | --- |
| **High Orbit Ion Cannon (HOIC)** | Successor to LOIC; can launch high-speed application layer attacks using "boost" scripts. |
| **Hping3** | A command-line tool used to send custom TCP/IP packets (excellent for SYN floods). |
| **Slowloris.pl** | Specifically for holding web server connections open. |
| **LOIC (Low Orbit Ion Cannon)** | A basic, popular tool for volumetric DDoS attacks (mostly used by "script kiddies"). |
- **PDoS (or phlashing)** targets the firmware or hardware components directly, requiring physical replacement or reinstallation of the hardware to fix.
- **In NTP Amplification** The `monlist` command is a specific feature of *NTP (Network Time Protocol)* that attackers exploit to multiply the volume of traffic sent to a victim.
- **Topological scanning** uses information stored locally on the compromised machine (like browser history or hard drive URLs) to discover and accurately target new victims.

### **1. Low-Level / Packet Crafting Tools**

These are used for protocol-level attacks (Layer 3 and Layer 4) like SYN floods or packet manipulation.

- **Hping3:** * **What it is:** A command-line packet crafter.
    - **Exam Use Case:** Sending custom TCP/IP packets. Often used for **SYN Floods** by setting the SYN flag and a random source IP.
- **ISB (I’m So Bored):**
    - **What it is:** A software utility for multiple flood types.
    - **Exam Use Case:** Launching **HTTP, UDP, TCP, and ICMP** flood attacks.

---

### **2. Volumetric Attack Tools (The "Cannons")**

These focus on overwhelming the target with massive amounts of traffic (Bandwidth exhaustion).

- **LOIC (Low Orbit Ion Cannon):**
    - **What it is:** A basic, popular tool for volumetric floods.
    - **Exam Use Case:** Used primarily by "script kiddies" for simple DDoS attacks. It is **not** anonymous; the attacker's real IP is often exposed.
- **HOIC (High Orbit Ion Cannon):**
    - **What it is:** The successor to LOIC.
    - **Exam Use Case:** Much more powerful than LOIC. It uses **"Boost Scripts"** (custom `.hoic` files) to bypass firewalls and customize the attack.

---

### **3. Application Layer (Layer 7) Tools**

These tools target specific services (like web servers) and use very little bandwidth to succeed.

- **Slowloris:**
    - **What it is:** A "low and slow" attack tool.
    - **Exam Use Case:** Opening many connections to a web server and keeping them open by sending **partial HTTP requests**. It exhausts the server's maximum connection pool.
- **HULK (HTTP Unbearable Load King):**
    - **What it is:** An HTTP flood tool.
    - **Exam Use Case:** Generates unique and random traffic for every request to bypass caching engines and flood the server's resource pool directly.

---

### **4. Advanced / Multi-Vector Tools**

- **UFONet:**
    - **What it is:** A tool for "zombie" attacks.
    - **Exam Use Case:** Abuses OSI Layer 7 (HTTP) to launch DDoS attacks by using **Open Redirects** on third-party websites.

## Quick Comparison Table

| **Tool** | **OSI Layer** | **Attack Type** | **Key Identifier** |
| --- | --- | --- | --- |
| **Hping3** | 3 / 4 | Protocol / SYN Flood | Command-line, custom packets |
| **LOIC** | 4 | Volumetric | Simple, not anonymous |
| **HOIC** | 4 / 7 | Volumetric / App | **Boost Scripts** |
| **Slowloris** | 7 | Application | **Partial HTTP requests** |
| **HULK** | 7 | Application | Bypasses caching |