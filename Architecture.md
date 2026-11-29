# Architecture

SysPulse combines Python system monitoring, a FastAPI service, WebSocket streaming and a browser dashboard built with vanilla JavaScript. The following diagram is a conceptual view of the documented capabilities, not a verified source-module or deployment diagram.

```mermaid
flowchart LR
    H[System resources and processes] --> T[Telemetry collection]
    T --> B[Bounded in-memory history]
    T --> A[FastAPI service]
    B --> A
    A --> R[REST interface]
    A --> W[WebSocket streaming]
    R --> D[Browser dashboard]
    W --> D
    D --> E[CSV export workflow]
```

| Responsibility | Purpose |
| --- | --- |
| Telemetry collection | Read system resource and optional sensor information |
| History | Retain a bounded set of readings in memory |
| API service | Provide REST and streaming interfaces |
| Dashboard | Present charts, themes and process controls |
| Export | Provide CSV output for offline inspection |

History is volatile across service restarts. Process inspection is read-only. Sensor availability depends on the platform and hardware. The diagram does not establish internal threading, scheduling, endpoint names or the placement of CSV serialization.

For API contract details, inspect the implementation as described in [API and WebSocket](API-and-WebSocket).
