---
project_outline: "[[00-project/01-project-outline]]"
title: "Multitrack Podcast Video Editor"
h1-scale: 90%
text-scale: 90%
table-scale: 85%
---

<!-- @slide Title -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 45% -> teal-950 -->
<!-- @layout AB -->
<!-- @set-align left -->

<!-- @scale 145% -->
# Multitrack Podcast Video Editor

### Four recordings. One timeline. One final episode.

<!-- @gap 4 -->

**Abdellatif Rabah Gherbi**  
Neptun: AM0MKL  
Supervisor: Gergely Laborci  
Project ID: 2026-LG-01 · Presentation 1

***

<!-- @set-align left -->

### Independent sources

<!-- @color teal-300 -->
**CAM A** · video

<!-- @color violet-300 -->
**CAM B** · video

<!-- @color amber-300 -->
**MIC A** · audio

<!-- @color pink-300 -->
**MIC B** · audio

<!-- @gap 3 -->

<!-- @callout success -->
> **OUTPUT:** One synchronized MP4

<!-- @note -->
> This is a proposed local desktop application, not a finished implementation. The goal is to align four independently recorded sources and keep all subsequent editing decisions consistent from preview to MP4 export.

---

<!-- @slide Problem -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

# One conversation, four clocks

<!-- @set-align left -->

- Two cameras and two microphones record independently.
- Their files can start at **different moments**.
- Cutting one file alone can break synchronization.
- Camera and microphone choices must stay aligned after cuts.

<!-- @callout question -->
> How can every editing operation refer to the **same moment**?

***

### Source start times

| Source | Illustrative start offset |
| :--- | ---: |
| **Camera A** | **0.0 s** |
| **Camera B** | **+3.2 s** |
| **Mic A** | **+0.8 s** |
| **Mic B** | **+1.5 s** |

*Illustrative offsets, not automatically detected.*

<!-- @note -->
> A source offset is its start position on the project timeline. Independent recordings may contain the same conversation but have different local time origins. The editor will provide manual offset adjustment; automatic synchronization is outside the MVP.

---

<!-- @slide Project idea -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

# One project timeline governs everything

### Four inputs → one set of editing decisions

| Independent inputs | Shared time model | Editing decisions | Outputs |
| :--- | :--- | :--- | :--- |
| **Camera A / B** | **Project timeline** | Global cuts | Preview |
| **Microphone A / B** | Source offsets | Camera + audio choices | MP4 export |

<!-- @gap 2 -->

### **Align once. Edit on one timeline.**

Preview and export use the **same saved decisions**.

<!-- @note -->
> FFmpeg is a media-processing engine, not the source of editing semantics. The thesis contribution is the project-time model, its validation rules, persistent representation, and reliable translation into an export plan. The table deliberately replaces an oversized diagram so the entire core idea remains visible.

---

<!-- @slide Offset model -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

# Alignment has one equation

### **Source time = project time − offset**

For **Camera B**:

- Offset: **+3.2 s**
- Project playhead: **10.0 s**
- Camera B position: **6.8 s**

***

### One explicit mapping

| Step | Time |
| :--- | ---: |
| Project playhead | **10.0 s** |
| Subtract Camera B offset | **−3.2 s** |
| Read Camera B at | **6.8 s** |

**Positive offset:** the source begins later on the project timeline.

**Validation:** source coverage must exist at the requested time.

<!-- @note -->
> The sign convention is identical in preview, export and tests. At project time 10 seconds, Camera B with offset +3.2 seconds is read at local source time 6.8 seconds. Missing coverage is an error for a required selected interval, not a reason to silently substitute another source.

---

<!-- @slide Global cut -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

# One cut removes time from every track

### Project-time intervals become output-time intervals

| Project time | Decision | Output time |
| :--- | :---: | :--- |
| **0–12 s** | **KEEP** | **0–12 s** |
| **12–18 s** | **REMOVE** | — |
| **18–30 s** | **KEEP** | **12–24 s** |

<!-- @gap 2 -->

<!-- @columns 3 3 -->
### **30 s**
Original duration
<!-- @col-break -->
### **6 s**
Cut **[12, 18)**
<!-- @col-break -->
### **24 s**
Final MP4 duration
<!-- @columns -->

**Rule:** the cut is stored in **project time** and applied to every video and audio track.

<!-- @note -->
> The interval [12,18) includes 12 seconds and excludes 18 seconds. It removes six seconds of conversation across all tracks. Later retained project intervals are mapped into the compressed output timeline. Overlapping cuts must be normalized consistently.

---

<!-- @slide Engineering question -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->

# The engineering challenge is consistency

<!-- @set-align left -->
<!-- @columns 3 4 -->

### 01 · Model
One definition of offsets, cuts, and retained time.

<!-- @col-break -->

### 02 · Validate
Reject ambiguous camera choices and missing media coverage.

<!-- @col-break -->

### 03 · Reproduce
Saved project, preview and MP4 must interpret edits identically.

<!-- @columns -->

<!-- @gap 4 -->

<!-- @callout question -->
> Can a compact editor make synchronization and editing **predictable, inspectable, and repeatable**?

<!-- @note -->
> This is not a proposal to implement another general-purpose professional video editor. The specific engineering problem is preserving a consistent meaning for edits across user interaction, project storage and rendering.

---

<!-- @slide Source of truth -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

# The project file is the source of truth

