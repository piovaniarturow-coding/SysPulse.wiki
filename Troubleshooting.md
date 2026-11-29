# Troubleshooting

| Symptom | Suggested checks |
| --- | --- |
| `syspulse: command not found` | Activate `.venv` and reinstall from the project root using `python -m pip install -e '.[dev]'`. |
| Dashboard does not load | Confirm the service is running and open `http://127.0.0.1:8765` on the same machine. Inspect terminal errors and check whether the port is occupied. |
| Charts stop updating | Check the service log, refresh the local page and inspect browser connection errors, including the WebSocket connection. |
| Process search appears empty | Clear the filter and check whether process information is available in the current environment. |
| Temperature or GPU readings are missing | Verify hardware, platform and sensor availability. These readings are optional. |
| History disappears after restart | Expected: history is stored in memory. Export before stopping if you need to keep data. |
| Container readings differ from host | Expected possibility: container mode does not guarantee full host metrics. Compare with native execution. |
| Tests or lint cannot run | Install the development extra and inspect the actual dependency or tool error. |

On Linux, `ss -ltnp` can help inspect listening TCP sockets if the dashboard port seems unavailable. Do not terminate an unrelated process or expose the service publicly to resolve a local connection issue.

When reporting a problem, include the project revision, operating system, Python version, native/container mode and a minimal sanitized error. Avoid attaching private process lists or raw sensitive telemetry.
