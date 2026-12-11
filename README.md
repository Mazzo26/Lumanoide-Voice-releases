# Lumanoide Voice releases

Firmware updates of Lumanoide Voice, the voice assistant on an ESP32-S3 N16R8, in two
variants:

| Folder | Device |
| --- | --- |
| `lumanoide_voice_mini/` | Lumi (Voice Mini) |
| `hey_gappie/` | Hey Gappie, the tram speaker |

Each folder holds `latest.json` (feed format 1: version, date, file, size, SHA-256, notes)
and the firmware image it names. A device reads the feed of its own variant from
`https://mazzo26.github.io/Lumanoide-Voice-releases/<folder>/latest.json` once a day, and
when **Zoeken naar updates** is pressed in its web app, and offers **Installeren** for a
newer version.

Every image is signed: it ends in 72 bytes, "LVSIG01" and an ECDSA P-256 signature over the
SHA-256 of the image. From 0.9.2 on, a device starts only an image signed with the firmware
key built into it. It also checks the variant, the size and SHA-256 from the feed, and the
image's own hash. A new firmware runs on trial: if Wi-Fi and the web app
do not work within three minutes, the device goes back to the previous firmware.

These images update a device that already runs Lumanoide Voice 0.9.0 or later, with the
partition layout and bootloader written once over USB. This repository holds only published
images and feeds: no sources, keys or settings.
