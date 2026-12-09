---
title: Privacy policy, Tenfory
---

# Privacy policy

**Effective date:** December 2026

Tenfory ("the app") shows your own tax documents on your own devices. The developer does not receive your tax data.

## What the developer collects

- The developer does not collect, sell or share any personal data, tax data, usage data, device identifiers or location.
- The app contains no analytics, advertising, crash-reporting or other third-party code.
- There is no Tenfory server and no account.

## Where your data stays

- **Reading documents.** The PDFs you choose are read on your device with Apple's PDFKit and Vision frameworks. The app reads only files you pick in the system file picker or drop onto it. The app never sends the documents, their text, their file names or their paths anywhere.
- **Saving.** The figures read from your documents, and anything you enter, are saved as files. When iCloud Drive is available, the app automatically saves in its `Tenfory` folder in your own iCloud Drive and merges any earlier local saves from that device, so your taxes appear on your other devices signed in to the same Apple Account. If iCloud Drive is off, they are saved on the device only. In Settings, you can also choose a custom folder to save in instead. iCloud storage is provided by Apple under Apple's privacy policy. The developer has no access to it.
- **Settings.** Display preferences (such as light or dark appearance), the app lock setting and the Ask settings are stored on the device.
- **App lock (optional).** In Settings you can have the app ask for Face ID, Touch ID or your device passcode before it shows your taxes. The check is done by your device. The app is told only whether it succeeded. It never receives or stores your face, fingerprint or passcode. The lock keeps other people who use your unlocked device out of the app. This lock is for the app. Your saved files are protected by your device and your iCloud account, as described above.
- **Sample data** is built into the app, kept in memory and never saved.

## Ask (optional, off by default)

You can use Ask to type a question about your saved returns and read a short answer. Ask needs iOS 27 or macOS 27 and Apple Private Cloud Compute, which is not available on every device. Private Cloud Compute will run Apple's model on Apple's servers.

- **When anything is sent.** Ask is off until you turn it on. Before you turn it on, you can read what Ask will send. The setting is separate on each device and does not sync. Once Ask is on, the app will send data only when you ask a question.
- **What is sent.** Your question, and the figures the app has already worked out from your saved returns: amounts, years, changes between years, and which figures are missing.
- **Names.** Before anything leaves your device, the app will swap the names of people, employers, banks and other institutions for labels such as "Filer 1" or "Employer 1". If you have grouped several names as one source, they all get the same label. The app will do the same for saved names in your question, except that single-word names that are also common English words (such as "will" or "may") need a capital letter to be recognized as names so ordinary questions stay readable. If you use a nickname the app doesn't know, it will be sent as you typed it. When the answer comes back, the app will put your saved names back in place of the labels on your device, so you see the names you know.
- **What is not sent.** The app will not send your documents, their text, file names, file paths, Social Security numbers, account numbers, addresses or notes. Ask also refuses to send any question that contains a Social Security number, EIN, email address, phone number, account number or street address.
- **One question at a time.** Each question is sent on its own. Your earlier questions and answers are not sent again.
- **Where it goes.** The request goes to Apple Private Cloud Compute through Apple's Foundation Models framework. The developer does not receive your question, your figures or the answer. Apple says the data processed in Private Cloud Compute is not stored or made accessible to Apple, and is processed only to fulfill your request.
- **Your control.** You can turn Ask off in Settings at any time, and the app will send nothing for Ask from then on. If you lock the app or switch between sample data and My Taxes, the app will stop a request in progress and clear the answer on screen. On iPhone and iPad, leaving the app also stops a request.
- **Sample data.** When you ask about the sample data, the app will send the made-up household's figures. None of yours are sent.

## Your control

- **Ask:** Turn Ask off in Settings at any time.
- **Delete:** In Settings, under Erase, "Clear imported documents" removes your saved tax years and documents while keeping groups and merged names. "Reset everything" removes your saved tax data, groups, merged names, deletion records, any earlier local pre-merge files on that device, and any custom-folder bookmark. Deleting the app removes what is saved on the device. Data in iCloud Drive or in a custom folder stays until you delete it there.

## Children

The app is not directed at children. The developer collects no data from anyone.

## Changes

If this policy changes, the new version will be posted on this page with a new effective date.

## Contact

Questions about this policy: [open an issue on GitHub](https://github.com/amolkarnik/tenfory-public/issues).
