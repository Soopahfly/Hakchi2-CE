# Mega Drive Mini 2 development

This branch investigates support for Sega's Mega Drive Mini 2 and Genesis Mini 2. Follow [the integration roadmap](MEGADRIVE-MINI2-ROADMAP.md) for evidence and milestones.

- Keep initial diagnostics opt-in and limited to Windows USB metadata already exposed by the operating system. Keep device-family observations separate from confirmed hardware identity.
- Keep diagnostics independent of the existing FEL, memboot, shell, driver installation, sync, and recovery workflows. Leave console RAM and persistent storage untouched during this phase.
- Preserve existing console identifiers, saved settings, ROM handling, and operations for supported Nintendo and first-generation Sega systems.
- Cite the exact source revision and distinguish source findings, community reports, synthetic fixtures, and physical observations. Document unknowns and suppress serial numbers, instance paths, and host identifiers from shared logs by default.
- Verify licenses and notices before reusing external material. Keep firmware, commercial ROMs, keys, device dumps, and third-party binaries out of this branch.
