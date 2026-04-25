# Trivly — Privacy Policy

**Effective date:** 25 April 2026
**Last updated:** 25 April 2026

This Privacy Policy describes how Trivly ("we", "us", "the app") collects, uses, shares, and protects information about you when you use the Trivly mobile application on Android or iOS.

## 1. Quick summary

- We collect: your email, your chosen username, your gameplay data (scores, streaks, accuracy), purchase information (if you subscribe to Trivly Pro), and an anonymous advertising identifier (if you're a free user seeing ads).
- We use it to: run your account, save your progress, show leaderboards, deliver ads (free users), and process subscription payments (Pro users).
- We share data with: Firebase (Google) for account and database services, AdMob (Google) for ads, RevenueCat for subscription processing, and Google Play Billing for purchases.
- You can delete everything: tap **Profile → Delete account** in the app, or email us. See [Account Deletion](README.md).

## 2. Information we collect

### 2.1 Account information

When you create a Trivly account, we collect:

| Data | Source | Required? |
|---|---|---|
| Email address | You provide it (email/password sign-up) or your Google account (Google Sign-In) | Required for sign-in |
| Display name (your real name as shown on Google) | Your Google account, only if signing in with Google | Optional |
| Profile photo URL | Your Google account, only if signing in with Google | Optional |
| Trivly username | Auto-generated on sign-up (e.g. "MightyNarwhal"); editable in Profile settings | Required — visible on leaderboards |

### 2.2 Gameplay data

While you play, we record:

- Total games played, total points, total correct/incorrect answers
- Best round score, best answer streak
- Accuracy per quiz category
- Daily challenge attempt history and best score per day
- Streak count and last claim date
- Power-up inventory (50/50, +5 sec, skip)
- Friends list (UIDs of users you've added)
- Settings (language preference, theme, daily reminder time)

This data is stored under your account in Cloud Firestore and is necessary for the app to remember your progress between sessions and across devices.

### 2.3 Subscription information (Pro users only)

If you subscribe to Trivly Pro, we collect:

- Subscription status (active / expired / cancelled)
- Subscription start date and renewal/expiry dates
- Subscription tier (monthly or annual)

We **do not** collect or store your payment card details — Google Play Billing handles all payment processing directly.

### 2.4 Advertising and analytics identifiers (free users only)

If you are not a Pro subscriber and we show you ads, the AdMob SDK collects:

- An advertising ID (a Google-managed identifier that you can reset or limit in your device's privacy settings)
- Coarse device information (model, OS version, screen size, language)
- Anonymous interaction signals with ads (impression, click)

Firebase Analytics also collects an installation ID and basic usage events (which screens are opened, which features are used). This data is anonymous and aggregated.

### 2.5 What we do NOT collect

- Your precise location (we do not request GPS access)
- Your contacts, calendar, or address book
- Your photos, videos, files, or audio recordings
- Any health, fitness, or financial data beyond the subscription state
- Anything you type outside the app

## 3. How we use your information

We use your information to:

- **Run your account** — sign you in, remember your settings, sync your data across devices
- **Provide app functionality** — track your scores, build your streak, show leaderboards, manage your friends list, send you the daily reminder you opted into
- **Process subscriptions** — verify your Pro entitlement and unlock Pro categories / remove ads
- **Show ads to free users** — through Google AdMob, which uses the advertising ID to deliver more relevant ads
- **Improve the app** — anonymous analytics tell us which features are used and which screens crash, so we can fix bugs and prioritise improvements
- **Communicate with you** — only when you explicitly contact us via the in-app feedback form or email; we do not send marketing emails

## 4. Who we share data with

Trivly does not sell your personal data. We share data only with the following service providers, who are bound by contracts to protect your information:

| Provider | What we share | Why |
|---|---|---|
| **Firebase Authentication** (Google LLC) | Email, password (hashed), Google sign-in tokens | Account sign-in and management |
| **Cloud Firestore** (Google LLC) | All your gameplay data, profile, friends list | Persistent cloud storage so your progress is available on any device |
| **Firebase Analytics** (Google LLC) | Anonymous usage events, installation ID | Anonymous analytics to improve the app |
| **AdMob** (Google LLC) | Advertising ID, coarse device info | Showing ads to free users |
| **RevenueCat** | Your Trivly user ID, subscription state | Subscription management and entitlement validation |
| **Google Play Billing** (Google LLC) | Transaction records | Processing in-app purchases |

We never share your data with advertisers, marketers, or any other third party for their own purposes.

## 5. Where your data is stored

Trivly's backend uses **Firebase**, which stores data in Google's data centres. Firebase Authentication and Firestore data are stored in regional data centres (Trivly currently uses the **EU multi-region** for primary storage, with replication for availability).

If you access Trivly from outside the EU, your data may be transferred to and stored in countries that have different data protection laws. By using Trivly, you consent to this transfer.

## 6. How long we keep your data

| Data | Retention |
|---|---|
| Account info (email, username, profile) | Until you delete your account, then immediately |
| Gameplay data (scores, streak, friends) | Until you delete your account, then immediately |
| Leaderboard entries | Until you delete your account, then immediately removed from active boards |
| Ad / analytics data | Up to 14 months (Firebase Analytics default) |
| Subscription / billing records | As required by Google Play and tax regulations (typically 7 years), but no longer linked to a Trivly account after deletion |
| Encrypted database backups | Purged within 30 days as part of routine backup rotation |

## 7. Your rights

Regardless of where you live, you can:

- **Access** your data — open Trivly → Profile to see everything we store about you
- **Edit** your data — edit your username from Profile; toggle email visibility on leaderboards
- **Delete** your account and data — see the [Account Deletion](README.md) page
- **Reset or limit advertising tracking** — go to your device's Settings → Privacy → Ads → Reset Advertising ID or Opt out of personalised ads (Android: Settings → Google → Ads; iOS: Settings → Privacy → Tracking)
- **Disable analytics** — uninstall the app (analytics is bundled into the Firebase SDK and cannot be selectively disabled while keeping the app)

If you live in the **European Economic Area, UK, or Switzerland**, you also have rights under GDPR including the right to data portability and the right to lodge a complaint with your local data protection authority.

If you live in **California**, you have rights under the CCPA including the right to know what personal data we collect and to opt out of any "sale" of personal data. We do not sell personal data.

To exercise any of these rights, email **iliev.nick007@gmail.com**.

## 8. Security

All data transmitted between the Trivly app and our backend is encrypted in transit (TLS 1.2+). Data at rest in Firebase is encrypted using Google's standard at-rest encryption.

Passwords are hashed with industry-standard algorithms (bcrypt or scrypt, managed by Firebase Authentication) and we never see your plaintext password.

No system is perfectly secure. If a breach occurs, we will notify affected users via email within 72 hours of becoming aware.

## 9. Children's privacy

Trivly is rated for **ages 13 and over** and is not intended for children under 13. We do not knowingly collect personal information from children under 13. If you believe a child under 13 has created an account, contact us at iliev.nick007@gmail.com and we will delete the account.

Trivly does not participate in Google's Designed for Families programme.

## 10. Changes to this policy

We may update this Privacy Policy from time to time. When we do, the "Last updated" date at the top will change. Significant changes will be announced in the app and (where required by law) by email.

Continued use of Trivly after a policy update means you accept the changes. If you don't agree with a change, you can delete your account at any time.

## 11. Contact

For privacy questions, account deletion requests, GDPR / CCPA requests, or general inquiries:

**Email:** iliev.nick007@gmail.com
**Response time:** within 7 business days

---

*This privacy policy is provided in plain language to be readable. It is the binding document governing your use of Trivly's data practices.*
