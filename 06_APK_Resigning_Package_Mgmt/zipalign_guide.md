# Zipalign: APK Optimization

## Introduction

**Zipalign** is an essential optimization tool that must be run on every APK before it is signed and deployed. Its purpose is to ensure that all uncompressed data starts with a specific alignment relative to the beginning of the file. This simple process allows the Android operating system to access resource data directly from the APK file without decompressing it first, significantly reducing memory usage and speeding up the application.

---

## How It Works

Without `zipalign`, the various data files within an APK archive are not guaranteed to be aligned. When the Android system needs to read a resource (like an image), it might have to read a large portion of the file, decompress it in memory, and then parse the data, which is slow and memory-intensive.

`zipalign` ensures that the start of every data file is aligned on a 4-byte boundary. Because of this alignment, the OS can map the resource directly into memory, enabling it to read the data as if it were a simple file on the disk, with no need for decompression. This is particularly important for resource files like images and XML layouts.

---

## The Workflow

The `zipalign` tool is part of the Android SDK Build-Tools and is typically run *before* the `apksigner` tool.

1.  **Build the APK**: Use `apktool b` to create the unsigned, unaligned APK.

2.  **Run `zipalign`**: Apply the optimization to the unsigned APK.

    ```bash
    zipalign -p 4 your-unaligned-app.apk your-aligned-app.apk
    ```

    * `-p 4`: Specifies a 4-byte alignment, which is the standard for Android.
    * `your-unaligned-app.apk`: The input file from `apktool`.
    * `your-aligned-app.apk`: The optimized output file.

3.  **Sign the APK**: Now, use `apksigner` to sign the **aligned** APK. Signing an unaligned APK or running `zipalign` after signing can invalidate the signature.

    ```bash
    apksigner sign --ks my-release-key.keystore --out modified-app-signed.apk your-aligned-app.apk
    ```

---

## Authoritative Resources

* **Official Android Documentation on Zipalign**: The official reference is the most accurate source for the tool's usage.
    * [zipalign on developer.android.com](https://developer.android.com/studio/command-line/zipalign)
