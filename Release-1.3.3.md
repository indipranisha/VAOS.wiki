# VAOS 1.3.3 — stable

Published release: [v1.3.3](https://github.com/indipranisha/VAOS/releases/tag/v1.3.3).

- Renamed the detector training card to **ML TRAINING** and retained full-width layout.
- Detection owns collection, reviewed samples, class distribution and review/zoom actions.
- Daksh-AI includes persistent engine Start/Stop in Settings, preflight recommendations, ongoing supervision, calibration/history retraining, schedules and controlled candidate promotion/rollback.
- Runtime, About fallback, package, CLI, metadata, documentation and release tag use 1.3.3.
- Local acceptance: **388 Python tests and 8 JavaScript tests passed**. A versioned CLI wheel was built. All six [application/MCP CI jobs](https://github.com/indipranisha/VAOS/actions/runs/45758496623) passed on Windows, macOS and Ubuntu. CI runs isolated OS/MCP contracts; physical GPU certification and universal adviser accuracy are not implied.

See [release notes](https://github.com/indipranisha/VAOS/blob/v1.3.3/docs/RELEASE_NOTES_1.3.3.md), [validation](https://github.com/indipranisha/VAOS/blob/v1.3.3/docs/VALIDATION_1.3.3.md), [API](https://github.com/indipranisha/VAOS/blob/v1.3.3/docs/API.md) and [MCP](https://github.com/indipranisha/VAOS/blob/v1.3.3/docs/MCP.md).

Finish active jobs, back up data and preserve local changes before upgrading. Restart services to activate the new backend; verify the running version afterward. Installation remains manual. Live training weights and local credential/data files are excluded from the release commit.

[[Home]] · [[Daksh-AI]] · [[Training-and-review]]
