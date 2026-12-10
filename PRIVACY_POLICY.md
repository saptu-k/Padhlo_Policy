# Privacy Policy — Padhlo

**Effective Date:** December 2026  
**Application:** Padhlo – Smart Study Planner & Focus Timer  
**Package ID:** `com.saptu.padhlo`

## 1. Overview
Padhlo is built as a private, offline-first personal study companion. We respect the privacy of students of all ages and design Padhlo to work completely on-device without requiring an account or cloud login.

## 2. Information Stored Locally on Your Device
When you use Padhlo, the study information you enter is stored strictly in your device's local storage (Android Room SQLite database and Jetpack DataStore):
- Subjects, chapters, study targets, and priorities
- Daily study tasks and due dates
- Focus timer session durations and timestamps
- Spaced revision schedules and completion states
- Post-session reflection notes and understanding ratings
- App preferences (theme, timer defaults, notification preferences, revision intervals)

**Padhlo does not transmit, sell, or share this study data with external servers or third parties.**

## 3. Permissions Used
Padhlo follows strict least-privilege Android permissions:
- **`POST_NOTIFICATIONS` (Optional, Android 13+)**: Used solely to display your active Focus Timer progress, session completion alert, gentle break nudges, and study/revision reminders you enable.
- **`FOREGROUND_SERVICE` & `FOREGROUND_SERVICE_SPECIAL_USE`**: Keeps your user-initiated Focus Timer accurate when the screen is locked or the app is minimized.
- **`RECEIVE_BOOT_COMPLETED`**: Reschedules your local study reminders and recovers any interrupted Focus Timer session after a device restart.
- **`VIBRATE`**: Optional subtle vibration for timer completion notifications.

Padhlo **does not** request Accessibility Services, Usage Access, App-Blocking permissions, Contacts, Camera, Microphone, Location, or Broad Storage permissions. Backups use Android's zero-permission Storage Access Framework.

## 4. Data Export & Deletion
You are always in full control of your study records:
- **Export:** Go to **Settings → Export Local Backup (JSON)** to save a portable copy of your data anywhere you choose.
- **Delete:** Go to **Settings → Delete All Local Data** to permanently erase all study records stored on your device, or uninstall the app.

## 5. Advertising & Child Safety
Version 1 of Padhlo displays **no advertisements** and includes no advertising SDKs. If optional non-intrusive advertising is introduced in a future version, it will strictly comply with Google Play Developer & Families policies, enforce non-personalized child-safe ad treatment, and never appear during active focus sessions or session completion screens.

## 6. Contact
If you have questions regarding this Privacy Policy, please contact the developer via the support email listed on the Google Play Store listing.
