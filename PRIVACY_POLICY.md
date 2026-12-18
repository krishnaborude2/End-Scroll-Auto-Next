# Privacy Policy for EndScroll: Auto Next

**Effective Date:** December 18, 2026  
**Developer:** Krishna Borude  
**App Name:** EndScroll: Auto Next  
**Package ID:** `io.github.krishnaborude2.end_scroll`

---

## 1. Overview
**EndScroll: Auto Next** ("the App") is an offline-first, hands-free short-video auto-scrolling utility for Android. We respect your privacy and built the App so that **zero personal data** ever leaves your device.

- **100% Offline:** No internet permission or remote backend servers are used.
- **Zero Data Collection:** No analytics, no crash-reporting SDKs, no advertising IDs, and no tracking.
- **Full User Control:** You can start, pause, lock, hide, stop, or revoke permissions at any time.

---

## 2. Information We Do Not Collect
The App does **not** collect, store, log, transmit, or share:
- Personal identifiers (name, email, phone number, or account credentials)
- Screen text, captions, comments, usernames, messages, or passwords
- Video viewing history, watch logs, or behavioral profiles
- Device identifiers, IP addresses, or location data

---

## 3. Local Device Storage
All app preferences—such as scroll detection mode (`Hybrid`, `Full Watch Only`, `Fixed Timer`), fallback/interval seconds, swipe speed, loop count, post-watch delay, popup background opacity, sleep timer, and the optional **Auto-Start on Instagram** toggle—are stored **exclusively on your device** via Android `SharedPreferences`. Uninstalling the App or clearing its app data removes all stored preferences.

---

## 4. Android Permissions & How They Are Used

### A. AccessibilityService API (`BIND_ACCESSIBILITY_SERVICE`)
In accordance with Google Play's Accessibility API policy, `android:isAccessibilityTool` is set to `false`, and the App presents an in-app **Prominent Disclosure** before requesting this permission. The API is used strictly for:
1. **Hands-Free Swipe Gestures:** Dispatching vertical upward swipe gestures when the user enables the floating controller.
2. **Playback Completion Detection:** Observing on-screen `SeekBar` / `ProgressBar` progress values or time-pair indicators (e.g., `0:14 / 0:15`) strictly in volatile memory to detect when a video finishes playing.
3. **Optional Auto-Start Trigger:** When **Auto-Start on Instagram** is enabled by the user, checking the foreground app package name (`com.instagram.android`) solely to show or hide the floating controller automatically.

The App **never** reads, logs, stores, or transmits screen text, media content, or personal data.

### B. Floating Overlay (`SYSTEM_ALERT_WINDOW`)
Used solely to render the compact, icon-only floating controller (`Start`, `Stop`, `Lock`, `Hide to Side`, `Close`) on top of other apps so you remain in direct control.

---

## 5. Third-Party Services
The App contains **no** advertisements, **no** third-party analytics SDKs, and **no** remote servers. When you use third-party video apps alongside EndScroll, those apps are governed by their own respective privacy policies and terms of service.

---

## 6. Children's Privacy
Because the App operates completely offline and collects no personal data from any user, it does not knowingly collect personal information from children under 13 (or the applicable age in your jurisdiction).

---

## 7. Changes to This Privacy Policy
If we update this Privacy Policy in a future release, the updated version and effective date will be published at this page and inside the App's repository.

---

## 8. Contact the Developer
If you have any questions about this Privacy Policy or the App's permissions, please contact the developer via:
- **GitHub Issues:** https://github.com/krishnaborude2/End-Scroll-Auto-Next/issues
- **Google Play Store:** Developer contact email listed on the EndScroll: Auto Next store page.
