# JLCooper CS-32 MiniDesk — Reason Remote Codec

Deprecated Reason Remote files (Lua codec + remote map) for using the JLCooper CS-32 MiniDesk as a 32-channel mixer controller for Reason's Main Mixer. No longer in development; kept here as an archive.

The codec and map are my own work, written in 2017.

## Controls

The codec defines all 32 channel strips (MIDI CC on channels 14–16):

- 32 faders
- 32 each of Track Select, Locate, Arm, Pan Select, Solo and Mute buttons
- LED feedback for Solo and Mute

## Supported devices

**Reason Master Section** (the Main Mixer):

| CS-32 control | Reason |
|---------------|--------|
| Fader 1–32 | Channel 1–32 Level |
| Solo 1–32 | Channel 1–32 Solo (with LED) |
| Mute 1–32 | Channel 1–32 Mute (with LED) |

Track Select, Locate, Arm and Pan Select are defined in the codec but left unmapped (commented out in the map), so you can assign them yourself.

## Install

1. Copy `CS-32 MiniDESK.luacodec`, `CS-32 MiniDESK.lua` and `CS-32 MiniDESK.png` to the `Remote/Codecs/Lua Codecs/JLCooper/` folder.
2. Copy `CS-32 MiniDESK.remotemap` to the `Remote/Maps/JLCooper/` folder.
3. Restart Reason, then add the surface manually in Preferences → Control Surfaces (Manufacturer: JLCooper, Model: CS-32 MiniDESK).

On macOS the Remote folder is `~/Library/Application Support/Propellerhead Software/Remote/`; on Windows it's `%APPDATA%\Propellerhead Software\Remote\`.

## Discussion

ReasonTalk thread: https://forum.reasontalk.com/viewtopic.php?t=7512288

## Licence

MIT — see `LICENSE`.
