---
title: 3D printing
type: area
created: 2026-12-03
updated: 2026-12-04
tags: [3d-printing, making, hobby, bambu-lab, orcaslicer]
confidence: medium
---

Keven's 3D printing hobby. Printer: **Bambu Lab H2C**.

## Hardware

Bambu Lab H2C — recorded as stated by Keven. No specifications, slicer settings or filament
inventory captured yet, and none should be asserted from memory; confirm or look up before
giving model-specific advice.

## Slicer

**He switched from Bambu Studio to OrcaSlicer**, visible in the [[Dotfiles repository]] history
(2026-11-08: `Remove Bambu Studio from AUR packages` → `add orca-slicer-unstable-bin` →
2026-11-24: `build orca-slicer from source`). `modules/apps.py` installs `orca-slicer` from the
AUR on both machines.

Worth knowing: that package pulls all its dependencies at build time, and it is the reason the
decman AUR build directory had to be moved off tmpfs — the build tree filled RAM until the kernel
killed the compiler ([[decman]]).

Note the [[Dotfiles]] README's module table still lists `bambu-studio`; the code is authoritative.

### Why he switched (his account, 2026-12-04)

Pushed, not pulled — it started as a hardware problem and became a preference:

1. **Bambu Studio does not run on his NVIDIA machine without manual fixes.** That is `kyi-ws`
   (Intel + NVIDIA), the desktop in [[Dotfiles]]. The same GPU that needed the
   `modules-load.d` fix for niri.
2. A **community fork carrying the NVIDIA fix existed on the AUR, and was removed** — so the
   workaround stopped being installable, which matters doubly under [[decman]], where software
   has to be declarable rather than hand-patched.
3. **In the meantime he came to prefer OrcaSlicer anyway.** So the switch is now settled on its
   own merits, not just as a workaround.

Worth noting the asymmetry: `kyi-nb` is AMD, so the original fault was desktop-only — but both
machines run `orca-slicer` from the shared `apps` module, which keeps them consistent.

## Possible collaboration

Calendar entries suggest this is partly social and partly commissioned work:

- "3D Druck Session: Sven und Jana" (2026-11-11)
- "Prototypen Übergabe: Sven" (2026-11-13) — *prototype handover*

So **[[Sven Klein]]** may be a collaborator or client for prototype work — he has a page since
2026-12-03 ([[Jana Putrenkow]] is his partner). Whether the prototype work is a favour,
collaboration or commission is still unconfirmed; the question is tracked on his page.

## Open questions

- What does he print: functional parts, prototypes for others, models, upgrades?
- Filament stock and preferred materials worth tracking?
- Any CAD toolchain in use?

## See also

[[About Keven]] · [[Sven Klein]] · [[Jana Putrenkow]]
