---
type: tracker
categories: [gaming]
tags: [gta-6, recompilation, leonida, pc-port, dmca]
origin: /v/
first_seen: 2026-11-25
added: 2026-11-26
status: active
---

# GTA VI recompilation

Tracking the community effort to get Grand Theft Auto VI running on PC —
both the true static recompilation project (Leonida) and the compatibility
layers actually putting frames on screen.

## Current status (Dec 16, 2026)

**Dec 15-16 fourth DMCA wave:** Take-Two notice Dec 15, processed Dec 16, blocked LarpCity (1,600+ forks), Foxhound (500+), VIctory-xmem (500+), ReVIctory (250+), Darner (200+) and smaller projects (~3,100+ forks; arithmetic total ~17,000 repos, no official cumulative count). VODKA unnamed, now leading still-public build (v0.7.5 Dec 15; PortWatch Lab ~93% RT-off ~34 reference fps, community estimate). Mandy resolved as removed (Dec 3 notice, README 404 Dec 4, still Removed Dec 16). No counter-notice restorations, no official PC announcement, no verified playable milestone. Leaderboard updated Dec 11: 92% on its own scale, led by blocked VIctory-NVIDIA. Warning unchanged: any GTA 6 PC download offer is empty/malware.

### Prior status (Dec 9, 2026)

**No playable recomp exists. Nothing legitimate to download.**

- **Dec 3, 2026 — third DMCA wave:** Take-Two filed 10 more notices;
  GitHub removed ~2,900–3,028 additional repositories. Targets included
  XCL (~1,200 repos) and ProjectLeonida/mandy (~1,200 repos), plus a
  macOS port attempt, a Linux effort, several VIctory variants,
  Xbox2Windows, OpenScarlett, ScarlettPort, TuxBox, and a fan recreation
  of the in-game arcade game Street Trash 3 Dezombifier. **Running total:
  ~13,800–13,900 repos** (3,007 on Nov 24 + ~7,850–7,900 on Dec 1 +
  ~3,000 on Dec 3). GitHub's note: it found *insufficient evidence for
  Take-Two's anti-circumvention claim* (all ten Dec 3 notices) but upheld
  other copyright claims. **No counter-notice restorations reported** for
  any network — only re-uploads under new addresses. The Dec 3 notices
  again describe ports being built "prior to Take-Two's commercial
  release"; some outlets read this as implicit acknowledgement of a
  planned official PC version, others as legal boilerplate. No date,
  specs, or store page in the filings.
- **Dec 1, 2026 — second, larger DMCA wave:** Take-Two filed 11 DMCA
  notices; GitHub removed ~7,800 repositories — more than double the Nov
  24 Leonida takedown (3,007 repos). Main casualties: [[VIctory]]
  (Marvisak; ~2,700-repo fork network) and VIctory-NVIDIA (~3,400 repos),
  plus ScarlettPort, Vice-Tay, Vilocity and others. GitHub's public DMCA
  record says it found *insufficient evidence for Take-Two's
  anti-circumvention claim* but upheld other copyright claims. Some teams
  are filing counter-notices, claiming their repos contain no proprietary
  Rockstar code. The scene did not die: Foxhound, VIctory-xmem, ReVIctory
  and Mandy are reported still live on GitHub.
- **Leonida** (ItsNotRexed/Leonida): static recompilation of the Xbox
  Series build. All 26,503 shaders extracted and translated to SPIR-V;
  package verification, models, textures, and audio export work. **The
  game does not boot yet.**
- **Nov 24, 2026:** Take-Two's DMCA notice took down 3,007 GitHub repos
  (the main repo and every fork). Original repo 404s; author NotRexed
  (reportedly 15) stepped away. Development continues in GPLv3 forks:
  ubiquitarianism/leonida ("Leonida Continued", now
  ProjectLeonida/mandy) and LeonidaReforge/Leonida. The project's
  Discord (~180k members) was taken down too.
- **Leonida Continued — status ambiguous after Dec 3, flag not adopt:**
  the gta6recomp leaderboard (updated Dec 4) lists the fork at 3,702★ and
  "Stage 4: First Frames," with its status table saying the game does not
  boot. The fork's README status table (measured Nov 28–29) reports
  open-world play at **16–18 fps rendered** on a Ryzen 5 7600X + RTX 4060
  Ti 16 GB at 1440p, ~15 fps held at 1440p, 28 fps *displayed* with frame
  generation (input still at rendered rate); AMD RX 6800: 14–16 fps
  walking downtown, ~13 driving, ~19 in the opening mission (Nov 30).
  Loading a save, walking, driving, HUD, map, pause menu reported
  working; story progress and long-session stability unmeasured.
  PortWatch Lab (Dec 5): 70.3% Lab score, 16.6 fps avg, 294 testers.
  **But:** the Dec 3 DMCA wave targeted ProjectLeonida/mandy (~1,200
  repos), and tracker pages published Dec 5 still list mandy with
  "Repository pushed, 2026-12-05," while gtahub.st lists it as a
  "private build" and FrameTicker's Dec 10 repo re-check does not mention
  mandy at all. Whether the public repo is currently live, re-uploaded
  under a new address, or gone could not be established — **unresolved**.
  The original Leonida never rendered gameplay (black boot window); its
  widely repeated 75.51% progress figure is self-reported and
  unverifiable. Leonida Reforge: no new progress this week.
