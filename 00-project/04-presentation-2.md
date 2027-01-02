---
project_outline: "[[00-project/01-project-outline]]"
title: "Multitrack Podcast Video Editor: Presentation 2"
text-scale: 68%
h1-scale: 108%
h2-scale: 120%
h3-scale: 100%
table-scale: 98%
---

<!-- @slide Title -->
<!-- @slide-theme slate white slate -->
<!-- @layout AB -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

<!-- @gap 8 -->

<!-- @scale 140% -->
# Multitrack Podcast Video Editor

<!-- @scale 120% -->
Technical specification and initial implementation proposal

<!-- @gap 5 -->

**Abdellatif Rabah Gherbi** · Neptun AM0MKL

Supervisor: Gergely Laborci

Project 2026-LG-01 · Presentation 2

***

<!-- @set-align left -->

<!-- @gap 8 -->

```mermaid
%%{init: {"block": {"padding": 11.3}}}%%
block-beta
  columns 24
  b1["Camera A"]:18 space:6
  space:4 b2["Camera B"]:20
  space:2 b3["Mic A"]:18 space:4
  b4["Mic B"]:22 space:2
  b5["One edited episode"]:24
  classDef camA fill:#6CC5BC,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef camB fill:#AB9DEB,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micA fill:#E0B36A,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micB fill:#DF95B6,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef key fill:#22334A,stroke:#8FB8E8,color:#CFE2F8,rx:7px,ry:7px
  class b1 camA
  class b2 camB
  class b3 micA
  class b4 micB
  class b5 key
```

<!-- Speaker notes
Hello, my name is Abdellatif Rabah Gherbi, and my project is the Multitrack Podcast Video Editor. My supervisor is Gergely Laborci.

My first presentation described what the application should do. This one explains how I plan to build it: the architecture, the technologies I compared, the timeline model, and how I will test it.

One thing to keep in mind: the project is in the planning stage. Everything I show is a proposed design, not finished software.
-->

---

<!-- @slide Problem -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# One conversation, four separate clocks

<!-- @color slate -->
Each device starts at a different moment, so 10 seconds in one file is not 10 seconds in another.

<!-- @color reset -->

<!-- @gap 3 -->

```mermaid
%%{init: {"block": {"padding": 4.3}}}%%
block-beta
  columns 94
  b1["Camera A"]:14 space:7 b2["starts at 0.0 s"]:70 space:3
  b3["Camera B"]:14 space:23 b4["starts at +3.2 s"]:57
  b5["Mic A"]:14 space:11 b6["starts at +0.8 s"]:64 space:5
  b7["Mic B"]:14 b8["starts at −1.4 s"]:78 space:2
  classDef camA fill:#6CC5BC,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef camB fill:#AB9DEB,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micA fill:#E0B36A,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micB fill:#DF95B6,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef lA fill:#0F172A,stroke:#0F172A,color:#6CC5BC
  classDef lB fill:#0F172A,stroke:#0F172A,color:#AB9DEB
  classDef lC fill:#0F172A,stroke:#0F172A,color:#E0B36A
  classDef lD fill:#0F172A,stroke:#0F172A,color:#DF95B6
  class b1 lA
  class b2 camA
  class b3 lB
  class b4 camB
  class b5 lC
  class b6 micA
  class b7 lD
  class b8 micB
```

<!-- @gap 3 -->

**A cut or camera switch has to hit the same moment in every file.**
Otherwise the picture and the voices no longer match in the final episode.

<!-- Speaker notes
Imagine a host and a guest. Each has a camera and a microphone, so one conversation becomes four files.

Nobody presses record at exactly the same time. Here Camera B starts 3.2 seconds after the shared zero point, Microphone A starts 0.8 seconds after it, and Microphone B starts 1.4 seconds before it. These numbers are only an example, and four sources is not a limit.

One spoken word is at a different timestamp in every file. So if the editor cuts at 10 seconds in each file, it cuts four different moments.

The whole design follows from solving this one problem. First, let me set the scope.
-->

---

<!-- @slide Scope -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# What I will build, and what I will not

<!-- @gap 2 -->

<!-- @columns 3 3 -->

### _Required_

- Accounts and projects
- Participants
- Import, with audio inside video
- Manual sync and cuts
- Camera choice, pan and zoom
- Audio mixing with gain
- Interactive preview
- Video and voice-only export
- Saving, validation, clear errors

<!-- @col-break -->

### _Optional, after the baseline_

- Automatic synchronization
- Several videos on screen
- Fades and other audio effects
- Camera and silence suggestions
- Face tracking, no identification
- Subtitles, social media presets

<!-- @col-break -->

### _Not part of the project_

- Intros and outros
- Motion graphics
- Commercial distribution

<!-- @columns -->

<!-- @gap 2 -->

**All media stays on the user’s computer.** Import, preview and rendering run locally.

<!-- Speaker notes
On the left is the required scope from the official assignment. A user signs in, creates a project, imports recordings, assigns them to participants, and aligns them. Then they cut, choose cameras, mix audio, adjust the framing, preview, and export.

One point has changed since I first presented this project. That version left user accounts out. The assignment requires them, so they are now part of the required scope, and I have revised my first presentation to match.

Next to it are optional extensions. Some are named in the assignment, and the editing suggestions are my own idea. I will only start them when the required part works.

The project is a focused podcast editor. It does not try to replace a professional editing suite. Here is how I imagine it on screen.
-->

---

<!-- @slide Interface -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Proposed interface: everything on one screen

<!-- @color slate -->
Design concept, not a screenshot. The playhead is at 20.0 s.

<!-- @color reset -->

