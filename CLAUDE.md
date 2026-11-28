# Dexed Accessible

A fork of asb2m10/dexed, the DX7 FM synth plugin. The long-term goal is VoiceOver and screen
reader accessibility for the plugin UI. 

Dexed is a multi-platform, multi-format FM synth plugin modeled on the Yamaha DX7, built on
JUCE. It supports VST3, AU, CLAP, and Standalone. The synthesis engine is a C++ port of
Google's music-synthesizer-for-android, called msfa, which stays under the Apache 2.0 license
instead of the project's GPLv3, specifically so it can be shared across projects. Do not
relicense or restructure `Source/msfa`.

## Remotes

- `origin` is `https://github.com/jhomme/dexedAccessible.git`, this fork.
- `upstream` is `https://github.com/asb2m10/dexed.git`, the original project.

This fork does not track upstream going forward.

## Branches

- `master` is the same as the original was when we forked it.
- `fix/parameter-registration-crash`, a bug fix branch, opened as a PR upstream. See
  docs/log.md, 2026-10-02 through 2026-10-10 entries, for how that work happened, and the
  2026-10-31 entry for how the PR was later closed.
- `accessibility`, where the accessibility work happens, now the only actively developed
  branch. It has the crash fix work merged in directly, so it never depended on upstream
  accepting that PR.

## Build

Submodules must be initialized before the first build:
```
git submodule update --init --recursive
```

Configure and build with CMake, out of source, in a build directory:
```
mkdir build && cd build
cmake .. -DJUCE_COPY_PLUGIN_AFTER_BUILD=TRUE
cmake --build .
```
Binaries are placed in `build/Source/DexedAccessible_artefacts`.

Useful CMake options:
- `-DBUILD_ID=<id>` sets `DEXED_ID`, used for nightly or release version stamping. CI sets
  this to a date and hash, or to the tag name.
- `-DDEXED_SKIP_VST3=ON` skips building the VST3 target.
- `-DDEXED_NO_ALSA=ON` builds without ALSA, for Linux.
- `--target installer` builds the packaged installer target, the same one CI uses, instead of
  just the plugin.

On Linux, missing headers usually mean missing dev packages. See JUCE's own list, in
`libs/JUCE/docs/Linux Dependencies.md`, for which package covers which JUCE module. CI
installs `libasound2-dev`, `libx11-dev`, `libxcomposite-dev`, `libxcursor-dev`,
`libxext-dev`, `libxinerama-dev`, `libxrandr-dev`, `libxrender-dev`, `libfreetype6-dev`,
`libfontconfig1-dev`, `ladspa-sdk`, `libglu1-mesa-dev`, `mesa-common-dev`, `xvfb`,
`libjack-dev`, and `libsndfile-dev`. It does not install `libwebkit2gtk-4.1-dev` or
`libcurl4-openssl-dev`: this project builds with `JUCE_WEB_BROWSER=0` and
`JUCE_USE_CURL=0`, so neither is needed. See docs/log.md, 2026-11-10 entry, for why this list
looks the way it does.

There is a small headless regression test suite in `Source/Tests`, built as the `DexedTests`
CMake target. Run it with:
```
cmake --build . --target DexedTests
ctest
```
It covers plumbing level regressions like parameter registration. It does not cover DSP
correctness, UI behavior, or host automation, and it does not touch the editor at all, so it
gives no coverage for accessibility work. Run it after any change touching parameter
registration, sliders, or JUCE API usage, since that is the area that broke last time. For
everything else, including all accessibility changes, validate by building and loading the
plugin or standalone in a DAW or host, using VoiceOver to check the actual behavior.

CI, in `.github/workflows/project-pipeline.yml`, builds Linux, Windows, and macOS in parallel
on every branch push, as a build check only. It only publishes a GitHub release when a
version tag is pushed.

## Architecture

- `Source/msfa` holds the DX7 synthesis engine: oscillators, envelopes, LFO, FM core,
  portamento, tuning. This is the DSP core. It is format agnostic and has no JUCE dependency.
  It is Apache 2.0 licensed, kept separate from the GPLv3 plugin code on purpose.