- **Compatibility layers (VIctory and forks):** running the Xbox build's
  x86-64 code directly on Windows. As checked Dec 9: **Foxhound** 404'd
  Dec 5 (no DMCA notice naming it; cause unconfirmed) and was reachable
  again Dec 7 — still the most consistently public live build. README:
  median 30 fps cap over 20 min driving (Nov 28 build, RTX 4070 Super);
  ~20 fps median in a 0.8.3 test build. PortWatch Lab Dec 10: 65.6 score,
  15.7 fps over 595 reports from 725 testers. Known issue: faces/heads
  not drawn. **ReVIctory v0.9.0 (Dec 7)** claims ~45 fps median unlocked
  (45.4, up to 73) with hardware ray tracing on at 5120×2160 on an RX
  9070 XT, 61+ fps at 1080p — but PortWatch Lab measures 20.7 fps avg
  (81.5% score, 35 testers); conflict unresolved. **VIctory-xmem**
  (Linux/AMD, patched RADV driver): Lab Dec 5, 77.7–78.3%, 20.9 fps avg,
  186 testers, 0.39 crashes/hr — briefly the Lab leader Dec 4. **New
  entrants this week (all self-reported, unverified):** vodka (actiVIty
  #1 at 84%, 27 fps at 1280×720 indoors, Dec 7 bench), OceanDrive (83%,
  23.8 fps), Darner (83%, 26–30 fps in opening rooms on RTX 5070 with
  DLSS Quality at 1440p), Larp (median 23.4 fps on RTX 3070 Ti), Leila
  (joined Dec 6 at "world renders"), SlaktarnVI (Linux/AMD, joined Dec 9,
  README claims 46.2 real fps at 1440p on RX 9070 XT). Project Neptune
  and Whiplash are off-GitHub and not playable. **Leaderboard
  (gta6recomp.com, updated Dec 4 — stale):** overall 70%; leader listed
  as VIctory-NVIDIA (70%, DMCA'd), followed by Belobug (62%, removed)
  and Vice-Tay (60%); VIctory-Hydra (52%) leads the active public GitHub
  builds. Trackers disagree sharply on scoring — treat any single "%" as
  tracker-internal. klbf-lab's network (85 repos) was removed; its Nov 30
  build (prologue + first missions, 77-minute session, no crash) is still
  the last known milestone. ScarlettPort's network (282 repos) was
  removed Dec 1; last reported ~16–17 fps on an RTX 3060 walking
  (Nov 30). VIctory-NVIDIA shipped hardware ray tracing (DXR 1.1) in
  v2026.11.30.03 before being removed Dec 1. XCL's community board
  (Dec 2): 29 people report "world on screen," 3 report "playable"
  (unconfirmed), nobody reports "plays well." All self-reported,
  different scenes and hardware, so not directly comparable — and still
  nothing at a normal playable frame rate.
- **Nov 26–27, 2026 — CGBJ, clarified:** the private CGBJ build went
  public on GitHub Nov 26 and 404'd within the hour; no DMCA notice
  names it, so whether Take-Two acted or the team pulled it is
  unconfirmed. PortWatch relayed 25 fps in gameplay, but CGBJ's own
  dev log records **17.2–18.5 fps** on an RTX 5090 in short ~2-minute
  automated runs, with no real play recorded. PortWatch scored it
  91.5% complete / ~80% story; by Nov 28 its score had slipped to
  89.6%. TeK's Nov 26 multiplayer video on a private CGBJ fork (25–30
  fps, proximity voice chat) is **contested**: PortWatch rated the
  footage real, while a later analysis argues it is restaged retail
  console footage. No public build to test either way.
- **Nov 27, 2026 — Belobug removed:** GitHub removed the Belobug AMD
  repository and account for a Terms of Service violation (per
  PortWatch; GitHub publishes no notice for such removals). Its claimed
  ~22 fps average and 80% story progress are now unverifiable and
  untestable. ScarlettPort, a compatibility layer with a public
  launcher since Nov 27, reaches the opening area at ~7–8 fps on an
  RTX 3060 and says itself it isn't playable yet.
