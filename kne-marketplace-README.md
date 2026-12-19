# KNE Marketplace (Android)

Android marketplace app for **Kamole Nature Enterprises**, connecting producers and buyers of honey, beeswax, bamboo, seedlings, biofertilizer, agroforestry products and equipment across Ethiopia.

- **Native Android**: Kotlin, Jetpack Compose (Material 3), minSdk 24 (Android 7+), target/compile SDK 36
- **Backend**: Firebase (Authentication, Cloud Firestore, Cloud Storage, App Check). No servers to run.
- **Languages**: English, አማርኛ (Amharic), Afaan Oromoo (per-app language switch)
- **Built for low bandwidth**: Firestore offline cache, photos compressed to ≤ ~700 KB before upload
- **Privacy-first contact model**: phone numbers are exchanged only when a seller accepts an inquiry

> **Status: first complete draft, not yet compiled or run.** The project was written and checked in an environment without the Android SDK or Google's Maven repository, so it has *not* been built on a device. Kotlin syntax and the helper logic were checked, and all 119 string keys exist in all three languages, but you should expect to fix a few compile errors on the first build (see "First build" below). Security rules were also not run in the Firebase emulator: test them before launch.

## Features (v1.0)

| Area | What it does |
|---|---|
| Browse | Guests can browse active listings; search, filter by category and region, save favourites |
| Listing detail | Photo gallery, price/unit, quantity, location, batch code, "KNE verified" badge, share, report |
| Sell | Create/edit listings (up to 5 photos), mark sold / re-list, delete |
| Inquiries | Buyer sends inquiry (quantity + message); seller accepts/declines; on accept both sides get Call / WhatsApp buttons |
| Accounts | Email + password or phone OTP; profile with role, region, town; in-app **account deletion** (Play requirement) |
| Safety | Report listing; admin can hide listings; server-enforced Firestore/Storage rules; Play Integrity App Check |

Not included yet (see Roadmap): push notifications, in-app chat, online payments, ratings, admin dashboard.

## Project layout

```
app/src/main/java/com/kamolenature/marketplace/
  data/        models, Firebase repositories, image compression
  ui/          theme, common components, nav, auth, browse, detail, sell, inquiries, profile
app/src/main/res/  strings (en/am/om), icons, theme, locale config
app/src/{debug,release}/…/AppCheckInstaller.kt   debug vs Play Integrity App Check
firebase/      firestore.rules, firestore.indexes.json, storage.rules
website/       privacy.html + delete-account.html  → copy into the KNE website repo
docs/          PLAY_STORE_LISTING.md, play-assets/ (icon 512, feature graphic)
.github/workflows/android.yml   CI: debug APK on every push, signed AAB on demand
```

## 1. Create the Firebase project

1. <https://console.firebase.google.com> → **Add project** (e.g. `kne-marketplace`). Analytics is not needed.
2. **Add app → Android**. Package name: `com.kamolenature.marketplace`. Add your **debug SHA-1 and SHA-256** (Android Studio → Gradle → `app` → Tasks → android → `signingReport`).
3. Download **`google-services.json`** and place it at `app/google-services.json` (it is git-ignored; CI uses a secret).
4. **Authentication → Sign-in method**: enable **Email/Password** and **Phone**. Check Firebase's current SMS limits and pricing before launch: SMS delivery to Ethiopian numbers can be slow or costly, which is why email sign-in is offered too.
5. **Firestore Database → Create** (production mode). Pick the location nearest your users; it cannot be changed later.
6. **Storage → Get started** (production mode).
7. Deploy rules and indexes with the Firebase CLI:
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase use --add          # choose your project
   firebase deploy --only firestore:rules,firestore:indexes,storage
   ```
   Indexes take a few minutes to build; the Market and Inquiries screens show an error until they finish.
8. **App Check**: register the app with **Play Integrity** (release) and add your debug token (printed in Logcat on first debug run) under *Manage debug tokens*. Turn on **enforcement** for Firestore, Storage and Auth only after you have tested a Play-installed build.
9. Restrict the API key in Google Cloud Console → Credentials to your Android app (package + SHA-1).

## 2. First build

Open the folder in **Android Studio (current stable)**. If it offers to upgrade the Android Gradle Plugin, Kotlin or library versions, accept: versions in `gradle/libs.versions.toml` were chosen from mid-2025 releases and newer ones are likely available. No `gradle-wrapper.jar` is included; Android Studio downloads Gradle 8.14 from `gradle-wrapper.properties`, or run `gradle wrapper --gradle-version 8.14` once.

Run on a phone (USB debugging) or emulator with Google Play services. Phone-number sign-in needs a real device or an emulator image with Play Store.

Likely first-build fixes: library API renames from newer versions, or lint warnings you can ignore. Fix, build, and commit.

**No computer? Use GitHub.** Push this project to GitHub; the **Android CI** workflow builds a debug APK on every push (Actions → run → *Artifacts*). Add the secret `GOOGLE_SERVICES_JSON` (the full file contents) so the APK connects to your Firebase. Without it the workflow builds with a dummy file (compiles, cannot reach Firebase). Download the APK onto a phone to test.

## 3. Release to Google Play

**Google Play facts that apply to you (checked December 2026):**
- New apps must **target Android 16 (API 36)**. The project already does.
- A **new personal developer account** must run a **closed test with at least 12 testers opted in for 14 continuous days** before it can apply for production. Organization accounts are exempt. Plan ~3 weeks. Start recruiting testers early (students, KNE partners, producer groups); testers need a Google account and an Android phone.
- You need a **privacy policy URL** and, because accounts can be created, an **account-deletion URL**. Both pages are in `website/`.

**Steps**
1. Create a Play Console account (one-time registration fee) and a new app, "KNE Marketplace".
2. Create an **upload keystore** (keep it and its passwords safe: losing it is painful):
   ```bash
   keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
   ```
3. Add GitHub repository secrets: `GOOGLE_SERVICES_JSON`, `KEYSTORE_BASE64` (`base64 -w0 upload.jks`), `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
4. GitHub → Actions → **Android CI → Run workflow** → download the signed **`.aab`**.
   (Or in Android Studio: *Build → Generate Signed App Bundle*.)