- `Source/EngineMkI` and `Source/EngineOpl` are alternate synthesis engine backends layered on
  top of msfa, a Mark I emulation and an OPL series engine. `PluginProcessor` selects between
  engines.
- `Source/PluginProcessor` is the JUCE `AudioProcessor`: audio and MIDI I/O, parameter
  handling, sysex handling glue, and it owns a `Dexed` or engine instance per voice
  architecture.
- `Source/PluginEditor`, `GlobalEditor`, `OperatorEditor`, `AlgoDisplay`, `DXComponents`,
  `DXLookNFeel`, and `VUMeter` make up the UI layer, the JUCE components. Roughly: the global
  or voice editor, the per-operator editor, the FM algorithm diagram, and shared custom
  widgets and look and feel.
- `Source/PluginParam` defines plugin parameters and maps DX7 sysex or voice data to JUCE
  `AudioProcessorParameter`s.
- `Source/SysexComm`, `Source/CartManager`, and `Source/ProgramListBox` handle DX7 sysex
  import and export, and cartridge management, a cartridge being a bank of 32 voices. See
  `Documentation/sysex-format.txt` for the wire format.
- `Source/PluginData` holds the built-in factory programs and cartridges.
- `Source/TuningShow` is the microtuning UI, for SCL, KBM, and MTS-ESP, backed by
  `libs/tuning-library` and `libs/MTS-ESP`.
- `Source/ParamDialog` holds in-window parameter dialogs. These used to be separate windows,
  and are now embedded in the main plugin window.

### Libraries, in `libs`, mostly git submodules
- `JUCE` is the app and plugin framework and wrapper, for audio formats and GUI.
- `vst3sdk` provides VST3 format support.
- `clap-juce-extensions` provides CLAP format support via JUCE.
- `tuning-library` and `surgesynthteam_tuningui` provide microtuning, SCL and KBM, support and
  its UI, from Surge Synth Team.
- `MTS-ESP` is the MTS-ESP microtuning client, linked directly into the `Dexed` target in
  `Source/CMakeLists.txt`. It is not yet its own CMake subproject.

### Build graph
The top-level `CMakeLists.txt` pulls in JUCE and `clap-juce-extensions`, then adds the libs,
assets, and Source subdirectories. `assets` builds `DexedResources`, binary data such as UI
images, fonts, and the built-in program zip, via `juce_add_binary_data`.
`Source/CMakeLists.txt` defines the `Dexed` plugin target via `juce_add_plugin`, lists all
sources including msfa, and links JUCE modules, `tuning-library`, `surgesynthteam_tuningui`,
and `DexedResources`.

## Build targets

- This Mac is Apple silicon. Every macOS build must include arm64. Never produce an
  x86_64-only binary.
- Before the first build, read the CMake files. Say which architectures the project builds
  for, and where it installs the app and plugins.
- After every build, run the file command on each built binary and show the output. Stop if
  any binary lacks arm64.
- Before installing a build, list every existing Dexed copy in `/Applications`,
  `/Library/Audio/Plug-Ins`, and `~/Library/Audio/Plug-Ins`, with its architecture. Ask before
  overwriting or deleting any of them.

## Session start

- At the start of a session, read only `bookmark.md` and `docs/Plan.md`. Do not read
  `docs/log.md` unless Jim asks, or a task needs one specific past entry. The log is over
  100 KB, and reading it at start makes every session costly.

## Plan

Current task status lives in docs/Plan.md, not here; don't duplicate it in this file.
Accessibility work proceeds on `accessibility`, the only actively developed branch. Future
fixes and features belong on branches off it. Upstream-bound bug fixes unrelated to
accessibility can still go out as their own PRs off `master`; see docs/log.md, 2026-10-02
through 2026-10-10 and 2026-10-31 entries, for how that went the one time it happened.
Neither kind of upstream PR is ever a gate for anything on `accessibility`.
