---
name: Abdellatif Rabah Gherbi
neptun: AM0MKL
id: 2026-LG-01
github: https://github.com/ALatif38/thesis-project-AGh
supervisor: Gergely Laborci
---

# Multitrack Podcast Video Editor

## 1. Project Identification

| Project ID | 2026-LG-01 |
|---|---|
| **Title** | Multitrack Podcast Video Editor |
| **Student** | Abdellatif Rabah Gherbi (Neptun: AM0MKL) |
| **Supervisor** | Gergely Laborci |
| **Repository** | https://github.com/ALatif38/thesis-project-AGh |
| **Current phase** | Specification and technical design |

This outline explains why the project exists, what will be developed and how the result will be evaluated. The [project application](00-application.md) contains the personal motivation, and the [specification](02-specification.md) contains the detailed requirements and rules.

Everything described here is planned work. No part of the application has been implemented yet.

## 2. Project Summary

Podcasts are often recorded with a separate camera and microphone for each participant. The result is several independent files of the same conversation, and each device has its own clock.

The Multitrack Podcast Video Editor is a proposed desktop application that turns these files into one edited episode. It organises recordings by participant and aligns them on one shared project timeline. The user then removes unwanted parts, chooses who is seen and heard, adjusts sound and framing, previews the result, and exports it as a video or as voice-only audio.

Editing is non-destructive: the application stores decisions and never changes the recordings. Preview and rendering run on the user's own computer.

The central engineering task is to give these decisions one precise meaning, so that the timeline, the saved project, the preview and the exported file all represent the same edit.

## 3. Background and Problem Statement

### Independent recordings

Nobody presses record on every device at exactly the same moment. Ten seconds into Camera A is therefore not the same moment of the conversation as ten seconds into Camera B. The files can also differ in length, format, resolution, frame rate and sample rate.

A participant's picture and best sound are often in different files as well. The editor has to combine them without losing lip synchronisation.

### Repeated decisions

Once the files are aligned, the editor repeats a small set of operations throughout the episode:

- remove a section from every track;
- switch to another camera;
- choose which microphones are audible, and mix them;
- adjust volume or framing.

Each operation affects several files. A cut that misses one track moves that track out of alignment for the rest of the episode.

### One decision, several interpretations

An editing decision is used on the timeline, in the saved project, in the preview and in the export. If one of these interprets an offset or a cut differently, the exported episode is not the one the user approved. If the project does not store the decision precisely, reopening it can produce a different result.

### Relation to existing editors

Professional video editors can perform these tasks, and many include functions for multicamera editing. This project does not claim otherwise.

However, placing files in a general-purpose editor does not remove the work itself. The user still has to connect files to participants, align them, and keep picture and sound decisions consistent, in an interface designed for many other kinds of production. This project studies a narrower tool in which participants, offsets and conversation cuts are the basic concepts.

## 4. Motivation and Relevance

A focused podcast editor can be useful in five ways:

- **Less repetition:** a cut is made once and applies to every track.
- **Understandable synchronisation:** each recording has one visible offset that the user can check and correct.
- **Consistent decisions:** contradictory or incomplete choices are reported before export.
- **Privacy:** unpublished conversations can be sensitive. Local processing means that they do not have to be uploaded.
- **A smaller interface:** functions unrelated to podcast editing are left out.

These are expected benefits. Whether users actually experience them is part of the evaluation.

## 5. Target Audience

| | Primary: independent podcast editor | Secondary: hosts, small teams and students |
|---|---|---|
| **Typical workflow** | Receives files from several devices and prepares a complete episode | Record and edit their own interviews or discussions, often less regularly |
| **Knowledge** | Understands podcast production, may have little video-editing experience | Know their content well, may have no editing experience |
| **Problems** | Aligning files and repeating the same operations across tracks | Not knowing where to start, or why picture and sound do not match |
| **Expectations** | Reliable alignment, precise cuts and a predictable export | A clear order of steps and understandable messages |

Neither group should need to know FFmpeg, codecs or timestamps. In the application, both have the same role: a registered user who owns their projects.

## 6. Proposed Solution

```mermaid
flowchart TB
  subgraph prepare["1. Prepare"]
    direction LR
    a["Log in"] --> b["Create<br/>project"] --> c["Import and<br/>inspect"] --> d["Assign to<br/>participants"] --> e["Align"]
  end
  subgraph edit["2. Edit"]
    direction LR
    f["Cut, select<br/>and mix"] <--> g["Preview"]
  end
  subgraph finish["3. Finish"]
    direction LR
    h["Validate"] --> i["Export"]
  end
  prepare --> edit --> finish
```

