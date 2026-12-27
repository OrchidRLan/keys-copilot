# Keys Copilot

Keys Copilot is an XR creative-control extension for Ableton Live. Lululo guides you from a melody on a physical MIDI keyboard to a layered arrangement you can conduct on Quest.

## Open-source MIDI tools

**[Download Keys Copilot MIDI for Windows x64](https://github.com/OrchidRLan/keys-copilot/releases/download/midi-v0.3.0/Keys-Copilot-MIDI-0.3.0-Windows-x64.zip)** · [Release notes and checksum](https://github.com/OrchidRLan/keys-copilot/releases/tag/midi-v0.3.0)

Extract the whole ZIP, run **Keys Copilot MIDI.exe** and click **Browse sounds**. Search by name across Windows instruments, Roland GO:KEYS 3/5 tones and your connected Ableton Live library. Try **Preview** and **Use sound**. The app remembers your keyboard and route. [Set up Live and Roland](midi/README.md#browse-sounds).

[Keys Copilot MIDI](midi/) works independently of the headset and Unity. Learn your keyboard's range and visualize notes, velocity and duration. A separate local MCP server exposes MIDI events and configured routes to compatible assistants.

```sh
python -m pip install "./midi[mcp]"
keys-midi monitor
```

Open [the local monitor](http://127.0.0.1:8765/) for a silent keyboard preview. See the [setup guide](midi/README.md) for MIDI input, [sound mappings](midi/examples/studio.json) and MCP configuration. The [MIT license](midi/LICENSE) covers the `midi/` directory.

## XR experience

The four-stage guide covers setup, the *Lanting Xu* reference, building your own tracks, and replaying the result in Live. It includes the controls, the difference between saving a clip and saving a Live Set, and a map to the implementation. [Read the Evaluation preview guide](https://github.com/xrc-students/xrc-students-fa2026-chen-rc975-orchidrlan/blob/main/Documentation~/manual/four-stage-prd.md).

The Unity package, sample and Windows bridge live in the [Keys Copilot package repository](https://github.com/xrc-students/xrc-students-fa2026-chen-rc975-orchidrlan).