5. Play Console → **Testing → Closed testing** → create release → upload the AAB. Enrol in **Play App Signing** when asked.
6. Copy the **app-signing certificate SHA-1/SHA-256** (Play Console → Test and release → App integrity) into Firebase project settings, so phone sign-in and Play Integrity work for installed builds.
7. Complete the store listing, content rating and Data safety form using `docs/PLAY_STORE_LISTING.md`. Add at least 2 phone screenshots.
8. After 14 days with 12+ testers → **Apply for production**.

## 4. Publish the privacy and deletion pages

Copy `website/privacy.html` and `website/delete-account.html` into the root of the KNE website repository (`kamole-nature-enterprises`) and commit. They must be live at:

- https://mohammed-kj.github.io/kamole-nature-enterprises/privacy.html
- https://mohammed-kj.github.io/kamole-nature-enterprises/delete-account.html

The policy is a plain-language template that matches what the app does. Have it reviewed against Ethiopian data-protection requirements before launch, and update it whenever you add features that collect data.

## 5. Running the marketplace

**Verify a seller ("KNE verified" badge):** Firebase console → Firestore → collection `verifiedSellers` → add a document whose **ID is the seller's UID** (find it under Authentication → Users). Delete the document to remove the badge. Clients cannot write this collection.

**Moderation:** Reports appear in the `reports` collection (clients can create but not read them). To remove a listing from the market, set its `status` field to `hidden`; sellers cannot un-hide it. Review reports regularly: Play requires user-generated-content apps to act on reports.

**Costs:** Firestore, Storage and phone SMS are usage-based. Set a budget alert in Google Cloud and watch the free-tier limits.

## 6. Data model

```
users/{uid}                 private profile (owner-only)
users/{uid}/favorites/{id}  saved listings
listings/{id}               public when status == "active"
inquiries/{id}              visible only to its buyer and seller
reports/{id}                create-only for users
verifiedSellers/{uid}       admin-written badge
Storage: listings/{uid}/{uuid}.jpg   (image/*, < 1 MB)
```

## 7. Roadmap

1. **Push notifications** (Firebase Cloud Messaging + Cloud Functions) when an inquiry arrives or is answered
2. **Server-side search** (e.g. Algolia/Typesense) once there are more than ~150 active listings: today the app filters the newest 150 on the phone
3. **Mobile-money payments** (e.g. Telebirr) with escrow, via a licensed payment provider
4. **Ratings and reviews**, seller profile pages
5. **Admin web dashboard** for verification and moderation
6. **Link with the KNE web platform**: QR traceability, GIS-based sourcing, producer registration
7. Native-speaker review of the Amharic and Afaan Oromoo strings; add Tigrinya, Somali

## 8. Known limitations

- Strings in Amharic and Afaan Oromoo are machine-assisted drafts and **must be reviewed by native speakers** before release.
- Search is client-side over the newest 150 listings.
- Sellers' and buyers' phone numbers are stored in inquiry documents so both parties can reach each other after acceptance.
- Deleting an account removes inquiries on both sides, including those the other party might still want.
- No in-app chat: after acceptance, parties contact each other by phone or WhatsApp.
