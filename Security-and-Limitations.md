# Security and limitations

SysPulse is a local-first monitor. It is local-only by default and has no authentication. **Do not expose the dashboard, REST API or WebSocket service to the public internet.**

## Operational boundaries

| Area | Limitation |
| --- | --- |
| Access control | No built-in authentication |
| History | Bounded in memory; reset when the service stops |
| Processes | Read-only inspection |
| Hardware sensors | Platform and hardware dependent |
| Containers | Full host metrics are not guaranteed |
| Release validation | Platform, browser and Docker checks must be verified before claims are made |

## Safe operation

Keep access restricted to the intended local environment. Review port bindings and container permissions. System telemetry and process information may reveal details about a machine; review exports before sharing them.

These recommendations do not imply a security audit or production readiness. If remote access is needed, treat authentication, transport protection and authorization as separate design requirements rather than assuming they exist in SysPulse.

Report suspected vulnerabilities privately through the repository's available security reporting mechanism, if enabled. Avoid posting sensitive machine data or credentials in public issues.
