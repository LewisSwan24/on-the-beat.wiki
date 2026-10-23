**Poster and promotional material:** [A2 poster (TODO: add link)](TODO) and the [On The Beat trailer](https://github.com/LewisSwan24/on-the-beat#on-the-beat), which is embedded at the top of the repository README.

**Prototype:** https://on-the-beat.fly.dev, open on two phones. No account or password is needed. How to run it is in the [repository README](https://github.com/LewisSwan24/on-the-beat#run-it), and the code is [this repository](https://github.com/LewisSwan24/on-the-beat).

## Summary

Our domain is live music, and in particular the time between arriving at a venue and the main act, when people stand in queues and in the crowd with nothing much to do. In our interviews people said they would like to talk to the fans around them but almost never do, because they cannot tell who is open to it and because starting is awkward when you are shy or on your own. One participant told us about sitting beside a fan of the same artist for the whole show, meaning to say something, and then losing them in the dark at the end. On The Beat is a phone app for one night at one venue, with an optional wristband, where you arm a card such as SAY HI or FIRST SONG?, and only when two people both say yes does either of them learn the other's first name and a quiet spot to meet.

## Process

### Research

We started in August with interviews about going to gigs, and each of us interviewed at least one person (the transcripts and analyses are in our team repository, [cimi2232/DECO3500](https://github.com/cimi2232/DECO3500)). The themes we kept coming back to were long boring waits, losing people in crowds with bad phone signal, shared taste in an artist as the easiest way into a conversation, and wanting control over when and whether you are approached. One participant who goes to concerts alone said they judge whether someone is open to talk from eye contact, and asked for some subtle signal that means "I am happy to chat" which they can turn off themselves.

[Image: affinity map or interview themes from the Miro board]

### From Crew Pact to On The Beat

Our first direction, Crew Pact, was about a group of friends who agree a plan before the night and keep it on every phone so that it works with no signal. It used coarse states instead of locations and had no map. When we tested it with an interview participant in early September, they told us that a plan agreed before anyone has seen the venue would not hold up on the night, and that they would skip the pre-show missions to save energy for the show. The story about the fan they never spoke to was not addressed by either of our concepts either, because both were about people who already knew each other. We dropped Crew Pact and turned to strangers.

The new concept came out of a team Figma prototype that had three activity cards on one screen. On 21 September we took it apart and kept one idea, that arming a card should replace app content with an instruction about the room, so that the phone goes back in the pocket. From that we wrote a design brief for a dark, loud room, one hand, and people who feel self-conscious, with a visible safety model that could not be traded away. The safety model became four promises: nobody sees where you are, no name and no photo until you both say yes, one tap makes you invisible, and if someone declines you never see each other again that night.

[Image: the four promises screen, and the first design canvas]

### Design revisions

The design went through six revisions on 22 and 23 September, each tested screen by screen in a browser against the brief. Most problems were places where the design told a person one thing and did another, like a match screen showing a song the person had never picked, or Block and Report buttons that could not be reached from the main list. Revision 6 added a real wristband (an M5StickC Plus) after we noticed the SAY HI card already told people to look for blue wristbands, which meant the light could move to the wrist and the phone could stay in the pocket. We kept the rule that a phone without a wristband is a complete way to use the app.

[Image: the wristband showing a match number, and the phone showing the same number]

### Building and testing

The working build started on 24 September and was tested continuously, with more than a thousand automated tests, alongside several rounds with people:

- Our team's Prototype Test 1 found that the dance card felt too sudden, that it was unclear whether an activity was done together or in turns, and that a wristband must never mark someone as being alone.
- On 12 and 13 October we ran an end-to-end test with four users. It found fifteen problems, the most serious being that a SAY HI pick re-armed a different card without telling the person and that a blocked person's phone still showed the match. All of them were fixed on 13 October.
- At the Zara Larsson test on 14 October we tested the team's v3 flow on two phones. The two changes that came out of it, unpairing from the wristband itself and a poster screen for the venue's wall, were built the next day.
- On 19 October we decided that only letting people meet in pairs was a design flaw, so a meeting can now grow to four people as long as everyone already in it says yes to the newcomer. We also removed every show and quiz fact we had made up for testing, so the app now only lists real shows with checked questions.

[Image: the four cards on the home screen]

### What the exhibition changed

At the Week 12 trade show visitors tried the prototype at our stall, and we wrote down six pieces of technical feedback. Two of them we fixed the next day. Visitors found it hard to tell people apart in a loud room when the only clue was a blinking number, so the people in a meeting can now send each other short notes such as "I'm by the stage" until they have found each other, and HOLD IT UP shows the number full screen so it can be held above a crowd. Visitors also felt there were too many steps before anything happened, so the first name now goes on the same page as the four promises, someone coming back the same night skips the start screen, and the wristband practice has a clear SKIP PRACTICE button. One group had trouble scanning a QR code in Safari on an iPhone, which we saw only once in ten groups and have not been able to repeat.

### Limitations

The prototype runs on one server, which we measured to hold about a hundred active people at a venue. The wristband's "who is near" feature has only been tried with a handful of bands, not with a real crowd, and many of its timings are still guesses until people wear it for a whole night. The wristband has no vibration motor, so it relies on light and sound, which is a real weakness in a loud venue, and visitors at the trade show were right that its battery does not last long. The staff page has not been used by real venue staff. The full list is in [What is not done](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/not-done.md).

### Relevant theory

TODO: add the readings we used in A1 and A2 that shaped the design (for example on social signals at live events and on consent), with one sentence each on what it changed.

## Who did what

TODO: one line per member. Ziming (Lewis): built the working prototype, the relay server and the wristband firmware, and wrote the automated tests. Junaid: . Dumacili: . Dawn: . Marvin: .

## References

TODO: references in one consistent style.
