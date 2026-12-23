# PRIVACY POLICY

**Last Updated:** December 23, 2026  
**Software Name:** Nare: Learning Science  
**Application Version:** 1.0.1 (Version Code 2)  
**Licensor:** Nare Educational Services Team / Atom  
**Jurisdiction:** Republic of South Africa  
**Official Contact Email:** pastrysweetdelights34@gmail.com  

---

## 1. INTRODUCTION & PRIVACY COMMITMENT

This Privacy Policy explains how **Nare: Learning Science** ("Application", "Software", "We", "Us", or "Our") handles data, permissions, and user privacy. 

We are deeply committed to protecting the privacy of students, educators, researchers, and general learners ("Users" or "You"). Our core data philosophy is simple: **YOUR SCIENTIFIC DATA BELONGS TO YOU, AND IT STAYS ON YOUR DEVICE.**

This Application is designed to comply with the **Protection of Personal Information Act 4 of 2013 (POPIA)** of the Republic of South Africa, the **Children's Online Privacy Protection Act (COPPA)**, and the **Google Play Developer Policy on User Data**.

---

## 2. DATA COLLECTION & STORAGE PRACTICES (100% ON-DEVICE)

### 2.1 Zero Remote Telemetry & Zero Cloud Transmission
* We **do NOT collect, harvest, upload, or transmit** any personal identity information, user accounts, email addresses, phone numbers, or hardware identifiers to cloud servers or third parties.
* We **do NOT use advertising SDKs, third-party analytics trackers (such as Google Analytics, Firebase Analytics, or Facebook SDKs)**, or user profiling tools.

### 2.2 Local Database Storage (Room SQL)
All data generated or processed while using the Application is saved **strictly locally** on your Android device within an encrypted Room SQL database:
* **Sensor Telemetry Data:** Acceleration ($a_x, a_y, a_z$), angular velocity ($\omega_x, \omega_y, \omega_z$), and circuit measurements (voltage, current, power).
* **Lab Observations & Notes:** Written student notes, trial observations, and experiment summaries.
* **Custom Experiment Definitions:** User-created mathematical formulas, default mass parameters, and setup dimensions.

Deleting the Application from your device automatically purges all locally stored database records permanently.

---

## 3. ANDROID PERMISSIONS & HARDWARE USAGE

To function as a real-time scientific laboratory logger, the Application requests specific Android system permissions. Here is an exhaustive breakdown of why each permission is required:

### 3.1 Bluetooth Low Energy (BLE) Permissions

#### Android 12 and Above (API Level 31+)
* **`BLUETOOTH_SCAN` (`neverForLocation`)**: Required to discover nearby Bluetooth science sensors (such as Arduino Nano RP2040 Connect or MEMS IMU sensors). We declare the `neverForLocation` flag in our manifest, guaranteeing to Android OS that BLE scanning is used **exclusively for finding science sensors and NEVER for tracking user physical location**.
* **`BLUETOOTH_CONNECT`**: Required to establish a wireless GATT connection to stream live accelerometer and gyroscope data to your screen.

#### Android 11 and Below (API Level 30 and Below)
* **`BLUETOOTH` & `BLUETOOTH_ADMIN`**: Required to initialize Bluetooth hardware on legacy Android versions.
* **`ACCESS_FINE_LOCATION` & `ACCESS_COARSE_LOCATION`**: Requested **solely because legacy Android versions require Location permissions to execute Bluetooth Low Energy scans**. The Application **does NOT record, store, or transmit your GPS or location coordinates**.

### 3.2 Foreground Service & Notification Permissions

* **`FOREGROUND_SERVICE` & `FOREGROUND_SERVICE_CONNECTED_DEVICE` (Android 14+ / API 34+)**: Required to maintain a persistent background service while you conduct physics trials (Free Fall drops, Ramp runs, Spring-Mass oscillations). This prevents Android OS from abruptly killing the BLE connection midway through an active experiment.
* **`POST_NOTIFICATIONS` (Android 13+ / API 33+)**: Required to display a status bar notification (`Arduino RP2040 Connected`) while the sensor is actively streaming data.

---

## 4. STUDENT & CHILDREN'S PRIVACY COMPLIANCE

Because **Nare: Learning Science** is designed for primary schools, high schools, universities, and home study:
1. **No Registration Required:** Students can open and use the Application immediately without creating accounts or supplying personal details.
2. **No Behavioral Advertising:** There are zero ads, popups, or commercial sponsorships.
3. **No Social Features or External Chat:** Students cannot be contacted by strangers or exposed to external web content within the Application.

---

## 5. USER DATA CONTROL & RIGHT TO ERASE (POPIA SECTION 24)

Under POPIA and Google Play guidelines, users have complete control over their local data:
* **Edit & Clear Notes:** You can edit or clear your written lab observations at any time within the app.
* **Delete Individual Sessions:** You can delete any historical experiment run session from the **Recent Runs** list.
* **Delete Custom Experiments:** You can remove any custom experiment formulas you created.
* **Full Data Erase:** Clearing app storage in Android System Settings or uninstalling the Application instantly erases all local data.

---

## 6. THIRD-PARTY LIBRARIES & SOFTWARE ARCHITECTURE

The Application uses trusted, open-source open libraries for local execution only (no remote tracking):
* **Android Jetpack & Room Database:** Local SQLite database ORM.
* **RxJava 3 / Coroutines:** Asynchronous background thread processing for calculus integration and DSP filtering.
* **MPAndroidChart:** Open-source chart rendering library used for displaying live graphs locally.
* **Dagger:** Internal dependency injection.

---

## 7. CHANGES TO THIS PRIVACY POLICY

We may update this Privacy Policy from time to time to reflect hardware updates or regulatory changes. Any updates will be reflected in the updated `PRIVACY_POLICY.md` document with a revised "Last Updated" date.

---

## 8. CONTACT INFORMATION & INQUIRIES

If you have questions about this Privacy Policy, POPIA compliance, or data handling practices in **Nare: Learning Science**, please contact us:

* **Application Name:** Nare: Learning Science  
* **Developer/Team:** Nare Educational Services Team / Atom  
* **Official Contact Email:** pastrysweetdelights34@gmail.com  
* **Governing Law:** Republic of South Africa  
* **Document File:** `PRIVACY_POLICY.md`
