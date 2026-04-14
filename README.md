# workout-tracker

Workout logger with automatic PR detection, estimated 1RM tracking, and progress charts. No account, no server — data lives in your browser via localStorage.

**Live demo:** https://owen-alderson.github.io/workout-tracker

## Features

| Tab | What it does |
|---|---|
| **Log** | Add exercises with sets × reps × weight. Auto-detects new personal records on save. |
| **History** | All past entries grouped by date. Filter by exercise. Delete any entry. |
| **PRs** | Personal record board — best set per exercise + estimated 1RM (Epley formula). Total stats. |
| **Progress** | Line chart of estimated 1RM, max weight, or total volume over time for any exercise. |

## How PR detection works

When you save an entry, each set is compared against your previous best for that rep count and exercise. If you beat it, you get a 🏆 badge on the entry and an alert.

## 1RM estimation

Uses the **Epley formula**: `weight × (1 + reps / 30)`. Automatically calculated from your best set per exercise — useful for comparing progress across different rep ranges.

## Run locally

```bash
git clone https://github.com/owen-alderson/workout-tracker.git
cd workout-tracker
open index.html
```

No install needed — just open in a browser. Data is saved to `localStorage` and persists between sessions.
