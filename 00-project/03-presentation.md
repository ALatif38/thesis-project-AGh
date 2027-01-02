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
Project ID: 2026-LG-01  
Presentation 1

**Planned design, not implemented software**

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
> **OUTPUT:** One synchronized video, or voice-only audio

<!-- Speaker notes
Hello, my name is Abdellatif Rabah Gherbi. My project is the Multitrack Podcast Video Editor, and my supervisor is Gergely Laborci.

This first presentation is about the product: the problem, the users, what the application must do, and how it behaves. The technical design is the topic of my second presentation.

The application is still being planned. Everything I describe is a specification, not finished software.
-->

---

<!-- @slide Problem -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

<!-- @set-align left -->

# One conversation, four clocks

- Each camera and microphone records its own file.
- The files start at **different moments**.
- Picture and best sound are often in **separate files**.
- Every cut and camera change must hit the **same moment** in all of them.

***

### Source start times

| Source | Example start |
| :--- | ---: |
| **Camera A** | **0.0 s** |
| **Camera B** | **+3.2 s** |
| **Mic A** | **+0.8 s** |
| **Mic B** | **−1.4 s** |

*Illustrative values. Four is not a limit.*

<!-- Speaker notes
Imagine a podcast with a host and a guest. Each person has a camera and a microphone, so one conversation becomes four files.

Nobody presses record on all devices at exactly the same time. In this example, Camera B starts 3.2 seconds after the shared zero point, and Microphone B starts 1.4 seconds before it.

So ten seconds into one file is not the same moment as ten seconds into another. If the editor cuts each file at ten seconds, the voices and the picture no longer match.

Professional editors can solve this, but the user still has to repeat the same steps across many tracks. My project focuses on exactly this work.
-->

---

<!-- @slide Intended product -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

# One timeline from recording to episode

<!-- @gap 2 -->

```mermaid
block-beta
  columns 46
  b1["Recordings"]:10 space:2 b2["Project timeline"]:10 space:2 b3["Editing decisions"]:10 space:2 b4["Episode"]:10
  b5["cameras, microphones"]:10 space:2 b6["one shared clock"]:10 space:2 b7["cuts, cameras, sound"]:10 space:2 b8["video or voice-only"]:10
  b1 --> b2
  b2 --> b3
  b3 --> b4
  classDef camA fill:#2DD4BF,stroke:#2DD4BF,color:#0B1220
  classDef camB fill:#A78BFA,stroke:#A78BFA,color:#0B1220
  classDef micA fill:#FCD34D,stroke:#FCD34D,color:#0B1220
  classDef micB fill:#F9A8D4,stroke:#F9A8D4,color:#0B1220
  classDef cut fill:#3F1D2B,stroke:#FB7185,color:#FECDD3
  classDef box fill:#1E293B,stroke:#64748B,color:#F1F5F9
  classDef key fill:#134E4A,stroke:#2DD4BF,color:#F0FDFA
  classDef head fill:transparent,stroke:transparent,color:#CBD5E1
  class b1,b3 box
  class b2,b4 key
  class b5,b6,b7,b8 head
```

<!-- @gap 2 -->

### **Align once. Edit on one timeline.**

The application stores **decisions**. It never changes the original recordings.

All media stays on the **user’s own computer**.

<!-- Speaker notes
The product is a desktop application with one central idea: a shared project timeline.

First, every recording is aligned to this timeline. After that, the user works with the conversation, not with separate files. They decide what to remove, who is visible, and who is heard.

These choices are stored as decisions. The original recordings are never changed, so every edit can be corrected later.

Preview and export use the same saved decisions. Everything runs on the user's own computer, which also matters for conversations that are not published yet.
-->

---

<!-- @slide Target users -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

<!-- @set-align left -->

# Built for people who edit podcasts

### Main user

**An independent podcast editor**

- Works with separate audio and video files
- Knows podcasts, but may be new to video editing
- Should not need FFmpeg or codec knowledge

***

<!-- @set-align left -->

### Also useful for

- Podcast hosts and content creators
- Small production teams
- Students recording interviews

<!-- @gap 2 -->

### In the application

- A **visitor** can register and log in.
- A **registered user** owns and manages their projects.

<!-- Speaker notes
The main user is an independent podcast editor. This person receives several files and has to turn them into one episode. They understand podcasts, but they may have little experience with video editing.

Hosts, small teams and students who record interviews have the same problem, maybe less often.

None of them should have to know what a codec is, or write commands for a media tool.

Inside the application, the roles stay simple. A visitor can register and log in. A registered user can create projects and only sees their own. There are no complicated permissions, because sharing projects is not part of the assignment.
-->

