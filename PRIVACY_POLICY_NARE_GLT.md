# PRIVACY POLICY

**Effective Date:** December 24, 2026  
**Last Updated:** December 24, 2026  
**Application Name:** Nare: Grow & Learn Together (The School Assistant Application)  
**Developer & Data Controller:** Matome Modiba ("Developer", "We", "Us", or "Our")  

---

## 1. INTRODUCTION & OVERVIEW

Welcome to **Nare: Grow & Learn Together (The School Assistant Application)** ("Application", "App", or "Service"). We are committed to protecting the privacy, confidentiality, and security of the personal information of our learners, students, parents, guardians, and educators ("User", "Learner", "You", or "Your").

This Privacy Policy explains how **Matome Modiba** (acting as the Responsible Party / Data Controller under applicable data protection laws) collects, uses, discloses, stores, and safeguards your personal information when you download, install, access, or use the Application on Android mobile devices and tablets.

Please read this Privacy Policy carefully. By downloading, creating a profile, or using the Application, you consent to the data collection and processing practices described herein. If you are under 18 years of age (or the legal age of majority in your jurisdiction), you represent that your parent or legal guardian has reviewed and agreed to this Privacy Policy on your behalf.

---

## TABLE OF CONTENTS

1. [Introduction & Overview](#1-introduction--overview)
2. [Responsible Party & Legal Framework (POPIA Compliance)](#2-responsible-party--legal-framework-popia-compliance)
3. [Information We Collect](#3-information-we-collect)
4. [How We Collect Your Information](#4-how-we-collect-your-information)
5. [Purposes & Legal Bases for Data Processing](#5-purposes--legal-bases-for-data-processing)
6. [Children's Privacy & Minor Protection (Under 18)](#6-childrens-privacy--minor-protection-under-18)
7. [Third-Party Backend Services & Cloud Infrastructure](#7-third-party-backend-services--cloud-infrastructure)
8. [No Selling or Marketing of Student Data](#8-no-selling-or-marketing-of-student-data)
9. [Data Security & Technical Architecture](#9-data-security--technical-architecture)
10. [Data Retention & Deletion Policy](#10-data-retention--deletion-policy)
11. [Your Privacy Rights (Access, Correction & Deletion)](#11-your-privacy-rights-access-correction--deletion)
12. [Push Notifications & Communications](#12-push-notifications--communications)
13. [International Data Transfers](#13-international-data-transfers)
14. [Changes to This Privacy Policy](#14-changes-to-this-privacy-policy)
15. [Contact Information & Data Protection Officer](#15-contact-information--data-protection-officer)

---

## 2. RESPONSIBLE PARTY & LEGAL FRAMEWORK (POPIA COMPLIANCE)

### 2.1 POPIA & Applicable Data Protection Laws
This Privacy Policy is designed to comply strictly with the **Protection of Personal Information Act 4 of 2013 ("POPIA")** of the Republic of South Africa, as well as international data protection principles (including relevant aspects of the General Data Protection Regulation - GDPR - and Children's Online Privacy Protection principles where applicable).

### 2.2 Data Controller / Responsible Party Identification
For the purposes of POPIA and applicable data privacy regulations:
- **Responsible Party / Data Controller:** Matome Modiba
- **Application:** Nare: Grow & Learn Together (The School Assistant Application)
- **Contact Email:** privacy@theschoolassistant.app *(or your designated privacy contact address)*

---

## 3. INFORMATION WE COLLECT

We collect information necessary to deliver personalized high school educational tools (Grade 8 to Grade 12), track practice question mastery, enable academic scheduling, stream video lessons, and facilitate student-tutor communications.

### 3.1 Personal Information Provided Directly by You
When you register a profile (`EditProfileScreen` / `StudentViewModel`), edit your details, or use tutoring features, we may collect:
- **Full Name**: Used to personalize your study dashboard, certificates, and tutor interactions.
- **Grade Level**: Grade 8, Grade 9, Grade 10, Grade 11, or Grade 12 (used to serve grade-appropriate practice topics and curriculum content).
- **School Name**: The high school or educational institution you attend.
- **Phone Number**: Used for student verification, account security, and critical service communications.
- **Subject Selections**: Academic subjects you are enrolled in (e.g., Mathematics, Physical Sciences, Life Sciences).
- **Unique Student Identifier**: A unique system-generated key assigned to your student profile for database synchronization.
- **Parent / Guardian Details**: Contact information provided during student verification (`UnlockBottomSheet`) to unlock gated video lessons or community features.

### 3.2 Academic Progress & Performance Data
As you interact with the Application's study modules, we automatically process and record:
- **Mastered Questions**: Question IDs answered correctly under `/student_progress/{uid}/mastered_questions/{subTopicId}/{questionId}`.
- **Practice Streaks**: Daily streak counts (`streak_count`), consecutive active study days, and last practice date (`last_practice_date`).
- **Academic Calendar & Schedules**: Upcoming test and exam dates, subject scopes, study goals, identified academic challenges, and confidence rating scores logged in `AddTestExamScreen`.
- **Quiz Session Progress**: Current active quiz scores, sub-topic completion rates, and question of the day progress.

### 3.3 User-Generated Content & Tutor Communications
When you interact with tutors via the Q&A inbox (`QuestionAndResponseScreen`):
- **Questions & Feedback**: Plain text questions, comments, academic feedback, and tutor replies.
- **Image Uploads**: Photos or snapshot images of math formulas, diagrams, or homework questions uploaded to Firebase Storage (`saveStudentQuestionImage`).

### 3.4 Automated Technical & Telemetry Information
When you launch or use the Application, backend SDKs automatically collect non-personally identifiable technical telemetry:
- **Device Identifiers & Specs**: Device manufacturer, hardware model, screen resolution, RAM, and Android OS version (Min SDK 26 / Android 8.0 up to Android 15 / SDK 35).
- **Firebase Authentication & Installation Tokens**: Anonymous Firebase auth UID, Firebase Installation ID, and Cloud Messaging (FCM) tokens required for notification delivery.
- **Usage & Interaction Telemetry**: Anonymized screen navigation events, button presses, video playback durations, KaTeX rendering performance logs, and application crash reports via Firebase Analytics (`AnalyticsUtil`).

---

## 4. HOW WE COLLECT YOUR INFORMATION

We collect information through three primary mechanisms:

1. **Direct Input**: Information you enter into form fields, subject pickers, calendar date selectors, and messaging text boxes.
2. **Automated Application Processing**: Real-time reactive data pipelines (`RxJava 3`) that track your practice completions, mastery calculations, and streak updates as you answer practice questions.
3. **Integrated Backend SDKs**: Background signals received from Google Firebase services (Firebase RTDB, Firebase Storage, Firebase Auth, and Firebase Cloud Messaging).

---

## 5. PURPOSES & LEGAL BASES FOR DATA PROCESSING

Under POPIA Section 11 and applicable legal standards, we process your personal information strictly for legitimate, defined educational purposes:

| Purpose of Processing | Categories of Data Involved | Legal Basis (POPIA / GDPR) |
| :--- | :--- | :--- |
| **Delivering Educational Services** | Name, Grade Level, Subject Selections, Mastered Questions | Performance of contract & educational service delivery |
| **Personalizing Practice Hub & Video Content** | Grade Level, Subject Choices, Practice Topics | Legitimate interest in providing relevant learning materials |
| **Tracking Progress & Mastery** | Mastered Question IDs, Streak Counters, Quiz Scores | Legitimate interest in student academic growth |
| **Academic Task Scheduling** | Test Dates, Exam Scope, Confidence Ratings | Consent & user-requested tool functionality |
| **Tutoring Q&A & Messaging** | Text Questions, Feedback, Uploaded Problem Images | Consent & user-initiated communication |
| **Student Verification & Fraud Prevention** | Phone Number, Parent/Guardian Contact, Verification Status | Legitimate interest in platform safety & fraud prevention |
| **Push Notifications & Reminders** | FCM Registration Token, Practice Streak Dates | Consent & legitimate educational engagement |
| **App Stability & Analytics** | Device Model, Android OS Version, Anonymized Crash Logs | Legitimate interest in app performance & debugging |

---

## 6. CHILDREN'S PRIVACY & MINOR PROTECTION (UNDER 18)

### 6.1 Special Protections for High School Learners
The Application is specifically built for high school learners in Grade 8 to Grade 12, many of whom are under the age of 18. We take minor privacy extremely seriously and implement strict safeguards:
- **Parental Consent Requirement**: Learners under 18 must use the Application with the knowledge and consent of a parent or legal guardian.
- **Verification Gates**: Gated video content and tutoring community features require student verification (`VerificationStatusViewModel`) and optional parent/guardian confirmation via `UnlockBottomSheet`.
- **Zero Targeted Advertising**: We do NOT display commercial third-party advertisements or use minor data for commercial profiling.

### 6.2 Rights of Parents & Guardians
Parents or legal guardians of learners under 18 may at any time:
- Review the personal information collected from their child.
- Request the correction or complete deletion of their child's profile and data.
- Refuse further collection or processing of their child's information by contacting us at `privacy@theschoolassistant.app`.

---

## 7. THIRD-PARTY BACKEND SERVICES & CLOUD INFRASTRUCTURE

To provide real-time synchronization, cloud video streaming, and reactive data updates, the Application integrates trusted third-party service providers:

### 7.1 Google Firebase
We utilize Google Firebase (operated by Google LLC) for essential backend infrastructure:
- **Firebase Realtime Database (RTDB)**: Stores live practice topics, daily challenge questions, user streak counters, and mastered question progress (`/student_progress/{uid}`).
- **Firebase Authentication**: Manages anonymous user onboarding and secure authentication sessions.
- **Firebase Storage**: Stores educational video content and uploaded student question snapshot images.
- **Firebase Cloud Messaging (FCM)**: Delivers push notifications for tutor replies and daily study reminders.
- **Firebase Analytics & Crashlytics**: Collects anonymized telemetry to detect application crashes and optimize UI responsiveness.

For more information on Google's privacy practices, please visit [Google Privacy Policy](https://policies.google.com/privacy).

---

## 8. NO SELLING OR MARKETING OF STUDENT DATA

WE MATERIALLY COMMITS TO THE FOLLOWING PRIVACY GUARANTEES:

- **NO DATA SELLING**: We do NOT sell, rent, lease, trade, or monetize your personal information, academic performance data, or tutoring inquiries to any third-party advertisers, data brokers, or marketing firms.
- **NO THIRD-PARTY AD TRACKING**: We do NOT embed third-party advertising SDKs, cross-app tracking pixels, or commercial behavioral tracking tools within the Application.
- **NO DISCLOSURE EXCEPT FOR SERVICE PROVISION**: Student data is shared strictly with infrastructure providers (such as Google Firebase) solely to operate the Application.

---

## 9. DATA SECURITY & TECHNICAL ARCHITECTURE

We implement robust administrative, technical, and physical security measures to safeguard student information against loss, theft, unauthorized access, disclosure, copying, or modification:

### 9.1 Multi-Tiered Security Safeguards
- **Reactive Background IO Threading**: 100% of network requests, Room SQLite queries, and Firebase snapshot operations execute on isolated background worker threads (`RxJava 3` IO Schedulers), preventing memory leakage to the UI layer.
- **Encrypted Transmission**: All communication between the Application and Firebase cloud endpoints is encrypted in transit using industry-standard Transport Layer Security (TLS / HTTPS).
- **Firebase Security Rules**: Access to `/student_progress/{uid}` nodes in Firebase Realtime Database is locked down via server-side database rules, ensuring students can only read and write their own progress data.
- **Local Room Database Isolation**: Offline academic task data cached in Room SQLite (`StudentDatabase`) is restricted to the Application's private sandboxed storage directory on the Android device.

---

## 10. DATA RETENTION & DELETION POLICY

### 10.1 Active Account Retention
We retain your personal profile, practice mastery data, and academic task schedules for as long as your student account remains active, or as necessary to fulfill the educational purposes outlined in this Privacy Policy.

### 10.2 Inactive Accounts
Student profiles and progress data associated with accounts that remain completely inactive for a continuous period of twenty-four (24) months will be automatically purged or anonymized from our Firebase Realtime Database.

### 10.3 Immediate User Deletion Requests
You have the right to request immediate deletion of your account and associated data at any time (see Section 11 below).

---

## 11. YOUR PRIVACY RIGHTS (ACCESS, CORRECTION & DELETION)

Under POPIA (Sections 23 & 24) and applicable privacy laws, you (and your parent/guardian if you are a minor) hold the following enforceable rights:

1. **Right to Access**: You may request confirmation of whether we hold personal information about you, as well as a copy of that data.
2. **Right to Correction & Rectification**: You may edit your student profile details directly within the App (`EditProfileScreen`) or request that inaccurate, incomplete, or out-of-date personal information be corrected.
3. **Right to Deletion / Erasure**: You may request the permanent deletion of your student profile, mastered question progress, streak records, and uploaded tutoring images.
4. **Right to Object to Processing**: You have the right to object, on reasonable grounds, to the processing of your personal information.
5. **Right to Withdraw Consent**: Where processing is based on consent, you may withdraw your consent at any time without affecting the lawfulness of prior processing.

### How to Exercise Your Rights
To exercise any of your privacy rights, please submit a written request to our Information Officer at `privacy@theschoolassistant.app`. We will respond to verified requests within thirty (30) days.

---

## 12. PUSH NOTIFICATIONS & COMMUNICATIONS

The Application may send you push notifications via Firebase Cloud Messaging (FCM) regarding:
- Responses from tutors to your submitted questions.
- Daily practice streak reminders (🔥) and Question of the Day alerts.
- Important application feature updates.

You may disable or customize push notifications at any time by navigating to your device settings:  
**Settings > Apps > Nare: Grow & Learn Together > Notifications > Toggle Off**.

---

## 13. INTERNATIONAL DATA TRANSFERS

Our backend services are hosted on Google Firebase cloud infrastructure, which may utilize secure servers located outside the Republic of South Africa (such as in the United States or European Union).

Where personal information is transferred cross-border, we ensure compliance with POPIA Section 72 by verifying that the recipient cloud provider is subject to binding agreements or laws that uphold data protection standards substantially similar to POPIA.

---

## 14. CHANGES TO THIS PRIVACY POLICY

We reserve the right to update or modify this Privacy Policy at any time to reflect changes in our educational features, backend infrastructure, or legal obligations.

When material changes are made, we will update the "Last Updated" date at the top of this Policy and provide notice within the Application or via push notification. We encourage you to review this Privacy Policy periodically to stay informed about how we protect your information.

---

## 15. CONTACT INFORMATION & DATA PROTECTION OFFICER

If you have any questions, concerns, complaints, or requests regarding this Privacy Policy or our data processing practices, please contact our Information Officer:

* **Developer & Responsible Party:** Matome Modiba  
* **Application:** Nare: Grow & Learn Together (The School Assistant Application)  
* **Privacy Contact Email:** pastrysweetdelights34@gmail.com *(or your designated privacy email)*  
* **Jurisdiction:** Republic of South Africa  

If you are unsatisfied with our response to a privacy complaint under POPIA, you have the right to lodge a complaint with the South African Information Regulator:
* **Information Regulator (South Africa)**: [https://inforegulator.org.za/](https://inforegulator.org.za/)
* **Email:** enquiries@inforegulator.org.za / POPIAComplaints@inforegulator.org.za

---

*Copyright © 2026 Matome Modiba. All rights reserved.*
