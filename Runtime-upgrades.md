# Detector runtime upgrades — 1.3.27

New images and optional detector setup pin **Ultralytics 8.4.220**. Install it with
`--no-deps` after the supported detector prerequisites so contrib-headless OpenCV
and `cv2.face` remain available. Keep the validated platform-specific PyTorch and
torchvision pair. This pin does not replace packages in a running environment.

## Safe activation

1. Finish training, or request the supported checkpoint stop and verify the checkpoint.
2. Back up private configuration, databases, models and manifests. Preserve local work.
3. Stop the affected services in a maintenance window. Install from tag `v1.3.27`.
4. Follow the platform installation guide and verify imports, `cv2.face`, checkpoint loading and the intended accelerator.
5. Restart and check health, About, data readiness and API/MCP capabilities at the actual printed port.
6. Measure bounded calibration under the new runtime when resources are idle. Do not bypass pressure guards.

## Compatibility evidence and boundaries

Native Apple Silicon CPU tests loaded an immutable 80-class checkpoint and resumed
an 8.4.183 synthetic checkpoint under 8.4.220, retaining optimizer state and changing
batch 1→2. The production Linux CPU-container gate independently trains, saves,
resumes and calibrates with one CPU thread and verifies unchanged model weights.
These checks establish compatibility for the tested paths, not model accuracy,
throughput or certification of every accelerator.

Native MPS/CUDA acceptance remains required on the target device. The active
installation's old runtime and MPS job were preserved during publication.
Upstream COCO evaluation changes require library-version provenance when comparing
mAP across versions. Daksh runtime signatures may require fresh calibration.

[Exact compatibility report](https://github.com/indipranisha/VAOS/blob/v1.3.27/docs/ULTRALYTICS_UPGRADE_8.4.220.md) · [Installation](https://github.com/indipranisha/VAOS/blob/v1.3.27/docs/INSTALLATION.md) · [Platform matrix](https://github.com/indipranisha/VAOS/blob/v1.3.27/docs/PLATFORM_SUPPORT.md)
