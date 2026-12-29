<p align="center">
  <img src="./Litegram-114.png" width="114" height="114" alt="Litegram icon">
</p>

# Litegram 0.1.0

Litegram is an unofficial Telegram client for iOS 6. It is designed for reading and writing messages, exchanging photos, and receiving notifications on the **fourth-generation iPod touch**. It connects directly to Telegram over Wi-Fi, with no intermediary server. After installation, you can turn off your PC.

Based on [LegacyTG 3.1](https://github.com/bla1r1/LegacyTG/tree/3.1) and TDLib, Litegram uses an Objective-C interface designed for the iPod's 3.5-inch display, Apple A4 processor, and 256 MB of RAM.

## Installation

Version 0.1.0 has been tested on an **iPod touch 4G running jailbroken iOS 6.1.6**. The package is ARMv7 and requires a device that accepts locally signed IPAs. Compatibility with other models has not been verified.

1. Get the `Litegram-0.1.0-armv7.ipa` file and install it using an IPA manager compatible with your device.
2. Connect the iPod to Wi-Fi, verify the date and time, and open **Litegram**.
3. Enter your phone number with the country code. Check the login code on a device where you already use Telegram and enter your two-step verification password, if required.
4. Wait for the initial sync. To test text and photos, you can use **Saved Messages**.

> **If you already have LegacyTG**, Litegram uses the same identifier `org.legacy.itg` and replaces the existing app. To preserve local data, install the IPA as an update. Uninstalling may require signing in again and delete secret chats stored on the device.

## Daily Use

| Feature | How to use it |
| --- | --- |
| Chats and archive | Switch between tabs. Pull the list down to refresh it. |
| History | Tap **Load earlier** to read older messages. The refresh arrow jumps back to the most recent ones. |
| Lite Keyboard | Tap **Message** to type. **123** shows numbers and accents. **iOS** opens the system keyboard to select and paste text. |
| Sending | **Done** closes the keyboard. **Send** sends the message. Drafts stay in memory only while the app remains open. |
| Photos | Tap **Photo**, choose an image from the Camera Roll, and verify the recipient before pressing **Send**. Tap a received photo to open it and pinch with two fingers to zoom. |
| Checkmarks | A clock indicates sending in progress, one gray checkmark means sent, and two blue checkmarks mean read. A red exclamation mark signals an error. |

In groups, checkmarks do not identify individual readers. In **Saved Messages**, the double checkmark appears automatically after sending.

## Notifications

Open **☰ → Settings** in the top left. The **Private messages** and **Groups** toggles are independent and enabled by default. You can leave only one on or turn both off to disable alerts and the background connection. Preferences apply only to the iPod.

To test iOS alerts, tap **Test notification** and immediately press the Home button. A local notification should appear after eight seconds. If it does not appear, check **iOS Settings → Notifications → Litegram** and Do Not Disturb mode.

When a message arrives in the background, the alert indicates whether it is a private or group message and hides the sender's name and text. Tap it to open the conversation. Channels, muted chats, and **Saved Messages** do not trigger alerts.

**Battery and reliability.** The background connection uses LegacyTG's silent audio loop and consumes more battery. If iOS suspends or terminates the process, or if you close Litegram from multitasking, the app cannot generate new alerts until you reopen it.

## Performance and Limits

- History loads in pages of 12 messages, with a maximum of 72 rows in memory. Initial syncing and reconnections may cause slowdowns.
- Thumbnails have a maximum side length of 320 pixels and a 2 MiB cache per conversation. The viewer decodes photos up to 1280 pixels on the long side.
- You can send one photo at a time, up to 6 megapixels. Litegram prepares a JPEG with a maximum long side of 960 pixels and leaves the original unchanged.
- Channels and forums are read-only. This version does not include stories, profile customization, search, videos, multi-photo albums, or viewing disappearing photos.

## Privacy

Litegram retains LegacyTG's account management and update checker. The [update checker code](https://github.com/bla1r1/LegacyTG/blob/3.1/src/Core/Stores/TGUpdateStore.m) makes periodic requests to the developer's bot with an app-generated identifier and technical data, including device model, language, and jailbreak status.

## Development and License

The module uses UIKit, CoreGraphics, ImageIO, and GCD. The [Makefile](./Makefile) is configured for Theos, ARMv7, and the iPhoneOS 6.1 SDK. Building the IPA also requires `ldid`, Python 3, and the Italian base `LegacyTG-3.1-iPod4-IT.ipa` in the parent directory. With these prerequisites in place, run `make ipa` from the module directory. Details are in the [technical guide](./LEGGIMI.md).

Version **0.1.0** identifies Litegram and appears in **☰ → About**. iOS may display the base version, 3.1 build 11.

**SHA-256 of the distributed IPA**

```text
852a16c437fbec5c001a9fd9c3a92780f511a921adc149ccdea5c27deeb17344
```

[Mawku · Litegram](https://github.com/Mawku/TelegramClassic) · [LegacyTG by bla1r1](https://github.com/bla1r1/LegacyTG) · [TDLib](https://github.com/tdlib/td) · GPLv3
