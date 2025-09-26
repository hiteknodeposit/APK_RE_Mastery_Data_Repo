# ADB: The Android Debug Bridge

## Introduction

The **Android Debug Bridge (ADB)** is a versatile command-line tool included in the Android SDK Platform-Tools. It acts as a client-server program, allowing your development machine to communicate directly with a connected Android device (or emulator) to issue commands, transfer files, and manage applications.

---

## Core Commands by Function

### Device Management
* `adb devices`: Lists all connected devices and their connection state. The first command you should always run.
* `adb connect <ip_address>`: Connects to a device over a network (Wi-Fi debugging).
* `adb reboot`: Reboots the connected device.

### Application Management
* `adb install myapp.apk`: Installs an APK onto the device.
* `adb uninstall com.example.app`: Uninstalls an application using its package name.

### File Transfer
* `adb push local-file.txt /sdcard/`: Copies a file from your computer **to** the device.
* `adb pull /sdcard/remote-file.txt .`: Copies a file **from** the device to your computer.

### Shell Access
* `adb shell`: Starts a remote Linux shell session directly on the device.
* `adb shell [command]`: Executes a single shell command without starting an interactive session (e.g., `adb shell ls /data/local/tmp`).

### Logging
* `adb logcat`: Streams the device's system logs (Logcat) to your terminal. This is invaluable for monitoring an app's real-time activity and debugging crashes.

---

## Relevance to Reverse Engineering

ADB is the backbone of the mobile reverse engineering workflow:
* **Installing Apps**: You use `adb install` to deploy your modified and re-signed APKs.
* **Deploying Tools**: `adb push` is used to place essential tools like `frida-server` onto the device's file system.
* **Data Extraction**: `adb pull` is used to retrieve an app's private data or other interesting files from the device.
* **Runtime Inspection**: `adb logcat` provides a live feed of what the app is doing, often revealing errors or sensitive information.

---

## Authoritative Resources

ADB is part of the official Android SDK Platform-Tools, which can be downloaded directly from Google.
* **Official Download & Documentation**: [Android Debug Bridge (adb) on developer.android.com](https://developer.android.com/tools/adb)
