<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-ethics-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-ethics-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-ethics-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-ethics-light.webp" width="880" alt="Ethical Considerations. The risks we found, and what the design does about each."></picture>

On The Beat asks people to make themselves noticeable to strangers in a dark, crowded and often loud place, sometimes after a few drinks, so most of the ethical risk is about who can see and approach whom, and about what is left behind after the night. We worked through these risks with the Digital Ethics Canvas (Hardebolle et al., 2023), which looks at a digital solution through five lenses: welfare, fairness, autonomy, privacy and sustainability. For each lens we wrote down the risks we could see and how we might reduce them, starting from what our first round of interviews had told us. The sections below follow those risks into the prototype: what the design does about each one and what is still open. The server enforces each protection, because a modified phone can show anything it likes, and each one has an automated test, listed in [Abuse resistance](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/abuse-resistance.md).

| Lens | Risk we wrote on the canvas | What the prototype does now |
|---|---|---|
| Welfare | Being marked as "the person who is alone" | No card or wristband says whether someone came alone, and a meeting can grow to four, so groups can join in too |
| Fairness | Cues carried only by colour leave some people out | On the phone every card is named in words as well as shown in its colour |
| Autonomy | Not knowing what the app is or whether you are ready to join | A wristband practice that can be skipped, a poster screen for the venue's wall, and NOT NOW to leave at any time |
| Privacy | Identity theft and personal information shared with strangers | No name or photo until both people say yes, and a two-digit check when a wristband is paired |
| Sustainability | Wristband batteries and the devices themselves | Not solved: a phone alone is a complete way to use the app, but the wristband battery is short |

![The four promises screen](https://github.com/LewisSwan24/on-the-beat/raw/main/docs/images/promises.png)

*The four promises are shown before anyone joins, and the server keeps each one.*

## Being found or followed

The most serious harm we could think of is someone using the app to find a person who does not want to be found. The system never stores a position, so there is nothing to leak. A person is shown as being "in this room", and only a marker that the venue puts up, heard clearly by that person's own wristband, can narrow it to an area such as "near the bar". Before a match a person is a coloured band and at most a song pick, and the label for them is different on every phone, so two people cannot compare notes to work out who someone is. Contacts are only kept after the night if both people choose to keep each other, and each night gets a new random identity, so the server cannot link the same person across two nights.

The wristband's "who is near" feature uses radio signal strength between bands. We only use it to decide who appears on someone's list and never show anyone how near another person is, but it has only been tried with a handful of bands and not in a real crowd.

## Unwanted attention

Interview participants wanted control over when they are approached, and that became the second and fourth promises. Nobody learns a name or sees a photo until both people say yes. A wave shows the other person a small dot so they can wave back, but a like on FIRST SONG? is never shown to anyone. Declining someone blocks them for the rest of the night, silently and in both directions, and the block survives leaving the room and coming back. One tap on NOT NOW takes a person off every list and keeps them off, even after a reload or a lost signal, until they turn it back on themselves. This is the "opt out anytime" we wrote on the canvas under autonomy.

One participant asked to filter people by gender or age. We did not build this, because the same filter would let someone pick out exactly the kind of person they want to target.

Our first team test found that a lit wristband must never mark someone as being at the gig alone. A band showing SAY HI does signal that its wearer is open to talking, and we have not yet tested how that feels to wear in a real crowd.

## Meeting a stranger safely

A match gives both people a meeting spot from a short list set for each venue, such as by the door or by the cloakroom, so they meet somewhere inside the venue instead of choosing a place themselves. Either person can end the meeting with LET'S FINISH, which thanks the other person instead of just disappearing. If something goes wrong a person can report someone, and the report goes straight to the venue's own staff page and to staff phones as a notification. Reports are rate limited so that the feature cannot be used to flood staff, and the staff page is protected by a passcode that is never published.

No real venue staff have used the staff page yet, so we do not know whether a report would reach someone who can act on it during a show.

## Photos and clips

LET'S DANCE! asks for five seconds of video or one posed photo, which is the most personal thing in the app. Clips are shared on the floor with no name attached, are only sent to people whose own screen shows them, and are kept in memory for one hour and never written to disk. The app asks for the front camera, so the person filming is the person in the clip.

We have not solved the problem of other people in the crowd appearing in the background of a clip without having agreed to it.

## Pairing a wristband

A wristband shows a short code that a phone scans or types. We found that someone could stick their own code on another person's band so that the victim's phone pairs with the attacker's band instead. Every pairing now ends with a two-digit number on the band that was reached, and the phone asks whether that number is on your wrist. A decoy's number appears on the attacker's band, so the victim sees no number and says no.

The check only works if people look at their wrist before tapping YES.

## Honesty and inclusion

During testing we had made up some shows and quiz questions, and we removed all of them on 19 October so the app only lists real shows with checked facts. A phone without a wristband is a complete way to use the app, so nobody is left out for not having the hardware. Animations stop when a phone asks for reduced motion.

The wristband has no vibration motor, so it relies on light and sound, which are hard to notice in a loud venue. iPhone has had less testing than Android, and one group at the trade show could not scan a pairing code in Safari.

## References

Hardebolle, C., Macko, V., Ramachandran, V., Holzer, A., & Jermann, P. (2023). Digital Ethics Canvas: A guide for ethical risk assessment and mitigation in the digital domain. In *Proceedings of the 51st Annual Conference of the European Society for Engineering Education (SEFI)*. https://doi.org/10.21427/9WA5-ZY95
