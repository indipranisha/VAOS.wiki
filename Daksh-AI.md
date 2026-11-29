# Daksh-AI — VAOS 1.3.27

Open **Settings → Daksh-AI → Engine controls** to start or stop the background engine. The choice survives restart. Stop pauses supervision and schedules and cancels adviser workers; detector training continues. Required preflight safety checks remain available.

Clicking Update best.pt opens **Daksh suggests:**. Review requested/recommended batch, image size, workers, precision, confidence and reasons. Manual choices remain subject to resource limits. Automatic checkpoint-stop requests require the separate supervision option; no silent mid-run batch changes occur.

## Calibration and training history

Hardware calibration uses an isolated bounded workload and waits for idle training/video resources. Manual/scheduled retraining, incident history and candidate promotion/rollback are in the same Settings section.

**Import previous training history & train Daksh** reads numeric CSV/YAML companions from configured run directories. It does not deserialize old binary checkpoints. Repeated imports do not duplicate run/epoch records. Historical duration candidates remain experimental and cannot replace the safety predictor when memory/hardware provenance is absent. Measured calibration and held-out evaluation remain necessary for safety promotion.

An earlier exploratory local rebuild used 223 epochs from eight runs and produced a roughly 142 KiB duration candidate. Those historical measurements do not establish current registry state or universal hardware safety. Inspect your installed registry and held-out validation before promotion.

## Integration and requirements

The Training API/MCP group exposes engine start/stop, history status/import/retraining, policy, jobs, schedules, registry and incidents. MCP writes require exact-request human approval. Read-only access cannot perform mutations.

[Guide](https://github.com/indipranisha/VAOS/blob/v1.3.27/docs/DAKSH_AI.md) · [FRS](https://github.com/indipranisha/VAOS/blob/v1.3.27/docs/TRAINING_ADVISER_FRS.md) · [SRS](https://github.com/indipranisha/VAOS/blob/v1.3.27/docs/TRAINING_ADVISER_SRS.md)

[[Home]] · [[Release-1.3.27]] · [[Training-and-review]]

## Runtime upgrade provenance

Ultralytics 8.4.220 changes the runtime signature. Historical records remain stored, but old-runtime calibration may fall back to heuristics until a new bounded calibration is measured. The memory guard may correctly refuse calibration on a busy host; do not bypass it. New batch settings take effect at a supported checkpoint resume rather than silently changing a running epoch. See [[Runtime-upgrades]].
