# payment_app

A Flutter payment app with Firebase Authentication, Firestore transaction history, and Stripe checkout support.

## Features

- Login / registration with Firebase Authentication
- Firestore transaction history per user
- Payment screen with Stripe card input UI
- Logout support
- APK build support via Flutter

## Setup

1. Add Firebase configuration files:
   - Android: `android/app/google-services.json`
   - iOS: `ios/Runner/GoogleService-Info.plist`

2. Replace Stripe settings in `lib/main.dart`:
   - `stripePublishableKey`
   - `stripeBackendUrl`

3. Enable Windows Developer Mode if building on Windows:
   - Open Settings > Privacy & security > For developers
   - Turn on **Developer Mode**
   - Or run with administrator privileges when installing plugins

4. Install dependencies:
   ```bash
   flutter pub get
   ```

5. Run the app:
   ```bash
   flutter run
   ```

6. Build an APK for presentation:
   ```bash
   flutter build apk --release
   ```

## Stripe backend

This app expects a Stripe backend endpoint at `/create-payment-intent` that returns JSON:

```json
{
  "clientSecret": "<stripe-client-secret>"
}
```

For demo mode, the app will still save payments to Firestore if the backend URL is not configured.

## Notes

- Update Firebase project settings before running.
- The current code includes Stripe UI integration and a fallback demo path.
- For production, use a secure backend to create Stripe PaymentIntents.

## Continuous build

A GitHub Actions workflow is configured to build the release APK automatically on every push to `main`.
The generated APK artifact is uploaded to the workflow run, so you can download it from GitHub Actions without building locally.

## Google Play automatic deployment

A second GitHub Actions workflow is also configured to build an Android App Bundle and upload it to Google Play on every push to `main`.

### Required setup

1. Update your Android application ID:
   - `android/app/build.gradle.kts`
   - Replace `applicationId = "com.example.payment_app"` with your Play Store package name.

2. Create a Google Play service account with access to your app and download the JSON key.

3. Add the JSON contents as a GitHub secret named `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` in your repository settings.

4. Ensure your Play Console app exists with the same package name.

The deploy workflow uploads the built bundle to the `internal` track.
