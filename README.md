# Ledger — Personal Expense Tracker

A clean, fully-functional personal expense tracker built as a single-file web app.

## How to Run

No installation required. Just open the file in any modern browser:

```bash
# Option 1: Open directly
open index.html

# Option 2: Serve locally (avoids any browser file:// quirks)
python3 -m http.server 8080
# Then visit http://localhost:8080
```

That's it. No Node, no npm, no build step.

---

## Stack & Tradeoffs

| Layer | Choice | Why |
|---|---|---|
| Frontend | Plain HTML + CSS + Vanilla JS | Zero dependencies, instant load, no build toolchain needed |
| Storage | `localStorage` | No backend required; data persists across sessions in the browser |
| Fonts | Google Fonts (Playfair Display + IBM Plex) | Loaded via CDN; graceful fallback if offline |
| Framework | None | Overkill for a scoped single-user app |

**Why no backend?**  
The spec says "runs locally, no deployment required." A JSON-file-backed Node/Python server would work too, but `localStorage` gives you the same persistence with zero setup friction. The tradeoff: data is browser-bound (not portable across machines without export).

---

## What's Done

- ✅ Add expense — Title, Amount, Category, Date (defaults to today), optional Note
- ✅ List all expenses — sorted by date (most recent first), all fields shown
- ✅ Edit any expense — full edit modal with validation
- ✅ Delete any expense — with confirmation dialog
- ✅ Monthly summary — total spent, transaction count, daily average, top category
- ✅ Category breakdown — visual bar chart + per-category totals + item counts
- ✅ Top 5 expenses of the month
- ✅ Month navigator — browse any past/future month
- ✅ Filter by category, date range (from/to), and title (partial text match)
- ✅ Pagination — 15 items per page
- ✅ Input validation — all required fields checked, amounts validated
- ✅ Empty states — meaningful messages when no data or no filter matches
- ✅ Toast notifications — feedback on add/edit/delete
- ✅ Responsive layout — works on mobile (columns collapse, table columns hide)

## What's Skipped (and Why)

- **Export / Import** — Not in the spec; easy to add (JSON.stringify the array)
- **Multi-currency** — Explicitly excluded by the spec; currency symbol is ₹ (Indian Rupee) matching locale; trivial to change
- **Authentication** — Explicitly excluded by spec
- **Charts (pie/line)** — Opted for inline bar visualization to keep zero-dependency; a recharts/chart.js version would be a quick swap
- **Recurring expenses** — Out of scope
- **Budget limits** — Out of scope

## Known Rough Edges

- `localStorage` has a ~5MB browser limit — more than enough for years of expenses, but worth noting
- Data is not synced across browsers/devices
- If you clear browser site data, expenses are lost (no backup prompt)
- Date input uses the browser's native date picker, which looks different across OS/browser combos
