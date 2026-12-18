<div align="center">

# 💸 Xpenzo

**An Android app that reads Indian UPI and bank SMS on the phone and turns them into a spending log.**

[![Download APK](https://img.shields.io/badge/Download-v1.0.0%20APK-FF6F61?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Shashwat-09/xpenzo/releases/latest)
&nbsp;
![Platform](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)

</div>

> **Status, December 2026.** Automatic sorting does not work properly in v1.0.0: most spends land in "Others". The next version replaces it with a simpler engine that sorts into 17 plain categories. It is built, but not yet tested on a phone, so it is not in this repository or in the release yet.

---

## What it does

- 📩 **Reads your bank messages.** Picks out the amount and the merchant from UPI and bank SMS, on the phone.
- ✍️ **Manual entry.** Add cash and anything the SMS reader misses.
- 📈 **Budgets and insights.** See where the month went.
- 👥 **Groups and splits.** Split a bill equally, by exact amount, by percentage or by shares, then settle up with a UPI link.
- 📤 **Export.** Save your transactions as a CSV file.

## Privacy

- The text of your SMS is processed on the phone and is never uploaded.
- While you are signed in, the app backs up your transactions to your account in Firebase: amount, merchant name, UPI ID, date and category. Groups and splits are synced as well.

## Download and install

1. Get the latest **[`Xpenzo.apk`](https://github.com/Shashwat-09/xpenzo/releases/latest)** on a phone with Android 8.0 or newer.
2. Open it. If Android asks, allow **Install unknown apps** for your browser or file manager.
3. Sign in with your phone number (OTP) and grant the SMS permission.

Xpenzo is not on the Play Store. This is a signed release that you install directly.

## Tech stack

| Layer | Tech |
|---|---|
| UI | Jetpack Compose, Material 3, Navigation-Compose |
| Architecture | MVVM, Hilt, Kotlin Coroutines and Flow |
| Local data | Room |
| Background work | WorkManager (reading SMS, sync) |
| Backend | Firebase Auth (phone OTP), Cloud Firestore, Cloud Functions for groups (not deployed yet) |
| Sorting | v1.0.0: a TensorFlow Lite model. Next version: rules plus your own corrections, no model |

## How sorting will work in the next version

```
Bank SMS ──▶ parser ──▶ amount + merchant
                              │
                              ▼
             1. your earlier corrections
             2. clear words in the SMS (ATM, salary, refund, EMI...)
             3. known Indian brands
             4. shop words (medical, kirana, petrol...)
             5. person to person
             6. not sure? it asks you
                              │
                              ▼
                     one of 17 categories
```

## Project structure

```
android_app/        Android app (Kotlin, Compose)
  app/src/main/kotlin/com/xpenzo/
    sms/            SMS receiver, parser, background worker
    ml/             the v1.0.0 sorting model and its code
    firebase/       sign-in and sync
    splits/         split calculator and debt simplification
    ui/             screens
ml/                 Python training and data scripts for the v1.0.0 model
functions/          Cloud Functions for groups (TypeScript)
docs/               product, architecture and schema documents
firestore.rules     Firestore security rules
```

## Build from source

The code here does not build yet: the app's `data` packages (the Room database and repositories) were left out of the repository by mistake. They are part of the next version.

After that you need JDK 17, the Android SDK (compileSdk 34) and your own `google-services.json` in `android_app/app/`:

```bash
cd android_app
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

## License

Proprietary. © 2026. All rights reserved.

<div align="center">
<sub>Built with ❤️ in India.</sub>
</div>
