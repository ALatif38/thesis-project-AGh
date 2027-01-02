---
project_outline: "[[00-project/01-project-outline]]"
title: "Multitrack Podcast Video Editor; Technical Specifications"
---

<!-- @slide 01 Title -->
<!-- @contain -->

![Title slide: Multitrack Podcast Video Editor, technical specification and initial implementation proposal. Abdellatif Rabah Gherbi, Neptun AM0MKL. Supervisor Gergely Laborci. Project 2026-LG-01, Presentation 2.](assets/presentation-2/slide-01.svg)

<!-- @note -->
> Hello, my name is Abdellatif Rabah Gherbi, and my project is the Multitrack Podcast Video Editor. My supervisor is Gergely Laborci.
>
> My first presentation described what the application should do. This one explains how I plan to build it: the architecture, the technologies I compared, the timeline model, and how I will test it.
>
> One thing to keep in mind: the project is in the planning stage. Everything I show is a proposed design, not finished software.

---

<!-- @slide 02 Problem -->
<!-- @contain -->

![Four recordings drawn on one time axis. Camera A starts at 0.0 s, Camera B at +3.2 s, Mic A at +0.8 s and Mic B at -1.4 s. A vertical line marks the same spoken word in all four.](assets/presentation-2/slide-02.svg)

<!-- @note -->
> Imagine a host and a guest. Each has a camera and a microphone, so one conversation becomes four files.
>
> Nobody presses record at exactly the same time. Here Camera B starts 3.2 seconds after the shared zero point, and Microphone B starts 1.4 seconds before it. These numbers are only an example, and four sources is not a limit.
>
> The white line is one spoken word. It is at a different timestamp in every file. So if the editor cuts at 10 seconds in each file, it cuts four different moments.
>
> The whole design follows from solving this one problem. First, let me set the scope.

---

<!-- @slide 03 Scope -->
<!-- @contain -->

![Three groups. Required: accounts and projects, import, embedded audio, participants, manual synchronization, cuts, camera choice, audio mixing with gain, pan and zoom with overrides, preview, local MP4 and voice-only export, saving, validation and errors. Optional: automatic synchronization, several videos on screen, fades, face tracking without identification, subtitles and presets. Excluded: intros, motion graphics, commercial distribution.](assets/presentation-2/slide-03.svg)

<!-- @note -->
> On the left is the required scope from the official assignment. A user signs in, creates a project, imports recordings, assigns them to participants, and aligns them. Then they cut, choose cameras, mix audio, adjust the framing, preview, and export.
>
> My first presentation left user accounts out of the first version. The assignment requires them, so they are in the baseline now.
>
> On the right are optional extensions. I will only start those when the required part works. The most interesting one is automatic synchronization, which I will come back to.
>
> The project is a focused podcast editor. It does not try to replace a professional editing suite.
>
> **If asked: Why do you need accounts in a desktop app?**
> The assignment requires them. They tie each project to an owner. They control access inside the app, but they do not encrypt the recordings on the disk.

---

<!-- @slide 04 Architecture -->
<!-- @contain -->

![Architecture diagram. The interface process holds the editor screens and preview player. The main process holds the project service and media jobs. A safe bridge joins them. Both use one timeline core written in plain TypeScript. The main process talks to a SQLite file and to FFprobe and FFmpeg, which only read the recordings.](assets/presentation-2/slide-04.svg)

<!-- @note -->
> The application has two processes. The interface process shows the screens and plays the preview. The main process works with files, the database, and the media tools.
>
> The interface cannot touch the file system directly. It sends a small set of requests over a bridge, and the main process checks every request before acting on it.
>
> The most important box is at the bottom. The timeline core contains all the rules about time, cuts and selections. Both sides use the same code, so preview and export cannot have two different ideas of what a cut means.
>
> It has no interface code and no FFmpeg code inside, so I can test it on its own.
>
> Next, why I chose these technologies.
>
> **If asked: Why not let the interface call FFmpeg directly?**
> That would give the web page access to run programs. Electron's security guide recommends isolating the page and checking the sender of every message.

---

<!-- @slide 05 Desktop framework -->
<!-- @contain -->

![Comparison of Electron and Tauri. Electron ships Chromium, uses TypeScript on Node.js, runs FFmpeg as a child process and is larger. Tauri uses the system web engine, uses Rust, bundles FFmpeg as a sidecar and is smaller. Proposed choice: Electron.](assets/presentation-2/slide-05.svg)

