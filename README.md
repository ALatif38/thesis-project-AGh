# Multitrack Podcast Video Editor

**Project ID:** 2026-LG-01  
**Student:** Abdellatif Rabah Gherbi (Neptun: AM0MKL)  
**Supervisor:** Gergely Laborci  
**Academic Year:** 2026

A proposed desktop application that turns separately recorded podcast audio and video into one synchronised, edited episode.

> **Current status:** specification and technical design. This repository contains project documentation. The application has not been implemented yet.

## The Problem

When every participant has a separate camera and microphone, one conversation becomes several files that all start at different moments. The editor has to align them, cut them, switch cameras and mix voices without losing synchronisation.

The project investigates how one set of editing decisions can keep the same meaning in the timeline, the saved project, the preview and the exported file.

## How It Will Work

```mermaid
flowchart LR
  a["Import<br/>recordings"] --> b["Assign to<br/>participants"] --> c["Align on<br/>one timeline"] --> d["Cut, select<br/>and mix"] --> e["Preview"] --> f["Export"]
```

Every recording is connected to one shared project clock:

> source time = project time − offset

Cuts, camera choices and audio choices are stored on this clock. The original recordings are never changed.

## Required Features

- User accounts and project management.
- Import of audio and video, including audio inside video files.
- Recordings organised by participant.
- Manual synchronisation with a common zero point.
- Removal of unwanted sections from all tracks together.
- Camera selection, with default pan and zoom and timeline overrides.
- Simultaneous audio mixing with adjustable gain.
- Interactive preview.
- Local export as video or voice-only audio.
- Projects that can be saved and reopened with all decisions preserved.
- Validation and clear error messages.

Automatic synchronisation, multiple video layouts, subtitles and similar features are optional extensions. General video post-production is outside the scope.

## Project Documentation

| Document | Content |
|---|---|
| [Project Application](00-project/00-application.md) | Motivation, objectives and expected outcome |
| [Project Outline](00-project/01-project-outline.md) | Problem, users, scope, approach and work plan |
| [Specification](00-project/02-specification.md) | Requirements, timeline rules, data model, architecture, validation and testing |
| [Presentation 1](00-project/03-presentation.md) | Functional presentation |
| [Presentation 2](00-project/04-presentation-2.md) | Technical specification and implementation proposal |

The presentations are written for PowerMD and are best viewed there.

Where the documents differ, the specification describes the current design. For example, Presentation 1 is an earlier version that did not include user accounts.

## Proposed Technologies

| Area | Proposal |
|---|---|
| Desktop application | Electron and TypeScript |
| Preview | Browser media elements and the Web Audio API |
| Media inspection and export | FFprobe and FFmpeg |
| Storage | SQLite with a versioned JSON edit document |

These choices are proposals and will be tested with prototypes. The [specification](00-project/02-specification.md#11-technology-comparison) explains the reasons and the alternatives.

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
    └── application/round-2/application.md
```

The file in `application/round-2` is an application for a different project (2026-ST-01). It is kept as a record and is not part of this project.

## Next Steps

1. Implement the timeline rules as a separate module with unit tests.
2. Build a prototype of the synchronised preview.
3. Test cutting and mixing with FFmpeg.
