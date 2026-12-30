# Console Visual Redesign — Presentation Evidence

This directory stores freshly rendered before-and-after screenshots and verification provenance for the **Safety & Release-Gate Audit Report** modernization of `docs/release-review.template.html` (and regenerated `docs/release-review.html` + `docs/release-review-manifest.json`).

## Separation From Historical Acceptance Evidence

All historical model trials, seals, release lifecycles, `docs/historical-artifacts.json` records, and historical screenshots under `docs/images/live-release/**` remain **preserved byte-for-byte**.

## Preview Inventory

- `before-desktop-1440.png` / `after-desktop-1440.png`: Default full-acceptance configuration (`48/48` tasks) at `1440x1000`.
- `before-failure-1440.png` / `after-failure-1440.png`: Initial failing configuration (`qwen3-v1/qwen3-14b-authority-facts-v4`) filtered to unsuccessful tasks only (`TASK FAILED`).
- `after-mobile-390.png` / `after-mobile-320.png`: Responsive narrow-viewport audit with zero horizontal overflow.
