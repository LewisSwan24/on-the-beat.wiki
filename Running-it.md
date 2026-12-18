<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-run-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-run-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-run-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-run-light.webp" width="880" alt="Running it. On a laptop, on real phones, and the tests."></picture>

**English** · [简体中文](Running-it-zh)

Everything is in
[docs/running.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/running.md); this is the short version.

```
npm install
npm start            # build, then the relay and the app on http://localhost:8790/
npm test             # build, then every test
npm run dev          # Vite on :5178 for working on the app (run `npm run relay` beside it)
npm run tunnel       # an https address for real phones (cloudflared must be installed)
```

- **Phones need https.** The camera, the screen wake lock and the offline
  shell are refused on plain http. `npm start`, then `npm run tunnel`, gives
  every phone the same https address and the same room.
- **The night ends at 06:00 at the venue.** `NIGHT_TZ=Australia/Brisbane npm start`
  names the venue's time zone; without it the relay uses its own machine's.
- **Before a deploy**, `npm run image-check` rehearses the Docker image
  without Docker, and `npm run preflight` asks a running relay whether it is
  ready for doors.
- **CI** runs `npm test` and builds the wristband firmware on every push to
  `main`; each run keeps the firmware as a download.