---

<!-- @slide Required functionality -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

# What the application must do

<!-- @set-scale 80% -->

| Area | Required functionality |
| :--- | :--- |
| **Accounts and projects** | Log in, create, open and manage own projects |
| **Media and participants** | Import audio and video, use sound inside video files, assign files to people |
| **Timeline** | Common zero point, manual offsets, cuts for all tracks |
| **Picture** | Choose the visible camera, default pan and zoom, changes for single intervals |
| **Sound** | Choose audible tracks, mix several at once, adjust gain |
| **Results** | Preview, local video export, voice-only export |
| **Reliability** | Save all decisions, check them, explain errors |

<!-- Speaker notes
This table summarizes the required functionality from the official assignment.

It starts with accounts and projects. Then the user imports recordings and assigns them to participants. Sound that is recorded inside a camera file can be used like any other audio track.

On the timeline, the user sets offsets and makes cuts. For the picture, they choose one visible camera and adjust pan and zoom. There is a default for each camera, and it can be changed for a single interval. For the sound, several tracks can be heard together, each with its own gain, which means its volume.

Finally, the result can be previewed and exported, and the project is saved with all its decisions. Every one of these points belongs to the required version.
-->

---

<!-- @slide Scope limits -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

<!-- @set-align left -->

# What comes later, and what does not

### Optional extensions

- Automatic synchronization
- Several videos on screen
- Mute, fades, other audio effects
- Face tracking without identification
- Subtitles
- Social-media presets

***

<!-- @set-align left -->

### Outside the project

- Intros and outros
- Motion graphics and visual effects
- Replacing a professional editing suite
- Commercial distribution

<!-- @gap 2 -->

<!-- @callout info -->
> Extensions start only when **all required features** work.

<!-- Speaker notes
A clear scope also says what is not included.

On the left are the optional extensions named in the assignment. The most interesting one for me is automatic synchronization, where the application would suggest an offset by comparing the sound of two recordings. It is an idea for later. The user would always confirm the suggestion.

On the right are things this project will not do. It is a focused podcast editor, not a replacement for a professional editing program.

I will only start an extension when the complete required version works.
-->

---

<!-- @slide Offset model -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

<!-- @set-align left -->

# One formula aligns every file

<!-- @scale 82% -->
### **source time = project time − offset**

- **Source time:** position in one file
- **Project time:** shared clock of the conversation
- **Output time:** position in the finished episode

***

### Example: Camera B

| Step | Time |
| :--- | ---: |
| Project playhead | **10.0 s** |
| Subtract the offset | **−3.2 s** |
| Read Camera B at | **6.8 s** |

**Positive offset:** the file starts later.

**Negative offset:** it started earlier.

<!-- Speaker notes
To describe this behaviour precisely, I use three kinds of time.

Source time is the position inside one file. Project time is the shared clock of the original conversation. Output time is the position in the finished episode, after the cuts.

One formula connects a file to the project: source time equals project time minus offset. If the playhead is at ten seconds and Camera B has an offset of 3.2 seconds, the application reads Camera B at 6.8 seconds.

Microphone B started early, so its offset is negative. Ten minus minus 1.4 gives 11.4 seconds.

The user does not have to calculate this. They only move the recording until it fits.
-->

---

<!-- @slide Journey 1 -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

<!-- @set-align left -->

# Journey 1 · Import and align

1. **Log in** and create a project.
2. **Import** cameras and microphones.
3. **Assign** each file to a participant.
4. **Align** the files at a clap or flash.
5. **Check** by playing them together.

**Result:** all files share one timeline.

***

### Project after alignment

| Person | Files | Offset |
| :--- | :--- | ---: |
| **Host** | Camera A | 0.0 s |
| | Mic A | +0.8 s |
| **Guest** | Camera B | +3.2 s |
| | Mic B | −1.4 s |

Alignment is **manual**. Every offset can be corrected later.

<!-- Speaker notes
The first journey prepares the project.

The user logs in, creates a project and imports the recordings. The application inspects each file and shows which video and audio tracks it contains. If a file is damaged or not supported, it is rejected with a reason, and the other files are still imported.

Next, the user assigns each file to a person. Here, the host has Camera A and Microphone A, and the guest has Camera B and Microphone B.

Then comes the alignment. The user looks for a moment that all recordings share, for example a clap, and moves each file until this moment is at the same place. They can play the files together to check the result.

This manual method is part of the required version, and offsets can always be corrected.
-->

---

<!-- @slide Global cut -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

# One cut removes time from every track