```mermaid
%%{init: {"block": {"padding": 2.3}}}%%
block-beta
  columns 93
  b1["People and media"]:20 space:2 b2["Preview"]:45 space:2 b3["Framing, sound, export"]:24
  b4["Host: Camera A"]:20 space:2 b5["Picture from Camera B"]:45 space:2 b6["Pan, zoom 1.2×"]:24
  b7["Host: Mic A"]:20 space:2 b8["Play / Pause"]:45 space:2 b9["Mic A gain: 0 dB"]:24
  b10["Guest: Camera B"]:20 space:2 b11["Project 20.0 s, output 14.0 s"]:45 space:2 b12["Mic B gain: −3 dB"]:24
  b13["Guest: Mic B"]:20 space:2 b14["No errors found"]:45 space:2 b15["Export video / voice"]:24
  b16["Timeline"]:12 b17["0 s"]:6 space:9 b18["6 s"]:6 space:9 b19["12 s"]:6 space:9 b20["18 s"]:6 space:9 b21["24 s"]:6 space:9 b22["30 s"]:6
  b23["Picture"]:15 b24["Camera A"]:30 b25["cut"]:15 b26["Camera B"]:15 b27["Camera A"]:15 space:3
  b28["Mic A"]:15 space:2 b29["0 dB"]:28 b30["cut"]:15 b31["0 dB"]:30 space:3
  b32["Mic B"]:15 space:15 b33["−3 dB"]:15 b34["cut"]:15 b35["−3 dB"]:30 space:3
  classDef camA fill:#6CC5BC,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef camB fill:#AB9DEB,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micA fill:#E0B36A,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micB fill:#DF95B6,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef cut fill:#33272F,stroke:#EC9088,color:#EC9088,stroke-dasharray:6 5,rx:7px,ry:7px
  classDef box fill:#1E293B,stroke:#3B4A5E,color:#E4E9EF,rx:7px,ry:7px
  classDef soft fill:#1E293B,stroke:#0F172A,stroke-width:3px,color:#9DABBA,rx:7px,ry:7px
  classDef key fill:#22334A,stroke:#8FB8E8,color:#CFE2F8,rx:7px,ry:7px
  classDef head fill:#0F172A,stroke:#0F172A,color:#9DABBA
  classDef lab fill:#0F172A,stroke:#0F172A,color:#E4E9EF
  classDef lA fill:#0F172A,stroke:#0F172A,color:#6CC5BC
  classDef lB fill:#0F172A,stroke:#0F172A,color:#AB9DEB
  classDef lC fill:#0F172A,stroke:#0F172A,color:#E0B36A
  classDef lD fill:#0F172A,stroke:#0F172A,color:#DF95B6
  classDef ok fill:#1F3A33,stroke:#83CBA2,color:#A9DDBF,rx:7px,ry:7px
  class b1,b2,b3,b16,b17,b18,b19,b20,b21,b22 head
  class b4 lA
  class b5,b26 camB
  class b6,b9,b12 box
  class b7,b28 lC
  class b8,b11 soft
  class b10 lB
  class b13,b32 lD
  class b14 ok
  class b15 key
  class b23 lab
  class b24,b27 camA
  class b25,b30,b34 cut
  class b29,b31 micA
  class b33,b35 micB
```

<!-- @gap 1 -->

**The timeline is the centre of the work.** Media, preview and controls all follow the same playhead.

<!-- Speaker notes
This is a design concept that I drew for this presentation. It is not a screenshot, because the application does not exist yet.

On the left are the participants and their recordings. The preview is in the middle. On the right are the controls for the current moment: the framing of the visible camera and the gain of each microphone, and the export.

The timeline is at the bottom. It shows which camera is visible, which microphones are heard, and which part is cut out.

The playhead is at 20 seconds of project time. Six seconds were removed before it, so this moment will appear at 14 seconds in the finished episode. The interface shows both times, so the user always knows which one they are looking at.

I will use this same 30-second example in the rest of the presentation. Now let us look at what is behind the screen.
-->

---

<!-- @slide Architecture -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Architecture: one core that both sides share

<!-- @gap 3 -->

```mermaid
%%{init: {"block": {"padding": 5.6}}}%%
block-beta
  columns 40
  b1["Interface process"]:10 space:5 b2["Main process"]:10 space:5 b3["On the computer"]:10
  b4["Editor screens"]:10 b5["safe bridge"]:5 b6["Project service"]:10 space:5 b7["SQLite file"]:10
  b8["Preview player"]:10 b9["safe bridge"]:5 b10["Media jobs"]:10 space:5 b11["FFprobe, FFmpeg"]:10
  b12["Timeline core, shared by both processes"]:25 space:5 b13["Recordings, only read"]:10
  b6 --> b7
  b10 --> b11
  classDef box fill:#1E293B,stroke:#3B4A5E,color:#E4E9EF,rx:7px,ry:7px
  classDef key fill:#22334A,stroke:#8FB8E8,color:#CFE2F8,rx:7px,ry:7px
  classDef head fill:#0F172A,stroke:#0F172A,color:#9DABBA
  class b1,b2,b3,b5,b9 head
  class b4,b6,b7,b8,b10,b11,b13 box
  class b12 key
```

<!-- @gap 3 -->

<!-- @columns 3 3 -->

### _Safe bridge_

The interface gets no direct file access. It sends a small set of requests, and the main process checks each one.

<!-- @col-break -->

### _Timeline core_

Holds the rules for offsets, cuts, selections, gain, framing and validation. Plain TypeScript, with no interface or FFmpeg code inside.

<!-- @col-break -->

### _Recordings_

FFprobe and FFmpeg run as separate programs. The design uses the originals only as input. Checksum tests will confirm this.

<!-- @columns -->

<!-- Speaker notes
The application has two main parts. The interface process shows the screens and plays the preview. The main process works with files, the database, and the media tools.

The interface has no direct access to the file system. It sends a small set of requests over a bridge, and the main process checks every request before acting on it.

The most important box is at the bottom. The timeline core contains the rules about time, cuts and selections. Both sides use the same code, so preview and export start from the same decisions. That removes one cause of differences. It does not remove all of them, because decoding and playback timing can still differ.

The core has no interface code and no FFmpeg code inside, so I can test it on its own.

Next, why I chose these technologies.
-->

---

<!-- @slide Desktop framework -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Desktop framework: Electron over Tauri

<!-- @gap 1 -->

| | Electron | Tauri |
| :--- | :--- | :--- |
| **Web engine** | Chromium, in a version shipped with the app | The system’s own: WebView2, WKWebView or WebKitGTK |
| **Backend language** | TypeScript on Node.js | Rust |
| **Running FFmpeg** | Child process from Node.js | Bundled as a sidecar program |
| **App size** | Larger, because Chromium is included | Smaller, because the system engine is reused |

<!-- @gap 1 -->

### _Proposed choice: Electron_

The preview depends on how the browser engine plays media. One known version removes one cause of differences between computers, but hardware decoding can still differ.

<!-- Speaker notes
I compared two frameworks that build desktop apps with web technology.

