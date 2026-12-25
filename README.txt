SSR MART — Firebase-connected test deployment

Files:
- index.html: Customer storefront
- admin.html: Admin portal

Firebase project configured in both:
- projectId: store-2775d
- Firestore app namespace: default-app-id
- Shared collections:
  artifacts/default-app-id/public/data/products
  artifacts/default-app-id/public/data/settings/store
  artifacts/default-app-id/public/data/orders

Test settings:
- WhatsApp number: 917995623288
- Default delivery charge: INR 10

Important:
1. Both portals must be hosted on the same origin/path for these relative links to work.
2. Use Firebase Authentication Email/Password for admin and Anonymous sign-in for customers.
3. The Firestore rules must match the paths above and the admin UID you registered.
4. Before public launch, review/strengthen order validation and avoid treating a WhatsApp prefilled message as a confirmed order.
5. These files contain the Firebase web app config, which is expected to be public in a browser. Never add service-account private keys.
