# TalentZök app icons

Tile icons for the TalentZök App Launcher (Cloudflare Access). This repo is **public** on purpose so the launcher can load the images, so it must only ever hold icons. No code, no data, no secrets.

| Tile | Icon |
|---|---|
| Performance Scorecard | `icons/performance-scorecard.png` |
| Daily Activity | `icons/daily-activity.png` |
| Performance Review | `icons/performance-review.png` |
| Commission Calculator | `icons/commission-calculator.png` |
| Candidate Submittals | `icons/candidate-submittals.png` |
| Email Studio | `icons/email-studio.png` |
| Contracts (Create + Review) | `icons/contracts.png` (`contract-review.png` is the earlier tile, kept) |
| Letterheads | `icons/letterheads.png` |
| Marketing Studio | `icons/marketing-studio.png` |
| Market Analysis Reports | `icons/market-reports.png` |
| Sales Support Portal | `icons/sales-support-portal.png` |
| Zökboard | `icons/zokboard.png` |

Each Access application's `logo_url` points at `https://raw.githubusercontent.com/TalentZok-Automation-Team/app-icons/main/icons/<name>.png`. Sources are in `src/` (256×256 SVG, TalentZök orange `#E87722`, white 24-unit line glyphs). To change an icon, edit its SVG, export a 256×256 PNG with the same name, and push. The tile updates on its own.
