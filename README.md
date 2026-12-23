# The Daily Bucket session data

Range sessions for https://thedailybucket.com/sessions/. The page reads these files each time it opens, so a change here shows up in about 5 minutes with no site build.

To add a bucket:

1. Save the session's shots as `YYYY-MM-DD.csv`.
2. Add an entry to `sessions.json`:
   - `date`, `file`, `place`
   - `weather`: `low`, `high` (F), `rain` (inches), `wind` (mph, optional), `cushion` (Weather+ in percent)
   - `highlight`: the YouTube video id. If it is left empty, the page looks for a recent upload titled like "Dec 22 Highlight".
   - `tagline`: one line shown under the big number (optional). Without it, the page says so when the first driver swing cleared
   - `skip`: clubs the monitor didn't pick up (optional)
   - `bad`: shot numbers to leave out (optional)
