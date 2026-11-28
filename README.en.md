# fnmedia-ext Turbo

> ## ⚠️ Important: use **v1.1.0** (rebased on official **1.4.0** full build)
>
> v1.1.0 moves the base from official **0.2.39** all the way to **1.4.0**, with 13 groups of
> measured fixes baked into the source (netdisk line, first-open of title folders, segment
> pre-warm, search relevance, season/episode play buttons, ad skipping, source domains …).
> **Install and go — no patch scripts needed.**
>
> 👉 Download: [Releases · v1.1.0](https://github.com/cjm2004/fnmedia-ext-turbo/releases/tag/v1.1.0)
>
> Older builds (v1.0.0 / v1.0.1) are based on official 0.2.39 and are one generation behind — **not recommended**.

**中文: [README.md](README.md)**

> **FNmedia-ext *Turbo*** — an optimized rebuild of
> [**yujian0815/fnmedia-ext**](https://github.com/yujian0815/fnmedia-ext) **v1.4.0** (full build).
> All upstream features are kept; only measured bugs and slow paths are fixed.

[![base](https://img.shields.io/badge/based%20on-fnmedia--ext%20v1.4.0-blue)](#which-upstream-version-is-this-based-on)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![platform](https://img.shields.io/badge/fnOS-%E2%89%A51.2.0-lightgrey)](#install)

---

---

## 📸 At a glance (measured charts)

| Startup chain | Segment pre-warm |
|---|---|
| ![startup](assets/v1.1.0-startup.png) | ![segments](assets/v1.1.0-segments.png) |
| **First folder open 14.4s → 2.6s; playlist 5s → 0.01s; first segment 4.5s → 0.01s; netdisk 8.05s → 0.03s** | **JOJO ep.11: 3 segments needed to start 13.75s → 0.04s** |

| Search | Per-source latency |
|---|---|
| ![search](assets/v1.1.0-search.png) | ![sources](assets/v1.1.0-sources.png) |
| **2.5–4.7s → 1.0–1.9s; exact title first 0/5 → 5/5** | **10× spread across sources; line choice now uses measurements** |

![ads](assets/v1.1.0-ads.png)

## 🙏 Credits first

99% of the work belongs to the original author **[yujian0815](https://github.com/yujian0815)** and
[**fnmedia-ext**](https://github.com/yujian0815/fnmedia-ext), which does the hard part: reversible
takeover of the fnOS media socket with an atomic rename, native search aggregation, Douban chart
libraries, huge catalog libraries, HLS/MP4 proxying, multi-line switching, resume history and an
in-app admin page. This repository only fixes what actually breaks or stalls in daily use, with
before/after numbers.

- Upstream: <https://github.com/yujian0815/fnmedia-ext>
- License: MIT © 2026 yujian0815 (this repo is MIT too, see [LICENSE](LICENSE))
- If this helps you, **star the upstream project first**.

---

## Which upstream version is this based on?

| Item | Value |
|---|---|
| **Base** | Official **v1.4.0** full build (released 2026-11-21, latest stable) |
| This repo | **v1.1.0** |
| Code version inside package (`repo/VERSION`) | `1.4.0` (tracks upstream base so the built-in updater never false-alarms) |
| Features stripped? | **No** — identical `features` switches to the official full build |
| Upstream beta | `v1.4.1-beta.1` exists (pre-release, release notes literally say “修复bug”). **Not followed**, see below |

**Why not 1.4.1-beta.1?** It is a large diff versus 1.4.0 (`app.py` **+2003 / −177 lines, 60 hunks**)
concentrated in XiaoYa multi-season lines (disabled by default) and the iOS MKV relay indexer
(no iOS clients here). It also does **not** fix the season-card playback and search ordering issues
fixed here. Turbo will move to **v1.2.0** once 1.4.1 is released as stable.

### 🔍 Verifiable checksums

| Check | Value |
|---|---|
| Official `fnmedia-ext-1.4.0-full.fpk` SHA-256 | `3bff3a5aa4920513b91acf8a53a5168abf6cb921904e8ad3ebfd672adb4c394c` |
| This `fnmedia-ext-1.1.0-full.fpk` SHA-256 | `9ab6b6a0abc9ea9eaba0ff612c9085f37b2b58186d4323d309a3c97ac05823d5` |
| Inner `app.tgz` MD5 | `1eaad12b589a3a82f9c5a5b37ca8294f` |
| `repo/VERSION` inside package | `1.4.0` |
| `repo/patches/` inside package | 11 idempotent patch scripts |

---

## 📊 Measured results (same fnOS box, same titles)

| Scenario | Official 1.4.0 | Turbo v1.1.0 | Gain |
|---|---|---|---|
| First open of a title folder | 14.4 s / 5 lines | **2.6 s / 9 lines** | **5.5×** |
| `main.m3u8` (cold playlist) | 2.26–7.31 s | **0.01 s** (after detail pre-warm) | **200×+** |
| First segment | 1.4–7.1 s | **0.00–0.01 s** (pre-warm hit) | **100×+** |
| 3 segments needed to start (slow CDN) | 13.75 s → timeout “playback failed” | **0.04 s** | **broken → instant** |
| Search latency | 2.5–4.7 s | **1.0–1.9 s** | **2.5×** |
| Exact title first (5 queries) | 0/5 | **5/5** | fixed |
| Netdisk line with Quark not logged in | waits 8.05 s then errors | **0.03 s** QR placeholder | **270×** |
| Season/episode play button | `play/info` -6 “file not found” | **code 0, plays** | fixed |
| Mid-roll ads | played | **skipped** (Modu 3239→3185, 360 4814→4778, FFZY 18, Baofeng 27) | fixed |

### Per-source measurements (playlist / first segment TTFB)

| Source | `main.m3u8` | First segment TTFB | Status |
|---|---|---|---|
| 360 | 3.95 s | **0.13 s** | ✅ default (fastest first segment) |
| Modu | **0.71 s** | 0.26 s | ✅ default (fastest playlist) |
| Zuidapi (Max) | 3.65 s | 0.31 s | ✅ default (new in v1.1.0) |
| Lzi (Quantum) | 2.82 s | 0.45 s | ✅ default |
| Baidu | 3.16 s | 1.77 s | 🟡 usable, occasional timeouts |
| DYTT | 5.10 s | 1.97 s | ✅ default |
| Youku | 7.31 s | 2.23 s | ✅ default (slow playlist) |
| FFZY | 5.04 s | 2.79 s | ✅ default |
| Hongniu | 2.26 s | 4.67 s | ✅ default (AES-128, whole-segment decrypt) |
| Heimuer / Wolong / Kuaikan / Tiankong / Maoyan / 1080 / Sony / Ruyi / Douban / Niuniu / Shandian / Wangwang | — | — | ❌ connect errors / bad JSON |
| Guangsu / Huya / Jinying / Jisu | — | — | ❌ Cloudflare 403 |

### Would-be issues vs official 1.4.0

| Symptom | Official 1.4.0 | Turbo v1.1.0 |
|---|---|---|
| Some default sources “load no sources” | 5 domains blocked/poisoned | working mirrors, 11 sources enabled |
| First folder open shows nothing until re-open | yes | fixed |
| Startup takes seconds | yes | segment pre-warm + skip probe + narrower race |
| Searching an exact title misses it | yes (fuzzy hits outrank it) | relevance-first sorting |
| Search stops working until you leave the page | yes (slow response) | 2.5× faster aggregation |
| Season/episode button “file does not exist” | yes (4 payload shapes, 1 supported) | all 4 supported |
| Mid-roll ads | played | skipped |
| Netdisk line misjudged as dead / waits when not logged in | yes | fixed |
| Dm84 unavailable (JDK21 jar) | broken | rebuilt with JDK17 |


## 🔧 What was fixed (13 groups, baked into source)

1. **Source availability** — five default CMS domains are DNS-poisoned / SNI-reset here
   (`cj.ffzyapi.com`, `bfzyapi.com`, `cj.lziapi.com`, `xinlangapi.com`, `caiji.dyttzyapi.com`);
   replaced with working mirrors (`api.ffzyapi.com`, `bfzy5.tv`, `lzizy2.com`, `dyttzy.tv` …) and
   two new working sources (Hongniu, Modu). Defaults: 9 CMS + Dm84 + Tongxue = 11 sources enabled;
   Guangsu/Huya disabled (Cloudflare 403).
2. **“First open shows no sources, reopening works”** — empty aggregation was cached for 180 s
   (now 20 s), full binding waited 25 s (now 6 s + background enrich), thin re-binds overwrote rich
   ones (now merged by line count).
3. **Startup speed** — compact playlist threshold widened, skip the redundant first-segment probe
   when a fresh playlist already exists (that probe alone cost 2.6 s), netdisk single-round wait
   30 s → 8 s, race candidates 6 → 4.
4. **Segment pre-warm (new, biggest win)** — as soon as a playlist is built, the first three
   segments are fetched in parallel into an in-memory cache; `/seg` serves them instantly,
   in-flight requests are joined instead of duplicated, and the join gives up after 1.5 s so the
   first frame is never dragged. Measured **0.00–0.01 s** for warmed segments (was 1.4–7.1 s).
5. **Search relevance + speed** — upstream ordering had no relevance term, so fuzzy near-matches
   from high-priority sources pushed the exact title out of the top 12. Relevance is now the first
   sort key (exact > normalized-exact > prefix > contains > all-tokens), aggregation soft timeout
   5.2 s → 3.2 s with early return (2.5–4.7 s → 1.0–1.9 s, and the “search stops working until you
   leave the page” symptom disappears).
6. **Season/episode play button “video file does not exist”** — the app sends four different
   payload shapes; upstream only understood one. Now all four work: `fnmedia-line-season:` cards,
   plain `season_guid(og,1)`, `item_guid`-only requests, and local-library episodes (resolved to a
   media guid and replayed). Out-of-range episode indexes clamp inside the same line instead of
   silently switching to a possibly slower/encrypted line.
7. **Ad skipping** — relative ad URLs without host (Modu ads on `play.modujx17.com`) no longer
   bypass rules; same-CDN short blocks are detected; TVBox rules, SCTE-35, dynamic DISCONTINUITY
   scoring and SPS fingerprinting are kept.
8. **Netdisk (PanSou / Quark)** — the virtual line used to treat the `pansou://manual` sentinel as a
   real URL, fail, and silently switch source; now it is placeholder → kick → 302 (~0.5 s TTFB on a
   9.44 GB 4K MKV), and with no account logged in it fails fast with a QR placeholder.
9. **catvod runtime rebuilt with JDK17** — the upstream jar is JDK21 (class major 65) and fails on
   the system JDK17 (`UnsupportedClassVersionError`), so Dm84 was dead. Rebuilt: 47 classes, major 61.
10. **Defaults aligned with tested setup** — `line_fastest_max=4`, `pansou_enabled=true`,
    `pansou_url=http://127.0.0.1:50080` (Quark only), `direct_play_enabled=true`, ad filter fully on.
11. **Diagnostics (log only)** — any `HTTP 200` with business code ≠ 0 on play/stream/media/item is
    logged as `api nonok …`; unresolved media targets as `media/range unresolved …`. Handy for
    “file not found / playback failed” reports.
12. **Patch scripts** — 11 idempotent scripts under `repo/patches/`, each auto-detects the install
    directory, so every fix can be re-applied to any 1.4.0 installation.
13. **Known limits** — ads burned into the transcoded video or same-host pre/post-roll without
    segment boundaries cannot be detected; subtitles: upstream `subtitle/search|download` returns
    `code:-5 Permission Error` for plugin virtual media (needs FileHash/TmdbId rows in `item_media`),
    unchanged in this build.

---

## Install

1. Download `fnmedia-ext-1.1.0-full.fpk` (~25 MB) from [Releases](https://github.com/cjm2004/fnmedia-ext-turbo/releases/tag/v1.1.0).
2. fnOS **App Center → Manual install** → pick the `.fpk`.
3. The plugin takes over the media entry automatically; open the fnOS media app to see the online
   libraries and aggregated search.
4. For the netdisk line: admin page → “网盘与小雅” → scan the QR code to log in to Quark.

Verify (optional):

```bash
sha256sum fnmedia-ext-1.1.0-full.fpk
# 9ab6b6a0abc9ea9eaba0ff612c9085f37b2b58186d4323d309a3c97ac05823d5
```

Uninstall from App Center; the takeover is reversible (the official socket is restored).

---

## Disclaimer

- Not an official product; not affiliated with fnOS or the upstream author.
- All online resources come from third-party public collection APIs; this project stores and
  distributes no media content — it only adapts protocols and aggregates.
- Use at your own risk and comply with local laws and each site's terms.

---

## Repository layout

```
.
├── README.md / README.en.md          # docs (zh / en)
├── CHANGELOG.md                      # changelog
├── RELEASE_NOTES_v1.1.0.md           # release notes for this version (with measurements)
├── RELEASE_NOTES_v1.0.1.md           # previous release notes
├── assets/                           # screenshots
└── docs/                             # extra docs
```

Packages and checksums: [Releases](https://github.com/cjm2004/fnmedia-ext-turbo/releases).
