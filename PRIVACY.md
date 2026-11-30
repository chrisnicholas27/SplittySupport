# Privacy Policy for Splitty

**Effective Date:** November 30, 2026

Splitty ("we," "our," or "us") is a bill-splitting application for iOS. This Privacy Policy explains how information is handled when you use Splitty.

## 1. No Accounts, Ads, or Tracking
- **No user accounts:** You do not need to create an account or sign in to use Splitty.
- **No third-party ad networks or cross-app trackers:** Splitty does not include third-party advertising SDKs or behavioral ad tracking.

## 2. How Receipt Scanning & Cloud AI Work
- **On-device OCR (Default):** Receipt images can be processed locally on your device using Apple Vision to extract text, items, and totals.
- **Optional Cloud AI Parsing:** If you choose to use cloud AI receipt parsing (labeled **CLOUD**), Splitty asks for your consent before sending a receipt image over HTTPS to our cloud proxy and third-party AI providers (such as Google Gemini and OpenRouter) solely to parse receipt items and amounts.
- **Data retention:** Receipt images and parsed split data are stored locally on your device (subject to your history retention setting) and are not sold by Splitty.

## 3. Device Permissions & External Apps
- **Camera:** Used when you take a photo of a receipt to scan items and totals.
- **Photos:** Used when you pick an existing receipt photo from your library or save a receipt/breakdown image when you choose to do so.
- **Contacts:** Used only if you choose to select friends/recipients when splitting bills or sharing payment requests.
- **Venmo & Messages (`sms`):** When you choose to share a summary or open a payment request, Splitty hands off to your chosen app (such as Messages or Venmo) using URL schemes/deep links. Any payment or message you send happens in that external app under its own terms and privacy policy.

## 4. Data Deletion & Retention
- You can delete individual receipts or clear your receipt history inside the app at any time, and configure auto-delete retention options in History Options.

## 5. Contact
If you have questions about this privacy policy or Splitty, please open an issue or contact the maintainer through the **SplittySupport** repository (`https://github.com/chrisnicholas27/SplittySupport`).
