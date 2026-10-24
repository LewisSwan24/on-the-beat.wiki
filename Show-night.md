Two run-sheets live in the repository:

- [docs/show-night.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/show-night.md)
  is for a real night: what to ask the venue, what to check before doors, the
  staff page during the show, and what to do when something goes wrong.
- [docs/rehearsal-night.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/rehearsal-night.md)
  is for a rehearsal with friends before the first real one.

## The short version

1. **Days before:** the venue's shows and its staff passcode
   (`npm run staff-code`). Ask the venue for one Wi-Fi channel for the bands.
2. **Before doors:** `npm run preflight` against the relay says whether it is
   ready. Every band on the venue's Wi-Fi, `show` on each says it is on the relay.
3. **During:** staff use `/staff` for their venue: reports, notices, moved
   times, closing a card, naming the opener.
4. **06:00 at the venue:** the night ends by itself. Phones start fresh and
   bands go back to their letters. Anyone leaving early can UNPAIR from the
   wrist. Hold both buttons for 3 seconds to turn a band off; one left unpaired
   and unplugged turns itself off after 30 minutes.

The live relay's one machine is planned for about 100 people a venue;
[What is not done](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/not-done.md) has the measurements behind that number.
