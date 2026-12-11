---
layout: default
title: "Privacy Policy"
lang: en
permalink: /privacy/
---

[日本語]({{ '/privacy/ja/' | relative_url }})

# Privacy Policy

**Effective date:** 2026-12-11
**Last updated:** 2026-12-11

Nagi is developed and operated by Katsumi Kobayashi ("we", "the developer").

This policy explains what Nagi does with your information. The short version: **Nagi has no
server of its own, and the developer cannot read your data.** Everything below is a
consequence of that architecture.

## 1. The developer does not collect your data

Nagi does not operate a backend server, does not use analytics, does not use advertising, and
does not embed any third-party SDK. There is no mechanism by which your content could reach
the developer.

Your data is stored in **your own iCloud account** using Apple's CloudKit. It is written from
your device to your private iCloud database. The developer has no access to that database.

Because of this, Nagi does not "collect" any data in the sense used by Apple's App Store
privacy definitions, and its Privacy Manifest declares no collected data types.

## 2. What Nagi stores in your iCloud account

| Data | Purpose | Encryption |
|---|---|---|
| Region name, coordinates, radius, and region type | To detect when you arrive at or leave a region you set up | **Encrypted** |
| Message text | The text sent automatically on a region event | **Encrypted** |
| Stream name | The name of the group you share messages with | **Encrypted** (except the invitation title, below) |
| Action settings (chosen music, schedule, and similar) | To run the action you configured | **Encrypted** |
| Action type, event type, and internal record links | Required in unencrypted form so the app can look records up | Not encrypted |

Fields marked **Encrypted** are encrypted on your device before they are sent to iCloud, and the
developer cannot read them. How Apple protects data stored in iCloud is described in Apple's own
privacy policy.

The remaining fields are structural values that CloudKit must be able to query. They contain no
message text, no region names, and no coordinates.

One exception: when you invite someone to a Stream, the invitation shows the Stream name as its
title, so the person can tell which Stream it is before accepting. iCloud stores this title
unencrypted for as long as the Stream is shared.

If you turn on History in **Settings → Automation** (Off by default), Nagi keeps a 7-day record on
your iPhone of why actions ran or didn't. It never leaves your device.

## 3. What you share, and with whom

When you invite someone to a Stream, the messages in that Stream become readable by the people
you invited. This is the purpose of the app, and it happens only for the Streams and the people
you choose.

Please be aware that participants of a shared Stream can see the other participants of that same
Stream. Sharing is handled by Apple's CloudKit sharing mechanism.

**Nagi does not share your live location.** Recipients receive the messages you wrote in advance
(for example, "Left home"). They do not receive your coordinates, and they cannot see where you
are on a map.

## 4. Device permissions and why they are requested

- **Location, including background ("Always")** — required for the core function. Your device
  detects on its own when you cross the boundary of a region you defined. Background access is
  necessary because arrivals and departures happen while the app is not open. Coordinates are not
  transmitted to the developer.
- **Notifications** — to inform you of events and of problems (for example, when an action could
  not be carried out).
- **Contacts** — used only to let you pick someone when inviting them to a Stream. Your contacts
  are not uploaded or stored by the app.
- **Apple Music / Media library** — used only if you configure an action that plays music. Nagi
  stores an identifier for the track you chose so that it can play it again.
- **Motion & Fitness** — used only to determine whether you are driving, so that actions run at an
  appropriate moment.

You may decline or revoke any of these in iOS Settings. Declining location access disables the
core function of the app; the others disable only the corresponding feature.

## 5. Subscriptions and payment

Subscriptions are sold and processed by Apple through the App Store. Nagi never receives, sees,
or stores your payment details. The app only learns whether an active subscription exists, via
Apple's StoreKit, in order to unlock paid functionality.

## 6. Retention and deletion

Your data remains in your iCloud account until you delete it.

- Deleting a Region, a Stream, or a message inside the app removes it from your iCloud database.
- Deleting the app does not by itself remove data already stored in iCloud.
- You can delete all of Nagi's data from **Settings → Privacy & Data → Delete All Data** in the
  app. This also deletes the Streams you share, so the people you invited lose access to them.
- You can remove all of the app's data from **iOS Settings → your name → iCloud → Manage Account
  Storage**, where Nagi's data can be deleted.

Because the developer has no access to your iCloud database, we cannot delete your data on your
behalf, and we cannot recover it for you.

## 7. Children

Nagi is not directed at children and does not knowingly handle data from children under the age
threshold set by applicable law.

## 8. Your rights

Depending on where you live, you may have rights to access, correct, delete, or export your
personal information, and to be told whether it is sold or shared. Nagi keeps your data only in
your own iCloud account and on your device, so the developer cannot access it, and therefore
cannot sell it, pass it on to anyone, or use it for targeted advertising or profiling.

You can download the regions, actions, Streams, and messages you have entered in Nagi from
**Settings → Privacy & Data → Download Your Data** in the app. The file (JSON) is created on your
device and is never sent to the developer. Once you save or share it, it is no longer protected
by iCloud, so keep it somewhere you trust.

For requests concerning data held on your device or in your iCloud account, the app itself and
iOS Settings give you direct control, as described above and in section 6. If you have a request
we can act on, contact us using the address below.

## 9. Changes to this policy

If this policy changes materially, we will update it here and revise the "Last updated" date.
Continuing to use Nagi after a change means you accept the updated policy.

## 10. Contact

Katsumi Kobayashi
nagimessages.support@gmail.com
