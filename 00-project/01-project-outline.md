---
name: Abdellatif Rabah Gherbi
neptun: AM0MKL
id: 2026-LG-01
github: https://github.com/ALatif38/thesis-project-AGh
supervisor: Gergely Laborci
---

# Multitrack Podcast Video Editor

## 1. Project Overview

Podcasts are often recorded with a separate camera and microphone for each participant. Before the episode can be published, someone has to align these recordings, remove unwanted parts, switch between speakers and mix the voices.

The Multitrack Podcast Video Editor is a proposed desktop application for exactly this work. It organises recordings by participant, places them on one shared timeline, and turns the user's editing decisions into a finished video or voice-only episode.

All media is processed on the user's own computer, and the original recordings are never changed.

The project is in the specification and design stage. This outline describes planned work, not finished software.

## 2. Problem and Motivation

### Independent clocks

Each device starts recording at a different moment. Ten seconds into Camera A is therefore not the same moment as ten seconds into Camera B. If an editor cuts each file at the same timestamp, the picture and the voices no longer match.

### Decisions that must stay consistent

An editing decision is used in several places: on the timeline, in the saved project, in the preview and in the exported file. If one of them interprets an offset or a cut differently, the exported episode is not the one the user approved.

### A repetitive task with general tools

General video editors can do this work, but they are designed for many kinds of production. Podcast editing repeats a few operations: align, cut, choose a camera, choose microphones, adjust levels and export. A focused application can support these steps directly.

### The engineering question

Existing tools such as FFmpeg can already cut and mix media. The challenge in this project is the model that tells them what to do:

> Can one validated, non-destructive edit-decision model keep synchronisation, cuts, selections, gain and framing consistent across saving, preview and final rendering?

This leads to four smaller questions:

1. How can independent recordings be represented on one shared project clock?
2. How can invalid decisions be found and explained before rendering starts?
3. How closely can an interactive preview match the final export?
4. What are the practical limits of processing several recordings on one computer?

## 3. Target Users

The main user is an **independent podcast editor** who works with separately recorded audio and video. This person understands basic podcast production but may have little video-editing experience, and should not need to know FFmpeg or codecs.

Other intended users are:

- Podcast hosts and content creators producing interviews.
- Small podcast production teams.
- Students producing interviews or educational discussions.

## 4. Project Objectives

The primary objective is to develop a functional desktop application for composing multitrack podcast recordings.

**Projects and media**

- Provide user registration and authentication.
- Allow users to create, open and manage their own projects.
- Import multiple audio and video recordings, including usable audio inside video files.
- Assign recordings to participants.

**Editing**

- Synchronise recordings using a common zero point and manual offsets.
- Remove unwanted intervals from all tracks together.
- Select the visible video track for each part of the timeline.
- Select one or more audible audio tracks and mix them with adjustable gain.
- Apply a default pan and zoom to each video track, with overrides for chosen intervals.

**Results**

- Preview the edited composition.
- Export the final video and a voice-only version locally.
- Save projects and restore all editing decisions when they are reopened.
- Detect invalid decisions, unsupported media and failed exports, and explain them clearly.

**Research**

- Compare client-side media-processing approaches and justify the selected preview and rendering methods.
- Define a reproducible timeline and edit-decision model.
- Document supported formats and performance limits based on tests.

## 5. Main User Workflow

1. Register or log in.
2. Create a project.
3. Import audio and video files.
4. Assign the recordings to participants.
5. Align the recordings on the shared timeline.
6. Mark unwanted intervals for removal.
7. Select the visible camera for each kept interval.
8. Select the audible tracks and adjust their gain.
9. Adjust pan and zoom where needed.
10. Preview the result.
11. Export the video or voice-only audio.

The project can be saved, closed and reopened at any point.

## 6. Project Scope

### Required features

These come from the official project assignment:

- User accounts and project management.
- Import of audio and video sources, including audio inside video.
- Tracks organised by participant.
- A shared timeline with a common zero point.
- Removal of unwanted intervals.
- Audio and video track selection.
- Simultaneous audio mixing with gain adjustment.
- Default pan and zoom, with timeline overrides.
- Local preview and rendering.
- Video and voice-only export.
- Persistent project data.
- Validation and error handling.

### Optional extensions

The assignment also names possible extensions. They will be considered only after the required features work:

- Automatic signal-based synchronisation.
- Several videos visible at the same time.
- Mute, fades and other audio processing beyond gain.
- Non-identifying face tracking.
- Subtitle generation.
- Social-media export presets.

