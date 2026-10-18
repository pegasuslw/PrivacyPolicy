# Privacy Policy

Last updated: 2026-10-18

This Privacy Policy describes how **AutoXForge** ("the App", "we", "us") handles information when you use the mobile application (package name: `com.lmn.autoxforge`).

AutoXForge is a rule automation app that runs on your Android device. You create a flow for one app you choose. The App then watches for the condition you set and performs only the actions you added. This policy explains what stays on your phone and what does not leave it.

---

## 1. Information the App processes on your device

To run flows you create, the App stores on this phone:

- the flow name, target app, match text, actions, timing limits, and remembered values you enter;
- a run history of whether a flow finished and why it stopped. That history does not include the words that were on the screen. It is kept for the last 7 days and at most 200 records.

After you turn on the Android accessibility service, and while an app your flow watches is in front, the App briefly reads the text, descriptions, and control state that the current screen gives Android. This is used only to decide whether your rule matches and to find the control you chose. That screen text is handled in memory. It is not saved, uploaded, or shared.

If a flow uses on-screen recognition (OCR), the App takes a short screenshot, reads it on this phone, and then discards the image. That recognition image is not saved and is not uploaded.

The App reads the list of launchable apps so you can choose a target app, and so a foreground trigger can ignore the current home screen. That list is not used for advertising or profiling.

The App does not collect contacts, your location, an advertising ID, or browsing history. It has no account. On password, verification-code, and payment screens, the flow stops, and those fields are not saved in run history.

---

## 2. Actions that run only because you added them

- **Copy.** The fixed text, matched text, or remembered value you chose is written to the Android clipboard. It can remain until the system or another app replaces it. The clipboard text is not written to run history.
- **Notification.** The title and message you configured are shown by Android. They are not written to run history. The App asks Android to show only a generic summary on the lock screen; what you see after unlock still follows your system settings.
- **Screenshot or photo.** The image is saved on this phone in `Pictures/AutoXForge` until you delete it.
- **Brightness or media volume.** The App changes that system setting to the value you chose. Media volume affects the current media output only. It does not change call, ring, notification, or alarm volume.
- **Open a link.** The App asks Android to open an `http` or `https` address you configured, in an app that can handle that link.
- **Compose email.** The App fills a draft (recipients, and any subject or body you configured, including saved variables) and opens an email app you already have installed. It does not send the email. You review it and send it yourself. The draft is not uploaded to us.

---

## 3. Permissions

The App may request these Android permissions. You can deny a permission; the related action then cannot run, and other flows still can.

- **Accessibility service.** Used only after you turn it on, to read accessible text in the app you selected and to perform the actions you configured.
- **Notifications** (`POST_NOTIFICATIONS`). Used to show a running status you can pause from, and to deliver notification actions you added.
- **Camera** (`CAMERA`). Used only for a photo action you added. Camera hardware is not required to install the App.
- **Modify system settings** (`WRITE_SETTINGS`). Used only for a brightness action you added. This changes device brightness, not only the AutoXForge window.
- **Modify audio settings** (`MODIFY_AUDIO_SETTINGS`). Used only for a media-volume action you added.
- **Foreground service** (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`). Used to keep a flow running while you have asked it to stay active, and to show that status.
- **Ignore battery optimizations.** Used only if you choose to allow the App to keep running in the background on your device.
- **Vibrate.** Used for feedback tied to an action you configured.
- **Storage** (`WRITE_EXTERNAL_STORAGE`, Android 9 and below only). Current flow backups do not use this permission. Photos and screenshots on newer Android versions are saved through the system media store.

The App does not declare the internet permission. It does not upload screen content, flow configuration, or run history to us.

---

## 4. How the information is used

This information is used only to create, edit, run, pause, diagnose, back up, and export the flows you make, and to recognize sensitive screens and stop automation there.

---

## 5. Storage, export, and deletion

Flows, remembered values, run history, and backups stay on this phone. Current backups are kept in the App's private storage. Other apps cannot see them. The App keeps the newest backups.

A file leaves the App only when you export it through the system file picker. An export contains the flow configuration you chose to save. It does not contain run history or screen content. You control that file.

Screenshots and photos saved by those actions stay in `Pictures/AutoXForge` until you delete them. Clipboard text and notifications are handed to Android, and how long they remain is up to the system.

You can clear run history in the App. Clearing it does not delete flows. Deleting a flow deletes that flow. Uninstalling AutoXForge removes the App's private data on this phone.

Older versions of the App saved backups under `Download/autoXForge`. Those files, if they are still on your phone, are yours to keep or delete. New backups are not written there.

If Android backup or your device vendor copies app data, that copy is controlled by your device settings. We do not operate a server that receives it.

---

## 6. Sharing

We do not sell, rent, or share your personal information or screen content with third parties. The App has no advertising and no analytics, and it does not use third-party advertising or analytics tools.

If a later version adds a network connection, an account, cloud sync, analytics, advertising, or a third-party tool, this policy will be updated before that change is turned on.

---

## 7. Your control

You can turn off the AutoXForge accessibility service in Android settings at any time. You can also pause flows in the App. On password, verification-code, payment, and other sensitive screens, AutoXForge does not continue the flow.

---

## 8. Children

This App is not directed at children under 13, and it does not offer a service made for children. We do not knowingly collect personal information from children.

---

## 9. Changes to this policy

If this policy changes in a material way, the "Last updated" date above will change, and the new text will be published at the policy URL.

---

## 10. Contact

- Email: pegasus.lw@gmail.com
- Policy page: https://github.com/pegasuslw/PrivacyPolicy/blob/main/autoXForge/PRIVACY_POLICY.md
- GitHub Issues: https://github.com/pegasuslw/PrivacyPolicy/issues
