# QY700 Mute Solo Controller

A one page Web MIDI tool for muting, unmuting and soloing Yamaha QY700 tracks from a browser.

**Open it:** https://doffu0000.github.io/QY700-mute-solo-controller/

The QY700 has no MIDI message for its MUTE and SOLO keys. This page mutes a track by switching its tone generator part off with the XG Receive Channel parameter, and unmutes it by restoring the original channel:

```
F0 43 10 4C 08 pp 04 7F F7   mute part pp
F0 43 10 4C 08 pp 04 cc F7   unmute (cc = the part's original channel)
```

## Features

- Buttons for sequence tracks 1 to 16 and pattern tracks 1 to 16, each with Solo
- Hung note protection: All Sound Off or All Notes Off is sent to a part just before it is muted
- Sync reads every part's real state from the QY700
- Keep mutes after style changes: the QY700 resets its parts when the style changes, so muted parts are checked every second and muted again
- Track routing for songs whose Out Channel "TO TG" settings differ from the defaults
- Scenes: 16 slots that save and recall the current mutes and solos
- Light and dark themes
- MIDI log of every message sent and received

## Requirements

- Chrome, Edge or Opera (Web MIDI with SysEx)
- A MIDI interface connected to the QY700's MIDI IN, and to MIDI OUT-A for Sync and Keep mutes

## License

The code is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).

The QY Explorer name and logo are owned by Doffu and are not covered by the GPL. All rights reserved.

The Sora font in `fonts/` is licensed under the SIL Open Font License 1.1. See [fonts/OFL.txt](fonts/OFL.txt).
