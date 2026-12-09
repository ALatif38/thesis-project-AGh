---
project_outline: "[[00-project/01-project-outline]]"
title: "Multitrack Podcast Video Editor"
h1-scale: 58%
text-scale: 66%
table-scale: 64%
---

<!-- @slide-theme slate teal slate -->
<!-- @set-colors teal violet amber pink emerald red -->
<!-- @slide-gradient right zinc-950 58% -> slate-950 -->

<!-- @slide Cover -->
<!-- @layout AAB -->

# Multitrack Podcast Video Editor

## Technical specification and initial implementation proposal

**One project timeline for synchronized editing, preview, and export**

**Abdellatif Rabah Gherbi**  
Neptun: AM0MKL · Supervisor: Gergely Laborci  
Project ID: 2026-LG-01 · Presentation 2

***

```mermaid
flowchart LR
  A["CAM A"] --> T["ONE PROJECT\nTIMELINE"]
  B["CAM B"] --> T
  C["MIC A"] --> T
  D["MIC B"] --> T
  T --> O["EDITED\nEPISODE"]
  classDef cam fill:#164e63,stroke:#2dd4bf,color:#ecfeff,stroke-width:2px;
  classDef mic fill:#78350f,stroke:#fbbf24,color:#fffbeb,stroke-width:2px;
  classDef core fill:#312e81,stroke:#a78bfa,color:#f5f3ff,stroke-width:3px;
  classDef out fill:#166534,stroke:#6ee7b7,color:#ecfdf5,stroke-width:2px;
  class A,B cam;
  class C,D mic;
  class T core;
  class O out;
```

<!-- @notes
This is the second semester-one presentation. I will explain the behavior the system must guarantee, then show how the proposed architecture supports that behavior. The application is still at the planning stage, so the claims describe the intended MVP rather than completed functionality.
-->

---

<!-- @slide Specification -->
<!-- @layout AB -->

# Specification at a glance

## Problem

One conversation is captured by independent devices. Each file starts at its own zero, so a cut or camera switch can become inconsistent across video and audio.

## Primary user

A registered podcast editor who understands basic media concepts but should not have to write FFmpeg commands. The project owner manages their own projects and source recordings.

## MVP outcome

The editor can create a project, import supported recordings, assign them to participants, align them manually, make non-destructive edits, save the project, preview the result, and export a reproducible MP4 or voice-only audio file.

***

## Scope boundary

**In scope:** local desktop workflow, authenticated project ownership, participant and source management, manual offsets, project-time cuts, camera selection, microphone mixing, basic gain, pan and zoom, validation, save/reopen, preview, and video or voice-only export.

**Out of scope:** cloud collaboration, automatic drift correction, AI camera choice, face tracking, advanced effects, and professional audio mastering. Automatic signal-based synchronization is an evaluated extension, not a prerequisite for the MVP.

<!-- @notes
The scope is deliberately narrow. The project is about reliable timeline semantics and reproducible rendering, not about building a general-purpose editor. Removing accounts and cloud features protects the central technical problem from scope growth.
-->

---

<!-- @slide Actors -->
<!-- @layout AB -->

# Actors, inputs, and outputs

```mermaid
flowchart LR
  U["PODCAST\nEDITOR"] --> A["DESKTOP\nAPPLICATION"]
  A <--> F["LOCAL\nMEDIA FILES"]
  A --> Q["FFPROBE\nINSPECTION"]
  A --> R["FFMPEG\nRENDERING"]
  A --> J["VERSIONED\nPROJECT JSON"]
  classDef user fill:#0f766e,stroke:#5eead4,color:#f0fdfa,stroke-width:2px;
  classDef sys fill:#172033,stroke:#64748b,color:#f8fafc,stroke-width:2px;
  classDef tool fill:#312e81,stroke:#a78bfa,color:#f5f3ff,stroke-width:2px;
  class U user;
  class A,F,J sys;
  class Q,R tool;
```

## Input contract

The application inspects the actual streams, duration, frame rate, and audio properties. It rejects unreadable or unsupported media with a concrete message.

