# END-USER LICENSE AGREEMENT (EULA)

**Last Updated:** December 23, 2026  
**Software Name:** Nare: Learning Science 
**Application Version:** 1.0.1 (Version Code 2)  
**Licensor:** Nare Educational Services Team / Atom  
**Jurisdiction:** Republic of South Africa  

---

### IMPORTANT — READ CAREFULLY BEFORE INSTALLING OR USING THE APPLICATION

This End-User License Agreement ("EULA" or "Agreement") is a legal agreement between you (either an individual student, educator, researcher, or educational institution, hereinafter referred to as "Licensee" or "User") and the Licensor governing your use of the **School Scientific Journal** mobile application for Android devices, including all associated software code, domain physics engines, documentation, and user interfaces (collectively, the "Software" or "Application").

BY DOWNLOADING, INSTALLING, OPENING, OR USING THIS APPLICATION, YOU AGREE TO BE BOUND BY THE TERMS AND CONDITIONS OF THIS EULA. IF YOU DO NOT AGREE TO THE TERMS OF THIS AGREEMENT, DO NOT DOWNLOAD, INSTALL, OR USE THE APPLICATION.

---

## 1. GRANT OF LICENSE

1.1 **License Grant:** Subject to your continuous compliance with the terms of this Agreement, Licensor grants you a limited, non-exclusive, non-transferable, non-sublicensable, revocable license to download, install, and execute the Application solely for:
* Personal educational study and academic learning.
* Classroom instruction, university lectures, and secondary school STEM laboratory practicals.
* Academic research, experimental data logging, and scientific report generation.

1.2 **Scope of License:** This license permits installation of the Application on Android devices owned or controlled by the Licensee or provided by an educational institution to students/faculty.

---

## 2. HARDWARE & BLUETOOTH SENSOR DISCLAIMERS

2.1 **External Hardware Integration:** The Application connects wirelessly via Bluetooth Low Energy (BLE) to external microcontroller hardware (including, but not limited to, Arduino Nano RP2040 Connect, MEMS 6-axis IMU sensors, INA219 current/voltage sensors, breadboards, and LiPo batteries).

2.2 **Physical Safety & Experimentation Hazards:** Mechanical and electrical physics experiments (such as Free Fall drops, Inclined Ramp cart motion, Spring-Mass harmonic oscillations, and Electrical Circuit wiring) involve physical movement and electrical power. Licensee agrees that:
* **Hardware Wiring & Short Circuits:** Licensor is not responsible for improper circuit wiring, short circuits, component burnout, or battery thermal runaway caused by user error or external hardware defects.
* **Impact & Collision Damage:** Licensor is not responsible for physical damage to smartphones, sensors, or surrounding laboratory property resulting from dropping sensors during Free Fall experiments or collisions during Ramp runs.
* **Safety Protocols:** Licensees must follow standard laboratory safety guidelines, wear protective eye gear where appropriate, and ensure safe battery handling at all times.

---

## 3. SCIENTIFIC ACCURACY & DATA DISCLAIMER

3.1 **Educational Tool Purpose:** The Application performs real-time digital signal filtering (EMA, Butterworth, Median), numerical calculus integration ($\iint a \, dt^2$), Ordinary Least Squares (OLS) linear regression, and Symplectic Leapfrog energy calculations. 
* The Application is provided **"AS IS" FOR EDUCATIONAL AND ACADEMIC EXPLORATION ONLY**.
* The Application is **NOT certified for industrial safety, medical diagnostics, aerospace navigation, or commercial structural engineering applications**.

3.2 **Sensors & Numerical Drift:** Sensor telemetry contains inherent MEMS hardware noise, thermal variation, and double-integration drift. While the Application includes advanced DSP filters and energy-preserving integration algorithms, calculations depend on sensor quality, resting orientation, and proper user setup.

---

## 4. RESTRICTIONS ON USE

Licensee shall **NOT**:
1. Decompile, reverse engineer, disassemble, or attempt to derive the source code or underlying trade secrets of the Application, except to the extent permitted by applicable law.
2. Modify, adapt, translate, or create derivative works based upon the Application or any portion thereof.
3. Rent, lease, sell, sublicense, distribute, assign, or otherwise transfer rights in the Application to third parties for commercial gain without prior written consent from Licensor.
4. Remove, alter, or obscure any copyright notices, trademarks, or proprietary markings on the Application.
5. Use the Application or its BLE telemetry streams for illegal physical tracking, surveillance, or unauthorized data interception.