- **Official PC version:** not announced. GamesBeat reported Rockstar is
  targeting Q1 2027. Take-Two says it is beefing up defenses against
  AI-assisted reverse engineering.

## Milestone ladder

Groundwork → exe runs → first frame → main menu → in-game → 1st mission →
story mode → 30 FPS → stable release. Foxhound is the most consistently
public live build (~15.7 fps Lab-measured, ~20–30 fps self-reported in
its best sessions); ReVIctory claims ~45 fps in its README vs. 20.7 fps
Lab-measured. klbf-lab and VIctory-NVIDIA report first missions /
opening rooms at 16–30 fps (self-reported, frame generation in some
figures). Leonida Continued is listed at "First Frames" with a
README-reported open-world claim (16–18 fps) and an unresolved
public-repo status after the Dec 3 DMCA wave. No project has a stable
release or a verified full playthrough.

## Warnings

- Any site offering a GTA 6 PC download today is lying — every download
  promising one is empty or malware. Real projects publish source on
  GitHub only and ask you to supply your own copy.
- Much of the "running on PC" footage is compatibility layers, not true
  recompilation, and frame rates are often single digits.

## What to watch

- Whether the Dec 3 counter-notices restore any removed repos (none
  reported as of Dec 9; only re-uploads under new addresses)
- Whether mandy's public repo is live, re-uploaded, or gone after the
  Dec 3 wave — needs a direct repo check
- Independent verification of Leonida Continued's open-world claim
  (16–18 fps) vs. its own status table (does not boot)
- Resolution of the ReVIctory FPS conflict (README ~45 fps vs. Lab 20.7 fps)
- First boot of Leonida (or a fork) — now project-reported for the Continued fork; still needs independent confirmation
- Foxhound stability at ~15–20 fps and whether it survives the next DMCA wave
- A fork reaching stable, playable frame rates
- Whether CGBJ reappears publicly, and whether TeK's multiplayer claim holds up
- Take-Two legal action against the forks
- Official PC announcement from Rockstar

## Update log

- 2026-12-16: Fourth DMCA wave (notice Dec 15, processed Dec 16) — LarpCity, Foxhound, ReVIctory, Darner, VIctory-xmem blocked, ~3,100+ forks, arithmetic total ~17,000 repos. VODKA leading public build. Mandy resolved removed. Leaderboard Dec 11 at 92% own-scale. No restorations, no PC announcement. Sources: windowsforum.com, gta6smash.com, vgtimes.com, leonidaportwatch.com, portwatch.online, gta6recomp.com.
- 2026-12-09: Third DMCA wave Dec 3 — 10 notices, ~2,900–3,028 repos removed (XCL ~1,200, mandy ~1,200, OpenScarlett, ScarlettPort, TuxBox, Xbox2Windows, Street Trash 3 Dezombifier fan remake); total now ~13,800–13,900 repos. GitHub again found insufficient evidence for the anti-circumvention claim but acted on other copyright claims. No counter-notice restorations; only re-uploads. Mandy's public status unresolved after Dec 3. Foxhound 404'd Dec 5, back Dec 7, still most consistently public live build (Lab 15.7 fps). ReVIctory v0.9.0 (Dec 7) claims ~45 fps at 5K w/ RT; Lab measures 20.7 fps — conflict unresolved. New entrants: vodka (actiVIty #1, 84%), OceanDrive, Darner, Larp, Leila, SlaktarnVI — all self-reported. Leaderboard (Dec 4) stale; trackers now disagree sharply on scoring. Still nothing playable; no official PC announcement. Sources: sixstargames.com, pro-gamer.gg, leonidash.com, frameticker.com, gtahub.st, gtapcport.org, gta6recomp.com (Dec 4).
- 2026-12-02: Second DMCA wave Dec 1 — 11 notices, ~7,800 repos removed (VIctory, VIctory-NVIDIA, ScarlettPort, Vice-Tay, Vilocity); GitHub found insufficient evidence for the anti-circumvention claim but upheld other copyright claims; counter-notices being filed. Survivors: Foxhound (now most advanced live build, v0.8.3 claims ~25 fps), VIctory-xmem (Linux, claims 2× FPS), ReVIctory, Mandy. Leaderboard (Nov 30) is stale — its #1/#2 are removed repos. Leonida Continued open-world claim now flagged as conflicting with the fork's own status table. Still nothing playable; no official PC announcement. Sources: XDA Developers, Notebookcheck, TweakTown (Dec 1–2); gta6recomp.com (Nov 30).
- 2026-11-27: Leonida Continued (ubiquitarianism/leonida) reports first world frames on Nov 26 — see Current status. Still nothing playable; no independent verification yet.
- 2026-11-26: tracker created. Leonida DMCA'd Nov 24; forks live; no boot
  yet.

## Related notes

- [[GTA VI launch]]
