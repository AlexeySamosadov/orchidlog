# 🌸 OrchidLog

A free, private **orchid collection care log** for enthusiasts — track watering, fertilizing, repotting, blooms and pests for every plant in your collection. 100% client-side, works offline, no account.

**Live:** https://alexeysamosadov.github.io/orchidlog/

## Features

- Track multiple orchids (name, genus/type, optional acquired date).
- Dated entries per plant: Watered, Fertilized, Repotted, Bloom (spike / flowering / finished), Pest/disease treatment, Light/location, General note.
- Per-plant history (newest first); cards show last watered (days ago), last fertilized, current bloom status.
- Per-plant "water every N days" reminder — overdue plants are flagged on the home screen.
- Everything stored in `localStorage` on your device. No cloud, no tracking.

### Free vs Pro

**Free** (forever): unlimited plants, all logging, full history, watering reminders.

**Pro** (one-time **9 USDC** on Base): CSV export, bloom-history timeline, multi-plant care calendar.

## Getting a Pro license

1. Open the app → **Pro**.
2. Pay 9 USDC (USDC on Base) to the wallet shown.
3. Paste your transaction hash + email → **Get my key**. This opens a pre-filled GitHub issue.
4. A bot verifies the on-chain payment and replies with a signed license key automatically.
5. Open **Pro → Have a key?** and paste it.

Licenses are offline ECDSA (P-256) tokens verified in your browser against an embedded public key — they keep working with no server.

## Tech

Single self-contained `index.html`, vanilla JS, no build step, no dependencies.

---

Made for the orchid community. Issues and ideas welcome.
