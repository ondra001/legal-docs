# Privacy Policy

**FlexLex**
**Last Updated: [release date of 1.3.0]**

This Privacy Policy describes how FlexLex ("the App", "we", "us", or "our") handles information when you use our mobile application. By using the App, you agree to the practices described in this Privacy Policy. If you do not agree, please do not use the App.

## 1. Overview

FlexLex is a vocabulary learning application designed with a privacy-first approach. The App operates primarily offline. All learning data you create — your sets, cards, images, progress and statistics — stays on your device unless you choose to export or share it, or turn on Device Sync (in which case it leaves your device only end-to-end encrypted — see Section 5.7). We do not sell your personal data, and we do not use analytics or tracking of any kind for our own purposes.

The current version of the App contains no advertising. Earlier versions did: if you use version 1.2.x or earlier, please also read Section 1.1.

The exceptions to the offline-by-default rule are described in detail in Section 5. The main ones are:

- **Device Sync (optional, off by default).** If you turn it on, your learning data is encrypted on your device with a key only your devices hold, and the encrypted copy is relayed through and stored on a server we operate so your other linked devices can download it. We cannot read it. See Section 5.7.
- **Downloads you start.** Spell-check dictionaries, translation models and the handwriting recognition model are downloaded the first time you use them. These downloads carry none of your learning content. See Sections 5.2, 5.3 and 5.3a.
- **Google services inside the App.** Google ML Kit, which reads text from pictures, recognises languages and translates on your device, may send Google technical and diagnostic data. Google Play handles purchases. See Sections 5.1 and 5.3.

Apart from these, we do not transmit your learning content anywhere unless you share or export it yourself, and we never receive it in readable form.

### 1.1 Older Versions of the App (1.2.x and Earlier)

Some features were removed or switched off in version 1.3.0. They still work in older versions, so this policy still describes them. If you have not updated yet, these sections also apply to you:

- **Advertising** by Google AdMob, which collects your device's advertising identifier (Section 5.6)
- **The daily chest**, which sends a pseudonymous identifier to our server (Section 5.1a)
- **AI Story generation** with your own Google Gemini API key (Section 5.5)
- **The free trial of FlexLex Pro** in the earliest versions, which left a pseudonymous record on our server (Section 5.1)

Updating the App to version 1.3.0 or later ends the data collection described in Sections 5.1a, 5.5 and 5.6 on that device. You can see your version at the bottom of the App's Settings screen.

## 2. Information We Do NOT Collect

- We do **not** collect personal information (name, email, phone number, address, etc.)
- We do **not** require user accounts, registration, or login (Device Sync, if you use it, works without an account, email or password — devices are linked with a short one-time code)
- We do **not** operate our own analytics, tracking, or telemetry
- We do **not** transmit crash reports or diagnostic data to ourselves. The App keeps a small error log on your device, and it is sent only if you choose *Report a problem* in Settings and pick where to send it (Section 6)
- We do **not** access your contacts, call logs, SMS, precise location, microphone, or any sensor data beyond what is explicitly described below
- We do **not** show ads or collect your advertising identifier in version 1.3.0 and later. In older versions, your study sets, cards, images and learning progress were never sent to our advertising partner or used to target ads
- We do **not** sell or rent your data to data brokers

**Important:** versions 1.2.x and earlier display third-party ads unless you own FlexLex Pro, and the Google AdMob SDK in those versions collects your advertising identifier and certain device and usage data for its own purposes. That collection is described in Section 5.6 and is governed by Google's privacy policy, not ours. If you do not want it, update the App to version 1.3.0 or later.

## 3. Data Stored on Your Device

All data created within the App is stored locally on your device in a private application directory. This includes:

- **Study sets and folders** you create (names, languages, settings)
- **Flashcards** (words, translations, learning progress, spaced repetition data)
- **Card images** you add from your photo gallery
- **User preferences** (theme, font size, daily goals, streak data, haptics/sound settings)
- **Daily study statistics** (words studied and learned per day)
- **Spelling dictionaries and language models** downloaded for offline spell-check, translation and handwriting recognition
- **An error log** with recent errors, your app version and your device model, used only for *Report a problem* (Section 6)

This data is not encrypted by the App beyond the default filesystem encryption provided by your device's operating system. If your device is compromised, this data could be accessible. We recommend keeping your device secured with a screen lock.

## 4. Camera and Photo Library Access

The App uses your camera and photo library solely for the following purposes:

