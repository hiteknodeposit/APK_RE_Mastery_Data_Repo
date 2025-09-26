# Certificate Pinning & Integrity Check Bypass

## Introduction

Modern applications, especially those handling sensitive data like banking or social media, use advanced defenses to prevent man-in-the-middle (MitM) attacks and unauthorized use. Two of the most common are **certificate pinning** and **integrity checks** (e.g., Google Play Integrity API).

---

## Certificate Pinning

Certificate pinning is a security mechanism where a mobile app embeds, or "pins," the public key of its server's certificate or Certificate Authority (CA). When the app attempts to establish a secure connection (HTTPS), it compares the server's certificate to the pinned certificate. If they don't match, the connection is immediately terminated. This defeats a classic MitM attack where a proxy, like Burp Suite, presents its own certificate.

**Bypass Techniques:**

* **Frida Scripts:** The most reliable method is to use a dynamic instrumentation tool like **Frida**. Scripts can be written to hook the Android certificate validation methods and force them to always trust the proxy's certificate, regardless of the certificate pinning status. This is a far more effective method than trying to modify the app's code statically.
* **Xposed Modules:** Pre-built Xposed modules are available that globally disable certificate pinning across all applications, though this is less granular than a custom Frida script.

---

## Integrity Checks (e.g., Google Play Integrity API)

The **Google Play Integrity API** is a service that allows developers to verify that their application is running on a genuine, unmodified Android device and that the app binary itself has not been tampered with. It replaces the older SafetyNet Attestation API. The app sends a request to Google's servers, which returns a cryptographic verdict about the device and app integrity.

**Bypass Techniques:**

* **Runtime Modification:** Like certificate pinning, these checks are best bypassed at runtime. The app sends a request to Google, and you must hook the function that receives and interprets the server's response. By using a Frida script, you can intercept the response and force it to be a "success" or "valid" verdict, even if it was originally a "failure."
* **Module-Based Bypass:** For common root solutions like Magisk, there are modules (e.g., MagiskHide, Zygisk) that are designed to hide the traces of a rooted device from integrity APIs.

---

## Authoritative Resources

* **OWASP Mobile Application Security Testing Guide (MSTG) on Anti-Reversing**: [https://owasp.org/www-project-mobile-security-testing-guide/latest/0x05f-testing-resilience.html](https://owasp.org/www-project-mobile-security-testing-guide/latest/0x05f-testing-resilience.html)
* **Frida Codeshare Repository**: [https://codeshare.frida.re/](https://codeshare.frida.re/) - Search for "pinning" or "integrity" for community-contributed bypass scripts.
