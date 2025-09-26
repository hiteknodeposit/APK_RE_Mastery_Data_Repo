# OWASP ZAP: The Open-Source Intercepting Proxy

## Introduction

The **OWASP Zed Attack Proxy (ZAP)** is a free, community-driven web application security tool. Like Burp Suite, it functions as a "man-in-the-middle" proxy, allowing you to intercept, inspect, and modify network traffic between a mobile application and its server. Its open-source nature and rich feature set make it a popular choice for developers and security researchers. 

---

## Core Setup & Concepts

The setup process for ZAP is virtually identical to that of Burp Suite:

1.  **Configure ZAP's Local Proxy**: Set up ZAP to listen on a specific IP address and port on your host computer.
2.  **Set Device Proxy**: Configure your Android device's Wi-Fi network to route its traffic through your computer's IP and the port ZAP is listening on.
3.  **Install ZAP's Root CA Certificate**: To decrypt and inspect HTTPS traffic, export ZAP's CA certificate and install it on the Android device's trusted certificate store.

---

## Key Features

* **Intercepting Proxy**: Analyze and modify HTTP/HTTPS requests and responses in real-time.
* **Passive Scanner**: As traffic flows through ZAP, the passive scanner automatically inspects it for potential issues like insecure cookies, missing security headers, and information leakage.
* **Active Scanner**: ZAP can actively launch safe attacks against an app's API to discover common vulnerabilities. This should be used with caution and only against applications you are authorized to test.
* **Extensibility**: ZAP has a marketplace full of free add-ons that provide additional scanning capabilities and integrations.

---

## ZAP vs. Burp Suite

The choice between ZAP and Burp Suite often comes down to preference and budget. ZAP is completely free and offers a feature set comparable to the paid version of Burp Suite. Burp is often considered the standard in professional penetration testing circles, but ZAP is an extremely capable and popular alternative.

---

## Authoritative Resources

ZAP is an official project of OWASP (Open Web Application Security Project).

* **Official Website**: [https://www.zaproxy.org/](https://www.zaproxy.org/)

---
