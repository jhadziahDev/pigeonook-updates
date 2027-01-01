# Pigeonook

A private email app for Windows and Android. It brings several email accounts together in one place and sorts your mail on your own device.

This page holds the installers. Pigeonook also looks here for updates.

> **Before you install:** Pigeonook is a personal project in early development. It has been security tested during development, but nobody independent has reviewed it, and its source code is not public. Try it with a less important account first.

## What it does

- **All your accounts together**, or one at a time, with Focused and Other inboxes.
- **Write from another address of yours**, such as one at your own domain that passes its emails on to Gmail. Replies then come from the address people wrote to.
- **Automatic folders** for things like bills, orders, deliveries and marketing. You can change what goes where.
- **Shop offers that tidy themselves away.** Offers with a clear end date move to Trash the day after they end, whether or not you opened them. You can turn this off.
- **Old sign-in codes tidy themselves away too.** Emails with a sign-in code or link move to Trash a day after it stops working. You can change this in Settings, Sign-in codes.
- **A keeping time for each folder**, if you choose one. After that time its emails move to Archive or Trash. Every folder starts on Keep forever.
- **Appointments** found in your emails show their day and time, and on the day they stand above your inbox.
- **Phishing review.** Suspicious emails are set aside with the reasons shown, and their links and attachments are switched off.
- **Unsubscribe from mailing lists** from an email's menu.
- **See attached pictures, PDFs, text, Word (.docx) and ODT files** inside the app.
- **End-to-end encrypted email**, using the OpenPGP standard.
- **Sync between your devices**, if you turn it on. Your folders and sorting choices are encrypted and kept in your own mailbox.
- **App lock**, for the whole app or for single accounts.

## Privacy

- Pigeonook connects straight to your email provider. It has no server of its own and collects no usage data.
- Emails and sign-in details saved on your device are encrypted.
- Pictures in emails are blocked until you choose to show them, because they can tell a sender that you opened the email.
- If you choose to unsubscribe, Pigeonook contacts that mailing list directly, so its sender learns that your address is in use.
- Pigeonook checks this page for updates, at most once a day. GitHub can see your internet address, but nothing about you or your email. You can turn the check off in Settings, Updates.

## Which accounts work

| Account | What you need |
|---|---|
| Gmail | An app password from your Google account |
| Apple (iCloud Mail) | An app-specific password from your Apple account |
| Microsoft (Outlook.com) | A free, one-time app registration with Microsoft, which takes some setting up |
| Personal domains and other providers | Your email password, and the provider must support IMAP and SMTP |
| Proton Mail | A paid Proton plan and Proton Mail Bridge. Windows only |

## Install on Windows

You need a 64-bit PC.

1. Download the newest file ending in `.exe` from the list at the top of this page.
2. Open it. Windows may say "Windows protected your PC", because the installer isn't signed with a certificate that Windows recognises. To go ahead, choose **More info**, then **Run anyway**.

## Install on Android

You need Android 7 or later, on a 64-bit ARM phone. Most recent phones are.

1. On your phone, download the newest file ending in `.apk` from the list at the top of this page.
2. Open it. If Android asks, allow your browser or file app to install unknown apps. You can switch that off again afterwards.

Google is bringing in a check on who makes apps installed from outside its Play Store. It has started in some countries and is due to expand worldwide in 2027. If your phone refuses to install Pigeonook because its developer isn't verified, see [Google's instructions](https://support.google.com/android/answer/17588095).

Only install Pigeonook from this page. If a warning mentions anything other than an unknown app or developer, stop and don't install it.

## Updates

Pigeonook tells you when there is a new version, and you choose when to install it. Before installing, it checks that the update is genuine and hasn't been changed.

## Known limits

- English only.
- Older email arrives in the background, a little at a time, while Pigeonook is open. Phones start with the last year and PCs with everything. You can change this in Settings, Older emails.
- No phishing filter catches everything, so take care with unexpected links even when there is no warning.
- Discount codes and dates inside pictures can't be read.
- On Windows, new email is checked only while Pigeonook is running.
- Some Android phones stop apps in the background, which can delay notifications.
- Folders such as Marketing exist only in Pigeonook. Other email apps won't show them.
