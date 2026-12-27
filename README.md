# Lift Command Center

## Why this page exists

I started weightlifting as a beginner, and two things were confusing at the same time:
knowing what my actual max is (and what weight I should be working at), and figuring out
which plates to put on the bar to reach that number. This dashboard answers both in one
glance, so I can study the plate loading before going to the gym, or look it up quickly
while standing at the rack.

## What it shows

- Bench press, deadlift and squat: the heaviest completed set (treated as RPE 10) and
  the recommended RPE 7 working weight for the day.
- The exact plates per side for each of those weights, in kg and lb, so the
  recommendation is a load you can physically build on the bar.
- Session history per lift, plus accessory work tracked for reference.

Working weights snap to 5 kg steps (RPE 9 / 8 / 7 / 6 ladder) so the bar is easy to load.
Standard bar: 20 kg / 44 lb.

## How it works

- `index.html` is the live dashboard. It reads the log from a published Google Sheet
  (fed by the Gemini logging chat) on every page load - no server, no login, no
  hardcoded data.
- `staging.html` is the staging copy. It is the same file as `index.html` except for
  one line: `const STAGING = true`, which turns on the DEV banner and the DEV pill.
  Open it at `https://<your-username>.github.io/<repo-name>/staging.html` to try
  changes before they go into `index.html`.
- You can also preview the staging banner on any copy of the page by adding `?dev=1`
  to the URL, e.g. `https://<your-username>.github.io/<repo-name>/index.html?dev=1`.
- If the sheet link fails, the page shows an error instead of stale numbers.

## Files

| File | Purpose |
|---|---|
| `index.html` | The live hosted dashboard |
| `staging.html` | Staging copy, identical except the `STAGING` flag |
| `dashboard.html` | Optional redirect to `staging.html` for old links; safe to delete |
| `assets/` | Logo/favicon and the three lift illustrations |
| `README.md` | This file |

## Make it your own

1. Copy the two `.html` files and the `assets/` folder into the root of your own
   GitHub repository, then enable GitHub Pages for that repository.
2. Open the `CONFIG` block at the top of the script (the first lines after `<script>`)
   and change:
   - `SHEET_CSV` - your Google Sheet, published to the web as CSV
     (File > Share > Publish to the web > CSV).
   - `LOG_URL` - the link the "Log a session" button opens (the Gemini chat used to
     record sessions).
   - `bar` - your bar weight in kg and lb.
   - `plates` - the plates you have, per side. The smallest plate must divide evenly
     into every other plate (e.g. 25, 20, 10, 5, 2.5, 1, 0.5).
   - `lifts` - the main lifts you track. `name` must match what you type in the Lift
     column of the sheet; `aliases` are other spellings it accepts. `img` is the
     illustration in `assets/`.
   - `SNAP_STEP` - the increment recommendations are rounded to (5 by default).
   - `VERSION` - the label shown on the badge in the header.
3. Keep the sheet published to the web. Sessions logged through the Gemini chat show
   up on the next page load.

## Notes on the numbers

- A session's heaviest completed set is that lift's RPE 10; there is no separate 1RM test.
- The RPE 7 target is 80% of that max, rounded to the nearest `SNAP_STEP`, and the
  other RPE levels step up/down from it in the same increment, capped at your max.
- kg figures are the actual loadable weight. lb figures shown as a headline are the
  true conversion (1 kg = 2.20462262 lb); the lb plate diagrams use the closest weight
  that loads on standard lb plates, and say so when they differ.
- Half-plates (1 kg, 0.5 kg) are included, so a logged 91 kg is shown as 91 kg rather
  than rounding down to 90 kg.
