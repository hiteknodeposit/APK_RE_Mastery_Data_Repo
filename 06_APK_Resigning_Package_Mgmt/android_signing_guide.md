# Android Signing: The Final Step

## Introduction

After you've reverse engineered, analyzed, and modified an APK, you cannot simply install the new file on an Android device. Every APK must be digitally signed with a cryptographic key. The original signature is lost the moment you modify the APK, so you must **re-sign** it with your own key.

---

## Core Concepts

### Digital Signatures

An Android app's digital signature serves two main purposes:

1.  **Trust**: The signature acts as a certificate of authenticity. The Android OS uses it to verify the developer who created the app. If you install an update to an app, the OS checks if the new version is signed with the same key as the old one.
2.  **Integrity**: The signature protects the APK from being tampered with. If even a single byte of the APK is changed, the signature verification will fail.

### Keystores and Certificates

A digital signature is created using a **keystore**, which is a password-protected file that contains your **private key** and a **public certificate**. You will generate your own keystore to sign the modified APKs.

---

## The Signing Process

The standard tool for this process is **`apksigner`**, which is included in the Android SDK Build-Tools.

1.  **Generate a Keystore**: The first time you sign an app, you must create a keystore. This is done with the `keytool` command-line utility.

    ```bash
    keytool -genkey -v -keystore my-release-key.keystore -alias my_alias -keyalg RSA -keysize 2048 -validity 10000
    ```
    This command creates a new keystore named `my-release-key.keystore`.

2.  **Re-sign the APK**: After you have your modified APK (e.g., from `apktool build`), you use `apksigner` to sign it.

    ```bash
    apksigner sign --ks my-release-key.keystore --out modified-app-signed.apk modified-app.apk
    ```
    This command signs `modified-app.apk` with the specified keystore and saves the output as `modified-app-signed.apk`.

3.  **Verify the Signature**: You can use `apksigner` to check if a signature is valid.

    ```bash
    apksigner verify modified-app-signed.apk
    ```

---

## Signature Schemes

Android has evolved its signature schemes over the years to improve performance and security.
* **v1 (JAR signing)**: The original method.
* **v2 (APK Signature Scheme v2)**: Introduced in Android 7.0, this signs the entire APK file, which allows for faster verification and better integrity protection.
* **v3 (APK Signature Scheme v3)**: Introduced in Android 9.0, it allows for key rotation.

For your purposes, signing with both v1 and v2 schemes is sufficient to ensure compatibility with most devices.

---

## Authoritative Resources

* **Official Android Documentation on Signing**: The official guides are the best and most current resource.
    * [Sign your app on developer.android.com](https://developer.android.com/tools/publishing/app-signing)
* **apksigner Tool Reference**:
    * [apksigner on developer.android.com](https://developer.android.com/studio/command-line/apksigner)
