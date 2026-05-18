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
