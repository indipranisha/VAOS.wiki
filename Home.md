# VAOS — Video Analytics Operating System

Current documented release: **[v1.2.18](https://github.com/indipranisha/VAOS/releases/tag/v1.2.18)**. See [[Release-1.2.18]] and [[Training-and-review]].

VAOS is a self-hosted, local-first video analytics application for camera monitoring, object detection, tracking, dataset preparation and custom model training. Processing and application records are managed on the VAOS host.

## Creator and community

**Prateek Dubey — Founder and Original Creator**

VAOS was originally created by Prateek Dubey and is developed with contributions from the open-source community.

- [Creator website](https://prateekdubey.in)
- [LinkedIn](https://www.linkedin.com/in/progressiveprateek)
- [Source repository](https://github.com/indipranisha/VAOS)
- [Contribution guide](https://github.com/indipranisha/VAOS/blob/v1.2.18/CONTRIBUTING.md)

Community contributions include code, reviews, testing, documentation and usability improvements. Creator attribution complements contributor credits and existing copyright notices.

## What VAOS provides

| Area | Purpose |
| --- | --- |
| Control room | Camera health, events and operational controls |
| Video review | Review recorded video through the application workflow |
| ML training | Collect and review object samples, select prepared data and train a custom detector |
| Dataset preparation | Import and validate supported datasets before training |
| Tracking rules | Configure camera-scoped object count and dwell rules |
| Hardware | Inspect available CPU/GPU information and measured telemetry |
| Statistics and observability | Inspect runtime, training and API activity |
| API and MCP | Connect authorized applications and AI agents through controlled access |

Availability depends on the installed version, optional dependencies and hardware. Consult the documentation for the branch or release you install.

## Getting started

1. Read the [installation guide](https://github.com/indipranisha/VAOS/blob/v1.2.18/docs/INSTALLATION.md) and select the instructions for your operating system.
2. Install the required Python environment and dependencies for your chosen release.
3. Start VAOS using the launcher supplied with that version. Keep the launcher running while using the application.
4. Open the dashboard address printed by the launcher and sign in with your configured administrator credentials.
5. Configure cameras, inspect hardware availability and begin reviewing samples or preparing datasets.

The 1.2 development line includes the cross-platform `start_vaos.py` launcher. It selects an available dashboard port matching `8xx0` (xx from 11 to 99), unless an explicit admin port is supplied. Follow the printed URL; do not assume port 8000. The camera service normally uses port 8001.

## Dataset and training workflow

1. Import or download a supported dataset in Dataset preparation.
2. Run preparation and validation. A completed download alone does not establish that the dataset is validated for training.
3. Review preparation results and resolve missing files, invalid labels or incompatible formats.
4. Select the prepared dataset on ML training, choose the device and epoch count, and start training.
5. Inspect training activity and validation metrics. Review class coverage and data quality before interpreting model performance.

Human review distinguishes confirmed/corrected samples from rejected or unresolved samples. In the 1.2 development line, the Reviewed samples card opens class distribution in a modal with search and CSV/JSON exports. Reviewed-crop counts and saved-model annotation counts use separate totals.

## Hardware and telemetry

VAOS supports CPU execution and conditional accelerator use, including NVIDIA CUDA and Apple MPS where the installed dependencies and runtime support them. Telemetry varies by operating system and device. Missing temperature or utilization measurements should be treated as unavailable, not as zero. Consult the [platform support matrix](https://github.com/indipranisha/VAOS/blob/v1.2.18/docs/PLATFORM_SUPPORT.md) for validation boundaries.

## API and AI-agent access

Configure integrations in **Settings → API and AI agent access**. Grant only the endpoint groups and access required by the client. Keep tokens private and out of repositories and screenshots. MCP is an optional local stdio bridge; its operations follow the application's live policy and approval requirements.

- [API guide](https://github.com/indipranisha/VAOS/blob/v1.2.18/docs/API.md)
- [MCP guide](https://github.com/indipranisha/VAOS/blob/v1.2.18/docs/MCP.md)

## Versions and updates

Use [GitHub Releases](https://github.com/indipranisha/VAOS/releases) and release notes to identify published versions. A development branch or locally incremented version is not necessarily a published release.

The local 1.2.5 development implementation adds background stable-release checks, a dismissible banner and links to release instructions. Installation remains manual; one-click installation and rollback are not yet enabled. These changes may not be present on the default branch or in a published release.

Finish active jobs and preserve local changes before upgrading. Back up configuration and application data, follow the selected release's installation instructions, then verify service health. A running process can retain an older backend version until restarted.

## Data, deployment and responsible use

VAOS stores configuration, records, datasets, samples, models and logs in its configured data directory. Back up that directory and verify restoration before major upgrades. Keep administrator access protected. Use informed consent and appropriate authorization for enrollment and biometric processing.

For production deployment, follow the repository's deployment and security documentation. Hardware support and CI checks do not certify accuracy for every camera, dataset or operational setting.

## Help and contribution

- [Documentation index](https://github.com/indipranisha/VAOS/tree/main/docs)
- [Report an issue](https://github.com/indipranisha/VAOS/issues)
- [Security policy](https://github.com/indipranisha/VAOS/blob/v1.2.18/SECURITY.md)
- [Contribution guide](https://github.com/indipranisha/VAOS/blob/v1.2.18/CONTRIBUTING.md)

When reporting problems, include the installed and running versions, operating system, reproduction steps and redacted logs. Do not include passwords, API tokens, camera tokens or personal data.

## License

Consult the **LICENSE file for the exact release or branch you use**. This wiki does not override the license distributed with the software. Third-party models, datasets and dependencies have their own terms.