Tauri makes smaller applications because it uses the web engine already on the computer. That is WebView2 on Windows, but WebKit on macOS and Linux.

Electron ships its own Chromium. The app is larger, but I know exactly which engine version every user has.

For this project that matters, because the hardest part is playing several media files together. A known engine leaves me fewer differences to investigate. It does not guarantee identical playback, because video decoding also depends on the hardware and its drivers. I can also write the whole application in TypeScript.

The larger download is the price, and I think it is acceptable here.
-->

---

<!-- @slide Media engines -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Preview and export need different tools

<!-- @gap 2 -->

| | Strength | Limitation | Planned role |
| :--- | :--- | :--- | :--- |
| **Media elements and Web Audio** | Simple playback, with mixing and gain | Each video keeps its own clock and can drift | Preview, first choice |
| **WebCodecs** | Control over single frames | Reading MP4 files needs an extra library | Preview, if the first choice is too inaccurate |
| **FFmpeg in WebAssembly** | FFmpeg inside the browser engine | Slower encoding, and limited memory of its own | Not planned |
| **Native FFmpeg** | Many formats, depending on the build | Must be packaged for each system | Final export |

<!-- @gap 2 -->

**Preview has to react quickly. Export has to be right.** Both read the same edit decisions. Whether they match closely enough is something I will measure.

<!-- Speaker notes
There are two different jobs here. Preview must react quickly when the user presses play. Export can take longer, but the result must be accurate.

For preview I start with the simplest option: normal video elements for the picture, and the Web Audio API to mix voices and set the gain. The risk is that several players drift apart. If my prototype shows that, WebCodecs gives me control over single frames, at the cost of much more code.

FFmpeg also exists as a WebAssembly version for the browser. Large files are not ruled out, but according to its documentation encoding is several times slower than native, and its own memory is limited. For long episodes I prefer the native program.

For export I plan to use native FFmpeg on the user's computer.

Two tools means a risk of two results. That is why the shared timeline core matters, and why I will compare them in tests.

This comparison is based on documentation. I have not measured these options myself yet.
-->

---

<!-- @slide Media formats -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Media formats: proposed first, supported after testing

<!-- @gap 2 -->

| | Container | Codecs | Status |
| :--- | :--- | :--- | :--- |
| **Video input** | MP4, MOV | H.264 with AAC or PCM sound | Proposed |
| **Audio input** | WAV, MP3, M4A | PCM, MP3, AAC | Proposed |
| **Sound inside a video** | Same as video input | Each audio stream can be chosen on its own | Proposed |
| **Video output** | MP4 | H.264 at 1920 × 1080, AAC at 48 kHz stereo | Proposed |
| **Voice-only output** | WAV | 24-bit PCM at 48 kHz stereo | Proposed |

<!-- @gap 2 -->

<!-- @columns 3 3 -->

### _Can it be imported?_

FFprobe must read the file and FFmpeg must decode it. The file extension alone proves nothing.

<!-- @col-break -->

### _Can it be previewed?_

The browser engine must play it too. If not, a preview copy is needed.

<!-- @col-break -->

### _Tested so far: none_

A format is called supported only after import, preview and export tests.

<!-- @columns -->

<!-- Speaker notes
Which files can the application use? These are the formats I propose to test first.

For video, that is MP4 and MOV with H.264 pictures and AAC or PCM sound. For audio, it is WAV, MP3 and M4A. Sound recorded inside a camera file is treated like any other audio track.

The video output is an MP4 in full HD with one constant frame rate. The voice-only output is a WAV file, so the voices are stored without another lossy compression step.

Please notice the last column. Everything here is proposed. Nothing is tested yet. A file extension does not tell me which codec is inside, so FFprobe inspects every file at import.

There are also two different questions. FFmpeg may be able to read a file that the browser engine cannot play. Then the application needs a smaller copy for the preview.

I will call a format supported only when import, preview and export have all passed.
-->

---

<!-- @slide Time model -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# One formula connects every file to the timeline

<!-- @gap 3 -->

## _source time = project time − offset_

<!-- @gap 3 -->

| With the playhead at project time 10.0 s | Offset | Calculation | Position in the file |
| :--- | ---: | ---: | ---: |
| **Camera A** | 0.0 s | 10.0 − 0.0 | **10.0 s** |
| **Camera B** | +3.2 s | 10.0 − 3.2 | **6.8 s** |
| **Mic A** | +0.8 s | 10.0 − 0.8 | **9.2 s** |
| **Mic B** | −1.4 s | 10.0 + 1.4 | **11.4 s** |

<!-- @gap 3 -->

A positive offset means the recording starts later. A negative one means it started before zero.

<!-- Speaker notes
This is the central rule of the project, and it is only one subtraction.

Every source gets one number, its offset. It says where that recording starts on the shared timeline. To find the right position in a file, I take the project time and subtract the offset.

Look at Camera B. The playhead is at 10 seconds and the offset is 3.2. So the application reads Camera B at 6.8 seconds.

Microphone B has a negative offset, because it started recording early. Subtracting minus 1.4 gives 11.4 seconds.

Once every file follows this rule, a cut only needs to be described once. But where does the offset come from?
-->

---

<!-- @slide Manual synchronization -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Manual synchronization: line up one shared sound

<!-- @color slate -->
One clap, recorded by both cameras

<!-- @color reset -->

```mermaid
%%{init: {"block": {"padding": 9.3}}}%%
block-beta
  columns 45
  b1["Camera A"]:8 b2["reference"]:25 b3["clap"]:3 b4["at 10.0 s"]:9
  b5["Camera B"]:8 b6["before, offset 0"]:17 b7["clap"]:3 b8["at 6.8 s"]:17
  b9["Camera B"]:8 space:8 b10["after, offset +3.2 s"]:17 b11["clap"]:3 b12["at 10.0 s"]:9
  classDef camA fill:#6CC5BC,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef camB fill:#AB9DEB,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef key fill:#22334A,stroke:#8FB8E8,color:#CFE2F8,rx:7px,ry:7px
  classDef lA fill:#0F172A,stroke:#0F172A,color:#6CC5BC
  classDef lB fill:#0F172A,stroke:#0F172A,color:#AB9DEB
  class b1 lA
  class b2,b4 camA
  class b3,b7,b11 key
  class b5,b9 lB
  class b6,b8,b10,b12 camB
```

