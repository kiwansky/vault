---
title: 3D printing
type: area
created: 2026-12-03
updated: 2026-12-03
tags: [3d-printing, making, hobby, bambu-lab]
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

## Open questions (slicer)

- Why the switch — a feature OrcaSlicer has, or an issue with Bambu Studio?
- Does the H2C work fully over OrcaSlicer, or is Bambu Studio still needed for some operations?

## Possible collaboration

Calendar entries suggest this is partly social and partly commissioned work:

- "3D Druck Session: Sven und Jana" (2026-11-11)
- "Prototypen Übergabe: Sven" (2026-11-13) — *prototype handover*

So **Sven** may be a collaborator or client for prototype work. Unconfirmed — ask rather than
assume.

## Open questions

- What does he print: functional parts, prototypes for others, models, upgrades?
- Who is Sven, and is the prototype work a side project or a favour?
- Filament stock and preferred materials worth tracking?
- Any CAD toolchain in use?

## See also

[[About Keven]]
