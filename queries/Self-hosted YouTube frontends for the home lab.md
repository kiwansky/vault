---
title: Self-hosted YouTube frontends for the home lab
type: query
created: 2026-12-18
updated: 2026-12-25
tags: [self-hosted, home-lab, media, youtube, invidious, piped, jellyfin, evaluation]
confidence: high
---

Assessment of the self-hostable YouTube frontends Keven asked about on 2026-12-18, against the
[[Media VM]] as the host. **Verdict: exactly one live frontend is still maintained (Invidious plus
its mandatory companion), and it carries a permanent maintenance tax; the archiver class
(Pinchflat-NGX, Tube Archivist) fits his existing stack far better and is the only option whose
value survives YouTube breaking the extraction.** Figures below are from the projects' own
repositories and documentation, read 2026-12-18.

## The gate: extraction, not features

Every option here is a client of YouTube's unofficial interface, so the deciding question is not
what the UI can do but **whether the server can still obtain a playable stream**. Three facts shape
all of it:

1. **YouTube blocks datacenter and VPN IP ranges** (Invidious' own error documentation states this
   outright). A residential connection is the favourable case, and the lab has one.
2. **Invidious cannot play anything without `invidious-companion`** since the 2025 migration —
   companion generates the Proof-of-Origin (PO) token. The upstream install guide labels this
   "MIGRATION NEEDED".
3. **YouTube is moving the web client to SABR** (server-driven adaptive bitrate), which removes the
   plain stream URLs that every one of these projects was built on. This is the structural threat;
   it is what killed Piped's playback and what companion works around per player version.

**Measured, 2026-12-18:** an anonymous request for a watch page from the hermes VM over the
household's residential cable line returned HTTP 200 with `playabilityStatus: OK` and
`adaptiveFormats` carrying direct `googlevideo.com` URLs — no bot wall, no PO-token-only
degradation. That is one unauthenticated request for one old video, so it proves only that **the
household IP is not currently blacklisted**; it does not prove a loaded instance keeps working.
It is, however, the precondition that fails first on a VPS, and it holds here.

The corollary for this lab: **such a service must not route through gluetun.** SABnzbd's
VPN-netns arrangement on [[Media VM]] is exactly what would get it blocked.

## The live-frontend options

| Project | State 2026-12-18 | Verdict |
|---|---|---|
| **Invidious + companion** | invidious: last commit 2026-12-14, releases ~monthly (`v2.20261114.0`), 100+ contributors. companion: 21 contributors, `unixfox` 40 %, single rolling `release-master` tag | **The only serious candidate.** Dated+SHA images on quay, so pinnable |
| **Materialious** (`materialious-full`) | Very active — 1.19.12→1.19.15 between 2026-12-10 and 12-18. `WardPearce` 81 % of commits | Best UI, Android/Android-TV apps. Runs *with or without* Invidious; standalone it extracts via youtube.js with only a manual player-ID knob as mitigation |
| **ViewTube** | Commits current, but **no release since v0.17.0, 2024-08-27**; `renovate[bot]` 50 % of commits, one human at 33 % | Rule out for a household — you would be running untagged dev images |
| **Piped** | Frontend commits are mostly bots; **Piped-Backend's last commit is 2026-05-29**, never had a release, `FireMasterK` 61 %. The fix PR #895 (NewPipeExtractor bump) has been **open since October** | **Rule out.** Playback on official images is broken; the working path is a stranger's fork image |
| **Hyperpipe** (YT Music) | **Archived** on Codeberg, last touched 2025-07-14, and depends on the Piped backend | Dead |

### What Invidious actually costs to run

Not the containers — those are small (Invidious, companion, Postgres). The cost is operational, and
the upstream docs say so themselves:

- **"Invidious must be restarted often, at least once a day, ideally every hour."** That is a
  systemd timer on a service that is supposed to be a convenience.
- **Companion ships as rolling master**, not versioned releases. The lab's own rule since
  2026-12-11 is that no image floats — satisfiable here only by pinning a dated SHA tag and
  accepting that *being behind is itself the failure mode*, since a YouTube player change needs a
  fresh companion to fix.
