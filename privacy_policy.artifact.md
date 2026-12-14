# Privacy Policy for 6MIB SMS App

**Effective Date:** November 8, 2026
**Application Title:** 6MIB SMS App
**Package Name (App ID):** `com.geralt.smsapp`
**Application Version:** 2.3

---

## 1. Overview and Core Purpose

**6MIB SMS App** ("the Application", "we", "us", or "our") is a full-featured, local default SMS and MMS messaging application designed for Android devices. The core purpose of the Application is to enable users to send, receive, manage, and encrypt SMS and MMS text messages on their local devices.

> [!IMPORTANT]
> **Zero External Data Transmission:**
> The Application processes all messages, contact names, and encryption operations **100% locally on your device**. The Application does not collect, track, transmit, upload, or sell any personal data, text messages, phone numbers, or contact information to any external server, third party, or cloud service.

---

## 2. Permissions Requested and How They Are Used

To function as a Default SMS Handler, the Application requests specific Android runtime permissions. Each permission is strictly used for its declared core functionality:

| Permission | Category | Intended Use / Purpose |
| :--- | :--- | :--- |
| `SEND_SMS` | Restricted Permission | Enables the user to compose and send SMS text messages. |
| `RECEIVE_SMS` | Restricted Permission | Enables the Application to receive incoming SMS text messages in real-time. |
| `READ_SMS` | Restricted Permission | Reads local SMS threads stored on the device to display conversation history. |
| `WRITE_SMS` | Restricted Permission | Saves sent and received SMS messages into the local Android Telephony database. |
| `RECEIVE_MMS` | Restricted Permission | Receives incoming Multimedia Messaging Service (MMS) content. |
| `RECEIVE_WAP_PUSH` | Restricted Permission | Processes incoming WAP Push messages associated with MMS delivery. |
| `READ_CONTACTS` | Personal Data | Resolves phone numbers to display saved contact names in conversation threads. |
| `POST_NOTIFICATIONS` | System Permission | Displays local status bar notifications when a new SMS message is received (Android 13+). |

> [!NOTE]
> The Application **does not request the `INTERNET` permission** (`android.permission.INTERNET`). The Android operating system kernel strictly blocks the Application from initiating any network connections or socket communications.

---

## 3. Data Collection, Storage, and Retention

### 3.1 Personal Data Handled Locally
- **SMS & MMS Messages:** Stored locally in the Android system's default Telephony database on your device.
- **Contact Information:** Read on-demand from your device's local phonebook (`ContactsContract`) to show display names. Contact data is cached in temporary device memory while the app is active and is never transmitted off the device.
- **Preferences:** Application preferences (such as Dark Mode state and Recycle Bin soft-delete lists) are stored locally in your device's private `SharedPreferences`.

### 3.2 Permanent Deletion
When you permanently delete a message thread in the Application or from the Recycle Bin, the Application executes a local system purge (`contentResolver.delete()`) directly against the device's local SMS database. Once permanently erased, the messages cannot be recovered or restored after uninstalling the Application.

---

## 4. On-Device Encryption

The Application features an optional on-device encryption toggle (`CryptoUtils`). When enabled by the user:
- Text content is encrypted using AES encryption locally before being transmitted over the standard cellular SMS network.
- Decryption occurs locally on the receiving device.
- Encryption keys and cipher operations remain strictly local.

---

## 5. Third-Party Services and Analytics

- **No Third-Party Analytics:** We do not integrate any analytics SDKs (such as Google Analytics, Firebase Analytics, or Mixpanel).
- **No Advertising Networks:** We do not use any ad networks or tracking libraries (such as Google AdMob).
- **No Cloud Services:** We do not connect to external servers or cloud storage providers.

---

## 6. Children's Privacy

The Application does not target children under the age of 13. Because the Application operates entirely on-device without internet transmission or user profiling, no personal information from children is collected or processed.

---

## 7. Security Standards

We prioritize the security of your local data:
- **Local Isolation:** Android application sandbox rules ensure that app data is isolated from unauthorized applications.
- **No Network Attack Surface:** Without internet access, the Application cannot be subjected to remote server data breaches.

---

## 8. Compliance with Google Play Policies

This Privacy Policy complies with Google Play Developer Policy requirements regarding:
- **SMS/MMS Permissions Policy:** The Application is a primary default SMS handler.
- **Prominent Disclosure:** Sensitive permissions (`SEND_SMS`, `READ_SMS`, `READ_CONTACTS`) are explicitly requested at runtime and used strictly for local messaging functionality.

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Any changes will be published with an updated "Effective Date".

---

## 10. Contact Us

If you have any questions or concerns regarding this Privacy Policy or local data handling, please contact:

- **Developer:** Geralt Rivia
- **Package Name:** `com.geralt.smsapp`
- **Email:** `support@geralt-smsapp.local`
