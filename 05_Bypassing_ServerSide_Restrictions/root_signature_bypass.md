# Root & Signature Detection Bypass

## Introduction

Modern applications, especially those that handle sensitive data (e.g., banking apps, streaming services), include checks to ensure they are running on a device that has not been tampered with. The two most common checks are **root detection** and **signature verification**. Bypassing these is essential to perform analysis or modification.

---

## Root Detection Bypass

### How It Works

Apps check for root in a variety of ways:

1.  **File System Checks**: The app looks for specific files or directories that only exist on a rooted device, such as `/system/bin/su` or `/system/xbin/su`.
2.  **Package Manager Checks**: The app checks if a known root management app (e.g., Magisk Manager, SuperSU) is installed on the device.
3.  **Command Execution**: The app tries to run a command that requires root permissions and checks if it succeeds.
4.  **`getprop` Checks**: The app inspects Android system properties for values that indicate a rooted state or an emulator.

### Bypassing It

The most reliable way to bypass root detection is with a dynamic tool like **Frida** or a framework like **Magisk**.

* **Frida Scripts**: Similar to our approach for certificate pinning, you can use a Frida script to hook the methods that perform root checks and force them to return a `false` or `null` value. This is a targeted approach for a specific app.
* **MagiskHide / Zygisk**: Magisk is a powerful rooting solution that provides a feature to hide its presence from applications. It works at a low level, making the device appear unrooted to the app, which is often the easiest and most reliable solution.

---

## Signature Verification Bypass

### How It Works

Every Android app is signed with a unique digital certificate. When you install an app from a legitimate source, the Android OS verifies this signature. More advanced apps perform a **self-check**, re-verifying their own signature at runtime to ensure the app hasn't been modified. If you use `apktool` to modify an APK, the original signature is invalidated, and the app will detect the change.

### Bypassing It

This is a more difficult challenge, as it's a cryptographic check.

* **Frida/Xposed Hooking**: The primary method is to find the function that performs the signature check and hook it. The check will likely compare a computed hash of the APK with a hardcoded value. You can force the function to return `true` or jump to the "success" code path, bypassing the check entirely.
* **Patching Smali**: In some cases, if the logic is simple enough, you can find the Smali code for the signature check (`if-eqz`, `if-ne`) and modify the jump instruction to always branch to the successful outcome. This requires a deep understanding of Smali and the app's logic.

---

## Authoritative Resources

* **OWASP Mobile Security Testing Guide**: Provides a comprehensive guide on root detection and anti-tampering measures.
    * [Root Detection on OWASP](https://owasp.org/www-project-mobile-security-testing-guide/latest/10-testing-security-controls/07-testing-anti-tampering-and-anti-debugging/01-testing-for-root-detection)
* **Frida-Codeshare**: The best source for community-developed bypass scripts.
    * [Frida Root Bypass Scripts](https://codeshare.frida.re/@dziban/android-bypass-root/)

---
