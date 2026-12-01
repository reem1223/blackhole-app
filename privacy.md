---
title: Black Hole - Privacy Policy
---

# Privacy Policy

*Last updated: December 1, 2026*

Black Hole is a personal file-transfer app that runs on your own computers. This policy explains what it does with your data.

## Data we collect

**None.** Black Hole has no servers and sends nothing to its developer. There is no analytics, tracking or advertising.

## Google user data

If you choose to connect Google Drive, Black Hole asks for one permission: `https://www.googleapis.com/auth/drive.appdata`. This gives the app a hidden folder in **your own** Google Drive that only Black Hole can access. It cannot see, read, change or delete any of your other Drive files.

Black Hole uses this folder only to pass transfers between your own computers:

- Files, links, text and images you send are **encrypted on your computer** (AES-256-GCM, with a key derived from your pair code) before they are uploaded. Google and the developer cannot read them.
- Small "presence" files hold each computer's name, so your PCs can find each other.
- Transfers are **deleted automatically** a set number of days after they are sent (7 days by default, adjustable from 1 to 30 days).
- Your email address is read only so it can be shown in the app's menu.

Your Google sign-in token is stored only on your computer, encrypted with Windows' built-in data protection. It is never shared with anyone.

Black Hole's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Google user data is not transferred to anyone, not used for advertising, and not used to train AI models.

## Removing access

In the app, choose **Google Drive → Disconnect**, or remove "Black Hole" at [myaccount.google.com/permissions](https://myaccount.google.com/permissions). Files already received stay on your computer until you delete them.

## Contact

Questions about this policy: open an issue at [github.com/reem1223/blackhole-app](https://github.com/reem1223/blackhole-app/issues).
