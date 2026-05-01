# Path Traversal Vulnerabilities - Hands-On Labs

## 🔐 Overview
This repository documents hands-on security labs focused on **Path Traversal Vulnerabilities**, completed on the PortSwigger Web Security Academy platform.

The project demonstrates real-world exploitation techniques, bypass methods, and secure coding principles related to insecure file handling in web applications.

---

## 🎯 Objectives
- Understand how Path Traversal vulnerabilities occur in web applications
- Explore different exploitation techniques in controlled lab environments
- Practice bypassing weak input validation mechanisms
- Analyze real-world attack scenarios
- Strengthen vulnerability assessment and reporting skills

---

## 🧪 Platform
- **Platform:** PortSwigger Web Security Academy  
- **Category:** Web Application Security  
- **Focus:** Path Traversal Vulnerabilities  
- **Date:** May 2026  

---

## 🔍 Topics Covered

### 1. Basic Path Traversal
- Exploiting `../` sequences to access sensitive files  
- Example: `/etc/passwd`

### 2. Encoding-Based Bypass
- URL encoding (`%2e%2e%2f`)  
- Double encoding techniques  
- Filter evasion methods  

### 3. Absolute Path Bypass
- Direct access using full filesystem paths  
- Example:

/etc/passwd


### 4. Prefix Validation Bypass
- Bypassing weak directory restrictions  
- Example:

/var/www/images/../../../etc/passwd


### 5. File Extension Validation Bypass
- Null byte injection technique (legacy systems)  
- Example:

../../../etc/passwd%00.png


---

## 💥 Key Learnings
- Input validation alone is not sufficient protection  
- Canonicalization is critical before file access  
- Security must be enforced on the final resolved path  
- Encoding/decoding order can lead to bypasses  
- Secure design is better than patch-based defense  

---

## 🛠 Technologies & Tools
- Burp Suite  
- Web Browser (DevTools)  
- PortSwigger Web Security Academy  
- Kali Linux (Lab Environment)  

---

## 🧠 Author

**PenTester:** Ali Samir Ali Shalaby  
(Cybersecurity Engineer | Penetration Tester | Web & Network Security | TryHackMe Red Team Path)

- **Email:** alisamir14532@gmail.com  
- **GitHub:** https://github.com/alisamir8898  
- **Platform:** PortSwigger  
- **Location:** Qwesna, Menofia, Egypt  
- **Date:** May 2026  

---

## ⚠️ Disclaimer
This repository is created for **educational and ethical security testing purposes only**.  
All activities were performed in controlled lab environments for learning purposes.

---

## 🚀 Future Work
- Access Control Vulnerabilities (IDOR, Privilege Escalation)  
- Authentication & Session Security (JWT, OAuth)  
- API Security Testing (BOLA, Mass Assignment)  
