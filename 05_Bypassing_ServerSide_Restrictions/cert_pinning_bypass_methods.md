# Advanced Certificate Pinning Bypass Methods

## Introduction

As you've learned, certificate pinning is a security measure where an app's developers embed a list of trusted server certificates directly into the app's code. This prevents you from intercepting HTTPS traffic with a proxy, even if you have installed the proxy's certificate on your device. To perform meaningful API reconnaissance on such an app, you must first bypass this check.

---

## The Frida Universal SSL Unpinning Script

The most common and effective way to bypass pinning is by using a dynamic instrumentation tool like **Frida**. A well-known and powerful script, often called a "universal SSL unpinning script," is your primary tool for this task.

### How the Script Works

This script hooks into the low-level Android APIs that handle SSL/TLS connections, specifically the functions that perform the certificate validation check. When the app's code attempts to verify the server's certificate, your Frida script intercepts that call and forces it to return a "success" value, effectively disabling the pinning check for that app.

### Key Steps to Use It

1.  **Install Frida**: Ensure you have `frida-server` running on your rooted Android device and the `frida` command-line tool installed on your computer.
2.  **Identify the Target**: Find the package name of the app you want to analyze (e.g., `com.example.app`).
3.  **Run the Script**: Execute the command to inject the universal unpinning script into the app.

A typical command might look like this:

```bash
frida -U --no-pause -f com.example.app -l universal_ssl_unpinning.js
