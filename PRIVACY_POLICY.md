# Privacy Policy for EndScroll: Auto Next

**Effective Date:** December 18, 2026

**EndScroll: Auto Next** ("the App") is an offline-first hands-free scrolling utility for Android. Your privacy is central to how the App is built.

## 1. Data Collection and Sharing
* **No Personal Data Collected:** The App does not collect, store, transmit, or share any personal information, usage analytics, device identifiers, or viewing history.
* **100% On-Device Processing:** All preferences (such as scroll mode, timer duration, swipe speed, and popup opacity) are stored locally on your device using Android `SharedPreferences`.

## 2. AccessibilityService API Usage
The App uses the Android `AccessibilityService` API strictly for user-initiated hands-free viewing:
1. **Hands-Free Swipe Gestures:** Performing upward swipe gestures on your screen when you enable the floating controller.
2. **Playback Completion Detection:** Observing on-screen video progress bars (`SeekBar` / `ProgressBar`) or time-pair indicators in real time solely to detect when the current short video finishes playing.
3. **Optional Auto-Start Trigger:** When enabled by the user, detecting when the target app opens to display the floating controller.

* The App **never** reads, logs, stores, or transmits screen text, usernames, captions, messages, or passwords.
* `isAccessibilityTool` is set to `false` in accordance with Google Play policy, and the App displays a Prominent Disclosure dialog before requesting this permission.
* You can pause, stop, or revoke Accessibility permission at any time in Android Settings.

## 3. Floating Overlay (`SYSTEM_ALERT_WINDOW`)
Used solely to display the draggable icon-only floating controller (`Start`, `Stop`, `Lock`, `Hide to Side`, `Close`) on top of other apps so you remain in full control.

## 4. Third-Party Services
The App contains **no** ads, **no** third-party analytics SDKs, and **no** remote servers.

## 5. Contact
For questions or support, please open an issue on this repository or contact the developer via the Google Play Store listing email.
