# Multitrack Podcast Video Editor

A proposed desktop application that turns separately recorded podcast audio and video into one synchronised, edited episode.

| Project ID | 2026-LG-01 |
|---|---|
| **Student** | Abdellatif Rabah Gherbi |
| **Neptun** | AM0MKL |
| **Supervisor** | Gergely Laborci |
| **Academic year** | 2026 |

> **Status:** specification and technical design. This repository contains documentation only. The application has not been implemented yet.

**Contents:** [Overview](#project-overview) · [Problem](#problem-statement) · [Functionality](#core-functionality) · [Extensions](#proposed-extensions) · [Workflow](#system-workflow) · [Technology](#proposed-technology-stack) · [Documentation](#project-documentation) · [Structure](#repository-structure) · [Status](#current-project-status) · [Roadmap](#implementation-roadmap) · [Setup](#development-setup) · [Data protection](#data-protection)

## Project Overview

Podcast participants are often recorded with their own cameras and microphones. The application will bring these recordings together, align them, and let the user decide what is seen and heard in the final episode.

Two ideas are central to the design:

- **One shared timeline.** Every recording has an offset that connects it to the same project clock: `source time = project time − offset`.
- **Non-destructive editing.** Cuts, camera choices and audio settings are stored as decisions. The original recordings are never changed.

## Problem Statement

- **Different clocks:** each device starts recording at its own moment, so the same timestamp means something different in every file.
- **Fragmented sources:** a participant's picture and best sound are often in separate files.
- **Repetitive decisions:** the editor repeatedly cuts, switches cameras, chooses microphones and adjusts levels.
- **Reproducibility:** a reopened project, its preview and its export must all represent the same edit.

The main engineering question is how one set of editing decisions can keep the same meaning in all of these places.

## Core Functionality

These features are required by the official project assignment.

| Area | Planned functionality |
|---|---|
| **Accounts and projects** | Register, log in, and manage personal projects |
| **Media and participants** | Import audio and video, use audio inside video files, assign sources to participants |
| **Synchronisation** | Set a common zero point and a manual offset for each source |
| **Timeline editing** | Remove unwanted intervals from all tracks, select the visible camera |
| **Audio mixing and framing** | Mix several audio tracks with adjustable gain, set default pan and zoom with timeline overrides |
| **Preview and export** | Preview the composition, export video or voice-only audio locally |
| **Persistence and validation** | Save and restore all decisions, report invalid edits and failed exports clearly |

## Proposed Extensions

These are **not** part of the required functionality. They will be considered only after it works.

| Extension | Purpose | Origin |
|---|---|---|
| Automatic synchronisation | Suggest offsets by comparing audio signals | Optional in the assignment |
| Waveform visualisation | Make claps and pauses easier to find | Own proposal |
| Speaker activity analysis | Detect which participant's microphone is active | Own proposal |
| Suggested camera switching | Propose a camera based on speaker activity | Own proposal |
| Silence detection | Propose long pauses as possible cuts | Own proposal |

Automatic features would only make suggestions. The user keeps control of every edit. Further options are listed in the [specification](00-project/02-specification.md#16-optional-extensions).

## System Workflow

```mermaid
flowchart LR
  a["Source<br/>recordings"] --> b["Inspection"] --> c["Participant<br/>assignment"] --> d["Synchronisation"] --> e["Timeline<br/>model"]
  e --> p["Preview"]
  e --> v["Validation"] --> x["Export"]
```

Preview and export read the same timeline model. An unfinished project can still be previewed and saved, but export starts only after validation succeeds.

## Proposed Technology Stack

All technologies below are **proposed**. Prototypes will test the uncertain choices, especially the preview.

| Technology | Responsibility |
|---|---|
| **Electron** | Desktop application, with a restricted bridge between the interface and the file system |
| **TypeScript** | Application code and the shared timeline rules |
| **SQLite** | Local storage of accounts and projects |
| **Versioned JSON** | One edit document per project, stored inside the SQLite database |
| **FFprobe** | Inspection of imported files and checking of exported files |
| **FFmpeg** | Local rendering of the final video or audio |
| **Browser playback and Web Audio APIs** | Interactive preview and audio mixing |

The [technology comparison](00-project/02-specification.md#11-technology-comparison) explains the reasons and the alternatives.

## Project Documentation

| Document | Content |
|---|---|
| [Project Application](00-project/00-application.md) | Motivation, objectives and expected outcome |
| [Project Outline](00-project/01-project-outline.md) | Problem, users, scope, approach and work plan |
| [Specification](00-project/02-specification.md) | Requirements, timeline rules, data model, architecture and testing |
| [Presentation 1](00-project/03-presentation.md) | Functional presentation |
| [Presentation 2](00-project/04-presentation-2.md) | Technical specification and implementation proposal |

The presentations are written for PowerMD and are best viewed there.

Where documents differ, the specification describes the current design. For example, Presentation 1 is an earlier version that did not include user accounts.

## Repository Structure

```text
thesis-project-AGh/
├── README.md
└── 00-project/
    ├── 00-application.md
    ├── 01-project-outline.md
    ├── 02-specification.md
    ├── 03-presentation.md
    ├── 04-presentation-2.md
    └── application/
        └── round-2/
            └── application.md
```

The tree shows the documents only, not supporting image files. The file in `application/round-2` is an application for a different project (2026-ST-01) and is kept as a record.

## Current Project Status

| Area | Status |
|---|---|
| **Documentation** | Application, outline and presentations are written. The specification is a draft for supervisor review |
| **Architecture** | Proposed, not yet tested with prototypes |
| **Implementation** | Planned, not started |
| **Verified functionality** | None yet |

## Implementation Roadmap

1. **Prove:** build and test the timeline rules, then prototype the main risks.
2. **Foundation:** add accounts, projects, storage, import, participants and offsets.
3. **Edit and preview:** add cuts, selections, gain, framing, validation and preview.
4. **Export and evaluate:** add both export types, test the complete workflow and document the results.

The [specification](00-project/02-specification.md#17-development-stages) defines when each stage is finished.

## Development Setup

There is no runnable application yet. Setup instructions will be added when the application foundation is available.

## Data Protection

- Media will be processed on the user's computer and never uploaded.
- Original recordings will only be read, never changed.
- Personal or production recordings must not be committed to this repository. Tests will use synthetic or explicitly authorised media.
- Passwords, access tokens and other secrets must not be committed.