- **Camera**: To scan printed or handwritten text (e.g., textbook pages) using on-device optical character recognition (OCR) for importing words into your study sets. The text is read on your device and the photo is never uploaded. A photo taken for OCR is not added to your study sets or your photo library; a temporary copy may stay in the App's private cache until your device or you clear it.
- **Photo Library**: To select images to attach to your flashcards or to scan for text. Images you attach to a card are copied into the App's private storage. The App does not access, scan, index, or upload any other photos in your library.

You may deny these permissions; the App will continue to function without camera or photo features.

The App also uses these device features. None of them sends data to us:

- **NFC** (optional): To hand a study set to another phone by holding the two phones together. The set goes directly from one phone to the other.
- **Notifications** (optional): To show the study reminders you turn on. They are scheduled on your device, not sent from a server.

## 5. Network Usage and Third-Party Services

The App is designed to work offline. Most features that require an internet connection are optional and user-initiated. The following can happen on their own:

- Google Play Billing, part of Google Play on your device, is contacted when the App starts, so that a purchase you already paid for is delivered (Section 5.1).
- Google ML Kit may send Google technical and diagnostic data (Section 5.3).
- If you have turned Device Sync on, your devices sync in the background while you use the App (Section 5.7).
- In versions 1.2.x and earlier, ads load automatically as you use the App (Section 5.6).

### 5.1 Purchases and FlexLex Pro

