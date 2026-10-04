Everything is in the README's
[Run it](https://github.com/LewisSwan24/on-the-beat/blob/main/README.md#run-it);
this is the short version.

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
