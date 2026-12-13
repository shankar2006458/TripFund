# TripFund — README

A clean, offline-first trip money manager. Track every rupee your group spends across contributors, wallets, and payment methods — no accounts, no cloud, no tracking.

---

## What it does

TripFund solves the "who paid what and whose money is left" problem on a group trip.

- **Wallets** — one per person (or savings) who contributed money for the trip
- **Expenses** — logged with category, payment method, and per-wallet breakdown (single / split / auto priority)
- **Refunds** — attach money back to specific expenses without breaking totals
- **Returns** — send leftover money back to contributors at the end
- **Transfers** — move money between wallets without counting as spending
- **Reports** — category breakdown, daily spending, person-wise summary, final settlement, PDF export

Everything is stored in **IndexedDB** on your device. Install it as a PWA and use it fully offline.

---

## Features

### Wallets
- Add one source per contributor with initial amount
- Named per person ("Father", "Uncle", "Savings")
- **Distribution bar** shows how money is spread across sources
- Click any wallet to see its transactions, health status, and per-wallet filters

### Add Expense
- **Category is required** (Hotel / Food / Transport / Fuel / Tickets / Shopping / Snacks / Activities / Other)
- **Money source is required** — pick single, split, or auto-priority
- **Payment method is required** — Cash / UPI / Card / Bank
- **Description is required**
- Quick amount chips from your recent expenses
- Duplicate detection (same amount + category + wallet within 30 min)
- Leave-with-unsaved-changes prompt

### Auto-split by priority
Turn on **Auto** mode in Settings → reorder wallets by priority. Every new expense then drains from the top wallet first, then the next, etc.

### Refunds
- Refund is capped at remaining amount — no over-refunds
- Tracks full vs partial refund status
- Reopens the source expense after save

### Reports
- **Health badge** — On track / Watch out / Critical
- **Highlights** — top category, top day, largest expense
- **Person-wise** — who contributed, who spent, who has money left
- **Category breakdown** — donut chart + list with counts
- **Daily spending** — bar chart with peak day highlighted
- **Payment methods** — cash vs UPI vs card vs bank split
- **Final settlement** — sorted, shows exactly who gets what back
- **PDF export** — branded, multi-page, print-ready

### Data management
- **Export backup** — download all trips/wallets/transactions as JSON
- **Import backup** — restore from JSON (replaces current data)
- **Clear all data** — full wipe with confirmation

### PWA
- Installable on Android, iOS, desktop
- Works fully offline after first load
- Install prompt banner with platform-specific instructions

---

## Data & privacy

- **100% local.** Everything is stored in IndexedDB on your device.
- **No accounts, no sync, no analytics.**
- **No network requests after first load** — works in airplane mode.
- **Export regularly.** The browser can clear IndexedDB if storage pressure is high or if you clear site data.

---

## License

Personal project. Use it, modify it, share it. Attribution appreciated but not required.

---

**Developed By ~ Shankar Prasad Pyke**
