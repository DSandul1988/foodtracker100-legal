# Privacy Policy for Food Tracker 100

**Effective date:** 3 May 2026
**App package:** `com.foodtracker100.app`
**Contact:** sanduld724@gmail.com

This Privacy Policy describes how Food Tracker 100 ("we", "our", "the app") collects, uses, and shares information when you use our mobile application.

## 1. Information We Collect

### 1.1 Information you provide
- **Account information:** email address, name, and password when you sign up. Stored securely via Appwrite.
- **Profile data:** height, weight, age, sex, daily calorie/nutrition goals.
- **Food log:** entries you create or scan, including meal photos and consumed quantities.
- **Daily intake:** records of calories, macronutrients, and water intake.

### 1.2 Information collected automatically
- **Device information:** model, operating system version, language, country.
- **App usage:** screens visited, errors encountered, crash logs.
- **Step count:** read from your device's motion sensors (with your permission) to estimate calories burned.
- **Purchase history:** subscription and one-time purchase records from Google Play, processed via RevenueCat.

### 1.3 Permissions we request
| Permission | Why we need it |
|---|---|
| Camera | Take photos of food and scan product barcodes for nutrition lookup |
| Microphone (audio recording) | Optional video recording during food scanning |
| Activity recognition | Read step count for daily activity tracking |
| Notifications | Send meal reminders, streak alerts, and goal updates |
| Schedule exact alarms | Deliver scheduled reminder notifications at the right time |
| Boot completed | Re-register reminders after device restart |
| Storage / Photos | Save food photos and load images you select from your gallery |

You can revoke any of these permissions at any time in your device's Settings.

## 2. How We Use Your Information
- Provide core features: food tracking, calorie estimation, nutrition analytics, step tracking.
- Generate AI-powered food analysis from photos you take.
- Look up nutrition data for foods you log.
- Send notifications (only if you enabled them).
- Process subscription and pack purchases.
- Display ads (we use Google Mobile Ads).
- Diagnose errors and improve the app.

## 3. Third-Party Services

We share specific data with the following third parties for the purposes described:

| Service | Data shared | Purpose |
|---|---|---|
| **Appwrite** (Backend) | Account info, profile data, food log, daily intake, avatar images | Storage, authentication, sync across devices |
| **Anthropic Claude API** | Food photos you take | AI food recognition and nutrition estimation |
| **USDA FoodData Central API** | Search queries for foods | Nutrition database lookup (no personal data sent) |
| **Google Play Billing** | Purchase tokens, account info | Process subscriptions and one-time purchases |
| **RevenueCat** | Anonymous user ID, purchase events, device info | Subscription management and entitlement validation |
| **Google Mobile Ads (AdMob)** | Advertising ID, device info, app usage | Display personalized or non-personalized ads |

We do **not** sell your personal data to any third party.

## 4. Data Storage and Security
- Account credentials are encrypted in transit (HTTPS) and at rest by Appwrite.
- Sensitive tokens are stored in your device's secure keychain via expo-secure-store.
- Local food log data is stored on your device using expo-sqlite.
- We use industry-standard security practices, but no system is 100% secure.

## 5. Data Retention
- Your account and associated data are retained as long as your account is active.
- You may delete your account at any time within the app — this triggers deletion of your profile, food log, and daily intake records from Appwrite within 30 days.
- Anonymized analytics and crash logs may be retained for up to 12 months.
- Receipts for purchases are retained as required by law and by Google Play / RevenueCat.

## 6. Your Rights
Depending on your location (e.g., EU/UK under GDPR, California under CCPA), you may have the right to:
- Access the personal data we hold about you.
- Request correction of inaccurate data.
- Request deletion of your account and data.
- Object to or restrict processing.
- Data portability (receive a copy of your data).

To exercise any of these rights, contact us at **sanduld724@gmail.com**. We respond within 30 days.

## 7. Children
Food Tracker 100 is **not directed to children under 13** (or under 16 in the EU/UK). We do not knowingly collect personal data from children. If you believe a child has provided us data, contact us and we will delete it.

## 8. Advertising
We use Google Mobile Ads (AdMob) to display advertisements. AdMob may use your device's advertising ID and other technical data to show personalized ads.
- Manage ad personalization: Settings → Google → Ads on Android.
- Reset advertising ID at any time in Android Settings.

Read Google's policy: https://policies.google.com/technologies/ads

## 9. International Transfers
Your data may be processed in countries other than the one you live in (Appwrite, Anthropic, RevenueCat, and Google operate globally). We rely on appropriate safeguards (e.g., Standard Contractual Clauses) for transfers from the EU/UK.

## 10. Changes to This Policy
We may update this Privacy Policy from time to time. Material changes will be communicated via in-app notice or by updating the "Effective date" at the top. Continued use of the app after changes means you accept the updated policy.

## 11. Contact

Questions, complaints, or data requests: **sanduld724@gmail.com**

---

*Last updated: 3 May 2026.*
