---
layout: default
title: Privacy Policy · MyTheme Trip
permalink: /privacy/
---

# Privacy Policy

_Last updated: 2026-05-28._

This Privacy Policy explains what data MyTheme Trip (the "app") collects, why, and what your rights are. We're committed to collecting only what's necessary to run the app and to protecting that data.

## Who we are

**Data controller:** Fabio Vanderlinden (operating MyTheme Trip as a personal project).
**Contact for privacy requests:** [developer@vanderlinden.online](mailto:developer@vanderlinden.online).

## What data we collect

We collect two categories of data:

**Always — including in Guest mode:**

- A randomly generated device identifier (UUID) created on your first use of the in-queue stopwatch. It is local to your install and not linked to you personally.
- Trip preferences you set in the app (selected park, visit dates, thrill level, accessibility needs, must-do rides).
- Results from the in-app arcade games you play (best score, play count, total time played, per game).
- In-queue stopwatch timings you submit to the community wait-time dataset (ride, start/end times, reported posted wait at both ends).
- Standard crash and diagnostic data collected by Apple's frameworks; we receive this only in aggregate from App Store Connect.

**Only if you sign in with Apple:**

- The display name you optionally share with us via Sign in with Apple (it persists from your first sign-in).
- The email address Apple provides — this may be Apple's private-relay address (e.g., `xyz@privaterelay.appleid.com`), and we treat it as such.
- The stable Apple user identifier (the `sub` claim) which uniquely identifies you to us across sign-ins.

We do **not** collect: location data, contacts, photos, social-graph information, advertising IDs, or any data not listed above.

## Why we collect it

- **App functionality.** Preferences power your trip plan; arcade scores power your personal stats.
- **Cross-device sync.** When you sign in, the data above syncs across your devices so signing in on a new iPad gives you the same plan you had on iPhone.
- **Community wait-time accuracy.** Anonymous stopwatch submissions feed a community dataset that improves wait-time estimates for everyone.

We do **not** use your data for advertising, profiling, automated decision-making, or sale to third parties.

## Legal basis (GDPR)

- **Consent** (Article 6(1)(a)) — sign-in data, processed only after you choose Sign in with Apple.
- **Legitimate interest** (Article 6(1)(f)) — Guest-mode app functionality and the anonymous community wait-time dataset.

## Where your data lives

Data is stored with Supabase (operating the Supabase platform) in their West EU region. Connections are TLS-encrypted in transit; data is encrypted at rest.

## How long we keep it

- **Community wait-time submissions:** the public dataset only exposes submissions from the past 30 days. The underlying rows are retained beyond that period but are not accessible to other users.
- **Your account data** (preferences, arcade stats, attributed wait submissions): kept until you delete your account from the Profile tab.
- **Anonymous wait submissions made in Guest mode:** kept indefinitely in their anonymized form (no `device_id` exposed in the public view).

## Your rights (GDPR Articles 15–22)

You have the right to:

- **Access** the data we hold on you.
- **Correct** inaccurate data.
- **Delete** your account and associated data (tap *Profile → Delete account*; the data is deleted server-side and your Apple Sign-In is revoked).
- **Receive** your data in a portable format.
- **Object** to processing based on legitimate interest.

To exercise any of these rights, email [developer@vanderlinden.online](mailto:developer@vanderlinden.online).

## Sharing

We use Supabase as a data processor under a Data Processing Agreement. No other third party receives your personal data.

## Children

The app is not directed at children under 13 and we do not knowingly collect personal data from them. If you believe a child has provided us data, please email us and we will delete it.

## Changes to this policy

We will update the date at the top of this page when we change anything material. Significant changes (new categories of data, new processors) will be announced in the app before they take effect.

## Contact

For any privacy question: [developer@vanderlinden.online](mailto:developer@vanderlinden.online).
