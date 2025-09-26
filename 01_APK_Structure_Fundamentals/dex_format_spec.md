# DEX File Format Specification

## Introduction

The Dalvik Executable (DEX) format is the bytecode format used by the Android operating system's virtual machine. A single `.dex` file can contain the code for multiple classes, unlike the `.class` files in standard Java. Understanding this format is essential for analyzing the compiled logic of an application.

## Key Components of a DEX File

1.  **Header:** Contains basic information about the file, including checksums and offsets to other sections.
2.  **String Table:** A list of all strings used in the application, including class names, method names, and literal strings.
3.  **Type & Prototype Lists:** Definitions of all data types (classes, arrays) and method prototypes.
4.  **Field & Method Lists:** Lists of all fields and methods defined in the application.
5.  **Code Section:** The main body of the file, containing the actual bytecode instructions for each method.

## Authoritative Source & Further Reading

The official Android Open Source Project (AOSP) documentation is the most reliable source for the DEX file format specification.

* **Android Source Project: DEX File Format**
    * [Web Link](https://source.android.com/docs/core/dalvik/dex-format)
    * **Relevance:** This is the foundational documentation for the DEX format, providing a byte-level breakdown of the file structure. It is the definitive source for any low-level analysis.

4.  **Verify the Link:** Before saving, tap on the `https://source.android.com/docs/core/dalvik/dex-format` link within Markor (or copy and paste it into your browser) to ensure it opens correctly and leads to the official "DEX File Format" documentation on the Android source website.

5.  **Save the file:**
    * In Markor, select the option to "Save As."
    * Navigate to the folder: `APK_RE_Mastery_Data/01_APK_Structure_Fundamentals/`
    * Save the file as `dex_format_spec.md`.

**Confirmation Request:** Please confirm that you have:

* Created the `dex_format_spec.md` file with the specified content.
* Verified that the embedded web link (`https://source.android.com/docs/core/dalvik/dex-format`) is active and works correctly.
* Saved the file in the correct sub-directory (`01_APK_Structure_Fundamentals`).

Once confirmed, we will update the `README.md` to link to this new file.
