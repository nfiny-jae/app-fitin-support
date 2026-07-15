# FitIn Support

**App:** FitIn (`com.nfiny.fitin`)  
**Developer:** nfiny-jae  
**Last updated:** 15 July 2026

FitIn is a fitness accountability app for logging workouts, tracking nutrition, and staying motivated with workout groups. This page is the official support resource for FitIn on the App Store and Google Play.

## Contact us

For help, bug reports, account issues, privacy requests, or abuse reports:

**Email:** [dev@nfiny.com](mailto:dev@nfiny.com)

Please include:

- The email address linked to your FitIn account (Google or Apple sign-in)
- Your platform (iOS or Android) and app version if you know it
- A short description of the issue and steps to reproduce it, if applicable

We aim to respond within **3 business days**. Account deletion requests are processed within **30 days** — see [Account & Data Deletion](https://github.com/nfiny-jae/app-fitin-privacy/blob/main/account-deletion.md).

---

## Getting started

1. Download FitIn from the App Store or Google Play.
2. Sign in with **Sign in with Apple** (iOS) or **Google**.
3. Complete onboarding (avatar, units, optional profile details).
4. Start logging workouts from the **+** button, or join a workout group from **Profile → Groups**.

FitIn is **free** — no subscription or in-app purchases.

---

## Frequently asked questions

### How do I sign in?

FitIn uses **Sign in with Apple** (iOS) or **Google Sign-In**. There is no separate FitIn password. Use the same provider each time you sign in.

**Note:** Signing in with Google and Apple using the same email address creates **two separate accounts**. We do not auto-merge accounts in the current version.

### How do I delete my account?

**In the app (recommended):** Profile → Support & legal → **Delete account** → confirm.

**By email:** Send a deletion request to [dev@nfiny.com](mailto:dev@nfiny.com) from the email linked to your account.

Full details: [Account & Data Deletion](https://github.com/nfiny-jae/app-fitin-privacy/blob/main/account-deletion.md)

### How do I temporarily deactivate my account?

Profile → Support & legal → **Deactivate account**. Your data is retained and you can reactivate by signing in again. To remove your data permanently, use **Delete account** instead.

### How do workout groups work?

Create a group from **Profile → Groups**, then share the invite code. Anyone with the code can join — no friend requests. Group members can see your display name, avatar, shared workout activity, leaderboard entries, and presence status (e.g. at the gym). Your email is **not** visible to other members.

### How do I block or report someone?

Tap a group member → **Block** or **Report**. Blocking is one-directional and silent — you stop seeing them; they are not notified. Reports are reviewed by the developer.

### Why aren't my push notifications working?

1. Check **Profile → Settings → Push notifications** and ensure the categories you want are enabled.
2. Open your device **Settings → FitIn → Notifications** and allow notifications.
3. Use **Send test notification** in the app's notification settings to verify delivery.
4. On **iOS Simulator**, remote push notifications are not supported — use a physical device.

### Why didn't my offline workout sync?

Workout logging works offline. Pending changes sync automatically when connectivity returns. Look for the **"offline — N changes will sync"** indicator. If sync fails repeatedly, force-quit and reopen the app on a stable connection. If the problem persists, email [dev@nfiny.com](mailto:dev@nfiny.com).

### Why does FitIn ask for location, camera, microphone, or Face ID?

| Permission | Why FitIn uses it |
|------------|-------------------|
| **Location (when in use)** | Optional home gym pin during onboarding |
| **Camera / Photos** | Profile avatar and meal or nutrition-label photos |
| **Microphone / Speech** | Voice meal logging |
| **Face ID / Touch ID** | Optional app lock on launch |

You can deny any permission; related features will be unavailable but the rest of the app still works.

### Are nutrition and strength numbers medical advice?

**No.** FitIn provides general fitness tracking and estimates only. AI and photo-based meal logging are approximations — not lab measurements. Consult a qualified professional for medical or dietary advice. See our [Terms of Service](https://github.com/nfiny-jae/app-fitin-tos) for the full health disclaimer.

### Is FitIn available on iPad or tablet?

FitIn is designed for **phones only** (iPhone and Android phones). It is not optimized for tablets.

---

## Troubleshooting

| Issue | What to try |
|-------|-------------|
| **Sign-in fails** | Confirm you have network access. Try the other sign-in provider. On Android release builds, ensure Google Play Services is up to date. |
| **App lock / Face ID loop** | Use your device passcode when prompted. If Face ID is not enrolled, the app skips biometric lock automatically. |
| **Google Sign-In `DEVELOPER_ERROR` (Android)** | Usually a device or Play Services configuration issue. Try a physical device, disable VPN, and ensure you installed FitIn from the official store listing. |
| **Meal photo or AI entry fails** | Check camera/photo permissions. Try manual entry instead. Ensure you have completed nutrition setup (Profile or Nutrition tab). |
| **Can't join a group** | Verify the invite code is current — admins can regenerate codes, which invalidates old ones. |
| **Missing PR or XP after logging** | Offline logs award XP when sync completes. Pull to refresh on Home or Progress. Edits and deletes recalculate PRs server-side. |

If none of the above helps, email [dev@nfiny.com](mailto:dev@nfiny.com) with screenshots if possible.

---

## Legal & privacy

| Document | Link |
|----------|------|
| **Privacy Policy** | [github.com/nfiny-jae/app-fitin-privacy](https://github.com/nfiny-jae/app-fitin-privacy) |
| **Terms of Service** | [github.com/nfiny-jae/app-fitin-tos](https://github.com/nfiny-jae/app-fitin-tos) |
| **Account & Data Deletion** | [Account deletion guide](https://github.com/nfiny-jae/app-fitin-privacy/blob/main/account-deletion.md) |

---

## About the developer

FitIn is developed and operated by **nfiny-jae** from Australia. The app is provided free of charge with no advertising and no third-party analytics trackers.

For all support enquiries: **[dev@nfiny.com](mailto:dev@nfiny.com)**
