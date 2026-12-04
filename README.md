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
