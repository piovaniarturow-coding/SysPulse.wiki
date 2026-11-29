# API and WebSocket

SysPulse uses FastAPI and exposes REST endpoints and WebSocket streaming alongside its browser dashboard.

| Interface | Role |
| --- | --- |
| REST API | Request/response access to the monitoring service |
| WebSocket | Live streaming of telemetry |
| Browser dashboard | Human-readable charts and process inspection |

## Discover the actual interface

Start the service locally. Inspect the FastAPI route definitions and the dashboard's JavaScript to identify REST paths, WebSocket paths, response fields and message formats. FastAPI commonly exposes interactive documentation at `/docs` and a schema at `/openapi.json`; these are framework defaults, not confirmed SysPulse routes. Try them only against your local instance if enabled.

WebSocket message formats should be checked in the implementation or browser network inspector; OpenAPI does not by itself describe WebSocket messages.

## Integration considerations

When writing a consumer, validate payloads, handle disconnects and reconnects, and distinguish missing readings from real zeros. These are recommended consumer practices, not documented guarantees about SysPulse's protocol.

Do not expose either interface to the public internet. The service has no authentication. See [Security and Limitations](Security-and-Limitations).

Exact endpoints, payload schemas, error codes and connection behavior are not specified by the publication guide and are intentionally not invented here.
