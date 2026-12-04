
# 🔍 Lab 6: Network & Port Scanning (Lab A & Lab B)

**Student Name:** MUHAMMAD AMER ZAID BIN OMAR  
**Student ID:** 52215125040
**Course / Class:** Vulnerability Analysis (IKB21004 / IKB21403)  
**Week:** Week 7 — Chapter 4: Scanning

---

## 📋 Objective

The objective of this lab is to perform active network and port scanning against a local HTTP service using **Nmap** (Lab A) and **Metasploit Framework** (Lab B), compare their scan behaviors and outputs, and interpret the exposed network endpoints.

---

## 🛠️ Lab A: Nmap Port & Service Scanning

### Step 1: Environment Setup & Local HTTP Server

1. Updated package lists and created the required directory structure:
   ```bash
   mkdir -p lab/http-server && cd lab/http-server
   ```
   * **Evidence:**  
     ![Lab A Setup](lab%20A%20ss1.png)

2. Created a custom `index.html` file and started a Python HTTP server on port `8000`:
   ```bash
   echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
   python3 -m http.server 8000
   ```

### Step 2: Baseline Port Scan (`nmap -p 8000 localhost`)

Executed a targeted port scan against port `8000` on localhost:
```bash
nmap -p 8000 localhost
```
* **Evidence:**  
  ![Nmap Baseline Scan](lab%20A%20ss2.png)
* **Observation:** Initially, port `8000` showed as `closed` because the server command was not actively serving when the scan ran. Once the Python server was bound correctly, the port state shifted to `open`.

### Step 3: Advanced Scan Flag Comparisons (`-sV`, `-v`, `-sT`)

Tested and compared various Nmap features:

1. **Service & Version Detection (`-sV`):**
   ```bash
   nmap -sV -p 8000 localhost
   ```
   * **Evidence:** ![Nmap Version Scan](lab A ss3.png)
   * **Analysis:** Probes the open port to extract application banners rather than relying solely on the default port table (`http-alt`).

2. **Verbose Output (`-v`):**
   ```bash
   nmap -v -p 8000 localhost
   ```
   * **Evidence:** ![Nmap Verbose Scan](lab%20A%20ss4.png)
   * **Analysis:** Displays real-time discovery phases, latency timings, and raw packet send/receive statistics (`Raw packets sent: 1 | Rcvd: 2`).

3. **TCP Connect Scan (`-sT`):**
   ```bash
   nmap -sT -p 8000 localhost
   ```
   * **Evidence:** ![Nmap TCP Connect Scan](lab%20A%20ss5.png)
   * **Analysis:** Completes the full three-way handshake (`SYN` $\rightarrow$ `SYN/ACK` $\rightarrow$ `ACK`). Does not require root privileges, but is noisier and generates full connection logs on the target system.

---

## 🎯 Lab B: Metasploit SYN Port Scanning

### Step 1: Launch Metasploit & Configure Scanner Module

1. Launched the Metasploit Framework console using root privileges to ensure raw socket permissions (`CAP_NET_RAW`):
   ```bash
   sudo msfconsole
   ```
   * **Evidence:** ![Metasploit Startup](Lab%20B%20ss1.png)

2. Searched for port scanning modules and selected `auxiliary/scanner/portscan/syn`:
   ```text
   msf6 > search portscan
   msf6 > use auxiliary/scanner/portscan/syn
   ```
   * **Evidence:** ![Metasploit Module Selection](Lab%20B%20ss2.png)

3. Configured options (`RHOSTS`, `PORTS`, `THREADS`, and `INTERFACE lo` for localhost) and executed the scan:
   ```text
   msf6 auxiliary(scanner/portscan/syn) > set RHOSTS 127.0.0.1
   msf6 auxiliary(scanner/portscan/syn) > set PORTS 8000
   msf6 auxiliary(scanner/portscan/syn) > set THREADS 20
   msf6 auxiliary(scanner/portscan/syn) > set INTERFACE lo
   msf6 auxiliary(scanner/portscan/syn) > run
   ```
   * **Evidence (Initial Error & Successful Run):**  
     ![Metasploit Permission Error](Lab%20B%20ss3.png)  
     ![Metasploit Successful Run](image_9e0367.png)

### Step 2: Comparison — Nmap vs. Metasploit Port Scanning

| Criteria | Nmap (`nmap -sS / -sV`) | Metasploit (`auxiliary/scanner/portscan/syn`) |
| :--- | :--- | :--- |
| **Port Discovery Result** | `8000/tcp open` | `TCP OPEN 127.0.0.1:8000` |
| **Service Fingerprinting** | Built-in (`-sV` identifies service and version) | None (reports raw TCP port state only) |
| **Execution Overhead** | Fast standalone binary with adaptive timing | Heavier startup (requires Ruby framework initialization) |
| **Workflow Integration** | Ideal for standalone network reconnaissance | Ideal when pivoting or saving discovered hosts directly to the Metasploit database |

