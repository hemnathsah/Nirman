# Nirman

**Every rupee. Every brick.**

> Nirman is a free house-construction ledger for your phone: track expenses, payments, contractors, loans and progress floor by floor, and keep it all in sync across your devices.

![PWA](https://img.shields.io/badge/PWA-installable-1d2420)
![Single file](https://img.shields.io/badge/app-one%20HTML%20file-d3a21a)
![No build step](https://img.shields.io/badge/build%20step-none-4f6f3a)
![Firebase](https://img.shields.io/badge/accounts-Firebase-a8402b)

Nirman (the Hindi and Assamese word for construction) is built for people who build their own home in India and want one clear place for every bill, payment, loan installment, labourer and receipt. It runs in any modern browser, installs on Android as an app, and can be packaged as an APK with [PWABuilder](https://www.pwabuilder.com).

<!--
Add screenshots here after you take them, for example:
![Overview](docs/screenshots/overview.png)
![Payments](docs/screenshots/payments.png)
-->

---

## Contents

1. [What you can do](#what-you-can-do)
2. [How it is built](#how-it-is-built)
3. [Repository files](#repository-files)
4. [Quick start](#quick-start)
5. [Turn it into an Android APK](#turn-it-into-an-android-apk)
6. [Updating the app](#updating-the-app)
7. [Accounts, sync and sharing](#accounts-sync-and-sharing)
8. [Where your data lives](#where-your-data-lives)
9. [Paying with UPI and sharing on WhatsApp](#paying-with-upi-and-sharing-on-whatsapp)
10. [Configuration](#configuration)
11. [Troubleshooting](#troubleshooting)
12. [Limits and honest notes](#limits-and-honest-notes)
13. [Credits and licenses](#credits-and-licenses)

---

## What you can do

### Plan the project
- **Start a new project** for a ground-floor house or G+1 to G+5. Nirman creates a part for each floor with its phases. Site and foundation and Boundary are created once, on the ground floor.
- **Eleven ready-made phases** (site and foundation, plinth and columns, brickwork, roof slab, plumbing, electrical, plastering, flooring and tiles, doors and windows, painting and finishing, boundary), each with a budget and progress.
- **Sub-sections inside every phase**, for example Boundary is split into east, west, north and south walls and the main gate. Add your own at any time. Ticking sub-sections updates the phase progress.
- **Phase attendance**: start a phase, pause it with a reason (rain, material shortage, labour shortage, payment pending and more), resume it and mark it finished. See working days, paused days, person-days and cost per working day, with schedule warnings.

### Record the money
- **Expenses** for material (unit, quantity and rate multiply to the total), labour (labourers, days and wage per day) and other costs (permits, architect, transport and so on). Every list lets you choose **Other (add new)**.
- **Payments**: full, part and advance payments, with mode (UPI, NEFT, IMPS, cash, cheque, bank transfer), transaction number, UPI ID, bank name and a payment screenshot.
- **Pay several bills at once**: tick bills of one vendor and pay them in a single transaction. Nirman splits the amount, oldest bill first.
- **Fully settled**: if someone accepts less than the bill, tick the box and the remaining balance is waived. The bill shows zero due.
- **Revert a mistaken payment**: the bill returns to due, and the payment is kept in a Reverted list so you can restore it.
- **People and dues**: what you owe each vendor, worker or contractor, with a ledger.
- **Contracts**: for lump-sum work, mark the contractor present or absent with the number of labourers each day, record each installment, and see percent paid against percent of work done.
- **Daily wage attendance**: per contractor per day, then turn the unpaid days into a bill in one click.
- **Funds and loans**: record savings and loans, log every repayment (principal and interest, mode, transaction number), and see cash in hand, loan still to repay, interest per month and interest so far.

### Understand the project
- **Overview** with budget, cost so far, paid, still to pay, advances, cash in hand, payments due and plain-language insights (overdue bills, phases over budget, rate rises, cheaper vendors, funding gaps).
- **Reports**: month by month, material against labour, top vendors, top materials, payment modes, unpaid by vendor, phase summary, spend by sub-section. Export **PDF**, **Excel** and **CSV**.
- **Material estimator**: cement, steel, bricks, sand and stone chips from your built-up area, compared with what you have bought. The rules per sq ft are editable.
- **Quotations**: compare vendor rates side by side against your last purchase.
- **Loan tools**: EMI schedule, effect of extra monthly payments, and an estimated yearly tax benefit.
- **Rain planner**: indicative monthly rain risk and an expected finish date for outdoor phases.
- **Progress photos**, **site diary**, **snag list** and a **handover checklist**.
- **Receipts**: every bill photo and payment screenshot, filed against its entry.

### Work faster
- **Voice entry** for expenses (for example "cement 50 bags at 400 rupees per bag").
- **Scan a bill photo** to fill in the amount and date.
- **Rate memory**, **duplicate bill warning** and an overpayment check.
- **Pay with UPI app** (BHIM or any UPI app) and **optional WhatsApp sharing** of payment details with the screenshot.

### Make it yours
- **Light and dark themes**, English, Hindi and Assamese menus, an app lock (PIN and optional fingerprint), and interactive isometric illustrations.
- **Backup and restore**, **Full reset** and an in-app **Check for updates** button.

---

## How it is built

- **One file, no build step**: `index.html` contains the HTML, CSS and JavaScript (vanilla, no framework).
- **Installable PWA**: a web manifest and a service worker give offline use and a home-screen app.
- **Accounts and sync**: [Firebase Authentication](https://firebase.google.com/docs/auth) (email and password) and [Cloud Firestore](https://firebase.google.com/docs/firestore), called through their REST APIs.
- **Files**: receipts, screenshots and photos are stored in the browser (IndexedDB) and can be saved to your own Google Drive through the Drive API.
- **Libraries loaded only when needed**: jsPDF 2.5.1 with jspdf-autotable 3.8.2, SheetJS 0.18.5 and Tesseract.js 5.1.0, all from cdnjs. Fonts are Archivo and Schibsted Grotesk from Google Fonts.
- **Illustrations**: 17 figures from [Hairline](https://github.com/lucasmarkes/hairline) are bundled inside `index.html`, so they work offline.

---

## Repository files

| File | What it is |
| --- | --- |
| `index.html` | The whole app, including the bundled illustrations |
| `manifest.webmanifest` | App name, colors, icons and shortcuts |
| `sw.js` | Service worker for offline use and fresh updates |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |
| `.nojekyll` | Tells GitHub Pages to serve every file as it is |
| `LICENSE-hairline.txt` | License of the bundled illustrations |
| `SETUP-GUIDE.txt` | Step-by-step setup notes in plain text |
| `README.md` | This page |

---

## Quick start

### 1. Put it online with GitHub Pages
1. Create a GitHub repository (for the cleanest address, name it `YOURNAME.github.io`).
2. Upload every file from this folder, including `.nojekyll`.
3. Open **Settings, Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After a minute your app is live at `https://YOURNAME.github.io/`.

The app already works without any account. Entries stay on the device. To get accounts and sync across devices, do the Firebase step next.

### 2. Create the free Firebase backend (once)
1. In the [Firebase console](https://console.firebase.google.com) add a project (Google Analytics off).
2. **Build, Authentication, Sign-in method**: enable **Email/Password**.
3. **Build, Firestore Database**: create a database in production mode, then open the **Rules** tab and publish:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Each person's own project, and any project they were invited to
    match /users/{uid}/sync/{doc} {
      allow read: if request.auth != null && (request.auth.uid == uid ||
        exists(/databases/$(database)/documents/users/$(uid)/members/$(request.auth.token.email)));
      allow write: if request.auth != null && (request.auth.uid == uid ||
        get(/databases/$(database)/documents/users/$(uid)/members/$(request.auth.token.email)).data.role == 'edit');
    }
    // The owner manages who has access
    match /users/{uid}/members/{email} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
    // Invitations: only the invited person can read them, only the owner can create them
    match /invites/{email}/from/{uid} {
      allow read: if request.auth != null && request.auth.token.email == email;
      allow write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

4. **Project settings, Your apps, Web**: register a web app and copy `apiKey` and `projectId`.
5. Open `index.html`, find the line near the top and paste the two values:

```js
const FB={key:'YOUR_API_KEY',projectId:'YOUR_PROJECT_ID'};
```

6. Commit the change. Anyone who opens your site can now create an account.

### 3. Optional: save receipts and screenshots to Google Drive
1. In the [Google Cloud console](https://console.cloud.google.com) enable the **Google Drive API** and set up the **OAuth consent screen** (add yourself and any other users as test users).
2. Create an **OAuth client ID** of type **Web application**. Under *Authorized JavaScript origins* add your site address, for example `https://YOURNAME.github.io` (no path, no trailing slash).
3. Paste the client ID into `index.html`:

```js
const GCID='YOUR_CLIENT_ID';
```

   or paste it inside the app the first time you press **Settings, Google Drive, Connect Google Drive**.

The app only asks for access to files it creates itself (`drive.file`). Files go into a folder named **Nirman receipts**, together with a readable copy of your data.

---

## Turn it into an Android APK

The APK is a thin shell that opens your website, so it always shows the latest version of your files.

1. Open [pwabuilder.com](https://www.pwabuilder.com) and enter your live address.
2. Choose **Package for stores, Android**, fill in the app name and a package ID such as `com.yourname.nirman`, and generate.
3. Download the zip. It contains a signed `.apk` to install on your phone and an `.aab` for Google Play, plus your signing key. **Keep the key safe.**
4. To hide the browser address bar inside the app, upload the `assetlinks.json` file that PWABuilder gives you to `/.well-known/assetlinks.json` on your site. This needs the app to live at the root of a domain, which is why the repository name `YOURNAME.github.io` is recommended.

The app already has a phone layout (bottom bar, action button, bottom-sheet forms, card-style tables) and handles the Android back gesture: it closes a form first, then steps back through screens, and exits only after two quick back swipes on Overview.

---

## Updating the app

For a normal change you never rebuild the APK.

1. Replace `index.html` (and `sw.js` or `manifest.webmanifest` if they changed) in your repository and commit.
2. Wait about a minute for GitHub Pages to publish.
3. In the app open **Settings, App updates, Check for updates**.

Nirman compares its version stamp with the one on your website, downloads the new files, keeps all your entries, and restarts. It also checks quietly after opening, and shows a banner when a new version is ready.

The version stamp is the `nirman-build` line near the top of `index.html`. If you edit the file by hand without changing it, the check says you are up to date. Press **Refresh the files anyway** in that message to force the new file in.

You need a new APK only if you change the app name, icon, theme color, package name or website address.

---

## Accounts, sync and sharing

- **Create account, sign in, reset password and email verification** are built in. Password handling is done by Firebase Authentication.
- **Auto-save and sync**: every change is saved on the device and pushed to your Firestore folder `users/{your id}`. When you sign in on another device, your project loads. If two devices change the same project, the newest save wins, and the replaced copy is kept in the browser as `nirman_prev`.
- **Share access**: invite family, your engineer or a contractor by email as **View only** or **Can edit**. They sign in with the invited email and open your project from **Shared with me**.
- **Continue on this device only** lets someone use the app without an account. Entries made that way are copied into the account when they sign up.
- **Signing out** removes that account's copy from the phone after pushing the latest entries to the cloud, so a shared phone stays private.

---

## Where your data lives

| Data | Stored in |
| --- | --- |
| Entries (bills, payments, phases, loans and so on) | The browser (`localStorage`) and your Firestore folder |
| Receipt photos, screenshots and PDFs | The browser (IndexedDB) and, if connected, your Google Drive folder |
| Account and password | Firebase Authentication |
| PIN and fingerprint lock | The device only |

Receipts are not stored in Firebase. **Reports, Backup or restore** gives you a copy of your entries to keep. **Settings, Full reset** erases everything on the device, in your cloud account and in the Drive folder.

---

## Paying with UPI and sharing on WhatsApp

**UPI.** A web app cannot take money out of a bank account. When the payment mode is UPI, **Pay with UPI app (BHIM)** opens your UPI app with the person's UPI ID, name, amount and a short note filled in. You approve it with your own UPI PIN, then come back and add the transaction number and screenshot. Nirman cannot see whether the payment succeeded, so check the result in your UPI app. If BHIM misbehaves, use **Choose another UPI app** or **Copy UPI ID**. Add each person's UPI ID under **People and dues, Edit**. This works on Android phones.

**WhatsApp.** WhatsApp does not let an app send messages by itself. Tick **Send these details on WhatsApp after saving** (off by default), or press **Share** on any payment. **Open chat** opens the person's chat with the details typed in. **Share picture** shares one picture that combines the details and your payment screenshot, and you choose the contact.

---

## Configuration

All settings are near the top of the script in `index.html`:

```js
const TAGLINE='Every rupee. Every brick.';   // shown in the menu, sign-in screen and manifest
const FB={key:'',projectId:''};              // Firebase web API key and project ID
const GCID='';                               // Google OAuth client ID for Drive (optional)
```

You can also paste the Firebase and Drive values inside the app the first time it asks.

---

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Sign-up says the cloud is not set up | Check that Email/Password is enabled and that `FB` holds your key and project ID |
| Saving fails with a permission error | Publish the Firestore rules above |
| Google Drive sign-in fails | Add your exact site address as an authorized origin and add yourself as a test user |
| BHIM crashes or does not open | Update BHIM, try **Choose another UPI app**, or copy the UPI ID and pay manually |
| The app does not show a new version | Wait a minute after pushing, then use **Check for updates**, or **Refresh the files anyway** |
| The app closes on back swipe | Rebuild nothing: update to the latest `index.html` and press **Check for updates** |
| Text-to-voice or voice entry does nothing | Use Chrome on Android and allow the microphone |

---

## Limits and honest notes

- Receipt files sync through Google Drive only, not through Firebase.
- The app lock protects the app on that device only.
- Tax figures in **Loan tools**, the thumb rules in the **Material estimator** and the monthly averages in the **Rain planner** are estimates for planning. They are not tax, engineering or weather advice.
- The Hindi and Assamese translations are a first draft covering menus, buttons and headings. Please have a native speaker review them.
- Payment due reminders and push notifications are not included, because they need a small server.
- Bill scanning runs on the phone with Tesseract.js, needs internet for its language file the first time, and can misread. Always check the amount and date it fills in.

---

## Credits and licenses

- Interactive isometric illustrations: [Hairline](https://github.com/lucasmarkes/hairline) by Lucas Marques, MIT license (see `LICENSE-hairline.txt`).
- [jsPDF](https://github.com/parallax/jsPDF), [SheetJS](https://sheetjs.com), [Tesseract.js](https://github.com/naptha/tesseract.js), [Firebase](https://firebase.google.com) and [Google Fonts](https://fonts.google.com).
- The license for Nirman's own code is your choice. Add a `LICENSE` file to this repository to state it.