<!-- @gap 2 -->

## _offset = 10.0 − 6.8 = +3.2 s_

<!-- @gap 2 -->

<!-- @columns 3 3 -->

### _1. Choose a reference_

One recording stays in place. The user finds a clap or another sound that both devices recorded.

<!-- @col-break -->

### _2. Move the other one_

The user drags it until the claps line up, or enters the offset as a number. Waveforms are an optional aid, planned later.

<!-- @col-break -->

### _3. Listen and confirm_

Both play together. The user corrects the offset if needed and keeps it only when it sounds right.

<!-- @columns -->

<!-- Speaker notes
The offset comes from the user. This manual method is the required one, and it must work without any automatic help.

The user first chooses a reference recording that stays in place, here Camera A. Then they look for a sound that both devices recorded. A clap at the beginning is ideal, because it is short and easy to find.

In Camera A the clap is at 10 seconds. In Camera B the same clap is at 6.8 seconds. So Camera B has to move by 3.2 seconds, and that is its offset. It is the same formula as before, solved for the offset.

The user can drag the recording or type the number. As a later enhancement, I would like to show waveforms, because a clap is a clear peak and easier to find by eye. The required method works without them.

At the end the user plays both recordings together and corrects the offset if something sounds wrong. The user makes the decision, not the application.
-->

---

<!-- @slide Global cut -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# One cut shortens every track together

<!-- @color slate -->
Removing 12 s to 18 s from a 30-second conversation

<!-- @color reset -->

```mermaid
%%{init: {"block": {"padding": 4.2}}}%%
block-beta
  columns 93
  b1["Project"]:12 b2["0 s"]:6 space:9 b3["6 s"]:6 space:9 b4["12 s"]:6 space:9 b5["18 s"]:6 space:9 b6["24 s"]:6 space:9 b7["30 s"]:6
  b8["Camera A"]:15 b9["0 to 12 s"]:30 b10["removed"]:15 b11["18 to 30 s"]:30 space:3
  b12["Camera B"]:15 space:8 b13["3.2 to 12 s"]:22 b14["removed"]:15 b15["18 to 30 s"]:30 space:3
  b16["Mic A"]:15 space:2 b17["0.8 to 12 s"]:28 b18["removed"]:15 b19["18 to 30 s"]:30 space:3
  b20["Mic B"]:15 b21["0 to 12 s"]:30 b22["removed"]:15 b23["18 to 30 s"]:30 space:3
  b24["Output"]:15 b25["0 to 12 s"]:30 b26["12 to 24 s"]:30 space:18
  classDef camA fill:#6CC5BC,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef camB fill:#AB9DEB,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micA fill:#E0B36A,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micB fill:#DF95B6,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef cut fill:#33272F,stroke:#EC9088,color:#EC9088,stroke-dasharray:6 5,rx:7px,ry:7px
  classDef key fill:#22334A,stroke:#8FB8E8,color:#CFE2F8,rx:7px,ry:7px
  classDef head fill:#0F172A,stroke:#0F172A,color:#9DABBA
  classDef lab fill:#0F172A,stroke:#0F172A,color:#E4E9EF
  classDef lA fill:#0F172A,stroke:#0F172A,color:#6CC5BC
  classDef lB fill:#0F172A,stroke:#0F172A,color:#AB9DEB
  classDef lC fill:#0F172A,stroke:#0F172A,color:#E0B36A
  classDef lD fill:#0F172A,stroke:#0F172A,color:#DF95B6
  class b1,b2,b3,b4,b5,b6,b7 head
  class b8 lA
  class b9,b11 camA
  class b10,b14,b18,b22 cut
  class b12 lB
  class b13,b15 camB
  class b16 lC
  class b17,b19 micA
  class b20 lD
  class b21,b23 micB
  class b24 lab
  class b25,b26 key
```

<!-- @gap 2 -->

<!-- @columns 3 3 -->

### _30 − 6 = 24 s_

The episode is six seconds shorter.

<!-- @col-break -->

### _20 s becomes 14 s_

The same moment has a new time in the output.

<!-- @col-break -->

### _Files stay the same_

The cut applies to all tracks, but no recording is changed.

<!-- @columns -->

<!-- Speaker notes
Now that the files are aligned, we can edit. Suppose the guest makes a mistake between second 12 and second 18, and the editor wants to remove it.

The cut is stored once, in project time, and it applies to every track.

You can also see that Camera B and Microphone A begin a little later, because of their offsets. The cut does not change that.

After the cut the episode is 24 seconds long. A moment that was at second 20 now appears at second 14. That is why I keep separate names: project time is the original conversation, and output time is the shorter, edited one.

I write intervals so that the start is included and the end is not. Second 12 is removed, second 18 stays. With that rule, two neighbouring intervals never claim the same moment.

Nothing is deleted from the recordings. The cut is only a decision.
-->

---

<!-- @slide Edit decisions -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# An edit is a list of decisions on the timeline

<!-- @color slate -->
The decisions behind the editing view, in the same 30-second example

<!-- @color reset -->

```mermaid
%%{init: {"block": {"padding": 4.2}}}%%
block-beta
  columns 93
  space:12 b1["0 s"]:6 space:9 b2["6 s"]:6 space:9 b3["12 s"]:6 space:9 b4["18 s"]:6 space:9 b5["24 s"]:6 space:9 b6["30 s"]:6
  b7["Picture"]:15 b8["Camera A"]:30 b9["cut"]:15 b10["Camera B"]:15 b11["Camera A"]:15 space:3
  b12["Framing"]:15 b13["default"]:30 b14["cut"]:15 b15["zoom 1.2×"]:15 b16["default"]:15 space:3
  b17["Mic A"]:15 space:2 b18["0 dB, from 0.8 s"]:28 b19["cut"]:15 b20["0 dB"]:30 space:3
  b21["Mic B"]:15 space:15 b22["−3 dB"]:15 b23["cut"]:15 b24["−3 dB"]:30 space:3
  classDef camA fill:#6CC5BC,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef camB fill:#AB9DEB,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micA fill:#E0B36A,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micB fill:#DF95B6,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef cut fill:#33272F,stroke:#EC9088,color:#EC9088,stroke-dasharray:6 5,rx:7px,ry:7px
  classDef box fill:#1E293B,stroke:#3B4A5E,color:#E4E9EF,rx:7px,ry:7px
  classDef soft fill:#1E293B,stroke:#0F172A,stroke-width:3px,color:#9DABBA,rx:7px,ry:7px
  classDef head fill:#0F172A,stroke:#0F172A,color:#9DABBA
  classDef lab fill:#0F172A,stroke:#0F172A,color:#E4E9EF
  classDef lC fill:#0F172A,stroke:#0F172A,color:#E0B36A
  classDef lD fill:#0F172A,stroke:#0F172A,color:#DF95B6
  class b1,b2,b3,b4,b5,b6 head
  class b7,b12 lab
  class b8,b11 camA
  class b9,b14,b19,b23 cut
  class b10 camB
  class b13,b16 soft
  class b15 box
  class b17 lC
  class b18,b20 micA
  class b21 lD
  class b22,b24 micB
```