## Output contract

The project stores decisions. Preview and export derive their work from the same validated snapshot. Source recordings remain unchanged. Missing files and failed renders remain visible errors rather than silent substitutions.

<!-- @notes
There is one human actor and three technical boundaries. FFprobe supplies facts about the media, the project JSON stores decisions, and FFmpeg executes a validated render plan. Keeping those roles separate makes the system easier to test.
-->

---

<!-- @slide Time model -->
<!-- @layout AB -->

# Time model and edit semantics

## One mapping rule

```text
source time = project time − source offset
```

Example: if Camera B has offset `+3.2 s`, then project time `10.0 s` maps to Camera B source time `6.8 s`.

## One cut is applied in project time

```text
remove [12 s, 18 s)
```

The six-second conversation interval disappears from every selected track. The output clock becomes six seconds shorter.

***

## Boundary convention

```text
Camera A  [0 s, 10 s)
Camera B  [10 s, 20 s)
```

At exactly `10 s`, Camera B owns the frame. Half-open intervals prevent overlap and double ownership.

<!-- @notes
This is the key concept to understand for questions. Source time belongs to each file, project time is the editor's shared clock, and output time is the shortened clock after cuts. The same conversion and interval convention must be used by the UI, persistence, preview, validation, and export planner.
-->

---

<!-- @slide Journeys -->
<!-- @layout AB -->

# Main user journeys

## 1. Import and align

```mermaid
flowchart LR
  C["CREATE"] --> I["IMPORT"] --> S["INSPECT"] --> L["LABEL"] --> A["ALIGN"] --> V["SAVE"]
  classDef base fill:#172033,stroke:#64748b,color:#f8fafc,stroke-width:2px;
  classDef focus fill:#155e75,stroke:#2dd4bf,color:#ecfeff,stroke-width:2px;
  classDef good fill:#166534,stroke:#6ee7b7,color:#ecfdf5,stroke-width:2px;
  class C,I,S,L base;
  class A focus;
  class V good;
```

The user finds a shared clap or flash, adjusts offsets, and saves the alignment without changing the source files.

## 2. Edit and validate

The user marks an unwanted project-time interval, chooses one camera for each retained video segment, chooses audible microphones, sets basic gain, and validates the whole project.

## 3. Preview and export

The user previews the validated result, saves a snapshot, and starts an MP4 render. Export is blocked while any retained interval is ambiguous.

<!-- @notes
The journeys are intentionally sequential. Import establishes trustworthy inputs. Editing creates decisions. Validation turns those decisions into a complete plan. Preview and export then consume that same plan.
-->

---

<!-- @slide Requirements -->
<!-- @layout AB -->

# Functional requirements and acceptance criteria

| Requirement | Acceptance criterion | Priority |
| --- | --- | --- |
| Create and reopen a project | A registered user can create a named project and reopen it with its decisions intact. | Must |
| Import and inspect media | Given a supported file, the system shows its streams, duration, and metadata. | Must |
| Assign sources to participants | Every source can be grouped under a participant entry. | Must |
| Set a source offset | Given a chosen reference event, the saved offset maps that event to project time. | Must |
| Remove a project interval | Given `[start, end)`, every selected track omits that interval and output duration decreases accordingly. | Must |
| Select video and audio | Every retained video interval has one camera, and audio selections and gain are explicit. | Must |
| Apply pan and zoom | A source has a default transformation and optional timeline overrides. | Should |
| Validate before export | An incomplete or contradictory project reports the exact affected interval and blocks export. | Must |
| Save and reopen | Reopening restores offsets, cuts, selections, gain, transformations, and export settings. | Must |
| Export video or voice-only audio | A valid project renders locally and reports progress or a meaningful failure. | Must |
| Automatic synchronization assistant | The system proposes an offset with confidence and lets the user accept or correct it. | Should |

> **Must** defines the semester-2 MVP. **Should** is important, but it cannot displace the core timeline and validation path.

