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
**Student:** Abdellatif Rabah Gherbi (Neptun: AM0MKL)  
**Supervisor:** Gergely Laborci

> **Status:** the project is in the specification and design stage. Nothing described here has been implemented or measured. Values marked *provisional* are design targets that prototypes and tests may change.

### Contents

**Introduction**

1. [Introduction](#1-introduction)

**Functional specification**

2. [System Context and Users](#2-system-context-and-users)
3. [Scope and Priorities](#3-scope-and-priorities)
4. [Timeline Rules](#4-timeline-rules)
5. [Functional Requirements](#5-functional-requirements)
6. [Use Cases](#6-use-cases)
7. [Data Model and Persistence](#7-data-model-and-persistence)
8. [Validation and Error Handling](#8-validation-and-error-handling)
9. [Non-Functional Requirements](#9-non-functional-requirements)

**Technical specification**

10. [Proposed Architecture](#10-proposed-architecture)
11. [Technology Comparison](#11-technology-comparison)
12. [Media Pipelines](#12-media-pipelines)
13. [Media Formats and Export Assumptions](#13-media-formats-and-export-assumptions)
14. [Security and Privacy](#14-security-and-privacy)

**Verification and planning**

15. [Testing and Traceability](#15-testing-and-traceability)
16. [Optional Extensions](#16-optional-extensions)
17. [Development Stages](#17-development-stages)
18. [Decisions and Open Questions](#18-decisions-and-open-questions)
19. [References](#19-references)

### Identifiers

| Prefix | Meaning | Section |
|---|---|---|
| BR | Business rule: how the system interprets time and decisions | 4 |
| FR, AC | Functional requirement and its acceptance criterion | 5 |
| UC | Use case | 6 |
| V, E | Validation rule and error | 8 |
| NFR | Non-functional requirement | 9 |
| TC | Test case | 15 |
| D | Design decision | 18 |

Identifiers are never renumbered. An item added later takes the next free number, so numbers do not always appear in order.

---

## 1. Introduction

### 1.1 Purpose and audience

This document defines what the Multitrack Podcast Video Editor shall do, how its behaviour is interpreted, how invalid states are handled, and how the result will be verified. It is the basis for the implementation.

It is written for the supervisor, who evaluates scope and correctness, and for the developer, who implements and tests it. The [project outline](01-project-outline.md) explains the background, motivation and research question.

### 1.2 System purpose

The application turns several independent recordings of one podcast conversation into a single edited episode. The user organises recordings by participant, aligns them on a shared timeline, removes unwanted parts, chooses who is seen and heard, previews the result, and exports a video or voice-only audio.

The application is more than a graphical interface for FFmpeg. FFmpeg can cut, scale and mix files, but it knows nothing about participants, offsets or editing decisions. The main engineering task is to give each decision **one meaning** in the timeline, the saved project, the preview and the export.

### 1.3 Definitions

| Term | Definition |
|---|---|
| **Participant** | A person in the podcast to whom recordings are assigned |
| **Media source** | One imported file, for example a camera recording |
| **Media stream** | One video or audio track inside a media source |
| **Source time** | Position inside one media source. Time 0 is the earliest start of any stream in the file |
| **Stream coverage** | The project time in which a stream has content (BR-05) |
| **Project time** | Position on the shared clock of the original conversation |
| **Output time** | Position in the edited episode, after cuts |
| **Synchronisation offset** | The project time at which a source starts |
| **Global cut** | A project-time interval removed from every track |
| **Kept moment** | A project time inside the project range and outside every cut |
| **Camera selection** | The decision which video source is visible during an interval |
| **Audio selection** | The decision that an audio stream is audible during an interval |
| **Gain** | A volume change in decibels applied to an audio selection |
| **Full scale** | The largest amplitude that the output can represent, written as 1.0 |
| **Clipping** | The distortion that results when amplitudes above full scale are limited |
| **Framing transform** | The pan and zoom that decide which part of a video is visible |
| **Proxy media** | A smaller copy of a recording, used only for preview |
| **Edit document** | The structured record of all editing decisions in a project |
| **Validated segment** | A kept interval in which all decisions are constant, calculated from the edit document |
| **Render plan** | The ordered list of validated segments with output settings, used to control FFmpeg |
| **Project snapshot** | An unchangeable copy of the edit document, taken when an export starts |

### 1.4 Assumptions and dependencies

**Assumptions**

- All recordings in a project belong to the same conversation.
- Recordings stay available on the user's computer while the project is in use.
- One user edits a project at a time, on one computer.
- One constant offset per source is accurate enough for the supported recording length. This must be tested ([Section 15.3](#153-prototypes-for-the-highest-risks)).

**Dependencies**

- A desktop operating system with a local file system.
- FFmpeg and FFprobe, supplied with the application or installed separately.
- The web engine included in the desktop framework, for preview.

### 1.5 Referenced documents

- [Project application](00-application.md)
- [Project outline](01-project-outline.md)
- [Presentation 1](03-presentation.md) and [Presentation 2](04-presentation-2.md)
- External sources: [Section 19](#19-references)

If these project documents differ, this specification describes the current design. [Section 18.3](#183-differences-from-earlier-documents) lists the known differences.

---

## 2. System Context and Users

### 2.1 System boundary

```mermaid
flowchart LR
  user["Podcast editor"] --> app
  subgraph pc["User's computer"]
    rec["Original recordings<br/>(only read)"] --> app["Multitrack Podcast<br/>Video Editor"]
    app <--> db[("Local database")]
    app <--> ff["FFmpeg and FFprobe"]
    app --> out["Video or<br/>voice-only file"]
  end
```

| Inside the application | Outside the application |
|---|---|
| User and project management | Operating system and file system |
| Media management and editing | FFmpeg and FFprobe, which run as separate programs |
| Validation, preview and export control | The recordings themselves |
| Persistence of projects and decisions | Recording the podcast and publishing the episode |

No server is part of the proposed design. If the supervisor requires accounts that work on several computers, a small account service could be added, but media would still never leave the user's computer.

### 2.2 User roles

| Role | Description | Permissions |
|---|---|---|
| **Visitor** | Unauthenticated user | Register and log in |
| **Registered user** | Authenticated user | Create projects and list their own projects |
| **Project owner** | The registered user who created a project | Open, edit, rename, save, export and delete that project |

A project has exactly one owner. Sharing is outside the scope, so no further roles are needed.

The typical user understands basic podcast production but may have little video-editing experience. The application must not require knowledge of FFmpeg, codecs or timestamps.

---

## 3. Scope and Priorities

### 3.1 Priority and basis

Every requirement has a priority and a basis, so official requirements are never confused with design ideas.

| Priority | Meaning |
|---|---|
| **P0** | Required baseline |
| **P1** | Recommended reliability and usability enhancement |
| **P2** | Proposed automation extension |
| **P3** | Future work |

| Basis | Meaning |
|---|---|
| **Official** | Named in the project assignment |
| **Derived** | Not named in the assignment, but needed to fulfil it correctly |
| **Proposed** | Own idea |

A few P1 requirements are marked **P1, early**. They are not official, but they are built in the same stage as the P0 function they support.

### 3.2 Outside the scope

- Intro and outro production.
- Professional motion graphics and general-purpose visual effects.
- Replacing a professional video-editing suite.
- Commercial distribution.
- Collaboration between several users.

Optional extensions are described in [Section 16](#16-optional-extensions).

---

## 4. Timeline Rules

These business rules are the core of the project. Preview, validation and rendering must apply them through the same code.

### 4.1 Time and synchronisation

| ID | Rule |
|---|---|
| **BR-01** | Original recordings are never changed. |
| **BR-02** | Every editing decision is stored in project time. Source times and output times are only calculated. |
| **BR-03** | **source time = project time − offset.** Every module uses this formula and sign. |
| **BR-04** | A positive offset means that a source starts after the zero point. A negative offset means that it started before it. |
| **BR-05** | Coverage belongs to a **stream**, not to the whole file. A stream that starts at source time `s` and lasts `d`, in a source with offset `O`, covers project time **`[O + s, O + s + d)`**. Outside this range it has no content. |
| **BR-06** | The offset belongs to the media source. All streams in one file move together, because they share its clock. |
| **BR-07** | Project time starts at 0. The project covers `[0, P)`. By default, `P` is the latest end of any stream. The user may set an earlier end. |
| **BR-08** | Moving the zero point by `Δ` subtracts `Δ` from every offset, every decision and a project end set by the user, so existing edits stay on the same moments. A positive `Δ` moves it later, a negative `Δ` earlier. |
| **BR-33** | If a move would place any part of a decision outside the project range, or a project end set by the user at or before 0, the **whole move is refused** and nothing changes. The application lists the affected decisions. It never shortens or removes them itself. |
| **BR-34** | Moving the zero point earlier exposes new project time at the start. It contains no decisions, and the application adds none. Validation reports it like any other time without a selection. |

**Before a source starts.** If the project clock is at 2 s and a source has offset +3.2 s, the formula gives −1.2 s. The source has no content there and cannot be used.

**Before the project starts.** A source with offset −1.4 s contains 1.4 s of material before the zero point. This material stays in the file but is not part of the project. To use it, the user moves the zero point earlier.

**Streams inside one file.** A camera may start its sound later than its picture, and stop it earlier. For example, a source has offset +2 s. Its video covers source time `[0, 20)`, and its audio covers `[0.5, 19)`. In project time, the video covers `[2, 22)` and the audio covers `[2.5, 21)`. At project time 2.25 s, the source time is 0.25 s for both streams. The video has content there, but the audio does not.

**Moving the zero point later.** In the worked example ([Section 4.6](#46-complete-worked-example)), a move by 2 s would turn the camera selection `[0, 12)` into `[−2, 10)`. The move is refused. The user can first shorten the listed selections so that they start at 2 s or later, and then repeat the move.

**Moving the zero point earlier.** In the same example, a move by −2 s turns the selection into `[2, 14)`. The new time `[0, 2)` has no camera, so video export is blocked until the user chooses one or cuts this time.

**Example 1: offsets.** These values are illustrative, and the number of sources is not limited to four.

| Source | Offset | Source time at project time 10.0 s |
|---|---:|---:|
| Camera A | 0.0 s | 10.0 s |
| Camera B | +3.2 s | 10.0 − 3.2 = **6.8 s** |
| Microphone A | +0.8 s | 9.2 s |
| Microphone B | −1.4 s | 10.0 + 1.4 = **11.4 s** |

### 4.2 Intervals and cuts

| ID | Rule |
|---|---|
| **BR-09** | Intervals include their start and exclude their end: `[start, end)`. |
| **BR-10** | An interval is valid only if `end > start` and it lies inside the project range. Invalid intervals are reported, never corrected silently. |
| **BR-11** | A cut applies to every track. |
| **BR-12** | Before use, cuts are sorted and merged when they overlap or touch. No moment is subtracted twice. |
| **BR-13** | Cuts are stored as the user made them. Merging happens only in the calculation, so removing one of two overlapping cuts restores the correct part. |
| **BR-14** | For a kept moment `t`, **output time = t − total length of all merged cuts before t**. A moment inside a cut has no output time. |
| **BR-15** | To convert output time `u` back, start with `u` and go through the merged cuts in order. Add the length of each cut that starts at or before the current value. |
| **BR-38** | Output time covers `[0, L)`, where `L` is the total kept duration. `L` is the end boundary, not a playable moment. BR-15 applies only to `0 ≤ u < L`. The boundary `L` belongs to the end of the last kept interval. |

**Example 2: one cut.** Removing `[12, 18)` from a 30-second project keeps `[0, 12)` and `[18, 30)`. The output lasts 30 − 6 = **24 s**. Project time 20 s becomes output time 14 s. In the other direction, output time 12 s is project time 18 s. Output time 24 s is the end boundary. It belongs to project time 30 s, which is itself excluded, so no frame or sound is played there.

**Example 3: overlapping cuts.** Cuts `[12, 18)` and `[15, 20)` merge into `[12, 20)`. They remove 8 s, not 11 s, so the output lasts **22 s**.

**Example 4: exact boundary.** Camera A is selected for `[0, 10)` and Camera B for `[10, 20)`. At exactly 10 s, only Camera B is active.

### 4.3 Selections, gain and framing

| ID | Rule |
|---|---|
| **BR-16** | A video export needs exactly one selected camera at every kept moment. |
| **BR-17** | Sound is selected independently of the picture. A participant can be heard without being visible. |
| **BR-18** | Any number of audio streams can be audible together, but each stream only once at a time. |
| **BR-19** | Gain is stored in decibels for each audio selection. The default is 0 dB, and the *provisional* range is −60 dB to +12 dB. A gain of `g` dB multiplies the amplitude by `10^(g/20)`. |
| **BR-20** | Mixing means adding the streams after their gain is applied. The sum is calculated with floating-point values. The application never lowers the volume automatically because several streams are active. |
| **BR-35** | Amplitudes above full scale are kept during mixing. In the final step, every value outside `[−1.0, 1.0]` is limited to the nearest end of this range. Preview and export use the same rule. FR-07.7 describes how the user is told about it. |
| **BR-21** | Each video source has a default framing. An override replaces it for one whole interval, without animation. |
| **BR-36** | Overrides of one video source never overlap. A new or changed override replaces the overlapping part of an older one, and the unaffected parts of the older one stay. Removing an override restores the default framing in its interval, not an override that it replaced. |
| **BR-22** | Zoom is at least 1.0, and the visible area stays inside the source picture. |

A selection may span a cut. Only its kept part is used.

**How framing is measured.** Zoom 1.0 is the largest area with the shape of the output picture that fits inside the source picture. Zoom `z` shows an area with `1/z` of that width and height. For a 1920 × 1080 source and output, zoom 1.2 shows 1600 × 900 pixels, scaled up to fill the output. Pan is the centre of the visible area, stored as fractions of the source width and height, so it does not depend on resolution.

Framing that moves continuously between two positions would be keyframe animation. It is not part of the baseline.

**Example 5: overlapping overrides.** A camera has an override for `[10, 20)` with zoom 1.2. The user adds another for `[15, 25)` with zoom 1.5. The result is `[10, 15)` with zoom 1.2 and `[15, 25)` with zoom 1.5. The zoom is therefore 1.2 at 12 s, and 1.5 at 17 s and 23 s. If the second override is removed, the default framing applies in `[15, 25)`.

**Example 6: a mix above full scale.** Two microphones have the amplitude 0.8 at the same moment and in phase. Their gains are 0 dB and −3 dB. The sum is 0.8 + 0.8 × 10^(−3/20) = 0.8 + 0.566 = **1.366**, which is about 2.7 dB above full scale. The output is limited to 1.0, and the application shows clipping. The user can lower the gain.

Limiting values at full scale only defines what happens to a mix that is too loud. It is not a limiter, compressor or loudness normalisation. These would be audio processing beyond gain, which is an optional extension.

### 4.4 Validity, export and automation

| ID | Rule |
|---|---|
| **BR-23** | A project with errors can always be saved, but not exported in an output type that the errors affect. |
| **BR-24** | Validation depends on the output type. Voice-only export ignores camera and framing problems. |
| **BR-25** | A missing recording is reported. Its decisions are kept, and no other recording or stream replaces it without the user's decision. |
| **BR-26** | An export uses an unchangeable snapshot. Later edits do not affect it. |
| **BR-27** | An export is reported as successful only after the finished file has been checked. |
| **BR-37** | An export never replaces an original recording, **even if the user confirms the replacement**. This applies to every recording that a project in the local database refers to. |
| **BR-28** | Automatic features only suggest. A suggestion becomes a decision when the user accepts it. |

### 4.5 Precision and rounding

| ID | Rule | State |
|---|---|---|
| **BR-29** | Offsets and positions are stored as whole microseconds. | Proposed |
| **BR-30** | An output frame or audio sample belongs to the segment that contains its start time. | Proposed, not tested |
| **BR-31** | Frame and sample positions are calculated from the total output time, never by adding rounded segment lengths. | Proposed, not tested |
| **BR-32** | For each output frame, the source frame with the latest start time at or before the calculated source time is shown. | Proposed, not tested |

**Why microseconds?** Whole numbers avoid accumulated floating-point errors. The rounding error of at most 0.5 µs is far smaller than one audio sample at 48 kHz, which lasts about 20.8 µs. Rational numbers could represent a frame rate such as 30000/1001 exactly, but they make storage and calculation more complicated. They remain the alternative if tests show a visible problem.

**Why BR-31?** At 25 frames per second, a segment rarely ends exactly on a frame. If each segment were rounded separately, small errors would add up with every cut, and picture and sound would slowly separate.

### 4.6 Complete worked example

This example is used throughout the document and is the main reference case for testing. The four sources from Example 1 all end at project time 30 s. Within each camera file, picture and sound start and end together. The user decided:

- **Cut:** `[12, 18)`.
- **Picture:** Camera A for `[0, 12)`, Camera B for `[18, 24)` with zoom 1.2, Camera A for `[24, 30)`.
- **Sound:** Microphone A for `[0.8, 30)` at 0 dB, Microphone B for `[6, 30)` at −3 dB.

The application calculates these segments, in seconds:

| Project time | Output time | Picture, source time | Microphone A, source time | Microphone B, source time |
|---|---|---|---|---|
| `[0, 0.8)` | `[0, 0.8)` | Camera A `[0, 0.8)` | not started | not selected |
| `[0.8, 6)` | `[0.8, 6)` | Camera A `[0.8, 6)` | `[0, 5.2)` | not selected |
| `[6, 12)` | `[6, 12)` | Camera A `[6, 12)` | `[5.2, 11.2)` | `[7.4, 13.4)` |
| `[12, 18)` | removed | | | |
| `[18, 24)` | `[12, 18)` | Camera B `[14.8, 20.8)` | `[17.2, 23.2)` | `[19.4, 25.4)` |
| `[24, 30)` | `[18, 24)` | Camera A `[24, 30)` | `[23.2, 29.2)` | `[25.4, 31.4)` |

The output lasts 24 s. Microphone A cannot be selected before 0.8 s, because it has no content there. The first 0.8 s are therefore silent, which is allowed but produces a warning (V-11).

---

## 5. Functional Requirements

Each group lists its preconditions, requirements, important behaviour, and acceptance criteria. "The system shall" applies to every requirement. Priorities are defined in [Section 3.1](#31-priority-and-basis).

### FR-01 — User Registration and Authentication

**Preconditions:** the local database is available.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-01.1 | Register an account with a unique login name and a password | P0 | Official |
| FR-01.2 | Log a user in with valid credentials, and log them out | P0 | Official |
| FR-01.3 | Keep user records between application starts | P0 | Official |
| FR-01.4 | Show and open only projects owned by the logged-in user | P0 | Official |
| FR-01.5 | Store passwords only as salted hashes from an established algorithm | P0 | Derived |

**Behaviour:** a wrong login name and a wrong password give the same message, so it does not reveal which accounts exist. Ownership is checked in the main process for every project request, not only in the list.

**Limitation:** accounts are local. They separate users inside the application, but they cannot protect data from someone with full access to the computer's files.

**AC-01:** a user can register, log in and log out. A second user cannot list or open the first user's projects. The database contains no readable password.

### FR-02 — Project Management

**Preconditions:** the user is logged in. For FR-02.3 to FR-02.5, the user owns the project.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-02.1 | Create a project with a non-empty name | P0 | Official |
| FR-02.2 | List projects with their names, creation dates and modification dates | P0 | Official |
| FR-02.3 | Open, rename and save a project | P0 | Official |
| FR-02.4 | Delete a project after confirmation | P0 | Official |
| FR-02.5 | Keep all original recordings when a project is deleted | P0 | Derived |

**Behaviour:** the confirmation states that recordings will be kept. If a project has unsaved changes, the application asks before closing it.

**AC-02:** a user can create, rename, save, reopen and delete a project. After deletion, all recordings are still in place.

### FR-03 — Media Import and Inspection

**Preconditions:** a project is open, and FFprobe is available.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-03.1 | Import one or more audio and video files | P0 | Official |
| FR-03.2 | Detect audio streams inside video files and offer them as selectable tracks | P0 | Official |
| FR-03.3 | Read and show duration, streams, codecs, resolution, frame rate, sample rate and channels | P0 | Derived |
| FR-03.4 | Reject unreadable or unsupported files and give the reason | P0 | Official |
| FR-03.5 | Store a reference and a fingerprint, and leave the original untouched | P0 | Derived |
| FR-03.6 | Remove a source from the project after showing which decisions use it | P0 | Derived |

**Behaviour:** compatibility is decided by inspection and the supported list in [Section 13](#13-media-formats-and-export-assumptions), never by the file extension alone. One rejected file does not affect the others in the same import.

**AC-03:** several audio and video files can be imported, and audio inside a video file can be selected. A damaged file is rejected with a reason. The originals are byte-for-byte unchanged after the complete workflow (**AC-17**).

### FR-04 — Participant Management

**Preconditions:** a project is open.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-04.1 | Create, rename and delete participants | P0 | Official |
| FR-04.2 | Assign a source to a participant and change the assignment | P0 | Official |
| FR-04.3 | Show tracks grouped by participant, marked as camera, microphone or audio from video | P0 | Official |

**Behaviour:** a participant can have several sources. A source has at most one participant. A shared recording, such as a wide shot, can stay unassigned and appears in its own group. Deleting a participant keeps the sources and their decisions, and makes the sources unassigned.

**AC-04:** sources can be assigned to participants and reassigned, and no editing decision changes as a result.

### FR-05 — Media Synchronisation

**Preconditions:** at least one source is imported.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-05.1 | Provide one timeline with a common zero point | P0 | Official |
| FR-05.2 | Set a positive or negative offset for each source, by number or by moving the source | P0 | Official |
| FR-05.3 | Let the user choose a reference source and align the others to it | P0 | Derived |
| FR-05.4 | Play several sources together to check the alignment | P0 | Derived |
| FR-05.5 | Save offsets and allow later correction | P0 | Official |
| FR-05.6 | Move the zero point without changing the meaning of existing edits (BR-08) | P0 | Derived |
| FR-05.7 | Show waveforms to make shared events easier to find | P1 | Proposed |

**Behaviour:** the reference source is only a help for alignment. It has an offset like every other source. Waveforms are a proposed enhancement, and manual alignment must work without them. After an offset changes, coverage is checked again and affected decisions are marked.

**AC-05:** with offset +3.2 s, project time 10.0 s reads the source at 6.8 s. With offset −1.4 s, it reads 11.4 s. A move of the zero point either keeps the source time of every decision or is refused (BR-33).

### FR-06 — Timeline Navigation and Cuts

**Preconditions:** a project with at least one source is open.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-06.1 | Show the coverage of each stream, all cuts, and all camera and audio decisions | P0 | Official |
| FR-06.2 | Show a playhead and move it to any project time | P0 | Official |
| FR-06.3 | Show project time and output time with clear labels | P0 | Derived |
| FR-06.4 | Zoom and scroll the timeline for longer projects | P0 | Derived |
| FR-06.5 | Create, change and remove global cuts | P0 | Official |
| FR-06.6 | Calculate kept intervals and output duration after every change | P0 | Derived |
| FR-06.7 | Undo and redo recent editing operations | P1 | Proposed |

**Behaviour:** cuts follow BR-09 to BR-15. Removing a cut restores the original material, together with the decisions that were made for it.

**AC-06:** removing `[12, 18)` from a 30-second project gives a 24-second output. Adding the cut `[15, 20)` gives 22 seconds. Removing the second cut gives 24 seconds again.

### FR-07 — Audio Selection and Mixing

**Preconditions:** at least one source with an audio stream is imported.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-07.1 | Select one or more audible audio streams for any interval, independently of the picture | P0 | Official |
| FR-07.2 | Accept microphone files and audio embedded in video | P0 | Official |
| FR-07.3 | Mix all selected streams at the same time | P0 | Official |
| FR-07.4 | Set the gain of each audio selection | P0 | Official |
| FR-07.5 | Prevent the same stream from being selected twice at one moment | P0 | Derived |
| FR-07.6 | Use the same mixing rule in preview and export (BR-20) | P0 | Derived |
| FR-07.7 | Show clipping during preview, and report it after an export | P1, early | Proposed |
| FR-07.8 | Treat a mix above full scale by one defined rule in preview and export (BR-35) | P0 | Derived |

**Behaviour:** the mixing rule must be set explicitly for export, because FFmpeg's `amix` filter scales its inputs by default [1]. Without this setting, the export would be quieter than a preview that adds the streams. Gain changes volume only. It is not noise reduction or mastering. Clipping is found while mixing, not by validation, and it never blocks an export.

A camera microphone and a separate microphone can record the same voice. Selecting both is allowed, but it can sound like an echo. The user decides.

**AC-08:** two or more streams are audible together, and each gain setting has the expected effect in preview and export.

### FR-08 — Camera Selection and Framing

**Preconditions:** at least one source with a video stream is imported.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-08.1 | Select the visible video source for any interval | P0 | Official |
| FR-08.2 | Switch cameras at any project time without changing the clock | P0 | Official |
| FR-08.3 | Mark missing, conflicting or uncovered camera selections | P0 | Official |
| FR-08.4 | Set a default horizontal position, vertical position and zoom for each video source | P0 | Official |
| FR-08.5 | Override the framing for an interval, and remove the override | P0 | Official |
| FR-08.6 | Keep overrides of one source free of overlaps (BR-36) | P0 | Derived |

**Behaviour:** when the user selects a camera for an interval that already has one, the new selection replaces the old one in that interval. A framing override belongs to one source and has an effect only while this source is visible.

**AC-07:** the visible camera changes at the selected times in preview and export.  
**AC-09:** the default framing and an override for one interval appear in preview and export.

### FR-09 — Preview

**Preconditions:** a project with at least one source is open. The project does not have to be valid.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-09.1 | Play, pause and move to any position | P0 | Official |
| FR-09.2 | Apply offsets, camera and audio selections, gain and framing | P0 | Official |
| FR-09.3 | Skip cuts during playback | P0 | Official |
| FR-09.4 | Show a clear message where no picture is available, and never show another camera instead | P0 | Derived |
| FR-09.5 | Use proxy media if the originals do not play smoothly, and say so | P1, early | Proposed |
| FR-09.6 | Preview the valid parts of an unfinished or invalid project as defined in [Section 8.4](#84-preview-of-unfinished-or-invalid-projects) | P0 | Derived |

**AC-10:** at chosen positions in the worked example, the preview shows the sources and source times listed in Section 4.6.

### FR-10 — Local Rendering and Export

**Preconditions:** the project is open, FFmpeg is available, and validation for the chosen output type finds no errors.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-10.1 | Render the composition as a video file on the user's computer | P0 | Official |
| FR-10.2 | Export voice-only audio with the same cuts, alignment, selections and gain | P0 | Official |
| FR-10.3 | Validate the project separately for each output type (BR-24) | P0 | Derived |
| FR-10.4 | Render from an unchangeable snapshot (BR-26) | P0 | Derived |
| FR-10.5 | Write to a temporary file, check it, and only then create the final file | P0 | Derived |
| FR-10.6 | Let the user choose the destination, and ask before replacing a file | P0 | Derived |
| FR-10.7 | Show progress and allow cancellation | P1, early | Proposed |
| FR-10.8 | Refuse a destination that is an original recording (BR-37) | P0 | Derived |

**AC-11:** the worked example renders to a playable video of the expected length.  
**AC-12:** the worked example exports as voice-only audio, also when a camera selection is missing.  
**AC-15:** stopping FFmpeg during rendering produces an error, no final file, and an unchanged project.  
**AC-18:** an export onto an original recording is refused, also after the user confirms the replacement.

### FR-11 — Data Persistence

**Preconditions:** the user is logged in and owns the project.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-11.1 | Save users, ownership and project details | P0 | Official |
| FR-11.2 | Save participants, sources, streams, offsets, cuts, selections, gain, framing and export settings | P0 | Official |
| FR-11.3 | Restore all decisions exactly when a project is reopened | P0 | Official |
| FR-11.4 | Save completely or not at all | P0 | Derived |
| FR-11.5 | Store a format version, and refuse to open an unknown newer version | P0 | Derived |
| FR-11.6 | Save recovery copies automatically, separate from the version the user saved | P1 | Proposed |

**AC-13:** after saving, closing and reopening, the edit document is identical.

### FR-12 — Validation and Error Recovery

**Preconditions:** a project is open.

| ID | The system shall | Priority | Basis |
|---|---|---|---|
| FR-12.1 | Detect the problems listed in Section 8 | P0 | Official |
| FR-12.2 | Name the affected source or interval and suggest a next step | P0 | Official |
| FR-12.3 | Save unfinished and invalid projects | P0 | Derived |
| FR-12.4 | Prevent exports that are affected by an error | P0 | Official |
| FR-12.5 | Never repair, replace or remove a decision silently | P0 | Derived |
| FR-12.6 | Link a moved or renamed recording again without losing decisions | P1, early | Proposed |
| FR-12.7 | Inspect a recording with changed content again, and use it only after confirmation | P1, early | Proposed |

**AC-14:** every error in Section 8.1 is detected and reported with its source or interval.  
**AC-16:** a moved recording can be linked again, and all decisions are kept. A recording with changed content is used only after a new inspection and confirmation.

---

## 6. Use Cases

The actor is the **project owner** and the project is **open**, unless stated otherwise. In every use case, unsaved changes stay in the open project until the user saves or discards them.

```mermaid
flowchart LR
  a["UC-01, UC-02<br/>Log in, create"] --> b["UC-03 to UC-05<br/>Import, inspect,<br/>assign"] --> c["UC-06<br/>Synchronise"] --> d["UC-07 to UC-10<br/>Cut, select,<br/>mix, frame"]
  d <--> e["UC-11<br/>Preview"]
  d --> f["UC-15, UC-16<br/>Export"]
  f -- problem found --> g["UC-12<br/>Repair"] --> d
```

A project can be saved and reopened (UC-13) at any point.

### UC-01 — Register and Authenticate

| | |
|---|---|
| **Actor and goal** | A visitor wants access to their projects |
| **Trigger** | The application starts, or the user logs out |
| **Requirements** | FR-01 |

1. The visitor chooses to register and enters a login name and password.
2. The application checks that the name is free and stores the account with a password hash.
3. The application logs the user in and shows their project list.

- **Alternative:** an existing user logs in directly.
- **Exception:** the name is taken, so the application asks for another. If login data is wrong, one general message appears.
- **Result:** the user is logged in, or nothing has changed.

### UC-02 — Create and Manage a Project

| | |
|---|---|
| **Actor and goal** | A registered user wants to start or organise their work |
| **Trigger** | The user opens the project list |
| **Requirements** | FR-02 |

1. The user selects "Create Project" and enters a name.
2. The application stores the project with the user as its owner.
3. The empty project opens.

- **Alternative:** the user renames a project, or deletes it after a confirmation that recordings will be kept.
- **Exception:** the name is empty, so nothing is created and the application asks for a name.
- **Result:** the project list shows the current state.

### UC-03 — Import Media

| | |
|---|---|
| **Goal** | Add recordings to the project |
| **Trigger** | The user selects "Import Media" |
| **Requirements** | FR-03 |

1. The user chooses one or more files.
2. The application inspects each file with FFprobe.
3. The application adds each accepted file with offset 0 and shows its streams.

- **Alternative:** the file is already in the project. The application says so, and does not add it twice.
- **Exception:** a file is damaged or unsupported. It is rejected with a reason, and the other files are imported.
- **Result:** accepted recordings are on the timeline, and the originals are unchanged.

### UC-04 — Assign Participants

| | |
|---|---|
| **Goal** | Organise recordings by person |
| **Trigger** | The user opens the participant view |
| **Requirements** | FR-04 |

1. The user creates a participant and enters a name.
2. The user assigns sources to the participant.
3. The timeline groups the tracks by participant.

- **Alternative:** the user moves a source to another participant, or leaves a shared recording unassigned.
- **Exception:** the user deletes a participant who has sources. The sources stay in the project and become unassigned.
- **Result:** the grouping is updated. Editing decisions are not affected.

### UC-05 — Inspect Recordings

| | |
|---|---|
| **Goal** | Check what a file contains |
| **Precondition** | At least one source is imported |
| **Trigger** | The user selects a source |
| **Requirements** | FR-03.2, FR-03.3 |

1. The application shows the duration, streams and technical properties.
2. The user checks whether the expected picture and sound are present.

- **Alternative:** a video contains several audio streams. Each one is listed and can be selected separately.
- **Exception:** a video has no audio stream. The application says so, and no audio track is offered for it.
- **Result:** the user knows which streams can be used. Nothing is changed.

### UC-06 — Synchronise Media

| | |
|---|---|
| **Goal** | Align all recordings on the project clock |
| **Precondition** | At least two sources are imported |
| **Trigger** | The user selects a source to align |
| **Requirements** | FR-05, BR-03 to BR-08 |

1. The user chooses a reference source and finds a shared event, such as a clap.
2. The user moves another source until the event is at the same project time.
3. The application updates the offset and the coverage.
4. The user plays both sources together and corrects the offset if needed.

- **Alternative:** the user enters an offset by number, or moves the zero point. A move that would push a decision outside the project range is refused, and the affected decisions are listed.
- **Exception:** the new offset leaves an existing selection without coverage. The application marks the interval and keeps the decision.
- **Result:** every aligned source has a confirmed offset.

### UC-07 — Remove an Unwanted Interval

| | |
|---|---|
| **Goal** | Leave a section out of the episode |
| **Trigger** | The user marks an interval on the timeline |
| **Requirements** | FR-06.5, FR-06.6, BR-09 to BR-15 |

1. The user sets the start and end, and confirms the cut.
2. The application marks the interval on all tracks.
3. The application shows the new output duration.

- **Alternative:** the user changes the borders of a cut, or removes it to restore the content.
- **Exception:** the end is not after the start. The cut is not created, and the reason is shown.
- **Result:** the cut is stored. No recording is changed.

### UC-08 — Select a Camera

| | |
|---|---|
| **Goal** | Decide who is visible |
| **Precondition** | At least one source has a video stream |
| **Trigger** | The user selects an interval and a camera |
| **Requirements** | FR-08.1 to FR-08.3, BR-16 |

1. The application checks that the camera covers the interval.
2. The application stores the selection and shows it on the timeline.

- **Alternative:** the interval already has a camera. The new selection replaces it only inside the chosen interval.
- **Exception:** the camera does not cover the whole interval. The selection is stored, and the uncovered part is marked as an error.
- **Result:** the selection is stored in project time.

### UC-09 — Select and Mix Microphones

| | |
|---|---|
| **Goal** | Decide who is heard, and how loud |
| **Precondition** | At least one source has an audio stream |
| **Trigger** | The user selects an interval and an audio stream |
| **Requirements** | FR-07, BR-17 to BR-20 |

1. The user makes one or more streams audible in the interval.
2. The user adjusts the gain of each selection.
3. The user listens to the mix in the preview.

- **Alternative:** the user selects audio embedded in a video, also when that camera is not visible.
- **Exception:** the stream is already selected in part of the interval. The application changes the existing selection instead of playing the stream twice.
- **Result:** audio selections and gain values are stored.

### UC-10 — Adjust Framing

| | |
|---|---|
| **Goal** | Show the right part of the picture |
| **Precondition** | A video source is selected |
| **Trigger** | The user opens the framing controls |
| **Requirements** | FR-08.4, FR-08.5, BR-21, BR-22 |

1. The user sets pan and zoom while seeing the result.
2. The user stores it as the default of the source, or as an override for an interval.

- **Alternative:** the user removes an override, and the default applies again. If a new override overlaps an older one, it replaces only the overlapping part (BR-36).
- **Exception:** the visible area would leave the picture. The control stops at the border.
- **Result:** the framing is stored and used in preview and export.

### UC-11 — Preview the Composition

| | |
|---|---|
| **Goal** | Check the edit before export |
| **Trigger** | The user presses play or moves the playhead |
| **Requirements** | FR-09 |

1. The application finds the active decisions at the playhead.
2. The application shows the picture and plays the mixed sound.
3. Playback jumps over cuts until the user pauses or the project ends.

- **Alternative:** the playhead is placed inside a cut. Playback starts at the end of that cut. If nothing is kept after it, playback does not start.
- **Exception:** no camera is available at this moment. A message replaces the picture, and the sound continues. Section 8.4 defines all other cases.
- **Result:** no decision is changed.

### UC-12 — Repair an Invalid Interval

| | |
|---|---|
| **Goal** | Remove an error that blocks the export |
| **Precondition** | Validation has reported at least one problem |
| **Trigger** | The user selects a problem in the list |
| **Requirements** | FR-12.1 to FR-12.5 |

1. The application moves the playhead to the affected interval and explains the problem.
2. The user corrects it, for example by choosing a camera.
3. The application validates again and removes the solved problem from the list.

- **Alternative:** the user cuts the interval instead, because composition errors inside a cut do not matter.
- **Exception:** the correction causes a new problem. It is added to the list.
- **Result:** the problem is solved, or the project is saved as an unfinished draft.

### UC-13 — Save and Reopen

| | |
|---|---|
| **Goal** | Continue the work later |
| **Trigger** | The user saves, or opens a project from the list |
| **Requirements** | FR-11, FR-12.3 |

1. The user saves the project, also if it contains errors.
2. The application stores everything in one transaction.
3. Later, the user opens the project, and the application restores all decisions.

- **Alternative:** the user closes a project with unsaved changes. The application asks whether to save them.
- **Exception:** saving fails. The last saved version stays intact, and the open edits are kept. If the project was saved by a newer version of the application, it is not opened or changed.
- **Result:** the reopened edit document is identical to the saved one.

### UC-14 — Relink a Missing Source

| | |
|---|---|
| **Goal** | Continue after a recording was moved or renamed |
| **Precondition** | A referenced file cannot be found |
| **Trigger** | The user opens the project, and the application reports the missing file |
| **Requirements** | FR-12.6, BR-25 |

1. The user selects the file at its new location.
2. The application compares it with the stored fingerprint.
3. The application restores the link and validates the project.

- **Alternative:** the user continues without the file. All decisions stay visible, and the affected parts are marked.
- **Exception:** the fingerprint does not match, so the content is different. The application inspects the file again with FFprobe and shows what changed, such as duration, codecs, streams and stream start times. If the user cancels, nothing changes. If the user confirms, path, fingerprint and metadata are replaced together, and the project is validated again. The user is asked to check the offset.
- **Streams of a changed file:** every selection keeps its stream index. If this stream is missing or has another type, the selection is marked as an error. The application never moves it to another stream.
- **Result:** the source is available again, or the project is unchanged. No decision is lost.

### UC-15 — Export Video

| | |
|---|---|
| **Goal** | Create the finished video |
| **Trigger** | The user selects "Export Video" and a destination |
| **Requirements** | FR-10, BR-23 to BR-27 |

1. The application takes a snapshot and validates it for video.
2. The application creates the render plan and starts FFmpeg.
3. The user sees the progress.
4. The application checks the temporary file ([Section 12.6](#126-export-lifecycle)) and gives it the final name.
5. The application reports success and the location of the file.

- **Alternative:** a file already exists at the destination. The application asks before replacing it.
- **Exception:** the destination is an original recording. It is refused without the option to replace it, and the user chooses another name.
- **Exception:** validation finds errors. They are listed, and nothing is rendered. Rendering problems are handled in UC-17.
- **Result:** a video file that passed the output check exists.

### UC-16 — Export Voice-Only Audio

| | |
|---|---|
| **Goal** | Create an audio version of the episode |
| **Trigger** | The user selects "Export Voice-Only" and a destination |
| **Requirements** | FR-10.2, FR-10.3, BR-24 |

1. The application validates the snapshot for audio and ignores camera and framing problems.
2. The application renders the selected streams with the same cuts, offsets and gain as the video.
3. The application checks the file and gives it the final name.

- **Alternative:** a camera selection is missing. The export continues, because it needs no picture.
- **Exception:** no audio is selected anywhere. The export is blocked with an explanation.
- **Result:** an audio file that passed the output check exists.

### UC-17 — Handle a Failed or Cancelled Export

| | |
|---|---|
| **Goal** | Recover without losing work |
| **Precondition** | An export is running |
| **Trigger** | FFmpeg, the check or the final rename fails, or the user cancels |
| **Requirements** | FR-10.5, FR-10.7, FR-12.5, BR-27 |

1. The application stops FFmpeg if it is still running.
2. The application removes the temporary file.
3. The application shows the reason and a next step.
4. The user corrects the problem and starts the export again.

- **Alternative:** the application itself was closed. At the next start, it finds the unfinished job and removes the temporary file.
- **Exception:** the temporary file cannot be removed. The application shows its location.
- **Result:** the project is unchanged, no final file was created, and an existing older file is still there.

### UC-18 — Suggest an Offset (optional, P2)

This use case belongs to an extension and is **not** part of the baseline. The user asks for a suggestion, the application proposes an offset with a confidence value, and the user accepts, corrects or rejects it. Only an accepted offset is stored. See [Section 16](#16-optional-extensions).

---

## 7. Data Model and Persistence

This is a conceptual model. Names and details may change during implementation.

### 7.1 Entities and relationships

```mermaid
erDiagram
  USER ||--o{ PROJECT : owns
  PROJECT ||--|| EDIT_DOCUMENT : contains
  PROJECT ||--o{ RENDER_JOB : "is exported by"
  EDIT_DOCUMENT ||--|| EXPORT_SETTINGS : has
  EDIT_DOCUMENT ||--o{ PARTICIPANT : lists
  EDIT_DOCUMENT ||--o{ MEDIA_SOURCE : references
  EDIT_DOCUMENT ||--o{ CUT_INTERVAL : lists
  PARTICIPANT |o--o{ MEDIA_SOURCE : "is assigned"
  MEDIA_SOURCE ||--|{ MEDIA_STREAM : has
  MEDIA_STREAM ||--o{ VIDEO_SELECTION : "is shown by"
  MEDIA_STREAM ||--o{ AUDIO_SELECTION : "is heard by"
  MEDIA_SOURCE ||--o{ FRAMING_OVERRIDE : "is framed by"
```

| Entity | Identifier and attributes | Constraints |
|---|---|---|
| **User** | ID, login name, password hash with parameters, creation date | Login name is unique |
| **Project** | ID, owner ID, name, creation and modification dates, edit document | Exactly one owner, and a non-empty name |
| **Edit document** | Format version, project end, and the lists below | Known version, and project end after 0. All IDs are unique |
| **Participant** | ID, name | Non-empty name |
| **Media source** | ID, participant ID (optional), path, fingerprint, **offset**, default framing | Offset is a whole number of microseconds |
| **Media stream** | Index in the file, type, codec, **start** in source time, **duration**, technical metadata | Index is unique in its source. Start is not negative, and duration is greater than 0 |
| **Cut interval** | ID, start, end | BR-10 |
| **Video selection** | ID, start, end, source ID, stream index | Refers to a video stream |
| **Audio selection** | ID, start, end, source ID, stream index, **gain** | Refers to an audio stream. BR-18, BR-19 |
| **Framing override** | ID, start, end, source ID, zoom, centre | BR-22. Overrides of one source do not overlap (BR-36) |
| **Export settings** | Resolution, frame rate, video and audio profile | Values from Section 13 |
| **Render job** | ID, project ID, output type, state, temporary path, final path, error | States from Section 12.6 |

**Attributes instead of separate entities.** The synchronisation offset is an attribute of the source, and gain is an attribute of the audio selection, because each has exactly one value and no meaning on its own. Default framing and framing overrides together represent the video transform.

**Derived data.** A *validated segment* contains a project interval, an output interval, the active sources, their source times, gain and framing. It is always calculated from the edit document. It is never saved or edited.

### 7.2 Where data is stored

| Data | Location | Authoritative? |
|---|---|---|
| Users, projects, render jobs | SQLite tables | Yes |
| Edit document | JSON document in the project's database row | Yes, the only copy |
| Original recordings | User's own folders, referenced by path | Yes, read only |
| Proxy media and waveforms | Local cache folder | No, can be created again |
| Segments and render plan | Memory only | No, calculated |

### 7.3 Deletion

| Deleted item | What happens |
|---|---|
| Project | Its edit document, finished render-job records and cached files are deleted. Recordings and exported episodes stay. A project cannot be deleted during an export |
| Participant | Sources stay and become unassigned |
| Media source | After confirmation, its selections and overrides are removed from the project. The file stays |
| Cut or selection | Only this decision is removed |
| User account | Not offered in the baseline |

### 7.4 Example edit document

This illustrative document contains the complete example from Section 4.6. Times are in microseconds. Technical metadata, fingerprints and some default values are left out to keep it readable.

```json
{
  "formatVersion": 1,
  "projectEnd": 30000000,
  "participants": [
    { "id": "host", "name": "Host" },
    { "id": "guest", "name": "Guest" }
  ],
  "sources": [
    {
      "id": "camA", "participantId": "host", "path": "/podcast/camera-a.mp4",
      "offset": 0,
      "streams": [
        { "index": 0, "type": "video", "start": 0, "duration": 30000000 },
        { "index": 1, "type": "audio", "start": 0, "duration": 30000000 }
      ],
      "defaultFraming": { "zoom": 1.0, "centerX": 0.5, "centerY": 0.5 }
    },
    {
      "id": "camB", "participantId": "guest", "path": "/podcast/camera-b.mp4",
      "offset": 3200000,
      "streams": [
        { "index": 0, "type": "video", "start": 0, "duration": 26800000 },
        { "index": 1, "type": "audio", "start": 0, "duration": 26800000 }
      ],
      "defaultFraming": { "zoom": 1.0, "centerX": 0.5, "centerY": 0.5 }
    },
    {
      "id": "micA", "participantId": "host", "path": "/podcast/mic-a.wav",
      "offset": 800000,
      "streams": [{ "index": 0, "type": "audio", "start": 0, "duration": 29200000 }]
    },
    {
      "id": "micB", "participantId": "guest", "path": "/podcast/mic-b.wav",
      "offset": -1400000,
      "streams": [{ "index": 0, "type": "audio", "start": 0, "duration": 31400000 }]
    }
  ],
  "cuts": [{ "id": "cut1", "start": 12000000, "end": 18000000 }],
  "videoSelections": [
    { "id": "v1", "start": 0, "end": 12000000, "sourceId": "camA", "stream": 0 },
    { "id": "v2", "start": 18000000, "end": 24000000, "sourceId": "camB", "stream": 0 },
    { "id": "v3", "start": 24000000, "end": 30000000, "sourceId": "camA", "stream": 0 }
  ],
  "audioSelections": [
    { "id": "a1", "start": 800000, "end": 30000000, "sourceId": "micA", "stream": 0, "gainDb": 0 },
    { "id": "a2", "start": 6000000, "end": 30000000, "sourceId": "micB", "stream": 0, "gainDb": -3 }
  ],
  "framingOverrides": [
    {
      "id": "f1", "start": 18000000, "end": 24000000, "sourceId": "camB",
      "zoom": 1.2, "centerX": 0.5, "centerY": 0.45
    }
  ],
  "exportSettings": {
    "width": 1920, "height": 1080, "frameRate": "25/1",
    "videoProfile": "mp4-h264-aac", "audioProfile": "wav-pcm-s24"
  }
}
```

### 7.5 Reproducibility

The same edit document, unchanged recordings and the same export settings must produce an **equivalent** composition: the same segments, sources, timing, gain and framing. Identical bytes are not promised, because encoders can differ between versions and platforms.

---

## 8. Validation and Error Handling

### 8.1 Validation rules

An **error** blocks the affected output type. A **warning** informs the user but blocks nothing. Validation has three stages, and they always run in this order:

1. **Structure:** is the complete edit document usable? This includes decisions inside cuts.
2. **Composition:** are the decisions complete and possible at every kept moment? Problems inside a cut are ignored.
3. **Output:** can the chosen output be created now from these files, at this destination?

Cuts are merged and segments are calculated only after stage 1. Validation never changes the edit document.

**Stage 1: structure**

| ID | Check | Effect if it fails | Video export | Voice-only export |
|---|---|---|---|---|
| V-15 | The format version is known | Document | Error | Error |
| V-16 | All required fields exist and have the right type | Document | Error | Error |
| V-17 | All IDs are present and unique, and a stream index occurs once in its source | Document | Error | Error |
| V-20 | The project end is after 0 | Timeline | Error | Error |
| V-03 | Every interval is valid (BR-10) | Timeline for a cut, otherwise decision | Error | Error, except for camera and framing intervals |
| V-18 | Every referenced participant, source and stream exists | Decision | Error | Error, if it concerns audio |
| V-19 | Camera selections use video streams, and audio selections use audio streams | Decision | Error | Error, if it concerns audio |
| V-21 | The start of a used stream is not negative, and its duration is greater than 0 | Decision | Error | Error, if it concerns audio |
| V-10 | Gain is inside the allowed range | Decision | Error | Error |
| V-12 | Zoom and pan stay inside the source picture | Decision | Error | Not checked |
| V-22 | Overrides of one source do not overlap (BR-36) | Decision | Error | Not checked |

| Effect | Meaning |
|---|---|
| **Document** | The project is not opened for editing. The stored version stays unchanged |
| **Timeline** | The project can be opened, repaired and saved, but no segments can be calculated. Stage 2 does not run |
| **Decision** | Only this decision is unusable. It stays in the document and is marked. Stage 2 runs without it, and does not report the same problem twice |

**Stage 2: composition**

| ID | Check | Video export | Voice-only export |
|---|---|---|---|
| V-04 | At least one moment is kept after all cuts | Error | Error |
| V-05 | A camera is selected at every kept moment | Error | Not checked |
| V-06 | No two camera selections overlap | Error | Not checked |
| V-07 | The selected video stream covers its interval (BR-05) | Error | Not checked |
| V-08 | Each selected audio stream covers its interval (BR-05) | Error | Error |
| V-09 | No audio stream is selected twice at one moment | Error | Error |
| V-11 | At least one audio stream is selected at every kept moment | Warning | Warning, or an error if no audio is selected at all |

**Stage 3: output**

| ID | Check | Video export | Voice-only export |
|---|---|---|---|
| V-01 | Every used recording can be found and read | Error | Error, if its audio is used |
| V-02 | Every used recording matches its fingerprint | Error | Error, if its audio is used |
| V-13 | The destination is writable, and the estimated size fits on the disk | Error | Error |
| V-14 | The destination is not an original recording (BR-37) | Error | Error |

V-13 and V-14 are checked when the user starts an export. V-14 is checked again directly before the final rename. All other rules can be checked at any time. V-02 is an error because the stored stream times may be wrong for a changed file. The user solves it by confirming the changed file (UC-14).

**How V-14 compares files.** Comparing path text is not enough, because one file can have several paths. The main process resolves both paths, including symbolic links, and compares the file identity given by the operating system, such as device and file number. This also recognises hard links and different spellings of one path. The stored path of a missing recording is refused as well. If the identity of an existing file cannot be determined, the application does not replace it.

### 8.2 Message style

A message states the problem, the place and the next step:

> **Video export is not possible yet.** No camera is selected between 00:24 and 00:30. Choose a camera for this interval.

The application does not choose another camera on its own, because the video would then contain a decision nobody made.

### 8.3 Error catalogue

| ID | Error | Detected by | What the user sees | System response | Recovery |
|---|---|---|---|---|---|
| **E-01** | Damaged recording | FFprobe at import, or FFmpeg during use | File name and "cannot be read" | Reject at import. Stop a running export | Choose another copy of the file |
| **E-02** | Unsupported container or codec | Inspection against the supported list | The format found, and the supported formats | Reject the file | Convert the recording and import it again |
| **E-03** | Expected stream missing | Inspection | "This video contains no audio", for example | Import the streams that exist | Use another source for this stream |
| **E-04** | Offset is not a valid number | Input check | The accepted form | Keep the previous offset | Enter a valid number |
| **E-05** | Invalid interval or project end | V-03, V-20 | The interval and why it is invalid | Do not create it. If found in a saved project, mark it | Correct the start or end |
| **E-06** | Camera missing, conflicting or outside coverage | V-05 to V-07 | The interval and the camera | Block video export | Choose a camera, or cut the interval |
| **E-07** | Selected audio outside coverage or duplicated | V-08, V-09 | The interval and the stream | Block both exports | Shorten or remove the selection |
| **E-08** | Invalid gain or framing, or overlapping overrides | V-10, V-12, V-22 | The value and the allowed range | Block affected exports | Enter a valid value |
| **E-09** | Empty composition | V-04 | "All content has been cut" | Block both exports | Remove or shorten a cut |
| **E-10** | Missing recording | V-01 | File name and last known path | Keep all decisions | Relink the file (UC-14) |
| **E-11** | FFmpeg or FFprobe missing | Check at start and before use | Which functions are unavailable | Editing and saving still work | Repair the installation |
| **E-12** | Not enough disk space, or destination not writable | V-13, or during rendering | Required and available space, or the folder | Do not start, or stop and remove the temporary file | Free space or choose another folder |
| **E-13** | Rendering failed | FFmpeg exit code, output check or final rename | A readable reason, with technical details on request | Remove the temporary file, keep the project | Correct the cause and export again |
| **E-14** | Export cancelled | User action | "Export cancelled" | Stop FFmpeg, remove the temporary file | Start again at any time |
| **E-15** | Unknown newer project version | V-15 | Which application version is needed | Do not open or change the project | Update the application |
| **E-16** | Saving failed | Database error | "The project was not saved" and the reason | Keep the last saved version and the open edits | Solve the cause and save again |
| **E-17** | Application closed during an export | Unfinished render job at the next start | A note that the export did not finish | Remove the temporary file | Export again |
| **E-18** | Damaged project document | V-16, V-17 | "This project cannot be read", with details on request | Do not open it. Keep the stored version unchanged | Use a recovery copy (FR-11.6) or a backup, if one exists |
| **E-19** | Broken reference or wrong stream | V-18, V-19, V-21 | The decision and the missing or unsuitable stream | Keep and mark the decision. Block affected exports | Choose another stream, or remove the decision |
| **E-20** | Destination is an original recording | V-14 | "This file is an original recording and cannot be replaced" | Do not start, or stop before the final rename | Choose another name or folder |
| **E-21** | Recording has changed | V-02, or the fingerprint during relinking | File name and what changed | Keep all decisions. Use the file only after confirmation | Confirm the changed file, or select the right one (UC-14) |

### 8.4 Preview of unfinished or invalid projects

Errors block an export, but not the preview of everything that is still valid. The preview never changes a decision and never guesses a replacement.

| Situation at the playhead | Picture | Sound | Message |
|---|---|---|---|
| No camera selected | Placeholder | Continues | "No camera selected" |
| Two cameras selected | Placeholder, neither camera is shown | Continues | Both camera names |
| Camera file missing or changed (V-01, V-02), or its stream has no content here | Placeholder | Continues | The camera and the reason |
| Audio file missing or changed (V-01, V-02), or its stream has no content here | Continues | This stream is silent, and the others play | The stream and the reason |
| No audio selected | Continues | Silence | Warning V-11 |
| Invalid gain, or one stream selected twice | Continues | This stream is silent, and the others play | The stream and the value or conflict |
| Invalid framing, or overlapping overrides | Whole source picture without framing | Continues | "Framing is invalid" |
| Decision with a broken reference, wrong stream type or invalid interval | As if the decision were not available | As if the decision were not available | The decision and the reason |
| Invalid cut or project end | The edited preview stops. Single recordings can still be played | The same | The interval or value to correct |
| Everything has been cut | Playback does not start | Playback does not start | "All content has been cut" |
| Damaged or newer project document | Project is not opened | Project is not opened | E-15 or E-18 |

---

## 9. Non-Functional Requirements

| ID | Requirement | Evaluation |
|---|---|---|
| **NFR-01 Usability** | A user with basic podcast experience can go from import to export without knowing FFmpeg | Task-based user sessions |
| **NFR-02 Responsiveness** | The interface stays usable during inspection, proxy creation and rendering. *Provisional* target: a visible reaction to input within 0.1 s, and a progress display for operations longer than 1 s | Measured while an export is running |
| **NFR-03 Data integrity** | A crash or failed operation never damages a recording, the last saved project or an existing output file | Forced interruption tests and checksums |
| **NFR-04 Security** | Passwords are hashed, the interface has no direct file or process access, and no secrets are in the repository | Review and tests of the bridge (Section 14) |
| **NFR-05 Maintainability** | The timeline core does not depend on the interface, the database or FFmpeg | Automated check of module imports |
| **NFR-06 Local processing** | Preview and rendering run on the user's device | Complete workflow without a network connection |
| **NFR-07 Portability** | One operating system is the tested baseline. Others are called supported only after testing | Documented test environment |
| **NFR-08 Testability** | Timeline rules, validation and render planning run without the interface and FFmpeg | Unit tests |
| **NFR-09 Resource use** | Long recordings are not loaded completely into memory. Cached files can be deleted | Memory use compared for short and long recordings |
| **NFR-10 Privacy** | Media is never uploaded, and the repository contains only synthetic or authorised recordings | Network monitoring and repository review |
| **NFR-11 Accessibility** | Main functions work with the keyboard, labels are readable, and errors are not shown by colour alone | Checklist review |
| **NFR-12 Reproducibility** | The same project state produces an equivalent composition (Section 7.5) | Two exports compared by segments, timing and streams |
| **NFR-13 Recoverability** | After any error in Section 8.3, the user can continue without losing saved work | Test of every catalogue entry |

**Why these response times?** Nielsen describes about 0.1 s as the limit for a reaction that feels immediate, and about 1 s as the limit for an uninterrupted flow of thought [2]. These are design targets, not measured results.

Targets for memory, processor load and rendering time are not set, because there are no measurements to base them on.

---

## 10. Proposed Architecture

The application is one desktop program with a clear separation between the interface and the parts that access files. No network services are needed.

```mermaid
flowchart TB
  subgraph ui["Interface process (renderer)"]
    screens["Screens and timeline"]
    preview["Preview controller"]
  end
  bridge["Preload bridge<br/>checked IPC requests"]
  subgraph main["Main process"]
    app["Project and account service"]
    store["Persistence"]
    inspect["Inspection service"]
    render["Rendering service"]
  end
  core["Timeline core<br/>rules, validation, segments"]
  db[("SQLite")]
  tools["FFprobe and FFmpeg<br/>separate programs"]

  screens --> bridge
  preview --> bridge
  bridge --> app
  bridge --> inspect
  bridge --> render
  app --> store --> db
  inspect --> tools
  render --> tools
  ui -. uses .-> core
  main -. uses .-> core
```

| Component | Responsibility | Must not do |
|---|---|---|
| **Screens and timeline** | Show projects, tracks, decisions, messages and progress | Access files, the database or FFmpeg directly |
| **Preview controller** | Play what the timeline core calculates | Have its own rules for cuts or offsets |
| **Preload bridge** | Offer a small, fixed set of requests over IPC | Expose general file or process access |
| **Project and account service** | Accounts, ownership checks, open project | Interpret editing decisions |
| **Persistence** | Transactions, format version, loading and saving | Keep a second copy of decisions |
| **Inspection service** | Run FFprobe and return structured metadata | Decide how a source is used |
| **Rendering service** | Snapshot, FFmpeg process, progress, checking, final file | Change the edit document |
| **Timeline core** | Domain model: time mapping, cuts, selections, validation, segments, render plan | Depend on Electron, SQLite or FFmpeg |

The timeline core is a TypeScript library, not a process. The interface and the main process use the same code. Validation is part of it, so both sides always reach the same result.

**Long operations.** FFmpeg and FFprobe already run as separate programs. If the application itself needs heavy calculations, for example for waveforms or optional signal analysis, a background worker keeps them away from the interface and main process. Electron provides utility processes for such tasks [3].

---

## 11. Technology Comparison

The comparison is based on documentation, not on measurements in this project. The prototypes in [Section 15.3](#153-prototypes-for-the-highest-risks) test the uncertain points.

### 11.1 Desktop framework

| Criterion | Electron | Tauri |
|---|---|---|
| **Compatibility** | Includes Chromium, so the web engine is the same on every system | Uses the system's engine: WebView2 on Windows, WebKit on macOS and Linux [4] |
| **Implementation** | TypeScript for the whole application | TypeScript interface with a Rust backend |
| **Running FFmpeg** | Child process from Node.js | Bundled external program |
| **Security** | Safe only if isolation and IPC are configured carefully [5] | Also needs a carefully limited interface to the backend |
| **Memory and size** | Larger, because each application includes a browser engine | Smaller application |
| **Reproducibility of preview** | One known engine version | Depends on the system's engine and version |

**Proposed: Electron.** The preview depends strongly on how the web engine plays media. One known engine removes a cause of differences between computers. The larger size is an accepted disadvantage.

### 11.2 Media processing

| Criterion | Media elements | Web Audio | WebCodecs | FFmpeg in WebAssembly | Native FFmpeg |
|---|---|---|---|---|---|
| **Compatibility** | Formats of the web engine | Processes decoded sound | Codecs of the web engine. Needs a library to read files [6] | Formats included in the build | Many formats, depending on the build |
| **Responsiveness** | Good for normal playback | Good | Good, if decoding is fast enough | Not suited to interactive use | Not suited to every playhead movement |
| **Timing control** | Limited, each element plays on its own | Precise scheduling on one audio clock | Single frames | Exact timestamps | Exact timestamps |
| **Processing** | Handled by the browser | Low for simple mixing | Must be managed by the application | Encoding is several times slower than native, according to the project [7] | Full use of the computer |
| **Memory** | Managed by the browser | High if long files are decoded completely | Must be managed by the application | Input files can stay outside WebAssembly memory. FFmpeg's own memory can grow to at most 4 GB in the current 32-bit version [7] | Works on files in parts |
| **Security** | Runs in the browser sandbox | Runs in the browser sandbox | Runs in the browser sandbox | Runs in the browser sandbox | Separate program, needs safe arguments |
| **Implementation** | Simple | Moderate | Complex | Moderate | Moderate, because of complex filter graphs |
| **Deployment** | Included | Included | Included | Extra download | Must be packaged for each system |
| **Reproducibility** | Low for exact timing | Moderate | Moderate | High with a fixed version | High with a fixed version |
| **Planned role** | **Preview picture** | **Preview sound** | Alternative for preview | Not planned | **Export** |

**The trade-off.** Browser APIs react quickly but give less control over timing and formats. Native FFmpeg gives control and wide format support, but it is not interactive.

**Why not FFmpeg in WebAssembly for the export?** It would avoid packaging a separate program, and large input files do not rule it out. Native FFmpeg is still proposed, because podcast episodes are long, encoding is faster, memory is not limited by a 32-bit address space, and the build and its formats can be chosen. Limits of the WebAssembly version can change between versions, so this decision does not depend on one fixed number.

**Proposed: both.** Media elements and Web Audio create the preview, and native FFmpeg creates the export. The disadvantage is that two engines could produce different results. The shared timeline core removes one cause, because both receive the same segments. It cannot remove differences in decoding, scaling or playback timing, so these must be measured.

### 11.3 Persistence

| Criterion | One JSON file per project | Fully relational SQLite | **SQLite with a JSON edit document** |
|---|---|---|---|
| **Accounts and ownership** | Need separate storage | Supported | Supported |
| **Safe saving** | Must be built by hand | Atomic writes [8] | Atomic writes [8] |
| **Implementation** | Simple | Many small tables for data that is always used together | Moderate. The application must check the JSON structure |
| **Changing the format** | Version number in the file | Changes to many tables | Version number in the document |
| **Moving a project** | Easy | Needs an export function | Needs an export function |

**Proposed: SQLite with a JSON edit document.** Accounts and projects are naturally relational. Editing decisions are always loaded and saved as one unit. A portable project file could be added later as a copy for transfer, never as a second authoritative version.

### 11.4 Synchronisation

| Method | Strength | Limitation | Planned role |
|---|---|---|---|
| Recording dates in files | No work for the user | Device clocks may be wrong, and data may be missing | Not relied on |
| Manual alignment | Understandable and always available | Takes time and care | **Required baseline** |
| Cross-correlation | Can suggest an offset | Can fail with noise or repeated sounds | Optional extension |

---

## 12. Media Pipelines

### 12.1 Inspection

1. The application checks that the file exists and can be read.
2. FFprobe reads the container and all streams, and returns the result as structured data.
3. The application selects the video and audio streams and records their **stream index**, codec, duration, frame rate, resolution, sample rate, channels and start time.
4. The result is compared with the supported list in [Section 13](#13-media-formats-and-export-assumptions).
5. An accepted file is stored with its path, fingerprint and metadata.

The fingerprint combines the file size with a hash of parts of the content. It recognises a moved file quickly, but a hash of selected parts cannot detect every possible change.

Streams in one file may start at slightly different times. The application keeps this difference:

- The earliest start of any stream in the file is the **source origin**. It is source time 0.
- **source time = decoded timestamp in seconds − source origin.** This converts the timestamps of every stream to the same clock.
- The start of each stream is its first timestamp minus the source origin. It is stored with the duration of the stream and used for coverage (BR-05).

The offset still belongs to the file (BR-06), so BR-03 is the same for all its streams. Rendering and preview use the same conversion. Whether the start and duration reported by FFprobe are exact enough for every format must be tested.

### 12.2 Manual synchronisation

1. The user chooses a reference source.
2. The user finds the same event in another source.
3. The new offset is **project time of the event − source time of the event**.
4. The user checks the result by playing both sources.

For example, a clap at project time 10.0 s appears at 6.8 s in Camera B. The offset is 10.0 − 6.8 = +3.2 s, which is BR-03 solved for the offset.

One offset corrects a different start. It cannot correct **clock drift**, where two devices run at slightly different speeds and slowly separate during a long recording.

### 12.3 Preview

```mermaid
sequenceDiagram
  actor U as User
  participant P as Preview controller
  participant C as Timeline core
  participant M as Media players
  U->>P: Move playhead to 20.0 s
  P->>C: What is active at 20.0 s?
  C-->>P: Camera B at 16.8 s, Mic A at 19.2 s, Mic B at 21.4 s
  P->>M: Go to these positions
  M-->>P: Ready
  P->>M: Start together with framing and gain
  loop during playback
    P->>M: Compare picture with audio clock
    P->>C: Request the next segment
  end
```

| Aspect | Proposed solution |
|---|---|
| **Leading clock** | The audio clock leads, and the picture follows, because gaps in sound are easy to notice |
| **Active segment** | The timeline core finds the segment that contains the playhead |
| **Cuts and camera changes** | The next segment is prepared before the current one ends |
| **Correction** | A small difference is corrected by changing the picture's playback speed slightly. A large difference is corrected by moving to the right position |
| **Framing and gain** | The picture is cropped and scaled in the interface. Gain is applied before mixing, and the clipping rule BR-35 after it |
| **Proxy media** | Used only if the originals do not play smoothly. Proxies keep the same timing |
| **Invalid decisions** | Handled as defined in [Section 8.4](#84-preview-of-unfinished-or-invalid-projects) |

The limit between a small and a large difference is not known yet. The correction method is untested.

**Preview is not promised to be exact to the frame.** Using the same decisions does not guarantee the same playback timing. ITU-R BT.1359 reports that viewers begin to notice sound that is about 45 ms early or 125 ms late [9]. Staying inside this range is the *provisional* target.

**Measurement.** The browser can report which video frame was presented and its media time, but it does not guarantee exact timing [10]. The main measurement will therefore record the played preview of a flash and clap, and measure the gap in the recording.

### 12.4 Render plan

The timeline core creates the plan from the snapshot, after all three validation stages have found no errors:

1. Merge the cuts and calculate the kept intervals.
2. Divide them at every point where a camera, audio selection, gain or framing changes.
3. Calculate the output interval of each segment (BR-14).
4. Calculate the source interval of each active stream (BR-03).
5. Add gain, framing and output settings.

The table in [Section 4.6](#46-complete-worked-example) is the render plan of the worked example. The plan does not contain FFmpeg syntax, so it can be tested on its own. The rendering service translates it.

### 12.5 Rendering with FFmpeg

| Step | FFmpeg operations | Purpose |
|---|---|---|
| Take the source interval | `trim`, `atrim` | Select the kept part of a stream |
| Reset time | `setpts`, `asetpts` | Let each segment start at 0, because trimming keeps the original timestamps |
| Apply framing | `crop`, `scale` | Cut out the visible area and fill the output |
| Make streams equal | Frame-rate conversion, audio resampling, pixel and channel format | Segments can be joined only if their properties match |
| Apply gain and mix | `volume`, `amix` with `normalize=0` | Follow the mixing rule BR-20 |
| Limit at full scale | Conversion of the mix to an integer sample format before encoding | Follow the clipping rule BR-35. To be confirmed by TC-47 |
| Fill silence | Generated silent audio | Keep picture and sound equally long when no stream is active |
| Join | `concat` | Create the complete episode |

Black borders (`pad`) are not needed in the baseline, because BR-22 always fills the picture. They would be needed for multiple video layouts.

This is a proposed set of operations, not one fixed command. The graph depends on the project and its sources. For projects with many segments, a single graph could become too large. The alternative is to render segments separately and join them. Prototype 2 compares both.

**Clipping.** FFmpeg's documentation warns of heavy clipping when `normalize` is switched off [1]. The peak of the mix is therefore measured before it is limited, so that the application can report clipping after the export. In the preview, the same limit is applied before the sound reaches the output device. That both give the same result is a requirement, not a tested fact.

**Known limitation:** a cut in the middle of a sound can cause an audible click. Fades would hide it, but they are an optional extension.

### 12.6 Export lifecycle

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Validating: start export
  Validating --> ValidationFailed: errors found
  Validating --> Rendering: valid
  Rendering --> Verifying: FFmpeg finished
  Rendering --> RenderingFailed: error
  Rendering --> Cancelled: user cancels
  Verifying --> Completed: output checks passed
  Verifying --> RenderingFailed: output check or rename failed
  Completed --> [*]
  ValidationFailed --> [*]
  RenderingFailed --> [*]
  Cancelled --> [*]
```

```mermaid
sequenceDiagram
  actor U as User
  participant R as Rendering service
  participant C as Timeline core
  participant F as FFmpeg and FFprobe
  U->>R: Export video to episode.mp4
  R->>C: Validate snapshot and create plan
  C-->>R: Render plan
  R->>F: Render to temporary file
  F-->>R: Progress, then exit code
  R->>F: Inspect temporary file
  F-->>R: Streams and duration
  R->>R: Rename to episode.mp4
  R-->>U: Export completed
```

| Step | Rule |
|---|---|
| **Temporary file** | It has a unique name, such as `episode.partial-7f3a.mp4`, in the destination folder. Renaming then does not have to copy the file to another disk |
| **Verification** | The file can be read, has the expected streams, and has the expected length within a documented tolerance |
| **Destination** | It is checked at the start and again directly before the final rename. An original recording is always refused (BR-37, V-14) |
| **Final name** | The file is renamed only after verification. If another file has appeared at the destination, the application asks again |
| **Existing file** | An older episode is replaced only in this last step. If the export fails, it is still there |
| **Cleanup** | The temporary file is removed after failure or cancellation. After a crash, it is found through the stored render job |

**What the output check can establish**

| Check | Shows | Does not show |
|---|---|---|
| FFmpeg ends with exit code 0 | FFmpeg reported no fatal error | That the output is the intended edit |
| The file exists and is not empty | Something was written | That it can be played |
| FFprobe can read it | The container and stream information are readable | That every frame can be decoded |
| Streams and their properties | Expected codecs, resolution, frame rate, sample rate and channels | That the right sources were used |
| Duration | The length is within the tolerance | That every cut is in the right place |

"Completed" means that these checks passed. They do **not** prove that every frame can be decoded or that every editing decision is correct. Full decoding and correct content are checked with reference recordings in [Section 15](#15-testing-and-traceability).

---

## 13. Media Formats and Export Assumptions

A file extension does not prove that a file can be used, because the codec inside also matters. Two questions are separate:

- **Can it be imported?** FFprobe must read it, and FFmpeg must decode it.
- **Can it be previewed directly?** The web engine must also play it. If not, proxy media is needed.

### 13.1 Candidate input formats

| Type | Containers | Codecs to be tested first |
|---|---|---|
| Video | MP4, MOV | H.264 video with AAC or PCM audio |
| Audio | WAV, MP3, M4A | PCM, MP3, AAC |

A combination becomes *supported* only after it passes import, preview and export tests. TC-56 records the result of each combination in a compatibility table.

### 13.2 Proposed output profiles

| Setting | Video | Voice-only |
|---|---|---|
| Container | MP4 | WAV |
| Picture | H.264, 1920 × 1080 | None |
| Frame rate | One constant rate for the whole output | Not applicable |
| Sound | AAC, 48 kHz, stereo | PCM, signed 24-bit integer, 48 kHz, stereo |

### 13.3 Assumptions

- Sources with different resolutions, frame rates or sample rates are converted to the output profile.
- Recordings with a variable frame rate are converted by time, not by frame number.
- Mono microphones are copied to both stereo channels at unchanged level. This must be set explicitly for export, because FFmpeg and Web Audio do not use the same default level when they convert mono to stereo. TC-48 checks the result.
- The licence of FFmpeg depends on the build. A build with the H.264 encoder libx264 falls under the GPL [11]. This must be documented when the application is packaged.
- 24-bit PCM is a design assumption until it is tested. It leaves more room for quiet voices than 16-bit, and it needs about 1 GB per hour (48,000 × 2 channels × 3 bytes per second). An ordinary WAV file is limited to 4 GB, which is about 4 hours.

### 13.4 Performance limits

The main cost factors are resolution, codec, the number of sources played together, and recording length. No limits are stated yet, because none have been measured. They will be published with the hardware used.

---

## 14. Security and Privacy

| Topic | Measure |
|---|---|
| **Isolation** | Context isolation and sandboxing stay enabled, and Node.js integration stays off in the interface. This follows Electron's recommendations [5] |
| **IPC and preload bridge** | Only named requests are available. The main process checks the sender and all arguments of each request |
| **File paths** | The interface refers to a source by ID, not by path. New files are chosen in the system's file dialog |
| **Original recordings** | The main process refuses them as an export destination. It compares file identity, not only path text (V-14) |
| **Starting FFmpeg** | Arguments are passed as a list, never as command text. A file name therefore cannot be executed as a command |
| **Passwords** | Argon2id is preferred, and scrypt is the alternative if Argon2id cannot be packaged reliably. This follows OWASP [12] |
| **Project ownership** | The main process checks the owner on every request |
| **Media privacy** | Recordings are never uploaded. Proxies and waveforms are stored locally and can be deleted |
| **Temporary files** | They are created only in the cache or destination folder, and removed when no longer needed |
| **Secrets** | The baseline needs no access tokens. None may be committed to the repository |
| **Dependencies** | Versions are fixed in a lock file, and Electron and FFmpeg are updated deliberately and tested again |

**Remaining risk:** the local database and recordings are protected only by the computer's own user account. Encryption of project data is not part of the baseline.

---

## 15. Testing and Traceability

No test in this section has been carried out yet.

### 15.1 Test levels

| Level | Covers | Method |
|---|---|---|
| **Unit** | Timeline core: offsets, intervals, cuts, validation, segments | Calculated values, without interface or FFmpeg |
| **Integration** | Core with SQLite, FFprobe and FFmpeg | Short synthetic recordings |
| **End-to-end** | Complete application, from login to both exports | Automated or guided run |
| **Controlled media** | Timing, sources, gain and framing in the finished file | Reference recordings with known content |
| **Performance** | Playback, memory and rendering time | Several lengths and track counts on documented hardware |
| **Usability** | Can people finish an episode without help? | Observed tasks and short interviews |

### 15.2 Reference recordings

The project will generate its own recordings, so the correct result is known **before** the application runs.

| Content | Purpose |
|---|---|
| Flash and clap at known times | Measure picture and sound alignment |
| Large label and running time in each camera picture | Recognise the camera and its source time |
| Different tone for each microphone | Recognise active streams and measure gain |
| Grid pattern in the picture | Check pan and zoom |
| Known offsets, cuts and durations | Compare with the worked example |

**Measurements and provisional targets**

| Question | Measurement | Target |
|---|---|---|
| Is the export synchronised? | Gap between flash and clap | At most one output frame |
| Is the length correct? | Output length compared with kept duration | At most one output frame plus encoder padding |
| Is the preview close enough? | Gap between flash and clap in the preview | Inside the range in Section 12.3 |
| Do preview and export agree? | Active source and source time at chosen moments | Same source, and time inside the preview target |

One frame is proposed because the picture cannot change at a finer step. Results will be reported even if they miss a target.

### 15.3 Prototypes for the highest risks

| Prototype | Question | If the result is not good enough |
|---|---|---|
| **1. Synchronised preview** | Do two cameras and two microphones stay together during playback and across a cut? | Proxy media first, then WebCodecs |
| **2. FFmpeg cut and mix** | Does the worked example render with every clap at the calculated time? | Render segments separately, then join them |
| **3. Long recordings** | How far do two devices drift apart over a full episode? | Document a limit. Drift correction stays future work |

### 15.4 Test cases

"Example" means the worked example in Section 4.6. The verification methods are unit test (U), integration test (I), end-to-end test (E) and media measurement (M).

| ID | Requirement | Precondition | Action | Expected result | Method |
|---|---|---|---|---|---|
| **TC-01** | FR-01 | No account | Register, log out, log in | User is logged in. No readable password is stored | I, E |
| **TC-02** | FR-01.4 | Two users with projects | User 2 requests a project of user 1 | Request is refused | I |
| **TC-03** | FR-02 | Logged in | Create, rename, delete a project | List is correct. Recordings still exist | E |
| **TC-04** | FR-03 | Video with sound | Import | Video and audio streams are listed | I |
| **TC-05** | FR-03.4 | Damaged file and valid file | Import both | Only the damaged file is rejected, with a reason | I |
| **TC-06** | FR-04 | Two sources | Assign, reassign, delete participant | Decisions unchanged, source unassigned | I |
| **TC-07** | FR-05, BR-03 | Offsets +3.2 s and −1.4 s | Calculate at 10.0 s | 6.8 s and 11.4 s | U |
| **TC-08** | BR-05 | Offset +3.2 s | Request 2.0 s, and exactly 3.2 s | No content, then source time 0 | U |
| **TC-09** | BR-08 | Example | Move the zero point 2 s earlier (`Δ` = −2 s) | Source time of every decision is unchanged | U |
| **TC-10** | BR-09 | A `[0, 10)`, B `[10, 20)` | Request 10 s | Only B is active | U |
| **TC-11** | BR-10 | Any project | Enter `[5, 5)` and `[8, 5)` | Both are refused | U |
| **TC-12** | FR-06, BR-14 | 30 s project | Cut `[12, 18)` | 24 s. Project time 20 s becomes 14 s | U |
| **TC-13** | BR-12, BR-13 | TC-12 | Add `[15, 20)`, then remove it | 22 s, then 24 s | U |
| **TC-14** | BR-15 | TC-12 | Convert output 12 s and 14 s back | 18 s and 20 s | U |
| **TC-15** | V-04 | Any project | Cut everything | Both exports blocked | U |
| **TC-16** | FR-08.1, FR-08.2 | Example | Export video | Correct camera label before and after each change | M |
| **TC-17** | V-05, BR-24 | Example without camera from 24 s | Validate | Video blocked for `[24, 30)`. Voice-only allowed | U |
| **TC-18** | V-06, V-07 | Overlapping cameras, then camera before its start | Validate | The exact interval is reported | U |
| **TC-19** | V-08 | Example | Select Microphone A from 0 s | Error for `[0, 0.8)` | U |
| **TC-20** | FR-07.1 to FR-07.4 | Example | Export and measure tones | Both tones present, the second changed by −3 dB | M |
| **TC-21** | FR-07.5 | One stream selected | Select it again | It is heard only once | U, I |
| **TC-22** | FR-07.6 | Two equal mono streams | Compare preview and export level | Same level, no automatic reduction | M |
| **TC-23** | FR-08.4, FR-08.5 | Grid picture | Set default and override | Correct area in preview and export | M |
| **TC-24** | FR-09 | Example | Play across the cut and jump to 20 s | Cut is skipped. Correct sources are active | E, M |
| **TC-25** | FR-09.4 | TC-17 | Preview at 25 s | Message instead of a picture | E |
| **TC-26** | FR-10.1 | Example | Export video, and decode the complete file | 24 s file with aligned flash and clap. Decoding reports no error | M |
| **TC-27** | FR-10.2 | TC-17 | Export voice-only | 24 s file with the same mix | M |
| **TC-28** | FR-10.4 | Export running | Change a cut | Running export is unaffected | I |
| **TC-29** | FR-10.5 | Export running | Stop FFmpeg | Error, no final file, project unchanged | I |
| **TC-30** | FR-10.6 | File exists | Export, decline to replace, then let an export fail | Old file is unchanged both times | I |
| **TC-31** | FR-10.7 | Export running | Cancel | FFmpeg stops, temporary file is removed | I |
| **TC-32** | FR-10.5 | Rendering finished | Block the final rename | Failure is reported, not success | I |
| **TC-33** | FR-11.3 | Example | Save, close, reopen | Edit document is identical | I |
| **TC-34** | FR-11.4 | Saved project | Stop the application while saving | Last or new version is complete | I |
| **TC-35** | FR-11.5 | Newer format version | Open | Refused and unchanged | I |
| **TC-36** | FR-12.3 | Project with errors | Save and reopen | Draft and errors are restored | I |
| **TC-37** | FR-12.6 | Moved recording | Relink | All decisions are kept | I |
| **TC-38** | BR-01 | Checksums taken | Complete workflow | All recordings are unchanged | E |
| **TC-39** | FR-12.1, FR-12.2, FR-12.4 | Example, with one fault at a time for each rule of stages 2 and 3 | Validate for both output types | Each fault gives the error, warning or no message listed in Section 8.1, with its source or interval | U, I |
| **TC-40** | BR-05, V-07, V-08 | Offset +2 s. Video `[0, 20)` and audio `[0.5, 19)` in source time | Request 2.25, 2.5, 21.0 and 21.5 s. Validate an audio selection `[2, 22)` | Video has content at all four times. Audio has content only at 2.5 s, from source time 0.5 s. Errors for `[2, 2.5)` and `[21, 22)` | U |
| **TC-41** | FR-05.6, BR-33 | Example | Move the zero point 2 s later. Then start the camera and Microphone A selections at 2 s, and repeat | First move is refused, lists both selections and changes nothing. Second move succeeds, with the same source times | U |
| **TC-42** | FR-05.6, BR-34 | Example | Move the zero point 2 s earlier, then validate | Cut is `[14, 20)` and the output lasts 26 s. Error V-05 for `[0, 2)`, warning V-11 for `[0, 2.8)`. No decision is added | U |
| **TC-43** | FR-10.8, BR-37, V-14 | Original recording, with a symbolic link and a hard link to it | Export to the original, to each link and to another spelling of its path. Confirm every question | Every export is refused. Checksum of the original is unchanged | I |
| **TC-44** | FR-09.6 | One project for each row of Section 8.4 | Open and play | Picture, sound and message match the row. Edit document is unchanged | I, E |
| **TC-45** | FR-07.4, BR-19 | Tone with amplitude 0.5 | Export voice-only with −6, 0 and +6 dB | Amplitudes 0.251, 0.500 and 0.998. *Provisional* tolerance ±0.1 dB | M |
| **TC-46** | FR-07.3, BR-20 | Two identical tones with amplitude 0.4, in phase | Mix at 0 dB and −3 dB | Amplitude 0.683, without automatic reduction. Same tolerance | U, M |
| **TC-47** | FR-07.7, FR-07.8, BR-35 | Two identical tones with amplitude 0.8, in phase | Mix at 0 dB and −3 dB in preview and export | Calculated peak is 1.366. Output is limited at full scale, and clipping is shown in both | U, M |
| **TC-48** | Section 13.3 | Mono tone with amplitude 0.5 | Preview and export in stereo | Both channels have amplitude 0.5. Same tolerance | M |
| **TC-49** | FR-03.2, FR-07.2, BR-17 | Camera A visible, and a distinct tone embedded in Camera B | Select the sound of Camera B for `[18, 24)`. Export video and voice-only | Tone of Camera B at output time `[12, 18)` in both files. Video shows only Camera A | M |
| **TC-50** | FR-03.4, E-02 | Undamaged MP4 file with a codec outside the supported list, and a supported file | Import both | Only the first is rejected. The message names its codec and the supported formats | I |
| **TC-51** | FR-05.2 to FR-05.5 | Two recordings of one flash and clap, known offset +3.2 s. Automatic help is not used | Align the clap by hand, save, reopen and export | Stored offset is within one output frame of +3.2 s. A later clap is also aligned in the export | E, M |
| **TC-52** | FR-08.5, FR-08.6, BR-36 | Override `[10, 20)` with zoom 1.2 | Add `[15, 25)` with zoom 1.5 to the same source. Then remove it | Zoom 1.2, 1.5 and 1.5 at 12, 17 and 23 s. After removal: 1.2, default and default | U |
| **TC-53** | FR-12.1, V-03, V-10, V-12, V-15 to V-22 | Stored documents, each with one structural fault, also inside a cut | Open and validate | Effect and message match stage 1 in Section 8.1. No segments are calculated after a document or timeline fault. Stored version is unchanged | U, I |
| **TC-54** | FR-12.7 | Replacement with different content: shorter, and without one used stream | Relink, cancel, then relink and confirm | File is inspected and differences are shown. Cancelling changes nothing. After confirmation, metadata is updated, affected selections are marked, and none moves to another stream | I |
| **TC-55** | FR-01.4 | Two users with projects | As user 2, send requests to rename, change, save, delete, render and relink a project of user 1, and to read its media and proxies | Every request is refused in the main process. Nothing is changed | I |
| **TC-56** | FR-03, Section 13.1 | One file for each candidate combination of container and codecs | Import, preview and export each | The three results are recorded for each combination. Only combinations that pass all three are called supported | I, M |
| **TC-57** | BR-38 | Example, then the example with an additional cut `[24, 30)` | Play to the end, and convert the end boundary | `L` is 24 s, then 18 s. It belongs to project time 30 s, then 24 s. Nothing is played at `L` | U |
| **TC-58** | FR-10.5, BR-27 | Rendering finished | Replace the temporary file with a shortened file, then with one without sound | Both fail the output check. No final file is created | I |

### 15.5 Traceability

| Official requirement | Functional requirement | Use case | Test case |
|---|---|---|---|
| User accounts | FR-01 | UC-01 | TC-01, TC-02, TC-55 |
| Project management | FR-02 | UC-02 | TC-03 |
| Importing audio and video sources | FR-03 | UC-03, UC-05 | TC-04, TC-05, TC-38, TC-50, TC-56 |
| Audio embedded in video | FR-03.2, FR-07.2 | UC-03, UC-05, UC-09 | TC-04, TC-40, TC-49 |
| Assigning sources to participants | FR-04 | UC-04 | TC-06 |
| Shared timeline and zero point | FR-05, FR-06.1, FR-06.2 | UC-06 | TC-07 to TC-09, TC-40 to TC-42, TC-51 |
| Removing unwanted intervals | FR-06.5, FR-06.6 | UC-07 | TC-10 to TC-15, TC-57 |
| Selecting audible tracks | FR-07.1 | UC-09 | TC-19, TC-20, TC-40, TC-49 |
| Selecting the visible track | FR-08.1 to FR-08.3 | UC-08 | TC-16 to TC-18 |
| Simultaneous mixing | FR-07.3, FR-07.8 | UC-09 | TC-20 to TC-22, TC-46 to TC-48 |
| Adjustable gain | FR-07.4 | UC-09 | TC-20, TC-45 |
| Default pan–zoom | FR-08.4 | UC-10 | TC-23 |
| Timeline pan–zoom overrides | FR-08.5, FR-08.6 | UC-10 | TC-23, TC-52 |
| Interactive preview | FR-09 | UC-11 | TC-24, TC-25, TC-44 |
| Local rendering | FR-10.1, FR-10.8 | UC-15 | TC-26, TC-28, TC-43, TC-56, TC-58 |
| Voice-only output | FR-10.2 | UC-16 | TC-27 |
| Persistent project metadata | FR-11.1 | UC-13 | TC-33, TC-34 |
| Persistent synchronisation data | FR-11.2, FR-11.3 | UC-13 | TC-33 |
| Persistent editing decisions | FR-11.2, FR-11.3 | UC-13 | TC-33, TC-35, TC-36 |
| Validation | FR-12.1 to FR-12.4 | UC-12 | TC-15, TC-17 to TC-19, TC-39, TC-53 |
| Error handling | FR-10.5, FR-12 | UC-12, UC-14, UC-17 | TC-05, TC-29 to TC-32, TC-37, TC-43, TC-50, TC-54, TC-58 |

| Official research requirement | Where it is addressed |
|---|---|
| Compare client-side media processing, and browser with native tools | Section 11.2 |
| Justify preview and rendering pipelines | Sections 11.2, 12.3 and 12.5 |
| Define supported formats, rendering and export assumptions | Section 13, TC-56 |
| Discuss performance limitations | Sections 13.4 and 15.1 |
| Define a reproducible timeline and edit-decision model | Sections 4 and 7 |
| Explain offsets, cuts, selection, gain and framing | Section 4 |
| Explain handling of unsupported media, invalid projects and failed rendering | Section 8 |

---

## 16. Optional Extensions

None of these is needed to complete the project. They start only after all P0 requirements are accepted.

| Extension | Priority | Named in the assignment? |
|---|---|---|
| Automatic signal-based synchronisation | P2 | Yes, as optional |
| Speaker activity analysis and suggested camera changes | P2 | No |
| Silence detection and suggested cuts | P2 | No |
| Multiple simultaneous video layouts | P3 | Yes, as optional |
| Mute, fades and audio processing beyond gain | P3 | Yes, as optional |
| Non-identifying face tracking for framing | P3 | Yes, as optional |
| Subtitle generation | P3 | Yes, as optional |
| Social-media export presets | P3 | Yes, as optional |
| Correction of clock drift | P3 | No |

For all of them, the application suggests and the user decides (BR-28).

### 16.1 Automatic synchronisation

Two recordings of the same room contain similar sound. Cross-correlation shifts one signal against the other and scores how well they match at each position. This is an established method for estimating a time delay [13].

1. Extract the sound of both sources for analysis only. The export still uses the originals.
2. Convert both to mono with the same sample rate.
3. Reduce differences in volume and background noise where tests show a benefit.
4. Compare a limited time window instead of the complete recordings.
5. Calculate the normalised score for each possible shift, and find the best one.
6. Convert the shift into an offset that follows BR-03.
7. Calculate a confidence value, for example from the distance between the best and second-best match.
8. Show the suggestion. The user accepts, corrects or rejects it.

| Problem | Consequence |
|---|---|
| Repeated sounds or music | Several good matches, so the best one may be wrong |
| Noise or very different microphones | A weak score |
| Too little shared sound | No reliable result |
| Clock drift | The offset fits one part of the recording but not another |

With low confidence, the application recommends manual alignment. The threshold must be found in tests.

### 16.2 Suggestions for editing

- **Activity:** the audio level (RMS energy) shows when a microphone picks up sound. A high level can also be laughter, noise or the other speaker, so it does not prove speech. Voice activity detection estimates whether the sound is speech. Both are candidate inputs for suggestions. Short changes are smoothed, and different thresholds for starting and stopping (hysteresis) prevent rapid switching.
- **Camera suggestion:** if only the guest's microphone appears active, the guest's camera is suggested. If both or neither are active, the current camera stays. A minimum shot length avoids restless changes.
- **Silence suggestion:** long pauses are marked as possible cuts. A pause can be meaningful, so nothing is removed automatically.

This analysis detects activity on a microphone that the user has already assigned to a participant. It does **not** recognise a person by voice. Microphones that also pick up the other speaker can lead to wrong suggestions.

---

## 17. Development Stages

| Stage | Work | Depends on | Finished when |
|---|---|---|---|
| **1. Prove** | Timeline core with unit tests, and the three prototypes | This specification | TC-07 to TC-15, TC-17 to TC-19, TC-40 to TC-42, TC-52 and TC-57 pass, and the preview method is decided |
| **2. Foundation** | Application shell, bridge, accounts, projects, storage, import, participants, offsets | Stage 1 | An aligned project survives closing and reopening |
| **3. Edit and preview** | Cuts, selections, gain, framing, validation display, preview | Stage 2 | The worked example can be edited and played |
| **4. Export and evaluate** | Both exports, failure handling, complete tests, user sessions, documentation | Stage 3 | All P0 acceptance criteria are checked and the results are documented |
| **Later** | P1 enhancements that remain, then P2, then P3 | Stage 4 | Evaluated separately |

The order follows the risk. A mistake in the timeline core or preview would affect everything built on top, so both are tested before the application is built around them. Requirements marked "P1, early" belong to the stage of the function they support.

---

## 18. Decisions and Open Questions

### 18.1 Proposed decisions

| ID | Decision | Reason | Would change if |
|---|---|---|---|
| **D-01** | Electron with TypeScript | One known web engine, and one language | Prototype 1 fails for reasons caused by Chromium |
| **D-02** | Browser playback for preview, native FFmpeg for export | Each fits its task | The two results differ too much |
| **D-03** | Timeline core shared by all parts | One meaning for each decision | Not expected to change |
| **D-04** | SQLite with one JSON edit document | Safe saving, and one source of truth | The supervisor expects a server or a project file |
| **D-05** | One offset per file, and a separate start for each stream | Streams in a file share a clock, but may start at different times | Prototype 3 shows strong drift |
| **D-06** | Time in whole microseconds | Exact and simple | Frame tests show visible errors |
| **D-07** | Local accounts | Media and work stay on one computer | The assignment expects accounts on several computers |
| **D-08** | Adding streams without automatic volume reduction | Preview and export stay equal, and the user controls the level | Clipping occurs too often in practice |

### 18.2 Open questions

| Question | Decided by |
|---|---|
| Are local accounts sufficient? | Supervisor |
| Is the storage decision D-04 acceptable? | Supervisor |
| Which operating system is the tested baseline? | Supervisor and available hardware |
| Are the provisional targets in Section 15.2 suitable? | Supervisor and prototypes 1 and 2 |
| Which codecs are supported? | Format tests |
| Are the stream start times reported by FFprobe exact enough? | Format tests and prototype 2 |
| Does renaming safely replace an existing file on the baseline system? | Test in stage 4 |
| Are the rounding rules BR-29 to BR-32 accurate enough? | Unit tests and prototype 2 |
| How much drift is acceptable, and how long may a recording be? | Prototype 3 |
| How many tracks, and which resolution, are practical? | Performance tests |
| Which format and size should proxy media have? | Prototype 1 |
| Which confidence threshold is useful for automatic synchronisation? | Extension research |
| How is a forgotten password handled without a server? | Design in stage 2 |

### 18.3 Differences from earlier documents

| Document | Difference | Resolution |
|---|---|---|
| Earlier version of Presentation 1 | Left out user accounts, used a JSON project file, and started Microphone B at +1.5 s | Corrected in the current version. Accounts are official and therefore P0, D-04 replaces the project file, and the shared example uses −1.4 s |
| Earlier version of Presentation 2 | Used Microphone A from 0 s, although it starts at 0.8 s | Corrected in the current version. It now uses the example in Section 4.6 |

### 18.4 Main risks

The main risks are an unsynchronised preview, differences between preview and export, clock drift, large files, and a scope that is too large. The [project outline](01-project-outline.md#13-feasibility-and-risks) lists each risk with its mitigation and fallback.

---

## 19. References

1. FFmpeg, *Filters Documentation*: <https://ffmpeg.org/ffmpeg-filters.html>. Default value of `normalize` in `amix`: <https://www.ffmpeg.org/doxygen/trunk/af__amix_8c_source.html>
2. J. Nielsen, *Response Times: The 3 Important Limits*: <https://www.nngroup.com/articles/response-times-3-important-limits/>
3. Electron, *Process Model*: <https://www.electronjs.org/docs/latest/tutorial/process-model>
4. Tauri, *Webview Versions*: <https://v2.tauri.app/reference/webview-versions/>
5. Electron, *Security*: <https://www.electronjs.org/docs/latest/tutorial/security>
6. MDN, *WebCodecs API*: <https://developer.mozilla.org/en-US/docs/Web/API/WebCodecs_API>
7. ffmpeg.wasm, *FAQ*: <https://github.com/ffmpegwasm/ffmpeg.wasm/blob/main/apps/website/docs/faq.md>. This page changes with new versions. The statements here describe the version of 2 January 2027.
8. SQLite, *SQLite As An Application File Format*: <https://www.sqlite.org/appfileformat.html>
9. ITU-R, *Recommendation BT.1359-1: Relative timing of sound and vision for broadcasting*, 1998: <https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.1359-1-199811-I!!PDF-E.pdf>
10. MDN, *HTMLVideoElement: requestVideoFrameCallback()*: <https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement/requestVideoFrameCallback>
11. FFmpeg, *License and Legal Considerations*: <https://www.ffmpeg.org/legal.html>
12. OWASP, *Password Storage Cheat Sheet*: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
13. C. H. Knapp and G. C. Carter, "The generalized correlation method for estimation of time delay", *IEEE Transactions on Acoustics, Speech, and Signal Processing*, vol. 24, no. 4, pp. 320–327, 1976, doi:10.1109/TASSP.1976.1162830.

Online sources were accessed on 30 December 2026. Sources 1 and 7 were checked again on 2 January 2027.
