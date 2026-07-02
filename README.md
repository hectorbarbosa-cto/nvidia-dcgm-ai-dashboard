# NVIDIA GPU for AI Workloads — Efficiency, Cost & Health (Grafana + DCGM)

Most GPU dashboards tell you the GPU is *busy*. This one tells you whether it's doing
**useful AI work**, what it **costs**, and whether the hardware is **degrading**.
Built to run 100B+ parameter LLMs on self-hosted hardware, and battle-tested there.

> **Grafana.com catalog:** [dashboard 25526](https://grafana.com/grafana/dashboards/25526/)

<!-- Uncomment when screenshots land:
![Dashboard overview](screenshots/overview.png)
-->

## The three questions it answers

**1. Efficiency — busy ≠ working.** `GPU Util` can read 100% while tensor cores sit
idle (memory-bound pipelines, slow dataloaders). The paired distribution heatmaps —
GPU Util vs **Tensor Core Activity** (`DCGM_FI_PROF_PIPE_TENSOR_ACTIVE`) — expose that
gap at a glance, plus a full engine breakdown (graphics engine, DRAM, copy, NVENC/NVDEC).

**2. Cost — kWh, not just watts.** Energy consumed over the selected time range
(`DCGM_FI_DEV_TOTAL_ENERGY_CONSUMPTION`), so you can price a fine-tuning run or an
inference session directly from the dashboard. Per-interval energy series included.

**3. Health — catch dying VRAM early.** Correctable/uncorrectable remapped rows and
row-remap failures (the early warning that matters on second-hand GPUs), PCIe replay
counter for link integrity, plus thermals for GPU core and memory.

## Sections

Header stats · 1 Utilization & load (heatmaps + engines) · 2 VRAM (used/free/reserved)
· 3 Thermals · 4 Energy (kWh) · 5 Clocks · 6 PCIe · 7 Health/RAS · vGPU license status

## Requirements

- [dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter) with **profiling (DCP)
  metrics enabled** — the `DCGM_FI_PROF_*` panels need them in your collectors CSV
- Prometheus scraping dcgm-exporter
- Grafana 10+ (built on 12.x)

## Import

- **By ID (easiest):** Grafana → Dashboards → New → Import → paste **`25526`** →
  pick your Prometheus datasource.
- **From this repo:** grab [`dashboard.json`](dashboard.json) — it is packaged for
  sharing, so the import screen will prompt you for your datasource.
- Multi-GPU works out of the box: the `GPU (UUID)` variable is multi-select with *All*.

## Author

**Héctor Barbosa** — CTO & Solutions Architect (Zaragoza, Spain).
AI implementation, cloud architecture and technical due diligence:
[barbosa.com.es](https://www.barbosa.com.es/) · [English](https://www.barbosa.com.es/en/)

## License

MIT — use it, modify it, ship it.
