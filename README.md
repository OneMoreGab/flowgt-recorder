<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img alt="FlowGT Recorder: record your screen, your face and your voice into one small MP4, about 400 MB per hour, on your own computer." src="docs/readme/banner-light.svg" width="100%"></picture>

<p align="center">
  <img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-3D3F41">
  <img alt="macOS 13+ and Windows 10/11" src="https://img.shields.io/badge/runs%20on-macOS%2013%2B%20·%20Windows%2010%2F11-3D3F41">
  <img alt="Tauri 2, Rust, Svelte 5" src="https://img.shields.io/badge/built%20with-Tauri%202%20·%20Rust%20·%20Svelte%205-3D3F41">
  <img alt="Local first" src="https://img.shields.io/badge/recordings-stay%20local-E2452D">
</p>

## 1 · What it is

**A desktop screen recorder for meetings, interviews and demos: it puts your screen, your camera in a corner and your voice into one MP4 of about 400 MB per hour, and keeps it on your computer.**

Most recorders either make huge files or send everything to a cloud. This one asks you for a size, not a quality slider: 400 MB per hour, and the bitrate follows. It records in small pieces, so a crash or a power cut loses only the last piece, and it joins the pieces into one normal MP4 when you press Stop. The window looks and works like a reel-to-reel tape recorder: knobs for the sources, keys for record, pause and stop.

<img alt="FlowGT Recorder while recording: two tape reels, a Recording badge, 10 seconds on the counter, 1.2 MB written, knobs for screen, camera, microphone and computer audio" src="docs/readme/shot-main.png" width="100%">

<sub>The real interface, rendered in a browser with the app's built-in fake recorder (`src/lib/ipc-mock.ts`), 10 seconds into a recording. Device names and the folder are the fake recorder's demo data.</sub>

## 2 · Architecture

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/architecture-dark.svg"><img alt="Architecture: the main panel, floating bar and tray send commands to the Rust app (recorder.rs, recorder-core, permissions and disk), which starts the capture engine (sck-record on macOS, ffmpeg on Windows, ffmpeg and ffprobe for joining), which writes one MP4 to your disk and, only if you sign in, to Google Drive." src="docs/readme/architecture-light.svg" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-dark.svg"><img alt="One recording: pick sources, count down, record in fragments, pause closes a segment, stop joins segments, keep one MP4." src="docs/readme/flow-light.svg" width="100%"></picture>

## 3 · Screenshots

| Settings: language, theme, folder, file names, shortcuts | Saved: one file with a name you can read |
|---|---|
| <img alt="Settings card on the front panel: Google account, language, theme, output folder, file name template" src="docs/readme/shot-settings.png"> | <img alt="Recording saved: 2026-12-05 1100 Weekly sync.mp4, 8 seconds, 0.9 MB, 1920x1080, with Upload to Google Drive, Show in Finder and Record another" src="docs/readme/shot-saved.png"> |

<p align="center"><img alt="The same panel in the dark theme" src="docs/readme/shot-dark.png" width="70%"><br><sub>Dark theme follows the system. All four pictures: the real Svelte interface with the fake recorder.</sub></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stats-dark.svg"><img alt="149 Rust core tests and 160 interface tests pass. A 30-minute real recording on Windows came out at 387 MB per hour against a budget of 400. Stop to saved file: 250 ms, was 795. Other real recordings: 382, 388 and 292 MB per hour." src="docs/readme/stats-light.svg" width="100%"></picture>

<details><summary><b>Features in full</b></summary>