<!-- @note -->
> I compared two frameworks that build desktop apps with web technology.
>
> Tauri makes smaller applications because it uses the web engine already on the computer. That is WebView2 on Windows, but WebKit on macOS and Linux.
>
> Electron brings its own Chromium. The app is larger, but the engine is the same everywhere.
>
> For this project that matters, because the hardest part is playing several media files together. With one engine I have fewer differences to debug. I can also write the whole application in TypeScript.
>
> The larger download is the price, and I think it is acceptable here.
>
> **If asked: Does Electron guarantee the same behaviour everywhere?**
> No. Hardware decoding and drivers still differ, so I will name the platform I tested on.

---

<!-- @slide 06 Media engines -->
<!-- @contain -->

![Comparison of four media approaches. Media elements with Web Audio are the first choice for preview. WebCodecs is the fallback for preview. FFmpeg in WebAssembly is not planned because of memory limits. Native FFmpeg is planned for the final export.](assets/presentation-2/slide-06.svg)

<!-- @note -->
> There are two different jobs here. Preview must react quickly when the user presses play. Export can take longer, but the result must be correct.
>
> For preview I start with the simplest option: normal video elements for the picture, and the Web Audio API to mix voices and set the gain. The risk is that several players drift apart. If my prototype shows that, WebCodecs gives me control over single frames, at the cost of much more code.
>
> FFmpeg also exists as a WebAssembly version for the browser, but memory limits make it a poor fit for long recordings.
>
> For export I plan to use native FFmpeg on the user's computer.
>
> Two tools means a risk of two results. That is why the shared timeline core matters, and why I will compare them in tests.
>
> **If asked: Which formats will you support?**
> I propose MP4, MOV, WAV, MP3 and M4A as the baseline. A file extension does not guarantee the codec inside, so FFprobe checks each file and I will confirm the list with tests.

---

<!-- @slide 07 Time model -->
<!-- @contain -->

![Formula: source time equals project time minus offset. At project time 10.0 s, Camera A is read at 10.0 s, Camera B with offset +3.2 at 6.8 s, Mic A with offset +0.8 at 9.2 s, and Mic B with offset -1.4 at 11.4 s.](assets/presentation-2/slide-07.svg)

<!-- @note -->
> This is the central rule of the project, and it is only one subtraction.
>
> Every source gets one number, its offset. It says where that recording starts on the shared timeline. To find the right position in a file, I take the project time and subtract the offset.
>
> Look at Camera B. The playhead is at 10 seconds and the offset is 3.2. So the application reads Camera B at 6.8 seconds.
>
> Microphone B has a negative offset, because it started recording early. Subtracting minus 1.4 gives 11.4 seconds.
>
> Once every file follows this rule, a cut only needs to be described once.
>
> **If asked: How exact are the numbers?**
> I plan to store time as whole microseconds instead of decimal seconds, so rounding errors do not build up. The final step to a video frame or audio sample needs its own documented rounding rule.

---

<!-- @slide 08 Global cut -->
<!-- @contain -->

![A 30-second project with four tracks. The interval from 12 to 18 seconds is removed from all tracks. The output is 24 seconds long, and project time 20 s becomes output time 14 s.](assets/presentation-2/slide-08.svg)

<!-- @note -->
> Suppose the guest makes a mistake between second 12 and second 18, and the editor wants to remove it.
>
> The cut is stored once, in project time. It applies to every track together, so no camera or microphone can be left behind.
>
> After the cut the episode is 24 seconds long. A moment that was at second 20 now appears at second 14. That is why I keep separate names: project time is the original conversation, and output time is the shorter, edited one.
>
> I write intervals so that the start is included and the end is not. Second 12 is removed, second 18 stays. With that rule, two neighbouring intervals never fight over the same moment.
>
> Nothing is deleted from the recordings. The cut is only a decision.
>
> **If asked: What if two cuts overlap?**
> They are merged first, so the shared part is only subtracted once.

---

<!-- @slide 09 Edit decisions -->
<!-- @contain -->

![Proposed editing view over 30 seconds. Camera A is shown from 0 to 12, Camera B from 18 to 24 with a 1.2 times zoom, and Camera A from 24 to 30. Mic A plays at 0 dB and Mic B at -3 dB, partly together. The interval from 12 to 18 is cut.](assets/presentation-2/slide-09.svg)

<!-- @note -->
> This is a concept of the editing view, not a screenshot. It continues the same example.
>
> The top row says which camera is visible. The second row is the framing. Each camera has a default pan and zoom, and I can override it for one interval, like the zoom on Camera B here.
>
> The two lower rows are the microphones. They can play at the same time, and each has its own gain, meaning its volume. Sound recorded inside a camera file can be used in the same way.
>
> Picture and sound are chosen separately. We can watch the guest listen while we hear the host speak.
>
> All of this is just data: intervals and choices. The next slide shows how I store it.
>
> **If asked: Can mixing make the sound too loud?**
> Yes, adding voices can cause clipping. FFmpeg's mixing filter lowers its inputs by default, so I need one written mixing rule that preview and export both follow.