<!-- @notes
The acceptance criteria make the specification testable. They describe observable behavior, not implementation details. The most important rule is that invalid work can be saved for repair, but cannot be exported as if it were valid.
-->

---

<!-- @slide Invariants -->
<!-- @layout AB -->

# Business rules and failure behavior

## Required invariants

1. Source recordings remain unchanged.
2. Every interval has `end > start`.
3. Every retained video interval has exactly one selected camera.
4. Selected media covers the requested project interval.
5. Preview and export consume the same validated segments.
6. A failed render never becomes a successful export.

***

## Example validation response

```text
EXPORT BLOCKED
No visible camera selected from 00:24 to 00:30.
Choose a camera for the affected retained interval.
```

The application marks the interval, preserves the unfinished decisions, explains the repair, and leaves export unavailable.

<!-- @notes
This slide demonstrates how the system behaves when the user has not finished editing. A credible editor needs a precise repair path. It must not silently choose a camera, insert silence, or produce a misleading file.
-->

---

<!-- @slide Architecture -->
<!-- @layout AB -->

# Architecture follows the highest-risk path

```mermaid
flowchart TB
  UI["Desktop shell candidate\nElectron or Tauri"] --> IPC["restricted IPC"]
  IPC --> D["domain model\nand validation"]
  D --> J["versioned JSON\nusers, projects, participants"]
  D --> P["preview controller"]
  D --> X["FFprobe / FFmpeg\nadapter"]
  classDef ui fill:#172033,stroke:#64748b,color:#f8fafc,stroke-width:2px;
  classDef boundary fill:#155e75,stroke:#2dd4bf,color:#ecfeff,stroke-width:2px;
  classDef core fill:#312e81,stroke:#a78bfa,color:#f5f3ff,stroke-width:3px;
  classDef ext fill:#78350f,stroke:#fbbf24,color:#fffbeb,stroke-width:2px;
  class UI,J,P ui;
  class IPC boundary;
  class D core;
  class X ext;
```

## Why this split

- The domain layer owns time mapping, intervals, selections, and validation.
- The interface edits domain data through a restricted boundary.
- JSON makes the project inspectable, versionable, and easy to reopen.
- Authentication and project ownership protect saved project data without moving media processing to a server.
- Electron is the initial TypeScript-friendly candidate. Tauri is the lighter alternative. A small preview and FFmpeg prototype will decide between them.
- FFprobe and FFmpeg remain adapters, not sources of project meaning.

> **Highest-risk prototype:** synchronized interactive preview.

<!-- @notes
The domain model sits in the middle because every later feature depends on it. The interface should not contain a second version of the timeline rules, and FFmpeg should not have to infer incomplete user decisions. I will prototype synchronized preview early because it combines timing, decoding, and interaction.
-->

---

<!-- @slide Preview export -->
<!-- @layout AB -->

# Preview and export share one snapshot

```mermaid
flowchart LR
  P["PROJECT DATA"] --> V["VALIDATE"]
  V --> R["PREVIEW\nmaster clock"]
  V --> S["EXPORT\nvalidated snapshot"] --> F["FFMPEG\nrender plan"] --> T[".partial.mp4"]
  T -->|success| O["FINAL.mp4"]
  T -->|failure| E["ERROR\nREPORT"]
  classDef data fill:#172033,stroke:#64748b,color:#f8fafc,stroke-width:2px;
  classDef core fill:#155e75,stroke:#2dd4bf,color:#ecfeff,stroke-width:2px;
  classDef good fill:#166534,stroke:#6ee7b7,color:#ecfdf5,stroke-width:2px;
  classDef bad fill:#881337,stroke:#fb7185,color:#fff1f2,stroke-width:2px;
  class P,S,T data;
  class V,R,F core;
  class O good;
  class E bad;
```

## Different performance goals

Preview may use reduced-quality proxies for interaction. Export uses the authoritative source media and a deterministic render plan.

## Safe completion rule

The temporary file becomes final only after FFmpeg succeeds. If the render fails, the project remains validly saved and the user receives the error.

