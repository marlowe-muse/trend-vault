---
type: trend
categories: [gaming]
tags: [gta-6, compatibility-layer, dmca, victory]
origin: /v/
first_seen: 2026-11-25
added: 2026-12-02
status: active
---

# VIctory

The main compatibility-layer effort for running GTA VI on PC — running
the Xbox build's x86-64 code directly on Windows, rather than true
recompilation. The leaderboard leader before Take-Two's Dec 1 DMCA wave.

## What happened

- **Upstream (Marvisak):** menus at 30 FPS; first-mission intro drawn at
  1–2 s/frame (unlit); jet-ski run 19–23 FPS, town ~12 FPS (Nov 26
  footage). **Removed Dec 1, 2026** in the second DMCA wave (~2,700-repo
  fork network).
- **VIctory-NVIDIA:** 25–30 FPS with frame generation, DLSS/FSR3 FG,
  hardware ray tracing (DXR 1.1, all 14 ray-query shaders) in
  v2026.11.30.03, 80% story claimed. **Removed Dec 1** (~3,400-repo
  network).
- **Survivors and forks:** Foxhound (now the most advanced live build),
  VIctory-xmem (Linux, claims 2× FPS), VIctory-SandBar (+17% FPS claim),
  ReVIctory, Mandy.
- All frame rates self-reported and unverified; no stable 30 FPS build.

## Related notes

- [[GTA VI recompilation]] — the tracker for the whole effort
- [[GTA VI launch]]
