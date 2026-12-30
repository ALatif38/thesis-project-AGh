---
project_outline: "[[00-project/01-project-outline]]"
project_id: 2026-LG-01
student: Abdellatif Rabah Gherbi
supervisor: Gergely Laborci
status: Draft for supervisor review
---

# Multitrack Podcast Video Editor

## Project Specification

**Project ID:** 2026-LG-01  
**Student:** Abdellatif Rabah Gherbi  
**Supervisor:** Gergely Laborci

This document specifies what the Multitrack Podcast Video Editor must do, the rules it must follow, and how each requirement will be checked. It also records the proposed technical design and the reasons behind it.

**Status of the content.** The project is in the specification and design stage. Nothing described here has been implemented or measured yet. Numbers marked *provisional* are design targets that the prototypes and tests may change.

### Contents

1. [System Overview](#1-system-overview)
2. [Actors and Permissions](#2-actors-and-permissions)
3. [Scope and Priorities](#3-scope-and-priorities)
4. [Timeline Rules](#4-timeline-rules)
5. [Functional Requirements](#5-functional-requirements)
6. [Use Cases](#6-use-cases)
7. [Data Model and Persistence](#7-data-model-and-persistence)
8. [Validation and Error Handling](#8-validation-and-error-handling)
9. [Non-Functional Requirements](#9-non-functional-requirements)
10. [Proposed Architecture](#10-proposed-architecture)
11. [Technology Comparison](#11-technology-comparison)
12. [Preview and Rendering](#12-preview-and-rendering)
13. [Media Formats and Export Assumptions](#13-media-formats-and-export-assumptions)
14. [Acceptance Criteria](#14-acceptance-criteria)
15. [Testing and Evaluation](#15-testing-and-evaluation)
16. [Optional Extensions](#16-optional-extensions)
17. [Development Stages](#17-development-stages)
18. [Risks and Open Questions](#18-risks-and-open-questions)
19. [References](#19-references)

---

## 1. System Overview

The Multitrack Podcast Video Editor is a desktop application for podcasts recorded with separate cameras and microphones. It turns several independent recordings of one conversation into a single edited episode.

The user organises recordings by participant, aligns them on a shared timeline, removes unwanted parts, chooses who is seen and heard, previews the result, and exports it as a video or as voice-only audio.

```mermaid
flowchart LR
  user["Podcast editor"] --> app["Multitrack Podcast Video Editor"]
  rec["Original recordings<br/>(only read)"] --> app
  app <--> db["Local database<br/>accounts, projects, edit decisions"]
  app --> video["Edited video"]
  app --> voice["Voice-only audio"]
```

Everything in this diagram is on the user's own computer. Media is never uploaded.

### The engineering problem

The application is not only a graphical interface for FFmpeg. FFmpeg can cut, scale and mix files, but it does not know about participants, offsets or editing decisions.

The difficult part is consistency. An offset, a cut or a camera choice must mean the same thing in the timeline, the saved project, the preview and the exported file. This specification therefore defines one set of [timeline rules](#4-timeline-rules) and requires every part of the application to use it.

## 2. Actors and Permissions

| Actor | Description | Permissions |
|---|---|---|
| Visitor | User who is not logged in | Register and log in |
| Registered User | Authenticated application user | Create projects and list their own projects |
| Project Owner | Registered user who created a project | Open, edit, rename, export and delete that project |

A project has exactly one owner. Sharing a project between accounts is outside the scope, so no further roles are needed.

The typical user understands basic podcast production but may have little video-editing experience. The application must not require knowledge of FFmpeg, codecs or timestamps.

## 3. Scope and Priorities

Each requirement in this document has an **origin**, so that official requirements are never confused with design ideas.

| Origin | Meaning | Priority |
|---|---|---|
| **A** | Required by the official project assignment | Baseline |
| **D** | Derived: not named in the assignment, but needed to fulfil it reliably | Baseline |
| **E** | Proposed enhancement | Only after the baseline works |

### Official requirements and where they are specified

| Official requirement | Specified in |
|---|---|
| User accounts | FR-01 |
| Project management | FR-02 |
| Importing one or more audio and video sources | FR-03 |
| Using audio embedded in video sources | FR-03, FR-07 |
| Assigning sources to participants | FR-04 |
| Shared timeline and common zero point | FR-05, Section 4 |
| Removing unwanted intervals | FR-06 |
| Selecting audible audio tracks per interval | FR-07 |
| Simultaneous audio mixing with adjustable gain | FR-07 |
| Selecting the visible video track per interval | FR-08 |
| Default pan–zoom and timeline-specific overrides | FR-08 |
| Interactive composition preview | FR-09 |
| Local composition rendering | FR-10 |
| Voice-only output | FR-10 |
| Persistent metadata, synchronisation data and editing decisions | FR-11 |
| Validation and error handling | FR-12, Section 8 |
| Comparison of media-processing approaches | Section 11 |
| Justified preview and rendering pipelines | Sections 11 and 12 |
| Supported formats, performance limits and export assumptions | Sections 12 and 13 |
| Reproducible timeline and edit-decision model | Sections 4 and 7 |

### Outside the scope

- Intro and outro production.
- Professional motion graphics and general-purpose visual effects.
- Replacing a professional video-editing suite.
- Commercial distribution.

Optional extensions named by the assignment are listed in [Section 16](#16-optional-extensions).

---

## 4. Timeline Rules

These rules are the core of the project. Preview, validation and rendering must all apply them through the same code.

### 4.1 Three kinds of time

| Term | Meaning |
|---|---|
| **Source time** | Position inside one recording. Each file starts at 0. |
| **Project time** | Position on the shared clock of the original conversation. All editing decisions use it. |
| **Output time** | Position in the finished episode, after cuts have shortened it. |

### 4.2 Synchronisation offset

Every source has one offset: the project time at which its recording starts.

> **source time = project time − offset**

| Source | Offset | Meaning | Source time at project time 10.0 s |
|---|---:|---|---:|
| Camera A | 0.0 s | Starts at the zero point | 10.0 s |
| Camera B | +3.2 s | Starts 3.2 s later | 6.8 s |
| Microphone A | +0.8 s | Starts 0.8 s later | 9.2 s |
| Microphone B | −1.4 s | Started 1.4 s earlier | 11.4 s |

These values are illustrative. The number of sources is not limited to four.

- A source with offset `O` and duration `D` covers project time `[O, O + D)`. Outside this range it has no content.
- The offset belongs to the **file**, not to each stream. Video and embedded audio in one file share its clock, so they always move together.
- One offset corrects a different starting point. It cannot correct two devices whose clocks run at slightly different speeds ([Section 18](#18-risks-and-open-questions)).

### 4.3 Zero point and project range

- Project time starts at 0. The project covers `[0, P)`.
- By default, `P` is the latest end of any source. The user may set an earlier end.
- Material recorded before the zero point stays in the file but is not part of the project. To use it, the user moves the zero point earlier.
- Moving the zero point by `Δ` subtracts `Δ` from every offset **and** every editing decision, so existing edits stay on the same moments. If a decision would fall before zero, the user is told before the change is made.

### 4.4 Intervals

Intervals include their start and exclude their end, written `[start, end)`, with `end > start`.

If Camera A is selected for `[0, 10)` and Camera B for `[10, 20)`, exactly one camera is active at 10 s: Camera B. Neighbouring intervals can therefore never overlap or leave a gap.

### 4.5 Global cuts

- A cut is stored once, in project time, and removes that interval from **every** track.
- Before use, cuts are limited to the project range, sorted, and merged when they overlap or touch. No moment is subtracted twice.
- Cuts are stored as the user made them. Merging happens only when results are calculated, so deleting one of two overlapping cuts restores the correct part.
- Cuts never change a recording and can always be edited or removed.

For a kept moment `t`:

> **output time = t − total length of the merged cuts before t**

| Example, 30 s project | Removed | Output length |
|---|---:|---:|
| Cut `[12, 18)` | 6 s | 24 s |
| Cuts `[12, 18)` and `[15, 20)`, merged into `[12, 20)` | 8 s, not 11 s | 22 s |

With the single cut `[12, 18)`, project time 20 s becomes output time 14 s. A moment inside a cut has no output time.

### 4.6 Selections

| Decision | Rule |
|---|---|
| Visible video | Exactly one video source at every kept moment of a video export |
| Audible audio | Any number of audio streams at the same time, each at most once |
| Gain | One value in decibels per audio selection, 0 dB by default |
| Framing | The default of the source, unless an override applies to the interval |

Picture and sound are chosen independently: a participant can be heard without being visible. A selection may span a cut, and only its kept part is used.

### 4.7 Framing

- Zoom 1.0 is the largest area with the shape of the output picture that fits inside the source picture. Zoom `z` shows an area with `1/z` of that width and height. For a 1920 × 1080 source and output, zoom 1.2 shows 1600 × 900 pixels, scaled up to fill the output.
- Pan is the centre of the visible area, stored as fractions of the source width and height, so it does not depend on resolution.
- Zoom must be at least 1.0, and the visible area must stay inside the source picture. Black borders therefore cannot appear by accident.
- An override applies to its whole interval. Animated movement between two framings is not included.

### 4.8 Precision

- Offsets and positions are stored as **whole microseconds**. This avoids accumulated floating-point errors. The rounding error of at most 0.5 µs is far smaller than one audio sample at 48 kHz, which lasts about 20.8 µs.
- An output video frame belongs to the segment that contains its start time.
- Frame positions are calculated from the total output time, not by adding rounded segment lengths. Rounding errors therefore do not grow with the number of cuts.

### 4.9 Worked example

The four sources above all end at project time 30 s. The user made these decisions:

- Cut: `[12, 18)`.
- Picture: Camera A for `[0, 12)`, Camera B for `[18, 24)` with zoom 1.2, Camera A for `[24, 30)`.
- Sound: Microphone A for `[0.8, 30)` at 0 dB, Microphone B for `[6, 30)` at −3 dB.

From these decisions the application derives the following segments, in seconds:

| Project time | Output time | Picture, source time | Microphone A, source time | Microphone B, source time |
|---|---|---|---|---|
| `[0, 0.8)` | `[0, 0.8)` | Camera A `[0, 0.8)` | not started | not selected |
| `[0.8, 6)` | `[0.8, 6)` | Camera A `[0.8, 6)` | `[0, 5.2)` | not selected |
| `[6, 12)` | `[6, 12)` | Camera A `[6, 12)` | `[5.2, 11.2)` | `[7.4, 13.4)` |
| `[12, 18)` | removed | | | |
| `[18, 24)` | `[12, 18)` | Camera B `[14.8, 20.8)` | `[17.2, 23.2)` | `[19.4, 25.4)` |
| `[24, 30)` | `[18, 24)` | Camera A `[24, 30)` | `[23.2, 29.2)` | `[25.4, 31.4)` |

The output lasts 24 s. The first 0.8 s are silent, which is allowed but produces a warning (V-11). This example is also the main reference case for testing.

### 4.10 Invariants

These statements must be true at all times:

1. Original recordings are never changed.
2. All modules use the same offset formula and sign.
3. All editing decisions are stored in project time. Output times are only calculated.
4. Overlapping cuts never shorten the output twice.
5. Preview and export read the same edit decisions through the same timeline code.
6. An invalid project can be saved, but not exported in the output type it is invalid for.
7. A failed export is never reported as successful.
8. The application never changes, replaces or drops a decision without telling the user.

---

## 5. Functional Requirements

Each table gives the origin defined in [Section 3](#3-scope-and-priorities). "The system shall" is implied by every row.

### FR-01 — User Registration and Authentication

| ID | Requirement | Origin |
|---|---|---|
| FR-01.1 | Register an account with a unique login name and a password | A |
| FR-01.2 | Log in with valid credentials and log out | A |
| FR-01.3 | Show and open only the projects owned by the logged-in user | A |
| FR-01.4 | Store passwords only as salted hashes from an established password-hashing algorithm | D |

**On failure:** a wrong login name and a wrong password give the same message, so the message does not reveal which accounts exist.

**Limitation:** accounts are local. They separate users inside the application, but cannot protect project data from someone who has full access to the computer's files.

### FR-02 — Project Management

| ID | Requirement | Origin |
|---|---|---|
| FR-02.1 | Create a project with a non-empty name | A |
| FR-02.2 | List the user's projects with creation and modification dates | A |
| FR-02.3 | Open, rename and save a project | A |
| FR-02.4 | Delete a project after confirmation | A |
| FR-02.5 | Keep all original recordings when a project is deleted, and say so in the confirmation | D |

### FR-03 — Media Import

| ID | Requirement | Origin |
|---|---|---|
| FR-03.1 | Import one or more audio and video files | A |
| FR-03.2 | Detect audio streams inside video files and offer them as selectable tracks | A |
| FR-03.3 | Inspect every file and show its duration, streams, codecs, resolution, frame rate and sample rate | D |
| FR-03.4 | Store a reference to the file and never modify, move or overwrite the original | D |
| FR-03.5 | Remove a source from the project after showing which decisions use it | A |

**On failure:** an unreadable or unsupported file is not added. The message names the file and the reason. Other files in the same import are not affected.

### FR-04 — Participant Management

| ID | Requirement | Origin |
|---|---|---|
| FR-04.1 | Create, rename and delete participants | A |
| FR-04.2 | Assign each source to a participant and change the assignment later | A |
| FR-04.3 | Show tracks grouped by participant | A |

A participant can have several sources. A source belongs to at most one participant. A shared recording, such as a wide shot, can stay unassigned and appears in its own group. Deleting a participant keeps the sources and makes them unassigned.

### FR-05 — Media Synchronisation

| ID | Requirement | Origin |
|---|---|---|
| FR-05.1 | Provide one shared timeline with a common zero point | A |
| FR-05.2 | Set a positive or negative offset for each source, by number or by moving the source | A |
| FR-05.3 | Play several sources together to check the alignment, for example at a clap | A |
| FR-05.4 | Move the zero point without changing the meaning of existing edits (Section 4.3) | D |
| FR-05.5 | Show audio waveforms to make shared events easier to find | E |

Manual synchronisation is the required method. Automatic suggestions are an optional extension.

### FR-06 — Timeline Editing

| ID | Requirement | Origin |
|---|---|---|
| FR-06.1 | Show all sources, cuts and selections on the timeline, with a movable playhead | A |
| FR-06.2 | Mark an interval for removal, and later change or restore it | A |
| FR-06.3 | Apply each cut to all tracks | A |
| FR-06.4 | Show both project time and output time, clearly labelled | D |
| FR-06.5 | Undo and redo recent editing operations | E |

### FR-07 — Audio Selection and Mixing

| ID | Requirement | Origin |
|---|---|---|
| FR-07.1 | Select one or more audible audio streams for any interval | A |
| FR-07.2 | Accept both separate microphone files and audio embedded in video | A |
| FR-07.3 | Mix all selected streams at the same time | A |
| FR-07.4 | Set the gain of each audio selection. *Provisional* range: −60 dB to +12 dB | A |
| FR-07.5 | Use one mixing policy in preview and export (below) | D |
| FR-07.6 | Warn when the mix may clip | E |

**Mixing policy:** each stream is multiplied by its gain and the results are added. The application does not lower the volume automatically when several streams are active. This must be set explicitly, because FFmpeg's `amix` filter scales its inputs by default [1]. Without that setting, the export would be quieter than a preview that simply adds the streams.

Gain changes volume only. Noise reduction and mastering are not included.

### FR-08 — Video Selection and Transformations

| ID | Requirement | Origin |
|---|---|---|
| FR-08.1 | Select the visible video source for any interval | A |
| FR-08.2 | Switch cameras at any point without changing the project clock | A |
| FR-08.3 | Set a default pan and zoom for each video source | A |
| FR-08.4 | Override pan and zoom for a chosen interval, and remove the override | A |

### FR-09 — Preview

| ID | Requirement | Origin |
|---|---|---|
| FR-09.1 | Play, pause and move to any position in the composition | A |
| FR-09.2 | Apply offsets, cuts, camera choice, audio choice, gain and framing | A |
| FR-09.3 | Skip removed intervals during playback | A |
| FR-09.4 | State clearly when reduced-quality preview copies are used | D |

**On failure:** if a moment cannot be shown, for example because no camera is selected, the preview shows the problem instead of picture from another camera.

### FR-10 — Local Rendering and Export

| ID | Requirement | Origin |
|---|---|---|
| FR-10.1 | Render the composition as a video file on the user's computer | A |
| FR-10.2 | Export voice-only audio with the same cuts, alignment, selections and gain | A |
| FR-10.3 | Validate the project for the chosen output type before rendering | A |
| FR-10.4 | Allow voice-only export when only camera choices are missing | D |
| FR-10.5 | Let the user choose the destination, and ask before replacing an existing file | D |
| FR-10.6 | Show progress and allow cancellation | D |
| FR-10.7 | Render to a temporary file and give it the final name only after it has been checked (Section 12.2) | D |

### FR-11 — Data Persistence

| ID | Requirement | Origin |
|---|---|---|
| FR-11.1 | Save accounts, projects, participants, sources, offsets, cuts, selections, gain, framing and export settings | A |
| FR-11.2 | Restore all decisions exactly when a project is reopened | A |
| FR-11.3 | Save unfinished or invalid projects so they can be repaired | D |
| FR-11.4 | Make each save complete or without effect, never partial | D |
| FR-11.5 | Store a format version, and refuse to open a newer unknown version instead of guessing | D |
| FR-11.6 | Save recovery copies automatically | E |

### FR-12 — Validation and Error Handling

| ID | Requirement | Origin |
|---|---|---|
| FR-12.1 | Detect the problems listed in Section 8 | A |
| FR-12.2 | Name the affected source or interval and suggest a next step | A |
| FR-12.3 | Never repair an invalid decision silently | D |
| FR-12.4 | Let the user link a moved or renamed recording again without losing edits | D |

---

## 6. Use Cases

### UC-01 — Create a Project

**Actor:** Registered User  
**Precondition:** The user is logged in.

1. The user selects "Create Project" and enters a name.
2. The application stores the project with the user as its owner.
3. The empty project opens.

**Alternative:** if the name is empty, the application asks for one and creates nothing.

**Result:** the project appears in the user's project list.

### UC-02 — Import and Assign Recordings

**Actor:** Project Owner  
**Precondition:** A project is open.

1. The user selects one or more audio or video files.
2. The application inspects each file and lists its streams.
3. The user assigns each source to a participant.

**Alternative:** if a file cannot be read, the application explains why and continues with the others.

**Result:** the recordings are on the timeline with offset 0, ready to be aligned.

### UC-03 — Synchronise Sources

**Actor:** Project Owner  
**Precondition:** At least two sources are imported.

1. The user finds an event that several recordings share, such as a clap.
2. The user adjusts the offsets until the event is at the same project time in each source.
3. The user plays the sources together and corrects the offsets if needed.
4. The user saves the project.

**Alternative:** if two recordings share no recognisable event, the user can still enter an offset by number and check it by listening.

**Result:** all sources follow the shared project clock.

### UC-04 — Edit Podcast Content

**Actor:** Project Owner  
**Precondition:** The sources are aligned.

1. The user marks an unwanted interval, which is removed from all tracks.
2. The user chooses the visible camera for each kept interval.
3. The user chooses the audible streams and adjusts their gain.
4. The user adjusts the framing where needed.
5. The user previews the result and corrects it.

**Alternative:** if a kept interval has no camera, the timeline marks it. The project can still be saved.

**Result:** the decisions are stored, and the recordings are unchanged.

### UC-05 — Export the Composition

**Actor:** Project Owner  
**Precondition:** A project with at least one source is open.

1. The user chooses video or voice-only output and a destination.
2. The application validates the project for this output type.
3. The application renders a temporary file and shows progress.
4. The application checks the file and gives it its final name.
5. The application reports success and the location of the file.

**Alternatives:**

- Validation finds errors: they are listed with their intervals, and nothing is rendered.
- The destination already exists: the application asks before replacing it.
- Rendering fails or is cancelled: the reason is shown, the temporary file is removed, and no final file is created.

**Result:** a complete, checked output file, or a clear explanation of why there is none.

### UC-06 — Reopen a Project with a Missing Recording

**Actor:** Project Owner  
**Precondition:** A recording was moved, renamed or deleted after the last save.

1. The user opens the project.
2. The application reports which recording is missing. All decisions stay visible.
3. The user selects the file at its new location.
4. The application compares it with the stored fingerprint and restores the link.

**Alternative:** if the file does not match, the application warns the user and links it only after confirmation. Decisions are validated again.

**Result:** the project is complete again without repeating any edits.

---

## 7. Data Model and Persistence

### 7.1 Structure

```mermaid
erDiagram
  USER ||--o{ PROJECT : owns
  PROJECT ||--|| EDIT_DOCUMENT : contains
  EDIT_DOCUMENT ||--o{ PARTICIPANT : lists
  EDIT_DOCUMENT ||--o{ SOURCE : references
  PARTICIPANT |o--o{ SOURCE : "is assigned"
  SOURCE ||--|{ STREAM : has
  EDIT_DOCUMENT ||--o{ CUT : lists
  EDIT_DOCUMENT ||--o{ VIDEO_SELECTION : lists
  EDIT_DOCUMENT ||--o{ AUDIO_SELECTION : lists
  EDIT_DOCUMENT ||--o{ FRAMING_OVERRIDE : lists
```

`USER` and `PROJECT` are database tables. `EDIT_DOCUMENT` is a JSON document stored in the project's row, and everything below it is part of that document.

| Entity | Contents |
|---|---|
| **User** | ID, login name, password hash with its parameters, creation date |
| **Project** | ID, owner ID, name, creation and modification dates, edit document |
| **Edit document** | Format version, project end, export settings, and the lists below |
| **Participant** | ID, display name |
| **Source** | ID, participant ID (optional), file path, fingerprint, duration, offset, default framing for video |
| **Stream** | Index in the file, type, codec, technical metadata from inspection |
| **Cut** | ID, start, end |
| **Video selection** | ID, start, end, source ID |
| **Audio selection** | ID, start, end, source ID, stream index, gain |
| **Framing override** | ID, start, end, source ID, zoom, pan |

Recordings are referenced, not embedded. The fingerprint, for example file size, duration and a hash of part of the content, helps to recognise a moved file and to notice a changed one.

### 7.2 Example edit document

This shortened example contains part of the worked example. Times are in microseconds.

```json
{
  "formatVersion": 1,
  "projectEnd": 30000000,
  "participants": [{ "id": "p2", "name": "Guest" }],
  "sources": [
    {
      "id": "camB",
      "participantId": "p2",
      "path": "/recordings/camera-b.mp4",
      "offset": 3200000,
      "defaultFraming": { "zoom": 1.0, "centerX": 0.5, "centerY": 0.5 }
    }
  ],
  "cuts": [{ "id": "c1", "start": 12000000, "end": 18000000 }],
  "videoSelections": [
    { "id": "v2", "start": 18000000, "end": 24000000, "sourceId": "camB" }
  ],
  "framingOverrides": [
    {
      "id": "f1", "start": 18000000, "end": 24000000, "sourceId": "camB",
      "zoom": 1.2, "centerX": 0.5, "centerY": 0.45
    }
  ]
}
```

### 7.3 One source of truth

The database holds the only authoritative copy of a project. Kept segments, output times and the render plan are **calculated** from the edit document and never saved as a second version that could disagree with it.

### 7.4 Why SQLite with a JSON document

| Option | Advantage | Disadvantage | Decision |
|---|---|---|---|
| One JSON file per project | Simple and easy to inspect | Accounts and ownership need separate storage. Safe saving must be built by hand | Not chosen |
| Fully relational SQLite | Database rules can check every relation | Many small tables for data that is always loaded and saved together | Not chosen |
| **SQLite with one JSON document per project** | Accounts and projects are relational, edits are saved as a unit, and SQLite writes are atomic [2] | The application must check the structure of the JSON itself | **Proposed** |
| Separate server | Accounts could work on several computers | Needs hosting and a network connection for a local application | Not chosen |

Exporting a project as a portable JSON file would be a copy for transfer, not a second authoritative version. It is not part of the baseline.

### 7.5 Reproducibility

The same edit document, the same unchanged recordings and the same export settings must produce an **equivalent** composition: the same segments, sources, timing, gain and framing. Identical bytes are not promised, because encoders can differ between versions and platforms.

---

## 8. Validation and Error Handling

### 8.1 Validation rules

An **error** blocks the affected output type. A **warning** informs the user but does not block anything. Rules apply only to kept moments, so a problem inside a cut is ignored.

| ID | Check | Video export | Voice-only export |
|---|---|---|---|
| V-01 | Every used recording can be found and read | Error | Error, if its audio is used |
| V-02 | Every used recording matches its fingerprint | Warning | Warning, if its audio is used |
| V-03 | Every interval ends after it starts and lies inside the project range | Error | Error, except for video decisions |
| V-04 | At least one moment is kept after all cuts | Error | Error |
| V-05 | A camera is selected at every kept moment | Error | Not checked |
| V-06 | No two camera selections overlap | Error | Not checked |
| V-07 | The selected camera covers its interval | Error | Not checked |
| V-08 | Each selected audio stream covers its interval | Error | Error |
| V-09 | The same audio stream is not selected twice at one moment | Error | Error |
| V-10 | Gain is inside the allowed range | Error | Error |
| V-11 | At least one audio stream is audible at every kept moment | Warning | Warning, or an error if there is no audio at all |
| V-12 | Zoom and pan stay inside the source picture | Error | Not checked |
| V-13 | The destination is writable, and the estimated size fits on the disk | Error | Error |

### 8.2 Message style

A message states the problem, the place and the next step:

> **Video export is not possible yet.** No camera is selected between 00:24 and 00:30. Choose a camera for this interval.

The application does not choose another camera on its own, because the final video would then contain a decision nobody made.

### 8.3 Failures outside validation

| Situation | Required behaviour |
|---|---|
| Unsupported or damaged file at import | Reject the file, name the reason, continue with the others |
| FFmpeg or FFprobe missing or not starting | Explain that media functions are unavailable. Projects can still be opened and saved |
| Saving fails | Keep the last saved version and the open edits, and report the error |
| Rendering stops with an error, or the disk becomes full | Remove the temporary file, keep the project, show the reason |
| User cancels rendering | Stop FFmpeg, remove the temporary file, keep the project |
| Application closes during rendering | No file has the final name. Leftover temporary files are found and removed at the next start |
| Project was saved by a newer application version | Do not open or change it, and explain why |

---

## 9. Non-Functional Requirements

| ID | Requirement | How it will be checked |
|---|---|---|
| **NFR-01 Usability** | A user with basic podcast experience can complete the workflow from import to export without technical knowledge of FFmpeg | Task-based user sessions |
| **NFR-02 Performance** | Inspection, preview preparation and rendering run outside the interface process, so the interface stays usable. Limits for track count, resolution and length are measured and documented | Measurements on documented hardware |
| **NFR-03 Reliability** | A crash or failed operation never damages the last saved project or an existing output file | Forced interruption tests |
| **NFR-04 Security** | Passwords are hashed. The interface process has no direct file or process access. Secrets are not committed to the repository | Code review and tests of the bridge |
| **NFR-05 Maintainability** | The timeline core has no dependency on the interface, the database or FFmpeg | Automated check of module imports |
| **NFR-06 Local processing** | Preview and rendering run on the client device, and media is never uploaded | Full workflow without a network connection |
| **NFR-07 Portability** | One operating system is the tested baseline. Others are listed as supported only after testing | Documented test environment |
| **NFR-08 Testability** | Timeline rules, validation and render planning can be tested without opening the interface or running FFmpeg | Unit tests |
| **NFR-09 Resource use** | Long recordings are not loaded fully into memory. Temporary files and preview copies can be removed | Memory measurements with long files |
| **NFR-10 Privacy** | The repository contains only synthetic or explicitly authorised test recordings | Repository review |
| **NFR-11 Accessibility** | Main functions work by keyboard, and errors are not shown by colour alone | Checklist review |

---

## 10. Proposed Architecture

```mermaid
flowchart TB
  subgraph ui["Interface process"]
    screens["Project, timeline and export screens"]
    preview["Preview player"]
  end
  bridge["Preload bridge<br/>small set of checked requests"]
  subgraph main["Main process"]
    service["Project and account service"]
    jobs["Media jobs"]
  end
  core["Timeline core<br/>shared TypeScript code"]
  db[("SQLite")]
  tools["FFprobe and FFmpeg"]
  files["Original recordings"]

  screens --> bridge
  preview --> bridge
  bridge --> service
  bridge --> jobs
  preview -.uses.-> core
  screens -.uses.-> core
  service -.uses.-> core
  jobs -.uses.-> core
  service --> db
  jobs --> tools
  tools -->|only read| files
```

| Component | Responsibility | Must not do |
|---|---|---|
| **Interface** | Show projects, tracks, timeline, messages and progress | Access files, the database or FFmpeg directly |
| **Preview player** | Play the composition calculated by the timeline core | Define its own rules for cuts or offsets |
| **Preload bridge** | Offer a small, fixed set of requests | Expose general file or process access |
| **Project and account service** | Accounts, ownership checks, saving and loading | Change editing decisions |
| **Timeline core** | Time mapping, cuts, selections, validation, derived segments | Depend on Electron, SQLite or FFmpeg |
| **Media jobs** | Inspection, preview copies, rendering, checking output | Interpret decisions differently from the core |

### Security measures

- Context isolation and process sandboxing stay enabled, Node.js integration stays off in the interface, and the main process validates the sender and content of every request. This follows Electron's security recommendations [3].
- FFmpeg is started with a list of arguments, never with a command line built from text. A file name therefore cannot be interpreted as a command.
- For passwords, Argon2id is the preferred algorithm, with scrypt as the alternative if Argon2id cannot be packaged reliably. This follows the OWASP recommendation [4].

---

## 11. Technology Comparison

The choices below are proposals based on documentation. The prototypes in [Section 15](#15-testing-and-evaluation) test the uncertain ones.

### 11.1 Desktop framework

| Criterion | Electron | Tauri |
|---|---|---|
| Web engine | Chromium is included, so the engine is the same on every system | Uses the system's engine: WebView2 on Windows, WebKit on macOS and Linux [5] |
| Backend language | TypeScript on Node.js | Rust |
| Running FFmpeg | Child process from Node.js | Bundled external program |
| Application size | Larger | Smaller |

**Proposed: Electron.** The preview depends strongly on how the web engine plays media. A single known engine removes one cause of differences between computers, and the whole application can be written in TypeScript. The larger size is an accepted disadvantage.

### 11.2 Media processing

| Approach | Strength | Limitation | Planned role |
|---|---|---|---|
| Media elements with Web Audio | Simple playback, mixing and gain | Each video element plays on its own, so several can drift apart | Preview, first choice |
| WebCodecs | Control over single frames | Does not read video files itself. A separate library must extract the encoded data [6] | Preview, if the first choice is too inaccurate |
| FFmpeg in WebAssembly | FFmpeg functions inside the web engine | Memory limits. Users report failures with large files [7] | Not planned |
| Native FFmpeg | Many formats and a complete filter system | Must be packaged for each system. Too slow to start for every playhead movement | Final export |

**Trade-off:** browser APIs react quickly but support fewer formats and give less control over timing. Native tools give control and format support but are not interactive.

**Proposed: a combination.** Browser APIs are used for preview and native FFmpeg for export. The cost is that two engines could produce two different results. The shared timeline core reduces this risk, and tests must measure what remains.

### 11.3 Synchronisation

| Method | Strength | Limitation | Planned role |
|---|---|---|---|
| Recording timestamps in the files | No work for the user | Device clocks may be wrong or missing | Not relied on |
| Manual alignment at a clap or other shared event | Understandable and always available | Takes time and care | **Required baseline** |
| Cross-correlation of audio signals | Can suggest an offset automatically | Can fail with noise, repeated sounds or little shared audio | Optional extension |

---

## 12. Preview and Rendering

### 12.1 Preview

For a given playhead position, the preview:

1. asks the timeline core whether the moment is kept, and jumps to the end of the cut if not;
2. reads the active camera, framing, audio streams and gain;
3. calculates the source time for each file;
4. shows the picture and mixes the audio.

**Clock:** the audio is proposed as the leading clock, and the picture is corrected to follow it, because gaps in sound are easily noticed.

**Performance:** if large recordings do not play smoothly, reduced copies are used for preview. They keep the timing of the original. Export always uses the original files.

The preview is not promised to be exact to the frame. As a reference, ITU-R BT.1359 reports that viewers begin to notice sound that is about 45 ms early or 125 ms late [8]. Staying inside this range is the *provisional* target for the preview.

### 12.2 Rendering

```mermaid
flowchart LR
  a["Snapshot"] --> b["Validate"] --> c["Plan"] --> d["Render"] --> e["Verify"] --> f["Finish"]
  b -- error --> x["Show reason<br/>keep project<br/>no final file"]
  d -- error or cancel --> x
  e -- error --> x
```

| Step | What happens |
|---|---|
| **Snapshot** | The edit document is copied, so later changes cannot affect the running export |
| **Validate** | The rules in Section 8 are checked for the chosen output type |
| **Plan** | The timeline core derives segments with exact source times, as in Section 4.9 |
| **Render** | FFmpeg trims, crops, scales, sets gain, mixes and joins the segments, and writes a temporary file such as `episode.partial.mp4` |
| **Verify** | FFprobe checks that the file is readable, has the expected streams and has the expected length within a documented tolerance |
| **Finish** | The temporary file receives its final name, and only now is success reported |

Sources can differ in resolution, frame rate and sample rate. They are converted to the output profile before the segments are joined.

### 12.3 Performance limits

The main cost factors are resolution, codec, the number of simultaneously played sources and recording length. No limits are stated yet, because none have been measured. They will be documented with the hardware used.

---

## 13. Media Formats and Export Assumptions

A file extension does not guarantee that a file can be used, because the codec inside also matters. Two questions are therefore separate:

- **Can it be imported?** FFprobe must read it, and FFmpeg must decode it.
- **Can it be previewed directly?** The web engine must also play it. If not, a preview copy is needed.

### Proposed input formats

| Type | Containers | Codecs to be tested first |
|---|---|---|
| Video | MP4, MOV | H.264 video with AAC or PCM audio |
| Audio | WAV, MP3, M4A | PCM, MP3, AAC |

A combination becomes *supported* only after it passes import, preview and export tests. The final list will be published with the results.

### Proposed output profiles

| Setting | Video | Voice-only |
|---|---|---|
| Container | MP4 | WAV |
| Video | H.264, 1920 × 1080 | None |
| Frame rate | One constant rate for the whole output, chosen from the project's sources | Not applicable |
| Audio | AAC, 48 kHz, stereo | PCM, 48 kHz, stereo |

### Assumptions

- Recordings with a variable frame rate, which is common on phones, are converted to the constant output rate by time, not by frame number.
- Mono microphones are placed equally in both stereo channels.
- The licence of FFmpeg depends on the parts included in the build. A build with the H.264 encoder libx264 falls under the GPL [9]. This must be documented when the application is packaged.

---

## 14. Acceptance Criteria

The baseline is accepted when every criterion can be demonstrated.

| ID | Acceptance criterion | Requirement |
|---|---|---|
| AC-01 | A user can register, log in and log out. A second user cannot see or open the first user's projects. | FR-01 |
| AC-02 | A user can create, rename, reopen and delete a project. Deleting it leaves all recordings in place. | FR-02 |
| AC-03 | Several audio and video files can be imported, and audio inside a video file can be selected. | FR-03 |
| AC-04 | Sources can be assigned to participants, and the assignment can be changed. | FR-04 |
| AC-05 | With offset +3.2 s, project time 10.0 s reads the source at 6.8 s. With −1.4 s, it reads 11.4 s. | FR-05 |
| AC-06 | Removing `[12, 18)` from a 30 s project gives a 24 s output. Adding the cut `[15, 20)` gives 22 s. | FR-06 |
| AC-07 | The visible camera changes at the selected times in preview and export. | FR-08 |
| AC-08 | Two or more audio streams are audible together, and each gain setting has the expected effect in preview and export. | FR-07 |
| AC-09 | Default framing and an override for one interval appear in preview and export. | FR-08 |
| AC-10 | The preview of the worked example shows the sources and source times of Section 4.9. | FR-09 |
| AC-11 | The worked example renders locally to a playable video of the expected length. | FR-10 |
| AC-12 | The worked example exports as voice-only audio, also when a camera choice is missing. | FR-10 |
| AC-13 | After saving, closing and reopening, the edit document is identical. | FR-11 |
| AC-14 | Each error in Section 8.1 is detected and reported with its source or interval. | FR-12 |
| AC-15 | Stopping FFmpeg during rendering produces an error, no final file and an unchanged project. | FR-10, FR-12 |
| AC-16 | A moved recording can be linked again, and all decisions are kept. | FR-12 |
| AC-17 | The original recordings are byte-for-byte unchanged after the complete workflow. | FR-03 |

---

## 15. Testing and Evaluation

### 15.1 Central question

> Can one validated, non-destructive edit-decision model keep synchronisation, cuts, selections, gain and framing consistent across saving, preview and final rendering?

### 15.2 Test recordings

The project will create its own synthetic recordings with visible flashes and audible claps at known times, a different label and test tone for each source, and known offsets. The correct result can then be calculated **before** the application is run.

### 15.3 Test levels

| Level | Covers | Example |
|---|---|---|
| Unit | Timeline core | Offsets, interval borders, merged cuts, derived segments, every validation rule |
| Integration | Core with SQLite, FFprobe and FFmpeg | Save and reopen, relinking, verification of a rendered file |
| End-to-end | Complete application | From login to both export types |
| User sessions | Usability | Can people with basic podcast experience finish an episode without help? |

### 15.4 Measurements

| Question | Measurement | *Provisional* target |
|---|---|---|
| Is the export synchronised? | Time between a flash and its clap, compared with the calculated value | At most one output frame |
| Is the length correct? | Output length compared with the kept duration | At most one output frame plus encoder padding |
| Is the preview close enough? | Time between flash and clap during playback and after jumps | Inside the range in Section 12.1 |
| Do preview and export agree? | Active source and source time at chosen moments | Same source, and time within the preview target |
| What are the practical limits? | Playback, memory and render time for different lengths and track counts | None set. Results are reported |

Results will be reported with the hardware, software versions and test files used, including results that miss a target.

### 15.5 Prototypes for the highest risks

| Prototype | Question | If the result is not good enough |
|---|---|---|
| **1. Synchronised preview** | Do two cameras and two microphones stay together during playback and across a cut? | Smaller preview copies first, then WebCodecs |
| **2. FFmpeg cut and mix** | Does the worked example render with every clap at the calculated time? | Render each segment separately, then join them |
| **3. Long recordings** | How much do two devices drift apart over a full episode? | Document a limit. Drift correction stays future work |

---

## 16. Optional Extensions

None of these is needed to complete the project. They will be started only after the baseline passes its acceptance criteria.

### Named in the official assignment

| Extension | Note |
|---|---|
| Automatic signal-based synchronisation | First candidate (see below) |
| Multiple simultaneous video layouts | Would replace the rule of exactly one camera with predefined layouts |
| Mute, fades and audio processing beyond gain | |
| Non-identifying face tracking for framing | Detects a face position and never identifies a person |
| Subtitle generation | |
| Social-media export presets | |

### Own proposals

- Suggesting pauses to cut, based on audio level or voice activity detection.
- Suggesting camera switches, based on which participant's microphone is active.
- Correcting clock drift in long recordings.

### Principle for all automatic features

The application **suggests** and the user **decides**. A suggestion never replaces a manual decision without confirmation.

### Automatic synchronisation in brief

Two recordings of the same room contain similar sound. Cross-correlation shifts one signal against the other and calculates how well they match at each position. The best match gives a suggested offset. This is an established method for estimating time delays [10].

The application would show the suggestion with a confidence value, for example based on how clearly the best match stands out from the second best. With low confidence, it would recommend manual alignment.

---

## 17. Development Stages

| Stage | Work | Finished when |
|---|---|---|
| **1. Prove** | Timeline core with unit tests, and the three prototypes | The timeline tests pass, and the preview method is decided |
| **2. Foundation** | Application shell, accounts, projects, storage, import, participants, offsets | An aligned project survives closing and reopening |
| **3. Edit and preview** | Cuts, selections, gain, framing, validation, preview | The worked example can be edited and played |
| **4. Export and evaluate** | Video and voice-only export, failure handling, tests, user sessions | All acceptance criteria are checked and the results are documented |

The order follows the risk: a mistake in the timeline core or the preview would affect everything built on top. Optional extensions come after stage 4.

---

## 18. Risks and Open Questions

### Risks

| Risk | Effect | Response |
|---|---|---|
| Several players drift apart in the preview | The user judges synchronisation incorrectly | Prototype 1, audio as the leading clock, WebCodecs as fallback |
| Preview and export differ | The export is not what the user approved | Shared timeline core, one mixing policy, comparison tests |
| Device clocks drift in long recordings | Alignment is correct at the start and wrong at the end | Prototype 3 and a documented limit |
| Large files are slow | Preview is not usable | Reduced preview copies and documented limits |
| The scope is too large for the available time | The baseline remains unfinished | Extensions only after stage 4 |

### Open questions for the supervisor

1. Are local accounts sufficient, or does the assignment expect accounts that work on several computers?
2. Is SQLite with one JSON edit document per project acceptable? Presentation 1 proposed a JSON project file.
3. Which operating system should be the tested baseline?
4. Are the provisional limits for synchronisation in Section 15.4 appropriate?

### Decisions that depend on testing

- The preview method: media elements or WebCodecs.
- The final list of supported codecs.
- The limits for resolution, length and number of tracks.
- How a forgotten password can be handled without a server.

---

## 19. References

1. FFmpeg, *Filters Documentation*, `amix`: <https://ffmpeg.org/ffmpeg-filters.html>. Default value of `normalize`: <https://www.ffmpeg.org/doxygen/trunk/af__amix_8c_source.html>
2. SQLite, *SQLite As An Application File Format*: <https://www.sqlite.org/appfileformat.html>
3. Electron, *Security*: <https://www.electronjs.org/docs/latest/tutorial/security>
4. OWASP, *Password Storage Cheat Sheet*: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
5. Tauri, *Webview Versions*: <https://v2.tauri.app/reference/webview-versions/>
6. MDN, *WebCodecs API*: <https://developer.mozilla.org/en-US/docs/Web/API/WebCodecs_API>
7. ffmpeg.wasm, user discussion of file-size limits, issue 623: <https://github.com/ffmpegwasm/ffmpeg.wasm/issues/623>
8. ITU-R, *Recommendation BT.1359-1: Relative timing of sound and vision for broadcasting*, 1998: <https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.1359-1-199811-I!!PDF-E.pdf>
9. FFmpeg, *License and Legal Considerations*: <https://www.ffmpeg.org/legal.html>
10. C. H. Knapp and G. C. Carter, "The generalized correlation method for estimation of time delay", *IEEE Transactions on Acoustics, Speech, and Signal Processing*, vol. 24, no. 4, pp. 320–327, 1976, doi:10.1109/TASSP.1976.1162830.

Online sources were accessed on 30 December 2026.
