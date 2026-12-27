# AudioLib Explorer

<p align="center">
  <img src="resources/icons/AudioLibExplorer.png" width="128" alt="AudioLib Explorer logo">
</p>

**Find the right sound. Shape it. Send it to your session.**

AudioLib Explorer is a free, open-source sound effects (SFX) library browser and manager for sound designers, Foley editors, game audio professionals and post-production workflows. It is a local-first alternative to Soundminer and Soundly, built with Rust, Slint and SQLite FTS5.

The **LucassoundBR fork** builds on the original AudioLib Explorer with a redesigned audition workflow, non-destructive audio fades, reverse playback, source-channel selection and native REAPER integration on Windows.

[Current development branch](https://github.com/LucassoundBR/AudioLib-Explorer/tree/codex/v1.1.3-lucas) · [Download releases](https://github.com/LucassoundBR/AudioLib-Explorer/releases) · [Report an issue](https://github.com/LucassoundBR/AudioLib-Explorer/issues)

> [!IMPORTANT]
> The customized source is currently on the `codex/v1.1.3-lucas` branch, based on AudioLib Explorer 1.1.3. The default `main` branch still contains the older 1.0.1 codebase. Build the development branch to use the fork-specific features below. A prebuilt release of this fork has not yet been published; upstream downloads are not the customized version.

## What makes this fork different?

| Feature | Workflow |
| --- | --- |
| **Default Lucas appearance** | A dedicated audition theme, clearer waveform envelopes and refined transport, pitch, rate, fade and result-list controls. |
| **Waveform editing** | Zoom the waveform, double-click to select the whole sound, or drag to select a region. Use the selection for auditioning and export. |
| **Fade handles** | Drag the left and right handles to apply independent, linear fade-in and fade-out to a whole local sound or selection. Fades are non-destructive and shared by audition and rendered WAV exports. |
| **Reverse** | Reverse local audio without altering the original file. The waveform mirrors while the visual playhead continues from left to right. Reversed regions use the same prepared WAV for drag-and-drop and REAPER insertion. |
| **Source-channel selection** | Choose which source channels to audition and include in the exported WAV. The selection is shared by local playback and export. |
| **Native REAPER send** | Insert a local sound or prepared region at the edit cursor with the toolbar button or the `S` shortcut. Optional Auto-Focus brings REAPER forward after successful insertion. |
| **Audition ergonomics** | Independent pitch and rate controls, gain display, pause/retrigger from the playback cue, and keyboard playback that remains available after interacting with transport controls. |

Local waveform fades, reverse and channel selection are designed to leave source audio untouched. Processed selections are rendered to separate WAV files. Do not treat remote-stream editing as having identical capabilities to local audio.

## Sound library features

- **Search:** SQLite FTS5 indexing, up to 30 independent search tasks, folder and metadata filters, and four search scopes: Main fields, All, Path and Filename. Path search requires a prepared directory index.
- **Formats:** scan and preview WAV/BWF, MP3, AIFF, FLAC, Ogg Vorbis and Ogg FLAC. Opus metadata can be probed separately, but Opus playback is not supported.
- **Metadata:** read embedded BWF `bext`, iXML, INFO, ID3, XMP and Soundminer `SMED` metadata; maintain annotations, tags, favorites and library records. Rescanning retains user annotations.
- **Audition:** waveform and spectral views, zoom, streaming decode, device-rate resampling, independent pitch and playback rate, and playback through WASAPI (optional ASIO) on Windows or CoreAudio on Apple Silicon macOS.
- **Library management:** incremental scanning, backup and restore, integrity checks, repair moved files, batch annotations, JSONL/CSV exchange and vendor metadata import from CSV, TSV, TXT, XLS and XLSX with preview, match confirmation and rollback.
- **Drag and drop:** export selected audio regions as WAV files for use in a DAW.
- **Local or remote libraries:** work directly on a local database, or connect to a library server on a LAN or a properly secured public domain. In remote mode, searches use a local read-only snapshot and audio can be cached or read on demand.
- **CLI:** `AudioLibCli` provides scanning, searching, library management and structured output for scripting.

## Screenshots

The images below are retained from the original project to illustrate the library and metadata workflow. They are not screenshots of the fork's latest audition theme.

![Audio library search, keyword tags and waveform](resources/screenshot-main.png)

![Sound details and embedded cover artwork](resources/screenshot-artwork.png)

## Quick start

1. Build the current development branch using the instructions below, or check the [fork's releases](https://github.com/LucassoundBR/AudioLib-Explorer/releases) for packages when available.
2. Extract the portable Windows package and launch `Start-AudioLibExplorer.cmd` or `AudioLibExplorer.exe`.
3. Create or open a library database, add a folder containing your sounds, and scan it.
4. Use the search bar and filters to find audio. Select a result to inspect its metadata and waveform, and press Space to audition it.
5. Select the part you want, apply fades or reverse as needed, and drag the prepared WAV to your DAW or use **Send to REAPER**.

Settings, caches and library data normally live in `%LOCALAPPDATA%\AudioLibExplorer\v1` on Windows and `~/Library/Application Support/AudioLibExplorer/v1` on macOS. Set `AUDIOLIB_DATA_DIR` to choose a separate data directory. Keep a backup of your database before upgrading across library-format versions.

## Send to REAPER (Windows)

1. In AudioLib Explorer, choose **Settings → Export REAPER extension**.
2. Close REAPER, then copy `reaper_audiolib_bridge.dll` into the `UserPlugins` directory inside REAPER's resource folder. Reopen REAPER.
3. Keep one REAPER instance open, select exactly one destination track, and place the edit cursor.
4. Select a sound in AudioLib Explorer, then press **S** or click **Send to REAPER**. A selected region is sent using its prepared WAV. For a server sound, select a region and wait for preparation.
5. Enable **Auto-Focus** if you want REAPER to come forward after a successful insertion.

The native extension uses REAPER's plug-in API. An insertion is grouped into one undo step and preserves the edit cursor. AudioLib retains rendered files referenced by REAPER; the DAW's media-copy preferences determine whether the project keeps its own copy. If an insertion cannot be confirmed, check the project before attempting it again.

[REAPER integration guide](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/doc/Rust_Reaper_Integration.md) · [Waveform fade design and validation](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/doc/Rust_Waveform_Fade_Design.md)

## AI-assisted keyword search

Describe a sound in plain language and let the desktop app turn the description into verified English keyword searches for the current library, scope and filters. This is keyword and metadata search, not audio-content recognition.

- **Offline reference:** a built-in UCS-based keyword lexicon works without a network connection, account or API key.
- **Optional model provider:** configure your own supported endpoint, model and API key. Provider billing is separate from AudioLib Explorer.
- **Search layers:** distinguish the main sound from potentially useful components, such as impacts or debris. Candidate keywords are checked against library results before being offered as search tasks.
- **Privacy:** the model receives the description, selected prompt and a bounded reference excerpt. Audio files, file paths and library metadata are not sent unless included manually in the prompt. The model cannot execute SQL or write to your library.

See the [AI search documentation](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/doc/Rust_AI_Search.md) for configuration and limits.

## Platforms and build from source

| Component | Supported target |
| --- | --- |
| Desktop client | Windows x64; Apple Silicon macOS (upstream-supported client) |
| REAPER native integration | Windows |
| Library server | Windows x64, macOS arm64, Linux x64; Docker amd64 and arm64 |

The fork's customization work is focused on Windows. Availability of a build target in upstream source does not constitute testing of the fork on that platform.

Clone the active branch:

```sh
git clone --branch codex/v1.1.3-lucas https://github.com/LucassoundBR/AudioLib-Explorer.git
cd AudioLib-Explorer
```

For Windows, install the Rust toolchain specified in `rust-toolchain.toml` (1.97.1 for the current branch) and the MSVC C++ build tools. From PowerShell 7.3 or newer, build and package a portable client without ASIO:

```powershell
./tools/build-release.ps1 -WithoutAsio
./tools/package-portable.ps1 -SkipBuild
```

For an ASIO-enabled build, omit `-WithoutAsio` and follow the ASIO SDK and LLVM/libclang setup in the build documentation. The portable Windows package runs without Python.

Build a server from the appropriate target using the repository's server tooling; configure it with a library database, media roots and authentication before exposing it outside the local machine. For internet access, use TLS and secure credentials rather than exposing an unprotected server.

## Documentation

The following guides refer to the development branch; some inherited technical guides are written in Chinese.

| Topic | Guide |
| --- | --- |
| Windows portable client | [Portable client guide](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/PORTABLE_README.md) |
| Apple Silicon macOS | [macOS guide](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/MACOS_README.md) |
| Search tasks | [Search tasks](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/doc/Rust_Search_Tasks.md) |
| Library management | [Library management](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/doc/Rust_Library_Management.md) |
| Remote libraries | [Remote mode](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/doc/Rust_Remote_Mode.md) |
| Server setup | [Server deployment](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/doc/Server_Deployment.md) |
| HTTP API | [API reference](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/doc/api/README.md) |
| Build and release | [Release pipeline](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/doc/Rust_Release_Pipeline.md) |
| Database compatibility | [Migration and compatibility](https://github.com/LucassoundBR/AudioLib-Explorer/blob/codex/v1.1.3-lucas/doc/api/Library_Migration_Compatibility.md) |

## Credits and license

AudioLib Explorer is a fork of [Freedragonlancer/AudioLib-Explorer](https://github.com/Freedragonlancer/AudioLib-Explorer). Thanks to the original author and upstream contributors for the audio library engine, desktop application, server and continued development. The LucassoundBR fork adds workflow and interface changes for sound design and REAPER.

Distributed under the [GNU General Public License v3.0 only](LICENSE). See [THIRD_PARTY.md](THIRD_PARTY.md) for third-party notices. AudioLib Explorer is not affiliated with Soundminer, Soundly or Cockos REAPER.
