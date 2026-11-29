# API and MCP — 1.3.27

VAOS exposes a protected REST API with a generated OpenAPI contract and a local
stdio MCP bridge. Configure the bridge using the administrator's Settings →
Integrations instructions. Tokens are scoped; do not publish their values.

The release includes **30 native MCP tools**. Newer controls include capability
discovery, compact host telemetry, sample listing/image retrieval/review,
readiness, training status, Daksh engine/jobs, update checks, storage limits,
range previews, external volumes and archive/delete job tracking.

Storage is a separate opt-in capability group. Existing tokens gain no automatic
storage access. Sensitive reads, sensitive actions, deletions and global read-only
mode are separate gates. MCP agent writes require a human to approve the exact
operation once; retry that operation with its approval ID. Agents cannot approve
their own requests. Browser login/logout and token administration stay human-only.

The broad legacy status response contains private camera information and requires
sensitive-read permission; use compact telemetry for non-private health checks.
The public `/health` response identifies health/version without private metrics.

- [API reference](https://github.com/indipranisha/VAOS/blob/v1.3.27/docs/API.md)
- [MCP setup](https://github.com/indipranisha/VAOS/blob/v1.3.27/docs/MCP.md)
- [Feature and permission matrix](https://github.com/indipranisha/VAOS/blob/v1.3.27/docs/API_MCP_FEATURES.md)

After upgrading source, restart services only when active jobs can safely finish
or checkpoint. A connected old process continues advertising its old capabilities.

## 1.3.27 contract compatibility

Tool names, request/response shapes and permission boundaries remain compatible with stable 1.3.24. No token gains new access automatically. The detector-library upgrade is an internal runtime change; calibration and metric provenance still include the library version.