Automatic synchronisation is the first candidate, because it supports the central topic of the project. It would suggest an offset, and the user would confirm or correct it.

### Outside the scope

- Intro and outro production.
- Professional motion graphics and general visual effects.
- Replacing a professional video-editing suite.
- Commercial distribution.

## 7. Proposed Technical Approach

### Key idea

All editing decisions refer to one shared **project time**. Each recording has an offset that connects it to this clock:

> source time = project time − offset

If Camera B starts 3.2 seconds after the zero point, project time 10.0 s corresponds to 6.8 s in the Camera B file. A cut is described once, in project time, and applies to every track.

One separate module, the **timeline core**, contains these rules. The interface, the preview and the export all use it, so they share one definition of offsets, cuts and selections.

### Proposed technologies

| Area | Proposal | Main reason |
|---|---|---|
| Desktop framework | Electron with TypeScript | The same web engine on every system, and one language for the whole application |
| Preview | Browser media elements and the Web Audio API | Quick reaction to the user. WebCodecs is the alternative if a prototype shows that synchronisation is not good enough |
| Media inspection and export | FFprobe and native FFmpeg | Wide format support and a complete set of cutting, scaling and mixing functions |
| Storage | SQLite, with one versioned JSON edit document per project | Accounts need structured storage, and an edit should be saved completely or not at all |

These are proposals. The [specification](02-specification.md) compares them with the alternatives, including Tauri and browser-based FFmpeg.

## 8. Expected Contribution

The project does not aim to create a new codec or to improve FFmpeg. Its contribution is a focused and testable design that combines:

- a clearly defined time model for independent recordings;
- editing decisions stored separately from the media;
- validation that explains problems before rendering;
- one interpretation of the decisions in preview and export;
- an evaluation using recordings for which the correct result is known in advance.

## 9. Measurable Success Criteria

The project will be considered successful when:

1. A user can create an account and manage multiple projects, and cannot open another user's projects.
2. A project can contain at least two independently recorded media sources.
3. Sources can be assigned to participants and manually synchronised.
4. A cut shortens all tracks together: removing 12–18 s from a 30-second project gives a 24-second output.
5. The user can select the visible video source at different timeline positions.
6. Multiple audio sources can be mixed with individually adjustable gain.
7. Default pan and zoom and timeline overrides can be configured.
8. The preview follows the saved editing decisions.
9. The application can render a video file locally.
10. The application can export a voice-only version.
11. Reopened projects contain exactly the same editing decisions.
12. Unsupported media and rendering errors produce meaningful messages, and a failed export never appears as a finished file.

Detailed acceptance criteria are in the [specification](02-specification.md#14-acceptance-criteria).

## 10. Main Challenges and Risks

| Challenge | Why it matters | Planned response |
|---|---|---|
| **Synchronised preview** | Several players running together can drift apart | Build a prototype first and measure the difference |
| **Preview and export agreement** | They use different media engines | Share one timeline core and compare the results in tests |
| **Long recordings** | Device clocks run at slightly different speeds, so one offset may not fit a whole episode | Measure the effect and document a limit |
| **Performance** | High-resolution video needs a lot of processing | Use smaller preview copies if needed, and document limits |
| **Rendering reliability** | Files can be missing, damaged or unsupported | Validate first, render to a temporary file, and check it before finishing |
| **Project size** | The required scope is already broad | Finish the required features before any extension |

## 11. Work Plan

| Stage | Work | Finished when |
|---|---|---|
| **1. Prove** | Timeline core with tests, and prototypes for the main risks | The timeline tests pass, and the preview method is decided |
| **2. Foundation** | Accounts, projects, storage, import, participants, offsets | An aligned project survives closing and reopening |
| **3. Edit and preview** | Cuts, selections, gain, framing, validation, preview | An example project can be edited and played |
| **4. Export and evaluate** | Video and voice-only export, failure handling, tests, user sessions | The planned tests are carried out and documented |

## 12. Expected Outcome

The expected deliverables are:

- A working, version-controlled desktop application that supports the complete required workflow.
- Automated tests for the timeline rules, and synthetic test recordings.
- Documentation of the requirements, architecture and design decisions.
- An evaluation of synchronisation, editing accuracy, persistence, rendering and error handling, including known limitations.

These results are intended to form the basis of the thesis.

## 13. Project Information

**Project Title:** Multitrack Podcast Video Editor

**Project ID:** 2026-LG-01

**Student:** Abdellatif Rabah Gherbi

**Supervisor:** Gergely Laborci

**Repository:** https://github.com/ALatif38/thesis-project-AGh

**Current Phase:** Specification and technical design.
