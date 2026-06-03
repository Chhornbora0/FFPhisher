# FFPhisher
# 🛠️ Automated Local Dev Server & Tunnel Suite

This workspace template is configured for web developers and system administrators to automate the deployment of local web assets, capture routing telemetry, and expose development environments securely via edge tunnels.

---

## ✨ Features
* 🌐 Automated Dev Server: Spawns a standard local PHP built-in server instance (`127.0.0.1:8080`) seamlessly.
* 🛡️ Clean Console Output: Filters raw telemetry streams from tunneling software to show only the active public connection link, preventing terminal clutter.
* 📍 Proxy-Aware Logger: Leverages standard upstream routing headers (`CF-Connecting-IP` / `X-Forwarded-For`) to properly resolve original visitor IPs when running behind a proxy network.

---

## 📋 Environment Configuration & Dependencies

To execute and manage this development stack on Debian-based Linux environments (e.g., Kali Linux, Ubuntu, Debian), initialize the necessary system packages and tools.

### 1. Core Host Utilities (`sudo apt`)
Update your system repository index and install the standard command-line interfaces for PHP and Python package management:

```bash
sudo apt update && sudo apt install php-cli php-common python3-pip wget -y
# Download the stable production architecture build

- wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb

# Execute a privileged installation via the native package installer

-sudo dpkg -i cloudflared-linux-amd64.deb

# How to set up and open tools :

-sudo apt update && sudo apt install php-cli php-common -y

-sudo apt install python3-pip -y

-python3 code.py

# tools picture:
==================================================
  ____  _     _     _               
 |  _ \| |__ (_)___| |__   _ _  
 | |_) | '_ \| / __| '_ \ / _ \ '__|
 |  /| | | | \ \ | | |  __/ |   
 |_|   |_| |_|_|___/_| |_|\___|_|   
                                    
         LOCAL DEV SERVER & TUNNEL TOOL
==================================================
 [1] Start Local Dev Environment
 [2] View Server Logs & Telemetry
 [3] Exit Tool
--------------------------------------------------
Select an option: _
# file 
📁 WORKSPACE/
├── 📄 code.py          
├── 📄 index.html       
├── 📄 capture.php      
└── 📄 README.md       
