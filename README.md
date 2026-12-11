# Module 02: Linux, Security Tools & Reconnaissance

## Part A: Technical Fundamentals

### 1. Linux Fundamentals
*   **Files & Directories:** Explain absolute vs. relative paths. Mention core commands (`ls`, `cd`, `mkdir`, `find`).
*   **Permissions:** Explain the Read/Write/Execute (rwx) permissions for User, Group, and Others. Note the `chmod` command.
*   **Users & Groups:** Mention the `root` user and the `sudo` command. 
*   **Processes:** Note how to view running processes (`ps aux`, `top`) and kill them (`kill <PID>`).
*   **Security Basics:** Mention the Principle of Least Privilege.

### 2. Passive vs. Active Reconnaissance
*   **Passive Recon:** Gathering info *without* touching the target (OSINT, WHOIS, Google Dorking, social media).
*   **Active Recon:** Direct interaction with the target (Ping sweeps, Nmap scans, banner grabbing). This is "louder" and can be logged.

### 3. Security Tools Overview
*   **Nmap:** Network mapper for port scanning and service discovery.
*   **Wireshark:** Packet analyzer for capturing network traffic.
*   **Burp Suite / OWASP ZAP:** Intercepting proxies for web app security testing.

---

## Part B: Practical Lab Record (Controlled Reconnaissance Lab)

**Lab Setup:**
*[Describe your setup here. Example: "I set up a Kali Linux VM and an Ubuntu target VM on an isolated host-only network to safely conduct reconnaissance."]*

### 1. Linux Command Practice
*   **Finding files:** `[Insert command used, e.g., find / -name "*.txt" 2>/dev/null]`
*   **Checking permissions:** `[Insert command used, e.g., ls -l /etc/passwd]`
*   *[Insert Screenshot of Terminal here]*

### 2. Active Reconnaissance (Nmap)
*   **Command used:** `[e.g., nmap -sV <target-IP>]`
*   **Findings:** 
    *   Port `[XX]` was open running `[Service Name]`
    *   Port `[XX]` was open running `[Service Name]`
*   *[Insert Screenshot of Nmap output here]*

### 3. Web Traffic Analysis
*   **Tool used:** `[e.g., Burp Suite or Wireshark]`
*   **Action:** `[e.g., Intercepted a login request on the target VM's web server and analyzed the HTTP headers.]`
*   *[Insert Screenshot of Burp Suite or Wireshark here]*

---

## Conclusion & Analysis
*[Write a short paragraph summarizing what you learned and any security findings. Example: "Through this lab, I learned how to navigate the Linux file system and use Nmap to discover open services. The scan revealed an outdated FTP service on port 21, which I documented as a potential vulnerability requiring patching."]*
