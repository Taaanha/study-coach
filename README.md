# Study Coach

A phone app (installable web app) for the 6-month ML / Data Science / CV + Neuroscience + Cybersecurity roadmap.

## Put it on your phone (free, ~5 minutes)
A phone can only install a web app from an `https://` address, so host this folder for free:

**GitHub Pages**
1. Create a new public repo on github.com, e.g. `study-coach`.
2. Upload these files: `index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`.
3. Repo → Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
4. After a minute you get `https://<your-username>.github.io/study-coach/`.

**Install it**
- Android (Chrome): open the link → ⋮ menu → *Install app* / *Add to Home screen*.
- iPhone (Safari): open the link → Share → *Add to Home Screen*.

## Using it
- **Today**: your sessions for today. *Start* runs a timer, *Finish & log* records the time.
- **Can't now / I'm busy**: block part of a day, a whole day or a week. The plan rebuilds itself and tells you if your deadline is at risk.
- **Check-ins**: if you skip a planned day, the app asks the next day whether you were busy or skipped. Skipped days are counted.
- **Semester**: add university work (course, what to finish, hours, due date). It gets scheduled first, earliest deadline first, spread evenly so it's ready the day before it's due. You get a warning if something can't fit.
- **Plan**: next 14 days, projected finish date, and *Add next 2 weeks to calendar* (an `.ics` file your phone calendar imports, with reminders 5 min before each session).
- **Progress**: overall %, ideal-pace check, streak, skipped days, % of planned time kept, per-track bars, and the roadmap with overdue items.
- **Settings (⚙)**: goal dates, hours per weekday, start times, session/break length, backup export/import.

## Notes
- Data is stored only on your phone. Use *Export backup* now and then.
- Web apps can only show notifications reliably while open, so use the calendar export for dependable reminders. Re-export after big reschedules (delete the old events first to avoid duplicates).