---

<!-- @slide 10 Data model -->
<!-- @contain -->

![Data model. A user owns many projects, and each project holds one versioned JSON edit document inside a SQLite database. The document contains participants, sources, offsets, cuts, camera choices, audio choices with gain, and framing. Recordings are referenced, segments are calculated, and saves are transactions.](assets/presentation-2/slide-10.svg)

<!-- @note -->
> There are three main things to store: users, projects, and the editing decisions.
>
> I propose SQLite, a small database that lives in one local file and needs no server. Passwords are stored only as a hash, never as plain text.
>
> The editing decisions form one JSON document inside the project record. It is always loaded and saved as a whole, so one document is simpler than many small tables. A version number lets a newer application open an older project.
>
> This is the only official copy. A JSON file on its own would also work for one project, but accounts and ownership need a database anyway, and two official copies could disagree.
>
> The recordings stay where they are. The project only remembers where to find them.
>
> **If asked: Why not separate tables for cuts and selections?**
> It is possible, and better if I needed to search across projects. Here one project is always opened as a whole, so the simpler option is enough.

---

<!-- @slide 11 Validation -->
<!-- @contain -->

![Timeline where the interval from 24 to 30 seconds has no camera. The proposed message says: Video export is not possible yet. No camera is selected between 00:24 and 00:30. Choose a camera for this interval. A list shows the checks made before every export.](assets/presentation-2/slide-11.svg)

<!-- @note -->
> Real projects are often unfinished, so the application needs a clear way to deal with that.
>
> In this example the editor forgot to choose a camera for the last six seconds. The application could quietly pick one, but then the final video would contain a decision nobody made.
>
> Instead, it names the exact interval, explains what to do, and takes the user there. The project can still be saved, but the video cannot be exported until this is fixed.
>
> The checks depend on the type of output. A voice-only export does not need a camera, so this problem should not block it.
>
> When the project passes these checks, we can play it and export it.
>
> **If asked: Where do the checks run?**
> In the shared timeline core. The interface uses them to show problems early, and the main process runs them again before it renders.

---

<!-- @slide 12 Preview pipeline -->
<!-- @contain -->

![Preview steps for project time 20.0 s: find the moment, which is output 14.0 s; read the decisions, Camera B with Mic A and Mic B; locate each file, Camera B at 16.8 s, Mic A at 19.2 s and Mic B at 21.4 s; then play together. The loop repeats and jumps over cuts.](assets/presentation-2/slide-12.svg)

<!-- @note -->
> Let us follow one moment through the preview. The playhead is at project time 20 seconds.
>
> First the application checks that this moment is not inside a cut. Then it reads the decisions: show Camera B with a small zoom, and play both microphones. Next it uses our formula to find the position in each file. Finally it shows the frame and mixes the voices.
>
> While the preview plays, one part must lead the clock. I propose the audio, because a small jump in the picture is less disturbing than a gap in the sound.
>
> I do not claim that this preview will be exact to the frame. Several players running together is the biggest technical risk in the project, so I test it first.
>
> **If asked: What happens at a cut during playback?**
> Every source has to jump to a new position together. Loading the next position early should help, and the prototype will show whether it is smooth enough.

---

<!-- @slide 13 Export pipeline -->
<!-- @contain -->

![Export steps: snapshot, validate, plan, render to a temporary file, verify with FFprobe, and finish by renaming to the final file. If validation, rendering or verification fails, the application shows the reason, keeps the project and creates no final file.](assets/presentation-2/slide-13.svg)

<!-- @note -->
> Export has six steps. First the application takes a snapshot, so changes made during rendering cannot affect the result. It validates the snapshot and turns it into a plan: a list of the pieces to keep, with exact times for each file.
>
> FFmpeg does not understand podcasts or participants. My application has to translate the decisions into precise instructions.
>
> The result is first written to a temporary file. FFprobe then checks that it can be read, has the expected streams, and has about the right length. Only then does it get its final name.
>
> If something fails, for example because the disk is full, the user sees the reason and the project is untouched. A broken file never looks like a finished episode.
>
> The user can also export only the voices, with the same cuts and the same mix.
>
> **If asked: Will the same project always give an identical file?**
> It should give an equivalent episode. I do not promise identical bytes, because encoder versions and hardware can differ.

---

<!-- @slide 14 Synchronization assistant -->
<!-- @contain -->

![Illustration of automatic synchronization. The same sounds appear 3.2 seconds earlier in the Camera B file. A match curve has its best peak at +3.2 s. Steps: compare, suggest, confirm. It can fail with noise, repeated sounds, little shared audio or clock drift.](assets/presentation-2/slide-14.svg)

