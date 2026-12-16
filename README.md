# Tavern Inn

Tavern Inn is a permissionless daily check-in inn for Gno.land, live on the Onyx testnet. Choose a drink, leave a short toast, and visit on consecutive UTC days to build a streak and earn Keeper Titles. Once you have checked in, you can raise a glass to another registered regular. A companion realm, Tavern Quests, awards weekly Quest Points to regulars who checked in that week. Inn Points, Hospitality, and Quest Points are reputation scores. Neither realm has an owner, payment flows, or custody features.

## Live on Onyx

- **The Hearth** (check-ins, feed, profiles): https://onyx.testnets.gno.land/r/g1thgwltykmpr78l0z2kara986npnrwm34x5ep3n/tavern_inn
- **How to join** (transaction guide): https://onyx.testnets.gno.land/r/g1thgwltykmpr78l0z2kara986npnrwm34x5ep3n/tavern_inn:guide
- **Leaderboard**: https://onyx.testnets.gno.land/r/g1thgwltykmpr78l0z2kara986npnrwm34x5ep3n/tavern_inn:leaderboard
- **Tavern Quests** (weekly companion realm): https://onyx.testnets.gno.land/r/g1thgwltykmpr78l0z2kara986npnrwm34x5ep3n/tavern_quests
- Smoke realm (deployment probe): https://onyx.testnets.gno.land/r/g1thgwltykmpr78l0z2kara986npnrwm34x5ep3n/tavern_smoke
- **Demo video**: https://youtu.be/yFvIEr9LcaA

The demo wallets have checked in daily since 2026-12-06, earning the 7-day Hearthkeeper title and claiming weekly quests at the 20-point tier on Onyx (live check-ins continue at the Hearth link above).

## How to play

Call `CheckIn(drink, note)` once per UTC day on `tavern_inn`. Choose `ale`, `mead`, `cider`, `tea`, or `coffee`. An empty toast is allowed; a toast can contain up to 120 safe characters and 240 bytes.

After checking in, call `SetNickname(name)` to set a display name of 1–24 safe characters. Call `RaiseGlass(target, note)` to cheer another registered regular at most once per UTC day. Then call `ClaimWeekly()` on `tavern_quests` once per UTC week to claim Quest Points scaled by your active streak.

| Action | Change |
| --- | --- |
| Check in | Gain 10 Inn Points plus your new streak, up to 14 bonus points. The first check-in is worth 11. |
| Raise a glass | The recipient gains 2 Inn Points and 1 Hospitality point. Both profiles record the cheer. |
| Claim weekly quest | Gain 10 Quest Points, 15 with a streak of 3+, 20 with a streak of 7+. |
| Miss a UTC day | The active streak expires after a full missed day. Your next check-in starts a new streak at 1, and your best streak and title persist. |

| Best streak | Keeper Title |
| ---: | --- |
| 1 | Wayfarer |
| 3 | Regular |
| 7 | Hearthkeeper |
| 14 | Tavern Legend |
| 30 | Immortal Patron |

See [`tavern_inn/README.md`](tavern_inn/README.md) and [`tavern_quests/README.md`](tavern_quests/README.md) for command-line examples and details. All mutators require direct wallet calls with zero attached coins; network transaction fees can still apply.

## Architecture

- `tavern_inn` stores profiles in an address-keyed AVL tree, keeps a 50-entry ring-buffer activity feed, and maintains three bounded Top-20 leaderboard caches (Inn Points, Best Streak, Hospitality) with deterministic tie-breaking. State is unexported; other realms read reputation through a public API: `GetRegular` (value copy), `EffectiveStreak`, `TitleOf`, `IsRegular`, `Stats`.
- `tavern_quests` is a separate companion realm that imports `tavern_inn` read-only. It verifies eligibility (registered, active streak, checked in this UTC week) entirely from that public API, so the v1 realm never changes. Quest profiles, a 50-entry claims ring, and a Top-20 quest leaderboard mirror the inn's storage patterns.
- Every mutator authenticates the previous realm of its crossing call (`cur.Previous().IsUserCall()`) and rejects a nonzero transaction coin envelope before any state write. Text is validated on write and Markdown-escaped on read.
- `tavern_smoke` is a minimal counter realm used as a deployment probe for the same crossing syntax and gnoweb rendering.

## Tests

Each realm ships with a `gno test` suite (Gno v1.8.1) that drives the production entrypoints with multiple callers and exact block timestamps: streak and title progression, cheer rules, weekly claim tiers and rollover, guard rejections (cross-realm calls, attached coins), bounded storage, and render routes including nickname escaping. The quests suite seeds the real `tavern_inn` realm through its cross-realm import.

## Retention roadmap

- **Already live:** weekly quests in the `tavern_quests` companion realm (above), reading Tavern Inn's public API with no escrow.
- **Three months:** seasonal quest rotations; track return visits via check-ins, title milestones, and weekly claims.
- **Six months:** repeat-participation tracking across seasons, still without changing the v1 realm.
