# History and CSV export

SysPulse keeps a bounded in-memory history for live charts and supports CSV export. The history is reset when the service stops; it is not a persistent time-series database.

## Export workflow

1. Run SysPulse and open the local dashboard.
2. Let the monitor collect readings for the period you want to inspect.
3. Use the dashboard's CSV export control.
4. Open the exported file and check its actual headers, timestamps and values before processing it elsewhere.

Save any needed exports before stopping the service. Treat exports as potentially sensitive system telemetry and review them before sharing publicly.

## Retention and compatibility

History is bounded, so do not assume that every reading since startup remains available indefinitely. The publication guide does not establish a numeric retention limit, CSV column schema or sampling interval. Consult the source for exact behavior in the checked-out release.

For live programmatic integrations, see [API and WebSocket](API-and-WebSocket).
