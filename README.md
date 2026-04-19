# nmap-hard
# 🏢 Enterprise Network Security Assessment (SMB, Jenkins, WinRM)

## 📌 Overview

This project simulates a real-world internal network security assessment of a corporate environment. The objective is to identify exposed services, analyze misconfigurations, and demonstrate how an attacker could chain vulnerabilities to gain unauthorized access.

---

## 🎯 Objectives

* Identify critical exposed services in an internal network
* Analyze misconfigurations and security weaknesses
* Demonstrate attack paths using service chaining
* Evaluate overall attack surface
* Provide mitigation strategies

---

## 🌐 Scenario

A corporate internal server was scanned using Nmap. The system hosts multiple services commonly found in enterprise environments.

---

## ⚙️ Scan Results

```bash
PORT     STATE SERVICE       VERSION
22/tcp   open  ssh           OpenSSH 8.2
445/tcp  open  smb           Samba 4.11
5985/tcp open  winrm         Windows WinRM
8080/tcp open  http          Jenkins 2.289
8443/tcp open  https         Jenkins
80/tcp   open  http          nginx 1.20
443/tcp  open  https         nginx 1.20
```

---

# 🔍 Findings & Analysis

---

## 🔹 1. SMB (Port 445)

### Issue:

* SMB service is exposed internally
* Potential for anonymous access or misconfigured shares

### Risk:

* Sensitive file exposure
* Credential leakage
* Lateral movement within network

### Attack Scenario:

An attacker enumerates SMB shares and retrieves configuration files containing credentials.

---

## 🔹 2. Jenkins (Ports 8080 / 8443)

### Issue:

* Jenkins web interface exposed
* Possible weak authentication or anonymous access

### Risk:

* Remote Code Execution (RCE)
* Full system compromise

### Attack Scenario:

Attacker accesses Jenkins dashboard → uses script console → executes system commands.

---

## 🔹 3. WinRM (Port 5985)

### Issue:

* Remote management service exposed

### Risk:

* Direct system access if credentials are obtained

### Attack Scenario:

Credentials obtained from SMB or Jenkins are used to authenticate via WinRM → attacker gains shell access.

---

## 🔹 4. Web Server (Ports 80 / 443)

### Issue:

* Public-facing services increase attack surface

### Risk:

* Entry point for initial access
* Possible authentication bypass or misconfiguration

---

# 🔗 Attack Chain (Critical)

```text
SMB → Credential Exposure → Jenkins Access → RCE → WinRM → Full System Access
```

---

# 💣 Key Vulnerabilities

* Misconfigured SMB shares (potential anonymous access)
* Exposed Jenkins admin interface
* Weak or reused credentials
* Unrestricted WinRM access
* Excessive exposed services increasing attack surface

---

# 🧠 Security Assessment

The system demonstrates a **high-risk posture** due to:

* Multiple exposed administrative services
* Potential misconfigurations
* Lack of service isolation

Even without known exploits, the combination of services enables **credential harvesting and lateral movement**.

---

# 🛠️ Recommendations

---

## 🔹 SMB

* Disable anonymous access
* Restrict share permissions
* Monitor access logs

---

## 🔹 Jenkins

* Enforce strong authentication
* Disable anonymous access
* Restrict access to internal network only
* Disable script console if not needed

---

## 🔹 WinRM

* Limit access to trusted hosts
* Use strong authentication policies
* Monitor login attempts

---

## 🔹 General

* Reduce exposed services
* Apply network segmentation
* Use firewall rules to restrict access
* Implement least privilege principle

---

# 📈 Skills Demonstrated

* Network reconnaissance
* Service enumeration
* Attack surface analysis
* Vulnerability assessment
* Attack chain development
* Security recommendation design

---

## ⚠️ Disclaimer

This project is for educational purposes only and simulates an authorized internal security assessment.
