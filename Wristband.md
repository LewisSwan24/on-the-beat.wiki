<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-band-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-band-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-band-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-band-light.webp" width="880" alt="The wristband. What it does, flashing it, and its console."></picture>

**English** · [简体中文](Wristband-zh)

The wristband is an M5StickC Plus (or Plus2), worn on the wrist beside
the phone; the firmware also builds for an M5StickS3. It shows the card
you armed in its colour and pulses it on the room's beat. It lets you change the
card with its side button, calls you when someone waves (wave back with a held
button, or by raising your wrist and waving), answers each LET'S GUESS answer
right or wrong, shows the meeting's number when people match (knock two bands
together, or hold the side button, to say you found each other), asks and
answers LET'S FINISH, unpairs from the wrist, and hears the other bands nearby
by radio. In a meeting of three or four everyone's band shows the same
number; one side hold counts for the whole meeting, and the band plays found
only once everyone in it has said it. Letting a newcomer in is answered on
the phone.

- [The wristband, step by step](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/wristband-guide.md)
  is what a person needs: Wi-Fi, pairing, every button on every screen,
  lights and sounds, trouble. The phone's **Your wristband** page says the same.
- [docs/wristband.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/wristband.md)
  covers how it works inside, and how the firmware is built.

## Wi-Fi from a phone

A band that hears none of the networks it knows says `NO WI-FI`. Hold SIDE:
it becomes a Wi-Fi of its own (`OTB-` and four letters) with a code on its
face. Join it from a phone, pick the network, type its password, and SAVE AND
RESTART. It keeps the last three networks set on it, plus the one it was built
with, and joins the newest it can hear. It needs 2.4 GHz and no sign-in page;
a phone hotspot works.

## Turning it off and on

- **Off:** hold the face and side buttons together for 3 seconds. The face
  shows `POWER OFF` over a bar, then `POWER BUTTON: ON`, and the power chip
  cuts the power: nothing runs and nothing drains. On a StickC Plus, holding
  the power button does the same.
- **On:** press the power button.
- **Not while plugged in.** On a USB cable the chip turns the band straight
  back on, so it says `UNPLUG` / `TO TURN IT OFF` and stays on. Plugged in, it
  charges and drains nothing.
- **By itself:** a band nobody has paired, off its cable, with no button
  pressed for 30 minutes turns itself off, so one forgotten in a bag after
  the show does not drain all night. Markers never do.
- The phone shows a band that was turned off as `OFF`, not `OFFLINE`.

## Flashing a ready-made image

Each [release](https://github.com/LewisSwan24/on-the-beat/releases) carries
one image per band that flashes whole at `0x0`, bootloader and partition table
included.

```
esptool.py --port COM9 write_flash 0x0 otb-wristband-full.bin                    # M5StickC Plus
esptool.py --chip esp32s3 --port COM8 write_flash 0x0 otb-wristband-s3-full.bin  # M5StickS3
```

A StickS3 still on its factory firmware needs the side button held to go into
download mode first. The images carry no Wi-Fi and no relay: set the Wi-Fi
from a phone (above) or at the console, and the relay at the console.

## Building it yourself

```
cd firmware
pio run -t upload                 # M5StickC Plus
pio run -e m5sticks3 -t upload    # M5StickS3
pio device monitor                # its console
```

## Its console

At 115200 baud. The ones you need first:

- `ssid <name>` and `pass <password>`: a Wi-Fi, kept across restarts; it keeps the last three set.
- `relay https://on-the-beat.fly.dev`, or the address `npm run tunnel` prints.
- `show`: Wi-Fi, relay, battery, what it shows, who it hears.
- `channel <n>`: join the Wi-Fi only on that channel, so all bands of a night
  hear each other; `channel 0` is any.
- `forget`: back to nothing.
- `off`: turn it off now (on USB it only says `UNPLUG`); `hold both` holds
  both buttons as long as turning it off takes.

`press`, `hold`, `face`, `snap`, `turn`, `near` and `marker` are covered in
[docs/wristband.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/wristband.md).
