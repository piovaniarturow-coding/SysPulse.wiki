# Getting started

This procedure uses the extracted `SysPulse/` project on Linux. It assumes Python 3, pip and virtual environment support are available. The exact supported Python versions are defined by the project's packaging metadata, not by this guide.

## Install

From the directory containing the extracted project:

```bash
cd SysPulse
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
```

The development extra is used here because it is the installation path documented in the publication guide.

## Start the monitor

```bash
syspulse
```

Open <http://127.0.0.1:8765> in a browser on the same machine. Confirm that the dashboard loads and resource readings update. Try switching themes, searching processes and exporting CSV. Stop the service using Ctrl+C in the terminal.

## Next steps

- [Dashboard and Processes](Dashboard-and-Processes) explains the interactive interface.
- [Metrics and Sensors](Metrics-and-Sensors) describes available readings.
- [Security and Limitations](Security-and-Limitations) explains why the dashboard must not be publicly exposed.

For development checks, see [Testing and Releases](Testing-and-Releases). For installation errors, see [Troubleshooting](Troubleshooting).
