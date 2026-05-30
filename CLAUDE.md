# CLAUDE.md — Trax v4

> Developer context for AI agents and contributors. Read this before touching anything.

---

## What this project is

Trax is a zero-friction iOS expense logger. The user taps a Siri Shortcut, picks a category, enters an amount — logged in under five seconds. v4 is the first version with a web dashboard and cloud sync, built without sacrificing the local-first, no-login ethos of v2.

---

## Version History

| Version | Backend | Status |
|---------|---------|--------|
| v1 | Google Sheets + Firebase + n8n | Deprecated — OAuth complexity, token expiry, backend maintenance |
| v2 | Apple Numbers (local / iCloud) | Deprecated — no web access, no shareable dashboard |
| v2.5 | Scriptable + JSONL → iCloud Drive | Current production — being replaced by this repo |
| **v4** | **JSONL + Apps Script relay + web dashboard** | **This repo** |

v3 was never shipped as a standalone version. The Scriptable + JSONL pattern that emerged from v2 is referred to as v2.5 internally.

---

## Core Principles — Do Not Violate

1. **Local-first**: `iCloudDrive/Trax/log.jsonl` is the source of truth. The app must log offline without degradation. The cloud relay is a mirror, never the master.

2. **Shortcut is input-only**: No compute in the Shortcut beyond building the JSON entry and appending to file. No Scriptable. Native Shortcuts actions only (`Dictionary`, `Format Date`, `Append to File`). Maintenance pain in previous versions came from Scriptable updates breaking compute logic — eliminate the dependency entirely.

3. **Event-sourced JSONL**: Entries are never mutated in place. Corrections are new appended entries with `version+1`. Deletions are tombstones (`"deleted": true`). The file is strictly append-only. Compaction (fold by `id`, keep max `version`) happens at read time in the relay — never client-side.

4. **Platform-agnostic output**: The relay's job ends at: JSONL → compacted flat table → Google Sheet → CSV/XLSX. Users export to any spreadsheet app from there. Do not couple the output to Google Sheets specifically.

5. **One-click install**: The Shortcut is the install surface. No secondary iOS automations that require manual configuration — these cannot be shared via an iCloud link and break the one-click contract. Sync lives inside the logging Shortcut, not a separate automation.

---

## Transaction Schema

```json
{
  "id": "20260513114728524",
  "created_at": "2026-05-13T06:17:28.523Z",
  "updated_at": "2026-05-13T06:17:28.523Z",
  "amount": 480.00,
  "category": "Food & Dining",
  "note": "optional free text",
  "deleted": false,
  "version": 1
}
```

### Field rules

| Field | Type | Rule |
|-------|------|------|
| `id` | string | Local-time millisecond timestamp. Single-device safe. If multi-device is ever added, append a short device suffix — e.g., `20260513114728524-a1`. Do not change format retroactively. |
| `version` | integer | Starts at 1. Increments on every correction. Last-write-wins: keep max `version` per `id` at compaction. |
| `deleted` | boolean | Soft-delete tombstone. Set to `true` to delete. Never hard-delete from JSONL. |
| `created_at` | ISO 8601 UTC | Set once at creation, never changed. |
| `updated_at` | ISO 8601 UTC | Updated on every new version entry. |
| `amount` | number | Decimal. No currency symbol. Currency is implicit (user-configured in relay). |
| `category` | string | Must exactly match one of the fixed category list below. Case-sensitive. |
| `note` | string | Optional. Empty string `""` if not provided — do not omit the field. |

### Compaction algorithm (relay responsibility)

```
given entries: array of all JSONL lines
  group by id
  for each group: keep the entry with max(version)
  filter out where deleted == true
  result: flat table of live transactions
```

---

## Architecture

```
iOS Shortcut (native actions only)
  │
  ├──[instant, offline]──► iCloudDrive/Trax/log.jsonl   ← source of truth
  │
  └──[if online, same run]──► POST delta to relay URL
                                      │
                              Google Apps Script (free)
                                      │
                              ├── doPost: upsert by id+version (idempotent)
                              ├── doGet:  serve dashboard HTML
                              └── Sheet:  compacted flat table
                                              │
                                         CSV / XLSX export
                                         → any spreadsheet app
```

### Shortcut flow (pseudocode)