- **Screen + camera picture-in-picture + audio in one file.** A whole display or one app window; the camera sits in a corner.
- **Picture-in-picture controls.** Four corners, size, square / rounded / circle, mirror on or off, live preview.
- **Pause and resume.** Pause closes the current segment; resume opens a new one.
- **Crash safety.** Fragmented MP4 segments plus a `manifest.json`; the next start offers to finish the file.
- **Size budget instead of a quality slider.** 400 MB per hour by default; **compress to budget** on the saved card if a file came out bigger.
- **1080p or 4K**, 30 fps by default (24 / 60 selectable).
- **Scrolling screenshot.** Scroll a page by hand; the frames are stitched into one tall image.
- **Global shortcuts.** macOS `⌘⇧R` start / stop, `⌘⇧P` pause; Windows `Alt⇧R` / `Alt⇧P` (Ctrl⇧R belongs to Edge and VS Code). `Alt⇧S` scrolling screenshot. Editable in Settings.
- **Tray icon**, **3-2-1 countdown** (0 turns it off), **floating bar** with time, size and stop.
- **Readable file names:** `{date} {time} {name}` → `2026-12-05 1100 Weekly sync.mp4`.
- **Low-disk warning** before and during a recording.
- **Chinese and English**, **light and dark**, every control reachable with Tab.
- **Optional Google Drive.** After you sign in: save to this computer, to Drive, or both. The app asks only for `drive.file`, so it sees only what it created.
- **Chrome extension** in [`chrome-extension/`](chrome-extension/README.md): records a browser tab's sound plus your microphone. It builds and tests on its own.

</details>

## 4 · Install

**See the interface in two minutes** (no Rust, no permissions; a fake recorder answers):

```bash
git clone https://github.com/GabrielPower1969/flowgt-recorder.git
cd flowgt-recorder
npm install
npm run dev            # open http://localhost:1420
npm test               # 160 interface tests
```

**Run the real app on a Mac:**

```bash
brew install ffmpeg
bash scripts/fetch-ffmpeg.sh     # copies your ffmpeg + ffprobe next to the app (development only)
bash scripts/build-helper.sh     # builds the two Swift ScreenCaptureKit helpers
npm run tauri dev                # first start asks for Screen Recording, Camera and Microphone
```

On Windows, use `pwsh scripts/fetch-ffmpeg.ps1` instead of the first two lines, then `npm run tauri dev`. Release builds: `scripts/build-mac.sh`, `scripts/build-mas.sh` (Mac App Store), `scripts/build-store-win.ps1` (MSIX).

<img alt="Terminal: 149 core tests pass, 160 interface tests pass, and the 5-second self test writes a 1920x1080 HEVC file at 913 kbps against a 889 kbps budget" src="docs/readme/terminal.svg" width="100%">

<sub>Run on an Apple M1 Pro on 2026-12-05. The self test feeds ffmpeg a test pattern, a fake camera and a tone, so it needs no permissions.</sub>

| You need | Version | Why |
|---|---|---|
| Node.js + npm | 22 or newer | The Svelte interface, Vite and the Tauri CLI |
| Rust | 1.90 or newer | The app and `recorder-core` |
| Xcode command-line tools | any recent (macOS) | `swift build` for the ScreenCaptureKit helpers |
| ffmpeg + ffprobe | 7 or newer | Joining segments, mixing audio, checking files; the capture engine on Windows |
| macOS 13 Ventura+ or Windows 10/11 | | Windows needs WebView2 and, for the build, the Visual Studio C++ tools |

<details><summary><b>Permissions the system will ask for</b></summary>

**macOS** asks once per permission. The texts come from `src-tauri/Info.plist`.

| Prompt | What macOS shows | Why |
|---|---|---|
| Screen Recording | "FlowGT Recorder records your screen locally. Nothing is uploaded." | To capture the display or a window |
| Camera | "FlowGT Recorder shows your camera as a picture-in-picture in your recordings." | The corner picture and its preview |
| Microphone | "FlowGT Recorder records your voice together with the screen." | Your voice and the level meter |

Screen Recording is switched on in System Settings → Privacy & Security → Screen & System Audio Recording, and takes effect after a restart; the app's dialog takes you there. In development the entry may carry the name of the terminal that started the app; switch on whichever appears.

**Windows:** Settings → Privacy & security → Camera / Microphone must allow desktop apps. Screen capture is not gated.

</details>

<details><summary><b>The 400 MB budget, worked out</b></summary>

```
400 MB per hour  ⇒  400 × 8 ÷ 3600 s ≈ 0.89 Mbps  =  889 kbps in total
audio   96 kbps (one AAC track)
video   889 − 96 = 793 kbps, with a ceiling so a minute of fast motion cannot blow the hour
```

Still slides cost far less than the budget; the ceiling only stops bursts. The code is `src-tauri/crates/core/src/budget.rs`, and its test `four_hundred_mb_one_track_is_the_product_promise` keeps the promise honest.

