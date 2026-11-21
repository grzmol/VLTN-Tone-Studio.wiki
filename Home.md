<!-- Generated from docs/README.md by .github/scripts/build-wiki.mjs. Edit that file in the repository, not this page. -->

# Documentation

Guides for people who use VLTN Tone Studio, and notes for people who build it. The project overview, install steps and screenshots are in the [README](https://github.com/grzmol/VLTN-Tone-Studio/blob/main/README.md); what changed in each version is in the [changelog](Changelog).

## Using the app

| Guide | Read it to |
|---|---|
| [Supported devices](Supported-devices) | see what the app does on each pedal, model by model |
| [Performance](Performance) | play a song or a set, send MIDI cues, use stage mode, practice mute, the generated band and PDF charts |
| [Song library](Song-library) | save songs, playlists, sets, the queue, backups and the Trash |
| [Song maps](Song-maps) | export a song brief, have an assistant map the song, import the reply and undo it |
| [MIDI pedals](MIDI-pedals) | send commands to other pedals (BOSS, TimeLine and others), write macros and custom JSON profiles |
| [Bluetooth MIDI](Bluetooth-MIDI) | connect a GP-150 or GP-180 over Bluetooth LE, and what stays on USB |

## Building the app

| Document | Read it to |
|---|---|
| [Architecture](Architecture) | find your way around the code: processes, folders, the device layer, data flow |
| [Contributing](Contributing) | set up, run the checks, name a branch and a commit, open a pull request, cut a release |
| [Roadmap](Roadmap) | see what is being worked on, what comes next and what is parked |
| [Product plan](Product-plan) | read the market and feature analysis and the detailed, phased development plan behind the roadmap |
| [Custom effects and sharing](Custom-effects-and-sharing) | see what exists on GitHub for firmware and custom effects, and the plan for sharing presets, blocks and captures by hash on every model |
| [`app/README.md`](https://github.com/grzmol/VLTN-Tone-Studio/blob/main/app/README.md) | look up commands, launch parameters and the details of each pedal family, SnapTones, User IRs and stems |
| [`AGENTS.md`](https://github.com/grzmol/VLTN-Tone-Studio/blob/main/AGENTS.md) | brief a coding assistant on the repository |

## Plans

Engineering plans written before the work started. They record decisions and open questions; the code and its tests stay the source of truth when they disagree.

| Plan | State |
|---|---|
| [Full GP-50 and GP-200 support](Plan-device-expansion) | phases 1 to 6 are built; phase 7 (hardware verification) is open |
| [Wire the GP-200 family into the app](Plan-GP-200-wiring) | steps 1 and 2 merged; the follow-up list is still open |
| [Community tab](Plan-community) | draft, waiting for approval and four open questions |

## Writing documentation

- A user guide describes what the app does now, in the second person, and links to the section of another guide instead of repeating it.
- A change a user can see gets a line in the changelog under `[Unreleased]`, and an update to the guide that describes it, in the same pull request.
- A claim about a pedal that has not been tried on hardware says so. The guides already mark these; keep the marks when you edit.
- Link with relative paths. Do not link to files that git ignores (`.claude/`, `.omp/`, `skills-lock.json`).
- A plan has a `Status` line with a date, and its finished work moves into the changelog when it ships.
