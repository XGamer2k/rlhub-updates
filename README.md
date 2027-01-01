# RL Hub for Android

[Download the latest RL Hub installer](https://github.com/XGamer2k/rlhub-updates/releases/latest).

Already have RL Hub? Open **Settings > App updates > Check for updates**, download, then confirm Android's installation prompt. Keep the existing app installed to preserve its settings.

## v1.4.2 — Rocket League Twitch Drops

RL Hub can now scan for Rocket League Twitch Drops on your phone and suggest a live channel. No PC or service key is needed for the scanner.

1. Open **Home → Twitch Drops → Background audio**. Enable notifications for campaign alerts.
2. Tap **Watch** to open the suggested channel in the official Twitch app. If there’s no Rocket League campaign, **Test another game** lets you try the feature without alerts for that game.
3. In Twitch, set **Background Audio** to **Always** and turn on **Audio Only**. Confirm playback before you lock your phone.

**What works with the screen off**

RL Hub can keep checking for campaigns, and Twitch can keep playing a stream you started. Starting a new stream still takes a tap. Check **Drops Inventory** in Twitch to confirm progress and claim rewards. Channel eligibility and progress are up to Twitch.

The scanner uses the [TTV Alerts catalogue](https://ttv-alerts.com/api.md). Background scans are on by default and can be switched off on the same screen. The feed allows one check every 15 minutes per network address. Android can delay checks, so short campaigns may be missed.

## v1.3.0 — Custom rank previews

Open **Accounts**, expand a card and tap **Customise preview**. Choose any three modes in order, such as **2v2 · Tournament · Dropshot**. Picking a mode already on the card swaps the two positions. Tap **Save** for that account or tick **Apply to all** first to update every current account.

Choices stay on this device through rank refreshes. Missing ranks show a dash. **Reset to defaults** restores 1v1, 2v2 and 3v3. The full rank list and Home stay unchanged.

## v1.2.2 — Pentathlon round order

Open **Tournaments → Show mode rotation**. The first mode now appears at the top and the final mode at the bottom. The app numbers the rounds and uses the sequence for that event, including new lineups and Second Chance.

## v1.2.1 — Tracker profile links

Saved short Tracker links now open through the complete Rocket League profile route. In **Accounts > Edit account**, leave the optional Tracker URL blank to use your saved Epic display name or SteamID64, or paste a full Epic, Steam, PlayStation or Xbox profile link. A preview shows the resolved link and malformed explicit links are flagged before saving. The Epic Account ID for ranks and replays remains separate from the display name used by the Tracker website.

The personalised Home, tracked Shop offers, persistent notification inbox, tournament details and wireless updater from v1.2.0 remain available. Tracker's own outages and missing profiles remain outside RL Hub's control.

Shop tracking and public feeds need no collector key. Background checks depend on Android's battery, sleep and network restrictions. Private rank and detailed tournament services require separately authorised access; invited testers use their own limited trial Service API keys.

Share the APK or public release link with friends. Keep owner service/worker keys, project ZIPs, signing keys and browser sessions private.

This repository distributes installers, update metadata and release details. App source and private server credentials are not distributed here. Android 9 or newer is required. RL Hub is an unofficial companion and is not affiliated with Psyonix or Epic Games.

[Third-party notices](THIRD_PARTY_NOTICES.md) · [Release notes](RELEASE-NOTES.txt)
