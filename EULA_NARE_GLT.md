# END USER LICENSE AGREEMENT (EULA)

**Last Updated:** December 24, 2026  
**Application Name:** Nare: Grow & Learn Together (The School Assistant Application)
**Developer & Licensor:** Matome Modiba ("Developer", "Licensor", "We", "Us", or "Our")  

---

### IMPORTANT — READ CAREFULLY BEFORE DOWNLOADING, INSTALLING, OR USING THIS APPLICATION

This End User License Agreement ("EULA", "Agreement", or "Terms") is a binding legal contract between you (either an individual student, parent, legal guardian, educator, or legal entity, referred to herein as "User", "Learner", "You", or "Your") and **Matome Modiba**, the creator and owner of **The School Assistant Application** ("Application", "App", "Software", or "Service").

BY DOWNLOADING, INSTALLING, ACCESSING, OR USING THE SCHOOL ASSISTANT APPLICATION, YOU AGREE TO BE BOUND BY ALL TERMS AND CONDITIONS OF THIS EULA. IF YOU ARE UNDER THE AGE OF 18 (OR THE LEGAL AGE OF MAJORITY IN YOUR JURISDICTION), YOU REPRESENT AND WARRANT THAT YOUR PARENT OR LEGAL GUARDIAN HAS REVIEWED AND AGREED TO THIS EULA ON YOUR BEHALF.

IF YOU DO NOT AGREE TO THE TERMS OF THIS EULA, DO NOT INSTALL, ACCESS, OR USE THE APPLICATION, AND PROMPTLY DELETE ALL COPIES OF THE APPLICATION FROM YOUR DEVICE.

---

## TABLE OF CONTENTS

