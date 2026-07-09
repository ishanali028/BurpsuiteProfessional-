![Burp Suite](https://portswigger.net/burp/images/logos/burp-suite-logo.svg)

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

---

# <h1 align="center">Requirements</h1>

- Java 17 or later
- Windows / Linux / macOS
- 4 GB RAM (Recommended)
- Modern Web Browser

---

# <h1 align="center">Linux Installation</h1>

### Download Burp Suite

```bash
wget https://portswigger.net/burp/releases/download?product=community&type=Linux
```

### Make Installer Executable

```bash
chmod +x burpsuite_community_linux_v*.sh
```

### Install

```bash
./burpsuite_community_linux_v*.sh
```

### Launch

```bash
burpsuite
```

---

# <h1 align="center">Windows Installation</h1>

- Download Burp Suite from the official website.
- Run the installer.
- Follow the installation wizard.
- Launch Burp Suite from the Start Menu.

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
