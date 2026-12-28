# C2 panel structure

One iPhone profile brings together **WhatsApp conversations, Telegram session files, private photos, notes and wallet keys**. The panel also links captured text to the wallet app where someone typed it.

> These seven English reconstructions follow **Cedar**, a fictional iPhone. The 22 JavaScript files reveal what the panel can display. They do not establish which data, if any, was stolen from a specific person.

![Reconstructed dashboard with separate counts for devices, notes, wallets, keyboard events and tasks. Cedar is highlighted in the recent device list.](assets/01-overview.png)

## 1. The device profile

The dashboard counts devices, requests and collection results separately. In this example, Cedar accounts for **one device and 24 check-ins**. Each check-in updates the activity record for the same phone.

The device view links an alias and a device identifier to the model, iOS build, IP address, distribution channel and last activity. Its app inventory also lists app names, bundle identifiers and storage container IDs.

![Cedar's profile shows an iPhone 15, its activity, 38 installed apps and the types of records associated with it.](assets/02-device.png)

## 2. Photos, notes and files

A note preview can reveal travel plans even when the full note is unavailable. In Cedar’s example, the note titled **Ferry times** mentions a departure point. The WhatsApp conversation in the next section supplies the time.

![A reconstructed gallery with five images and a video thumbnail alongside three note previews and two file records.](assets/03-content.png)

| View | What the panel can show |
| --- | --- |
| Photos and videos | Thumbnails, filenames, dimensions and file sizes. The image viewer also offers original downloads. |
| Notes | Title, text excerpt, body size in bytes and collection time. The list does not establish that the full note was retrieved. |
| Files | Files from app storage and task results, with paths, timestamps, sizes and associated wallets where available. |

## 3. Messaging accounts

### WhatsApp

The panel separates **account details** from **conversation history**. The account view tracks phone numbers, account identifiers, app and device versions, and sensitive identity keys. It marks incomplete records and masks key values by default.

The history view displays locally stored messages by conversation, time and direction. The interface describes adding only new messages on subsequent collections. A media label can stand in for missing text. The label alone cannot establish whether the panel received the attachment.

![Fictional WhatsApp history with an incoming question about a ferry, an outgoing reply and a media placeholder. Sensitive account fields are masked.](assets/04-whatsapp.png)

**“Outgoing” tells us which side of the conversation sent the message.** It does not identify who typed it or which client they used. This WhatsApp view contains no message composer or QR pairing control.

### Telegram

The panel uses Telegram in two distinct ways. The **device account** view lists a name, phone number and app version. It separates a JSON summary without session keys from a sensitive session file. The interface says the two-step verification password is unavailable. This view shows no chat archive or evidence of a successful sign-in.

Separately, **operator notifications** can report when a device comes online. The settings also allow alerts to include wallet recovery phrases. The example below shows only a device alert.

![Telegram account information on the left and a separate operator notification about Cedar coming online on the right.](assets/05-telegram.png)

## 4. Wallets and keyboard input

The wallet view combines information from app files and the iOS Keychain. It has fields for **recovery phrases, private keys, wallet addresses and passwords**. It distinguishes wallets awaiting a password from those marked as decrypted.

![Wallet A has both app files and Keychain records. Wallet B appears only in Keychain. A separate list shows masked input events and a possible recovery phrase.](assets/06-wallets.png)

Cedar has two wallet records, but only one appears in the installed-app list. A saved Keychain entry alone cannot establish that an app is still installed.

The keyboard view links captured text to an app and a timestamp. It flags possible recovery phrases separately. The reviewed screens support **input capture in wallet apps**. They do not establish system-wide keylogging or a transfer of funds.

## 5. Tasks and device activity

The task catalog covers device and app inventories, files, media, notes, Keychain records and wallets. It also lists command and native code execution. The panel authors mark **12 of 16 task types as verified**, two as partial and two as pending. These ratings refer to task types. They do not count successful runs on a phone.

![Task catalog grouped by verification status, IPA package metrics and an illustrative event history for Cedar.](assets/07-activity.png)

The **IPA builder** groups iOS app packages by distribution channel and keeps a build history. Administrators can assign channels to individual operators. Unassigned devices remain visible to administrators.

The panel counts downloads, devices and check-ins separately. A download alone cannot confirm installation. The activity log also distinguishes a page visit from a device reporting back.

## 6. Original login screen

![Original login screen with Chinese account and password fields, a blue sign-in button and an abstract illustration.](assets/08-login.webp)

The researcher captured this login screen from `https://cdn.blockchainrpc.click/`.