<!-- @gap 2 -->

<!-- @columns 3 3 -->

### _Picture_

A video needs exactly one camera at every moment that is kept

<!-- @col-break -->

### _Sound_

Any number of voices together, each with its own gain

<!-- @col-break -->

### _Independent_

A person can be heard without being on screen

<!-- @columns -->

<!-- Speaker notes
This continues the same example and shows the decisions behind the editing view.

The top row says which camera is visible. The second row is the framing. Each camera has a default pan and zoom, and I can override it for one interval, like the zoom on Camera B here.

The two lower rows are the microphones. They can play at the same time, and each has its own gain, meaning its volume. Microphone A starts at 0.8 seconds, because that is when its recording begins. The first moment of this example is therefore silent. That is allowed, but the application shows a warning.

Sound recorded inside a camera file can be used in the same way. If several loud voices add up to more than the output can hold, the sum is limited and the user sees a clipping warning. The application does not change the volume by itself.

Picture and sound are chosen separately. We can watch the guest listen while we hear the host speak.

All of this is just data: intervals and choices. The next slide shows how I store it.
-->

---

<!-- @slide Data model -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# The project is stored once, in one place

<!-- @gap 2 -->

```mermaid
%%{init: {"block": {"padding": 6.2}}}%%
block-beta
  columns 40
  b1["User"]:9 space:2 b2["Project"]:11 space:2 b3["Edit document, versioned JSON"]:16
  b4["login name"]:9 space:2 b5["name and owner"]:11 space:2 b6["participants, sources, offsets, cuts"]:16
  b7["password hash"]:9 space:2 b8["created, modified"]:11 space:2 b9["selections, gain, framing, export"]:16
  b1 --> b2
  b2 --> b3
  classDef box fill:#1E293B,stroke:#3B4A5E,color:#E4E9EF,rx:7px,ry:7px
  classDef key fill:#22334A,stroke:#8FB8E8,color:#CFE2F8,rx:7px,ry:7px
  classDef head fill:#0F172A,stroke:#0F172A,color:#9DABBA
  class b1,b2 box
  class b3 key
  class b4,b5,b6,b7,b8,b9 head
```

<!-- @gap 1 -->

A user can own many projects. Each project holds one edit document. All three live in one SQLite database.

<!-- @gap 2 -->

<!-- @columns 3 3 -->

### _Files are referenced_

The project keeps the path and a fingerprint of each recording. If a file was moved, the user can link it again. If it was deleted, the project cannot bring it back.

<!-- @col-break -->

### _Segments are calculated_

The kept pieces and their output times are worked out from the decisions, never saved as a second copy.

<!-- @col-break -->

### _Saves are all or nothing_

Each save is one SQLite transaction, designed to keep the old or the new version after a crash. I will test this by stopping the app during a save.

<!-- @columns -->

<!-- Speaker notes
There are three main things to store: users, projects, and the editing decisions.

I propose SQLite, a small database that lives in one local file and needs no server. Passwords are stored only as a hash, never as plain text.

The editing decisions form one JSON document inside the project record. It is always loaded and saved as a whole, so one document is simpler than many small tables. A version number lets a newer application recognize and open an older project.

SQLite transactions are designed so that an interrupted save leaves either the old version or the new one. I will check this by stopping the application during a save. It protects against a crash, but it does not replace a backup if the disk itself fails.

The recordings stay where they are. The project remembers the path and a fingerprint, so it can recognize a file that was moved. If a recording was deleted, the decisions are kept, but the application cannot restore the file.
-->

---

<!-- @slide Validation -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Problems are shown before rendering starts

<!-- @color slate -->
Proposed behaviour when a camera choice is missing

<!-- @color reset -->

```mermaid
%%{init: {"block": {"padding": 4.2}}}%%
block-beta
  columns 93
  space:12 b1["0 s"]:6 space:9 b2["6 s"]:6 space:9 b3["12 s"]:6 space:9 b4["18 s"]:6 space:9 b5["24 s"]:6 space:9 b6["30 s"]:6
  b7["Picture"]:15 b8["Camera A"]:30 b9["cut"]:15 b10["Camera B"]:15 b11["no camera"]:15 space:3
  classDef camA fill:#6CC5BC,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef camB fill:#AB9DEB,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef cut fill:#33272F,stroke:#EC9088,color:#EC9088,stroke-dasharray:6 5,rx:7px,ry:7px
  classDef soft fill:#1E293B,stroke:#0F172A,stroke-width:3px,color:#9DABBA,rx:7px,ry:7px
  classDef head fill:#0F172A,stroke:#0F172A,color:#9DABBA
  classDef lab fill:#0F172A,stroke:#0F172A,color:#E4E9EF
  class b1,b2,b3,b4,b5,b6 head
  class b7 lab
  class b8 camA
  class b9 soft
  class b10 camB
  class b11 cut
```

<!-- @gap 2 -->

<!-- @callout danger -->
> ### Video export is not possible yet
> No camera is selected between 00:24 and 00:30. Choose a camera for this interval.

<!-- @gap 2 -->

<!-- @columns 3 3 -->

### _Checked before export_

- One camera per kept moment
- Files cover the chosen time
- Intervals end after they start

<!-- @col-break -->

### _Also checked_

- Valid gain and framing values
- Used recordings can be read

<!-- @col-break -->

### _What still works_

The unfinished project can be saved and previewed. Voice-only export ignores cameras, but audio problems would block it.

<!-- @columns -->

<!-- Speaker notes
Real projects are often unfinished, so the application needs a clear way to deal with that.

