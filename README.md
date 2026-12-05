# Privacy Policy for Whiteboard: Draw, Write, Notes

**Last Updated:** December 5, 2026  
**Package:** `com.whiteboard.draw.write.notes`  
**Developer:** Orbiton Studio  
**Contact:** [orbiton_stdio_help@yahoo.com](mailto:orbiton_stdio_help@yahoo.com)  
**Hosted Policy Page:** [https://developer-for-git.github.io/whiteboard-privacy-policy/](https://developer-for-git.github.io/whiteboard-privacy-policy/)

---

## Key Summary
Whiteboard is a local-first teaching and drawing app with **no accounts, no advertisements, and no Google Advertising ID collection**. Your personal boards stay on your device. If you choose to start or join a **Live Class**, strokes and live voice are relayed temporarily for that session, and the App uses anonymous **Firebase Analytics** (tool usage & battery efficiency) and **Firebase Crashlytics** to fix crashes and improve performance.

---

## 1. Overview & Commitment
This Privacy Policy explains how **Orbiton Studio** ("we", "us", or "our") handles information in the **Whiteboard: Draw, Write, Notes** Android application (the "App"). We do not require accounts, we do not sell user data, and we do not show third-party ads.

---

## 2. Local-First Whiteboards & No Accounts
* **No Account Required:** Teachers and students do not need to register, sign in, or provide an email address or phone number.
* **Offline Board Storage:** Unless you actively start a Live Class, your boards, strokes, notebooks, imported PDFs, and screen recordings stay strictly on your device.

---

## 3. Live Class (Real-Time Sync, Voice & Free Quota)
Live Class is optional and runs only when you tap **Start a class** or **Join a class**:
* **Session Relay (Cloudflare):** Board strokes, shapes, pages, laser pointer coordinates, pause/guest-board states, and user-chosen display names are synchronized during the active session via **Cloudflare Workers & Durable Objects**. Live Class does not support persistent text chat or video streaming.
* **Live Voice (WebRTC):** Teacher and unmuted student voice audio streams via WebRTC (using `stun.cloudflare.com:3478` for ICE connectivity) and is not recorded or saved on our servers.
* **Ephemeral Server State:** Live Class room data lives temporarily for the active session (including up to a 5-minute teacher background grace window) and is deleted when the class ends or expires. Students retain a local offline copy of joined boards until deleted from Class history.
* **Daily Free Limit (Hashed Device ID):** To enforce the 2-hour/day free teacher limit without accounts, teacher devices generate a **one-way SHA-256 hash** of the Android ID (`ANDROID_ID`) to store daily millisecond quota usage per UTC day. Quota rows prune automatically after 7 days.

---

## 4. Analytics, Battery Diagnostics & Crash Reporting (No Ads / No Ad ID)
* **Google Firebase Analytics:** Collects anonymous app-interaction events—such as tool selections (Pen, Pencil, Ruler, Protractor, etc.), Portrait vs. Landscape layout usage, Live Class funnel actions, and per-tool active session duration and battery drain statistics read from Android `BatteryManager`.
* **Firebase Crashlytics:** Collects crash stack traces, device/OS diagnostics, and non-fatal Live Class connection errors (plus anonymous context keys like active tool type and Live Class role) to resolve crashes.
* **Advertising ID Disabled:** There are **no ads** in the App, and Google Advertising ID collection and ad personalization signals are disabled in the app manifest.
* **No Drawings or Audio Sent to Analytics:** Your drawings, notes, audio, and display names are never sent to Firebase Analytics or Crashlytics.

---

## 5. On-Device AI & Optional Online Lookups
* **On-Device ML Kit:** Google ML Kit (Digital Ink Recognition and OCR) runs on-device after optional language model downloads (Google Play / ML Kit may collect technical diagnostics under Google's terms).
* **Web Image Search & Smart Art Icons:** Lookups to **Wikimedia Commons** or **Iconify** open-source SVG CDN happen only when initiated by you and send only the search keyword—never your drawings or identity.

---

## 6. Device Permissions & Usage
* **Camera:** Used only for capturing photos onto your board, optional Face Cam during local recording, or scanning a teacher's Live Class QR code (processed locally).
* **Microphone:** Used only for voice narration in Screen Recording or live voice in Live Class.
* **Storage / Photos & Media:** Used to import images/PDFs and save exported PNG, PDF, or MP4 files locally.
* **Internet, Network State & Notifications:** Used for Live Class sync, optional lookups, Firebase Analytics/Crashlytics, and local recording controls.

---

## 7. Children's Privacy & Educational Use
Designed for teachers, students, and classrooms without accounts, ads, Advertising IDs, or open chat. We do not collect names, emails, phone numbers, or physical locations.

---

## 8. Data Retention & Deletion
* **Local Data:** Delete boards, recordings, or Class history anytime in-app, or uninstall / clear storage in Android Settings.
* **Live Class & Quota Data:** Room state deletes after class end/expiry; hashed daily teacher quota rows prune automatically after 7 days.
* **Analytics & Crash Data:** Retained under standard Firebase Analytics / Crashlytics retention schedules without user accounts or PII.

---

## 9. Contact Us
* **Email:** [orbiton_stdio_help@yahoo.com](mailto:orbiton_stdio_help@yahoo.com)
* **Developer:** Orbiton Studio
