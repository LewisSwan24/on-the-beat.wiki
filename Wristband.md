The wristband is an **M5StickC Plus** (or Plus2) or an **M5StickS3**, worn on
the wrist beside the phone. It shows the card you armed in its colour, lets
you change it with two buttons, calls you when someone waves, shows the
meeting's number when two people match, and hears the other bands nearby by
radio. [docs/wristband.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/wristband.md) says what each face and
button does, and how the firmware is built.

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
included:

```
esptool.py --port COM9 write_flash 0x0 otb-wristband-full.bin                    # M5StickC Plus
esptool.py --chip esp32s3 --port COM8 write_flash 0x0 otb-wristband-s3-full.bin  # M5StickS3
```

A StickS3 still on its factory firmware needs the side button held to go into
download mode first.

## Building it yourself

```
cd firmware
pio run -t upload                 # M5StickC Plus
pio run -e m5sticks3 -t upload    # M5StickS3
pio device monitor                # its console
```

## Its console

At 115200 baud. The ones you need first:

- `ssid <name>` and `pass <password>` — the venue's Wi-Fi, kept across restarts.
- `relay https://on-the-beat.fly.dev` — or the address `npm run tunnel` prints.
- `show` — Wi-Fi, relay, battery, what it shows, who it hears.
- `channel <n>` — join the Wi-Fi only on that channel, so all bands of a night
  hear each other; `channel 0` is any.
- `forget` — back to nothing.
- `off` — turn it off now (on USB it only says `UNPLUG`); `hold both` holds
  both buttons as long as turning it off takes.

`press`, `hold`, `face`, `snap`, `turn`, `near` and `marker` are covered in
[docs/wristband.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/wristband.md).
