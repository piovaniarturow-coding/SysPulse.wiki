# Docker and deployment

SysPulse provides native Python installation and Docker configuration. Start with the native Linux setup in [Getting Started](Getting-Started) to establish a working local baseline.

## Container review

Before using Docker, inspect the supplied container configuration for the image build, entry point, published ports, mounts and permissions. Use the actual project configuration rather than assuming a Compose service name or image tag.

Check that the dashboard is reachable only from the intended local machine and that charts update. Compare container readings with native readings on the same system: Docker mode does not guarantee full host metrics. Hardware sensor and GPU availability may differ.

## Security boundaries

- Do not publish the unauthenticated service to the internet.
- Do not add privileged mode or broad host mounts merely to obtain more metrics without understanding the security implications.
- Review port bindings and firewall rules before starting a container.

Docker validation is a release check. Do not treat the presence of configuration files as evidence that the image has been built or tested. See [Testing and Releases](Testing-and-Releases).
