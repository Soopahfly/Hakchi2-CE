# Mega Drive Mini 2 integration roadmap

Audit date 2026-12-01. The branch starts at Hakchi2 CE `mainline` commit [4fb3092c29cd39a85504bd75889ffb18e749a704](https://github.com/TeamShinkansen/Hakchi2-CE/commit/4fb3092c29cd39a85504bd75889ffb18e749a704).

## Evidence

- Sega announced the European Mega Drive Mini 2 and North American Genesis Mini 2 for 27 October 2022 and advertised a lineup of 60 plus one, including Mega-CD/Sega CD titles. Use the exact retail label and region when collecting hardware evidence. [Sega announcement](https://social.sega.com/articles/welcome-to-the-next-level-mega-happy-to-confirm-mega/)
- Hakchi2 CE lists v3.9.3 as its latest release at review. Mini 2 support remains an open upstream request in issue #433. Comments report FEL and dumping activity. They leave regional coverage, a unique USB fingerprint, and safe integration unverified. [Releases](https://github.com/TeamShinkansen/Hakchi2-CE/releases) · [Issue #433](https://github.com/TeamShinkansen/Hakchi2-CE/issues/433)

## Source and license audit

| Code path | Finding and implication |
| --- | --- |
| [hakchi.cs](hakchi_gui/hakchi.cs#L156) and [ConfigIni.cs](hakchi_gui/ConfigIni.cs#L112) | The four regional MD console types feed system-code mappings and saved configuration. The connected shell's system code is mapped into console identity. Keep probe results independent of this enum and persisted configuration. |
| [WaitingFelForm.cs](hakchi_gui/WaitingFelForm.cs#L31) | The Windows driver check looks for `1F3A:EFE8`. Treat this as a FEL-family hint with unknown model. Keep the existing wait dialog and driver workflow outside the diagnostic path. |
| [MembootTasks.cs](hakchi_gui/Tasks/MembootTasks.cs#L315) | The existing workflow loads boot resources and initializes DRAM. Later phases write memory and boot a kernel. Even the dump workflow uses the memboot task collection. Keep this collection outside the diagnostic path. |
| [AppTypeCollection.cs](hakchi_gui/Apps/AppTypeCollection.cs#L150) and [BuiltInCores.cs](hakchi_gui/Apps/BuiltInCores.cs#L24) | Existing Mega Drive game import defaults to M2engage. ROM import and the console-side launcher are separate integration questions. Preserve the current import behavior. |

The Hakchi root and GUI [LICENSE](LICENSE) files contain GPL v3 text. Keep the existing license and notices. The repository carries [separate notices](hakchi_gui/Licenses) for dependencies and uses pinned submodules in [.gitmodules](.gitmodules). FelLib is pinned at `3f118ca2881537215f0bd9a011aa8b1c0a0eeea7` and its [bundled notice](hakchi_gui/Licenses/FelLib.txt) contains GPL v3 text. No dependency or outside code is incorporated by this change.

### mini2-shell

The public [GitLab source at 86993221eed27e3ae5c527eb45ce540138ab3f1b](https://gitlab.com/bufke/mini2-shell/-/tree/86993221eed27e3ae5c527eb45ce540138ab3f1b) describes a Linux beta with a Rust host tool. Its [hardware notes](https://gitlab.com/bufke/mini2-shell/-/blob/86993221eed27e3ae5c527eb45ce540138ab3f1b/NOTES-mini2.md) report player-2 USB-A for FEL, the same `1F3A:EFE8` ID as Mini 1, and an 8 GB Samsung eMMC on the examined board. These are upstream hardware observations. Windows enumeration, variation across regions and revisions, and this project's own hardware checks remain open.

The [README](https://gitlab.com/bufke/mini2-shell/-/blob/86993221eed27e3ae5c527eb45ce540138ab3f1b/README.md) describes a board-specific RAM boot that exposes eMMC as USB mass storage. Its archive inspection code offers local and device-backed entry points in [probe.rs](https://gitlab.com/bufke/mini2-shell/-/blob/86993221eed27e3ae5c527eb45ce540138ab3f1b/tool/crates/mdmini-core/src/probe.rs). Both the boot workflow and device-backed inspection sit outside Phase 1. For later offline study, the README identifies the title and emulator profile tables, cover atlas, and loose ROM loading. It shows an expanded stock carousel on real hardware and reports a Sega CD title crashing after the title screen. Treat cartridge and Sega CD compatibility as separate validation tracks.

The [license](https://gitlab.com/bufke/mini2-shell/-/blob/86993221eed27e3ae5c527eb45ce540138ab3f1b/LICENSE) contains AGPL v3 text. [CREDITS.md](https://gitlab.com/bufke/mini2-shell/-/blob/86993221eed27e3ae5c527eb45ce540138ab3f1b/CREDITS.md) and the Cargo workspace declare AGPL-3.0-or-later. The credits trace material to SpineGen, Hakchi and its device-side project, MArchiveBatchTool, and m2-unpacker. Use the published findings as references for this design. Review file-level provenance, notices, and applicable license obligations before proposing any reuse or combined distribution. This branch imports no mini2-shell code or assets.

## Phase 1 — opt-in diagnostics

1. Design an isolated Windows metadata reader using SetupAPI or equivalent OS enumeration. Read only cached PnP properties. Do not open a device handle, issue USB control or bulk transfers, call FelLib, execute a console shell, or install drivers.
2. Separate collection from a pure classifier. Return a list of redacted observations and a result such as no candidate, FEL-family candidate with model unknown, ambiguous candidates, or enumeration unavailable. Keep a Mini 2 confirmation outcome disabled until physical evidence establishes a discriminator. Region and firmware remain unknown unless independently verified.
3. Exercise synthetic inputs covering no device, an unrelated device, a generic FEL ID, multiple matching devices, incomplete metadata, and enumeration failure. Verify that these cases cannot enable sync, install, or recovery and that diagnostics do not change saved settings.
4. Collect redacted, owner-supplied Windows observations from a genuine Mini 2 and comparison devices, including a first-generation Sega Mini and other available FEL hardware. Record the retail label, region, observed mode, OS, and collection method separately. Repeat observations after reconnect. Require a reproducible discriminator before adding a model claim. If none is visible through Windows metadata, retain the generic result.

## Later milestones

- Evaluate a distinct Mini 2 hardware profile only after reliable identification. Validate model and region assumptions and check all existing NES/Famicom, SNES/Super Famicom, Shonen Jump, and first-generation Sega detection and export paths.
- Study title metadata, launch contracts, and emulator compatibility offline using documented formats and synthetic or redistributable homebrew fixtures. Establish which host-side import components can be reused.
- Consider console-side integration in a separately scoped phase once transport, storage layout, firmware variation, and recovery are verified with hardware evidence. Leave installation, sync, and flashing unavailable on this branch's initial diagnostics path.

This baseline is a source and documentation review. Physical detection and ROM launch remain unverified.
