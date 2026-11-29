---
layout: default
title: Privacy Policy — IDO IPTV
---

# Privacy Policy — IDO IPTV

Publisher: IDODEV (France). Contact: <idoiptvapp@gmail.com>. Last updated: November 29, 2026.

IDO IPTV is a player for sources you add. It does not provide TV channels or an IPTV catalog.

## Data on your device

The app stores your configured sources, preferences, favorites, lists, playback progress, and watched status on your device. Source passwords and the parental PIN verifier are stored in the iOS Keychain. Some playback URLs contain credentials and may be stored in local playback or download records. Avoid sharing a backup of these records.

The app stores your download and recording settings and the date you confirmed ownership or permission for each source. That confirmation is not proof of rights. Authorized downloads and recordings use device storage and can be deleted in Settings from the offline library. The app excludes these media files from iCloud Backup. Recording stops when the app moves to the background and may require an additional connection to your provider, subject to its limits.

## Services used by the app

- **Your video providers** receive the requests used to load sources, guides and videos, along with your IP address and any credentials their service requires. Unencrypted HTTP connections do not provide the protections of HTTPS.
- **IDO IPTV metadata server.** The App Store version retrieves titles, episode information and artwork from `db.idoiptv.com`. The server receives your IP address to process and rate-limit requests, as well as the titles or IDs and search parameters needed for matching. HTTP access logging is disabled for this service. Technical and security logs for the VPS are kept separately. Shared catalog responses are cached with expiration dates, without associating those entries with accounts or IP addresses. Metadata requests do not include your full playlist, playback URLs or IPTV provider credentials.
- **TheTVDB** supplies metadata and artwork. When our server requests missing information or artwork, it sends the necessary request parameters and its own network address. The App Store version does not send your device IP address directly to TheTVDB for these requests. The attribution link can open TheTVDB’s website. [TheTVDB privacy policy](https://thetvdb.com/privacy-policy)
- **Metadata retention.** Search results are fresh for 12 hours. Film, show and episode details are fresh for seven days. Successful results may be kept for up to seven additional days. Daily backups of the server cache are kept for approximately 14 days. The app also caches some responses and images locally.
- **RevenueCat** processes transactions, products and entitlements using a randomly assigned installation identifier and the technical information required to operate its service and purchase analytics. Apple handles payment. IDO IPTV does not receive your card number. [RevenueCat privacy policy](https://www.revenuecat.com/privacy)
- **Apple iCloud and CloudKit.** If you enable parental-control sync, iCloud stores the names of protected groups and a verifier for the parental PIN. The PIN is not stored in plain text in those records. Restrictions can be shared with invited accounts, and authorized participants can access the shared restrictions.
- **AirPlay and Chromecast.** Device discovery and casting use your local network. The selected receiver may receive the media URL, including any credentials in it. Use trusted receivers. The official Google Cast SDK 4.8.6 declares processing of device identifiers, product interactions and diagnostics for functionality and analytics. Optional diagnostic collection is disabled, but technical exchanges necessary for casting may still occur. [Google privacy policy](https://policies.google.com/privacy)

The app does not use targeted advertising or deliberately collect advertising identifiers. The listed services may still process requests necessary for their operation.

## Retention and your choices

You can remove a source and delete downloads in Settings. Removing a source clears its in-app playback history. Existing downloads and recordings must be deleted separately from their library. Uninstalling removes the app’s local container, but may leave Keychain records, system backups, iCloud data and transactions retained by Apple or RevenueCat.

You can turn off iCloud sync and manage participants from parental sharing. Turning it off does not remove existing iCloud records. Transaction data may be kept to meet applicable obligations and restore purchases. To request access to, correction of, or deletion of data processed by the publisher, contact <idoiptvapp@gmail.com>.

## Children

Parental controls can hide selected groups. An adult chooses the sources and sets the appropriate restrictions. Parental controls do not certify the suitability of any source’s content. IDO IPTV is not distributed in the App Store’s Kids category.

## Contact

For privacy questions or to exercise your applicable rights, contact <idoiptvapp@gmail.com>.