| Setting | Default | Why |
|---|---|---|
| Resolution | up to 1920 wide (4K selectable) | 793 kbps of HEVC is comfortable at 1080p for screen content |
| Frame rate | 30 fps (24 / 60) | Meetings and slides |
| Video | HEVC in hardware (VideoToolbox, QSV, NVENC, AMF, MF), then H.264 hardware, then software | Hardware respects the bitrate; GPL x264 is never shipped |
| Audio | AAC 96 kbps; mic and computer audio mixed, or two tracks | Two tracks help later transcription |
| Container | fragmented MP4 while recording, `+faststart` after joining | Crash safety |

</details>

## 5 · The architecture in plain words

Think of it as **a reel-to-reel tape recorder in a studio.** You turn knobs and press keys on the front panel. A sound engineer behind the glass does the real work, following a rulebook. The tape machine itself is a separate box, and the tape is cut into short pieces so one bad moment never ruins the whole reel.

| Part | In plain words | Where in the code |
|---|---|---|
| The front panel | The window you see: reels, knobs, keys, the cards for settings and saved files | [`src/routes/Main.svelte`](src/routes/Main.svelte) |
| The intercom | The one list of every message between the panel and the engineer, so both sides agree | [`src/lib/types.ts`](src/lib/types.ts), [`src/lib/ipc.ts`](src/lib/ipc.ts) |
| The engineer | Starts and stops the tape machine, cuts a new piece at each pause, reports time and size | [`src-tauri/src/recorder.rs`](src-tauri/src/recorder.rs) |
| The rulebook | Pure maths with no side effects: the size budget, the exact ffmpeg command, how to rescue pieces after a crash. Tested on any computer | [`src-tauri/crates/core/src/`](src-tauri/crates/core/src/budget.rs) |
| The tape machine (Mac) | A small Swift program that records screen, camera, mic and computer sound on one clock | [`helpers/sck-record/`](helpers/sck-record/README.md) |
| The tape machine (Windows) and the splicer | ffmpeg records on Windows and, on both systems, joins the pieces and mixes the sound | [`src-tauri/src/sidecar.rs`](src-tauri/src/sidecar.rs), [`src-tauri/crates/core/src/command.rs`](src-tauri/crates/core/src/command.rs) |
| The rescue kit | Reads the leftover pieces and their list after a crash and offers to finish the file | [`src-tauri/crates/core/src/recovery.rs`](src-tauri/crates/core/src/recovery.rs) |
| The rehearsal engineer | A fake engineer inside the browser, so the panel can be tested and shown without recording anything | [`src/lib/ipc-mock.ts`](src/lib/ipc-mock.ts) |

**Follow one recording:** you type "Weekly sync" and press the red key on the **front panel**. The request goes over the **intercom** to the **engineer**, who asks the **rulebook** for the bitrate (889 kbps for 400 MB per hour) and the exact command. During the 3-2-1 countdown the **tape machine** opens the screen, camera and microphone, so the file starts the moment the count ends. Every pause closes one piece and every resume starts the next. When you press Stop, the **splicer** joins the pieces without re-encoding, and you get `2026-12-05 1100 Weekly sync.mp4`. If the computer had crashed halfway, the **rescue kit** would have found the pieces on the next start.

**Why it is built this way:**
- **A size, not a quality slider.** People know how much disk they have; they do not know what a bitrate is.
- **Pieces, not one long file.** A crash costs a fragment, not the meeting, and pausing never needs a second recorder.
- **The rulebook has no side effects.** It runs and is tested on any computer, so a Windows bug can be caught on a Mac and the other way round.
- **One capture engine per system.** The Mac path uses Apple's own ScreenCaptureKit for picture and sound on one clock; Windows uses ffmpeg with the GPU's encoder. The panel and the rulebook are shared.

<details><summary><b>Project layout</b></summary>

