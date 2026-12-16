# StockPilot

StockPilot is a simple Android inventory app for small warehouse teams who need to see what is in stock and where it is stored.

> **Status:** Prototype. Recommended for a controlled workplace pilot, not yet for public release (see [Known Limitations](#known-limitations)).

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Design Approach](#design-approach)
- [Development and Testing](#development-and-testing)
- [Platform Support](#platform-support)
- [SMS Permission and Google Play Policy](#sms-permission-and-google-play-policy)
- [Known Limitations](#known-limitations)
- [Pilot Recommendation](#pilot-recommendation)
- [Getting Started](#getting-started)
- [Author](#author)

## Overview

StockPilot replaces the "spreadsheet shuffle" with a fast, uncluttered tool for tracking parts. It is designed for three groups of users:

- **Associates** who count and move stock
- **Supervisors** who check availability
- **Administrators** who handle training and device setup

## Features

- Private on-device account creation and login
- Inventory grid showing what is on hand at a glance
- Search by item name, SKU, or location
- Item form for adding and editing records
- Quantity adjustment and record removal
- Optional SMS alert when an item reaches zero stock

The core inventory workflow remains fully usable if SMS permission is declined.

## Design Approach

The interface was built around the daily tasks of warehouse users, and only what those tasks require.

- **One job per screen.** Each of the four main screens (login and account creation, inventory grid, item form, zero-stock alert) has a single clear purpose.
- **Fast lookup.** Search by name, SKU, or location gets a user to an item quickly.
- **Non-blocking alerts.** The zero-stock alert is optional and never interrupts the core workflow.

## Development and Testing

The app was built in layers, with each layer verified before the next began:

1. Login and account creation
2. Parts database
3. Inventory grid
4. Add and delete controls
5. SMS alerts

The riskiest feature, SMS, was built last so it sat on a stable foundation.

After each step, the app was run on the Android emulator (Android 15, API 35). Testing incrementally means a failure can be traced to the most recent change, rather than found late across the whole app.

## Platform Support

| Setting | Value |
| --- | --- |
| Minimum supported Android version | Android 8.0 (API 26) |
| Target Android version | Android 16 (API 36) |
| Compile SDK | API 37 |
| Emulator test environment | Android 15 (API 35) |

Google Play requires new apps and updates to target API 36 or higher beginning August 31, 2026. Verify the current [Google Play target API requirements](https://support.google.com/googleplay/android-developer/answer/11926878) before release. Android 17 (API 37) behavior changes and screen layouts should be tested before the target version is raised.

## SMS Permission and Google Play Policy

StockPilot requests only the `SEND_SMS` permission, and only when a user enables zero-stock texts, not at first launch. If the permission is denied, login and all inventory functions remain available.

Google Play restricts direct SMS permissions, generally tying them to default messaging, phone, or assistant roles. Because StockPilot is not a messaging app, its alert may not qualify for a public Play release. Review the current [Google Play SMS permission policy](https://support.google.com/googleplay/android-developer/answer/10208820) before distribution.

**For a public release,** replace direct sending with an in-app notification or a user-initiated message composer, unless Google confirms an eligible exception. A private organizational pilot may use an approved managed distribution channel, subject to the organization's policy review.

## Known Limitations

- **Single-device storage.** Accounts and inventory are stored locally on one device. There is no synchronization between devices.
- **No export or backup.** There is no cloud sharing or export workflow, so data cannot be recovered if a device is lost.
- **No administration tools.** Shared records and account administration are not yet implemented.

These limitations should be stated clearly during user onboarding.

## Pilot Recommendation

Launch first as a controlled workplace pilot with one warehouse team and a limited set of everyday items.

- Assign each pilot user a **dedicated work device** until shared records, backup, and administration are designed.
- Before the pilot, confirm device ownership, how a user hands off a workspace, and how data will be recovered if a device is lost.
- Run the pilot for about two weeks, collecting feedback at the end of each week.
- Expand only after the team can reliably add, find, adjust, and remove items.

**Suggested success measures:** task completion, time to locate an item, inventory corrections, zero-stock events, SMS permission acceptance or denial, and app crashes.

## Getting Started

1. Clone this repository.
2. Open the project in Android Studio.
3. Sync Gradle, then run the app on an emulator or physical device running Android 8.0 (API 26) or later.

## Author

Seven Siojo
