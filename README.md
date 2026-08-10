# GhostLogin - Automated Network Reconnaissance & SSH Brute-Force Framework

A modular Bash-based automation tool designed for controlled network reconnaissance, target validation, SSH service discovery, credential brute-forcing, and post-exploitation execution with structured logging.

---

## 📌 Project Overview

**GhostLogin** simulates an end-to-end unauthorized remote access scenario in a controlled lab environment. It automates the entire penetration testing lifecycle:
1. **Tooling Verification**: Ensures all required security utilities are installed.
2. **Input & CIDR Validation**: Validates user-supplied IPv4 addresses and CIDR notation.
3. **Target Reconnaissance**: Scans target networks for active SSH services (Port 22).
4. **Automated Credential Testing**: Performs SSH brute-force attacks using Hydra and target wordlists.
5. **Post-Exploitation Payload Execution**: Automates remote command execution without interactive prompt intervention.
6. **Network Intelligence & Reporting**: Detects whether targets are local or public, color-codes terminal output, and generates structured timestamped log reports (`scan_report.log`).

---

## ⚙️ Key Features

- **Robust Input Validation**: Validates IPv4 octets (0-255) and CIDR ranges (0-32) before executing scans.
- **Automated Service Discovery**: Integrated Nmap scanning targeting active Port 22 SSH listeners.
- **Hydra Brute-Force Integration**: Flexible dictionary-attack framework supporting customizable usernames and wordlists.
- **Non-Interactive Post-Exploitation**: Uses `sshpass` and host-key bypassing (`StrictHostKeyChecking=no`) to plant marker files (`.i_was_here.txt`) automatically.
- **Network Intelligence (`fetch_ip_intel`)**: Differentiates between local LAN targets and public IPs requiring external geolocation lookups.
- **ANSI Color Terminal UI**: Enhances operator readability using colorized console statuses (Green/Yellow/Cyan/Red).
- **Automated Logging**: Generates detailed, timestamped execution reports saved to `scan_report.log`.

---

## 🛠️ Requirements & Tools Used

- **Operating System**: Kali Linux / Linux
- **Tools**:
  - `nmap` – Network discovery & port scanning
  - `hydra` – Fast network logon cracker
  - `ssh` / `sshpass` – Automated SSH login & non-interactive execution

---

## 🚀 Installation & Usage

1. **Clone the repository**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/GhostLogin.git
   cd GhostLogin
   ```

2. **Make the script executable**:
   ```bash
   chmod +x TMagen773645.s1.sh
   ```

3. **Run the tool**:
   ```bash
   ./TMagen773645.s1.sh
   ```

---

## 📸 Workflow & Execution Steps

### 1. Tool Verification & CIDR Input Validation
The script checks for required binary dependencies (`nmap`, `hydra`, `sshpass`, `ssh`) and prompts for a network range, iteratively validating user input.

```text
[*] checking required tools..
[+] all tools are installed, you can start your project
provide the ip address i want to scan: 192.168.56.0/24
[+] Valid CIDR range
```

### 2. SSH Scanning & Discovery
Executes `nmap -p 22 --open` to identify live hosts running open SSH services and logs discovered IP addresses to `ssh_open_port22`.

### 3. Credential Brute-Forcing
Prompts for a target username and wordlist path, then launches `hydra` against discovered targets.

```text
[+] Host: 192.168.56.129 | Login: kali | Password: kali
[+] 1 valid password found.
```

### 4. Post-Exploitation & Reporting
Upon finding valid credentials, `GhostLogin` executes a post-exploitation payload (`echo i was here > ~/.i_was_here.txt`) on the remote host and exports a structured summary to `scan_report.log`.

```text
=== GhostLogin Scan Report - 2026-08-07 14:31:01 ===
[+] Successfully accessed host(s) and executed post-exploitation payload:
    [Target] IP: 192.168.56.129 | User: kali
    [Intel]  Private LAN Target (Local Network)
    [Action] Remote Command Executed: echo i was here > ~/.i_was_here.txt
```

---

## 👤 Author & Lab Info

- **Student Name**: Adir Evgi
- **Course Code**: NX201 / CFC0324
- **Lecturer**: Ben Dalal