In this example the editor forgot to choose a camera for the last six seconds. The application could quietly pick one, but then the final video would contain a decision nobody made.

Instead, it names the exact interval, explains what to do, and takes the user there. The project can still be saved, but the video cannot be exported until this is fixed.

The checks run in three steps. First, is the saved project itself usable? Then, is the edit complete at every kept moment? Last, can this output be created from these files at this destination? Only then are the pieces rendered.

The checks also depend on the type of output. Voice-only export ignores camera and framing problems, so this one does not block it. It still has its own checks. A missing microphone recording that is used in the episode, for example, would block it.

When the project has no errors, we can export it. First, let us look at how the preview plays it.
-->

---

<!-- @slide Preview pipeline -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Preview: from playhead to picture and sound

<!-- @color slate -->
Worked example with the playhead at project time 20.0 s

<!-- @color reset -->

```mermaid
%%{init: {"block": {"padding": 3.2}}}%%
block-beta
  columns 46
  b1["1. Find the moment"]:10 space:2 b2["2. Read decisions"]:10 space:2 b3["3. Locate each file"]:10 space:2 b4["4. Play together"]:10
  b5["outside the cut"]:10 space:2 b6["Camera B, zoom 1.2×"]:10 space:2 b7["Camera B at 16.8 s"]:10 space:2 b8["show the frame"]:10
  b9["output 14.0 s"]:10 space:2 b10["Mic A, 0 dB"]:10 space:2 b11["Mic A at 19.2 s"]:10 space:2 b12["mix the voices"]:10
  space:12 b13["Mic B, −3 dB"]:10 space:2 b14["Mic B at 21.4 s"]:10 space:12
  b1 --> b2
  b2 --> b3
  b3 --> b4
  classDef camB fill:#AB9DEB,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micA fill:#E0B36A,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micB fill:#DF95B6,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef box fill:#1E293B,stroke:#3B4A5E,color:#E4E9EF,rx:7px,ry:7px
  classDef head fill:#0F172A,stroke:#0F172A,color:#9DABBA
  class b1,b2,b3,b4 box
  class b5,b8,b9,b12 head
  class b6,b7 camB
  class b10,b11 micA
  class b13,b14 micB
```

<!-- @gap 1 -->

These steps repeat while playing, and playback jumps over cuts.

<!-- @gap 2 -->

<!-- @columns 3 3 -->

### _Sound leads the clock_

Proposed, because gaps in sound are easy to notice. The picture is corrected to follow, but not promised to be exact to the frame.

<!-- @col-break -->

### _Smaller copies if needed_

Large videos may be previewed from reduced copies. Export still uses the originals.

<!-- @col-break -->

### _An open question_

How closely several players stay together is not known yet. The first prototype will measure it.

<!-- @columns -->

<!-- Speaker notes
Let us follow one moment through the preview. The playhead is at project time 20 seconds.

First the application checks that this moment is not inside a cut. Then it reads the decisions: show Camera B with a small zoom, and play both microphones. Next it uses our formula to find the position in each file. Finally it shows the frame and mixes the voices.

While the preview plays, one part must lead the clock. I propose the audio, because a gap in the sound is usually more disturbing than a small correction in the picture.

I do not claim that this preview will be exact to the frame. Using the same decisions as the export does not guarantee the same playback timing. Several players running together is the biggest technical risk in the project, so I test it first.
-->

---

<!-- @slide Export pipeline -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Export: nothing is called finished until it is checked

<!-- @gap 2 -->

```mermaid
%%{init: {"block": {"padding": 6.8}}}%%
block-beta
  columns 52
  b1["Snapshot"]:7 space:2 b2["Validate"]:7 space:2 b3["Plan"]:7 space:2 b4["Render"]:7 space:2 b5["Verify"]:7 space:2 b6["Finish"]:7
  b7["If a step fails: show the reason, keep the project, create no new final file"]:52
  b1 --> b2
  b2 --> b3
  b3 --> b4
  b4 --> b5
  b5 --> b6
  classDef box fill:#1E293B,stroke:#3B4A5E,color:#E4E9EF,rx:7px,ry:7px
  classDef ok fill:#1F3A33,stroke:#83CBA2,color:#A9DDBF,rx:7px,ry:7px
  classDef bad fill:#33272F,stroke:#EC9088,color:#EC9088,rx:7px,ry:7px
  class b1,b2,b3,b4,b5 box
  class b6 ok
  class b7 bad
```

<!-- @gap 1 -->

FFmpeg renders to a temporary file. It gets its final name only after FFprobe has checked that it is readable, has the expected streams and about the right length.

<!-- @gap 2 -->

<!-- @columns 3 3 -->

### _What FFmpeg does_

Trims each segment, resets its time, crops and scales, sets gain, mixes, then joins the pieces.

<!-- @col-break -->

### _Limit of the check_

These checks do not decode every frame or prove that the edit is right. Tests with known recordings do that.

<!-- @col-break -->

### _An older episode_

The user is asked before it is replaced, and the swap is the last step. An original recording can never be replaced.

<!-- @columns -->

<!-- Speaker notes
Export has six steps. First the application takes a snapshot, so later edits do not change an export that is already running. It validates the snapshot and turns it into a plan: a list of the pieces to keep, with exact times for each file.

FFmpeg does not understand podcasts or participants. My application has to translate the decisions into precise instructions.

The result is first written to a temporary file. FFprobe then checks that it can be read, has the expected streams, and has about the right length. Only then does it get its final name.

This check has a limit. It shows that the file can be read and has the expected streams and length. It does not decode every frame, and it cannot tell whether every camera change is correct. That is the job of my tests.

If something fails, for example because the disk is full, the user sees the reason. The temporary file is removed and the project is not changed. An older episode is replaced only after the user agrees, and only in the last step. An original recording is never accepted as the destination, even if the user confirms it. I still have to test how the final rename behaves on the operating system I choose.

The user can also export only the voices, with the same cuts and the same mix.
-->

---

<!-- @slide Synchronization assistant -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Optional: let the computer suggest the offset

<!-- @color slate -->
Candidate method: normalized cross-correlation, after manual alignment works. The curve is an illustration.

<!-- @color reset -->

<!-- @gap 2 -->

