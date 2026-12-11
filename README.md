# Module 02: Linux, Security Tools & Reconnaissance

## Part A: Technical Fundamentals

### 1. Linux Fundamentals
*   **Files & Directories:** Linux uses a hierarchical file system. Absolute paths start from the root (`/`), while relative paths start from the current directory. Essential commands include `ls` (list), `cd` (change directory), `pwd` (print working directory), `cp` (copy), `mv` (move), and `find` (search for files).
*   **Permissions:** Permissions dictate who can Read (`r`), Write (`w`), or Execute (`x`) a file. These are applied to the User (Owner), Group, and Others. The `chmod` command is used to modify these permissions.
*   **Users & Groups:** The `root` user is the superuser with absolute control over the system. Standard users use the `sudo` command to temporarily execute commands with root privileges.
*   **Processes:** Running programs are called processes. They can be monitored using commands like `ps aux` or `top`, and terminated using the `kill <PID>` command.
*   **Security Basics:** A core principle is "Least Privilege" — users should only be granted the minimum level of access necessary to perform their tasks.

### 2. Passive vs. Active Reconnaissance
*   **Passive Reconnaissance:** Gathering information without directly interacting with the target's systems. It is stealthy and hard to detect. Examples include OSINT (Open Source Intelligence), WHOIS lookups, and reviewing social media.
*   **Active Reconnaissance:** Directly interacting with the target to gather information. This is "louder" and can be logged by firewalls. Examples include port scanning (Nmap), ping sweeps, and banner grabbing.

### 3. Security Tools Overview
*   **Nmap:** A network mapper used for discovering hosts, open ports, and services running on a network.
*   **Wireshark:** A network protocol analyzer used to capture and inspect packets traveling across a network in real-time.
*   **Burp Suite / OWASP ZAP:** Intercepting proxy tools used for web application security testing, allowing testers to modify HTTP requests between the browser and the server.

---

## Part B: Practical Lab Record (Controlled Reconnaissance Lab)

**Lab Setup:** 
I used a Kali Linux environment (via TryHackMe) to practice Linux commands and conduct active reconnaissance against a safe, authorized target IP (10.10.10.5).

### 1. Linux Command Practice
*   **Finding files:** `find / -name "*.txt" 2>/dev/null`
*   **Checking permissions:** `ls -l /etc/passwd`
*   **Viewing processes:** `ps aux | grep root`

*(Insert Screenshot 1 Here: Linux Terminal)*

### 2. Active Reconnaissance (Nmap)
*   **Command used:** `nmap -sV -sC 10.10.10.5`
*   **Findings:** 
    *   Port 22 (SSH) was open (OpenSSH 7.2p2).
    *   Port 80 (HTTP) was open (Apache httpd 2.4.18).
    *   Port 139/445 (SMB) were open.

*(Insert Screenshot 2 Here: Nmap Output)*

### 3. Web Traffic Analysis
*   **Tool used:** Wireshark
*   **Action:** I captured traffic while making an HTTP request to the target server. I analyzed the TCP handshake and the unencrypted HTTP GET request to observe the host headers.

*(Insert Screenshot 3 Here: Wireshark or Burp Suite)*

---

## Conclusion & Analysis
Through this lab, I successfully navigated the Linux file system and utilized Nmap for active reconnaissance. The scan revealed a web server (Apache) and an SSH service. Because HTTP (port 80) is open and unencrypted, any data sent to the server (like login credentials) could be intercepted by an attacker in a man-in-the-middle position. I would recommend configuring the server to redirect all HTTP traffic to HTTPS (port 443) to ensure confidentiality.
