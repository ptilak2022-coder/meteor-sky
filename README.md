# Meteor sky

A phone and tablet web page that shows where meteors will appear in your sky right now.
Point your phone at the sky: it uses your GPS location, compass and tilt, and the back camera,
and overlays meteor shower radiants, bright stars, the Moon and recent NASA-recorded fireballs.

Open it at **https://ptilak2022-coder.github.io/meteor-sky/** and tap *Start sky view*.
To publish, enable GitHub Pages in the repository's **Settings → Pages** and select **GitHub Actions** as the source. The workflow then publishes `main` automatically; no build step or external hosting account is needed.

## Data
- Meteor shower radiants, peak dates and rates: [International Meteor Organization calendar](https://www.imo.net/resources/calendar/)
- Fireballs: [NASA CNEOS fireball API](https://ssd-api.jpl.nasa.gov/doc/fireball.html) (live fetch, with a built-in snapshot as fallback)

## Limits
- Meteors per hour are estimates from the shower's peak rate, radiant height, sky darkness and Moon.
- No public service detects every meteor worldwide in real time. Fireballs are past events.
- On-screen streaks are a simulation showing the direction meteors travel.
- Phone compasses can be 10 to 20° off: use *Align on Moon* or the 5° buttons.

Single file, no build step: everything is in `index.html`.