**Original media (unchanged)** → **Versioned JSON project** → **Preview + FFmpeg export**

<!-- @gap 2 -->
<!-- @columns 2 3 -->

### Stored in the project

- Media references and metadata
- Source offsets
- Global removed intervals
- Camera and microphone selections
- Gain and export settings

<!-- @col-break -->

### Design principles

- Original recordings **never modified**
- Edits remain **non-destructive**
- Projects can be **saved and reopened**
- Missing media can be **relinked**
- Preview and export read **one model**

<!-- @columns -->

<!-- @note -->
> The JSON format will be versioned so changes can be migrated or rejected explicitly. The project stores references to media rather than embedding the original files. Reopening may reveal missing or moved files; the user can repair references without losing edit decisions.

---

<!-- @slide Timeline rules -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

# Valid projects make explicit choices

### Required invariants

1. Each retained video interval has **exactly one camera**.
2. Selected media must **cover the requested time**.
3. Global cuts apply to **all tracks**.
4. Invalid choices are **reported**, never silently repaired.

**Drafts may be saved for repair.**

**Invalid projects cannot be exported.**

***

### Example: camera coverage

| Project time | Camera | Status |
| :--- | :---: | :--- |
| 0–12 s | A | Valid |
| 12–18 s | — | Cut |
| 18–24 s | B | Valid |
| 24–30 s | None | **Invalid** |

**24–30 s:** no camera selected → **export blocked**.

<!-- @note -->
> This rule prevents hidden assumptions. A retained video segment cannot have zero cameras or two competing cameras. Missing source coverage and invalid time ranges are reported with actionable intervals. Saving a draft is permitted, but export requires all invariants to pass.

---

<!-- @slide Journey 1 -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

# Journey 1 · Import and align

1. Import **Camera A/B** and **Mic A/B**.
2. Inspect duration, frame rate and audio metadata.
3. Set a **manual offset** for each source.
4. Check alignment with a clap or flash.
5. Save the aligned project.

**Result:** all sources share one project timeline.

***

### Planned interaction

| Order | User action | System action |
| :---: | :--- | :--- |
| **1** | Import | Register four files |
| **2** | Inspect | Run FFprobe |
| **3** | Align | Store offsets |
| **4** | Check | Preview at project time |
| **5** | Save | Write JSON project |

**No automatic synchronization in the MVP.**

<!-- @note -->
> The MVP uses manually entered or adjusted offsets. A clap or visible flash gives an observable reference point. The editor displays media metadata and does not pretend that an unavailable interval has valid frames.

---

<!-- @slide Journey 2 -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

# Journey 2 · Cut and direct

<!-- @set-align left -->

1. Mark a conversation interval to remove.
2. Apply the **global cut** to all tracks.
3. Choose **Camera A or B** for each retained interval.
4. Select the microphone source and adjust gain.
5. Preview the shortened sequence.

<!-- @callout info -->
> Camera switching changes the view; it must **not** change the project clock.

***

### Editing decisions

| Interval | Video | Audio |
| --- | --- | --- |
| 0–12 s | **Cam A** | Mic A |
| 12–18 s | **Removed** | Removed |
| 18–24 s | **Cam B** | Mic A |
| 24–30 s | **Cam A** | Mic B |

<!-- @note -->
> The selection table is illustrative. Camera and microphone choices are stored against project-time intervals. A global cut removes the same conversation span from both video and audio, while output timestamps are compacted afterwards.

---

<!-- @slide Journey 3 -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

# Journey 3 · Reopen and export

1. Reopen the saved JSON project.
2. Relink missing media, if necessary.
3. Validate all retained intervals.
4. Build the FFmpeg render plan.
5. Export and inspect the MP4.

**Result:** a complete, reproducible episode.

***

### Safe export lifecycle

| Stage | Action |
| :--- | :--- |
| **1 · Validate** | Check project and media |
| **2 · Render** | Write `.partial.mp4` |
| **3 · Verify** | Check FFmpeg exit and output |
| **4 · Publish** | Rename to final `.mp4` |

**On failure:** report the error; **do not publish a final file**.

<!-- @note -->
> The renderer writes to a temporary partial file. Only a successful and validated render is promoted to the final output path. If the process fails, the editor reports the failure rather than leaving a misleading finished MP4. Preview can use proxies; the FFmpeg render is authoritative.

---

<!-- @slide Architecture and evaluation -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

# Planned architecture and proof of correctness

<!-- @set-align left -->
<!-- @columns 2 4 -->

### Implementation plan

- **Electron + TypeScript** desktop UI
- Restricted IPC boundary
- Pure project-time domain model
- Validation + versioned JSON persistence
- **FFprobe** for inspection
- **FFmpeg** for MP4 rendering

<!-- @col-break -->

### Evaluation plan

- Flash/clap: alignment accuracy
- Source labels/tones: correct selections
- Known cuts: expected output duration
- Save/reopen: identical edit decisions
- Missing media: clear validation errors
- Failed render: no false final output

<!-- @columns -->

**Success criterion:** saved edits produce the same intended timeline in preview and exported MP4.

<!-- @note -->
> The MVP excludes cloud collaboration, accounts, automatic sync and drift correction, AI camera selection, keyframed effects, professional mastering and simultaneous multi-camera layouts. Next steps are to specify the domain schema and invariants, prototype alignment and cuts, then implement save/reopen and transactional export. Testing uses synthetic labeled sources and visible/audio synchronization markers.
