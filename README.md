
# <h1 align="center">Burp Suite - Web Application Security Testing Guide</h1>

<p align="center">
Burp Suite is a comprehensive platform developed by PortSwigger for performing web application security testing. It provides a complete set of tools for discovering, analyzing, and reporting security vulnerabilities in web applications.
</p>

<h1 align="center">

[Official Website](https://portswigger.net/burp) •
[Documentation](https://portswigger.net/burp/documentation) •
[Download](https://portswigger.net/burp/releases)

</h1>

<br>

# <h1 align="center">Features</h1>

- Proxy Interception
- HTTP & HTTPS Traffic Analysis
- Repeater
- Intruder *(Professional Edition)*
- Decoder
- Comparer
- Sequencer
- Collaborator *(Professional Edition)*
- WebSocket Support
- REST API Testing
- Site Mapping
- Automated Scanning *(Professional Edition)*


## <h1 align="center">Linux Installation</h1>

<br>

## 📋 Requirements

Update your system

```bash
sudo apt update && sudo apt upgrade -y
```

Install Java (OpenJDK 21 Recommended)

```bash
sudo apt install openjdk-21-jdk openjdk-21-jre wget curl git -y
```

Verify Java Installation

```bash
java --version
```

---

## 📥 Download Burp Suite

### Community Edition

```bash
wget -O burpsuite_community.sh "https://portswigger.net/burp/releases/download?product=community&type=Linux"
```

### Professional Edition

Download the installer from the official website:

https://portswigger.net/burp/releases

---

## ⚙️ Make Installer Executable

```bash
chmod +x burpsuite_community.sh
```

or

```bash
chmod +x burpsuite_pro.sh
```

---

## 🚀 Install Burp Suite

### Community Edition

```bash
sudo ./burpsuite_community.sh
```

### Professional Edition

```bash
sudo ./burpsuite_pro.sh
```

Follow the installation wizard.

---

## ▶️ Launch Burp Suite

```bash
burpsuite
```

If the command is unavailable, launch it manually:

```bash
/opt/BurpSuiteCommunity/BurpSuiteCommunity
```

or

```bash
/opt/BurpSuiteProfessional/BurpSuiteProfessional
```

---

## 🔍 Verify Installation

```bash
which burpsuite
```

or

```bash
burpsuite --help
```

---

## 🔄 Update System

```bash
sudo apt update
sudo apt upgrade -y
```

To update Burp Suite, download and run the latest installer from the official PortSwigger website.

---

## ❌ Uninstall

```bash
sudo rm -rf /opt/BurpSuiteCommunity
```

or

```bash
sudo rm -rf /opt/BurpSuiteProfessional
```

Remove launcher (optional)

```bash
rm ~/.local/share/applications/burpsuite.desktop
```

---

## 📁 Default Installation Path

```text
/opt/BurpSuiteCommunity/
```

or

```text
/opt/BurpSuiteProfessional/
```

---

## 🖥 Supported Operating Systems

- Kali Linux
- Ubuntu
- Debian
- Linux Mint
- Parrot OS
- Fedora (using the appropriate package manager)

---

## 📚 Official Documentation

https://portswigger.net/burp/documentation
---

# <h1 align="center">Windows Installation</h1>

- Download Burp Suite from the official website.
- Run the installer.
- Follow the installation wizard.
- Launch Burp Suite from the Start Menu.
<br>

### Step 1 — Download Burp Suite

Download the latest version from the official PortSwigger website.

https://portswigger.net/burp/releases

---

### Step 2 — Run the Installer

Double-click the downloaded installer.

Example:

```
burpsuite_community_windows-x64_v2025.x.x.exe
```

or

```
burpsuite_pro_windows-x64_v2025.x.x.exe
```

Follow the installation wizard.

---

### Step 3 — Launch Burp Suite

Open Burp Suite from:

```
Start Menu
```

or

```
Desktop Shortcut
```

---

### Step 4 — Verify Java (Optional)

Burp Suite installers include a bundled Java Runtime.

If you already have Java installed, verify it:

```powershell
java --version
```

---

### Step 5 — Check Burp Version

Open **Help → About Burp Suite**

or from PowerShell

```powershell
burpsuite
```

(if Burp has been added to your PATH)

---

### Professional Edition

If you're using **Burp Suite Professional**, sign in with your PortSwigger account or activate it using your **valid license key** when prompted by the application.

---

## Updating Burp Suite

Download the latest installer from:

https://portswigger.net/burp/releases

Run the installer to update your existing installation.

---

## Uninstall

Open

```
Settings
    │
    ▼
Apps
    │
    ▼
Installed Apps
    │
    ▼
Burp Suite
    │
    ▼
Uninstall
```

---

# <h1 align="center">Project Structure</h1>

```text
Burp Suite
│
├── Dashboard
├── Proxy
├── Target
├── Repeater
├── Intruder
├── Decoder
├── Comparer
├── Logger
├── Extensions
└── Settings
```

---

# <h1 align="center">Typical Workflow</h1>

```text
Start Burp Suite
        │
        ▼
Configure Browser Proxy
        │
        ▼
Intercept Requests
        │
        ▼
Analyze Traffic
        │
        ▼
Test Endpoints
        │
        ▼
Identify Vulnerabilities
        │
        ▼
Generate Report
```

---

# <h1 align="center">Common Modules</h1>

### Proxy

Intercept and modify HTTP/HTTPS requests.

### Repeater

Manually resend and modify requests.

### Intruder *(Professional)*

Automate customized request testing.

### Decoder

Encode and decode data.

### Comparer

Compare request and response differences.

### Extensions

Extend Burp functionality using BApps and custom extensions.

---

# <h1 align="center">Learning Resources</h1>

- PortSwigger Web Security Academy
- OWASP Top 10
- Burp Suite Documentation
- PortSwigger Blog

---

# <h1 align="center">Disclaimer</h1>

Use Burp Suite only on systems and applications that you own or have explicit permission to test. Unauthorized security testing may violate laws and organizational policies.

---

<details>
<summary>Credits</summary>

- PortSwigger
- OWASP
- Web Security Academy

</details>