1. **Prepare.** The user logs in, creates a project and imports recordings. The application inspects each file and lists its picture and sound tracks. The user assigns the files to participants and aligns them, for example at a clap.
2. **Edit.** The user marks sections to remove, chooses cameras and audio tracks, and adjusts gain and framing. The preview shows the result at any time, including unfinished work.
3. **Finish.** Before export, the application validates the project. If something is missing, it names the interval and the next step. Otherwise it renders the episode locally.

The project can be saved and reopened at any point, even when it is incomplete.

Optional automation could later support this workflow, for example by suggesting an offset or a camera change. Such features would only make suggestions. The user would accept, change or reject each one.

## 7. Engineering and Research Contribution

### Central question

> Can a validated, non-destructive edit-decision model preserve synchronisation, cuts, camera choices, audio mixing and framing across persistence, preview and rendering?

It leads to four smaller questions:

1. How can independent recordings be represented on one shared project clock?
2. How can invalid decisions be found and explained before rendering?
3. How closely can an interactive preview match the final export?
4. What are the practical limits of processing several recordings on one computer?

### Contribution

The project does not propose a new codec or a new signal-processing algorithm. It uses existing media tools and contributes the layer that controls them:

| Element | Purpose |
|---|---|
| **One timeline abstraction** | All decisions refer to the same clock |
| **Explicit time-mapping rules** | Every position in a file or in the output can be calculated and checked |
| **Reproducible editing model** | A saved project contains everything needed to restore the edit |
| **Validation layer** | Problems are explained before they reach the export |
| **Translation into media instructions** | User decisions become exact rendering steps, without the user writing them |
| **Evidence-based evaluation** | Results are compared with values that are known in advance |

## 8. Project Objectives

### Primary objectives

These cover the functionality required by the official assignment:

- **Accounts and projects:** register, log in, and create, open and manage personal projects.
- **Media:** import audio and video files, including usable audio inside video files, and assign them to participants.
- **Synchronisation:** align recordings manually, using a common zero point and one offset per source.
- **Editing:** remove unwanted intervals from all tracks, and choose the visible video track for each interval.
- **Sound:** choose the audible tracks for each interval and mix them with adjustable gain.
- **Framing:** set a default pan and zoom for each video track and override it for chosen intervals.
- **Results:** preview the composition, and export video or voice-only audio locally.
- **Reliability:** save and restore all decisions, validate them, and explain errors clearly.

### Supporting objectives

- Keep the original recordings unchanged.
- Keep the timeline rules independent of the interface and media tools, so they can be tested separately.
- Keep the interface usable while files are inspected or rendered.

### Research objectives

- Compare client-side media-processing approaches, and justify the preview and rendering methods.
- Define and evaluate a reproducible timeline and edit-decision model.
- Determine supported formats and practical performance limits through tests.

### Optional extension objectives

- If the baseline is complete, investigate whether signal analysis can suggest synchronisation offsets reliably enough to save the user time.

## 9. Project Scope

### Required baseline

The official assignment requires:

| Area | Features |
|---|---|
| **Organisation** | User accounts, project management, import, embedded audio, participant assignment |
| **Timeline** | Common zero point, manual synchronisation, global cuts |
| **Composition** | Camera selection, audio selection, simultaneous mixing, gain, default framing and overrides |
| **Output** | Interactive preview, local video rendering, voice-only export |
| **Reliability** | Persistence, validation, error handling |

File inspection is not named separately in the assignment, but import and validation depend on it. It is therefore part of the baseline.

### Beyond the assignment's required scope

| Category | Features | Named in the assignment? |
|---|---|---|
| **Enhancements planned with the baseline** | Linking moved files again, export progress and cancellation, clipping warning. Smaller preview copies, if tests show they are needed | No. Needed for reliable reopening, preview and export |
| **Other usability enhancements** | Waveforms, undo and redo, automatic saving | No |
| **Optional research extensions** | Synchronisation by cross-correlation | Yes, as optional |
| | Speaker activity analysis, suggested camera changes, suggested removal of silence | No |
| **Future extensions** | Several videos on screen, non-identifying face tracking for framing, subtitles, social-media presets, audio effects beyond gain | Yes, as optional |
| | Correction of clock drift in long recordings | No |

Apart from the first row, none of these may delay the required baseline.

### Outside the scope

- Intro and outro production.
- Professional motion graphics and general visual effects.
- Replacing a professional video-editing suite.
- Commercial distribution.

## 10. Conceptual System Model

### Three kinds of time

| Term | Meaning |
|---|---|
| **Source time** | Position inside one recording |
| **Project time** | Position on the shared clock of the original conversation |
| **Output time** | Position in the edited episode, after cuts |