**Version 1.3.0 and later.** The App does not currently offer FlexLex Pro or gem packs to new buyers. If you bought something in an earlier version, your purchase stays valid. Purchases, renewals and restores are handled by Google Play (or the Apple App Store). When the App starts, it asks Google Play on your device about its products and about purchases that have not been delivered yet. We do not receive your payment details, and your purchases are not stored on our server. Google's handling of this data is governed by [Google's Privacy Policy](https://policies.google.com/privacy).

In rare cases Pro is activated through our own verification service instead of the app store. The service is hosted on Cloudflare Workers (`flexlex-pro.flexlexapp.workers.dev`). The App then sends only the activation details you type in. No device identifier is sent, and the details you type are not stored.

**The free trial in the earliest versions.** Early releases of the App included a 30-day trial of FlexLex Pro, which has since been retired. So that the trial could be used only once per device, the App sent our verification service a one-way hash of a device identifier and a random installation identifier. The service **stored** these together with the start and end date of the trial. Such a record may still exist if you used one of those versions. It is pseudonymous: it is not linked to your name, email address, or any of your learning content, it is not used for advertising, and it is never shared with or sold to any third party. See Section 9 for how to request its deletion.

**Connection data.** When any version of the App contacts this service, your IP address is necessarily processed. It is used only to limit the number of requests and prevent abuse, and is kept for about a minute for that purpose. The communication is encrypted in transit using TLS.

### 5.1a Daily Chest (Versions Before 1.3.0 Only)

Version 1.3.0 and later have no daily chest and never send this request.

In older versions, when you open the daily chest on the Home screen, the App sends a random installation identifier and today's date (as set on your device) to the service described in Section 5.1, which decides the reward and makes sure only one chest is opened per day. The service stores, for that identifier, only the day the last chest was opened, how many days in a row a chest was opened, and when the record was last changed. It contains none of your learning content, and it is deleted automatically if no chest is opened for 60 days.

### 5.2 Spell-Check Dictionaries (User-Initiated)

When you first use spell-check for a given language, the App downloads open-source Hunspell dictionary files from GitHub (`raw.githubusercontent.com`). These files are cached locally for offline use. The request carries none of your learning content; as with any download, GitHub sees your IP address.

### 5.3 Text Recognition, Language Detection and Translation (On-Device)

The App reads text from pictures, detects the language of words and provides optional translation suggestions using on-device machine learning. The technology used depends on your platform:

- **Android**: The App uses Google ML Kit for on-device text recognition, language detection and translation. Your pictures and text are processed on your device. When you download a translation model for a language, the model files (approximately 30 MB each) are downloaded from Google's servers. After download, all translations are performed entirely on your device. No text you translate is sent to Google or any external server. Google ML Kit SDKs may automatically collect device and app information, performance metrics, and diagnostic data for Google's internal analytics and product improvement purposes, even when the processing is performed on-device. This data collection is governed by [Google's Privacy Policy](https://policies.google.com/privacy) and is not controlled by us. For details on what ML Kit collects, see [Google's ML Kit data disclosure documentation](https://developers.google.com/ml-kit/android-data-disclosure).

- **iOS**: The App uses Apple's built-in Translation framework (available on iOS 18.0 and later) for on-device translation. All translations are processed entirely on your device using Apple's system translation models. No text you translate is sent to any external server by the App. The Translation framework is provided and managed by Apple as part of iOS. For details on how Apple handles data, see [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

The set of supported translation languages may differ between platforms, as each relies on its respective provider's available language models. Translation suggestions are provided as a convenience and may not be available for all language pairs on all devices.

### 5.3a Handwriting Recognition Model (User-Initiated)

When you first scan handwritten text on Android, the App downloads an open-source recognition model (about 22 MB) from `models.ente.io`, a server run by Ente, the publisher of the recognition software we use. After the download, handwriting is read entirely on your device and no picture or text is uploaded. The request carries none of your learning content; as with any download, the server sees your IP address.

### 5.4 Text-to-Speech (Device Service)

The App uses your device's built-in text-to-speech (TTS) engine to pronounce words. Depending on your device and OS configuration, the TTS engine may use cloud services provided by your device manufacturer (e.g., Google, Apple). We do not control or have access to any data processed by your device's TTS service.

### 5.5 AI Story Generation (Versions Before 1.3.0 Only)

Version 1.3.0 and later do not offer AI stories and send nothing to the Gemini API.

Older versions include an optional feature that generates short practice stories from the words in your study set using your own Google Gemini API key. This feature is **off by default** and does nothing until you supply your own Google Gemini API key, which you obtain directly from Google.

**If you enable it, your study content leaves your device.** When you generate a story, the App sends the words from the selected study set, together with the instructions for the story, to Google's Gemini API (`generativelanguage.googleapis.com`) using your API key. Google returns the generated story. This means:

- The words and translations in the set you generate from are transmitted to Google.
- The request is made under **your own** Google API key and is therefore subject to your own agreement with Google, including whatever quota, logging, retention and human-review practices apply to that key and account tier. We have no control over and no access to that data. See [Google's Gemini API Terms](https://ai.google.dev/gemini-api/terms) and [Google's Privacy Policy](https://policies.google.com/privacy).
- We do not receive, proxy, store, or see your prompts, your study content, or the generated stories. The App communicates with Google directly.

Your API key is stored on your device using the operating system's secure credential storage (Android Keystore / iOS Keychain). It is never transmitted to us. In versions with AI stories you can remove it at any time in Settings, which disables the feature. If you saved a key and then updated to version 1.3.0 or later, the key is no longer used, but it stays in that secure storage until you choose *Settings → Delete all data* in the App, clear the App's data in your device's system settings or uninstall the App. You can also delete the key in your Google account at any time.

If you never enter an API key, this feature makes no network requests and none of your study content is transmitted anywhere.

### 5.6 Advertising (Versions Before 1.3.0 Only)

**Version 1.3.0 and later contain no ads and no advertising SDK.** They do not collect your advertising identifier. The rest of this section applies only if you use an older version.

In those versions, the App is supported by advertising supplied by **Google AdMob**, a Google service, unless you own FlexLex Pro. Ads appear in three ways:

- A **banner** on browsing screens (such as your library and set details). Banners never appear during a study session.
- **Rewarded video ads** that you choose to watch in exchange for an in-app benefit, such as an extra heart, gems, or a spin of the Lucky Wheel. These only ever play when you tap to start them.
- Occasionally, **one full-screen ad** when you leave a study results screen, if you used the App with Wi-Fi switched off or airplane mode on, so that banners couldn't load. Simply being out of range (Wi-Fi left on, no network) never leads to this ad. To decide this, the App checks on your device whether Wi-Fi is switched on and whether airplane mode is on, and keeps a simple count **on your device only**; it is never sent to us or to Google, and FlexLex Pro turns it off with all other ads.

**Updating to version 1.3.0 or later removes all advertising**, and with it the AdMob data collection described below. In older versions, FlexLex Pro does the same.

**What is collected.** To serve, cap, measure and (where permitted) personalise ads, the Google AdMob SDK collects information from your device. This typically includes:

- Your device's **advertising identifier** (the Android Advertising ID / Apple IDFA) — a resettable, pseudonymous ID used for ad personalisation, frequency capping and fraud prevention
- **Device and connection information** — device model, operating system version, language, country, screen characteristics, coarse network information and IP address (from which approximate, city-level location may be derived)
- **Ad interaction data** — which ads were requested, shown, viewed, or clicked, and diagnostic and performance information

This collection is performed by Google's SDK for Google's own purposes as an independent controller. **We do not receive this data**, we do not combine it with anything else in the App, and none of your study sets, cards, images, learning progress, or statistics are ever sent to Google for advertising. Google's handling of this data is governed by [Google's Privacy Policy](https://policies.google.com/privacy) and the [Google Advertising Privacy & Terms](https://policies.google.com/technologies/partner-sites). For details on how AdMob uses data, see [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites).

**Your choices.**

- **Consent (EEA, UK, Switzerland).** On first launch in a region where it is required, these versions show a Google-certified consent message (Google's User Messaging Platform) before any ad loads, letting you accept or reject personalised advertising. Declining does not restrict your use of the App — you will simply see non-personalised ads. You can withdraw or change a previously given consent at any time by clearing the App's data (*Settings → Apps → FlexLex → Clear Data* on Android), which causes the consent message to be shown again on the next launch.
- **Reset or limit your advertising ID.** On Android: *Settings → Privacy → Ads*, where you can reset the ID or delete it entirely. On iOS: *Settings → Privacy & Security → Tracking*.
- **Remove ads entirely.** Update the App to version 1.3.0 or later.

### 5.7 Device Sync (Optional, End-to-End Encrypted)

Device Sync keeps your learning data the same on several devices you own — for example two phones, a phone and a tablet, or a phone and a computer. It is **off by default** and the App works fully offline without it.

**How it works.** When you turn Sync on, the App creates a random 256-bit sync key on your device and shows you a 12-word **recovery key** once. To link another device, you open Sync on a device that already syncs, which shows a 6-digit code that is valid for 10 minutes and can be used once; you type that code on the new device, and the sync key is passed to it in encrypted form. From then on, each linked device encrypts its changes **on the device** (XChaCha20-Poly1305) before uploading them, and downloads and decrypts the changes made on your other devices.

**What is synced.** Your folders, sets, words and translations, learning and spaced-repetition progress, daily study statistics, upcoming tests, and some settings (such as your daily goal and reminders). Card pictures are not synced yet; they stay on the device where you added them. Gems and purchases (including FlexLex Pro) are **not** synced — Pro remains tied to your app-store account — and device-specific settings such as theme and haptics stay on each device.

**What our server stores and can see.** The encrypted data is relayed through and stored on our sync service, which runs on Cloudflare Workers and Cloudflare D1 (the same provider as Section 5.1). The server stores your learning data **only as unreadable ciphertext**; the key needed to read it never leaves your devices unencrypted, and we have no way to decrypt it. To operate the service, the server does see and store:

- a random sync-group identifier and a random identifier for each linked device;
- the name you give each device (for example "My phone"), so it can be listed on your other devices — you may choose any name;
- a one-way hash of each device's access token and of a value derived from your recovery key, used to check that a request comes from one of your devices;
- the size and time of each encrypted change, and when each device last synced.

In addition, your IP address is necessarily processed when your device connects. It is used only for short-lived rate limiting and abuse protection (for example, to stop anyone guessing 6-digit codes), is not linked to your sync data, and is kept for at most two days for that purpose. All connections use TLS.

**Your recovery key.** If you lose all of your linked devices, the recovery key is the only way to link a new device and get your data back. Keep it safe and private. Because we cannot read your data, **if you lose all of your devices and your recovery key, we cannot recover your synced data for you.**

## 6. Backup and Export

The App allows you to export your study sets and create full backups of your data. Exported files are saved in standard formats (.json, .zip) and shared via your device's native share sheet. Once you share or save a backup file, the security of that file is your responsibility. Backup files are not encrypted by the App.

**Share links, QR codes and NFC.** You can share a set as a link, a QR code or by NFC. The set itself is inside the link or code. If a link is opened in a web browser, the browser loads a page from our website (flexlex.app) and shows the set there; the part of the link that holds the set is read by your browser and is not sent to our server. Anyone who has the link can read the set, and we cannot take a link back. If you entered a name to share under, it is included.

**Report a problem.** This option in Settings opens your device's share sheet with the App's error log: recent errors, your app version and your device model. Nothing is sent until you choose where to send it.

**Automatic local backup after updates.** To protect your data across App updates, the first time you open the App after an update that changes its internal data format, the App automatically writes one backup file to your device's public **Downloads** folder (in a `FlexLex` subfolder). This file never leaves your device — it is written only to local device storage and is not uploaded anywhere. It is visible in your device's file manager so that you can restore or delete it yourself. Because it contains your complete study data, we recommend you treat it like any other backup file and delete it if you do not want it kept.

We strongly recommend storing backups in a secure location and not sharing them publicly, as they contain your complete study data.

## 7. Data Sharing

We do not sell, rent, or trade your data. We do not disclose your learning content to any third party, except what you share or export yourself. In versions before 1.3.0 there is one more exception you control: if you enabled AI Story generation with your own Gemini API key, the study content you generate from is sent to Google (Section 5.5). If you turn on Device Sync (Section 5.7), your learning content is stored on our sync service only in end-to-end encrypted form that neither we nor Cloudflare can read.

Version 1.3.0 and later have no advertising partner. In older versions, your study content is **never** shared with our advertising partner and is never used to target ads.

Outbound connections the App makes, and what each carries:

| Feature | Connects to | Carries your learning content? |
|---|---|---|
| Device Sync, if turned on (Section 5.7) | Our Cloudflare Worker / D1 | **Only end-to-end encrypted** — we cannot read it |
| Purchases (Section 5.1) | Google Play | No |
| Activating Pro through our own service (Section 5.1) | Our Cloudflare Worker | No — only the activation details you type in |
| Spell-check dictionaries (Section 5.2) | GitHub | No |
| Translation models and ML Kit diagnostics, Android (Section 5.3) | Google | No |
| Handwriting recognition model, Android (Section 5.3a) | Ente (`models.ente.io`) | No |
| Manual export or share, *Report a problem* (Section 6) | Wherever you send it | Yes for exports and shared sets — you choose the destination |
| **Versions before 1.3.0 only:** advertising (Section 5.6) | Google AdMob | No — but collects your advertising ID and device/usage data |
| **Versions before 1.3.0 only:** AI Story generation, if enabled (Section 5.5) | Google Gemini API | **Yes** — the words in the selected set and your prompt |
| **Versions before 1.3.0 only:** daily chest (Section 5.1a) | Our Cloudflare Worker | No — only a pseudonymous installation identifier and the date |

The automatic post-update backup described in Section 6 is written only to your device's local Downloads folder and is never uploaded to us or anyone else.

## 8. Children's Privacy

The App is intended for a general audience and is **not directed to children under 13** (or the applicable age of digital consent in your jurisdiction). We do not knowingly collect personal information from children.

Version 1.3.0 and later contain no ads. Parents should be aware that versions 1.2.x and earlier display third-party ads and that the Google AdMob SDK in them collects the advertising identifier and device data described in Section 5.6. Where required, ads are served in non-personalised form for users identified as children or below the age of consent. The AI Story feature of those versions requires an adult to supply a Google API key and, once enabled, sends study content to Google (Section 5.5).

Children should use the App under parental supervision, particularly for features that require internet access. If you believe a child has provided personal information through the App, contact us at the address in Section 16.

## 9. Data Retention and Deletion

All your data is stored locally on your device. You have full control over it at all times.

- **Delete individual items**: You can delete any set, folder, or word within the App.
- **Delete all data**: You can wipe all App data at once via Settings → Data → Delete All Data within the App, or through your device's system settings (Settings > Apps > FlexLex > Clear Data).
- **Uninstalling the App** removes all locally stored data, including study sets, images, preferences, and statistics. Note that the automatic backup written to your public Downloads folder (Section 6) is **not** removed by uninstalling — you can delete it yourself from your device's file manager at any time.

The only data **we** retain off your device is:

- if you used one of the earliest versions with a free trial, the pseudonymous trial record described in Section 5.1. It contains none of your learning content. If you would like it deleted, contact us at the address in Section 16; because the record does not contain your name or email address, we may ask for details that help us find it. Deleting it does not affect any data stored on your device;
- if you opened a daily chest in a version before 1.3.0, the record described in Section 5.1a, which is deleted automatically after 60 days without a chest;
- if you use Device Sync, the encrypted sync data and the operational data listed in Section 5.7. You control it from the App: **turning Sync off** on a device stops that device syncing and keeps its local data; **removing a device** in the Sync screen revokes its access; **deleting your sync data** (also in the Sync screen) permanently erases the whole sync group — all encrypted data and device records — from our server. You can also ask us at the address in Section 16 to delete a sync group; because the data does not identify you, we may ask for details only you would know (such as a device name and the approximate date you set up Sync). If none of a sync group's devices has connected for **12 months**, we may delete that group and its encrypted data. Deleting sync data from our server does not delete the copies already on your devices.

Data collected by **Google** — through ML Kit (Section 5.3), Google Play (Section 5.1) or, in versions before 1.3.0, AdMob (Section 5.6) and the Gemini API if you enabled it (Section 5.5) — is held by Google under its own retention policies and is not ours to delete. To exercise rights over that data, use Google's own controls (for advertising, reset or delete your advertising ID as described in Section 5.6; for the Gemini API, use the Google account that owns the API key).

## 10. Security

While we take reasonable steps to ensure data integrity within the App, we cannot guarantee the absolute security of data stored on your device. Device Sync data is encrypted on your device before upload and can only be decrypted by your linked devices; its security also depends on you keeping your devices and your recovery key safe. Security depends on your device's operating system, encryption settings, and physical security. We are not responsible for unauthorized access to your data resulting from device compromise, malware, or inadequate device security.

## 11. Third-Party Links and Services

The App may interact with third-party services as described in Section 5. We are not responsible for the privacy practices, content, or security of any third-party services, websites, or platforms. We encourage you to review the privacy policies of any third-party services you interact with through the App.

## 12. International Users

The App processes your learning content locally on your device. Our own services — the verification service (Sections 5.1 and 5.1a) and, if you use it, Device Sync (Section 5.7) — run on Cloudflare's global network and may be processed in data centres outside your country; Device Sync content is end-to-end encrypted before it leaves your device. In addition, the third-party services described in Section 5 — in particular Google (ML Kit, Google Play and, in versions before 1.3.0, AdMob) — may process and store data on servers outside your country, including in the United States. Those transfers are carried out by the respective provider under its own privacy policy, transfer mechanisms and applicable law, not by us. See [Google's Privacy Policy](https://policies.google.com/privacy) for details of Google's international transfers.

## 13. Your Rights

Because your learning content never leaves your device unless you send it somewhere (or, with Device Sync, only in end-to-end encrypted form), traditional data subject rights (access, rectification, erasure, portability) under regulations such as GDPR, CCPA and similar laws are exercised directly on your device through the App's built-in functionality (editing, deleting and exporting your data).

For the limited data that does leave your device:

- **The free trial record we may hold** (Section 5.1) — request deletion at the address in Section 16.
- **Device Sync data** (Section 5.7) — remove devices or delete your whole sync group from the Sync screen in the App, or contact us as described in Section 9. Because the content is end-to-end encrypted, we cannot provide a readable copy of it; you can export your data from the App itself at any time.
- **Advertising data held by Google, versions before 1.3.0** (Section 5.6) — update the App to stop ad serving altogether, withdraw or change consent as described in Section 5.6, or reset or delete your advertising identifier in your device settings. Google is the controller for this data; requests concerning it should be directed to Google.
- **Gemini API data, versions before 1.3.0** (Section 5.5) — governed by the Google account that owns the API key you supplied. Remove the key in the App's settings, or update the App, to stop any further transmission.

We do not sell personal information, and we do not share it for cross-context behavioural advertising as those terms are defined under the CCPA/CPRA.

## 14. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Any changes will be reflected by updating the "Last Updated" date at the top of this document. We encourage you to review this Privacy Policy periodically. Your continued use of the App after changes constitutes acceptance of the updated policy.

## 15. Disclaimer

THE APP IS PROVIDED ON AN "AS IS" AND "AS AVAILABLE" BASIS. WE MAKE NO WARRANTIES, EXPRESS OR IMPLIED, REGARDING THE ACCURACY, RELIABILITY, OR COMPLETENESS OF ANY TRANSLATIONS, OCR RESULTS, SPELL-CHECK SUGGESTIONS, OR OTHER CONTENT GENERATED BY THE APP OR THIRD-PARTY SERVICES USED WITHIN THE APP. USE OF THE APP AND ANY RELIANCE ON ITS OUTPUT IS AT YOUR OWN RISK.

## 16. Contact

If you have any questions, concerns, or requests regarding this Privacy Policy, please contact us at:

**Email:** privacy@flexlex.app

---

*This Privacy Policy applies to the FlexLex mobile application distributed via the Google Play Store and/or Apple App Store.*
