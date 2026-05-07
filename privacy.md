# Wave Passport — Privacy Policy

**Effective date:** TBD (set on publish)
**Operator:** Passport Technologies Inc.
**Contact:** support@passporttechnologies.com

This privacy policy describes how the Wave Passport mobile app ("the app") handles information when you use it to unlock doors at facilities that use a Passport Technologies CBSM access controller.

---

## What we collect

The app stores and transmits **only the data required to operate as a door key**:

| Data | Where it lives | Why we need it |
|---|---|---|
| Your first name, last name, user number, site number | On your device, AES-256-GCM encrypted via Android EncryptedSharedPreferences | Identifies you to the door reader |
| The user number you send when tapping unlock | Sent over Bluetooth Low Energy to the reader at your facility | The reader checks the number against your facility's access list |
| The same user number, plus a timestamp and grant/deny result | Sent from the reader's bridge to our cloud (Supabase) | Lets the app show "Unlocked" or "Access denied" instead of guessing, and lets your facility's manager see who accessed which door when (the audit trail your facility already maintains) |
| Bluetooth signal strength (RSSI) of the reader | On-device only — never leaves the phone | Drives the proximity indicator |
| Crash diagnostics (only when configured) | Sentry crash-reporting service | Helps us fix crashes; no personal data attached |

We do **not** collect:

- Your location (GPS or otherwise — the BLE permission is declared `neverForLocation`)
- Contacts, photos, microphone, camera, or any other system permission
- Advertising IDs
- Browsing history, app usage analytics, or any "engagement metrics"

## How the data flows

1. You enter your name and user number once, in Settings, when you set up the app.
2. When you tap unlock, the app gates the action behind your phone's biometric (fingerprint or face).
3. After the biometric check, your user number is sent over Bluetooth Low Energy directly to the door reader. Nothing about the unlock leaves your phone over the internet at this step.
4. The door reader's controller (operated by your facility) writes a record of the attempt — granted or denied — into a database hosted at Supabase, on Passport Technologies' behalf. The record contains your user number, the door, and the timestamp.
5. The app reads back that record so you see "Unlocked" or "Access denied" on screen.

## Who sees this data

- **You**, on your device.
- **Your facility's administrators**, via the same audit trail they maintain for any access-control system.
- **Passport Technologies operations**, only as needed for support or to fix bugs.

We do not sell or rent your data. We do not share it with advertisers or marketing partners — there are none.

## Data retention

- Credentials on your device persist until you sign out or uninstall.
- Cloud unlock records (your user number + timestamp + result) are retained per the contract between Passport Technologies and your facility — typically 12 months for compliance, then automatically deleted.

## Your rights

- **Stop using the app**: uninstall it. Your on-device credentials are wiped immediately.
- **Delete cloud history**: contact support@passporttechnologies.com or your facility manager.
- **Access a copy of your data**: email support@passporttechnologies.com.

## Children

Wave Passport is not directed to children under 13. The app is provided to you by your facility, which manages who is granted credentials.

## Security

- Credentials are encrypted on-device using Android's hardware-backed Keystore (AES-256-GCM via EncryptedSharedPreferences).
- All cloud traffic is HTTPS/TLS.
- The cloud database has row-level security enforcing per-site isolation.

## Changes

If we change this policy materially, we'll update the "Effective date" above and post the new version. The version that applies to you is the one in effect when you use the app.

## Contact

Passport Technologies Inc.
support@passporttechnologies.com