```mermaid
%%{init: {"xyChart": {"width": 1100, "height": 205, "yAxis": {"showLabel": false, "showTick": false, "showAxisLine": false}, "xAxis": {"labelFontSize": 16, "titleFontSize": 18}, "plotReservedSpacePercent": 60}, "themeVariables": {"xyChart": {"backgroundColor": "#0F172A", "plotColorPalette": "#8FB8E8", "xAxisLabelColor": "#9DABBA", "xAxisTitleColor": "#9DABBA", "xAxisTickColor": "#55657A", "xAxisLineColor": "#55657A", "yAxisTitleColor": "#9DABBA"}}}}%%
xychart-beta
  x-axis "Time lag in seconds. The best match is at +3.2 s." -2 --> 6
  y-axis "Match" 0 --> 1.05
  line [0.1, 0.08, 0.08, 0.09, 0.07, 0.05, 0.04, 0.07, 0.12, 0.17, 0.16, 0.13, 0.11, 0.11, 0.11, 0.11, 0.08, 0.07, 0.1, 0.17, 0.25, 0.29, 0.27, 0.22, 0.19, 0.17, 0.15, 0.11, 0.05, 0.02, 0.04, 0.08, 0.12, 0.12, 0.11, 0.12, 0.14, 0.16, 0.15, 0.1, 0.05, 0.03, 0.05, 0.08, 0.1, 0.09, 0.11, 0.18, 0.31, 0.51, 0.73, 0.9, 0.96, 0.86, 0.65, 0.41, 0.22, 0.12, 0.1, 0.13, 0.17, 0.18, 0.14, 0.1, 0.08, 0.08, 0.09, 0.07, 0.04, 0.04, 0.08, 0.13, 0.17, 0.16, 0.13, 0.11, 0.11, 0.11, 0.09, 0.06, 0.02]
```

<!-- @gap 2 -->

<!-- @columns 3 3 -->

### _Time lag_

One sound is moved over the other. Each position gets a score for how well they match, and the best one suggests the offset.

<!-- @col-break -->

### _Confidence_

The best match is compared with the second best. If they are close, the result is ambiguous and the user aligns by hand.

<!-- @col-break -->

### _Limits_

Noise, repeated sounds and little shared audio can mislead it. One offset also cannot correct clocks that drift apart.

<!-- @columns -->

**The user accepts, corrects or rejects each suggestion.**

<!-- Speaker notes
The user can always align recordings by hand. This slide shows an optional extension that could save time. It is not part of the required work and it is not implemented.

Both cameras hear the same room, so their sound has a similar pattern. The computer slides one sound over the other and gives each position a score. My candidate method is called normalized cross-correlation. Normalized means that a loud recording does not win only because it is loud. The best score tells us the time lag, here 3.2 seconds.

The 3.2 seconds is an example, not a measured result.

It can go wrong. If a sound repeats, two positions may score almost equally well. So the application compares the best match with the second best and shows how confident it is. If the match is weak or unclear, it sends the user back to manual alignment.

It also cannot fix clock drift. If two devices run at slightly different speeds, one offset fits only part of a long recording.
-->

---

<!-- @slide Editing assistance -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Optional: suggestions that save editing time

<!-- @color slate -->
Illustration of the idea. Nothing changes until the user confirms it.

<!-- @color reset -->

```mermaid
%%{init: {"block": {"padding": 8.8}}}%%
block-beta
  columns 18
  b1["Mic A, host"]:3 b2["host active"]:6 b3["quiet"]:4 b4["quiet"]:2 b5["host active"]:3
  b6["Mic B, guest"]:3 b7["quiet"]:6 b8["guest active"]:4 b9["quiet"]:2 b10["quiet"]:3
  b11["Suggestion"]:3 b12["Camera A"]:6 b13["Camera B"]:4 b14["cut pause?"]:2 b15["Camera A"]:3
  classDef camA fill:#6CC5BC,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef camB fill:#AB9DEB,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micA fill:#E0B36A,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef micB fill:#DF95B6,stroke:#0F172A,stroke-width:3px,color:#161D27,rx:7px,ry:7px
  classDef cut fill:#33272F,stroke:#EC9088,color:#EC9088,stroke-dasharray:6 5,rx:7px,ry:7px
  classDef soft fill:#1E293B,stroke:#0F172A,stroke-width:3px,color:#9DABBA,rx:7px,ry:7px
  classDef lab fill:#0F172A,stroke:#0F172A,color:#E4E9EF
  classDef lC fill:#0F172A,stroke:#0F172A,color:#E0B36A
  classDef lD fill:#0F172A,stroke:#0F172A,color:#DF95B6
  class b1 lC
  class b2,b5 micA
  class b3,b4,b7,b9,b10 soft
  class b6 lD
  class b8 micB
  class b11 lab
  class b12,b15 camA
  class b13 camB
  class b14 cut
```

<!-- @gap 3 -->

<!-- @columns 3 3 -->

### _Speaker activity_

The sound level shows activity, not always speech. Voice detection can estimate speech. Neither identifies people.

<!-- @col-break -->

### _Camera changes_

If only the guest seems to speak, the guest’s camera is suggested. A minimum shot length avoids restless switching.

<!-- @col-break -->

### _Long pauses_

Silence is marked as a possible cut. A pause can be meaningful, so the user accepts or rejects each one.

<!-- @columns -->

<!-- Speaker notes
A second optional idea is to help with the editing itself. This picture is only an illustration. It is not output from working software.

Each microphone is already assigned to a person. So if the sound level rises in the guest's microphone, the guest is probably speaking, and the application can suggest the guest's camera. If both speak, or nobody does, the current camera stays.

A minimum shot length keeps the picture from jumping back and forth.

Long pauses can be marked as possible cuts. But a pause can also be important, for example before a serious answer. That is why nothing is removed automatically. The user accepts or rejects every suggestion.

This looks at activity on a microphone. It does not identify anyone by their voice.

Before any extension, though, I need to test the biggest risks.
-->

---

<!-- @slide Prototypes and risks -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Three prototypes test the riskiest parts first

<!-- @gap 2 -->

| | What I will test | What counts as evidence | If it does not work |
| :--- | :--- | :--- | :--- |
| **1. Preview in sync** | Two cameras and two microphones, playing and jumping across a cut | Gap between flash and clap. Target: sound at most 45 ms early or 125 ms late | Smaller preview copies first, then WebCodecs |
| **2. FFmpeg cut and mix** | The 30-second example with cuts, two voices and a zoom | A 24-second file, with each clap at most one frame from its calculated time | Render each segment alone, then join them |
| **3. Long recordings** | One pair of devices recording for a full episode length | Change in offset between a clap at the start and one at the end | State a limit. Drift correction stays future work |