```
# First run only (check if iCloudDrive/Trax/uuid.txt exists)
if not exists "iCloudDrive/Trax/uuid.txt":
  create folder "iCloudDrive/Trax/"
  generate UUID → save to "iCloudDrive/Trax/uuid.txt"

# Every run
read uuid from "iCloudDrive/Trax/uuid.txt"
id = format(current date, "YYYYMMddHHmmssSS")
category = choose from menu
amount = ask for input (number)
note = ask for input (text, optional — allow skip)

entry = Dictionary:
  id         → id
  created_at → current date (ISO 8601 UTC)
  updated_at → current date (ISO 8601 UTC)
  amount     → amount
  category   → category
  note       → note (or "")
  deleted    → false
  version    → 1

append (entry as JSON + newline) to "iCloudDrive/Trax/log.jsonl"

if network available:
  read all lines from log.jsonl added since last sync watermark
  POST { uuid, lines: [...] } to RELAY_URL
  update sync watermark
```

The sync watermark can be stored as a line count or last-synced timestamp in `iCloudDrive/Trax/meta.json`.

---

## Three-Track Model

| Track | User | Setup | Data location | Revenue |
|-------|------|-------|---------------|---------|
| **1. Hosted** | General users | Zero — relay URL baked into Shortcut | Our Apps Script + our Sheet namespace | Free |
| **2. Self-host** | Power users | Deploy own Apps Script, paste URL into Shortcut | Their own Google account | Free |
| **3. Waitlist** | Data-ownership focused | Email capture — no product yet | TBD (CloudKit if funded) | Future |

Track 2 guide lives in `/self-host/README.md`.
Track 3 is a GitHub Discussion + waitlist form link — not built until Track 1 validates demand.

---

## Stack Decisions (with rationale)

**Relay: Google Apps Script** (not Cloudflare Workers)
- Free at personal/early scale
- The Sheet itself IS the spreadsheet sync — no separate export step
- Idempotent `doPost` (upsert by id+version) is trivial to implement
- Migrate to Workers only if Apps Script quota becomes real (20k executions/day per account)

**No Scriptable**
- Removed entirely. Scriptable updates broke compute logic in v2.5.
- All on-device work uses native Shortcuts actions only — these are Apple-maintained and stable.

**No native iOS app (Phase 1)**
- $99/year Apple Developer Program is the gate. Not justified at zero users.
- App Intents (true Siri integration) require native app — deferred to Phase 2.
- Siri in Phase 1: "Hey Siri, run Trax" triggers any installed Shortcut natively — no App Intents needed.

**No PWA as install surface**
- iOS PWA install requires 4–5 steps in Safari. Violates one-click contract.
- Dashboard is a URL users bookmark or share — not an installable artifact.
- Revisit if Apple improves PWA install UX or if App Store distribution is unlocked.

**No CloudKit (Phase 1)**
- Requires $99 Apple Developer Program.
- CloudKit private DB would be the ideal ownership backend (data in user's own iCloud, genuine ownership).
- Revisit in Phase 2 if Kickstarter / crowdfund covers the dev account cost.
- Do not promise CloudKit on any public-facing page until the Shortcut→CloudKit write path is tested and proven.

**No Kickstarter before waitlist**
- Track 3 waitlist is a GitHub Discussion + a one-field form.
- Only build a funding mechanism if the waitlist reaches a number that justifies it.
- A failed Kickstarter is a reputational cost; a waitlist is free signal.

---

## Categories (fixed list)

Must match the Shortcut picker exactly — case-sensitive string comparison in the relay.

```
Food & Dining
Transport
Shopping
Entertainment
Bills & Utilities
Health
Other
```

**Never rename or reorder** without updating: Shortcut picker + relay compaction logic simultaneously.

---

## What NOT to Build (scope guard)

- No compute in the Shortcut beyond JSON building + file append
- No Scriptable dependency anywhere
- No native iOS app until Phase 2
- No login or authentication flows in Phase 1 (UUID is the identity)
- No two relay backends simultaneously — Apps Script OR Workers, never both
- No bidirectional sync — JSONL is append-only, corrections go forward
- No Kickstarter until waitlist validates demand
- No hardcoded financial data or personally identifying information in any relay log

---

## File Locations

```
iCloudDrive/Trax/
  ├── log.jsonl     ← source of truth, append-only, never delete
  ├── uuid.txt      ← device identifier, written once on first run
  └── meta.json     ← sync watermark (last-synced line count or timestamp)
```

---

## Phase 2 Unlocks (after $99 Apple Developer Program)

- Native app shell — Capacitor preferred over Expo (less opinionated, thinner)
- App Intents — true Siri integration without "Hey Siri, run Trax" verbosity
- CloudKit private database — genuine per-user data ownership, no relay needed
- TestFlight / App Store distribution
- Push notifications for budget alerts

---

## Repo Structure

```
Trax-core/
├── shortcut/        Shortcut spec + iCloud download link
├── relay/           Google Apps Script source (doPost + doGet + dashboard)
├── self-host/       Self-hosting guide for power users (Track 2)
└── docs/            Architecture diagrams, decision log
```