---

## 5. PRIVACY & LOCAL DATA PROTECTION (POPIA COMPLIANCE)

5.1 **Protection of Personal Information Act (POPIA):** Licensor complies with the **Protection of Personal Information Act 4 of 2013 (POPIA)** of the Republic of South Africa.

5.2 **Zero Telemetry Collection:** The Application does **NOT** collect, transmit, process, or harvest personal information, user location, or experiment logs to remote cloud servers or third parties.

5.3 **On-Device Storage:** All experiment summaries, IMU data streams, observations, and custom experiment formulas are stored strictly locally on the User's device within an encrypted Room SQL Database.

5.4 **Bluetooth & Location Permission Usage:**
* On Android 12+ (API 31+), `BLUETOOTH_SCAN` is declared with `neverForLocation` to ensure BLE scans are used exclusively for finding science sensors and never for tracking user position.
* On Android 11 and below, Location permissions (`ACCESS_FINE_LOCATION`) are requested solely because the Android OS requires them for BLE hardware scanning.

---

## 6. INTELLECTUAL PROPERTY RIGHTS

6.1 **Ownership:** The Application, including its source code, physics calculation engines (`com.atom.schoolscientificjournal.physics`), UI layouts, graphic assets, and documentation, is the exclusive intellectual property of Licensor and is protected by South African and international copyright laws and treaty provisions.

6.2 **User-Generated Content:** Licensees retain full ownership of their own written observations, lab notes, and exported PDF reports generated using the Application.

---

## 7. DISCLAIMER OF WARRANTIES

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE SOUTH AFRICAN LAW, THE APPLICATION IS PROVIDED "AS IS" AND "AS AVAILABLE", WITH ALL FAULTS AND WITHOUT WARRANTY OF ANY KIND. LICENSOR EXPRESSLY DISCLAIMS ALL WARRANTIES, WHETHER EXPRESS, IMPLIED, OR STATUTORY, INCLUDING BUT NOT LIMITED TO IMPLIED WARRANTIES OF MERCHANTABILITY, SATISFACTORY QUALITY, FITNESS FOR A PARTICULAR PURPOSE, AND ACCURACY.

---

## 8. LIMITATION OF LIABILITY

TO THE EXTENT NOT PROHIBITED BY SOUTH AFRICAN LAW, IN NO EVENT SHALL LICENSOR BE LIABLE FOR PERSONAL INJURY, PROPERTY DAMAGE, OR ANY INCIDENTAL, SPECIAL, INDIRECT, OR CONSEQUENTIAL DAMAGES WHATSOEVER, INCLUDING, WITHOUT LIMITATION, DAMAGES FOR LOSS OF DATA, HARDWARE DAMAGE, EXPERIMENT FAILURE, OR BUSINESS INTERRUPTION, ARISING OUT OF OR RELATED TO YOUR USE OF OR INABILITY TO USE THE APPLICATION.

---

## 9. TERMINATION

9.1 **Effect of Breach:** This EULA is effective until terminated. Your rights under this license will terminate automatically without notice from Licensor if you fail to comply with any term(s) of this Agreement.

9.2 **Destruction of Copies:** Upon termination, you shall cease all use of the Application and delete all copies, full or partial, of the Application from your devices.

---

## 10. GOVERNING LAW & JURISDICTION

10.1 **Governing Law:** This EULA and any dispute, controversy, or claim arising out of or in connection with it, its subject matter, or its formation shall be governed by, and construed in accordance with, the laws of the **Republic of South Africa**, without giving effect to any principles of conflict of laws.

10.2 **Jurisdiction:** Licensee irrevocably agrees that the courts of the **Republic of South Africa** (including the High Court of South Africa) shall have exclusive jurisdiction to settle any dispute, controversy, or claim arising out of or in connection with this Agreement, its subject matter, or its formation.

---

## 11. CONTACT INFORMATION

For questions regarding this EULA, support, or educational licensing inquiries, please contact:

* **Official Support Email:** pastrysweetdelights34@gmail.com  
* **License File:** `EULA.md`
