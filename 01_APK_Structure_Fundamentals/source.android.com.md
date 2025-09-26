# DEX File Format Specification

## Introduction

The Dalvik Executable (DEX) file is the heart of an Android application's logic. It contains the compiled source code (originally Java or Kotlin) that is executed by the Android Runtime (ART). All of an app's activities, services, and logic are defined within one or more `.dex` files, which are then packaged inside the APK.

---

## Key Structural Components

A DEX file has a highly structured format designed for efficient execution on memory-constrained devices. The main sections include:

* **Header:** Contains metadata about the DEX file, such as the version, checksum, file size, and offsets to other data sections. This is the first thing a tool or the OS will read.
* **String IDs:** A list of all strings used in the code, such as variable names, class names, and literals.
* **Type IDs:** A list of all data types (e.g., `int`, `String`, custom classes) referenced in the code.
* **Proto IDs:** A list defining method prototypes, including their return types and parameters.
* **Field IDs:** A list of all fields (class variables) referenced in the code.
* **Method IDs:** A list of all methods referenced in the code.
* **Class Defs:** The definitions for each class in the application. This section brings everything together, defining the class's name, access flags, superclass, interfaces, and its methods and fields.
* **Data Area:** Contains the actual bytecode for the methods, static data, and other supporting information.

---

## Relevance to Reverse Engineering

Understanding the DEX format is fundamental because it's the data structure that reverse engineering tools must parse.

* **Disassembly:** Tools like **baksmali** read the DEX file and convert the bytecode into a human-readable format called **Smali**.
* **Decompilation:** Tools like **Jadx** and **dex2jar** analyze the DEX structure to reconstruct the original Java or Kotlin source code.
* **Modification:** To modify an app's behavior, one must typically edit the Smali code and then reassemble it back into a valid `classes.dex` file using a tool like **smali**.

---

## Authoritative Resources

The official Android Open Source Project (AOSP) documentation provides the definitive specification for the Dalvik Executable format.

* **Official Specification:** [Dalvik Executable Format on source.android.com](https://source.android.com/docs/core/art/dalvik-executable)

---
