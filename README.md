# CBRT Flight Analyzer (web version)

**Open it here:** https://hypenige.github.io/cbrt-flight-analyzer-web/

The Christian Brothers Rocketry Team's flight analyzer for ARC 2027, as a web page. Open the link in Chrome or Edge to download flights from a PerfectFlite Pnut altimeter, score them, see the graphs and next-flight advice, and keep the team flight log.

Use this link on school computers: they block HTML files saved on the computer, but not this page.

- `index.html` is the whole app. It is built from the main CBRT Flight Analyzer repository and copied here; don't edit it here.
- **Team log:** the team's flights are kept online in a free Supabase database, so every computer shows the same log. Anyone can see it; team members click **Team log** (top right), make an account and join with an invite code from a teammate. The log also stays on each computer, so the app works offline.
- `.github/workflows/keep-awake.yml` reads the team log every 3 days so the free database doesn't pause.

## Font

The page uses the computer's own Tahoma, or else a copy of the Wine project's free Tahoma clone embedded in `index.html`. That clone is under the GNU LGPL 2.1 or later: see [fonts/wine-tahoma-README.txt](fonts/wine-tahoma-README.txt) and [fonts/wine-tahoma-LGPL-2.1.txt](fonts/wine-tahoma-LGPL-2.1.txt).