```mermaid
flowchart LR
  s["Source time<br/>Camera B: 16.8 s"] -->|"add offset<br/>+3.2 s"| p["Project time<br/>20.0 s"] -->|"subtract earlier<br/>cuts, 6 s"| o["Output time<br/>14.0 s"]
```

The diagram uses the two examples below: Camera B with an offset of +3.2 s, and a cut from 12 s to 18 s.

### Synchronisation

Each recording has one offset, which states where it starts on the project clock:

> source time = project time − offset

Camera B starts 3.2 seconds after the zero point. At project time 10.0 s, the application therefore reads Camera B at 10.0 − 3.2 = **6.8 s**. A recording that started before the zero point has a negative offset.

### Global cuts

A cut is stored once, in project time, and applies to every track. Its start is included and its end is not, written `[start, end)`.

Removing `[12, 18)` from a 30-second project leaves `[0, 12)` and `[18, 30)`. The output lasts 30 − 6 = **24 s**, and project time 20 s becomes output time 14 s. If cuts overlap, they are merged first, so nothing is subtracted twice.

The [specification](02-specification.md#4-timeline-rules) defines the complete rules.

## 11. Proposed Technical Approach

The assignment requires JavaScript or TypeScript in a desktop application, with preview and rendering on the client device. Within these limits, every specific technology below is a **proposal**. None has been confirmed by a prototype yet.

```mermaid
flowchart TB
  ui["Interface and preview"] <--> bridge["Restricted bridge"] <--> main["Main process<br/>projects and media jobs"]
  ui -.uses.-> core["Timeline core<br/>shared rules"]
  main -.uses.-> core
  main --> db[("SQLite<br/>with JSON edit document")]
  main --> ff["FFprobe and FFmpeg"]
```

| Component | Why it exists |
|---|---|
| **Electron and TypeScript** | One web engine on every system, and one language for the whole application |
| **Restricted bridge (IPC)** | The interface can only send a small set of checked requests. It has no direct access to files or programs |
| **Timeline core** | One shared implementation of offsets, cuts, selections and validation, used by both preview and export |
| **SQLite** | Accounts and projects need structured storage, and each save must be complete or have no effect |
| **Versioned JSON edit document** | An edit is loaded and saved as a unit. The version number allows the format to change later |
| **FFprobe** | Reports what a file really contains, because the file extension is not enough |
| **Browser playback and Web Audio** | First candidate for the preview, because it reacts quickly. WebCodecs is the alternative |
| **Native FFmpeg** | Decoding, cutting, scaling, mixing and encoding for the final export |

Preview and export use different media engines. The shared timeline core reduces the risk that they differ, but only tests can show how closely they agree.

The [specification](02-specification.md#11-technology-comparison) compares these choices with alternatives such as Tauri, a fully relational database and FFmpeg in WebAssembly.

## 12. Research Directions

| Topic | What will be investigated |
|---|---|
| **Media-processing alternatives** | Media elements, Web Audio, WebCodecs, FFmpeg in WebAssembly and native FFmpeg |
| **Browser and native processing** | Quick reaction compared with format support and control. For example, WebCodecs gives access to single frames but needs a separate library to read video files [1] |
| **Synchronisation methods** | Manual alignment as the baseline. Cross-correlation, an established method for estimating time delays [2], as an optional extension |
| **Preview accuracy** | The measured gap between picture and sound, compared with published values for when viewers notice it [3] |
| **Supported formats** | Which combinations of container and codec pass import, preview and export tests |
| **Performance limits** | The effect of resolution, recording length and number of tracks on playback, memory and rendering time |
| **Optional signal analysis** | Whether microphone activity can support useful suggestions without identifying speakers |

## 13. Feasibility and Risks

The project is feasible because existing tools perform the demanding media processing. The remaining risk lies mainly in coordinating them, so uncertain parts are tested first.

| Risk | Mitigation | Fallback |
|---|---|---|
| **Preview players drift apart** | Prototype early, with sound as the leading clock | Smaller preview copies, then WebCodecs |
| **Device clocks run at different speeds** | Measure the change of offset over a full-length recording | Document a maximum length. Correction stays future work |
| **Large files, high CPU and memory use** | Process files in parts and outside the interface process | Smaller preview copies and documented limits |
| **Input formats vary** | Inspect every file at import and test a defined list | Reject unsupported files with a clear reason |
| **Operating systems behave differently** | Develop and test on one baseline system first | State support only for tested systems |
| **Mixing is too loud or differs in the export** | Use one mixing rule for preview and export | The sum is limited at full scale, clipping is shown, and the user lowers the gain |
| **Rendering fails or is interrupted** | Validate first, render to a temporary file, and check it | Keep the project, remove the temporary file, and explain the reason |
| **The scope grows** | Finish the required baseline first | Leave out enhancements and extensions, never official requirements |

## 14. Evaluation Strategy

### Test recordings with known answers

The project will generate its own recordings, so the correct result can be calculated before the application runs:

| Test element | What it shows |
|---|---|
| Flash and clap at known times | Whether picture and sound stay aligned |
| Known offsets, positive and negative | Whether source times are calculated correctly |
| Visible label for each camera | Whether the correct camera is shown |
| Different test tone for each microphone | Whether the correct audio tracks are mixed |
| Known cuts, including overlapping ones | Whether the output has the expected length |

For example, a 30-second project with the cut `[12, 18)` must produce a 24-second output, and a clap at project time 20 s must be heard at 14 s. These values come from the rules and test files, not from the application itself. The check is therefore independent and can be repeated by others.

### Other evaluation

- **Persistence:** save, close and reopen a project, then compare all decisions.
- **Failure handling:** use damaged files, missing files and interrupted exports.
- **Performance:** measure on documented hardware, without setting unsupported targets in advance.
- **Usability:** observe whether people with basic podcast experience can finish an episode without help.

Results will be reported even if they show a limitation.

## 15. Success Criteria and Expected Deliverables

### Measurable success criteria

The project will be considered successful when:

1. A user can create an account and manage multiple projects, and cannot open another user's projects.
2. A project can contain at least two independently recorded sources, assigned to participants and manually synchronised.
3. A cut shortens all tracks together, with the output length predicted by the rules.
4. The visible video track can change along the timeline.
5. Several audio tracks can be mixed with individual gain.
6. Default framing and overrides appear in preview and export.
7. The preview follows the saved editing decisions.
8. A video and a voice-only version can be rendered locally.
9. A reopened project contains exactly the same editing decisions.
10. Invalid media and failed exports produce meaningful messages, and a failed export never appears as a finished file.

The specification contains the detailed [acceptance criteria](02-specification.md#5-functional-requirements).

### Deliverables

- A working desktop application with version-controlled source code.
- Functional and technical specifications, including the documented timeline and data model.
- Validation, preview and rendering pipelines.
- Automated tests and synthetic test recordings.
- Evaluation results, collected after implementation.
- Technical documentation, including supported formats and known limitations.

These results are intended to form the basis of the thesis.

## 16. Implementation Roadmap

| Phase | Work | Depends on | Finished when |
|---|---|---|---|
| **Current: Requirements** | Specification, technology comparison, data model | — | The supervisor has reviewed the specification |
| **1. Prove** | Timeline core with tests. Prototypes for preview, FFmpeg rendering and long recordings | Requirements | The timeline tests pass, and the preview method is decided |
| **2. Foundation** | Accounts, projects and storage, then import, inspection, participants and offsets | Phase 1 | An aligned project survives closing and reopening |
| **3. Edit and preview** | Cuts, selections, gain, framing and validation, together with the preview | Phase 2 | An example project can be edited and played |
| **4. Export and evaluate** | Video and voice-only export, failure handling, complete tests, user sessions, final documentation | Phase 3 | All acceptance criteria are checked and documented |
| **Optional** | Automatic synchronisation first, then other extensions | Phase 4 | Evaluated separately |

Tests and documentation are written during every phase, not only at the end. Dates will be agreed with the supervisor.

## 17. Open Design Questions

These questions are not decided yet. Where a proposal exists, it is only a starting point.

| Question | Current proposal | How it will be decided |
|---|---|---|
| Which codecs will be supported? | Start with H.264 video, and AAC, PCM and MP3 audio | Format tests |
| How precisely is time stored? | Whole microseconds | Unit tests and the FFmpeg prototype |
| How much clock drift is acceptable? | None yet | Long-recording prototype |
| How far apart may picture and sound be in the preview? | A provisional range based on published values [3] | Preview prototype and supervisor feedback |
| How large can a project be? | None yet | Performance measurements |
| Are local accounts enough, or is a server expected? | Local accounts on one computer | Supervisor decision |
| When are smaller preview copies created? | Only if the original files do not play smoothly | Preview prototype |

## 18. References

1. MDN, *WebCodecs API*: <https://developer.mozilla.org/en-US/docs/Web/API/WebCodecs_API>
2. C. H. Knapp and G. C. Carter, "The generalized correlation method for estimation of time delay", *IEEE Transactions on Acoustics, Speech, and Signal Processing*, vol. 24, no. 4, pp. 320–327, 1976, doi:10.1109/TASSP.1976.1162830.
3. ITU-R, *Recommendation BT.1359-1: Relative timing of sound and vision for broadcasting*, 1998: <https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.1359-1-199811-I!!PDF-E.pdf>

Online sources were accessed on 30 December 2026. The [specification](02-specification.md#19-references) lists the sources for the technology comparison.