<!-- @note -->
> The user can always align recordings by hand, for example with a clap. This slide shows an extension that could save time.
>
> Both cameras hear the same room, so their sound has a similar pattern. The computer slides one over the other and gives each position a score. This is called cross-correlation. The best score tells us the shift, here 3.2 seconds.
>
> The curves are drawn to explain the idea. They are not measured results.
>
> It can go wrong. If the same sound repeats, there may be several good matches. So the application also shows how confident it is, and the user decides.
>
> Before any extension, though, I need to test the biggest risks.
>
> **If asked: Is this artificial intelligence?**
> No, it is a classic signal processing method. It compares two signals mathematically and needs no training.

---

<!-- @slide 15 Prototypes and risks -->
<!-- @contain -->

![Three planned prototypes. One: preview in sync, judged by the measured gap between a flash and its clap. Two: FFmpeg cut and mix, judged by a 24-second file with claps at the calculated times. Three: long recordings, judged by the change in offset from start to end. Each has a fallback. None has been built yet.](assets/presentation-2/slide-15.svg)

<!-- @note -->
> Before building the full application, I want three small experiments. Each one answers a question that could change the design.
>
> The first is synchronized preview, my highest risk. I will measure the gap between a visible flash and its clap. If it is too large, I first try smaller video copies, and then WebCodecs.
>
> The second checks that FFmpeg can produce our example: 30 seconds in, 24 seconds out, with every clap where the formula says.
>
> The third looks at long recordings. Two devices never run at exactly the same speed, so files that match at the start may not match an hour later. One offset per file cannot fix that, so I need to know how large the effect is.
>
> I have not built these yet, so I have no results to report.
>
> **If asked: How much error is acceptable?**
> I will set a limit before I measure, using published guidance on audio and video synchronization, so that I do not choose a number that fits my result.

---

<!-- @slide 16 Testing -->
<!-- @contain -->

![Table of situations and expected results. Offset +3.2 s at 10.0 s reads Camera B at 6.8 s. Overlapping cuts 12 to 18 and 15 to 20 in a 30-second project give a 22-second output. A missing camera blocks video export but not voice-only. Reopening keeps every decision. A moved recording is asked for. A stopped render leaves no final file.](assets/presentation-2/slide-16.svg)

<!-- @note -->
> How will I know that it works? I use tests where I can calculate the correct answer first.
>
> I will create my own test recordings, with flashes and claps at known times and a different tone for each source. Then I can check that the right camera and the right microphone appear at the right moment.
>
> The second row is a good example. Two cuts overlap: 12 to 18 and 15 to 20. Together they remove 8 seconds, not 11. So a 30-second project must become 22 seconds long.
>
> I also test failures, such as a missing file or a stopped render, because a tool that hides errors is worse than one that stops.
>
> Finally, I want a few people to try it, because correct is not the same as easy to use.
>
> **If asked: Why not test with real podcasts?**
> I will also use realistic recordings that I have permission to use. But only controlled clips tell me the exact right answer.

---

<!-- @slide 17 Plan -->
<!-- @contain -->

![Plan in four stages. Prove: timeline core and three prototypes. Foundation: accounts, storage, import, participants and offsets. Edit and preview: cuts, cameras, mixing, framing, validation, preview. Export and evaluate: MP4 and voice-only export, failure handling, tests. Next step: the timeline core, then the synchronized preview prototype.](assets/presentation-2/slide-17.svg)

<!-- @note -->
> The order of work follows the risk. I start with the timeline core and the three prototypes, because a mistake there would affect everything built on top.
>
> Then comes the foundation: accounts, projects, import, and manual alignment. After that, editing and preview. Export and the full evaluation come last, although the FFmpeg prototype will have tested the main idea much earlier.
>
> Each stage ends with something I can demonstrate, so my supervisor and I can see clearly whether it is done.
>
> Automatic synchronization is not in these four stages. It starts only when the required work is complete.
>
> My next step is to write and test the timeline core.
>
> **If asked: What do you drop if time runs short?**
> The optional extensions first. Required features stay, but I can keep them simple, for example a plain interface and one tested operating system.

---

<!-- @slide 18 Close -->
<!-- @contain -->

![Closing slide: one set of decisions, from the first cut to the final episode. One clock, one core, no hidden choices. Thank you for your attention.](assets/presentation-2/slide-18.svg)

<!-- @note -->
> To summarise: independent recordings have different clocks, and my design connects them with one simple formula.
>
> All editing decisions are stored once. The same tested core interprets them for the preview and for the export. When something is missing, the application says so instead of guessing.
>
> The question I want to answer in this project is whether such a model can keep everything consistent, from saving a project, through preview, to the final file. The prototypes and tests I described are how I will find out.
>
> Thank you for watching.
