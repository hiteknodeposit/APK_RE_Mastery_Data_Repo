# Burp Suite: Intercepting Network Traffic

## Introduction

**Burp Suite** is the premier tool for performing security testing of web applications. In the context of mobile security, it acts as a "man-in-the-middle" intercepting proxy. It sits between your Android device and the internet, allowing you to view, modify, drop, or replay any network request the application makes. The free Community Edition is sufficient for many reverse engineering tasks.

---

## Core Setup & Concepts

1.  **Proxy Listener**: You configure Burp Suite to listen for connections on a specific IP address and port on your computer.
2.  **Device Proxy Configuration**: On your Android device, you modify your Wi-Fi settings to use your computer's IP and the configured port as its HTTP proxy. All network traffic from the phone will now be routed through your computer running Burp.
3.  **CA Certificate Installation**: For Burp to decrypt and inspect **HTTPS** traffic, you must install its custom Certificate Authority (CA) certificate on your Android device. This tells the device to trust the encrypted traffic that Burp is re-encrypting.

---

## Key Features for Mobile Analysis

* **Proxy > Intercept**: The core feature. You can pause requests and responses in real-time, modify them (e.g., change a user ID, alter a purchase amount), and then forward them to their destination. 
* **Proxy > HTTP History**: A complete, passive log of every request the application has made. This is invaluable for understanding the API endpoints.
* **Repeater**: Send any request from your history to the Repeater tab. Here, you can tweak the request parameters and resend it as many times as you like to probe the server's responses.
* **Intruder**: An automated tool for launching customized attacks against an app's API, such as fuzzing for vulnerabilities.

---

## Relevance to Reverse Engineering

* **API Discovery**: Burp provides the clearest view of an app's backend API, revealing endpoints, required headers, and data formats (e.g., JSON).
* **Bypassing Client-Side Logic**: You can trick the client by modifying server responses. For example, intercept a login response and change `"success": false` to `"success": true`.
* **Finding Server-Side Vulnerabilities**: Many critical bugs aren't in the APK but on the server. Burp is the tool to find them.

---

## Authoritative Resources

Burp Suite is developed by PortSwigger. Their website has the download links and extensive documentation.

* **Official Website**: [https://portswigger.net/burp](https://portswigger.net/burp)

---
