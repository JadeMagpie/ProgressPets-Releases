# Progress Pets

Hatch Eggs! Do Tasks! Watch your pets make friends. Started as a productivity app, turned into a classroom rewards/inspiration app for groups.

> 🚧 Early access — this is a personal project I'm sharing with friends and CS students. Bugs likely. Feedback welcome.

## What it does

You set up a group (a class, a club, a single kid at home) with a roster of student names, and assign tasks. Each completed task spawns an egg in the Nursery for that student. Each egg hatches into a unique, procedurally generated creature — fourteen species, rolled patterns and palettes, a personality, a generated name. Some hatch with rare mutations: royal, hacker, golden, jelly, and more.

After hatching, pets live in habitats and form relationships organically through an event engine: meeting, playing, conversing, sleeping, dreaming. Every interaction is logged and friendships are computed dynamically — some pets become best friends, some develop rivalries. Pets persist across sessions, so the social landscape of a class grows over weeks and months.

Designed to be projector-friendly for classroom use — visible nameplates, a journal panel that broadcasts big moments, profile cards on a click. Designed to be safe for kids — pets always speak positively about their owners, and the teacher has full control from a dedicated panel.

## Download

- **macOS (Apple Silicon):** see the [Releases page](https://github.com/JadeMagpie/ProgressPets-Releases/releases) for the latest `.dmg`
- **Windows:** coming soon
- **Intel Mac / Linux:** coming when there's demand

## Install (macOS)

1. Download the `.dmg` from the Releases page.
2. Double-click to mount it.
3. Drag **Progress Pets** to your Applications folder.
4. Open Applications, **right-click** Progress Pets → **Open**.
   macOS will warn that the app is from an unidentified developer — this is expected for a small personal project (no Apple Developer ID yet). Right-clicking and choosing Open bypasses the warning the first time.
5. From then on, launch normally.

## Where your save data lives

`~/Library/Application Support/ProgressPets/saves/` — back up via the **Export all groups (backup)** button on the group selector screen, restore via **Import groups (from backup)** on the same screen.

## Status

Active development. Currently in the bug-fix and tuning phase: tightening up how mutations roll, redesigning the color palette system, and improving how creatures meet and form relationships in classroom settings. Source code is private for now.

## Credits

Built by Leslie ([@JadeMagpie](https://github.com/JadeMagpie)) with the help of Claude Code.
