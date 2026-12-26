---
title: Privacy Policy
description: How AI Share Extractor handles imported conversations, network requests, and local storage. No account, no server, no analytics.
---

# Privacy Policy

**Effective date:** 2026-12-25  
**App:** AI Share Extractor  
**Developer:** Lisheng Guan  
**Contact:** [guanlisheng@icloud.com](mailto:guanlisheng@icloud.com)

AI Share Extractor helps you import conversations from supported AI-service sharing links, read and organize them, and export them from your device. This policy explains what the app processes and how that information is handled.

## 1. Summary

AI Share Extractor is designed as an on-device app:

- The app does not require you to create an account with the developer.
- Imported conversations and app library data are stored in the app's local storage on your device.
- When you import or refresh a conversation, the app sends a request directly from your device to the relevant third-party AI provider.
- The developer does not operate a backend that receives or stores your imported conversations or submitted share URLs.
- The app's current implementation does not include advertising or analytics SDKs.

These statements describe the app implementation reviewed for this policy. If the app's data flows or included SDKs change, this policy will be updated.

## 2. Information processed on your device

Depending on how you use the app, it may process and store:

- AI conversation content returned by a supported provider;
- the share URL used to import or refresh a conversation;
- conversation titles, provider names, timestamps, references, suggested prompts, and other metadata returned by the provider;
- your local changes, such as favorites or renamed conversation titles;
- import history, including the submitted URL, attempt time, result status, a diagnostic message, and the number of records imported;
- URLs temporarily queued by the iOS Share Extension until the main app processes them;
- a local count of successful imports used to enforce the free monthly allowance.

Conversation data and import history are stored in the app's local files. The Share Extension uses an app-group shared preference to queue URLs for the main app. The monthly free-usage counter is stored in local app preferences.

The app currently keeps up to 200 import-history entries. You can delete saved conversations and import history using the in-app deletion control. You can also remove the app to remove its app-container data, subject to iOS backup behavior and any files you exported or saved elsewhere.

## 3. Requests to third-party AI providers

When you import or refresh a conversation, the app makes a network request directly from your device to the provider that hosts the sharing link. Depending on the provider, the app may request a public share page or a provider endpoint used to retrieve the shared conversation.

The provider may receive the requested URL or share identifier, your device's IP address, request headers, and other technical information needed to respond. The provider handles this information under its own privacy policy and terms. The developer does not control the provider's data practices.

The app is intended for sharing links that you are authorized to access. It does not ask for your provider account password and is not designed to bypass private-account authentication or access controls.

Supported providers and their technical endpoints may change over time. A provider may change its service, endpoint, or sharing behavior.

## 4. Information received by the developer

The developer does not operate an app backend and does not receive imported conversation content, submitted share URLs, local library data, import history, or the local free-usage counter through the app.

The current app implementation reviewed for this policy does not include analytics, advertising, or crash-reporting SDKs.

If you contact support by email, the developer receives the email address, message, and any attachments you choose to send. This information is used to respond to your request and is retained only as reasonably necessary for support, security, and legal purposes.

## 5. Purchases

The app may offer a one-time Pro in-app purchase. Purchases are handled by Apple through the App Store and StoreKit.

The app uses StoreKit to load the available product and check the purchase entitlement on the device. The developer does not receive your full payment-card details. Apple's processing of purchase and account information is governed by Apple's terms and privacy policy.

The exact price and included features are shown in the App Store purchase interface at the time of purchase. The Pro unlock is a one-time purchase, not a subscription, unless the App Store purchase interface for a future offer expressly says otherwise.

## 6. Exports, files, and backups

You can export conversation data from the app, including an archive in JSON format, and share or save exported files using iOS sharing features.

Once you export or share content, the destination app or storage provider may store or process it under its own terms and privacy policy. Files saved to iCloud Drive, another cloud service, or another app are no longer controlled by AI Share Extractor.

App data may be included in device backups according to your iOS and Apple Account settings. The developer does not operate or control those backups.

## 7. Data deletion and retention

You can delete saved conversations and import history from within the app. The app also provides a delete-all control that clears saved conversations, import history, and queued share URLs on the device.

The app does not maintain a developer-side copy of your imported library. The developer therefore cannot remotely retrieve or delete local app data. Separately exported files and device backups may remain until you delete them from their respective destinations.

If you email support, you may request deletion of the support correspondence, subject to information that must be retained for legal or security reasons.

## 8. Sharing and sale of information

The developer does not sell personal information.

The app does not send your conversation library to the developer for advertising or profiling. Information is sent to a third-party AI provider when you ask the app to import or refresh a link, to Apple for App Store purchase processing, and to the support email address if you choose to contact support.

## 9. Children's privacy

AI Share Extractor is a general-purpose utility and is not specifically directed to children. The developer does not knowingly collect children's personal information through the app. If you believe a child has sent personal information to the developer through support email, contact the address below.

## 10. Security

The app stores its library in the iOS app container and uses iOS platform security. No method of storage or transmission is completely secure. You are responsible for protecting your device and considering whether content is appropriate to import or export.

## 11. International use

The app may be distributed in multiple countries and regions. When you use a sharing link, the relevant third-party provider may process the request in the country or region where its systems operate. The provider's own privacy policy applies to that processing.

## 12. Changes to this policy

This policy may be updated when app functionality, third-party integrations, or legal requirements change. The latest version will be published at the Privacy Policy URL shown in the App Store listing.

## 13. Contact

For privacy questions or requests, contact:

**Developer:** Lisheng Guan
**Email:** [guanlisheng@icloud.com](mailto:guanlisheng@icloud.com)
