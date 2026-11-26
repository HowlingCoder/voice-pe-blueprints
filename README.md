# Voice PE Blueprints

Home Assistant blueprints that make the [Voice PE](https://www.home-assistant.io/voice-pe/) (and other Assist satellites) nicer to use day to day. Each one imports with a single click.

| Blueprint | What it does |
| --- | --- |
| [Mute on command](#mute-on-command) | Mutes media players in the room while the assistant listens |
| [Lower volume on command](#lower-volume-on-command) | Turns media players in the room down while the assistant listens, then restores each volume |
| [Find my phone](#find-my-phone) | Makes your phone speak on voice command until you tap "Found it!" |

## Mute on command

Mutes all media players in the same room as the voice satellite when you activate it. When you are done, everything is unmuted again.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FHowlingCoder%2Fvoice-pe-blueprints%2Fblob%2Fmaster%2Fblueprints%2Fmute-on-command.yaml)

## Lower volume on command

An alternative to muting: while the satellite is listening, all media players in its room drop to a low level (default 1 %). Each player's original volume is stored first and restored once the satellite is idle again. Players that are off or unavailable are skipped.

- **Inputs:** one or more Assist satellites, volume level while listening
- **How the room is found:** the area of the satellite's device

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FHowlingCoder%2Fvoice-pe-blueprints%2Fblob%2Fmaster%2Fblueprints%2Flower-volume-on-command.yaml)

## Find my phone

Say "find my phone" (or your own phrase) and your phone speaks a message on the alarm stream every few seconds, even when it is on silent. A persistent notification with a **Found it!** button stops the search. A safety timeout ends it after a few minutes.

- **Inputs:** voice command, phone (Home Assistant Companion app), message, repeat interval (1-10 s), maximum duration (1-15 min)
- **Requires:** the Home Assistant Companion app on the phone. TTS on the alarm stream is Android only.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FHowlingCoder%2Fvoice-pe-blueprints%2Fblob%2Fmaster%2Fblueprints%2Ffind-my-phone.yaml)
