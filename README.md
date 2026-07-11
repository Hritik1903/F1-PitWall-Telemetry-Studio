# F1 PitWall Telemetry Studio 📡🏎️

![F1 PitWall Telemetry Studio Header](./resources/header.png)

F1 PitWall Telemetry Studio is a Python project for replaying previously recorded Formula 1 timing and telemetry data as a simulated live WebSocket broadcast. It is designed for testing dashboards, overlays, visualizations, and other client applications that need a realistic motorsport data feed without requiring access to live telemetry.

It combines a CLI session picker, FastF1-powered data download pipeline, cached replay files, and a replay broadcaster with channel-based subscriptions for telemetry, leaderboard, race control, weather, and lap updates.

## Features

- Interactive terminal flow for selecting a season, weekend, and session
- FastF1-backed session download and cache generation
- Local WebSocket broadcaster for replaying cached sessions
- Channel subscriptions for telemetry, leaderboard, weather, lap, and race control data
- Terminal replay controls for play, pause, seek, restart, and speed changes

![Diagram of F1 PitWall Telemetry Studio](./resources/diagram.png)

## Requirements

- Python 3.11+

## Installation

Install from the repository root:

```bash
python3 -m pip install .
```

For local development:

```bash
python3 -m pip install -e ".[dev]"
```

## Data storage

By default, F1 PitWall Telemetry Studio stores data outside the repository:

- macOS/Linux: `~/.config/f1-pitwall-telemetry-studio`
- Windows: `%APPDATA%\f1-pitwall-telemetry-studio`
- FastF1 cache: `<app-data>/.fastf1-cache`
- Replay cache: `<app-data>/computed_data`

You can override the root app-data directory with:

```bash
export F1_PITWALL_TELEMETRY_STUDIO_HOME=/path/to/f1-pitwall-telemetry-studio-data
```

## Usage

Launch the interactive CLI:

```bash
f1-pitwall-telemetry-studio
```

Top-level help:

```bash
f1-pitwall-telemetry-studio --help
```

Run the replay broadcaster directly:

```bash
f1-pitwall-telemetry-studio replay --help
f1-pitwall-telemetry-studio replay --data-file /path/to/session.json --speed 1.0 --autoplay
```

You can also use the package module entrypoint:

```bash
python3 -m f1_pitwall_telemetry_studio replay --help
```

## Example project

The example project in [`examples/driver-telemetry-trace`](./examples/driver-telemetry-trace/README.md) demonstrates how to connect to the WebSocket server and subscribe to telemetry channels for a single driver, then print a trace of speed, throttle, brake, and gear data for each frame.

You can run the example with:

```bash
cd examples/driver-telemetry-trace
python3 main.py --driver VER
```

## Replay controls

- `play`
- `pause`
- `ff`
- `rw`
- `restart`
- `speed <value>`
- `faster`
- `slower`
- `status`
- `help`
- `quit`

## WebSocket channels

| Channel | Description |
| --- | --- |
| `telemetry.drivers` | Full-field telemetry payload for all drivers on each frame. |
| `telemetry.drivers.{DRIVER_CODE}` | Telemetry for a single driver, for example `telemetry.drivers.VER`. |
| `telemetry.weather` | Weather snapshots when weather data is present on a frame. |
| `telemetry.lap` | Current lap and elapsed replay time for each frame. |
| `leaderboard` | Derived leaderboard snapshot including driver order and gap-to-leader distance. |
| `race_control` | Race control and track status messages replayed at the correct point in the session timeline. |

Example subscription request:

```json
{
  "action": "subscribe",
  "channels": ["telemetry.drivers", "leaderboard", "race_control"]
}
```

## Repository layout

```text tr
f1-pitwall-telemetry-studio/
├── main.py
├── pyproject.toml
├── requirements.txt
├── INSTALL.txt
├── README.md
├── LICENSE
├── f1_pitwall_telemetry_studio/
│   ├── __init__.py
│   ├── __main__.py
│   ├── main.py
│   ├── cli_menu.py
│   ├── data_loader.py
│   ├── telemetry_broadcaster.py
│   └── lib/
│       ├── __init__.py
│       ├── season.py
│       ├── time.py
│       └── tyres.py
├── data-examples/
└── tests/
```

## Development

Run tests:

```bash
python3 -m pytest -q
```

Build distribution artifacts:

```bash
python3 -m build
```

## Notes

- Replay cache files are stored as JSON, not pickle, to avoid unsafe deserialization.
- Older `.pkl` replay/cache files are not loaded. Re-download a session to regenerate it as JSON.
- Leaderboard gaps are derived from replay frame position data and can be approximate around lap transitions.

## License

This project is licensed under the MIT License. See [`LICENSE`](./LICENSE).

## Disclaimer

Formula 1 and related trademarks are the property of their respective owners. This project uses previously recorded motorsport timing and telemetry data for development, experimentation, and educational purposes.

## F1 RaceTelemetry Studio  🏎️

This project was built using some of the code from the F1 RaceTelemetry Studio project, which can be found at: https://github.com/Hritik1903/F1-RaceTelemetry-Studio

The original project was created to replay Formula 1 telemetry data in a visual format using Python and FastF1. This project has been created essentially as a headless version of the original, focused on providing a WebSocket feed of telemetry and race control data for client applications to consume.

---

# F1 PitWall Telemetry Studio

A modified and extended version of the Open Pit Wall project with additional branding, enhancements, and ongoing development.

## Acknowledgements

This project is based on the open-source **Open Pit Wall** project created by **Tom Shaw**.


This repository includes my own modifications, including:

- Rebranding to **F1 PitWall Telemetry Studio**
- UI improvements
- Documentation updates
- New features and enhancements
- Future AI-powered telemetry analysis
- Future motorsport engineering tools

Developed and maintained by **Hritik Sharma**.
