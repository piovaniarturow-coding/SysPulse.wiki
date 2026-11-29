# Testing and releases

## Local verification on Linux

From the extracted project root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
python -m pytest -q
ruff check syspulse tests
syspulse
```

Open `http://127.0.0.1:8765`. Check live updates, themes, process search and CSV export, then stop the service with Ctrl+C.

## Release checklist

- [ ] Review the code and the MIT copyright notice.
- [ ] Run the tests and Ruff; record actual results.
- [ ] Check the browser dashboard and CSV export.
- [ ] Verify supported platforms and optional sensors where applicable.
- [ ] Build and smoke-test the supplied Docker configuration.
- [ ] Review `docs/release-checklist.md` in the source repository.
- [ ] Inspect GitHub Actions results rather than assuming success.
- [ ] Confirm documentation matches the reviewed source.

The publication guide proposes tag `v0.1.0`. Mark the release as a pre-release if platform, browser or Docker validation remains pending. No test counts, coverage or successful CI results are asserted here.

## Contributing

For a proposed change, explain the problem and expected behavior, include reproducible steps, add relevant tests and run the local checks. Do not include sensitive telemetry in issues or pull requests. Follow any contribution policies in the source repository.
