# Training and review — 1.3.3

## Detection page

Open **Detection** in the main navigation for Reviewed Samples, 01 / COLLECT Live samples and 02 / CONFIRM Review detections. Class distribution opens in a same-page modal with CSV/JSON exports.

## Review detections

Click a sample to open the enlarged preview. Previous/Next and left/right arrow keys browse images on the current filtered page. Click or scroll the image to zoom; Escape closes it. Each preview includes source, timestamp, confidence, review state and video timestamp when available. Detection boxes use stored coordinates and require the updated backend.

Approve, Reject, Correct label, Don’t know and Save for later are available inside the preview. Saving a review refreshes the list while keeping the preview open.

## ML TRAINING

The former “03 / TRAIN / Custom detector” card is now **ML TRAINING** and fills the training workspace width. Dataset readiness and training maturity remain above it. Collection/review data still feeds the same training APIs.

## Status refresh and ETAs

Open Settings → Detection → 3 · Processing and performance → Training status refresh. Choose 1–10 seconds and save engine controls. Default: 5 seconds. Refresh Training after saving; browser preferences provide compatibility with older services. Faster polling adds CPU/database/browser work and does not make training faster.

Both ETAs use current batch progress and recent speed over up to two minutes. Validation and checkpoint time are additional. The page shows the last batch-progress time and waits for new progress when estimates become stale. The current epoch bar includes approximate image counts derived from batch size.

## Resource management

Run only one GPU training job at a time. The updated standalone helper participates in Daksh resource leases. Older already-running helpers cannot gain this coordination until restarted. Stop safely and retain a checkpoint before switching jobs. Process suspension retains GPU memory; a restart loses suspended process state. Resume from a saved training checkpoint rather than starting a fresh run when continuity is intended.

GPU training uses bounded image workers and memory-aware batch defaults. High RAM allocation alone does not guarantee higher throughput. Keep headroom for the operating system. CPU video analysis can compete with training for CPU and memory resources.

[[Home]] · [[Release-1.3.24]]