---

## 🛡️ Summary & Key Takeaways

* Active port scanning bridges reconnaissance and vulnerability assessment by mapping live endpoints to concrete software services.
* Privilege requirements: Raw TCP SYN scans (`-sS` and Metasploit `portscan/syn`) require root privileges (`sudo`) to create raw socket descriptors (`CAP_NET_RAW`), whereas TCP Connect scans (`-sT`) can be run as an unprivileged user.
* Correlating Nmap and Metasploit outputs ensures accurate verification of service availability across different penetration testing tools.


### Task: File Analysis – Scanning Result

---

### Question 1: Analyse `packet1.pcap` and find the flag
* **Base64 Encoded String:** `U1VDVEYyMDIzaGFpX2lzX2Nvb2x9`
* **Decoded Flag:** `SUCTF2023{ai_is_cool}`[cite: 2]

![Base64 Decoding Result](./Picture1.png)
![Wireshark Packet Capture Analysis](./Picture2.png)

---

### Question 2: Analyse `packet2.pcap` and find the flag
* **FTP Command:** `RETR global_thermonuclear_war.gamerules.txt`[cite: 2]
* **Extracted Link:** `https://tinyurl.com/yr5zprz4`[cite: 2]
* **Document Target:** Google Docs document (`Club Tux`) containing cipher/symbol characters.[cite: 2]

![Wireshark FTP Stream Analysis](./Picture3.png)
![Google Docs Cipher Document](./Picture4.png)

---

### Question 3: Interpret an Nmap Output

#### Port Analysis & Capabilities
* **Port 21 (FTP - vsftpd 2.3.4):** Upload, download, or delete files, or log in without a password if misconfigured. Contains a famous built-in backdoor for instant full system compromise.[cite: 2]
* **Port 22 (SSH - OpenSSH 5.3p1):** Susceptible to password brute-forcing or legacy remote login flaws.[cite: 2]
* **Port 80 (HTTP - Apache 2.2.8):** Prone to directory brute-forcing and web injection vulnerabilities.[cite: 2]
* **Ports 139 & 445 (Netbios / Microsoft-DS - Windows 7 Professional):** Used to browse network shares or take full control of the OS via critical exploits like EternalBlue.[cite: 2]

#### Risk & Assessment
* **Highest Risk Ports:** Port 445 (Windows 7) and Port 21 (FTP).
* **Reason:** They allow unauthenticated remote command execution, facilitating rapid compromise and lateral movement across the network.[cite: 2]

#### Attack Path
1. **Reconnaissance:** Scan network to discover open ports and exact software versions.[cite: 2]
2. **Initial Access:** Exploit the FTP backdoor or Windows 7 SMB vulnerability.[cite: 2]
3. **Privilege Escalation:** Elevate privileges to Administrator/Root level.[cite: 2]
4. **Lateral Movement:** Pivot through the internal network to infect other connected systems.[cite: 2]

#### Remediation Guidelines
* **FTP:** Disable legacy cleartext FTP and enforce secure SFTP.[cite: 2]
* **SSH:** Update to a modern patched version and mandate SSH key-based authentication.[cite: 2]
* **Web Server:** Upgrade Apache to the latest stable release.[cite: 2]
* **Operating System:** Migrate away from end-of-life operating systems like Windows 7 and apply all security patches.[cite: 2]

---

### Question 4: Identify the OS (OS Fingerprinting via TTL)
* **Image 1 (`ttl=64`):** Linux[cite: 2]
* **Image 2 (`Time to live: 255`):** Cisco IOS[cite: 2]
* **Image 3 (`ttl=128`):** Microsoft Windows[cite: 2]

![Linux TTL Output](./Picture5.png)
![Cisco IOS TTL Packet Detail](./Picture6.png)
![Windows TTL Output](./Picture8.jpg)

---

### Question 5: Analyse the Nessus File (`Network_Scan.nessus`) - Ghostcat
* **Affected Port Number:** Port 8009[cite: 2]
* **Affected Protocol:** Apache JServ Protocol[cite: 2]
* **CVSS v3.1 Base Score:** 9.8 (Critical)[cite: 2]
* **Related Exploit:** Metasploit module (`exploit/multi/http/tomcat_ghostcat`)[cite: 2]
* **CVE Reference:** CVE-2020-1938[cite: 2]