```
flowgt-recorder/
├── src/                     Svelte 5 interface: routes/ (one file per screen), lib/ (IPC, stores, i18n, components)
├── src-tauri/
│   ├── src/                 the Rust app: recorder, commands, permissions, tray, shortcuts, disk, Drive, scroll capture
│   ├── crates/core/         recorder-core: budget, command, recovery, settings, file names, stitching (pure, tested)
│   ├── tauri.conf.json      windows, security policy, tray, sidecars, bundle
│   └── binaries/            ffmpeg / ffprobe / helpers per target triple (fetched or built, not committed)
├── helpers/                 sck-record and sck-audio: Swift ScreenCaptureKit helpers (macOS)
├── design/                  tokens.css (the "Faceplate" look, used verbatim) and brand/ (icons)
├── scripts/                 fetch-ffmpeg, build-helper, build-mac, build-mas, build-store-win, integration, bench …
├── chrome-extension/        Chrome extension: tab sound + microphone, its own package.json and tests
├── docs/                    architecture, decisions, design, testing, benchmarks, privacy, licences, reports/
└── .github/workflows/ci.yml cargo test + vitest + clippy + svelte-check on macOS and Windows
```

| Read next | What it is |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Modules, pipeline, IPC, the Windows path |
| [`docs/DECISIONS.md`](docs/DECISIONS.md) | Every design decision, numbered, with the reason |
| [`docs/DESIGN.md`](docs/DESIGN.md) | The "Faceplate" look and its tokens |
| [`docs/TESTING.md`](docs/TESTING.md) | What each test layer proves and what it cannot |
| [`docs/BENCH.md`](docs/BENCH.md) | Measured CPU, memory and MB per hour |
| [`docs/PRIVACY.md`](docs/PRIVACY.md) | What stays local, what Drive sees, how to delete |
| [`docs/LICENSES.md`](docs/LICENSES.md) | MIT for the app, LGPL duties for the bundled ffmpeg |
| [`docs/MAC-APP-STORE.md`](docs/MAC-APP-STORE.md), [`docs/WINDOWS-STORE.md`](docs/WINDOWS-STORE.md) | Store builds |
| [`docs/reports/`](docs/reports/) | Numbered reports; the highest number is the latest |

</details>

<details><summary><b>Status and what is not done yet</b></summary>

| Area | State | Evidence |
|---|---|---|
| macOS recording (native ScreenCaptureKit helper) | works on a real Mac: screen, one window, mic, computer audio, pause, stop | `docs/BENCH.md`, `docs/reports/03`, `10` |
| Windows recording (ffmpeg, Intel QSV) | works on real hardware; two 30-minute recordings decoded without error | `docs/BENCH.md`, `docs/reports/02`, `11`, `12` |
| Store builds | Mac App Store and MSIX packages build; not uploaded or signed for release | `docs/reports/06`, `07` |
| Not yet measured | recordings over 30 minutes, sound and picture in step with a real signal, other GPUs, Windows 10 | `docs/BENCH.md` |
| Not yet built | signing and notarisation for direct download, auto-update | — |

</details>

---

<details><summary><b>中文速览</b></summary>

**一句话：** 桌面录屏软件，把屏幕、角落里的摄像头小窗和你的声音录成一个 MP4，一小时约 400 MB，文件只留在你的电脑上（登录 Google 并勾选 Drive 才会上传到你自己的 Drive）。

**怎么装：** 只看界面：`npm install && npm run dev`，打开 http://localhost:1420（内置假录音机，不需要 Rust 和权限）。在 Mac 上跑真的：`brew install ffmpeg`，`bash scripts/fetch-ffmpeg.sh`，`bash scripts/build-helper.sh`，`npm run tauri dev`，第一次会弹三个系统权限。

**架构一句话：** 像录音棚里的开盘录音机：你在面板（Svelte）上拧旋钮、按键；录音师（Rust 的 `recorder.rs`）照规则书（纯逻辑的 `recorder-core`：码率预算、ffmpeg 命令、崩溃恢复）干活；真正的录音机在 Mac 上是 Swift 写的 ScreenCaptureKit 助手，在 Windows 上是 ffmpeg；录音分段写盘，停止时无损拼接，崩溃只丢最后一小段。

</details>

<sub>MIT · © 2026 Gabriel Chen / FlowGT · Christchurch, New Zealand. Release builds bundle ffmpeg and ffprobe under the LGPL v2.1 or later; see [`docs/LICENSES.md`](docs/LICENSES.md). Tauri is MIT / Apache-2.0, Svelte is MIT, Inter and JetBrains Mono are under the SIL Open Font License 1.1.</sub>