```mermaid
block-beta
  columns 36
  b1["Project"]:6 b2["0 to 12 s"]:12 b3["removed"]:6 b4["18 to 30 s"]:12
  b5["Output"]:6 b6["0 to 12 s"]:12 b7["12 to 24 s"]:12 space:6
  classDef camA fill:#2DD4BF,stroke:#2DD4BF,color:#0B1220
  classDef camB fill:#A78BFA,stroke:#A78BFA,color:#0B1220
  classDef micA fill:#FCD34D,stroke:#FCD34D,color:#0B1220
  classDef micB fill:#F9A8D4,stroke:#F9A8D4,color:#0B1220
  classDef cut fill:#3F1D2B,stroke:#FB7185,color:#FECDD3
  classDef box fill:#1E293B,stroke:#64748B,color:#F1F5F9
  classDef key fill:#134E4A,stroke:#2DD4BF,color:#F0FDFA
  class b1,b5 box
  class b2,b4 camA
  class b3 cut
  class b6,b7 key
```

<!-- @gap 1 -->

<!-- @columns 3 3 -->

### **30 − 6 = 24 s**

The episode is six seconds shorter.

<!-- @col-break -->

### **20 s → 14 s**

The same moment has a new output time.

<!-- @col-break -->

### **[12, 18)**

Second 12 is removed. Second 18 stays.

<!-- @columns -->

<!-- @gap 1 -->

**Overlapping cuts are merged,** so nothing is subtracted twice.

<!-- Speaker notes
Suppose the guest makes a mistake between second 12 and second 18. The editor removes this part once, and the cut applies to every camera and microphone together.

The original conversation was 30 seconds long. After the cut, the episode is 24 seconds long. The moment that was at second 20 now appears at second 14. That is the difference between project time and output time.

The notation in the last column means that the start is included and the end is not. So second 12 is removed, and second 18 stays. If two cuts overlap, they are merged first.

The recordings still contain these six seconds. If the editor changes their mind, they remove the cut and everything is back.
-->

---

<!-- @slide Journey 2 -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

# Journey 2 · Choose picture and sound

*Concept of the planned timeline, not a screenshot*

```mermaid
block-beta
  columns 72
  b1["Picture"]:12 b2["Camera A"]:24 b3["cut"]:12 b4["Camera B"]:12 b5["Camera A"]:12
  b6["Framing"]:12 b7["default"]:24 b8["cut"]:12 b9["zoom 1.2×"]:12 b10["default"]:12
  b11["Mic A"]:12 space:2 b12["0 dB"]:22 b13["cut"]:12 b14["0 dB"]:24
  b15["Mic B"]:12 b16["not selected"]:12 b17["−3 dB"]:12 b18["cut"]:12 b19["−3 dB"]:24
  classDef camA fill:#2DD4BF,stroke:#2DD4BF,color:#0B1220
  classDef camB fill:#A78BFA,stroke:#A78BFA,color:#0B1220
  classDef micA fill:#FCD34D,stroke:#FCD34D,color:#0B1220
  classDef micB fill:#F9A8D4,stroke:#F9A8D4,color:#0B1220
  classDef cut fill:#3F1D2B,stroke:#FB7185,color:#FECDD3
  classDef box fill:#1E293B,stroke:#64748B,color:#F1F5F9
  classDef key fill:#134E4A,stroke:#2DD4BF,color:#F0FDFA
  class b1,b6,b7,b10,b11,b15,b16 box
  class b2,b5 camA
  class b4,b9 camB
  class b12,b14 micA
  class b17,b19 micB
  class b3,b8,b13,b18 cut
```

<!-- @gap 1 -->

<!-- @columns 3 4 -->

### One camera

Exactly one is visible at every kept moment.

<!-- @col-break -->

### Many voices

Several tracks can play together, each with its own gain.

<!-- @col-break -->

### Independent

A person can be heard without being visible.

<!-- @columns -->

<!-- Speaker notes
In the second journey, the user edits the episode. This is a concept of the timeline, not a screenshot.

The first row shows which camera is visible. We start with Camera A, then comes the cut, then Camera B, then Camera A again. Changing the camera never changes the clock.

The second row is the framing. Each camera has a default pan and zoom. For one interval, the user zooms in a little on Camera B.

The last two rows are the microphones. Both can be heard at the same time, and Microphone B is a little quieter. Microphone A begins slightly later, because its recording started at 0.8 seconds. Before that, it has nothing to play.

Picture and sound are separate choices. We can watch the guest listening while the host is speaking.
-->

---

<!-- @slide Validation -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

