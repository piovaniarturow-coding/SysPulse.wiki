# Dashboard and processes

The web dashboard provides a live view of system telemetry at the local address `http://127.0.0.1:8765` after starting SysPulse.

## Live view

Use the charts to follow changes in resource use over time. The dashboard also supports configurable resource warnings. A warning is an indicator to investigate, not proof of a fault or a replacement for an alerting service.

## Process list

The process view is read-only and supports filtering and sorting. Use search to narrow the list and sorting to inspect relevant entries. It is an inspection interface, not a process manager: do not expect it to terminate or modify processes.

## Appearance

Light and dark themes are available. Verify that charts, process rows and controls remain readable in both themes on your browser.

## Quick smoke test

1. Start the service and open the dashboard locally.
2. Observe live changes in the charts.
3. Search for a process and try sorting the list.
4. Switch themes and confirm that the view remains usable.
5. Export CSV and inspect the resulting file.

See [Metrics and Sensors](Metrics-and-Sensors) for the monitored resources and [History and CSV Export](History-and-CSV-Export) for historical data.
