# Jadx: DEX to Java Decompiler

## Introduction

**Jadx** is a decompiler designed to convert Dalvik Executable (`.dex`) and Android Package (`.apk`) files into Java source code. While the output is not meant to be recompiled, its high accuracy and readability make it an indispensable tool for analyzing and understanding an application's internal workings.

---

## Core Features

* **GUI and CLI**: Jadx comes in two forms: `jadx-gui` provides a feature-rich graphical interface for browsing code, while the command-line version is useful for automated processing.
* **Excellent Code Navigation**: The GUI client functions like a simple IDE. It supports full-text search, finding usages of methods and classes, and clicking on class names to jump directly to their definition. 
* **Resource and Manifest Viewer**: Like apktool, Jadx can decode and display resources (layouts, strings) and the `AndroidManifest.xml`, making it a comprehensive tool for initial analysis.
* **Deobfuscation Support**: Jadx has built-in features to help make sense of obfuscated code, such as automatically renaming variables and methods to be more meaningful.

---

## The Jadx + apktool Workflow

Jadx and apktool are not competitors; they are complementary tools used in a common workflow:

1.  **Analyze in Jadx**: Open the target APK in `jadx-gui` to read the Java code. This allows you to quickly understand the program's logic and identify the specific methods or classes you want to modify.
2.  **Disassemble with apktool**: Once you know *what* to change, use `apktool d` to get the editable Smali code.
3.  **Modify Smali**: Locate the corresponding Smali code for the Java logic you identified in Jadx and apply your changes.
4.  **Rebuild with apktool**: Use `apktool b` to reassemble the modified Smali and resources into a new APK.

This workflow combines the readability of Java for analysis with the modifiability of Smali for implementation.

---

## Authoritative Resources

The official GitHub repository is the central hub for downloads, documentation, and the source code.

* **Official GitHub Repository**: [https://github.com/skylot/jadx](https://github.com/skylot/jadx)

---