<!-- @gap 2 -->

**None of these has been built yet.** The targets are provisional, and the results can still change the design.

<!-- Speaker notes
Before building the full application, I want three small experiments. Each one answers a question that could change the design.

The first is synchronized preview, my highest risk. I will measure the gap between a visible flash and its clap. My target comes from a recommendation for broadcasting, ITU-R BT.1359. It reports that viewers begin to notice sound that is about 45 milliseconds early or 125 milliseconds late. If the gap is larger, I first try smaller video copies, and then WebCodecs.

The second checks that FFmpeg can produce our example: 30 seconds in, 24 seconds out, with every clap where the formula says.

The third looks at long recordings. Two devices rarely run at exactly the same speed, so files that match at the start may not match an hour later. One offset per file cannot fix that, so I need to know how large the effect is.

I have not built these yet, so I have no results to report.
-->

---

<!-- @slide Testing -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Tests where the right answer is known in advance

<!-- @scale 90% -->
| | Test | Expected result |
| :--- | :--- | :--- |
| **Synchronization** | Offset +3.2 s, playhead at 10.0 s | Camera B is read at 6.8 s |
| **Cuts** | 12 to 18 s and 15 to 20 s, in a 30 s project | Merged into one cut. Output lasts 22 s |
| **Mixing and gain** | A different tone in each microphone | Both tones present, the second 3 dB lower |
| **Framing** | Grid picture with zoom 1.2× | The same area in preview and export |
| **Persistence** | Save, close and reopen | Every decision is the same as before |
| **Missing media** | Recording moved to another folder | Asks for the file. Decisions are kept |
| **Export failure** | FFmpeg stopped during rendering | Error shown. No new final file |
| **Resource usage** | Short and long recordings | Memory and time reported with the hardware |

<!-- @gap 1 -->

**Rounding:** a frame or audio sample belongs to the segment in which it starts. **Length:** at most one output frame off, plus encoder padding. **Status:** proposed rules, and no test has been run yet.

<!-- Speaker notes
How will I know that it works? I use tests where I can calculate the correct answer first.

I will create my own test recordings, with flashes and claps at known times, a different tone for each microphone, and a grid in the picture. Then I can check timing, volume and framing in the finished file.

The second row is a good example. Two cuts overlap: 12 to 18 and 15 to 20. Together they remove 8 seconds, not 11. So a 30-second project must become 22 seconds long.

I also test failures, such as a missing file or a stopped render, because a tool that hides errors is worse than one that stops.

Exact also needs a definition. A video can only change at the start of a frame, so I need one rounding rule for frames and audio samples, and a small tolerance for the length of the file. I count positions from the start of the whole episode, so small rounding errors do not add up from one piece to the next.

For memory and rendering time I set no targets yet, because I have nothing measured to base them on. I will report the numbers together with the computer I used.

Finally, I want a few people to try it, because correct is not the same as easy to use.
-->

---

<!-- @slide Plan -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

# Implementation plan: required features come first

<!-- @gap 3 -->

```mermaid
%%{init: {"block": {"padding": 12}}}%%
block-beta
  columns 48
  b1["Stage 1"]:11 space:1 b2["Stage 2"]:11 space:1 b3["Stage 3"]:11 space:1 b4["Stage 4"]:12
  classDef box fill:#1E293B,stroke:#3B4A5E,color:#E4E9EF,rx:7px,ry:7px
  classDef key fill:#22334A,stroke:#8FB8E8,color:#CFE2F8,rx:7px,ry:7px
  class b1 key
  class b2,b3,b4 box
```

<!-- @columns 4 3 -->

### _Prove_

- Timeline core, its tests
- Three high-risk prototypes

**Done when** the core rules pass and the preview method is decided.

<!-- @col-break -->

### _Foundation_

- Accounts, projects
- Saving and reopening
- Import, participants, offsets

**Done when** an aligned project survives closing and reopening.

<!-- @col-break -->

### _Edit and preview_

- Cuts, cameras, mixing
- Framing, validation, preview

**Done when** the 30-second example can be edited and played.

<!-- @col-break -->

### _Export and evaluate_

- Video and voice-only export
- Failure handling, tests

**Done when** every required feature is checked and the results are reported.

<!-- @columns -->

<!-- @gap 3 -->

**Next step:** write and test the timeline core, then build the synchronized preview prototype.

**Later, optional:** automatic sync and editing suggestions, evaluated separately and only after stage 4.

<!-- Speaker notes
The order of work follows the risk. I start with the timeline core and the three prototypes, because a mistake there would affect everything built on top.

Then comes the foundation: accounts, projects, import, and manual alignment. After that, editing and preview. Export and the full evaluation come last, although the FFmpeg prototype will have tested the main idea much earlier.

Each stage ends with something I can demonstrate, so my supervisor and I can see clearly whether it is done.

The last line is separate on purpose. Automatic synchronization and editing suggestions start only when the required work is complete.

My next step is to write and test the timeline core.
-->

---

<!-- @slide Close -->
<!-- @slide-theme slate white slate -->
<!-- @slide-gradient right slate-900 -> slate-900 -->
<!-- @set-colors sky violet emerald -->
<!-- @set-align left -->

<!-- @gap 5 -->

<!-- @scale 150% -->
# One set of decisions, from the first cut to the final episode

<!-- @gap 4 -->

<!-- @columns 3 3 -->

### _One clock_

Every file is connected to the same timeline by one formula.

<!-- @col-break -->

### _One core_

Preview and export follow the same rules.

<!-- @col-break -->

### _No hidden choices_

The application reports problems and leaves decisions to the editor.

<!-- @columns -->

<!-- @gap 4 -->

**Thank you for your attention**

<!-- Speaker notes
To summarise: independent recordings have different clocks, and my design connects them with one simple formula.

All editing decisions are stored once. The same core interprets them for the preview and for the export. When something is missing, the application says so instead of guessing.

The question I want to answer in this project is whether such a model can keep everything consistent, from saving a project, through preview, to the final file. The prototypes and tests I described are how I will find out.

Thank you for watching.
-->