<!-- @set-align left -->

# Problems are explained, never hidden

- A video needs **one camera** at every kept moment.
- Selected files must **cover the time**.
- Missing or damaged files are **named**.
- Nothing is repaired **silently**.

**Unfinished projects can be saved.** Only the affected export is blocked.

***

### Example: missing camera

| Project time | Camera | Status |
| :--- | :---: | :--- |
| 0–12 s | A | Valid |
| 12–18 s | — | Cut |
| 18–24 s | B | Valid |
| 24–30 s | None | **Error** |

**No camera between 00:24 and 00:30.** Choose a camera for this interval.

<!-- Speaker notes
Real projects are often unfinished, so the application needs clear rules for that.

In this example, the user has not chosen a camera for the last six seconds. The application could quietly pick one, but then the final video would contain a decision that nobody made.

Instead, it names the exact interval and says what to do. The message at the bottom right is an example.

The user can still save the project and preview it. Only the video export is blocked. A voice-only export would still be possible, because it does not need a camera.

The same principle applies to a missing file: the application names it, keeps all decisions, and lets the user find the file again.
-->

---

<!-- @slide Journey 3 -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient right zinc-950 -> teal-950 -->
<!-- @layout AB -->

<!-- @set-align left -->

# Journey 3 · Preview and export

1. **Preview** the episode, with cuts skipped.
2. **Correct** whatever does not fit.
3. **Export** a video or voice-only audio.
4. The application **checks** the project first.
5. It **renders** on the user’s computer.

***

### If something goes wrong

| Situation | Behavior |
| :--- | :--- |
| Project has an error | Explain it, do not start |
| Rendering fails | Show the reason, create no final file |
| User cancels | Stop, keep the project |
| File already exists | Ask before replacing it |

<!-- Speaker notes
In the third journey, the user checks the result and exports it.

The preview plays the edited composition. It skips the cuts and uses the chosen cameras, sound and framing. The user can switch between editing and preview as often as they like.

For the export, there are two choices: a complete video, or voice-only audio with the same cuts and the same mix. The application checks the project first and then renders it on the user's own computer.

The right side shows what happens if something goes wrong. The most important rule is that a failed export never looks like a finished episode. The user sees the reason, and the project is still there.
-->

---

<!-- @slide Saving and reopening -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

# A saved project keeps every decision

**Original recordings (unchanged)** → **Saved decisions** → **Same episode again**

<!-- @gap 2 -->

<!-- @columns 2 3 -->
<!-- @set-align left -->

### Stored in the project

- Participants and links to their files
- Offsets and cuts
- Camera and audio choices, gain
- Default and changed framing
- Export settings

<!-- @col-break -->

### What the user can rely on

- Recordings are **never modified**
- Edits can always be **changed**
- Reopening restores **every decision**
- A moved file can be **linked again**
- Other users **cannot open** the project

<!-- @columns -->

<!-- Speaker notes
Editing a podcast can take several days, so saving and reopening is an important part of the behaviour.

The project does not contain copies of the recordings. It stores links to the files and all editing decisions: offsets, cuts, cameras, sound, gain and framing.

When the user opens the project again, every decision must be exactly the same as before. If a recording was moved to another folder, the application asks for it and keeps all edits.

A project belongs to the user who created it. Other accounts in the application cannot open it.

How this data is stored technically is part of my second presentation.
-->

---

<!-- @slide Objectives and evaluation -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @slide-gradient down zinc-950 -> teal-950 -->

# How I will know that it works

<!-- @callout question -->
> Can one set of decisions keep the **same meaning** in the saved project, the preview and the final episode?

<!-- @set-scale 85% -->

| Objective | Test with a known answer |
| :--- | :--- |
| **Aligned** | A flash and a clap stay together |
| **Correct cuts** | 30 s with a 6 s cut gives 24 s |
| **Correct choices** | Camera labels and test tones appear as selected |
| **Reliable saving** | All decisions are identical after reopening |
| **Clear errors** | Missing files and failed exports are explained |
| **Easy to use** | People complete an episode without help |

<!-- Speaker notes
The goal is a working desktop application for the complete path, from import to export. The central question is whether one set of decisions can keep the same meaning everywhere.

To evaluate this, I will create my own test recordings, with flashes, claps, camera labels and test tones at known times. Then I know the correct answer before the application runs.

For example, a 30-second project with a six-second cut must become 24 seconds long. After reopening, every decision must be identical. I will also test failures on purpose, and I want a few people to try the application.

None of these tests has been done yet. The next step is the technical design, which I explain in my second presentation. Thank you for your attention.
-->
