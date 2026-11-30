# SMART PHONE FINDER

Privacy-first mobile web app for recovering your own phone with verified sign-in and permission-based location sharing.

## Features
- Firebase Phone Authentication OTP with reCAPTCHA.
- Per-account Firestore device record.
- GPS sharing from the signed-in device, last-known location map, and navigation.
- Camera permission plus TensorFlow.js COCO-SSD detection of visible objects classified as cell phones.
- Official Android and Apple device-recovery links.
- Responsive dark interface and installable PWA shell.

## Important limits
A phone number alone cannot reveal GPS coordinates. The device must be signed in, online, and grant location permission to publish updates. Browser background tracking is not guaranteed. Camera recognition only detects visible objects; it cannot see through walls or underground and cannot verify device ownership. Remote locking is not available to a normal web app; use the manufacturer's official service.

## Setup
1. Create a Firebase project and add a Web App.
2. Copy its config into the firebaseConfig object in index.html.
3. Enable Authentication > Phone and configure authorized domains.
4. Create a Cloud Firestore database.
5. Deploy these Firestore rules:

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/devices/{deviceId} {
      allow read, write: if request.auth != null
        && request.auth.uid == uid
        && request.resource.data.ownerUid == uid;
    }
  }
}

6. Host over HTTPS (localhost is also allowed for development). GPS and camera require a secure context.
7. Open the app on the phone you want to protect, verify its number, enter a device label, then choose SHARE THIS DEVICE LOCATION. Later, sign in to the same account and choose LOAD MY DEVICE.

Do not commit service-account keys or private credentials. Firebase client config is not a secret, but Firestore Security Rules are essential. Add Firebase App Check and production abuse controls before public launch.
