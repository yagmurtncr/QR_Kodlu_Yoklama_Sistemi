# 🎓 Smart QR: class attendance in seconds, with a QR code that cannot be shared

[![Kotlin](https://img.shields.io/badge/Language-Kotlin-orange.svg)](https://kotlinlang.org)
[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com)
[![Firebase](https://img.shields.io/badge/Backend-Firebase-yellow.svg)](https://firebase.google.com)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A **cloud-based, real-time and high-security** mobile education-management platform that removes
the wasted time and fraud (signing in for a friend) of traditional attendance methods.

**English** · [Türkçe](README.tr.md)

## What is this?

Calling names or passing a sheet around eats into lesson time, and it is easy to sign in for an absent friend. With Smart QR the teacher shows a QR code, students scan it with their phones, and attendance is done. The code changes every 20 seconds and only works within 100 m of the teacher, so a photo sent to a friend at home does not count.

- **For teachers:** start a lesson in one tap, project the QR on the board, get a PDF or Excel list at the end.
- **For students:** scan and go; see your own attendance stats at any time.
- **For admins:** set up courses and assign teachers from the same app.

![Attendance in seconds, without signing in for a friend](docs/images/how_it_works_en.svg)

---

## 🚀 Key Features

### 🛡️ Security & Innovation
*   **Dynamic tokenization:** the QR code is not static — it rotates every 20 seconds using a `UUID`, so photographing and sharing it is useless.
*   **GPS geofencing:** a student can only mark attendance while within the same location as the teacher (100 m radius).
*   **Email verification:** users who have not confirmed their email cannot sign in.
*   **Web QR (projector support):** the teacher can project the QR code onto the classroom screen with one click.

### 📊 Reporting & Analytics
*   **Smart dashboard:** track attendance rates live with pie and bar charts via `MPAndroidChart`.
*   **Official PDF report:** generate a professional attendance list with one click using the `iText7` engine.
*   **Excel (XLSX) export:** download data in a format compatible with university automation systems via `Apache POI`.

### 🏛️ Organizational Hierarchy
*   **Admin:** define institutions and manage course–teacher assignments.
*   **Teacher:** start a class, manage the dynamic QR, and pull reports.
*   **Student:** attend assigned courses and track personal statistics.

---

## 🛠️ Tech Stack

*   **Language:** Kotlin
*   **Architecture:** MVVM, View Binding
*   **Backend:** Firebase (Auth, Firestore, Cloud Messaging)
*   **Vision:** Google ML Kit (Barcode Scanning) & CameraX
*   **Analytics:** MPAndroidChart
*   **Reporting:** iText7 (PDF) & Apache POI (Excel)
*   **UI/UX:** Lottie animations & modern Material 3 (SaaS style)

---

## 📦 Setup

1.  Clone the project:
    ```bash
    git clone https://github.com/yagmurtncr/QR_Kodlu_Yoklama_Sistemi.git
    ```
2.  Download `google-services.json` from the Firebase Console and copy it into the `app/` folder.
3.  Open the project in Android Studio and run **Sync Gradle**.
4.  Permissions: the app requests **Camera** and **Location** permissions on first launch.

---

## 📐 System Flow

1.  **Login:** the user's role (Admin / Teacher / Student) is detected automatically.
2.  **Teacher:** select a course → save location → start a 20-second QR cycle.
3.  **Student:** scan the QR → validate the token → verify location (GPS).
4.  **Result:** data is written to Firestore and the charts update in real time.

<details>
<summary>Detailed flow</summary>

```mermaid
flowchart TD
    Auth["🔐 Login (Firebase Auth)"] --> Role{"User role?"}

    Role -->|Admin| Adm["Define courses<br/>assign teachers"]
    Role -->|Teacher| T1["Select course"]
    Role -->|Student| S1["Scan QR (ML Kit + CameraX)"]

    T1 --> T2["Save location (GPS)"]
    T2 --> T3["Start 20s dynamic QR (UUID)"]

    S1 --> S2{"Token valid<br/>& in geofence?"}
    T3 -.->|token| S2
    S2 -->|yes| Mark["Mark attendance"]
    S2 -->|no| Reject["Reject"]

    Adm --> FS[("Firestore")]
    Mark --> FS
    FS --> Dash["📊 Live dashboards<br/>(MPAndroidChart) · PDF/Excel reports"]
```

</details>

---

## 🌐 Web QR Page

The **Show on computer (Web QR)** button in the teacher panel opens a Firebase Hosting page. The
page listens to the `Lessons/{lessonId}` document and refreshes the QR code live whenever
`activeToken` changes.

### Deploy

1. Install the Firebase CLI.
2. Sign in at the project root and initialize hosting:

```bash
firebase login
firebase init hosting
firebase deploy --only hosting
```

3. After deploy, the URL looks like:

```text
https://qr-kodlu-yoklama-takip-sistemi.web.app/?lessonId=<LESSON_ID>
```

Replace `<LESSON_ID>` with the course ID shown on the teacher screen. When the teacher opens this
page on a computer, the QR appears automatically and refreshes every 20 seconds.

---

## 📧 Contact & Developer
**Nur Yağmur Tuncer** — [GitHub](https://github.com/yagmurtncr)

---
*This project was built to combine security and speed in modern education technology.*