1. [Grant of License](#1-grant-of-license)
2. [License Restrictions & Prohibited Conduct](#2-license-restrictions--prohibited-conduct)
3. [User Accounts, Registration & Student Verification](#3-user-accounts-registration--student-verification)
4. [Educational Content, LaTeX Rendering & Practice Memos](#4-educational-content-latex-rendering--practice-memos)
5. [User-Generated Content (UGC) & Tutor Messaging](#5-user-generated-content-ugc--tutor-messaging)
6. [Intellectual Property & Content Ownership](#6-intellectual-property--content-ownership)
7. [Third-Party Services, Backend Architecture & Analytics](#7-third-party-services-backend-architecture--analytics)
8. [Data Privacy, Protection & POPIA Compliance](#8-data-privacy-protection--popia-compliance)
9. [System Requirements, Updates & Offline Availability](#9-system-requirements-updates--offline-availability)
10. [Termination & Account Suspension](#10-termination--account-suspension)
11. [Disclaimer of Warranties](#11-disclaimer-of-warranties)
12. [Limitation of Liability](#12-limitation-of-liability)
13. [Indemnification](#13-indemnification)
14. [Governing Law & Dispute Resolution](#14-governing-law--dispute-resolution)
15. [Modifications to this Agreement](#15-modifications-to-this-agreement)
16. [Severability & Entire Agreement](#16-severability--entire-agreement)
17. [Contact Information](#17-contact-information)

---

## 1. GRANT OF LICENSE

### 1.1 Limited Scope of License
Subject to your continuous compliance with the terms of this EULA, the Developer grants you a personal, revocable, non-exclusive, non-transferable, non-sublicensable, limited license to download, install, and execute one (1) copy of the Application on a compatible Android mobile device or tablet owned or controlled by you, solely for your personal, non-commercial educational purposes (specifically targeting Grade 8 to Grade 12 high school curriculum support, practice topic mastery, calendar exam scheduling, video lesson viewing, and tutoring interaction).

### 1.2 Reservation of Rights
This Application is licensed, not sold, to you. The Developer retains all rights, titles, and interests in and to the Application, including all associated software code, UI/UX designs, algorithms, graphics, databases, media files, and intellectual property rights not expressly granted to you under this EULA.

---

## 2. LICENSE RESTRICTIONS & PROHIBITED CONDUCT

You expressly agree that you will **NOT**, directly or indirectly, nor will you permit or authorize any third party to:

1. **Decompile or Reverse Engineer**: Reverse engineer, decompile, disassemble, modify, translate, adapt, or attempt to derive the source code, underlying algorithms, structure, or protocol of the Application, its Jetpack Compose screens, RxJava reactive pipelines, Room SQLite databases, or Firebase data structures.
2. **Commercialize or Redistribute**: Sell, lease, rent, license, sublicense, distribute, assign, frame, mirror, or otherwise commercially exploit the Application or any educational content contained therein (including video lessons, practice questions, LaTeX solution memos, and daily challenges).
3. **Data Scraping & Automated Access**: Use any automated script, bot, spider, scraper, crawler, or data-mining tool to extract data, text, video streams, practice questions, or solutions from the Application’s Firebase Realtime Database or Storage endpoints.
4. **Bypass Verification & Security**: Circumvent, disable, manipulate, or tamper with any security measures, student verification gates (`VerificationStatusViewModel`), anti-double-scoring mechanisms, content gating (`UnlockBottomSheet`), or Firebase Authentication controls.
5. **Cheating & Academic Misconduct**: Use the Application, tutor messaging feature, or Examiner Memos to facilitate academic dishonesty, unauthorized test collaboration, plagiarism, or impersonation during official school examinations.
6. **Content Alteration**: Modify, alter, remove, or obscure any copyright notices, trademark tags, watermarks, proprietary legends, or disclaimers embedded within the Application or its video/text assets.

---

## 3. USER ACCOUNTS, REGISTRATION & STUDENT VERIFICATION

### 3.1 Anonymous Onboarding & Account Registration
The Application may permit initial anonymous access via Firebase Anonymous Authentication to enable Onboarding preview features. However, to access practice progress saving, streak persistence, task scheduling, messaging, or gated video lessons, you must create a registered Student Profile (`StudentViewModel` / `EditProfileScreen`) providing accurate details, including:
- Student Full Name
- Grade Level (Grade 8 to Grade 12)
- School Name & Contact Information
- Phone Number & Subject Choices

### 3.2 Accuracy of Account Information
You represent and warrant that all registration information submitted by you is true, accurate, current, and complete. You are responsible for maintaining the confidentiality of your account credentials and for all activities that occur under your account.

### 3.3 Minors & Parental Consent
If you are under 18 years of age (or the legal age of majority in your jurisdiction), you confirm that your parent or legal guardian has reviewed and consented to your registration and use of the Application. The Application reserves the right to request proof of parental consent or student verification at any time.

### 3.4 Student Verification Gate
Certain premium or gated features—including full-screen vertical video lessons, community Q&A forums, and direct tutoring access—may require explicit student verification (`isStudentVerified`). The Developer reserves the right to revoke or restrict access to verified features if account details are found to be fraudulent, misleading, or in violation of these Terms.

---

## 4. EDUCATIONAL CONTENT, LATEX RENDERING & PRACTICE MEMOS

### 4.1 Curriculum Alignment & Accuracy
The Application provides educational tools, practice topic carousels, sub-topic question banks, and daily challenges intended to support South African Grade 8 through Grade 12 curricula (such as CAPS/IEB standards for Mathematics, Physical Sciences, and related subjects). While the Developer strives for academic rigor and accuracy:
- Educational content is provided for supplementary study purposes only.
- The Developer makes no guarantees that using the Application will result in specific exam scores, grades, or academic outcomes.

### 4.2 Smart Hybrid KaTeX Math Rendering
The Application incorporates embedded WebViews and the KaTeX JavaScript engine (`LaTexText`) to render mathematical formulas, fractions, matrices, and expressions. You acknowledge that:
- Formatting, formula rendering, or LaTeX parsing may vary across different hardware devices, screen resolutions, or Android operating system versions.
- If LaTeX formulas fail to render legibly on your device screen, the Application provides a **Plain Text Question Transcript** (`PlainTextQuestionBottomSheet`) as an accessibility fallback.

### 4.3 Solution Memos & Exam Integrity
The Application provides step-by-step Examiner Solution Memos to assist learners in understanding correct problem-solving methodologies. Solution Memos are accessible only after a learner submits their answer to a practice question (`isSubmitted == true`). You agree not to attempt to breach, bypass, or manipulate UI states to view solution memos prior to answering questions.

---

## 5. USER-GENERATED CONTENT (UGC) & TUTOR MESSAGING

### 5.1 Interactive Tutoring & Q&A Inbox
The Application includes a messaging interface (`QuestionAndResponseScreen`) allowing students to submit academic inquiries, text questions, feedback, and optional snapshot images (`saveStudentQuestionImage`) to expert tutors.

### 5.2 Acceptable Use Policy for Messaging
When submitting content or interacting with tutors, you agree NOT to send, upload, transmit, or distribute any material that:
- Is unlawful, harmful, threatening, abusive, harassing, defamatory, vulgar, obscene, or invasive of another's privacy.
- Contains sexually explicit images, violent imagery, hate speech, or inappropriate material.
- Promotes illegal acts, self-harm, or substance abuse.
- Infringes upon third-party copyrights, patents, trademarks, or trade secrets.
- Contains viruses, malware, Trojan horses, or corrupted files.

### 5.3 License to User Content
By submitting questions, feedback, or images through the Application, you grant the Developer a worldwide, non-exclusive, royalty-free, perpetual, transferable license to use, reproduce, display, adapt, and distribute such content solely for the purpose of operating, improving, providing tutoring responses, and enhancing the educational quality of the Application.

### 5.4 Moderation & Right to Terminate
The Developer reserves the right (but assumes no obligation) to monitor, review, edit, reject, or remove any User-Generated Content or tutoring inquiry that violates this EULA, and to suspend or permanently block users who engage in abusive or inappropriate communication.

---

## 6. INTELLECTUAL PROPERTY & CONTENT OWNERSHIP

### 6.1 Application IP
All rights, title, and interest in and to **The School Assistant Application**, including without limitation software code (Kotlin, Java, XML), Jetpack Compose composables, RxJava pipelines, database schemas, graphic designs, icons, video lessons, practice question banks, daily challenge databases, trade secrets, logos, and trademarks ("Matome Modiba / The School Assistant Application") are and shall remain the exclusive property of **Matome Modiba**.

### 6.2 Third-Party Software Credits & Open Source
The Application utilizes third-party open-source libraries and frameworks under their respective licenses:
- **Android Jetpack & Jetpack Compose**: Licensed under Apache License 2.0.
- **Firebase SDKs** (Auth, RTDB, FCM, Analytics): Google APIs Terms of Service.
- **Media3 ExoPlayer**: Licensed under Apache License 2.0.
- **RxJava 3**: Licensed under Apache License 2.0.
- **Coil 3**: Licensed under Apache License 2.0.
- **KaTeX Engine**: Licensed under MIT License.

Nothing in this EULA transfers ownership of third-party components to you or alters third-party open-source license agreements.

---

## 7. THIRD-PARTY SERVICES, BACKEND ARCHITECTURE & ANALYTICS

### 7.1 Backend Connectivity
The Application relies on cloud infrastructure powered by **Google Firebase** (Realtime Database, Authentication, Cloud Messaging, and Storage) to synchronize live practice topics, daily questions, streaks, mastery records, task calendar events, and tutoring messages.

### 7.2 Service Uptime & Cloud Dependency
You acknowledge that continuous access to cloud features, live topics, video streaming, and streak syncing requires an active internet connection (Wi-Fi or cellular data). The Developer is not responsible for data costs, network latency, cellular carrier downtime, or Firebase service interruptions outside the Developer's reasonable control.

### 7.3 Firebase Analytics & Telemetry
The Application may collect aggregated, non-personally-identifiable usage statistics, interaction events (e.g., button presses, screen views, quiz completions), and crash logs via `AnalyticsUtil` / Firebase Analytics to improve application stability and optimize user experience.

---

## 8. DATA PRIVACY, PROTECTION & POPIA COMPLIANCE

### 8.1 Personal Data Collection
The Developer collects and processes personal information necessary to deliver educational services, including student profile information (name, grade, school, phone number), academic task schedules, practice mastery statistics, and tutoring messages.

### 8.2 Compliance with South African POPIA & International Laws
Where applicable, the Developer complies with the **Protection of Personal Information Act 4 of 2013 ("POPIA")** of South Africa and relevant data protection principles:
- Personal information is collected for specified, explicit, and legitimate educational purposes.
- Reasonable technical and organizational measures (including RxJava IO thread isolation, secure Firebase security rules, and encrypted transmission) are employed to safeguard student data against unauthorized access, destruction, or disclosure.
- Learners or parents may request access to, correction of, or deletion of their personal profile data by contacting the Developer.

### 8.3 Data Sharing
The Developer does **NOT** sell, trade, or rent student personal data to third-party advertisers or marketers. Data is only processed through trusted cloud infrastructure providers (e.g., Google Firebase) strictly for Application functionality.

---

## 9. SYSTEM REQUIREMENTS, UPDATES & OFFLINE AVAILABILITY

### 9.1 Minimum Hardware & OS Requirements
- **Minimum Android Version**: Android 8.0 (Oreo) / API Level 26.
- **Target Android Version**: Android 15 / API Level 35.
- **Hardware**: Compatible ARM/x86 device with active display and minimum RAM requirements suitable for software-rendered math WebViews and Media3 video playback.

### 9.2 Application Updates & Patches
The Developer may, from time to time, issue mandatory or optional updates, bug fixes, features, or performance patches. You agree that the Developer may deploy updates automatically through Google Play Store or require you to install updated versions to maintain compatibility, access Firebase backend endpoints, or continue using the Application.

### 9.3 Offline Functionality & Room Persistence
Selected features (such as local calendar task caching via Room SQLite database) may function offline. However, live practice topics, daily challenge rotation, video streaming, and mastery syncing require an active internet connection.

---

## 10. TERMINATION & ACCOUNT SUSPENSION

### 10.1 Termination by User
You may terminate this EULA at any time by uninstalling the Application and deleting all copies from your devices.

### 10.2 Termination by Developer
The Developer reserves the right to immediately suspend or terminate your license, account access, or access to verified student features without prior notice if:
- You breach any material provision of this EULA.
- You engage in fraudulent registration, cheating, reverse engineering, or system abuse.
- You transmit inappropriate, offensive, or illegal content to tutors or community forums.
- Required by law, court order, or regulatory authority.

### 10.3 Effect of Termination
Upon termination of this EULA, all rights granted to you hereunder shall immediately cease, and you must immediately cease all use of the Application and delete all copies in your possession or control.

---

## 11. DISCLAIMER OF WARRANTIES

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE APPLICATION IS PROVIDED **"AS IS"** AND **"AS AVAILABLE"**, WITH ALL FAULTS AND WITHOUT WARRANTY OF ANY KIND.

THE DEVELOPER EXPRESSLY DISCLAIMS ALL WARRANTIES, EXPRESS, IMPLIED, STATUTORY, OR OTHERWISE, INCLUDING BUT NOT LIMITED TO:
1. IMPLIED WARRANTIES OF MERCHANTABILITY, SATISFACTORY QUALITY, FITNESS FOR A PARTICULAR EDUCATIONAL PURPOSE, AND NON-INFRINGEMENT.
2. ANY WARRANTY THAT THE APPLICATION WILL MEET YOUR ACADEMIC REQUIREMENTS, GUARANTEE PASSING EXAM MARKS, OR COMPLY WITH FUTURE CURRICULUM REVISIONS.
3. ANY WARRANTY THAT THE OPERATION OF THE APPLICATION, KATEX MATH RENDERING, EXOPLAYER VIDEO STREAMING, OR FIREBASE SYNCHRONIZATION WILL BE UNINTERRUPTED, TIMELY, SECURE, ACCURATE, OR ERROR-FREE.

---

## 12. LIMITATION OF LIABILITY

TO THE FULLEST EXTENT PERMITTED BY LAW:

1. **EXCLUSION OF CONSEQUENTIAL DAMAGES**: IN NO EVENT SHALL **MATOME MODIBA**, THE DEVELOPER, AFFILIATES, AGENTS, OR TUTORS BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, PUNITIVE, OR EXEMPLARY DAMAGES WHATSOEVER—INCLUDING BUT NOT LIMITED TO LOSS OF DATA, ACADEMIC MARKS, SCHOOL ADMISSION OPPORTUNITIES, LOSS OF GOODWILL, DEVICE DAMAGE, OR BUSINESS INTERRUPTION—ARISING OUT OF OR RELATED TO YOUR USE OR INABILITY TO USE THE APPLICATION, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.
2. **CAP ON TOTAL LIABILITY**: IN NO EVENT SHALL THE DEVELOPER'S TOTAL AGGREGATE LIABILITY TO YOU FOR ALL CLAIMS, DAMAGES, LOSSES, AND CAUSES OF ACTION ARISING OUT OF OR RELATING TO THIS EULA OR THE APPLICATION EXCEED THE AMOUNT PAID BY YOU (IF ANY) FOR ACCESSING THE APPLICATION, OR ONE HUNDRED SOUTH AFRICAN RAND (R100.00 ZAR), WHICHEVER IS LESS.

---

## 13. INDEMNIFICATION

You agree to indemnify, defend, hold harmless, and release **Matome Modiba**, the Developer, tutors, and contributors from and against any and all claims, liabilities, losses, damages, demands, costs, expenses, and fees (including reasonable legal attorneys' fees) arising out of or related to:
- Your violation or breach of any term of this EULA.
- Your misuse of the Application, practice question banks, or solution memos.
- Any User-Generated Content or messaging inquiry submitted by you.
- Your violation of any third-party right, including copyright, intellectual property, or privacy rights.

---

## 14. GOVERNING LAW & DISPUTE RESOLUTION

### 14.1 Governing Law
This EULA and any dispute or claim arising out of or in connection with it or its subject matter shall be governed by, construed, and enforced in accordance with the laws of the **Republic of South Africa**, without regard to its conflict of law principles.

### 14.2 Jurisdiction & Dispute Resolution
Any dispute, controversy, or claim arising out of or relating to this EULA, including the validity, breach, or termination thereof, shall be subject to the exclusive jurisdiction of the competent courts located within the Republic of South Africa.

---

## 15. MODIFICATIONS TO THIS AGREEMENT

The Developer reserves the right, at his sole discretion, to modify, update, or revise this EULA at any time. Modified versions will be published within the Application or posted in connection with application updates, with an updated "Last Updated" date at the top of this document.

Your continued use of the Application following the posting of any changes to this EULA constitutes your binding acceptance of such modifications. If you do not agree to the updated terms, you must stop using the Application and uninstall it.

---

## 16. SEVERABILITY & ENTIRE AGREEMENT

### 16.1 Severability
If any provision of this EULA is held to be illegal, invalid, or unenforceable under applicable law by a court of competent jurisdiction, such provision shall be modified to the minimum extent necessary to make it valid and enforceable, and the remaining provisions of this EULA shall remain in full force and effect.

### 16.2 Entire Agreement
This EULA constitutes the complete, entire, and exclusive agreement between you and the Developer regarding **The School Assistant Application**, superseding all prior or contemporaneous oral or written proposals, communications, understandings, or agreements between the parties relating to the Software.

---

## 17. CONTACT INFORMATION

If you have any questions, concerns, feedback, or legal inquiries regarding this EULA or **The School Assistant Application**, please contact:

* **Developer:** Matome Modiba  
* **Application:** Nare: Grow & Learn Together (The School Assistant Application) 
* **Platform:** Android (Grade 8 to Grade 12 Learning Assistant)  
* **Support Email:** support@theschoolassistant.app *(or your designated support address)*  

---

*Copyright © 2026 Matome Modiba. All rights reserved.*
