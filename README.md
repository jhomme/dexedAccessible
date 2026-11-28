DexedAccessible:  an accessible fork of the original Dexed FM Plugin Synth
=======================

For information about the original, please see 
https://asb2m10.github.io/dexed. 

Downloads are on this repository's [Releases page](
https://github.com/jhomme/dexedAccessible/releases). Each 
release lists separate files for Mac, Windows, and Linux; pick the one matching your system.

For the newest version without digging through past releases, use this link, which always points to whatever release is currently latest: 
https://github.com/jhomme/dexedAccessible/releases/latest

Accessibility was vibe coded using Claude Code and tested by me  on Mac in standalone and Logic Pro using VoiceOver.

Contributions in the form of testing help, documentation help, and code changes are welcome. This repository contains only accessibility changes from the original. Before this release, the original repository went in a different direction with its code, which broke compatibility with this repository. Since this code base was near release, I decided to release and avoid all the changes that would bring it into line with the original project.

Note that because I do not yet have an Apple Developer Certificate, you will have to tell your Mac to allow you to install it in Privacy and Security.

As of this release, Windows and Linux versions have not been tested.

This release fixes the About box showing the literal word "DEVBUILD" instead of a real
version number in locally-built copies, and a related bug: the plugin's own embedded bundle
version had been stuck at 0.2.0 since the November 1 identity rename, so every release from
v0.3.0 through v0.5.0 shipped with the wrong version number baked into the plugin files
themselves, even though the About box text and the release tag were both correct. Both are
now fixed.

The LCD readout, algorithm diagram, and both envelope displays already spoke a real
description to VoiceOver, but none were reachable by Tab, only by VoiceOver's own free
navigation or a shortcut. All four are now in each panel's Tab order, since NVDA on Windows
leans on Tab order more than VoiceOver's rotor does.

New shortcut: Command+/ (Control+/ on Windows) announces just the focused operator's own
place in the algorithm, such as "Operator 2 modulates operator 1," instead of the whole
six-operator description Command+Shift+A already gives.

This release still includes a fix for CLAP hosts, such as Reaper, not applying a value typed
directly into a parameter's field, carried over from earlier releases. That fix has not yet
been confirmed tested in a real CLAP host.

Keyboard shortcuts are listed in [Documentation/Keybindings.md](Documentation/Keybindings.md),
also attached to this release as a separate download. Better documentation overall is a
planned future item.

DexedAccessible  is licensed on the GPL v3. The msfa component (acronym for music synthesizer for android, see msfa
in the source folder) stays on the Apache 2.0 license to be able to collaborate between projects.