- **Subscription refresh is the usual cause of HTTP 429**, and a 429 is earned by the whole
  household IP. The documented mitigation is PubSub, which requires the instance to be reachable
  from the public internet under a real domain — a deliberate exposure decision, not a config flag.
- Video is **proxied through the VM**, so remote viewing spends cable upstream, not just LAN.

## The archiver class — the better fit for this stack

A different answer to the same wish: instead of browsing all of YouTube through your own server,
download the channels worth keeping and watch them in Jellyfin, which [[Media VM]] already runs.
Bot-wall exposure shrinks to download time, retries are free, and **the files survive the app** —
which is the strongest exit position of anything in this assessment.

| Project | State | Notes |
|---|---|---|
| **Pinchflat-NGX** (`TheBadFella`) | Releases `2026.12.0` on 2026-12-16; `TheBadFella` 57 %, inherited 26 % from the original author | The living line. **The original `kieraneglin/pinchflat` has had no commit since 2025-12-16** — not archived, just stale, and the fork's release notes claim its locked deps match 14 published CVEs (fork's own claim, unverified here) |
| **Tube Archivist** | v0.6.1, 2026-11-29; GPL-3.0; `bbilly1` 88 % of commits | Own search UI over a real index — but needs **Elasticsearch + Redis**, which is a different weight class, and its state must not live on the SMB mount |
| **TubeSync** | v0.20.0-rc.4, 2026-12-13; `tcely` 71 % | Subscription-shaped, writes straight into a media library |
| **MeTube / ytdl-sub** | Both active | One-off downloads / config-as-code. No browsing layer at all |

Storage on this node is already answered: downloads to `/mnt/nas/media`, SQLite state under
`/srv/media` (network-filesystem locking corrupts SQLite — see [[Media VM]]).

## The option with no server at all

Worth stating plainly because it beats self-hosting on the most likely requirement: if the goal is
*watching without ads and tracking on his own devices*, **NewPipe or LibreTube on the Fairphone and
FreeTube on the desktop** do that with zero infrastructure and no 03:00 breakage. Caveat:
**LibreTube talks to Piped instances**, so it inherits Piped's state; NewPipe extracts for itself.

Self-hosting only wins when the requirement is genuinely *shared*: one URL for the household,
subscriptions that are the same object on every device, or a TV client.

## Recommendation

1. **If the real want is an ad-free YouTube for himself:** take the client-side route first. It is
   free, and it tells him within a week whether a household-wide service is even the thing he
   wanted.
2. **If the want is "keep the channels I care about":** Pinchflat-NGX into the existing Jellyfin
   library. Lightest fit with the stack, survives extraction breaking, no new UI for anyone to
   learn. Tube Archivist only if he specifically wants search over an archive and accepts
   Elasticsearch.
3. **If the want is live browsing from one household URL:** Invidious + companion + optionally
   Materialious as the UI, on [[Media VM]], on the `proxy` network **outside** the VPN netns, as a
   `lab_services` registry entry and a Traefik router like every other service. Treat the hourly
   restart and the rolling companion as the price, and expect to fix it a few times a year.
4. **Do not deploy Piped, ViewTube or Hyperpipe.**

## Open questions

- Which of the three wants above is actually his — the whole recommendation turns on it, and the
  question was not asked in the original request.
- Whether anyone but Keven would use it. **Narrowed 2026-12-25, not answered:** asked about
  [[Yuvomi]], Keven said [[Fabiola Papke]] is not using it yet and *needs time to adjust*. So a
  household service she has to learn is demonstrably a slow adoption rather than an instant one,
  and a second one arriving before the first has been taken up competes with it. That is evidence
  about the cost side, not a preference about this frontend — plan it as single-user until she says
  otherwise.
- Whether viewing from outside the LAN matters. If yes, upstream bandwidth and the PubSub
  exposure decision both become live.

## See also

[[Media VM]] · [[Home lab]] · [[Home lab decisions]]
