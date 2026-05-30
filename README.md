# Trax

**Zero-friction iOS expense tracking. Tap. Pick. Done. Five seconds.**

Your data lives in your iCloud Drive first — synced to a spreadsheet you own, viewable from any browser. No account. No app to install. One tap to start.

---

## How it works

```
You tap the Shortcut
  → pick a category
  → enter an amount
  → logged instantly (works offline)
  → syncs to your spreadsheet when online
```

That's it. Under five seconds. No login. No setup wizard.

---

## Install

> **One tap → [Add to Shortcuts](#)**
>
> *Link goes here once the Shortcut is published*

Requires iOS 16+. The Shortcut sets itself up on first run — creates a folder in your iCloud Drive and generates your device ID. No further configuration needed.

### First run

The Shortcut will ask for:
1. A category (from the built-in list)
2. An amount

It then creates `iCloudDrive/Trax/log.jsonl` and writes your first entry. You're done.

---

## Your data

Every expense is written locally to `iCloudDrive/Trax/log.jsonl` **before** anything else happens. The file is yours. If you delete the app, uninstall the Shortcut, or go offline for a month — your data is still there, readable as plain text.

When you're online, new entries sync automatically to your personal spreadsheet. You can export it as CSV or XLSX at any time and open it in Numbers, Excel, or any other app.

---

## Categories

```
Food & Dining  ·  Transport  ·  Shopping  ·  Entertainment
Bills & Utilities  ·  Health  ·  Other
```

---

## Three ways to use Trax

### Track 1 — Hosted (recommended for most users)

We host the sync relay. Your Shortcut comes pre-configured with our endpoint. Your expenses sync to a Google Sheet namespaced to your device UUID. You get a dashboard URL to bookmark.

**What we see:** Your UUID (a random string), category, amount, and note. We do not see your name, email, or any identifying information. See [Privacy](#privacy).

No setup beyond the one-tap Shortcut install.

---

### Track 2 — Self-host (for power users)

Run your own relay. Your data never leaves your own Google account.

See [`/self-host/README.md`](./self-host/README.md) for the full guide. You'll need:
- A Google account
- ~15 minutes to deploy an Apps Script

Once deployed, paste your relay URL into the Shortcut's configuration step. Everything else is identical.

---

### Track 3 — True ownership (waitlist)

If you want your data stored in your own iCloud (not Google), with no relay at all — that requires a native iOS app using CloudKit. We're exploring this.

**[Join the waitlist →](#)** (GitHub Discussion)

If there's enough interest, we'll fund the Apple Developer account via crowdfunding and ship a native version. Self-hosters will always have a free path regardless.

---

## Dashboard

Once synced, your data is accessible at a personal URL:

```
https://trax.app/d/[your-uuid]
```

The dashboard shows:
- Spending by category (this month)
- Daily totals
- Recent entries with edit/delete
- Export to CSV / XLSX

The dashboard is a URL — no separate install. Bookmark it, share it, open it from any device.

---

## Correcting an entry

Every logged entry has a UUID. If you log the wrong amount:

1. Open your dashboard
2. Find the entry
3. Tap Edit → correct the amount → Save

The correction is written as a new event in your `log.jsonl` with `version+1`. The original entry is never deleted — you have a full audit trail.

---

## Privacy

- Your `log.jsonl` lives in **your iCloud Drive**. Apple's iCloud privacy policy governs it, not ours.
- The hosted relay receives: your device UUID, category, amount, note. **Nothing else.**
- We do not log, aggregate, sell, or analyse your spending data.
- We do not know who you are. Your UUID is a random string with no link to your identity.
- You can revoke sync at any time by removing the relay URL from the Shortcut. Your local file is unaffected.
- Full privacy policy: [`/docs/privacy.md`](./docs/privacy.md)

---

## Repo structure

```
Trax-core/
├── shortcut/        Shortcut spec + iCloud download link
├── relay/           Google Apps Script source (sync relay + dashboard)
├── self-host/       Step-by-step self-hosting guide
└── docs/            Architecture, privacy policy, decision log
```

---

## Contributing

Trax is open source. Issues and PRs welcome.

For architectural decisions and developer context, read [`CLAUDE.md`](./CLAUDE.md) first — it documents every design decision made so far and what is explicitly out of scope.

---

## Status

| Component | Status |
|-----------|--------|
| Shortcut (v4) | In development |
| Apps Script relay | In development |
| Dashboard UI | In development |
| Self-host guide | In development |
| Native app (Phase 2) | Waitlist |

---

*Built for people who want to track spending without thinking about it.*
