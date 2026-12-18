<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-process-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-process-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-process-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-process-light.webp" width="880" alt="Design Process Overview. How the prototype came to be, and what testing changed."></picture>

**Poster and promotional material:** [A2 poster](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/a2-poster.png) and the [On The Beat trailer](https://github.com/LewisSwan24/on-the-beat#on-the-beat), which is embedded at the top of the repository README.

**Prototype:** https://on-the-beat.fly.dev, open on two phones. No account or password is needed. How to run it is in the [repository README](https://github.com/LewisSwan24/on-the-beat#run-it), and the code is [this repository](https://github.com/LewisSwan24/on-the-beat).

## Summary

Our domain is live music, and in particular the wait between arriving at a venue and the main act. People told us they would like to talk to the fans around them but almost never do, because they cannot tell who is open to it and starting is awkward on your own. One participant sat beside a fan of the same artist for a whole show, meaning to say something, and lost them in the dark at the end. Our design opportunity was: how might we help solo concert-goers start low-pressure, voluntary connections through short, artist-themed activities before the show? On The Beat is a phone app for one night at one venue, with an optional wristband, where you arm a card such as SAY HI or FIRST SONG?, and only when two people both say yes does either of them learn the other's first name and a quiet spot to meet.

## Process

### Research

We ran two rounds of semi-structured interviews about going to gigs, with four to six participants in each round, and coded them into themes (the transcripts and analyses are in our team repository, [cimi2232/DECO3500](https://github.com/cimi2232/DECO3500)). The first round kept returning to long waits, losing people in crowds, shared taste in an artist as the easiest way into a conversation, and wanting control over when you are approached. Solo fans wanted to meet others but feared interrupting, and judged who was approachable from smiles and eye contact. The second round added that energy and privacy vary across a night, so joining has to stay optional, and that a device should be useful and light enough to forget about.

![The research half of our A2 poster](https://github.com/LewisSwan24/on-the-beat/raw/main/docs/images/poster-research.png)

*The research half of our A2 poster: the context, our design opportunity and what the interviews told us.*

### From Crew Pact to On The Beat

Our first direction, Crew Pact, let a group of friends agree a plan before the night that worked with no signal. A participant who tried it in early September told us a plan made before anyone has seen the venue would not survive the night, and that they would skip pre-show missions to save energy. Neither of our concepts helped with the fan they never spoke to, because both were about people who already knew each other. We turned to strangers, with a wearable and a companion app built around social games.

From a team Figma prototype with three activity cards we kept one idea: arming a card replaces app content with an instruction about the room, so the phone goes back in the pocket. We wrote a design brief for a dark, loud room, one hand and people who feel self-conscious, with a safety model of four promises: nobody sees where you are, no name and no photo until you both say yes, one tap makes you invisible, and if someone declines you never see each other again that night.

![The four promises screen](https://github.com/LewisSwan24/on-the-beat/raw/main/docs/images/promises.png)

*The four promises, the first screen anyone sees.*

### Design revisions

The design went through six revisions on 22 and 23 September, each checked screen by screen against the brief. Most problems were places where the design said one thing and did another, such as a match screen showing a song the person had never picked. Revision 6 added a real wristband (an M5StickC Plus), since the SAY HI card already told people to look for blue wristbands, but a phone without one stays a complete way to use the app.

![A wristband showing MEET 45](https://github.com/LewisSwan24/on-the-beat/raw/main/docs/images/wristband-meet.png)

*A wristband during a meeting, its screen captured from a real band.*

![Two phones in the same meeting](https://github.com/LewisSwan24/on-the-beat/raw/main/docs/images/meeting-same-number.png)

*Two phones in the same meeting show the same number and the same spot to meet.*

### Building and testing

The working build started on 24 September, with more than a thousand automated tests, alongside two rounds of user testing and an end-to-end test:

- In testing round 1 (Week 8) participants tried a simple find-a-friend app with coloured wristbands. They found the activities fun for breaking the ice, but dancing straight away felt too sudden, activities felt individual rather than cooperative, and a wristband had to signal openness without labelling anyone as alone.
- On 12 and 13 October we ran an end-to-end test with four users. It found fifteen problems, such as a blocked person's phone still showing the match, and all were fixed on 13 October.
- Testing round 2 (Week 11) was a contextual inquiry at the Zara Larsson concert at Riverstage on 14 October, a pilot and then the concert itself, using the team's v3 flow. People asked for more interactive mini-games and clearer instructions, and some did not realise they could skip an activity. Unpairing from the wristband and a poster screen for the venue's wall were built the next day.
- On 19 October we let a meeting grow to four people, as long as everyone already in it says yes to the newcomer, and removed every show and quiz fact we had made up for testing.

![The home screen and SAY HI armed](https://github.com/LewisSwan24/on-the-beat/raw/main/docs/images/home-and-say-hi.png)

*The home screen, where you swipe between the cards, and SAY HI once it is armed: the screen turns blue, which means hello.*

### What the exhibition changed

At the Week 12 trade show we wrote down six pieces of feedback and fixed two the next day. A blinking number was a weak clue in a loud room, so people in a meeting can now send short notes such as "I'm by the stage", and HOLD IT UP shows the number full screen above a crowd. There were too many steps before anything happened, so the first name moved onto the promises page, returning visitors skip the start screen, and the wristband practice has a clear SKIP PRACTICE button.

![Notes between the people in a meeting](https://github.com/LewisSwan24/on-the-beat/raw/main/docs/images/meeting-notes.png)

*Added after the trade show: short notes between the people in a meeting, and HOLD IT UP to show the number full screen.*

### Limitations

One server holds about a hundred active people at a venue. The wristband's "who is near" feature has only been tried with a handful of bands, it has no vibration motor for a loud venue, and its battery is short. No real venue staff have used the staff page. The full list is in [What is not done](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/not-done.md).

### Relevant theory

Olsson et al. (2020) review technologies that support social interaction between people in the same place, and group their purposes as encouraging interaction, increasing awareness of others, breaking the ice, revealing common ground and engaging people in collective activity. They were the social objectives for both rounds of testing. After round 2 we focused on collective activity, which is why the cards became things people do together.

Schmidt (2002) argues that awareness in cooperative work is something people actively do, by monitoring each other and making their own activity visible, and not a state that a system hands them. So the app helps people show that they are open to talking, through a coloured card and wristband, and leaves the noticing to them.

Buruk et al. (2019) set out a design framework for playful wearables, including wearables that show something about the wearer to the people nearby and so give them a reason to talk. It shaped our move to a wristband that carries the signal while the phone stays in the pocket.

## Who did what

- **Cimi:** planned testing round 2 at the Zara Larsson concert and wrote its interview questions with Dawn, and filled in our Digital Ethics Canvas with Dawn.
- **Dawn:** analysed the first-round interviews and built the affinity map, researched the theory above, developed the concept and the early app UI, built the app for testing round 1, worked on testing round 2 and the ethics canvas with Cimi, and prepared the trade show.
- **Junaid:** analysed the second-round interviews into codes and themes.
- **Marvin:** led assumption mapping, the How Might We questions, competitor analysis, the scoping canvas and solution sketches, built the v3 app prototype, and helped write the round 1 testing protocol.
- **Lewis (Ziming):** built the working prototype, the relay server and the wristband firmware, and wrote the automated tests.

Each of us interviewed at least one participant.

## References

Buruk, O. "Oz", Isbister, K., & Tanenbaum, T. J. (2019). A design framework for playful wearables. In *Proceedings of the 14th International Conference on the Foundations of Digital Games* (pp. 1–12). ACM. https://doi.org/10.1145/3337722.3337733

Olsson, T., Jarusriboonchai, P., Woźniak, P., Paasovaara, S., Väänänen, K., & Lucero, A. (2020). Technologies for enhancing collocated social interaction: Review of design solutions and approaches. *Computer Supported Cooperative Work (CSCW), 29*(1–2), 29–83. https://doi.org/10.1007/s10606-019-09345-0

Schmidt, K. (2002). The problem with "awareness": Introductory remarks on "Awareness in CSCW". *Computer Supported Cooperative Work (CSCW), 11*(3–4), 285–298. https://doi.org/10.1023/A:1021272909573
