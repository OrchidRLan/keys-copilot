# Keys Copilot MIDI

Map physical piano keys to a screen or XR overlay. Route the same performance to a named Ableton Live track, a software instrument or a hardware sound module. The local monitor and optional Model Context Protocol (MCP) server share one MIDI input.

## Try the monitor

Use Python 3.11+ in a virtual environment. Python 3.12 is a good starting point if your platform lacks a prebuilt RtMidi wheel. Run from this directory.

```sh
python -m pip install ".[mcp]"
keys-midi ports
keys-midi monitor
```

Open [the monitor](http://127.0.0.1:8765/) and hold an on-screen key for a silent visual test. Stop the command with Ctrl+C. For a physical keyboard, run `keys-midi monitor --input "Your MIDI input"`. An exact port name or a unique substring works. No vendor name is hard-coded.

## Fit your keyboard

1. Turn off split, layer and transpose. Measure the playing area from the left edge of the first key to the right edge of the last, excluding the case.
2. Replace the example input and width below. Play the two outermost keys in ascending order within 30 seconds. The command creates a new local profile.
3. Run the check and play every key once, including black keys. Vary velocity and press and release sustain if available.

```sh
keys-midi learn --input "Your MIDI input" --width-mm 870 --save piano.local.json
keys-midi check --profile piano.local.json --seconds 90
keys-midi monitor --profile piano.local.json
```

The check reports missing releases, out-of-range notes, channels, velocity range and pedal activity locally. A successful sweep verifies note input only. Check the overlay and each sound route separately. Set the optional top-level `channel` to 1–16 to isolate one input channel.

**For XR developers** — `keys-midi layout --profile piano.local.json` prints JSON. Each key provides a MIDI number, name, black/white flag, center from the left edge, width and depth in millimetres. Divide by 1,000 for metres. Align the back edges of the keys to a common line. Tune `white_depth_mm`, `black_depth_mm` and `black_ratio` for mini keys or a different keybed. The layout assumes uniform white keys and centered black keys. Headset pose calibration stays in the XR app.

If the Keys Copilot PC bridge already owns the keyboard, use `keys-midi monitor --bridge 9000 --profile piano.local.json`. This subscribes to the bridge's local JSON event stream without opening a second keyboard connection. The bridge omits input channels, so use channel 1 or omit the channel filter. The monitor is also available as local JSON at [layout](http://127.0.0.1:8765/layout) and [state](http://127.0.0.1:8765/state).

## Map sound sources

Copy the `routes` object from [studio.json](examples/studio.json) into your learned profile. Replace example output names with **exact** names from `keys-midi ports`. Keep only the destinations you use.

| Destination | What to configure |
| --- | --- |
| Ableton Live | Create a virtual MIDI port. In Live, enable Track input for it. Load one instrument per MIDI track, choose that port under MIDI From, select a different input channel per track and set Monitor to In. [Live routing guide](https://www.ableton.com/en/manual/routing-and-i-o/) |
| Hardware keyboard or module | Choose its MIDI output port and receive channel. Use its MIDI implementation chart for optional bank and program numbers. A controller without a sound engine needs an external instrument. |
| Software synth | Choose the synth's MIDI input as the router's destination. Enable the same channel and load a patch, or specify a supported program. |

```sh
keys-midi monitor --profile piano.local.json --allow-output
```

Choose a source in the monitor and play a physical key. **Monitor only** stops forwarding. For a fixed route, use `--sound "Piano / Live"` instead of `--allow-output`. Switching releases notes on the old destination. Play again to hear the new route. After an input disconnect the app retries the input and returns to monitoring. Select a sound again after reconnecting.

- Live routes send notes to prepared tracks. They don't install instruments, load plug-ins or edit clips. Pipa and guzheng require your own sounds.
- Channels use **1–16**. Bank MSB, bank LSB and program use **0–127**. For a chart numbered 1–128, subtract one from the displayed program. The GM flute example uses 73 for [display number 74](https://data.yamaha.com/download/files/2092391#page=74). A manufacturer-specific patch may use different values.
- MIDI carries performance data. Listen through the selected instrument's audio output. Avoid duplicate direct monitoring, MIDI echo and loops through a virtual port. Use a dedicated destination channel for each route.
- The router forwards note presses, releases and binary sustain. It merges accepted input channels onto the selected output channel. Controller-specific SysEx, MPE expression and automatic patch discovery are outside this release.

## Use with an MCP client

Point the client's stdio configuration to the installed executable and an absolute profile path. The learned profile contains your input port.

```json
{
  "mcpServers": {
    "keys-copilot-midi": {
      "command": "keys-midi",
      "args": ["mcp", "--profile", "/absolute/path/piano.local.json", "--monitor-port", "8765"]
    }
  }
}
```

| Tool | Result |
| --- | --- |
| `list_midi_devices` | Local MIDI inputs and outputs |
| `keyboard_layout` | Key geometry for your display |
| `performance_state` | Held keys, durations, velocity, sustain and the last 12 releases |
| `sound_sources` | Configured routes and current selection |
| `select_sound` | Switch to a configured name or `monitor`, only with `--allow-output` |

Append `--allow-output` to the arguments to enable switching in MCP and the optional monitor. Try asking “Which keys am I holding?” or “Switch to Flute / Live.” The MCP process serves its own monitor, so stop any separate monitor using the same port. MCP reads snapshots. The MIDI callback handles live routing.

## Compatibility and tests

Designed for chromatic piano keyboards exposed as MIDI inputs by the host. USB, DIN adapters and wireless devices depend on their drivers. A MIDI port alone cannot establish the physical dimensions or available sounds.

The original Keys Copilot XR workflow used a Roland GO:KEYS 5. This standalone package still needs physical validation across models. Automated tests cover all 8,256 contiguous ranges in MIDI 0–127, simulated routing, bridge events, the local HTTP API and an MCP stdio client. These tests measure software behavior, not market coverage.

Run `python -m pip install pytest` and `python -m pytest -q` after installing the MCP extra. To contribute a hardware result, include the model, OS, connection, key count and check results. Report physical alignment and patch switching separately. Leave out serial numbers and local paths.

## License

[MIT](LICENSE) applies to this directory. This standalone implementation adapts the key geometry and bridge event conventions from Keys Copilot. The XRC project, music, plug-ins, samples and commercial software are distributed separately.
