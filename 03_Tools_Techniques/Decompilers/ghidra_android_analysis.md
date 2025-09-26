# Ghidra for Android Analysis

## Introduction

**Ghidra** is a free, open-source software reverse engineering (SRE) framework developed by the National Security Agency (NSA). It is a full-featured, heavyweight tool capable of analyzing a wide variety of executables, including Android's DEX files and the native libraries (`.so` files) often found within APKs.

---

## Core Features for Android RE

* **Unified Analysis**: Ghidra's primary strength is its ability to analyze both Dalvik bytecode and compiled native code (ARM, x86, etc.) within the same project.
* **Native Library Analysis**: Many apps use native code written in C/C++ for performance, to use existing libraries, or to obfuscate critical logic. Ghidra is one of the best tools to disassemble and decompile these `.so` files.
* **Powerful Decompiler**: It features its own high-quality decompiler that can generate C-like pseudocode from assembly for both Dalvik and native instructions.
* **Advanced Scripting**: Ghidra supports extensive scripting with Java and Python (via Jython), allowing you to automate complex analysis tasks.

---

## When to Use Ghidra

While Jadx is often faster for a quick look at Java code, Ghidra is the superior tool when:

1.  **The app contains native libraries**: If the `lib/` folder in an APK is populated, Ghidra is essential for understanding what that native code does.
2.  **Dealing with heavy obfuscation**: Ghidra's powerful analysis engine can sometimes make sense of code that confuses other decompilers.
3.  **Needing a deeper dive**: For complex apps, Ghidra's project-based approach allows you to meticulously cross-reference, rename, and comment on functions across both the Java and native layers of the application.

---

## Authoritative Resources

Ghidra has an official website for general information and a GitHub repository for the source code and releases.

* **Official Website**: [https://ghidra-sre.org/](https://ghidra-sre.org/)
* **Official GitHub Repository**: [https://github.com/NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra)