<!-- @notes
Preview and export can use different pipelines, but they must interpret the same validated snapshot. This is how the application can be responsive without allowing a preview-only guess to become the final output.
-->

---

<!-- @slide Plan -->
<!-- @layout AB -->

# Semester-2 implementation plan

## Sequence

1. **Domain first:** implement time mapping, half-open intervals, normalization, and validation tests.
2. **Project foundation:** add authentication, project ownership, participants, and versioned project data.
3. **Media probe:** inspect real files with FFprobe and document supported formats.
4. **Preview spike:** play one aligned two-camera example with the master project clock.
5. **Editing loop:** add cuts, camera selection, microphone mixing, gain, pan/zoom, and repair messages.
6. **Sync assistant:** prototype waveform correlation, confidence scoring, and manual confirmation.
7. **Export adapter:** generate the FFmpeg plan for video and voice-only output, then promote only on success.
8. **Evaluation:** run controlled reference media, usability checks, and failure tests.

***

## Definition of MVP complete

A user can create a project, import and assign recordings, align them, make a cut, choose camera and audio sources, save and reopen the project, preview the result, and export video or voice-only audio whose duration and source selections match the expected plan.

<!-- @notes
The order reduces risk. The domain rules are tested before the interface. Preview is prototyped before building all editing features. Export comes after validation and persistence, so the renderer receives a complete plan rather than raw interface state.
-->

---

<!-- @slide Risks -->
<!-- @layout AB -->

# Risks, trade-offs, and validation

| Risk or assumption | Validation | Fallback |
| --- | --- | --- |
| Preview and export could disagree at cut boundaries. | Compare both against controlled reference events and expected duration. | Treat the validated segment list as the only input to both paths. |
| FFmpeg filter graphs may become difficult to debug. | Generate and log a readable render plan before execution. | Render one segment at a time, then concatenate. |
| Source paths may move after saving. | Reopen projects with missing-file fixtures. | Show a repair dialog and keep the project decisions. |
| Device clock drift may grow over long recordings. | Measure a second reference event near the end. | Keep manual offsets only and document the limitation. |
| Large media may make preview slow. | Test proxy playback on representative files. | Lower preview quality without changing export sources. |

## Trade-off

Manual alignment remains the reliable MVP path. The synchronization assistant is a measured usability improvement: it proposes a result, reports confidence, and never bypasses user confirmation.

<!-- @notes
The trade-offs are deliberate. Automatic synchronization and drift correction would increase scope and hide the central timeline semantics. Manual alignment gives the user control and gives the project a clear validation story.
-->

---

<!-- @slide Evaluation -->
<!-- @layout AB -->

# Evaluation with known answers

## Controlled reference media

- visible flash at a known frame
- audible clap at a known timestamp
- camera labels visible in the image
- source-specific audio tones

These signals make the expected result observable instead of subjective.

***

## Verification questions

- Do known events remain aligned after a cut?
- Does the synchronization assistant stay within the target tolerance on controlled recordings?
- Does output duration equal retained content?
- Does the expected camera and audio appear?
- Does reopening preserve every decision?
- Does failed export remain a failure with an explanation?

> **Success condition:** a tested, focused, reproducible podcast-editing workflow.

<!-- @notes
The final evaluation connects directly to the specification. I will test synchronization, duration, source selection, persistence, validation, and failure reporting. A polished presentation is useful only if these claims can be checked with evidence.
-->

---

<!-- @slide Close -->
<!-- @layout AAB -->

# The project decision

## Build the smallest editor that assists without guessing

The MVP stores explicit timeline decisions, validates them before rendering, and makes preview and export use the same project semantics. Advanced assistance can propose synchronization, but the user-confirmed timeline remains authoritative.

**Technical focus:** one clock model, one validation boundary, one reproducible render path.

**Next milestone:** prove synchronized preview with controlled media before expanding the editor.

<!-- @notes
Close by returning to the central promise. The project is not trying to compete with a full video editor. It is proving that a small multitrack workflow can remain understandable and reproducible from import through export.
-->
