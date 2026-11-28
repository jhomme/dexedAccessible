# Log

## 2026-10-02
Upgraded vendored JUCE to 8.0.15 and fixed the API breaks that came with it. `cfab624`.

## 2026-10-09
Fixed a crash on any slider or control interaction, introduced by the JUCE upgrade.
`6da8345`. Added a headless regression test suite, DexedTests, to catch this kind of break
automatically going forward. `d969d33`, `ea897f9`.

## 2026-10-10
Merged `fix/parameter-registration-crash` into `accessibility` directly, instead of waiting on
upstream pull request 534 to be reviewed. `477cd03`. Recorded as a deviation, since the plan
had assumed we'd follow upstream's normal review process. Removed a temporary ComboBox
accessibility workaround in `Source/DXComponents.h`, since JUCE 8.0.15 now fixes that same bug
internally, making the workaround redundant. `6f99c9b`. Rewrote CLAUDE.md with the fork's
remotes, branches, full architecture, and the real next steps.

## 2026-10-14
Set up the missing docs folder for this project: prd.md, Plan.md, acceptance.md,
deviations.md, log.md, and postMortem.md. They should have existed from the first session but
didn't, so this entry backfills the history from git log and CLAUDE.md rather than starting
from nothing.

Jim tested the crash fix and ComboBox cleanup in Logic, using VoiceOver, in both VST3 and AU.
Both passed. Marked that task done in Plan.md.

Added accessibility handlers for EnvDisplay, PitchEnvDisplay, and LcdDisplay in
Source/DXComponents.h, following the ProgramLabelAH pattern in Source/ProgramListBox.h. Each
one reports a role of label and a title built from its current values: EnvDisplay and
PitchEnvDisplay describe all four rate and level pairs using the same numbering the DX7 manual
uses, and LcdDisplay reports its current message.

Also wired up live announcements. EnvDisplay and PitchEnvDisplay fire a valueChanged
accessibility event, meaning VoiceOver speaks up again without needing to refocus, at the
eight rate and level sliders in OperatorEditor.cpp and GlobalEditor.cpp that already repainted
these displays. LcdDisplay fires the same event from setSystemMsg, and from
GlobalEditor::setParamMessage, which is the function that updates the LCD readout every time
any parameter changes, so that's the big one for accessibility.

One thing to call out: these displays also repaint on a fast timer during playback, to animate
which envelope segment is currently playing. That's a different code path
(OperatorEditor::updateEnvPos and GlobalEditor::updatePitchPos, called from
PluginEditor::timerCallback), and I deliberately left it alone. Firing an announcement on every
timer tick while a note plays would make VoiceOver talk constantly and the plugin unusable
during playback. The announcements only fire where a slider value actually changes.

Built the standalone target and confirmed the binary is arm64. Ran DexedTests, still passing.

Jim tested the EnvDisplay, PitchEnvDisplay, and LcdDisplay changes with VoiceOver, in the
standalone app. Passed. Marked that task done in Plan.md and acceptance.md. Committed and
pushed, `f15bc98`. Still not tested in VST3 or AU inside Logic.

Looked through the upstream repo, asb2m10/dexed, for accessibility related pull requests and
issues, at Jim's request. Found that pull request 449, "238 accessibility," is already merged
and already part of our codebase, since it's the origin of the ProgramLabelAH pattern we've
been following. Found three things upstream hasn't built yet: issue 515, about a cartridge
load button that's hard for a screen reader user to find, and two open, unmerged pull
requests, 181, keeping keyboard focus on the on-screen keyboard while browsing patches, and
409, octave shift buttons. Added these three as a new Future enhancements section in
docs/prd.md, not on Plan.md yet since they're ideas, not committed tasks.

At Jim's request, posted a comment on each of the three upstream items, issue 515 and pull
requests 181 and 409, saying he maintains this fork and intends to fold each one in as he's
able.

## 2026-10-15
Started accessibility work on AlgoDisplay, the algorithm routing diagram in
Source/AlgoDisplay.h and .cpp. Planned the approach with Jim: since the ALGO dial already
announces its own number on focus and on change, the missing piece is the full six operator
breakdown, available on demand rather than spoken automatically, using the help text VoiceOver
reads with VoiceOver plus shift plus H. Confirmed with Jim, using VoiceOver on the portamento
time dial in the parameter dialog, that this plugin's existing tooltip text already reaches
that command correctly.

Before writing the real description, built a small prototype in the ALGO dial's existing value
changed handler in GlobalEditor.cpp, setting its tooltip to a simple "Algorithm n of 32"
string, to test whether the help command reads fresh text each time or only grabs it once.
Jim confirmed with VoiceOver that it updates live, matching whatever number he'd just set, so
the approach is sound. Next: write the real description, using the DX7 engine's own
FmCore::algorithms routing table in Source/msfa/fm_core.h and .cc, so the words can't drift out
of sync with the actual sound.

One surprise along the way: found that portamentoTm, the portamento time dial just mentioned,
has a tooltip but no spoken title, so VoiceOver reports it as unlabeled. Unrelated to this
task, noted as a small separate fix in the plan. Fixed it by adding a setTitle call,
"Portamento Time", alongside this dialog's other accessibility titles in ParamDialog.cpp.

Wrote the real description, AlgoDisplay::describeAlgorithm in AlgoDisplay.cpp, from the DX7
engine's own FmCore::algorithms routing table in Source/msfa/fm_core.h. One wrinkle: that
table is protected, not public, and Source/msfa isn't ours to modify, so added a small,
never instantiated subclass local to AlgoDisplay.cpp that borrows read access to it, rather
than touching the engine file itself. Also found, while working this out, that the table's
array index 0 is operator 6, not operator 1, counting down to index 5 for operator 1, the
reverse of what seemed obvious at first glance. Confirmed this against algorithm 1's known
structure, feedback on operator 6 down to operator 3, operator 2 down to operator 1, before
trusting it for all 32.

Wired the description into the ALGO dial's tooltip, both when the dial itself changes and
whenever OperatorEditor's operator switches change, which already funnels through
GlobalEditor::updateDisplay(). Also added the fix for portamentoTm's missing title, found
earlier.

Built, ran DexedTests, still passing, and confirmed arm64. Jim tested algorithm 1 with
VoiceOver and confirmed the spoken description against the structure worked out ahead of
time: operator 6 has feedback and modulates operator 5, operator 5 modulates operator 4,
operator 4 modulates operator 3, operator 3 is a carrier, operator 2 modulates operator 1,
operator 1 is a carrier. Matched.

Jim also pointed out VoiceOver Utility has its own setting to always speak help tags
automatically. Since this plugin only ever sets the tooltip text and never speaks it itself,
that setting already gives automatic announcement for anyone who wants it, with no code on
our side. Dropped the optional toggle idea from the plan since it's redundant with that.

After that, Jim found the algorithm dial itself had no spoken name, so VoiceOver reported it
as unlabeled. Earlier planning had assumed this dial already announced "algorithm," based on
Jim's recollection, but checking the code in GlobalEditor.cpp showed no setTitle call was ever
added for it, unlike its neighboring controls. Added `algo->setTitle("Algorithm")` next to the
file's other accessibility titles. Built, confirmed arm64, and Jim confirmed with VoiceOver
that it now announces a name. Committed and pushed, `9c0e188`.

Started a walkthrough where Jim tabs through the whole plugin with VoiceOver and calls out
each control that announces no name, one at a time, so we can fix them as we go.

Found the mono or poly switch, `monoMode` in GlobalEditor.cpp, had empty button text and no
title, so VoiceOver just said "button" with nothing else. Added
`monoMode->setTitle("Mono Mode")`. Jim confirmed with VoiceOver.

The next unlabeled button was harder to place. Jim described it as sitting in VoiceOver's
order between the "Global Parameters" group and the "Keyboard keys" group, and said pressing
it seemed to move something to the right of the keyboard, then pressing it again moved it
back, with nothing new appearing on screen. Reading the source code wasn't enough to identify
it, so we used two system tools instead of guessing further: a screenshot of the running app,
which needed Screen Recording permission for the terminal, and a direct query of the
currently focused accessibility element, using the system's own tool for talking to other
apps' interfaces, which needed Accessibility permission too. Jim turned both on. With Jim
parked on the control in VoiceOver, the query reported a plain button with no title, 12 points
wide and 90 points tall, sitting at the right edge of where the on-screen keyboard is drawn.

That size and position matched the on-screen keyboard's own built-in scroll button, which
JUCE, the framework this plugin is built on, adds automatically at each end of the keyboard to
shift the visible range of notes by an octave. JUCE never gives these two buttons a name. They
also show or hide themselves depending on whether there's anything left to scroll to, which
explains why the control seemed to shift position or vanish when pressed. This is in vendored
JUCE code, not something built for this project, so rather than edit the library itself, named
both buttons from our own code in PluginEditor.cpp, right after the keyboard component is set
up: they're always the keyboard's first two child components, in a fixed order, scroll down
first and scroll up second, so they can be reached and named safely from outside. Built,
confirmed arm64, and Jim confirmed with VoiceOver that both ends of the keyboard now announce
a name, "Scroll Keyboard Down an Octave" and "Scroll Keyboard Up an Octave."

Right after that, Jim raised a new finding: using VoiceOver's interact command on the
"Keyboard keys" area itself said "content is empty," which reads like a bug even though the
individual piano keys genuinely have no separate accessible objects behind them, they're only
painted, not real components, and there's no way to play a note from the computer keyboard
either, only mouse, touch, or a real MIDI keyboard. Jim uses a real MIDI keyboard day to day,
so the goal wasn't to make each key its own accessible object, just to stop the group from
sounding broken.

First tried giving the keyboard area an image role instead of a group role, on the idea that
images don't usually offer an interact command. That changed what VoiceOver called it, "image"
instead of implied group, but Jim correctly pushed back that calling a playable keyboard an
image is its own kind of wrong, and it didn't fix the "content is empty" message anyway, which
kept appearing exactly the same. Reading JUCE's own source for how the interact command decides
what a component contains showed why: it only looks inside a component if that component is
explicitly marked as a focus container, the same flag `Source/GlobalEditor.cpp` and
`Source/OperatorEditor.cpp` already set on themselves. The keyboard never had that flag set, so
it reported empty regardless of role or of what children it actually had.

Reverted the image role attempt and instead set that focus container flag on `midiKeyboard` in
`Source/PluginEditor.cpp`, keeping its default group-like role and adding a plain description,
"Shows which notes are playing. Play notes with a MIDI keyboard or the mouse." Built, confirmed
arm64, ran DexedTests, still passing. Jim confirmed with VoiceOver that interacting with the
keyboard area now lists its two scroll buttons by name instead of reporting empty content.

Jim then checked today's whole batch of fixes in Logic. He first tested old VST3 and AU
builds that hadn't been rebuilt since before any of today's work, so understandably none of
it showed up, which was a useful reminder that building the standalone app doesn't also
rebuild the other formats. Built and installed Dexed_VST3 and Dexed_AU, confirmed both arm64.
One thing worth noting: both of those build targets install themselves straight into
~/Library/Audio/Plug-Ins automatically as part of the build, overwriting whatever was there,
before there was a chance to list existing copies and ask first, the way this project's rules
normally call for. Flagged that to Jim as it happened rather than after the fact. With the
freshly built VST3 and AU in place, Jim confirmed all of today's fixes work the same way in
Logic as they did in the standalone app.

Started a new usability task: how VoiceOver's arrow keys step through the DX7's many 0-to-99
parameters, envelope levels and rates, operator output level and fine frequency, keyboard
scaling, LFO settings, and pitch envelope. Before this, every dial moved by 1 per arrow press
no matter the range, so crossing a 0-to-99 dial took up to 99 presses.

Worked out the real mechanics through testing, not just reading code. VoiceOver's own
increase/decrease signal for a focused, interacted-with slider carries no information about
whether Shift is held, confirmed in both JUCE's and Apple's own accessibility code and by web
search; there's no OS-level spec for a Shift-modified step, so any such behavior is something
each app has to build itself. Jim then confirmed by testing that Shift+Up and Shift+Down
already reached the plugin as ordinary key presses, not through that signal, producing
`DXSlider`'s pre-existing ~10% jump, which proved the mechanism needed for a Shift-aware fine
or coarse step already worked in this plugin. Jim also tested Home and End directly: at first
they did nothing. Apple's own VoiceOver documentation says Home and End, with or without the
VoiceOver modifier, are already claimed by VoiceOver itself to move its own cursor to the top
or bottom of the current area, which looked like a hard wall. Added the Home/End handling in
code anyway rather than taking that as final, and Jim confirmed the plain Home and End keys,
without the VoiceOver modifier, do reach the plugin and jump to the minimum and maximum, so
that assumption turned out to be wrong, or at least incomplete, for this situation.

Final behavior, all in `DXSlider::keyPressed` in `Source/DXComponents.h`, no accessibility
handler changes needed since none of this goes through JUCE's accessibility
increment/decrement action, only ordinary key presses:
- Home jumps to the lowest value, End to the highest, on every slider.
- On 0-to-99 sliders only, detected by range rather than by name since a few existing
  variable names are misleading (`s_egv1..4` hold the envelope rate sliders despite the "v"):
  Shift+Right or Shift+Down jump up to the next multiple of 5, clamped at 99; Shift+Left or
  Shift+Up jump down to the previous multiple of 5, clamped at 0.
- Down now acts like Right (value up) and Up acts like Left (value down), on every slider,
  the opposite of JUCE's default pairing. This was a deliberate choice Jim made after testing,
  not a bug fix, so it's called out here in case it looks backwards later.
- Plain Right/Left are unchanged, they already moved by 1.

Went through several rounds of build, test, and adjust with Jim along the way, including one
false alarm where a value jump looked like a logic bug but turned out to be the keyboard's own
repeat rate firing the same key many times while held. Built, confirmed arm64, ran DexedTests,
still passing. Jim confirmed the full final behavior with VoiceOver in the standalone app.

Jim tested the same build in Logic, recreating the Dexed track so it picked up the fresh VST3
and AU. Arrow-key stepping itself works correctly there, same as standalone. But VoiceOver
does not speak a slider's new value after an arrow-key move, in Logic, where it does in the
standalone app. That ended the session with this unresolved, so the arrow-key-stepping code
and its doc updates went into a git stash rather than being committed.

Next session, read through `DXSlider`, the algorithm dial, and JUCE's own `Slider`
accessibility handler to look for a difference, since the algorithm dial already announces
its own value changes in Logic. Found none: both use the exact same `DXSlider` class and the
same built-in JUCE notification path, with no code difference at all. The one real
difference between the algorithm dial and the plain parameter sliders was a spoken name,
`setTitle("Algorithm")`, which the plain sliders don't have. Drafted a plan to give every
plain parameter slider a title as the fix.

Jim corrected that before any code changed: in Logic, the algorithm dial doesn't speak its
value change either, only its name. So the missing-title theory is wrong, and that draft fix
is set aside. Lesson worth keeping: a "same code, different outcome" comparison between two
controls isn't enough on its own if the actual symptom wasn't double-checked on both of them
first. Re-opened `BOOKMARK.md`'s open question rather than guessing at a new cause right
away.

Jim separately asked for the sliders' spoken names to be made clearer and more consistent,
even where that means renaming ones that already have a name. That's useful, but unrelated to
this bug, so it's deferred until after both the keyboard stepping and the Logic speaking
problem are settled.

Brought the stashed arrow-key-stepping code back into the working tree with `git stash pop`,
resuming where the paused session left off. The stash's own draft of `BOOKMARK.md` conflicted
with a later, more complete draft already sitting uncommitted in the working tree, since both
had edited the same section independently. Backed up the working tree's version to the
scratchpad directory first, reverted `BOOKMARK.md` to the last commit so the pop could apply
cleanly, then hand-merged the two drafts plus today's new findings into the current
`BOOKMARK.md` rather than losing either one.

Next step, still not done: with VoiceOver on, in Logic, check whether `LcdDisplay` or an
envelope display still speaks a live update, the way they were confirmed to earlier. That
tells us whether the silence is specific to sliders or affects the whole plugin's live
announcements in that host right now, before digging into JUCE or plugin code any further.

Jim tested the arrow-key stepping work in Logic, in VST3 and AU: it moves sliders correctly
there, same as standalone. Checked that off in docs/Plan.md.

While testing, Jim found a new, separate problem: a slider occasionally speaks its value
twice for one single action. Confirmed with physical arrow and Shift+arrow keys, not the
VoiceOver modifier keys, pressed slowly, one at a time, always waiting for VoiceOver to
finish first. Not every press. Always the exact same number both times.

Read code looking for a cause. Found a real, deterministic one, but only for some sliders:
`OperatorEditor.cpp`'s and `GlobalEditor.cpp`'s `sliderValueChanged` handlers for the
envelope level and rate sliders, and the global pitch envelope sliders, each call
`envDisplay->notifyAccessibleValueChanged()` or `pitchEnvDisplay->notifyAccessibleValueChanged()`
every time the slider moves, on top of the slider's own normal built-in announcement. Two
separate things tell VoiceOver something changed: the slider itself, and the diagram next to
it describing the whole curve. That's a real, fixable bug, worth its own fix later, but it
doesn't explain `detune`, which Jim confirmed also double-speaks, and which has no second
announcement wired to anything in the code.

Checked other possible causes for `detune` and ruled each out by reading code: the
parameter-to-slider sync in `PluginParam.cpp` always uses `dontSendNotification` when writing
a value back to a slider, so it can't be silently re-firing a second announcement; there's
only one registered global keyboard shortcut handler, in `PluginEditor.cpp`, and it only
reacts to Ctrl-held shortcuts and Escape, never plain or Shift-held arrow keys, so it can't
be double-handling the same key press. Found no code path left to blame.

Since nothing in the code visibly fires twice, but the behavior still happens sometimes,
reading more code without being able to watch it happen has little left to offer. Worked out
a plan instead: a small, switchable log, written to a file, of every keyboard and VoiceOver
action `DXSlider` receives and what happened as a result, so the actual sequence of events can
be read back after Jim reproduces the problem. Three things to log, all additions to
`DXSlider` in `Source/DXComponents.h`, none touching vendored JUCE: the raw key event in
`keyPressed`; VoiceOver's own direct value-setting action, by giving `DXSlider` its own
`createAccessibilityHandler()` override, the same pattern already used for `EnvDisplay`,
`PitchEnvDisplay`, and `LcdDisplay`, with a thin copy of JUCE's own value interface that logs
before handing off to the real one; and the actual value-changed notification, by making
`DXSlider` its own `Slider::Listener`, which fires at the exact point JUCE also tells
VoiceOver the value changed. Switched by whether a fixed marker file exists, checked fresh
each time, no rebuild needed to flip it. Saved as a plan, not yet built:
`~/.claude/plans/i-turned-plan-mode-melodic-kahn.md`. Jim wants to build this together next
time rather than have it done while he's away.

2026-10-17: Built the diagnostic logging plan from last time. Added `Source/AxTrace.h`, one
small header with a single `log` function: it does nothing unless a fixed marker file exists
in the system temp folder, and when it does, appends a timestamped line to a fixed log file
in the same folder. Both files live outside the git repo. I create or delete the marker file
myself with a shell command to flip logging on or off, so Jim never has to find it.

Wired three log calls into `DXSlider`, in `Source/DXComponents.h`, matching the plan: the raw
key event, at the top of `keyPressed`; VoiceOver's own direct value-setting action, through a
new `createAccessibilityHandler()` override on `DXSlider`, a small copy of JUCE's own slider
value interface that logs the requested value before handing it to the real `setValue`; and
the actual value-changed notification, using `Slider`'s own `onValueChange` callback rather
than making `DXSlider` a full `Slider::Listener` as originally planned, since `onValueChange`
fires from the exact same place, right before VoiceOver is told, and is one line instead of a
second inherited interface. A purely internal choice, noted here rather than asked about,
since it changes nothing Jim sees, hears, or does.

Built the standalone app. First build came out x86_64 only: the project's own
`CMakeLists.txt` only asks for both architectures when `CMAKE_BUILD_TYPE` is set to
`Release`, which the documented build command in CLAUDE.md doesn't set, so on this machine it
silently defaulted to x86_64 alone. Reconfigured with `-DCMAKE_OSX_ARCHITECTURES=arm64` and
rebuilt; confirmed arm64 with the `file` command. Worth fixing properly later, so a plain
build on this Mac can't quietly produce an unusable binary again; recorded as an open
question below rather than changed on the spot, since it touches the documented build
command. Ran DexedTests, still passing.

Turned logging on and opened the standalone app for Jim to test: a single, slow, deliberate
arrow-key press on `detune`, repeated a few times since the double-speak is occasional,
waiting for VoiceOver to finish each time before pressing again.

Jim came back the next session to retest. Checking the log file first turned up a problem
with the logging switch itself, not with the slider: the marker file a previous session had
created to turn logging on was sitting in the plain, shared `/tmp` folder, but the plugin
framework's actual temp folder on a Mac is different, a subfolder named after the running
program inside the user's own session temp folder, something confirmed by reading the
framework's own source rather than assumed. The marker was never where the app was looking,
so logging had effectively been off the whole time despite appearing to be on. Also owned up
to a mistake in the same stretch: claimed the marker had been turned back on without actually
running the command to do it. Moved the marker and log to the right folder and cleared the
log so the next test would actually capture something.

Jim retested with logging genuinely on this time, pressing plain arrows, Shift+arrows, Home,
and End on four different sliders, `detune`, `opCoarse`, `opFine`, and `algo`. Reading the
resulting log line by line turned up two things. First, every single key press in the log
produced at most one internal value-changed notification, for all four sliders including
`algo`, so the plugin itself isn't firing its own announcement twice at that point. Second,
Shift+arrow produced no response at all, not even a value change, on `detune` and `algo`,
confirmed as intentional: the multiple-of-5 jump in `DXSlider::keyPressed` only runs for
sliders whose range is exactly 0 to 99, and neither of those two qualifies.

Jim reported what he actually heard: double-speak on exactly every other press, across every
combination of plain arrow, Shift+arrow, Home, and End, on `detune`, `opCoarse`, and `opFine`,
but never once on `algo`. That pointed at something structurally different about `algo`
rather than at the key type or the press pattern. Comparing `algo`'s handling in
`GlobalEditor.cpp` against the other three in `OperatorEditor.cpp` found it: `algo`'s
`sliderValueChanged` branch calls `setTooltip` on itself every time its value changes,
refreshing its own description. `detune`, `opCoarse`, and `opFine`'s branches all call a
function that updates a separate frequency readout label elsewhere in the editor, but none of
them ever call `setTooltip` on themselves, before or after this session. Checked every
`setTooltip` call in both files to be sure nothing else was setting one some other way; found
none for those three sliders.

Tested that as the explanation, not just the theory, by giving `detune` the same kind of
self-refresh: added a `setTooltip` call to its `sliderValueChanged` branch in
`OperatorEditor.cpp`, rewriting itself to "Detune: " plus the current number, with a plus
sign added for positive values, every time the value changes. Built the standalone app,
confirmed arm64. Jim retested `detune` alone, same procedure as before, and the double-speak
was gone. `opCoarse` and `opFine` don't have this yet and almost certainly still double-speak,
since nothing about them changed.

## 2026-10-18
Built fresh VST3 and AU, confirmed arm64, overwriting the Oct 15 copies in
`~/Library/Audio/Plug-Ins`, so Jim could test the `detune` fix in Logic. In Logic, VoiceOver
still doesn't speak slider value changes live when moving a slider with arrow keys, the same
silence noted on 2026-10-17. Since nothing speaks at all, there's no way to tell from that
alone whether the every-other-press double-speak is also fixed in Logic.

Jim then tested `LcdDisplay` directly, to see whether the Logic silence is specific to sliders
or wider than that. Found something that narrows it down: the LCD's text does update when a
slider moves with arrow keys, confirmed by checking it afterward, but VoiceOver speaks nothing
in the moment. When Jim instead moves VoiceOver's own cursor with VO+Left or VO+Right onto the
LCD, after the fact, VoiceOver does speak its text, and the same is true moving onto a slider
that way. So the content and the accessible description are both correct in Logic; what's
missing is specifically the live, unprompted announcement that fires on its own when a value
changes, the kind that already works in the standalone app. Points at the live value-changed
accessibility event not reaching VoiceOver in Logic, not at anything wrong with the displays.

Settled a plan with Jim for the every-other-press double-speak: give every slider except
`algo` a tooltip that rebuilds to its name and current value on every change, the same pattern
now used for `detune`. Before writing that fix everywhere, ran a free test using tooltips that
already exist and never update: `sclLeftLevel`, `sclRightLevel`, `sclLvlBrkPt`, and
`sclRateScaling` in `Source/OperatorEditor.cpp`. Jim tested all four with VoiceOver. Three
double-speak, `sclLeftLevel`, `sclLvlBrkPt`, and `sclRateScaling`; one does not,
`sclRightLevel`. `sclLeftLevel` and `sclRightLevel` are set up identically in code, same range,
same dial style, same kind of fixed tooltip, same empty value-changed handler, differing only
in tooltip wording, screen position, and which operator parameter each is wired to, so nothing
in the code explains the difference. This weakens the idea that tooltip content alone is what
matters, and the broad name-and-value tooltip fix was set aside rather than written across all
~36 sliders until the diagnostic log can point at a real cause. Decided, going forward, to
always build with the diagnostic log turned on, so a test like this one isn't done blind.

## 2026-10-19
Rebuilt standalone, VST3, AU, and CLAP, all confirmed arm64. Checked existing copies in
`~/Library/Audio/Plug-Ins` and `/Applications` first and got Jim's go-ahead before the build
could overwrite anything, per this project's rules, though it turned out nothing had actually
changed since the Oct 18 build, so none of the four were overwritten with new content. Missed
checking the CLAP folder beforehand, flagged that to Jim after the fact rather than before.
Ran DexedTests, still passing.

Turned the diagnostic log on for both hosts Jim will test next: the standalone app, using the
same marker location confirmed working before, `$TMPDIR/Dexed/dexed-ax-trace.on`; and Logic,
a location not tried before, `$TMPDIR/Logic Pro/dexed-ax-trace.on`, named after Logic's own
executable since the plugin runs inside Logic's process rather than its own. Worked out the
Logic path by reading JUCE's `File::getSpecialLocation` source for macOS rather than guessing:
it's always `$TMPDIR/<executable name>`. Jim will test both later; still need to check whether
Logic actually wrote to its log file afterward; that confirms or rules out the guess about its
temp folder name.

Jim also asked why BOOKMARK.md had grown so large. Found the cause: its "Where we are"
section was never pruned after a task finished, so every session's detail kept accumulating
on top of the last, duplicating a lot of what already lives here in docs/log.md. Jim asked to
prune it, keeping this log as the full record and BOOKMARK.md as a short, current-state
recap.

## 2026-10-21
Found the standalone app's diagnostic marker and log files gone, the `$TMPDIR/Dexed` folder
was empty, no `.on` file and no `.log` file, even though both were working as of the last
session. Most likely cause: macOS clears that per-user temp folder between runs or reboots.
Recreated the marker file and confirmed logging worked again by having Jim reproduce the
double-speak and reading the fresh log afterward.

That first fresh log, covering `detune`, `opCoarse`, and `opFine`, both by arrow key and by
VoiceOver's own VO+Left/Right gesture, showed exactly one "value changed" line per action,
every time. That's the one line in JUCE's own `Slider.cpp` that tells VoiceOver about a
slider's new value, so this ruled out the plugin firing that notification twice for a single
press.

Jim pointed out VO+Left/Right never double-speaks, only plain arrow keys do, and asked what
else could be competing. Added the same diagnostic logging to `LcdDisplay::setSystemMsg`,
`Source/DXComponents.cpp`, and rebuilt standalone. The next log showed the LCD firing its own
live announcement at the same moment as the slider's, for every single parameter edit, arrow
key or VoiceOver gesture alike. The small LCD text at the bottom of the window updates on
practically every parameter change, and had been separately telling VoiceOver about its own
change this whole time, competing with the slider's own announcement.

Jim separately tested and found the very first arrow-key press on a freshly focused slider
sounds like one voice, and every press after that sounds like two, with the second cutting
off the first. Traced JUCE's `Slider.cpp` to check whether the two input paths, a plain arrow
key and a VoiceOver gesture, differ in our own code. They don't: both end up at the exact
same line, `handleAsyncUpdate()`, which fires the slider's notification exactly once either
way. So the difference in what gets heard isn't in the plugin's code, it has to be in how
VoiceOver itself treats a notification that results from its own gesture versus one from a
plain keystroke. Best guess, not provable from inside the plugin: VoiceOver quiets other
competing announcements while it's in the middle of its own adjust gesture, since it already
plans to speak the result itself, but doesn't do that for an ordinary key press. Parked as a
side issue for later, out of curiosity, not blocking the fix below.

Fixed the LCD/slider double announcement: `GlobalEditor::setParamMessage`, the path called on
every ordinary parameter edit, now passes `notify = false` into `LcdDisplay::setSystemMsg`,
so the LCD updates its visible text without telling VoiceOver about it, since the slider
already does that. `GlobalEditor::setSystemMessage`, a path reserved for real system messages
like a patch loading, with no slider of its own, keeps announcing live; it isn't called from
anywhere yet, but is there for when that need comes up. Rebuilt standalone, confirmed arm64.

Jim tested and reported it wasn't solved, but noticed `opFine` specifically had stopped
double-speaking. Turned out the diagnostic log couldn't tell the difference: the log line in
`LcdDisplay::setSystemMsg` printed "value changed" unconditionally, whether or not the real
VoiceOver notification fired, so the log looked identical whether the fix was active or not.
Also worth checking in hindsight: a running standalone instance keeps the old code in memory
until it's quit and relaunched, not just rebuilt on disk. Changed the log line to print
`notify 0` or `notify 1` so it actually shows what happened, rebuilt, and had Jim fully quit
and reopen the app before retesting. The fresh log showed `notify 0` on every parameter edit
for `detune`, `opCoarse`, and `opFine`, confirming the fix was active, and Jim confirmed with
VoiceOver that all three spoke only once now, including `opFine`.

Rebuilt VST3, AU, and CLAP with the same fix. First listed every existing Dexed copy in
`/Applications`, `~/Library/Audio/Plug-Ins`, and `/Library/Audio/Plug-Ins`, per this project's
rules: only the three user-level copies, VST3, AU, and CLAP, all already arm64, were ours and
would be overwritten; the root-owned copies in `/Library/Audio/Plug-Ins` are a separate, older
install this build never touches. Built, confirmed all three installed copies arm64.

Turning the diagnostic log on for Logic took an extra step this time. Jim loaded the AU in
Logic; its temp folder, where the log and its on/off marker file live, didn't exist yet,
since nothing had called into the plugin's code there yet. Had Jim press one throwaway key to
trigger it. Still nothing appeared at the location used last time, `$TMPDIR/Logic Pro`.
Checked `~/Library/Containers` for a sandbox container for Logic's own bundle ID,
`com.apple.logic10`; none existed, meaning Logic itself isn't sandboxed. Found the real folder
by listing everything under the shared per-user temp root and spotting `AUHostingService`,
Apple's own out-of-process host for Audio Unit plugins; Logic runs the AU in that separate
helper process rather than its own, so the plugin's code sees that helper's executable name,
not Logic's, and its own temp folder landed at `$TMPDIR/AUHostingService/Dexed`. Created the
marker file there.

Jim's first retest produced a confusing result: VoiceOver's own gesture, VO+Left/Right,
changed `detune`'s value and logged normally, but plain arrow keys did nothing, no log line of
any kind, not even the raw key-press line that should fire regardless of whether a value
actually changes. Guessed this might be a systemic difference between standalone and an
out-of-process AU host, keyboard focus not following VoiceOver's cursor across the process
boundary the way it does in-process. That guess didn't hold up: `docs/Plan.md` and this log
both already recorded arrow-key stepping working fine in Logic's AU on 2026-10-17, so this
wasn't a standing bug.

Had Jim retest more carefully, confirming he wasn't "interacting" with the slider through
VoiceOver, VO+Shift+Up to back out first, and confirming VoiceOver's Quick Nav, which can
claim plain arrow keys system-wide, was off. Neither changed anything, arrow keys still did
nothing, confirmed by Jim directly: the value itself wasn't moving, not just failing to
announce. Then, on a later retest, arrow keys suddenly started working normally, logging and
changing values correctly, LCD still correctly quiet per the fix. Jim separately realized his
usual way of reaching the very first control, VO+Right from the window's close button, assumes
a close button that standalone has and Logic's plugin window doesn't, so his early attempts in
Logic may not have landed real keyboard focus on `detune` the way he intended. That's the most
likely explanation for the whole episode, a one-time navigation mix-up right when the plugin
window first opened, not a defect in the plugin, though it couldn't be reproduced again to
confirm for certain. Jim confirmed with VoiceOver, once arrow keys were working, that `detune`
spoke only once per press in Logic too.

## 2026-10-22

Started digging into why Logic never speaks a live slider change, even though the value and
its description are both correct. Our own notification call on macOS,
`NSAccessibilityPostNotificationWithUserInfo`, has no return value and no error; from inside
the app, successfully sending a notification and successfully being heard by VoiceOver look
identical. That meant we needed a way to watch, from outside the app, whether the notification
really reaches the system at all, the same thing Apple's own Accessibility Inspector does.

Built a small standalone command line tool for this, `tools/ax-watch/ax-watch.swift`, not part
of the Dexed plugin. It subscribes to a chosen process's accessibility notifications using the
same macOS API Inspector and VoiceOver use, `AXObserverCreate` and
`AXObserverAddNotification`, and prints each one as a plain text line: `AXValueChanged`,
`AXFocusedUIElementChanged`, or `AXFocusedWindowChanged` by default, along with the role,
title, and value of whatever control it fired on. It only reads; nothing in it can set a
value, perform an action, or send a synthetic keystroke or click. Confirmed this directly by
rereading the whole file before running it, since it needed a real system permission.

Getting it running needed Accessibility access granted in System Settings to whichever process
runs it. Discussed two options: grant it to Jim's own Terminal, narrower in scope, or to "The
Chat Place," the app hosting this Claude Code session, broader in scope but lets the tool run
directly without involving Jim's Terminal. Jim chose the broader option. Added the standard
`AXIsProcessTrustedWithOptions` call with the prompt option on, so the tool registers itself
with the system properly instead of failing silently; Jim granted it, confirmed it can be
revoked any time.

Ran four comparison tests, each watching for the same three notifications:

1. Standalone, plain arrow keys through `detune`, `F COARSE`, `F FINE`. One `AXValueChanged`
   per keypress, correct new value each time, `AXFocusedUIElementChanged` correctly on every
   tab move. VoiceOver speaks correctly here, our known-good case.
2. Standalone, VoiceOver's own VO+Left/Right gesture only, same sliders. Identical pattern to
   test 1, same notifications, same shape, nothing extra and nothing missing. This answers the
   parked side issue from 2026-10-21: whatever makes VoiceOver stay quiet about a second
   announcement during its own gesture, it isn't a different notification stream. The two
   input methods are indistinguishable at this level; the difference must be entirely inside
   VoiceOver itself, past the point we can observe from outside Apple's own code.
3. Logic's AU, in the `AUHostingServiceXPC_arrow` helper process, plain arrow keys. Same
   pattern again, correct `AXValueChanged` and `AXFocusedUIElementChanged`, fully matching the
   standalone case. Jim confirmed VoiceOver said nothing at all during this test.
4. Logic's AU, same process, VoiceOver's own gesture only, no plain keys. Same notification
   pattern once more. Jim confirmed VoiceOver spoke every value correctly this time.

Tests 3 and 4 are the key finding. Same plugin instance, same sliders, identical notifications
reaching the system either way, and the only thing that changed was which method triggered
them: silence for a plain key, correct speech for VoiceOver's own gesture. That rules out our
own code and the system-level delivery of the notification as the cause, both are proven
correct and complete. The most likely explanation left: VoiceOver always narrates the result of
its own gesture, since it just asked the question and is reporting back, regardless of which
process answered. For a live, unprompted announcement, it may only speak if that notification
comes from whichever single process the system currently treats as frontmost, which in Logic
is Logic's own process, not the separate helper process actually running Dexed's UI,
`AUHostingServiceXPC_arrow`. VoiceOver can still reach into that helper process's own
accessibility tree on demand, through Tab or its own cursor, which is a different mechanism
from a standing live subscription. If this read is right, the gap isn't fixable from inside
Dexed; it comes from how Logic hosts the plugin in a separate process, which is Apple's and
Logic's design, not ours. Not fully proven; the next check, not yet done, would be reading
which process VoiceOver currently treats as frontmost while sitting in the Dexed window inside
Logic, a one-time lookup rather than another live test.

Also flagging, not yet investigated: partway through today's Logic testing, arrow keys
briefly did nothing again, the same symptom as the one-time episode on 2026-10-21, before
starting to work moments later. This time Jim also had Logic Magician, his Keyboard Maestro
macro set, still on at the very start of testing, normally toggled off inside the Dexed window,
which may or may not be related. Noting this as a second occurrence of the same unexplained
pattern, since it happened again and we still haven't looked into why.

`ax-watch` is meant to be reusable beyond this project, any Mac app where we're checking
VoiceOver support could use the same check. Plan is to turn it into a general skill once it's
proven itself further, rather than packaging it prematurely.

Separately, Jim raised a theory: expected VoiceOver behavior for a blind Logic user is
VO+Right/Left stepping by 5, VO+Shift+Right/Left stepping by 1, and VO+End/Home jumping to the
max or min, but Dexed and Musio, another JUCE app, always step by 1 on VO+Right/Left. Checked
JUCE's own macOS code, `accessibilityPerformIncrement` and `accessibilityPerformDecrement` in
`juce_AccessibilitySharedCode_mac.mm`: JUCE always steps by the slider's own defined interval,
1 for Dexed's DX7 parameters, with no separate coarse and fine step and no check for a Shift
key at all. Not yet confirmed whether VO+Shift+Right/Left or VO+End/Home even reach JUCE in
some other form, since that one function has no way to know a modifier was held. Worked out a
test plan for next session rather than guessing further; see docs/Plan.md for the full
breakdown, across several sliders, several apps, and both VoiceOver gestures and real
keystrokes, paired with `AxTrace` for Dexed specifically.

## 2026-10-24
Ran the step-size test plan from 2026-10-22. Along the way, a separate session had given Jim
a theory to verify: JUCE reports a slider's step size to VoiceOver through its accessibility
value interface, falling back to 1% of the range if the step is set to 0. Checked this against
our own vendored JUCE and Dexed's own code: confirmed exactly, in `juce_Slider.cpp`'s
`getStepSize` and in Dexed's `setRange(..., 1)` calls across `GlobalEditor.cpp` and
`OperatorEditor.cpp`. That explains why VO+Right always steps by 1 in Dexed: the code tells it
to. A separate claim from that session, that JUCE's keyboard handler swallows Shift entirely,
didn't hold up against our own code: `DXSlider::keyPressed` already handles Shift for real
keystrokes. The real open question stayed the same one from before: does a VoiceOver Shift
gesture even reach that keyboard code.

Tried to answer that with `tools/ax-watch` first. In Dexed's standalone build, VO+Right moved
`OP1 F FINE` by 1 each press, 5 presses, matching the code exactly. VO+Shift+Right made
VoiceOver's own "no action" sound and produced no `AXValueChanged` at all, confirmed with the
watcher. Jim pushed back on taking that at face value, since he'd seen Shift work before on
other sliders, so we tested a Control Center brightness slider the same way: VO+Right/Left
moved it by 10% a press, but VO+Shift+Right/Left changed nothing there either, silently this
time, no error sound. Then tried a native Logic instrument slider: VO+Right stepped by 5, three
presses moved it 55, 60, 65; VO+Shift+Right stepped by 1, three presses moved it 66, 67, 68.
Shift really does work differently there. That ruled brightness and Dexed out as universal
proof Shift never does anything, and confirmed Jim's original memory was right, at least for
some native controls.

Tried to find out how the Logic slider does it. Built a second diagnostic tool,
`tools/event-watch`, read-only like `ax-watch`, but watching real system-wide keyboard and mouse
events, key down and up, and mouse down, up, and dragged, instead of accessibility
notifications. Confirmed, twice, that neither VO+Right nor VO+Shift+Right on that Logic slider
ever produces a real keystroke or a real mouse click or drag anywhere on the system; both stay
entirely inside the accessibility layer. Also built a small one-shot tool,
`tools/ax-watch/ax-actions`, to read-only query whatever element currently has focus and list
its supported accessibility actions. The Logic slider reported only the ordinary `AXIncrement`
and `AXDecrement`, nothing beyond what any slider has. So the Shift behavior is real, but
still unexplained: not a real keystroke, not a real mouse event, not an extra action name.

Also tried, early on, to get Dexed's own `AxTrace` diagnostic log working again as a second
way to watch this from inside Dexed. It would not write at all in standalone, including the
catch-all `onValueChange` line that already existed from an earlier session and logs on any
value change regardless of cause. Checked everything that could explain a silent failure: the
marker file was present at the exact path the app would check, that path matched
`NSTemporaryDirectory()` exactly, the running process's own `TMPDIR` environment variable
matched too, the binary was confirmed to contain the compiled-in marker and log file names, and
the directory had normal permissions. No cause found. Left unresolved; `ax-watch` and
`event-watch` carried the rest of today's testing instead.

Jim's call at the end of the session: stop chasing the exact mechanism for now, and move
toward a version of Dexed he considers acceptable to ship, rather than continuing to chase
full VoiceOver step-size parity with native macOS controls.

Picked up the open question from 2026-10-17 about a plain local build silently coming out
x86_64 only, since `CMAKE_OSX_ARCHITECTURES` is only forced to include arm64 in
`CMakeLists.txt` when `CMAKE_BUILD_TYPE` is set to `Release`. Checked the actual build folder
used day to day: its cached settings already had `CMAKE_OSX_ARCHITECTURES` set to `arm64` with
no build type set, so the quiet x86_64 default from 2026-10-17 didn't reproduce here. First
attempt at a fix removed the `Release`-only condition so every build would always include both
architectures; building confirmed this worked, but also made the regular fast local test build
slow, a universal binary every time, which undoes the point of keeping daily builds to just
this Mac's native chip. Reverted that change; `git diff` confirmed `CMakeLists.txt` matches
the last commit exactly, so no code changed in the end.

Found a side effect of the reverted attempt worth remembering: once CMake writes
`CMAKE_OSX_ARCHITECTURES` into a build folder's `CMakeCache.txt`, reverting the project file
doesn't undo it, since CMake's `set(... CACHE ...)` without `FORCE` never overwrites an
existing cache entry. The existing build folder stayed stuck on the universal setting until
reset directly with `cmake -DCMAKE_OSX_ARCHITECTURES=arm64 .`. If a build folder ever seems to
ignore a `CMakeLists.txt` change to an architecture or similar cached setting, that's the
likely cause: delete the stale entry from `CMakeCache.txt`, pass the value directly on the
command line, or delete and recreate the build folder.

Confirmed, by building and checking with `file`, not just by reading code: the existing build
folder produces an arm64-only `DexedTests` binary with the documented plain build command,
matching what day-to-day testing wants, and a separate, throwaway build folder configured with
`-DCMAKE_BUILD_TYPE=Release` produces a universal `DexedTests` binary covering both
architectures, matching what a release build needs. Both already worked correctly before today;
nothing needed changing in `CMakeLists.txt` itself.

Agreed with Jim on the release process this points to: keep everyday test builds arm64 only,
this Mac's native chip, and before any release, build with `CMAKE_BUILD_TYPE=Release` and use
Rosetta, the Mac's built-in translator for Intel-only apps, to run a VoiceOver check of the
x86_64 half on this Mac before shipping.

Jim separately confirmed, testing directly in Logic, that Shift+arrow behaves the same as
plain arrow keys there: the value changes correctly, but VoiceOver stays silent. Extends the
2026-10-22 finding, which had only been confirmed for plain arrows in Logic.

Went back to the open question from 2026-10-22 about why Logic never speaks a live slider
change: the leading theory, not yet proven, was that VoiceOver only announces live changes
from whichever process the system currently treats as frontmost, which in Logic is Logic's
own process, not the separate helper process actually running Dexed's UI. The planned next
check was a one-time look at which process VoiceOver treats as frontmost while sitting in the
Dexed window inside Logic.

Built that check as a new tool in the existing `event-watch` skill, outside this project at
`~/.claude/skills/event-watch`, rather than as a one-off script, so it's reusable for other
apps later. Backed up the whole skill folder first, to `~/.claude/skill-backups`, before
touching it. The new tool, `front-watch.swift`, watches for changes in which app the system
treats as frontmost and logs each one with a timestamp; unlike `ax-watch` and `event-watch`, it
needs no extra system permission. Designed around a real problem Jim raised: a one-time check
would most likely just catch whichever app hosts this chat session as frontmost, not Logic,
since that's what's frontmost while typing to Claude. Settled on having it run continuously in
the background and log every change, the same pattern `ax-watch` already uses, so Jim could
switch over and test at his own pace with nothing to time. Documented in the skill's
`SKILL.md` alongside the other three tools.

Ran it live: started `front-watch` in the background, had Jim switch to Logic, get VoiceOver
onto a slider, and press plain arrow keys a few times, then switch back. The log showed
frontmost switching from the chat app to Logic Pro, staying Logic Pro for the entire 45-second
test window, then switching back to the chat app at the end. Nothing else appeared in between.
This looked like it confirmed the theory directly: while Jim was arrow-keying a slider inside
Dexed's window, the system never once treated anything but Logic's own process as frontmost,
never the helper process actually running Dexed's UI.

Jim pushed to check this more precisely before resting on it, pointing out that `front-watch`
only asks the ordinary, simple version of "which app is frontmost," not the more specific
thing the accessibility system itself tracks, which can differ from it. Built a second new
tool for this, `ax-focus-watch`, also added to the `event-watch` skill: given a short list of
specific apps by pid, it reports which one, if any, the accessibility system currently has
focus sitting inside.

First attempt had it ask the simpler, system-wide version of this question, the same shape as
`front-watch`'s question but for accessibility focus instead of ordinary frontmost status.
That failed outright with a real error, `kAXErrorCannotComplete`, when run through this chat
session specifically, even though plain Accessibility access was already granted. Rewrote it
to ask about specific, named apps by pid instead, the same basic method `ax-watch` already
uses successfully, which did work, confirmed against two ordinary running apps as a sanity
check before using it for real.

Ran it for the silent test, watching Logic's own process and the `AUHostingServiceXPC_arrow`
helper process actually running Dexed's UI, while Jim repeated the plain-arrow-key test. Result:
accessibility focus sat on Logic Pro itself for the whole 13-second window, never the helper
process, matching `front-watch`'s finding, but notably not pointing at the helper process
either, the one actually running Dexed's slider.

Tried the same check against the speaking case, VoiceOver's own gesture, VO+Left or VO+Right,
for comparison. First run came back empty because the tool, run through this chat session,
hit the same kind of error as the earlier system-wide attempt, a real limit of asking this
particular question from that execution context rather than a mistake in the test. Worked
around it by having Jim run the compiled tool directly from Terminal instead, after granting
Terminal its own Accessibility permission, the same way Jim's own Terminal usage would need to.
That approach worked for a second silent-test rerun, confirming the Logic Pro result above
independently.

The actual speaking-case test, run the same way from Terminal, came back with nothing at all:
neither Logic nor the helper process ever showed up holding accessibility focus, for the whole
test window, even though Jim confirmed performing the gesture correctly on a real Dexed slider
and VoiceOver did speak the value. That's a real, clean result, not a technical failure this
time, but it doesn't fit a tidy story: the silent case pointed at Logic, not the helper; the
speaking case pointed at neither. Best guess, not confirmed: VoiceOver's own gesture may not
touch this particular piece of system bookkeeping at all, since it works through a direct
accessibility action on the control rather than anything resembling normal keyboard focus, so
this check may simply be the wrong lens for that case, not evidence that nothing is focused.

Jim's call: stop investigating the mechanism further for now. The original, simpler
`front-watch` finding, frontmost stayed Logic throughout the silent test, stands as the best
evidence gathered, suggestive but not proof; the more precise follow-up check complicated
rather than confirmed the theory, and chasing it further didn't look likely to pay off. Both
`front-watch` and `ax-focus-watch` stay in the `event-watch` skill for reuse if this becomes
worth revisiting later, or for debugging similar focus questions in other apps.

## 2026-10-25

Fixed the envelope and pitch envelope diagram double-announcement, the last known
double-speak bug on the parked list. `EnvDisplay` and `PitchEnvDisplay`, in
`Source/DXComponents.h`, each had a `notifyAccessibleValueChanged()` method called from every
one of their own rate and level sliders' `sliderValueChanged` handlers, in
`Source/OperatorEditor.cpp` and `Source/GlobalEditor.cpp`, on top of the slider's own normal
announcement. Same root shape as the LCD fix from 2026-10-21: two things telling VoiceOver
about one change.

Walked Jim through two ways to fix it, since it changes what he hears: stop the diagram's live
announcement during its own sliders and rely on the slider's own announcement, matching the
LCD fix, or keep the diagram's full-curve announcement live and suppress the slider's own
built-in one instead. Recommended the first as the simpler, already-proven pattern. Jim chose
it.

Removed the sixteen `notifyAccessibleValueChanged()` calls, eight each in
`OperatorEditor.cpp`'s and `GlobalEditor.cpp`'s slider handlers, keeping the `repaint()` calls
next to them so the diagrams still redraw. Checked both files first and confirmed those were
the only call sites for either display; the diagrams' other update paths, when switching
operators or loading a patch, only ever called `repaint()`, never the announcement. With the
calls gone, the `notifyAccessibleValueChanged()` methods on `EnvDisplay` and `PitchEnvDisplay`
had no callers left anywhere, so removed those methods too rather than leave dead code behind.
`LcdDisplay`'s own version of the same method stays, since it's still used by
`LcdDisplay::setSystemMsg` for real system messages.

Built the standalone app, confirmed arm64, ran `DexedTests`, still passing. Not yet tested
with VoiceOver; that's next.

Jim tested Operator 1 with VoiceOver and found several more sliders that double-speak in
standalone, beyond the eight just fixed: EG level 1 through 3, EG rate 3, AMP MOD SENS, output
level, L and R scale depth, and rate scaling. Before digging in, asked which build Jim tested,
since a running standalone instance keeps old code in memory until it's quit and relaunched,
the same mistake that cost a session on 2026-10-21. Didn't get to resolve that, because Jim
stopped the investigation first.

Jim's call: stop chasing double-speak in standalone entirely. Reason: most real users will run
Dexed with VoiceOver inside Logic, not standalone, and Logic doesn't speak live value changes
at all right now regardless, the separate, still-unresolved Logic-silence issue from
2026-10-22. A double-speak bug that only shows up in standalone isn't reaching the people this
project is for. Recorded in docs/deviations.md. Today's envelope diagram fix stays, since it's
a real improvement and carries no cost, but no further double-speak investigation is planned.

Simplified the Shift+arrow "move by 5" step. It used to only apply to sliders whose range is
exactly 0 to 99, and on those, it snapped to the next or previous multiple of 5 rather than
moving a fixed amount from wherever the value actually was. Changed `DXSlider::keyPressed`,
`Source/DXComponents.h`, to a plain add-5 or subtract-5 from the current value, clamped at
that slider's own real min and max, on every slider in the app regardless of its range. Jim's
choice, simpler and more predictable than the old snap-to-grid behavior. Built standalone,
confirmed arm64, ran DexedTests, both passing. Not yet tested with VoiceOver.

Jim tested both of today's fixes with VoiceOver. Shift+arrow "move by 5" is clean on every
slider tested, confirmed. The envelope diagram fix is confirmed for the regular operator
envelope and partially confirmed for the pitch envelope: Pitch EG Rate 1 now speaks once,
but Pitch EG Level 1 still double-speaks. Checked the code for both: identical, neither calls
the diagram's own announcement anymore, so Level 1's double-speak isn't left over from
today's bug. This is the same unexplained pattern as sclLeftLevel and sclRightLevel from
2026-10-19, identical code, different behavior. Jim's call: fold this into the same parked
double-speak bucket rather than chase it further.

2026-10-26: Jim decided not to pursue the second unexplained occurrence, in Logic, of arrow
keys stopping responding for a stretch and then starting to work again on their own. Recorded in
docs/deviations.md and dropped from the open questions in bookmark.md.

2026-10-26: Jim also decided not to pursue VoiceOver's silence on arrow-key presses in
Logic, the other open question, where a slider's value changes correctly but VoiceOver never
speaks it. Recorded in docs/deviations.md and dropped from the open questions in bookmark.md.

2026-10-26: Closed out the VO+Right/Left step-size discussion in Plan.md. It was already
tested on 2026-10-24: Dexed steps by 1, matching its JUCE-based code, while non-JUCE sliders
step by 5. Why the Shift step-size difference happens stays unexplained, parked earlier on
2026-10-24, and Jim confirmed today there's nothing left open on this topic.

2026-10-26: Started the first of three staged tasks toward slider naming cleanup and
tooltips: converting `docs/00_DX7E.txt`, the original DX7 manual, into Markdown, fixing OCR
errors along the way. Read the full 921-line source file. Fixed dozens of clear OCR
misreadings (wrong words like "voids" for "voices," garbled display text like "LORD MEMORY"
for "LOAD MEMORY"), and a handful of numbers using the manual's own specifications table as a
cross-check: amplitude modulation sensitivity is 0 to 3, not the OCR'd "1 to 3"; operators
are numbered 1 to 6, not "1 to 8"; external ROM memory is 64, not "54." Kept every figure
placeholder as a short note with its caption, where the original had one, instead of
dropping them silently. Result is `docs/dx7-manual.md`.

Jim asked whether the voice data list and MIDI data format appendices, mentioned in the
manual but missing from the source text file, would be worth tracking down. Checked: Dexed
already has `Documentation/sysex-format.txt` covering the MIDI wire format in detail, so the
manual's appendix would just duplicate that. The voice data list is a blank paper worksheet
for writing down voice parameter values by hand, which just repeats the parameter names and
ranges already captured in the specifications table. Neither seemed likely to help document
the software, so Jim decided not to pursue them.

Jim then asked for a separate list sorting every section of the manual by whether it's about
the physical hardware, the synthesis parameters Dexed actually implements, or a mix of both.
Wrote `docs/dx7-manual-hardware-sections.md` with three groups: purely hardware (precautions,
the physical panel description, cartridge mechanics, battery check, all of
Store/Save/Load, the MIDI cable section, general specs like dimensions), mixed (sections with
a real parameter wrapped in hardware-only instructions, like the modulation wheel controller
parameters or the voice-creation tutorial's button presses), and fully relevant (FM Tone
Generation, all of Edit Mode, Key Transpose, Master Tune/Poly-Mono/Pitch Bend/Portamento/Edit
Recall/Voice Init, and the Voice Parameters and Function Parameters spec tables).

Jim wants to talk over that sorting before deciding what to carry forward, so paused here.

2026-10-26: Jim asked which whole sections we definitely know are purely about the original
hardware, like the safety precautions, with nothing mimicked in the software. Answered from
the "purely hardware" group already sorted out in `docs/dx7-manual-hardware-sections.md`:
precautions, the physical panel description, connections/power-on, cartridge formatting,
battery check, all of Store/Save/Load, the MIDI cable section, the LFO block diagram, and
the general hardware specs (keyboard key count, terminals, dimensions, power consumption).
Jim then asked to remove exactly that list from `docs/dx7-manual.md`. Removed each section,
plus two leftover Function Parameters bullets (Cartridge Formatting, Battery Check) whose
description sections were gone, and fixed three cross-references that had pointed at the
now-removed Store/Save/Load section. Left the "mixed" and "fully relevant" sections alone;
those are still open for discussion. Jim said not to do anything further until we talk
things over, so paused here; not committed yet.

2026-10-26: Talked over what to do with the manual sorting and the project's direction more
broadly. Jim asked what else got committed alongside the manual docs; checked with `git show
--stat` and found that commit also touched `tools/ax-watch` and `tools/event-watch`, Swift
diagnostic scripts built over earlier sessions to debug VoiceOver behavior, which Jim hadn't
intended to bundle in. Before removing anything, searched the whole system for other copies
and confirmed the `event-watch` Claude Code skill, at `~/.claude/skills/event-watch/`, keeps
its own independent copies of all of them (`ax-actions.swift`, `ax-watch.swift`,
`event-watch.swift`, plus `ax-focus-watch` and `front-watch` from even earlier sessions),
with compiled binaries, so nothing would be lost. Removed `tools/ax-watch` and
`tools/event-watch` from the repo with `git rm`, then deleted the leftover untracked
binaries and old test logs from disk too, per Jim's go-ahead. Not committed yet.

Jim also raised that he'd actually been thinking bigger than tooltips: he wants a real,
standalone user guide for Dexed that would help any user, not just scratch notes mined for
accessibility source material. Talked through sequencing: decided to keep this as two
separate tracks rather than one job. Track one, on `accessibility`: finish the remaining
accessibility work, including pulling control descriptions and building tooltips, then open
the PR. Track two, afterward, on a new branch off `accessibility`: build the real user
guide, using the "mixed" and "fully relevant" sections already sorted out in
`docs/dx7-manual-hardware-sections.md`. No separate branch needed for the sorting and
cleanup already done tonight, since it's all plain documentation files with no code
changes. Recorded the two-track decision in docs/deviations.md and updated Plan.md and
BOOKMARK.md to reflect it.

2026-10-26: Jim asked the harder question: how closely does Dexed's actual code match what's
left in `docs/dx7-manual.md`, now that the hardware-only sections are gone. Forked out a
research task to read the real source rather than guess. Checked every parameter that could
be directly verified against `Source/PluginParam.cpp`, `Source/GlobalEditor.cpp`, and
`Source/OperatorEditor.cpp`: algorithm, feedback, LFO speed/delay/PMD/AMD and wave choices,
both mod sensitivities, EG rates and levels (voice and pitch), operator output level,
frequency coarse/fine, detune, keyboard level and rate scaling, key velocity sensitivity,
key transpose, portamento time, poly/mono, the modulation wheel/foot/breath/after-touch
ranges, MIDI channel, Voice Init (`PluginEditor.cpp` `initProgram()`), and the
internal/cartridge voice concept (now `CartManager`/`ProgramListBox`). Every one matched the
manual's numbers and behavior.

Two real divergences turned up. Pitch bend range: the manual describes one symmetric 0 to 12
parameter; Dexed actually has two independent parameters, up and down, each 0 to 48 (4
octaves each direction), a genuine, deliberate expansion beyond the original hardware, not a
documentation gap. Edit Recall: grepped the processor and editor source for "recall,"
"undo," "compare," found nothing; Dexed has no equivalent to this DX7 function at all.
Master Tune's exact range, the manual says plus or minus 75 cents, couldn't be confirmed
without tracing further into the synthesis engine's fixed-point math in `msfa/dx7note.cc`;
left as an open question rather than guessing.

Also surfaced, as a side effect of reading the code closely: `Source/PluginParam.cpp`
misspells the LFO waveform "TRIANGLE" as "TRIANGE," missing the L. Flagged since VoiceOver
will likely mispronounce it; this is a real bug independent of the manual comparison. Also
noted, separately, three things Dexed does that the manual never covered at all since
they're beyond stock DX7 scope on purpose: a resonant lowpass filter, MPE pitch bend range,
and the selectable alternate synthesis engines.

Recorded all of this in Plan.md, with the typo fix and the Master Tune check parked as their
own not-yet-started items, and in BOOKMARK.md. Jim then asked to stop for the night; this
entry and the accompanying doc updates are the last thing done this session.

## 2026-10-31

Started track one's first concrete step: pulling a one-sentence description for every
control. Read `Source/GlobalEditor.cpp`, `Source/OperatorEditor.cpp`, and
`Source/ParamDialog.cpp` directly rather than relying on the earlier manual-only pass, since
the real control list lives in code, not in the manual. Confirmed, at `Source/PluginEditor.h:37`
with `OperatorEditor operators[6]`, that all six operator panels are the exact same class, so
each operator control only needed listing once. Corrected an early miscount: a first pass said
roughly 50 controls total, but that only counted the operator panel's controls once instead of
multiplying by 6; the real total is around 200 across the global panel, the six operator
panels, and the Function dialog.

Wrote `docs/control-manual-mapping.md`, matching every control to the manual section it came
from, with its one-sentence description and value range. Jim clarified he wanted the
one-sentence descriptions in that same doc, not a separate mapping-only file, so it was
rewritten once to fold both together. This doc stays as permanent, fuller reference material
for track two's user guide, not just a tooltip draft.

Along the way, Jim explained why most controls on the main panel and the operator panels
speak their raw internal code name, things like `lfoSpeed` or `sclLvlBrkPt`, instead of a real
word: JUCE, the framework this plugin is built on, only uses a separate human-readable
accessible name when a control's code explicitly calls `setTitle()`. Checked: only 3 of about
34 controls in `GlobalEditor.cpp`, and only 1 in `OperatorEditor.cpp`, have that call; nearly
everything in `ParamDialog.cpp` does. That's the direct cause of the abbreviated names Jim
hears, and fixing it is now part of track one's planned code change, not just adding
tooltips.

Jim then set out several rules for a second, shorter pass before any code changes: don't
define a control using the word being defined, for example "sets the LFO's speed" for
lfoSpeed; don't name which manual section a sentence came from; don't list value ranges or
option names, since VoiceOver users can explore those directly; don't describe a control in
terms of the original hardware's physical knob or switch; don't mention the date a change was
made; and use "preset" instead of the manual's "voice," since "voice" already means something
else on the DX7, a single playing note, as in "16-voice polyphony." Recorded all of these in
Plan.md as they came up, each one before Jim said "go," per his request to keep them
documented even while just talking, not acting.

Once Jim said "go," wrote `docs/tooltip-descriptions.md`, the short, tooltip-ready version,
following all of the above, plus a suggested full-word title for every control that currently
falls back to its raw name. Replaced "voice" with "preset" everywhere it appeared: the
Initialize and Store buttons, the preset selector, and the sysex input/output/channel
controls' "preset data" wording. Removed the one date mention, on `pitchEnvDisplay`, which
already has a real accessibility handler from earlier work and needs no further change.
Jim proofread the doc by hand along the way and fixed a couple of incorrect commas himself;
did a full grammar pass over the rest while writing the final version.

Updated Plan.md, marking the description-pulling task done, and BOOKMARK.md to match. Next:
put these titles and tooltips into the actual code in `Source/GlobalEditor.cpp`,
`Source/OperatorEditor.cpp`, and `Source/ParamDialog.cpp`, then test with VoiceOver.

Before writing any code, Jim read back through `docs/tooltip-descriptions.md` and asked
questions that turned up real fixes. First, whether `algoDisplay`'s entry covered feedback;
checking `Source/AlgoDisplay.cpp` showed its own live description already says "has feedback"
right after naming an operator that has it, so the tooltip doc's entry needed the same.
Second, whether `opLevel`'s "loud or strong" wording was just padding; walked through why it
isn't: an operator's level means loudness if it's a carrier, something you actually hear, but
means how hard it drives the next operator if it's a modulator, something you never hear
directly. Rewrote that entry to say both plainly instead of using the vaguer word "strong" to
paper over the difference. Third, Jim asked what "that stage" refers to in the grouped
`s_egl1` through `s_egl4` entry, correctly spotting that a tooltip has to stand on its own once
it's read out for one specific control, and a combined "1 through 4" entry has nothing for
"that stage" to point back to. Same problem exists in the other three grouped EG entries.
Decided not to fix this in the doc, since writing the real code was always going to force four
separate, concrete tooltips per group regardless of how the doc phrases it.

Jim also asked, ahead of actually writing code, whether testing in Logic and in the standalone
app would need to happen twice. Answered honestly: the tooltip text itself is shared code, so
it's identical either way, but this project has already found real behavior differences
between standalone and Logic's hosted AU before, like the double-speak and Logic-silence
issues, so a full VoiceOver pass in one format plus a spot check in the other is the plan, not
a full pass in both.

Wrote the approved changes into `docs/tooltip-descriptions.md`: `algoDisplay` now mentions
feedback, `opLevel` now covers the carrier and modulator case separately.

Put the descriptions into the real code. Read `Source/GlobalEditor.cpp` and
`Source/OperatorEditor.cpp` in full first to find exactly where each control is built, since
the goal was pairing every `setTitle()`/`setTooltip()` call with the right control, not
guessing from the doc alone. In `Source/GlobalEditor.cpp`, added `setTitle()` and `setTooltip()`
for every control that lacked one; `algo` keeps its existing live, value-based tooltip
unchanged, and `monoMode` and `aboutButton` already had titles, so only got a tooltip added.
In `Source/OperatorEditor.cpp`, same approach; `detune` keeps its existing live tooltip,
getting only a static starting title and tooltip that the live one overwrites as soon as it's
touched, matching the pattern already used for `algo`. `envDisplay` was left alone entirely,
confirmed by checking `Source/DXComponents.h`, that it, `PitchEnvDisplay`, and `LcdDisplay` all
already have a real `createAccessibilityHandler()` override with a live `getTitle()`, meaning
a static title or tooltip would do nothing, since VoiceOver asks the handler, not the plain
component, for these three. `VuMeter`/`VuMeterOutput` and `AlgoDisplay` have no such handler
yet, building one is still the separate, harder future task this project's plan already calls
out, so they got a plain static title and tooltip instead, same as everything else.

Hit a real compile problem doing this: `AlgoDisplay` and `VuMeterBase`, the base class behind
both VU meters, are plain `Component` subclasses, and plain `Component` has no `setTooltip()`
at all in JUCE, confirmed by checking `juce_Component.h`, unlike `Slider`, `Button`, `ComboBox`,
and `Label`, which all build tooltip support in already, confirmed the same way. Added
`juce::SettableTooltipClient` to both classes, `Source/AlgoDisplay.h` and `Source/VUMeter.h`,
so `setTooltip()` would compile on them. `Source/VUMeter.h` turned out to have invalid, non-UTF-8
bytes left over in an old comment, which made the normal file-editing tool refuse to touch it;
worked around that with a direct `sed` command instead, which doesn't care about encoding, and
confirmed the one line changed correctly afterward.

In `Source/ParamDialog.cpp`, almost every control already had a title, so this was mostly
adding tooltip text to existing controls. Found and fixed two tooltips that predated this
session and broke the same circular-definition rule Jim had set for the new doc:
`glissando`'s said "Enable or disable glissando effect," and `portamentoTm`'s said "Adjust the
portamento time." Replaced both with the doc's plainer wording. Also found `glissando` had no
title at all, unlike its neighbors, and gave it one. Separately renamed the four controller
envelope toggles' titles, `whlEg`, `ftEg`, `brEg`, `atEg`, from "Wheel EG" and so on to "Wheel
Envelope Bias" and so on, matching the plainer wording the tooltip doc already settled on for
these.

Built the Standalone and AU targets, both clean, no new warnings from any of this work, only
pre-existing ones. Confirmed arm64 on both binaries. Building AU auto-installed it, overwriting
`~/Library/Audio/Plug-Ins/Components/Dexed.component` without first listing what was there and
asking, which this project's own rules call for; flagged that to Jim right after noticing it.
Based on the timestamp, almost certainly just this same project's own earlier dev build, not a
separate install, but should still check and ask before the next one. Not yet tested with
VoiceOver, in either host.

Jim asked two follow-up questions about how the tooltip text itself works, worth recording
since they shape how this project might grow later, not because anything changed today.
Whether the new tooltips are hard-coded: yes, nearly all of them are plain English string
literals baked into the C++ source, with `algo` and `detune` as the two pre-existing
exceptions that rebuild their own tooltip live from the current value. Whether Dexed supports
other languages: no, a few button labels use JUCE's `TRANS()` translation macro, but there's no
actual translation file anywhere in the project and no code that loads one, so that plumbing
sits unused and the plugin only speaks English. Whether moving all the tooltip text into one
central file, like a `tooltips.cpp` array, would change anything: no, not in what VoiceOver
hears or how the plugin behaves, since it would still be compiled directly into the binary
either way, same as now; it would only change how easy the text is to review and edit later,
and would only matter as a real step toward actual translation support if that ever became a
goal. Not pursuing either translation or centralizing the tooltip text right now.

Updated Plan.md and BOOKMARK.md to reflect all of this and the real next step: VoiceOver
testing in both the standalone app and Logic's AU, then opening the PR for `accessibility`.

## 2026-10-31: VoiceOver testing of the new titles and tooltips turned up real bugs
Jim tested the titles and tooltips work from the previous session in Logic, reopening the same
project without a Dexed track loaded first, which ruled out any stale-cache explanation for
what he found.

The first and biggest bug: several controls were reading their raw internal DX7 names instead
of the new titles. Traced this to `Ctrl::bind()` in `Source/PluginParam.cpp`, which was calling
`setTitle(label)` on every bound control using the raw parameter label, after the editor
constructors had already set a proper title. The bind call ran later and silently overwrote
the good title. Removed that call from all three `bind()` overloads, for sliders, buttons, and
combo boxes, after checking every bound control project-wide already had its own correct title
from its constructor, so nothing would end up unnamed.

Second bug, found by Jim testing Operator 1 specifically: four sliders, left and right scale
depth, breakpoint, and rate scaling, still had old placeholder tooltips left over from before
the real tooltip text existed, nearly identical to their titles. Replaced them with the
sentences already approved in `docs/tooltip-descriptions.md`. Jim expects this and the
`Ctrl::bind()` fix to apply across all six operators, not just Operator 1, since the code is
shared.

Jim then asked about the keyboard scaling curve pop-up buttons, which use abbreviations, "-LN",
"-EX", "+EX", "+LN". Explained that JUCE's pop-up menu items have no separate tooltip or
description field at all, confirmed in `juce_PopupMenu.h`, only text, an icon, and a shortcut
key description, so a pop-up menu choice can't carry a longer explanation the way a slider or
button can. Jim decided to spell the abbreviations out instead, "Linear decrease", "Exponential
decrease", "Exponential increase", "Linear increase", accepting that sighted users will see the
same spelled-out words in the open list. Left the LCD readout's own separate copy of the
abbreviations untouched, since Jim wants that kept exactly as the original DX7 showed it, for
players who already know the hardware.

Worked through a batch of smaller items after that, each confirmed with Jim before changing
anything:
- Oscillator Mode's tooltip now explains what on and off actually do, after a few rounds of
  wording.
- Reworded the cutoff and resonance tooltips in `Source/GlobalEditor.cpp`, dropping "a Dexed
  addition" language for "not on the original DX7," exact wording from Jim after two guesses
  of mine missed what he wanted.
- Added "in half steps" to the transpose tooltip.
- Traced the DSP code to answer two of Jim's side questions: `lfoDelay` genuinely is
  calibrated to real seconds internally, confirmed in `Source/msfa/lfo.cc`, though the UI never
  exposes that; and `lfoPitchDepth` only ever affects the LFO's own vibrato contribution, never
  the mod wheel, breath, or aftertouch path, confirmed in `Source/msfa/dx7note.cc`. Also walked
  through how vibrato and tremolo are controlled overall, surfacing a real asymmetry: pitch mod
  sensitivity is one global parameter, amplitude mod sensitivity is set separately per operator.

Looked into whether the empty "Algorithm diagram" and "Output meter" groups show VoiceOver
anything useful. Checked the DSP code, `Dx7Note::peekVoiceStatus()` and `PluginProcessor.cpp`'s
`vuSignal`, and confirmed the meters do carry genuinely live, non-redundant data, but none of it
currently reaches VoiceOver as a spoken reading. After going back and forth on this, Jim's
final call: hide the algorithm diagram and the main output meter from accessibility entirely,
`setAccessible(false)` in `Source/GlobalEditor.cpp`, since the diagram's info is already
available from the algo slider and the meter has nothing to say. The six per-operator meters
were initially kept, since they summarize real per-operator behavior, but after further
VoiceOver testing Jim confirmed those don't speak either, and asked to hide them the same way,
`Source/OperatorEditor.cpp`.

Jim found two more missing tooltips, the keyboard's scroll-down-an-octave and
scroll-up-an-octave buttons, which had titles but no explanation. Added both,
`Source/PluginEditor.cpp`.

While exploring the rest of the global section, Jim asked how the cartridge file browser's
three-list table works; walked through `Source/CartManager.cpp` in full. That led to two more
real fixes:
- VoiceOver could arrow past the cartridge manager's last control and escape onto Operator 1
  and the rest of the main window behind it, instead of hitting a wall, since the manager uses
  a hand-rolled keyboard focus traverser that only affects the Tab key, not VoiceOver's own
  arrow-key navigation through the real component tree. Added
  `DexedAudioProcessorEditor::setMainUIAccessible()`, turning accessibility off for the six
  operators and the global section while the cartridge dialog is open, restored when it closes.
  `Source/PluginEditor.cpp`, `Source/PluginEditor.h`, `Source/CartManager.cpp`. A later test
  found the on-screen keyboard was still reachable too, so extended the same fix to cover it.
- Opening Function Settings announced an unnamed "empty group." The dialog itself, `ParamDialog`,
  had never been given a title. Added one, "Function Settings." `Source/ParamDialog.cpp`.

Jim separately found four buttons in Function Settings, Scale, Keyboard Mapping, Show Tuning,
and Reset Tuning, each saying "button" twice, since the word "Button" was baked into their own
titles on top of VoiceOver's own announcement of the button role. Dropped the word from all
four.

Built and reinstalled the AU and Standalone several times across this round of fixes, each
time confirmed arm64, each time asked before overwriting the existing AU at
`~/Library/Audio/Plug-Ins/Components/Dexed.component`.

One more bug, found after the batch above was already tested: opening Function Settings landed
VoiceOver on the dialog's own empty group rather than its first real control, the pitch bend
range up slider. The constructor starts a short timer that calls `grabKeyboardFocus()` on the
whole dialog, rather than on any specific control, even though every control already has an
explicit tab order set, with the pitch bend slider first. Changed
`ParamDialog::timerCallback()` to grab focus on that slider directly instead, the same pattern
`CartManager::initialFocus()` already uses for the cartridge browser. Built and reinstalled the
AU again to cover this.

Not yet tested by Jim in Logic: the full accumulated set of fixes above. Updated Plan.md and
BOOKMARK.md.

## 2026-10-31: cleaned up the project docs
Jim said Plan.md had become confusing from decisions made, reversed, and made again, and
asked what could be learned about working together going forward. Looking at Plan.md
confirmed the problem: it had absorbed three jobs that belong elsewhere. Multi-paragraph
investigation narratives that belong in this log, a full test plan written inline that
belongs in acceptance.md, and decision reversals that belong in deviations.md. A checkbox
had also drifted into meaning two different things, done as planned, or settled by deciding
to stop, with no way to tell which from the box alone.

Rewrote Plan.md as a short, one-line-per-task punch list, pointing back to this log by date
for narrative and to deviations.md for anything that changed or got closed. No content was
lost: every item already had its real detail here or in deviations.md, or picked it up in
this cleanup. Added one missing deviations.md entry along the way: the VO+Shift step-size
investigation, closed 2026-10-24/26, had never been recorded there despite fitting the same
pattern as the other closed investigations.

Also caught up acceptance.md, which had stopped after the 2026-10-15 batch of fixes even
though a lot of real, testable work shipped since then: arrow-key stepping, the LCD and
envelope diagram double-announcement fixes, the full titles-and-tooltips round, the
cartridge manager wall, and the Function Settings fixes. Added a "done when" and "Jim tests"
entry for each.

BOOKMARK.md and docs/prd.md didn't need the same treatment. BOOKMARK.md already gets pruned
each session, per the 2026-10-19 entry above, and prd.md was never where the sprawl
happened.

## 2026-10-31: checked whether we can send the accessibility work upstream, found we can't right now
Jim asked to send the code changes to asb2m10/dexed, but wanted it confirmed clean first.
Starting that check surfaced real news: pull request 534, our standing crash-fix PR, had just
been closed by asb2m10, unmerged. His comment: "Closing this since with version 1.1.0 this is
no more applicable." Checked why: upstream merged `eebb748`, "Dexed 1.1.0 Refactor for JUCE
8" (their PR 535), the same day. It reorganizes the entire source tree, `Source` becomes
`source`, split across new subfolders, `source/ui`, `source/ui/component`,
`source/ui/window`, `source/parameter`, and replaces the AudioProcessorValueTreeState-based
parameter handling with a new `Model`/`MetaParameter`/`ParametersMapper` system. 120 files
changed upstream, about 13,000 lines each way.

Also found local `master` was two commits behind `upstream/master`, including this exact
refactor, so it hadn't been pulled in yet.

Measured the real cost of reconciling before recommending anything, rather than guessing.
Ran `git merge-tree accessibility upstream/master`, a read-only simulation that doesn't touch
the working tree, to see what a real merge would hit. Result: 20 conflicts. Most are
modify/delete conflicts, files like `PluginParam.h`, `PluginParam.cpp`, `GlobalEditor.cpp`,
`OperatorEditor.cpp`, and `AlgoDisplay.h` that our accessibility work edited and upstream
deleted outright, with equivalent code now living elsewhere in a different shape. A handful
are genuine content conflicts in files that do have a clear renamed target, `ParamDialog.cpp`
chief among them, 2770 lines different. One submodule conflict, in `libs/clap-juce-extensions`.

Flagged one side finding worth remembering later, not acted on today: upstream's new folder
is `source`, lowercase; ours is `Source`, capital. Those collide by default on a Mac's normal
case-insensitive filesystem. Not a problem yet, since we haven't merged anything, but a real
trap if this ever gets reconciled locally.

Reported all of this to Jim plainly before doing anything else, since it changed the premise
of what he'd asked for: a clean upstream-ready branch isn't something to build today, since
upstream's own tree moved out from under the code our work is built on. Jim decided to keep
developing on this fork for now rather than take on reconciling against the new upstream
layout. Recorded in docs/deviations.md. Updated bookmark.md's open questions to reflect PR
534's closure and this decision, and adjusted its "What's next" list to drop the upstream PR
step for now.

No branch was created. The ask to "start another branch we can keep clean" assumed sending
upstream would happen soon; since that's on hold, there's nothing yet for a dedicated
upstream branch to carry.

## 2026-10-31: backfilled a record for untracked cartridge manager work
While scoping the release checklist below, found real code sitting uncommitted:
`Source/CartManager.cpp`, `CartManager.h`, `ProgramListBox.cpp`, `ProgramListBox.h`, and an
already-rewritten `Documentation/Keybindings.md`. None of it was ever written up in this log,
Plan.md, or acceptance.md.

Read the diff to understand it before asking Jim anything. It adds Home and End key support
to the cartridge manager's two program lists, the browser list and the active list, jumping
straight to slot 1 or slot 32 instead of arrowing through all 32. It also makes VoiceOver
announce which list a slot belongs to whenever focus arrives there from somewhere else, such
as pressing Tab, tracked with a new `announceGroupNameNext` flag on each `ProgramLabel` that
gets set on arrival and cleared once the arrow keys are doing the moving within the same
list. `CartBrowserFocusTraverser` picked up a parallel `groupIds` vector so Tab can skip a
whole list as one stop instead of all 32 of its slots.

Asked Jim directly whether this had been tested with VoiceOver already, since there was no
record either way, and this is exactly the kind of change that would be going into a release
other people rely on. Jim confirmed it's tested. Added the missing entries to docs/Plan.md
and docs/acceptance.md.

## 2026-10-31: scoped out what a real release needs, since this build is for others now too
Jim asked what it takes to make a release, meaning a real downloadable build, not just his
own local rebuilds. Confirmed he wants this to reach other VoiceOver and screen reader users,
not just himself, which is a real widening of docs/prd.md's original "who this is for."
Recorded that in docs/deviations.md and docs/prd.md.

Checked the actual state of things rather than assuming the existing CI pipeline just works
on this fork. Found, via the GitHub API: zero workflows registered on jhomme/dexedAccessible,
meaning GitHub Actions has never run there, almost certainly because Actions are off by
default on a fork. Also confirmed no releases and no tags exist on the fork yet.

Read `assets/installers/make_macos_pkg.sh`, the script the Mac build uses to package a
`.pkg` installer. It expects Apple signing certificates through environment variables that
exist as secrets on asb2m10's original repo, which forks never inherit. Good news: the
script degrades gracefully, it builds an unsigned package instead of failing, confirmed by
reading the conditional around the `codesign` and `pkgbuild --sign` calls. The real cost
isn't a build failure, it's that anyone installing an unsigned package has to override
macOS Gatekeeper's warning by hand.

Also flagged: upstream just tagged its own `v1.1.0`, built on the completely different
refactored codebase we decided not to chase. Reusing that version number for our own release
would wrongly imply the same codebase underneath.

Wrote all of this into docs/Plan.md as a release checklist: turn on GitHub Actions for the
fork, decide a version scheme separate from upstream's, decide on Mac code signing, commit
the outstanding working-tree changes, then tag and push the first release. Updated
bookmark.md's "What's next" to point at this checklist, with turning on GitHub Actions as
the immediate next step.

## 2026-10-31: turned on GitHub Actions for the fork, and a real CI run found two real bugs
Installing GitHub's command line tool, `gh`, needed Homebrew first. Checked for it with
`which brew` and found nothing, so installed Homebrew fresh, had Jim log into `gh` himself,
and used it to check the fork's Actions settings. Jim later pointed out he already had
Homebrew. He was right: it's at `/usr/local/Homebrew`, from 2019, reachable from his normal
Terminal the whole time. The `which brew` check that said otherwise ran inside this tool's own
shell, which uses a stripped-down PATH, `/usr/bin:/bin:/usr/sbin:/sbin`, that never included
`/usr/local/bin` in the first place. Confirmed nothing of Jim's was touched, no shell profile
file changed today, so his normal Terminal use is unaffected; there's just a second, unused
Homebrew now at `/opt/homebrew`. Jim's call: leave both as they are rather than clean it up.
Lesson: check real install locations directly, or ask, rather than trust one `which` call in
this tool's shell.

Checked the fork's Actions permissions through `gh`; they showed enabled. That turned out to
be a different setting than the one that actually mattered: GitHub separately disables a
fork's own workflows the first time, with a banner and a button on the Actions tab, confirmed
by searching for how others had hit the same confusing "enabled: true but still won't run"
state. No API does this; Jim clicked the button himself on github.com.

Pushed the two commits already sitting locally to confirm Actions genuinely worked now, then
an empty test commit, `fba4c3c`, once workflows showed up as registered but had never run.
Watched the resulting build in the background rather than block on it. Final result: Linux
passed; Windows and macOS both failed, so GitHub skipped publishing a Nightly release, which
only happens when all three succeed.

Read the actual failure logs rather than guess. Windows failed on a missing `jack/jack.h`;
macOS failed immediately importing a code-signing certificate that doesn't exist on this fork,
confirmed as `##[error]At least one of p12-filepath or p12-file-base64 must be provided`, from
the `apple-actions/import-codesign-certs` step. That step has no graceful skip when the
secret's missing, unlike `assets/installers/make_macos_pkg.sh`'s own signing logic, which does
degrade gracefully; the earlier release-scoping session had only checked the packaging script,
not this earlier step, and missed that this one fails hard.

Jim asked to confirm the Windows cause before fixing anything: checked `Source/CMakeLists.txt`
directly and found `JUCE_JACK=1` set with no platform check at all, on every target, while the
`JUCE_ALSA` line right next to it correctly checks `DEXED_ALSA`. JACK is a Linux audio system;
nothing about Windows should want it. Confirmed this was a plain oversight, not intentional,
and told Jim yes before changing anything.

Fixed it: `JUCE_JACK=$<IF:$<PLATFORM_ID:Linux>,1,0>`, same generator-expression pattern already
used for `JUCE_ALSA`, in both places it was set, the real plugin target and `DexedTests`. Built
locally, confirmed arm64, ran `DexedTests`, passing. Not yet pushed or re-tested in CI.

Still open: the macOS signing-import failure, not yet fixed. Added both as entries in
docs/Plan.md.

Jim confirmed the JACK fix by watching the next CI run: Windows and Linux both passed.
Mac still failed the same way, as expected, since that fix only touched the Windows problem.

Walked Jim through the Mac signing decision as two real options, since it changes what
happens to anyone downloading the Mac build: ship it unsigned for now, meaning one
Gatekeeper warning to click past, or get an Apple Developer ID, about 99 dollars a year, and
sign it properly. Jim's call: unsigned for now, a real certificate later.

Fixed the actual failure to match: `.github/workflows/project-pipeline.yml`'s
`apple-actions/import-codesign-certs` step now only runs when `secrets.MAC_CERTS_P12` is
set, instead of always running and failing outright when it's empty. The build step right
after it already degrades gracefully with no certificate, confirmed earlier by reading
`assets/installers/make_macos_pkg.sh`, so skipping just the import step should let the whole
macOS job finish and produce an unsigned installer. Once Jim adds real signing secrets to
the fork's settings later, this same condition will start signing again on its own; nothing
else will need to change. Not yet pushed or tested in CI. Recorded the decision in
docs/deviations.md.

First attempt at that fix, `37cb3f7`, broke the workflow file outright: GitHub Actions
flatly rejects referencing the `secrets` context inside any `if:` condition, job or step
level, confirmed by searching rather than guessing twice. The run failed instantly with
zero jobs ever created, "likely failed because of a workflow file issue," before touching
any platform. Fixed with the documented workaround: pass the secret through a step-level
`env:` first, then test `env.MAC_CERTS_P12 != ''` in the `if:` instead of the secret
directly. Not yet pushed.

## 2026-11-01: settled the release version scheme
Jim decided: start the fork's own releases at 0.1.0, three parts, major.minor.patch. The
actual tag will need the "v" prefix, v0.1.0, since this project's CI already strips the
first character off a tag name to get the version it reports, the same pattern upstream's
own tags, v0.9.1 through v1.1.0, already use. Confirmed with Jim before recording this as
settled.

## 2026-11-01: doc-only pushes no longer trigger the full build
Jim asked directly whether editing the readme or docs/ would still kick off all three
platform builds. Checked the workflow: yes, it had no file filter at all, any push
triggered everything regardless of what changed. Added `paths-ignore` to the push trigger
in `.github/workflows/project-pipeline.yml`, covering `docs/**`, `BOOKMARK.md`, `README.md`,
`Documentation/**`, and `diff.md`. The `.github` folder itself was deliberately left out of
that list, since we're actively relying on pushes to test workflow fixes right now.

One thing to watch for later, not fully resolved: whether this path filter could also
accidentally skip a real build when the actual version tag gets pushed, if that push
happens to introduce no file changes of its own. Searched for a clear answer and found
mixed, not fully authoritative information; the most concrete source said tag pushes
aren't affected by path filters at all, but couldn't confirm that against GitHub's current
official docs. Given every tagged commit on this project has included real code changes
alongside any doc changes so far, the practical risk looks low, but when the actual v0.1.0
tag gets pushed, check with `gh run list` right after, the same way we checked every push
today, and don't assume it ran.

## 2026-11-01: fixed the version number actually baked into release files
Jim asked how someone would actually get the build for their own operating system, before
agreeing to tag a release. Walking through it surfaced a real problem worth fixing first.

Downloaded a real completed CI run's artifacts, rather than guess, to see exactly what
files a release would contain: macOS gets a `.dmg` and a `.zip`; Windows gets a `.exe`
installer and a `.zip`; Linux gets only a `.zip`, no installer. All of them, in that nightly
test build, were named with "1.0.1" in them, not anything matching our chosen `v0.1.0`
scheme.

Traced why: `installer.cmake`'s release-mode version name uses `${PROJECT_VERSION}` only,
never `BUILD_ID`, the value the workflow derives from the git tag. `PROJECT_VERSION` comes
from a single line in the top-level `CMakeLists.txt`, `project(Dexed VERSION 1.0.1)`, left
untouched since before this project forked away from upstream. So tagging `v0.1.0` and
pushing it would have made the git tag say one thing while every actual downloaded file
said another, "1.0.1," a leftover number that was never really ours and would have looked
like a continuation of upstream's own numbering.

Fixed it: changed that line to `VERSION 0.1.0`, matching the release scheme Jim already
settled on. Rebuilt locally, confirmed arm64, ran `DexedTests`, both passing. Not yet
pushed.

## 2026-11-01: tagged and pushed v0.1.0, then fixed a release permission bug
Jim confirmed his VoiceOver pass was clean and gave the go-ahead to tag the real release.
Pushed the annotated tag `v0.1.0` at commit `42eabc3`. `gh run list` showed it triggered a
real build keyed to the tag, confirming the path-filter caveat from the entry above was not
a problem this time.

All three platform builds succeeded, and the version fix from the entry above worked: every
file came out named with "0.1.0", not "1.0.1". But the job that actually creates the GitHub
release, `publish-release`, failed with a 403, "Resource not accessible by integration."
Checked the repo's default workflow token permission and found it set to read only, which
blocks the release-creation action from creating a release or uploading files to it. No
partial or draft release was created; the failure happened before anything was written.

Fixed it by scoping `permissions: contents: write` to just the `publish-release` job in
`.github/workflows/project-pipeline.yml`, rather than turning on write access for every job
repo-wide. Jim chose this over the repo-wide setting after hearing both options, since it
keeps the three build jobs read only. Committed as `167d038`, pushed to `accessibility`.

Since the existing `v0.1.0` tag pointed at the old commit without this fix, and no real
release had ever been created under it, moved the tag: deleted it locally and on GitHub,
then recreated it on `167d038` and pushed it again. The retried build succeeded end to end,
including `publish-release`. Confirmed with `gh release view v0.1.0` that a real,
non-draft, non-prerelease release now exists with all three platform installers, both
checksum files, and the source tarball attached.

## 2026-11-01: removed the nightly publish job
Jim noticed a flood of failure emails from GitHub Actions. Every push to `accessibility`
was still running a `publish-nightly` job, separate from the real release path, that tries
to clear out old files on a release called "Nightly" before uploading new ones. No
"Nightly" release has ever existed on this fork, so that step failed immediately every
time, on every branch push, nightly build or not.

Gave Jim two options: bootstrap a real Nightly release by hand so the existing logic would
start working, or remove the job entirely since nightly builds are not something this fork
plans to use. He chose removal. Deleted the `publish-nightly` job from
`.github/workflows/project-pipeline.yml`, committed as `abb2935`, pushed to `accessibility`.

## 2026-11-01: renamed the plugin's identity away from Dexed and Digital Suburban
Jim asked a different Claude session to teach him how to move the locally edited README onto
GitHub. That session found the plugin's build identity still matched the original Dexed
exactly: company name "Digital Suburban", product name "Dexed", manufacturer code `DGSB`,
plugin code `Dexd`, and bundle ID `com.digitalsuburban.Dexed`. Audio Unit hosts like Logic
tell plugins apart by the manufacturer and plugin codes together, so anyone with both the
real Dexed and this fork installed would likely get a clash, with only one showing up.

Jim chose the product name DexedAccessible. Built out the matching identity: company name
`jhomme`, manufacturer code `Jhom`, plugin code `Dxac`, bundle ID
`io.github.jhomme.dexedaccessible`, all in `Source/CMakeLists.txt`. Also renamed the CLAP
format's separate identity string, the build's internal target name (`BaseTargetName`, which
controls the actual file names like `DexedAccessible.vst3`), the top level project name in
`CMakeLists.txt` (which feeds the release zip file names), the Mac installer script's
internal package identifiers in `assets/installers/make_macos_pkg.sh`, the Windows installer's
publisher name in `assets/installers/windows/installer.iss`, and two places in actual source
code: `Source/PluginData.cpp`'s `resolvAppDir()`, which decides where the app's own data
folder lives on each platform, and a debug log file name in `Source/PluginProcessor.cpp`.
Both used to say "Dexed" and "DigitalSuburban"; both now say "DexedAccessible" and "jhomme".

This is a breaking change for anyone running v0.1.0: a saved Logic project from that release
won't find the renamed plugin afterward, since Logic looks it up by the manufacturer and
plugin codes, not the visible name. Decided the next release should be v0.2.0, not a patch
number, since it breaks what a saved project depends on. See deviations.md.

## 2026-11-01: chased down why the renamed plugin built as the wrong chip type, twice
First rebuild after the rename, on this Apple Silicon Mac, came out x86_64 only on every
format, VST3, AU, CLAP, and the standalone app. Traced it to `cmake` itself: the copy at
`/usr/local/bin/cmake` turned out to be an Intel build, running under Rosetta, which made it
treat x86_64 as the "native" architecture to build for, regardless of the actual chip. Found
a second, correct Homebrew install already present at `/opt/homebrew`, missing only `cmake`.
With Jim's approval, ran `/opt/homebrew/bin/brew install cmake`, deleted the stale `build`
folders, which had the old project and target names baked into their CMake cache, and
rebuilt from scratch with the new cmake. All four formats came out arm64. `DexedTests` passed.

Second problem showed up once Jim loaded it in Logic: DexedAccessible wasn't in the new
track instrument list at all. Apple's own `auval` validator opened the plugin fine for
identity, but failed to actually load it: `OpenAComponent: result: -1,0xFFFFFFFF`. The
system log pinned it exactly: macOS's AudioComponent registry had cached the plugin, at that
exact install path, from the first bad x86_64 build, and never rechecked after the file on
disk was replaced with the correct arm64 one. With Jim's approval, deleted
`~/Library/Caches/AudioUnitCache/com.apple.audiounits.cache` and tried restarting
`AudioComponentRegistrar`, but that process is protected and wouldn't terminate even for its
owning user. A full restart of the Mac cleared it for good; `auval` passed every test
afterward, and DexedAccessible showed up correctly in Logic.

## 2026-11-01: reworded the About box for the rename, and made its credits text readable
Jim's VoiceOver testing of the renamed build turned up two things: the About button's
accessible name still said "About DEXED", and the About dialog's content was still entirely
about the original Dexed. Fixed the button name. For the dialog, added the same line the
README now opens with, naming this as the accessible fork, changed the dialog's own title to
"About DexedAccessible", changed the first link from the original Dexed website to this
fork's GitHub repository, and added a third link to the releases/latest page, matching the
README and announcement.md.

Also found, while making that last change, that the dialog's whole credits block, version
number, license, and attribution to the original engine and UI authors, had only ever been
painted graphics, `g.drawMultiLineText()` in `paint()`, never a real accessible control. On
an accessibility-focused fork, that text had been invisible to VoiceOver from the start, not
something this rename broke. Replaced it with a real `juce::Label`, so VoiceOver can now
read it.

Also bumped the version number to 0.2.0 in both places that carry one, `CMakeLists.txt` and
the `VERSION` field in `Source/CMakeLists.txt`'s `juce_add_plugin()` call, matching the
0.2.0 decision above. Rebuilt, confirmed arm64 on all four formats, and `DexedTests` passed
again.

## 2026-11-01: committed, pushed, and tagged v0.2.0; macOS build failed on a GitHub runner retirement
Jim approved the commit covering everything above, `2930a9e`, pushed to `accessibility`, then
tagged and pushed `v0.2.0`. Both triggered real builds. Linux and Windows succeeded, but the
macOS job failed instantly. `gh run watch`'s annotation explained it: GitHub is retiring the
`macos-14` runner image this build pipeline asks for by name, with scheduled brownouts
through late October and November 1, and a hard cutoff on November 2, 2026, one day after this
happened. Because the macOS job failed, `Publish Release` never ran, so no release exists yet
for `v0.2.0`.

Checked `actions/runner-images` issue #13518 for the actual retirement schedule and available
replacement images: macOS 15 and macOS 15 Arm64 are current and supported. Gave Jim two
options: `macos-latest`, a rolling label that always means GitHub's current recommendation, or
pinning to a specific version like `macos-15`, matching how the Windows and one Linux job are
already pinned. Jim chose pinning. Changed `runs-on: macos-14` to `runs-on: macos-15` in
`.github/workflows/project-pipeline.yml`.

## 2026-11-01: fixed a stale CLAUDE.md line, started a v0.3.0 accessibility problem list
Fixed a line in CLAUDE.md's build section that claimed `DEXED_ID` was unused as of
that writing. It is used, in `Source/Dexed.h`, to build `DEXED_VERSION`. The line was wrong,
added in an earlier, uncommitted edit to the file.

Jim wants to switch modes for a while: collect accessibility problems found through
VoiceOver testing into a list first, and build none of them until he says so, testing spread
over several days instead of one sitting. Created `docs/0.3.0.md` to hold that list, named
for the release it targets rather than added to `docs/Plan.md`, since these are found
problems, not ordered tasks. Picked `v0.3.0` over `v0.2.1` for the next release, reasoning
from semantic versioning: new accessibility support is new functionality, not a fix, so the
middle version number should move. Jim agreed after asking for that reasoning first.

Logged the first item: in the sound selection list, VoiceOver's own arrow navigation,
VO-up, down, left, right, moves the VoiceOver cursor but not keyboard focus. Jim plans to add
further items himself using that one as a format example.

## 2026-11-10: investigated issue #1, "Parameters not correct," found and fixed one real bug for plain numeric controls
A contributor, Chessel85, reported on GitHub that the CLAP build on Windows doesn't apply
parameter changes typed into Reaper's generic parameter list; resonance set to 0.5 stayed at
1.0. VST3 on Windows worked fine. Reaper also crashed once on closing a track with the CLAP
plugin loaded, a separate symptom not yet investigated.

Traced the parameter-not-taking symptom to `Source/PluginParam.h`'s `DexedParameterAdapter`,
the class that bridges this project's own index-based parameter API to JUCE's
`AudioProcessorParameter`, added during the JUCE 8 upgrade. Confirmed by reading
`libs/clap-juce-extensions/src/wrapper/clap-juce-wrapper.cpp` that CLAP hosts call
`getValueForText()` and `getText(value, ...)` directly, independent of whatever the plugin's
current value is, whenever a value is typed into a parameter's text box. `getValueForText()`
was a stub that always returned 0 regardless of what text was typed; `getText()` ignored the
value it was asked to convert and always returned text for the processor's current value
instead. Both are genuine bugs, not guesses: confirmed by reading exactly where and how the
CLAP bridge calls them.

Added two virtual methods to the `Ctrl` base class in `Source/PluginParam.h`,
`getTextForValue(float)` and `getValueForText(const String&)`, with a default that falls back
to the old behavior (current-value text, unchanged host value), so no existing control gets
newly broken. Implemented them properly in `CtrlFloat` and the plain `CtrlDX` class, which
together cover resonance and most of the operator envelope, level, and feedback controls, the
same family of controls the reported bug hit. Left the default, old-but-not-worse behavior in
place for controls with non-numeric displays, on/off switches, "MONO/POLY," "FIXED/RATIO,"
labeled dropdowns, breakpoint note names, and master tune, since fixing those correctly means
designing a text/value conversion for each one, real design work Jim hasn't reviewed yet.
Wired the new methods through `DexedAudioProcessor::getParameterTextForValue()` and
`getParameterValueForText()` in `Source/PluginProcessor.h`/`.cpp`, matching the existing
`getParameterText()` pattern.

Built the `DexedAccessible_CLAP` target clean, confirmed the resulting binary is arm64, and
ran `DexedTests`, which passed. Not yet tested in a real CLAP host: Jim doesn't have Reaper
and is finding someone to help test on Windows. Code changes are made and build-verified but
not committed, at Jim's request, pending that real-host test. The Reaper-crash-on-close half
of the report is still unexplained.

## 2026-11-10: fixed a stale Plan section in CLAUDE.md
CLAUDE.md's Plan section said `EnvDisplay` and `PitchEnvDisplay` still needed real
accessibility handlers. Checking the actual code first, both already have one, along with
`LcdDisplay`, confirmed by `git log` showing three earlier commits that did this work,
including `869a6e2`. Updated the Plan section to mark those three done, and corrected what it
said about `AlgoDisplay`: it already has a `describeAlgorithm()` function reused by the ALGO
dial's tooltip, but `AlgoDisplay` itself still has no real accessibility handler, only a
static tooltip. Also added `VuMeter`/`VuMeterOutput`, in the same no-real-handler state,
which the Plan section hadn't mentioned at all.

## 2026-11-10: Linux CI build broken by an Ubuntu mirror outage, fixed in two commits

Linux CI stopped installing any of its apt packages at all. Root cause: `libwebkit2gtk-4.1-dev`,
in the package list only because the project used to need a web browser component it no
longer does (`JUCE_WEB_BROWSER=0`), pulls in `libsoup3`, and that package had become
unavailable on Ubuntu's mirrors, likely fallout from the `ubuntu-latest` runner moving to
Ubuntu 26.04. Since the apt install step installs every package as one batch, that one
missing package meant nothing got installed, including `libx11-dev`, which the build does
need. Dropped `libwebkit2gtk-4.1-dev` (and, while there, the unneeded `libcurl4-openssl-dev`,
since `JUCE_USE_CURL=0` too). `9d8d4e3`.

The next build still failed, missing `X11/extensions/Xrandr.h`. Checked JUCE's own package
list in `libs/JUCE/docs/Linux Dependencies.md`: `juce_gui_basics` needs
`libxcomposite-dev`, `libxcursor-dev`, `libxrandr-dev`, and `libxrender-dev`, none of which
had ever been in this project's CI list. They were likely satisfied as side effects of other
packages on the old Ubuntu image, and stopped being satisfied on Ubuntu 26.04. Also added
`libfontconfig1-dev` and `ladspa-sdk`, both required by default by other JUCE modules this
project doesn't turn off, and `mesa-common-dev`, which JUCE's doc lists alongside
`libglu1-mesa-dev` for `juce_opengl`. `7d92f85`. Confirmed Linux CI building clean afterward.

## 2026-11-14: switched issue #3's keyboard shortcuts to Command on Mac, found and fixed two real bugs
Jim confirmed the five existing shortcuts from issue #3, Command+1-6, Command+Shift+1-6,
Command+G, Command+K, Command+L, and Command+P, should use Command instead of Control on Mac,
matching Mac convention and sidestepping the Control+number conflict with Logic Pro that the
original Dexed hit. Changed every `mods.isCtrlDown()` check in
`DexedAudioProcessorEditor::keyPressed()`, `Source/PluginEditor.cpp`, to
`mods.isCommandDown()`, which JUCE maps to Command on Mac and keeps as Control on Windows, so
Windows behavior is unchanged. Updated two code comments in `Source/GlobalEditor.cpp` and
`Source/OperatorEditor.cpp` that referenced the old Ctrl shortcuts, for accuracy; no
user-facing announced text named the modifier key anywhere, so nothing else needed changing.

Jim's own testing turned up two real, pre-existing bugs, neither caused by this change:

1. Command+Shift+1 through 6 made a system beep in the standalone app and did nothing in
   Logic. Added a temporary debug print at the top of `keyPressed()` to see the actual
   keycode arriving, with Jim's explicit go-ahead first, since it meant running the app
   straight from the terminal rather than through Finder. The log showed Command+1 arrives as
   keycode 49, "1", but Command+Shift+1 arrives as keycode 33, "!" — macOS reports the
   shifted symbol above the number key, not the digit, once Shift is held, a long-standing
   quirk in how NSEvent reports characters on Mac. The existing code only matched bare digits,
   so the Shift combinations never matched anything and fell through to the OS's own unhandled-key
   beep. Fixed by also recognizing the six shifted symbols, `!@#$%^`, mapping each back to the
   operator it stands in for. Verified by keeping the debug print through this fix, at Jim's
   suggestion, and confirming `handled=1` in the log for all six combinations before removing
   the temporary line.
2. Even once the key match worked, the operator switch didn't really toggle. Found in
   `OperatorEditor::toggleOpSwitch()`, `Source/OperatorEditor.cpp`: it called
   `setToggleState(..., dontSendNotification)`, which flips the button's internal flag but
   skips notifying its listener, the very thing that applies the real change to the DX7
   operator state and the host automation parameter. This bug dates to an August 2024 upstream
   commit, long before this fork's Command-key work. Fixed by changing it to
   `sendNotification`.

Built and installed the Standalone and AU targets after each change, confirmed arm64 both
times with `file`. One process note: this build directory has `JUCE_COPY_PLUGIN_AFTER_BUILD`
set from an earlier session, so building the AU target auto-installs over
`~/Library/Audio/Plug-Ins/Components/DexedAccessible.component` without a chance to ask
first; listed every existing Dexed copy on this Mac afterward and confirmed only this fork's
own prior build, not the real upstream Dexed or either Dexed.vst3 copy, was touched. Jim
confirmed that's fine for now.

Jim tested all five shortcuts, including both toggle fixes, in the standalone app and as an
AU instrument in Logic. Confirmed working in both. Committed as `2dfe5e1`.

## 2026-11-14: announce which panel a keyboard shortcut lands on or returns to
Jim noticed VoiceOver only ever spoke the control a shortcut landed on, such as "Detune 0,"
never which operator or panel it was in. Built `announceGroupThenFocus()` in
`Source/PluginEditor.cpp`: compares the currently focused component's group to the target
group, and only announces the target's name, via
`AccessibilityHandler::postAnnouncement()`, when arriving from somewhere else; moving within
a group already focused skips the announcement. Applied to Command+1-6, Command+G,
Command+K, and Command+L. Command+Shift+1-6 (`OperatorEditor::toggleOpSwitch()`) announces
"Operator N on/off" immediately instead, explicitly without moving focus, since Jim wanted
the toggle confirmed without losing his place.

Timing bug: announcing and then moving focus in the same tick, or even via
`MessageManager::callAsync`, made VoiceOver drop one of the two messages, confirmed by
watching real `AXAnnouncementRequested` and `AXFocusedUIElementChanged` notifications with
the `event-watch` skill's `ax-watch` tool after Jim suspended the global outside-project
approval rule for this session so it could be compiled and run. Both notifications post
correctly and in order; VoiceOver itself cancels the announcement's speech when a focus
change follows too soon. Fixed with a real `Timer::callAfterDelay(1000, ...)` gap between
the two instead of a same-tick defer; 500ms still cut the announcement off, 1000ms didn't.
`AnnouncementPriority::high` alone, with no delay, did not help.

While the cartridge library is open, the rest of the main window is deliberately hidden from
accessibility (`setMainUIAccessible`), so the jump shortcuts above would announce a panel
name but land nowhere VoiceOver could follow. Blocked them while the dialog is open and
added a spoken "Press Escape to exit the cartridge library" instead of silent failure.

Command+P's own dialog, and the cartridge library, needed to announce the panel focus is
*returning* to, not just the panel it jumps to. Added `preCartridgeLibraryGroup` and
`preParamDialogGroup` to `DexedAudioProcessorEditor`, captured at the moment the shortcut is
pressed, and a `findEnclosingNamedGroup()` helper to resolve the currently focused component
to one of the six operators, Global Parameters, or the on-screen keyboard. For Command+P
specifically, had to capture that group synchronously when the key is pressed rather than
inside the delayed `parmShow()` call: in Logic Pro specifically, focus had already moved on
by the time the one-second delay elapsed, so capturing it late was landing on the wrong
panel, Operator 1, instead of wherever Jim actually was.

Found a real double-invocation bug while fixing Command+P's Escape path: JUCE's
`DialogWindow` both overrides its own escape handling and separately registers Escape as a
keyboard shortcut directly on its own close button (`DialogWindow::resized()`), so a single
Escape press fired the dialog's close logic twice. The first call correctly started the
announce-then-close sequence; the second fired immediately behind it with nothing left to
remember, closing right away and cutting the first announcement off mid-sentence. Confirmed
by temporary diagnostic logging (plain `fprintf(stderr, ...)` doesn't reach Logic's own
process output or the macOS unified log, since the AU plugin runs inside a separate
`AUHostingServiceXPC` process launchd spawns with its own stdio; had to write diagnostics
straight to a file instead). Fixed with a simple `closeRequested` guard on the dialog so a
second close request while one is already underway is a no-op.

Separate gotcha, same investigation: after rebuilding and reinstalling the AU plugin,
Logic's own plugin-hosting process can keep running the old build. Had to fully quit Logic
and force-kill the lingering `AUHostingServiceXPC_arrow` process before relaunching to
confirm a fix was really loaded, not just reopening the plugin window.

Decided not to literally force focus onto the function button on Escape, as
`docs/0.3.0.md` item 2 originally asked; Jim preferred hearing the panel name then the
control JUCE already restores focus to. See deviations.md. Also decided to ship these
announcements on Windows now via JUCE's existing `postAnnouncement`, even though that
function bypasses NVDA on Windows and speaks through raw SAPI instead, confirmed by reading
`juce_Accessibility_windows.cpp`; proper NVDA routing is separate future work. See
deviations.md.

Jim confirmed all of the above working with VoiceOver in both the standalone app and as an
AU plugin in Logic, 2026-11-14. Not yet tested on Windows or with NVDA.

Process note, unrelated to the code: partway through, Jim corrected repeated AI-speak filler
phrasing ("Honestly,", "Fair criticism.") despite existing global instructions already
covering plain language. Saved a global feedback memory and added a line to
`~/.claude/CLAUDE.md`'s "Lessons turned into rules" section: check every reply against the
`no-ai-slop` skill's "words to cut" and "patterns to cut" lists, not just drafts handed over
for editing, across all projects.

## 2026-11-15: release prep — logged the Reaper deviation, added Keybindings doc to the release
Confirmed the CLAP typed-value fix for issue #1, which bookmark.md still said was "not
committed yet," was actually already committed on 2026-11-14 as `62cd6dc` and pushed to
`accessibility`. Bookmark.md was stale on that point.

Jim decided to go ahead and release that fix now, without the Reaper test bookmark.md said
would gate it, since he hasn't set up Reaper yet and doesn't want that to hold up a release.
Logged as a deviation in docs/deviations.md.

Jim also asked for two things to go with that: be open about the untested-in-Reaper fix in
the release's own information, not just buried in a commit; and get Documentation/Keybindings.md
into the release and linked from the project's own explanation of itself.

Changes made:
- docs/deviations.md: new entry recording the decision to release the CLAP fix untested.
- README.md: added a line disclosing the untested CLAP/Reaper fix, next to the project's other
  release disclosures, and a link to Documentation/Keybindings.md, noting that attaching
  it to the release and that better documentation generally is a planned future item.
- docs/release-notes.md: new file, short blurb text for the GitHub release's own notes, same
  disclosure plus the Keybindings.md mention.
- .github/workflows/project-pipeline.yml: added a package-docs job that uploads
  Documentation/Keybindings.md as a build artifact, added it to publish-release's needs so it's
  present when the release step collects artifacts, and pointed the existing upload-to-release
  action's release_blurb_file input at docs/release-notes.md. Read that action's own source
  (surge-synthesizer/sst-githubactions) to confirm release_blurb_file is a real supported input
  and that artifacts with no declared name get uploaded automatically as release assets; neither
  had been used in this project's workflow before.

Not yet committed. Still open: what version number to use for this release; Jim hasn't
answered that yet.

## 2026-11-15: confirmed the v0.3.0 release published correctly
Checked the GitHub API for the v0.3.0 release, since this was the first release using the
new package-docs job and release_blurb_file input. Confirmed: installers for Linux, macOS,
and Windows, a source tarball, md5/sha256 checksum files, and Documentation/Keybindings.md
all present as separate downloadable assets, and the release notes body correctly show the
Reaper-disclosure text from docs/release-notes.md ahead of the usual auto-generated commit
list.

## 2026-11-15: created accessibility-refactor branch, drafted the AccessibilityHandler plan

Jim's call: branch off `accessibility` to apply JUCE's `AccessibilityHandler` class
systematically across the whole app, rather than continuing the current one-component-at-a-
time work, and see how much that improves things over VoiceOver's current behavior. Created
`accessibility-refactor` off `accessibility`, clean working tree at the time.

Surveyed the code before writing the plan, rather than guessing: grepped every `Component`
subclass for `createAccessibilityHandler()`. Already real handlers exist on `EnvDisplay`,
`PitchEnvDisplay`, `LcdDisplay`, `DXSlider` (in `Source/DXComponents.h`), `ProgramLabel` (in
`Source/ProgramListBox.h`), `OperatorEditor`, and `GlobalEditor`, each following the same
pattern: a nested `AccessibilityHandler` subclass with a live title, and for `DXSlider` a
value interface too. Five classes still have no real handler: `AlgoDisplay` and
`VuMeterBase` (used by `VuMeter` and `VuMeterOutput`) only have `SettableTooltipClient` for a
static tooltip; `CartManager`, `CartridgeFileDisplay`, `TuningShow`, and `ParamDialog` have
neither a tooltip nor a handler. `ComboBoxImage` and `ProgramSelector` are plain `ComboBox`
subclasses with no custom handler, but that is likely fine since JUCE 8.0.15 already gives
`ComboBox` real accessibility by default; left them out of the plan unless testing shows
otherwise.

Wrote the task list into docs/Plan.md as a new section, one task per component plus a VU
meter design question (how often a constantly-changing level should actually be announced),
VoiceOver testing per component, and a final side-by-side comparison against the current
`accessibility` branch before deciding whether to merge. Updated bookmark.md. No code
changed. Not yet committed; waiting on Jim before committing the branch and plan.

## 2026-11-15: AlgoDisplay gets a real accessibility handler, plus a new announce-from-anywhere shortcut

First piece of code on `accessibility-refactor`, following the plan from earlier today.
Surveyed how the current, pre-refactor design worked around `AlgoDisplay` having no real
handler: `GlobalEditor.cpp` hid the diagram from accessibility entirely
(`algoDisplay->setAccessible(false)`), because the live routing text, built by
`AlgoDisplay::describeAlgorithm()`, was piggybacked onto the ALGO dial's tooltip instead.

Flagged one choice to Jim before writing code, since it changes what gets heard where:
give the diagram its own real handler and also keep the live text on the dial's tooltip (two
stops saying nearly the same thing back to back), or move the live text onto the diagram and
trim the dial back to a short static tooltip (one stop, one description). Jim chose the
second. Implemented it: added `AlgoDisplayAH`, a nested `AccessibilityHandler` struct on
`AlgoDisplay` in `Source/AlgoDisplay.h`, following the exact pattern already used by
`LcdDisplay` in `Source/DXComponents.h` — role `label`, `getTitle()` calling
`describeAlgorithm()` live, plus a `notifyAccessibleValueChanged()` helper. Removed
`AlgoDisplay`'s now-unused `SettableTooltipClient` base and the `setAccessible(false)` call
in `Source/GlobalEditor.cpp`. The ALGO dial keeps its own approved static tooltip from
`docs/tooltip-descriptions.md` ("Chooses how the 6 operators connect to each other as
carriers and modulators"), set once rather than overwritten on every change. Wired the
existing algorithm-change and operator-switch-refresh call sites to call
`algoDisplay->notifyAccessibleValueChanged()` instead of touching the dial's tooltip.

Jim then asked for a second piece on top, in the same session: a shortcut to hear the
algorithm description from anywhere, without tabbing to the diagram, specifically to test
whether Logic would intercept it before the plugin saw it. Added
`GlobalEditor::getAlgorithmDescription()` as a small public accessor, and a new
Command+Shift+A handler in `Source/PluginEditor.cpp`'s `keyPressed()`, right alongside the
existing Command+G/K/L/P shortcuts, using `AccessibilityHandler::postAnnouncement()` the same
way the operator mute toggles already do. Reused the existing `mods.isCommandDown()` check
already used by every other shortcut here, which JUCE maps to Command on Mac and Control on
Windows automatically, so Control+Shift+A on Windows needs no separate code path.

Built all four targets (Standalone, VST3, AU, CLAP) clean, confirmed arm64 on each. Did not
rerun `DexedTests`, since this change doesn't touch parameter registration or anything the
suite covers. Jim confirmed with VoiceOver in Logic: the diagram speaks the routing
description, the dial no longer repeats it, and Command+Shift+A reaches the plugin rather
than being grabbed by Logic. Not yet committed; waiting on Jim.

## 2026-11-15: CartridgeFileDisplay and CartManager get real accessibility handlers

Second piece of work on `accessibility-refactor`. Surveyed `CartManager.h` before touching
anything: `CartridgeFileDisplay`, the small line of text showing which cartridge file the
current program is based on, had no title, no tooltip, and no handler at all — a pure
picture with a mouse-only click area that calls `file.revealToUser()`. Checked whether
VoiceOver reaches components like this through literal keyboard Tab order or through its own
accessibility-tree navigation: confirmed it's the latter, by checking that `EnvDisplay`,
`LcdDisplay`, and the `AlgoDisplay` work from earlier today are not in any explicit Tab order
and are not keyboard-focusable, yet are VoiceOver-reachable. So no Tab-order or focus changes
were needed here either.

Added `CartridgeFileDisplayAH`, following the same nested-handler pattern as `LcdDisplay` and
today's `AlgoDisplayAH`: role `label`, live `getTitle()` returning "Based on cartridge:
[filename]" or "No reference to original cartridge" depending on whether the file exists, and
a `notifyAccessibleValueChanged()` call from `setCartrdigeFile()`. Decided not to build a
keyboard equivalent for the mouse-only "reveal in Finder" action: that action only highlights
a file in Finder's own window, which has no real benefit for someone who can't see Finder
highlight it, so there is no non-visual version of it worth building.

Also found `CartManager` itself was missing the same fix `GlobalEditor` and `OperatorEditor`
already have: an explicit `group` role. Without it, JUCE's default role differs by platform,
and NVDA on Windows does not announce the panel on entry. Added the same one-line override.

Built all four targets clean, confirmed arm64 on each. Walked Jim through the keyboard steps
to actually load a cartridge, since he'd forgotten them: either arrow through the file
browser tree (which gets initial focus when the library opens) and press Return on a `.syx`
file, or move to the LOAD button and use the system's own Open File dialog. Jim confirmed
with VoiceOver that the bottom line now announces correctly after loading. Windows/NVDA not
tested. Not yet committed; waiting on Jim.

## 2026-11-15: trivial group-role fix for TuningShow, ParamDialog, and ProgramListBox; tabled the TuningShow table audit

Jim asked for the consequences of the three remaining items on the branch plan before
picking anything. Looked at each:

`ParamDialog` turned out to already be in good shape: over 70 existing `setTitle`/
`setTooltip` calls from the earlier tooltip pass, all standard JUCE sliders, combo boxes,
and buttons with their own real default accessibility, and already VoiceOver-tested, since
Command+P already announces "Function Settings" on entry. The only gap was the explicit
`group` role `GlobalEditor`, `OperatorEditor`, and `CartManager` already have.

`ProgramListBox` (the container holding 32 `ProgramLabel` cells, not the cells themselves,
which already have a real handler) already calls `setTitle()` with a real name and is
already keyboard-focusable. Same single gap: no explicit `group` role.

`TuningShow` has the same one-line gap, but its real content, a 128-row table of MIDI notes
against tuning values, is driven by a third-party component, Surge Synth Team's
`TuningTableListBoxModel`, not this project's own code. Whether VoiceOver already reads that
table row by row is unknown without testing, and fixing it if not would be open-ended work
benefiting only users who load a custom SCL or KBM tuning file, a small slice of this
plugin's use. Flagged this as a real unknown, not a quick addition.

Jim's call: do the trivial group-role fix for all three now, and put the deeper TuningShow
table question in the same category as the VU meter decision from earlier today, not to be
raised again on its own. Added the explicit `group` role to `Source/ParamDialog.h`,
`Source/TuningShow.h`, and `Source/ProgramListBox.h`, each a one-line
`createAccessibilityHandler()` override identical to the existing `GlobalEditor` pattern.
Built all four targets clean, confirmed arm64 on each. This fix has no effect on Mac, since
VoiceOver already treated the unspecified default role as a group there; it only matters on
Windows/NVDA, which is not yet tested. Not yet committed; waiting on Jim.

## 2026-11-15: Tab and Shift+Tab announce the panel name crossing borders

Jim found this while testing the merged accessibility-refactor branch: plain Tab and
Shift+Tab, unlike the Command-key jump shortcuts, never announce which panel focus just
entered, only the control's own name. Jim's reaction to the options: "I have never liked
our hand made thing," meaning the existing `announceGroupThenFocus()`/`Timer::callAfterDelay`
approach used by the Command-key shortcuts. Agreed to try a different approach for Tab and
Shift+Tab specifically, rather than extend the same hand-made mechanism.

`juce::FocusChangeListener`, registered on `Desktop`, hears about every real keyboard focus
change there is, no matter the cause. Added a new `GroupAnnouncer` implementing it: when the
newly focused control sits in a different named panel than the last one spoken, it posts the
panel's name at low announcement priority, so it queues behind VoiceOver's own announcement
of the control instead of cutting it off, the way a higher-priority announcement would.

First version fired on every focus change, not just Tab. Jim found this caused double
speaking when exploring by group with VoiceOver: VoiceOver already announces a group's name
itself when walking onto it in its own accessibility tree, and the generic listener spoke it
again when that exploration also happened to move real keyboard focus. Fixed by gating the
announcement behind a new `tabKeyMovedFocus` flag, set in `keyPressed` only for a real
`KeyPress::tabKey`, and consumed by the listener. `lastAnnouncedGroup`, already used to stop
the Command-key shortcuts repeating themselves, is shared with the new listener too, so a
Command-key jump and the resulting Tab-style announcement don't repeat each other either.

That gated version introduced a real bug, caught by Jim testing both Logic and the
standalone app: group names announced correctly in Logic but not in the standalone app.
First version of the gate also added a safety-net reset, clearing `tabKeyMovedFocus` a
fraction of a second after setting it, for the case where Tab is pressed at the very end of
the tab order and nothing actually moves. That reset and the real focus-changed notification
`GroupAnnouncer` waits for are both delivered a moment late on their own separate clocks:
Desktop posts the notification via its own `AsyncUpdater`, the reset ran on a JUCE `Timer`.
Those two races land in a different order depending on how often the host pumps JUCE's
message loop: the flag survived long enough in Logic, but the standalone app's own reset
beat the real notification and cleared it first. Removed the safety-net reset; the one thing
it guarded against, Tab at the end of the tab order, is harmless without it; at worst, the
flag waits for the next real focus change of any kind, which could rarely cause one extra,
low-priority announcement, not a wrong one.

While investigating, used the event-watch skill's `ax-watch` tool to watch real accessibility
notifications on the standalone app and an `osascript` call to send it a synthetic
Command+1. That script made the window frontmost first, which, without warning Jim first,
briefly redirected his own real keyboard input into the test window. Flagged this to Jim
right away; turned out to be Jim's own concurrent testing landing in the newly frontmost
window, not an actual disruption, but worth remembering: making a window frontmost to
drive it from a script is not purely observational the way the rest of that skill's tools
are, and needs the same warning given for anything that can seize keyboard input.

After the race fix, Jim found standalone still silent on Tab, Logic still correct. Added
temporary diagnostic logging (`fprintf` to `/tmp/dexed_tab_diag.log`, matching the existing
diagnostic pattern already used for Command+P) to both `keyPressed`'s Tab handling and
`GroupAnnouncer::globalFocusChanged`, to see the actual flag state and focus target at each
step rather than keep guessing. Asked Jim to quit and relaunch the standalone app fresh and
retest, this time without any synthetic keystrokes from this end. It worked. The log showed
every real Tab press setting the flag once, every resulting focus change consuming it once,
and correct group names on every border crossing, including Operator 6 to Global Parameters
and back, confirming the earlier standalone failure was leftover state from before the race
fix or from the frontmost incident, not a problem with the fixed code. Removed the
diagnostic logging. Built all four targets clean, confirmed arm64 on each. Not yet committed.

## 2026-11-15: released v0.4.0

Asked for my opinion on cutting another minor release, given the accessibility-refactor
work was now merged into `accessibility`. Recommended yes: four real, VoiceOver-confirmed
pieces since v0.3.0 (AlgoDisplay's live handler and Command+Shift+A, CartridgeFileDisplay's
live handler, the explicit group role for three panels, and the Tab/Shift+Tab panel-crossing
announcement), nothing half-finished, and the one open gap, Windows/NVDA testing, isn't new
or worse than what v0.3.0 already shipped with. Jim agreed.

Bumped `CMakeLists.txt` to 0.4.0, the only place the version number lives outside the
tag-derived `BUILD_ID`. Reconfigured CMake so the new version reaches generated files like
Info.plist. Built all four targets (Standalone, VST3, AU, CLAP; CLAP separately from
`DexedAccessible_All`, as usual) and confirmed arm64 on each. Ran `DexedTests` via `ctest`;
passed.

Rewrote `docs/release-notes.md`, the file the release-creation GitHub Action pulls in as the
release body, to actually describe this release's four pieces instead of only carrying over
last release's CLAP disclosure verbatim. Kept that CLAP disclosure too, since it's still
true and nobody has set up Reaper yet, but reworded it as carried over rather than new.
Updated the matching paragraph in README.md the same way, adding the Windows/NVDA
announcement-routing gap explicitly: these announcements, like the panel-landing ones from
v0.3.0, speak through Windows' own text-to-speech directly, not through NVDA.

Jim also asked to add this release's content to `announcement.md`, the gitignored local
file holding the not-yet-sent public announcement post. Added matching bullets there, in
Jim's own first-person voice to match the rest of that file: the algorithm diagram's live
speech and new shortcut, the cartridge library status line, the Tab/Shift+Tab announcement,
and the Windows/NVDA routing gap.

## 2026-11-15: added the new shortcuts to Keybindings.md for v0.4.0

Jim caught that the Keybindings.md download, attached to releases since v0.3.0, hadn't been
updated for this release's new Command+Shift+A/Control+Shift+A shortcut or for Tab/Shift+Tab
now announcing a panel's name crossing into it. Added both, in the existing Mac/Windows-
separated format: the new announce-the-algorithm shortcut alongside the other Command/
Control shortcuts, and a general Tab/Shift+Tab line above the existing cartridge-manager-
specific one, since the panel-crossing announcement applies everywhere, not just inside the
cartridge manager.

## 2026-11-15: standalone retest closes the last host gap for v0.4.0

Jim went back and specifically tested the two pieces that had only been confirmed in Logic,
AlgoDisplay/Command+Shift+A and CartridgeFileDisplay/CartManager, in the standalone app too.
Both confirmed working. Updated `docs/Plan.md`, `docs/acceptance.md`, and
`docs/release-notes.md` to say so. Every piece in this release except the group-role fix,
which has no audible effect on Mac at all, is now confirmed in both Logic and standalone.

## 2026-11-15: v0.4.0 tagged, pushed, and published

Committed the version bump and all the release-doc updates as `b964b56`, tagged and pushed
`v0.4.0`. Checked the CI run with `gh run watch` (the Homebrew path, `/opt/homebrew/bin/gh`,
same as `cmake` and `ctest` earlier this session, since none of them are on the default
PATH): `gh run list` without `--repo` returned runs from `upstream`, asb2m10/dexed, not this
fork, since gh's default repo and this directory's `origin` remote aren't the same thing;
re-ran with `--repo jhomme/dexedAccessible` and found the right runs. macOS, Windows, and
Linux all built successfully, and the release got published automatically. Confirmed with
`gh release view v0.4.0`: all three installers, both checksum files, the source tarball,
and Keybindings.md are attached, and the release notes shown on GitHub match the corrected,
host-accurate disclosures written earlier.

## 2026-11-16: comma/period group-stepping, from issue #3

Jim's spec: Comma goes to the previous group and lands on the first control, Period to the
next group, same way. Picked the fixed cycling order to match the existing Command+1-6/G/K
shortcuts' own order: Operator 1 through 6, Global Parameters, then the on-screen keyboard
(skipped when `midiKeyboard.isShowing()` is false, same guard Command+K already uses),
wrapping around at either end. Reused `announceGroupThenFocus()` and each panel's existing
`grabKeyboardFocus()` call for "lands on the first control," the same mechanism the
Command-key shortcuts already use, rather than building a second way to do the same thing.

Checked whether either key would collide with typing a literal comma or period anywhere in
the three panels this cycles through: none of Operator, Global, or the on-screen keyboard
contain a `TextEditor`, confirmed by grepping `GlobalEditor.h`, `OperatorEditor.h`, and
`DXComponents.h`. Sliders in this plugin don't accept typed numeric input at all yet (a
separate, already-known gap), so there's no text-entry anywhere these two keys could land
on by accident. No modifier required as a result.

Added Comma and Period to the existing cartridge-library block list alongside
Command+1-6/G/K, since those three panels are hidden from accessibility while the library's
open; pressing either now gets the same "Press Escape to exit the cartridge library"
message instead of silently doing nothing.

Added `#include <utility>` and `#include <vector>` to `PluginEditor.cpp`, since the new
code builds a `std::vector` of panel/focus-action pairs fresh on each keypress rather than
a second, duplicate chain of if-statements for each panel. Built all four targets clean,
confirmed arm64 on each. Added both keys to `Documentation/Keybindings.md`. Not yet tested
by Jim, not yet committed.

## 2026-11-16: comma/period testing found and fixed a real bug in findEnclosingNamedGroup

Jim tested the new comma/period group-stepping. Forward cycling with Period worked cleanly
across every panel. The cartridge-library block was confirmed separately too: pressing
Command+L, then Comma or Period right away, correctly got the "Press Escape..." message
instead of a jump, not the earlier worry about VoiceOver landing on a hidden control.

Backward cycling with Comma found a real bug: stepping onto the keyboard, then pressing
Comma again, stuck there instead of continuing on to Global Parameters. Traced it to
`findEnclosingNamedGroup()`: it asks each panel "are you an ancestor of the focused
control," using `Component::isParentOf`, confirmed by reading JUCE's own implementation to
walk up the parent chain without ever checking equality with the component itself, so a
component is never its own parent. That's fine for Operators and Global Parameters, where
landing on the panel always means landing on some slider or button inside it. The keyboard
is different: it takes real keyboard focus directly, itself, so computer-keyboard key
presses can play notes, confirmed by the existing comment above `setFocusContainerType`
earlier in this same file. So once focus is on the keyboard directly, "is this an ancestor"
is false, the function finds no current panel, and the stepping logic's fallback for "no
current panel" kicks in every time, which happened to be the same spot.

Fixed by checking "is this the panel itself" alongside "is this inside the panel" for all
three panel types, not just the keyboard, for consistency. This function is also what the
Command-key shortcuts use to remember which panel to return focus to after the cartridge
library or Function Settings dialog closes, so this fix reaches further than just comma and
period; whether it silently fixed a latent bug in those paths too is plausible but
unconfirmed, since nothing before now had reason to land real focus on the keyboard itself
right before one of those closes. Built all four targets clean, confirmed arm64 on each.
Jim confirmed fixed: the full backward cycle through every panel, including the keyboard,
now works. Not yet committed.

## 2026-11-28: closed the Comma/Period cartridge-library item as mistakenly flagged

Jim asked whether the Comma/Period-not-blocked item from the 2026-11-17 test-plan walkthrough
was a real bug or just something he'd said. Checked `PluginEditor.cpp`'s cartridge-library key
handling: the block for Comma and Period while `cartManagerCover.isVisible()` was already
there, added in the same commit that shipped comma/period group-stepping, `e063816`,
2026-11-16, whose own commit message says it was confirmed with VoiceOver that day, cartridge
block included.

Flagged the contradiction to Jim rather than assuming either side: the code already blocks
it, confirmed working the day before, but the walkthrough the next day left that exact line
unchecked and Plan.md recorded it as broken. Asked him directly whether he'd actually seen it
jump between panels or just hadn't retested that line. He decided it was a mistaken mark, not
a regression, and closed it without touching code. Updated `docs/test-plan.md`, `docs/Plan.md`,
`BOOKMARK.md`, and `docs/deviations.md` to reflect that.

## 2026-11-28: fixed the About box version string, and a related stale bundle version

Fixed the About box bug from the 2026-11-17 test-plan walkthrough: a local build (no
`BUILD_ID` passed, the kind this project's own Build instructions describe) defined
`DEXED_ID` as the literal word `DEVBUILD`, so the About box read "Version DEVBUILD build
date: ...". CI builds were never affected, since `.github/workflows/project-pipeline.yml`
always passes `-DBUILD_ID`, a date-hash on branch pushes or the tag name on a release.

Changed `CMakeLists.txt` so a local build falls back to `${PROJECT_VERSION}`, the same
0.5.0 that's bumped with every release, instead of the placeholder string, and added a new
`DEXED_DEV_BUILD` define alongside it. In `Source/GlobalEditor.cpp`, the About box text now
appends " (dev build)" when that define is set, asked of Jim first since it changes what
VoiceOver reads: Jim chose showing the suffix over a bare version number, so a local build
can't be mistaken for an official release at a glance.

While reading that code, found a second, related bug, not the one reported: `Source/CMakeLists.txt`
line 16 hardcoded the plugin's own bundle version, separate from this custom-drawn About box
text, to `"0.2.0"`, the version at the time of the rename to DexedAccessible, 2026-11-01. It
was never bumped through v0.3.0, v0.4.0, or v0.5.0, so every release's installer baked in a
wrong bundle version into the AU/VST3/Info.plist. Flagged it to Jim before touching it; he
asked to fix it now rather than log it for later. Changed that line to `"${PROJECT_VERSION}"`,
inherited from the top-level `CMakeLists.txt`'s `project()` call, so it can't go stale again.

Built locally, confirmed with `PlistBuddy`: the Standalone and VST3 bundles both now report
`CFBundleShortVersionString` 0.5.0. Confirmed with `strings` that the About box text reads
"Version 0.5.0 (dev build) build date: Nov 28 2026". All four targets, Standalone, VST3, AU,
CLAP, are arm64. `DexedTests` passed. The local build's own `COPY_PLUGIN_AFTER_BUILD` setting
copied the new binaries over Jim's existing dev copies in `~/Library/Audio/Plug-Ins`
automatically, the same as every other local build in this project; not a separate install
decision. Not yet tested by Jim with VoiceOver, not yet committed.

## 2026-11-28: added Tab stops for the LCD readout, algorithm diagram, and both envelope displays

Jim noticed Tab skips the LCD readout and the algorithm routing diagram, and asked whether
those were text controls. They're not: both already have a real accessibility handler with
role "label," the same role a plain caption gets, from earlier work. Explained why Tab skips
them anyway: neither one ever called `setWantsKeyboardFocus()`, so JUCE's keyboard-focus
traversal passes over them, the same as it would any non-interactive caption. VoiceOver's own
navigation still reaches them, since that walks the full accessibility tree, not the Tab
order.

Jim decided this is worth fixing, since NVDA on Windows leans more on Tab order than
VoiceOver's rotor does, so a control reachable only by free navigation is harder for NVDA
users to find. Found the same gap in two more displays while looking: `EnvDisplay`, the
per-operator envelope display, and `PitchEnvDisplay`, Global Parameters' pitch envelope.
Jim asked to include both.

Asked where the four should land in Tab order: appended at the end of each panel (no
renumbering of the already-tested explicit focus-order numbers already in
`GlobalEditor.cpp` and `OperatorEditor.cpp`), or inserted near their related controls
(matches visual layout, but means shifting roughly a dozen existing numbers in each file).
Jim chose appending at the end.

Added `setWantsKeyboardFocus(true)` to all four constructors: `LcdDisplay`, `AlgoDisplay`,
and `PitchEnvDisplay` in `Source/DXComponents.cpp`/`Source/AlgoDisplay.cpp`, `EnvDisplay` in
the same file. Confirmed via JUCE's own `juce_FocusHelpers.h` that any explicit focus order
greater than 0 sorts strictly before any component left unordered (`getOrder()` returns
`INT_MAX` for unordered components), so a new order number placed right after the last
existing one in a panel lands exactly where intended, before the handful of already-unordered
controls in each panel (`programSelector`, `aboutButton`, `vuOutput` in Global Parameters;
`khzDisplay`, `vu`, `opSwitch` in each operator panel), without needing to touch any of those.

Set `lcdDisplay` to 29, `algoDisplay` to 30, and `pitchEnvDisplay` to 31 in
`Source/GlobalEditor.cpp`, after Pitch Rate 4 at 28. Set `envDisplay` to 22 in
`Source/OperatorEditor.cpp`, after Keyboard Right Curve at 21. Built locally: clean, arm64
confirmed on all four targets (Standalone, VST3, AU, CLAP), `DexedTests` passed. Not yet
tested by Jim with VoiceOver or NVDA, not yet committed.

## 2026-11-28: Jim confirmed the Tab-stop and About box fixes with VoiceOver

Jim tested both pending fixes from today with VoiceOver and confirmed both pass: the About
box reads the real version instead of "DEVBUILD," and Tab now reaches the LCD readout,
algorithm diagram, and both envelope displays, landing at the end of each panel's existing
order as built. Windows/NVDA testing for the new Tab stops is still outstanding. Nothing
committed yet.

## 2026-11-28: a per-operator routing shortcut, Jim's own usability note

Converted `jims-usability-notes.md.rtf` to Markdown earlier today; started talking through
its first item: "know instantly if the operator we are working with is a modulator or
carrier and hear what the diagram says about it without having to listen to the whole
diagram explanation." Walked through the design in conversation rather than guessing at it:

- A separate shortcut, not something folded into existing focus or Tab behavior.
- Key: Command+/ on Mac, Control+/ on Windows, matching how every other shortcut here
  already picks Command vs. Control.
- Wording: Jim first said "Operator is a modulator and modulates operator 1," then shortened
  it himself to "Operator 2 modulates operator 1," matching the same clause
  `AlgoDisplay::describeAlgorithm()` already builds for that operator inside the full
  six-operator description, not new wording.
- Muted stays in, same as the full description, since Jim called it important; feedback
  stays too, since it's the same clause.
- With no operator focused: Jim wasn't sure of the exact words, so I proposed "Select an
  operator first to hear its routing." and checked "routing" was the right word rather than
  assuming. Confirmed: it's already the term this project uses for what the algorithm
  diagram shows, boxes and arrows for which operator's output feeds which other operator and
  which reach the output, and this shortcut just speaks the same thing instead of drawing it.

Implementation: refactored `AlgoDisplay::describeAlgorithm()`'s per-operator table building
and per-operator sentence building out into two shared, file-local helpers
(`computeParentIndex`, `describeOperator`) in `Source/AlgoDisplay.cpp`, so both the existing
full description and the new single-operator one are built from the same logic instead of
two copies that could drift apart. Added `AlgoDisplay::describeOperatorRouting(algo,
opStatus, uiOpIndex)`, taking `uiOpIndex` in `PluginEditor`'s own operator numbering (0 for
Operator 1 through 5 for Operator 6, matching `operators[]`) and converting it internally to
this class's reversed engine ordering. Added `GlobalEditor::getOperatorRoutingDescription()`,
mirroring the existing `getAlgorithmDescription()` pattern. Added the Command+/ handler in
`Source/PluginEditor.cpp`, right after the existing Command+Shift+A one: finds the focused
operator via the same `findEnclosingNamedGroup()` the comma/period and Command-key shortcuts
already use, and announces either that operator's routing or the "select an operator"
message. Documented in `Documentation/Keybindings.md`.

Built the standalone target locally to confirm it compiles: clean, only pre-existing
warnings. Jim confirmed working with VoiceOver. Not yet committed.

Talked through the remaining four items in `jims-usability-notes.md` one at a time, and
dropped all of them for now:

- Item 2, a shortcut for the button that compares the current sound to the original: traced
  it and found Dexed never built a COMPARE feature at all, unlike the real DX7, which can
  toggle between the voice as last loaded/saved and the edit in progress. No second buffer,
  nothing to toggle. A shortcut here would mean building that whole feature first, not just
  binding a key. Dropped.
- Item 3, jumping straight to the preset selector: confirmed it's not currently a jump
  target (Command+G lands on Global Parameters' first control, not specifically the
  selector). Suggested Command+S/Control+S as a free, unused key. Jim dropped it anyway, not
  over the key choice.
- Item 4, F1 for help: explained the two separate problems. Catching the key at all is
  uncertain once hosted in a DAW, since F1 is commonly claimed by a host's own help system
  first; untested in any host here. What it would actually do also wasn't settled: speaking
  a built-in block of help text is simple, but opening a separate document or webpage from
  inside a plugin is unusual and some hosts sandbox that. Dropped before settling either
  question.
- Item 5, renaming the Oscillator Mode button's spoken wording to "follow"/"fixed": traced
  the current behavior first. `CtrlDXOpMode::getValueDisplay()` in `Source/PluginParam.cpp`
  returns "FIXED"/"RATIO," but that text only drives the on-screen LCD simulation
  (`setParamMessage()`), not VoiceOver. Jim confirmed what VoiceOver actually says today:
  "selected" when on, nothing at all when off, coming from the toggle's generic
  checked/unchecked accessibility state (JUCE's default `ButtonAccessibilityHandler`), not
  from any text this project controls. Jim confirmed he only wants the VoiceOver wording
  changed, not the LCD text, matching the precedent already set for the keyboard scaling
  curve buttons (LCD abbreviations kept, spoken text separate). The only design found that
  reliably replaces "selected"/nothing, rather than risking a second announcement layered on
  top of it (the same double-speak class of bug fixed earlier for sliders and the envelope
  diagrams), means dropping the checked-state announcement entirely and instead speaking the
  mode as part of the control's own title, e.g. "Oscillator Mode, Follow." That's a
  reasonable design but untested in this codebase: every other live-update here
  (`AlgoDisplay`, `EnvDisplay`, `LcdDisplay`) fires `AccessibilityEvent::valueChanged`, not
  `titleChanged`, when announcing a change without a refocus, so whether a live toggle while
  already focused would speak the new word immediately, rather than needing a refocus to
  hear it, was a real open question, not something already proven. Jim dropped it before
  building it.

None of the four are closed off for good; just not being pursued right now.

## 2026-11-28: trimmed CLAUDE.md further, moved one real history gap into this log

Jim asked why CLAUDE.md keeps growing. Checked its line count over its git history: 58
lines at the start (2026-10-02), up to about 195 by mid-November, back down to 169 after
Jim's own cleanup earlier this session. The pattern: narrative about what happened and why,
rather than durable instructions, kept landing directly in CLAUDE.md instead of here, and
nothing was pruning it back out.

Scanned the current file for more of the same, at Jim's request. Found one actively wrong
spot, not just a long one: the Plan section still said `AlgoDisplay` was "Next," with only a
static tooltip and no real accessibility handler, and `VuMeter`/`VuMeterOutput` was "Same
gap, not yet scheduled." Both were already false. `AlgoDisplay` got a full handler plus the
Command+Shift+A shortcut on 2026-11-15, and `VuMeterBase` was explicitly decided out of
scope the same day. docs/Plan.md already tracks this correctly; replaced the whole Plan
section with a one-paragraph pointer there instead of trying to keep two copies in sync.

Found three more narrative passages and trimmed them:
- The Linux CI package list's explanation of the `libwebkit2gtk-4.1-dev`/`libsoup3`/Ubuntu
  26.04 incident. That story had never actually been logged anywhere, only living as prose
  in CLAUDE.md, so wrote it up properly as its own entry above, dated 2026-11-10 to match
  the commits, before cutting it down to a doc.md pointer.
- The CI paragraph's note that a rolling Nightly release used to publish on every branch
  push and was removed for failing. That one really was already in this log, around the
  2026-11-01 entries about bootstrapping or retiring Nightly, so just cut it, no write-up
  needed.
- The Remotes section's sentence on why this fork broke away from upstream in the first
  place. Could not pin down a real date for that decision; it predates this log (CLAUDE.md
  itself goes back to 2026-10-02, and the fork already existed by then), so rather than
  invent a date, just shortened the sentence to the standing rule it was really expressing:
  this fork doesn't track upstream going forward.

CLAUDE.md is 147 lines now, down from 169 at the start of this session.

## 2026-11-28: released v0.6.0

Jim asked to commit, push, and release everything from today's session: the About box
version string fix and the stale bundle version fix (already committed as `4f68f6a`), the
four new Tab stops (`1cc7f6e`), and the new Command+/ operator-routing shortcut plus the
CLAUDE.md trim, both still uncommitted at that point.

Bumped `CMakeLists.txt` to 0.6.0. Rebuilt all four targets (Standalone, VST3, AU, CLAP)
locally: arm64 confirmed on each via `file`, and `CFBundleShortVersionString` confirmed
0.6.0 via `PlistBuddy` on Standalone, VST3, and AU, directly verifying the bundle-version fix
from earlier today actually works end to end. Built and ran `DexedTests`: passed.

Rewrote `docs/release-notes.md` and the matching README.md paragraph with this release's
real content: the About box and bundle-version fixes, the Tab stops, and the new Command+/
shortcut, carrying forward the still-unconfirmed CLAP/Reaper disclosure from earlier
releases.

Committed `5a31130`, staging only the files relevant to this session's work and leaving
`.gitignore`, `jims-usability-notes.md`, and the dirty `libs/vst3sdk` submodule state
untouched, same as every commit this session. Tagged `v0.6.0` with an annotated tag
summarizing the release, pushed both the branch and the tag. No `gh` CLI available in this
environment to confirm the GitHub Actions run or the published release directly; left that
for Jim to check.

## 2026-11-28: v0.6.0's Linux CI build failed, no release went out; pinned the runner version

Jim reported CI's Linux build failed and the release didn't happen. No `gh` CLI in this
environment, but the repo is public, so GitHub's REST API answered without any
authentication for the run and job data (only the raw log text itself required admin
credentials I don't have): fetched `https://api.github.com/repos/jhomme/dexedAccessible/actions/runs/46154597793/jobs`
directly with `curl`, confirming Windows Build and macOS Build both succeeded, Linux Build
failed, and Publish Release was skipped as a result. The check-runs annotations endpoint
(`https://api.github.com/repos/jhomme/dexedAccessible/check-runs/141008378737/annotations`)
gave the exact failing line without needing the log body: line 72 of the workflow file, the
`cmake -S . -B ./build ...` configure command itself, exited 1. That rules out the new C++
from this release as the cause, since that would fail at the build line (73) or later, during
actual compilation, not at configure, and Windows/macOS compiled the same source fine.

`build-linux` runs on `ubuntu-latest`, while the workflow's own `component_version` job is
pinned to `ubuntu-22.04`. Two commits from 2026-11-10 (see that entry) already had to fix a
Linux package-list break caused by `ubuntu-latest` moving to a newer Ubuntu release; this
looks like the same kind of break recurring, not a code regression. Couldn't confirm the
exact configure-time error without the raw log, which needs admin rights on the repo to
download. Pinned `build-linux` to `ubuntu-22.04`, matching the known-working job in the same
file, as a low-risk, reversible fix rather than a confirmed diagnosis. Pushed as `0688358`
to test it.

That guess was wrong. The pinned-version push (`0688358`) failed the same way. Jim offered
to read the actual job log himself rather than hand over a GitHub token, so I gave him the
job's direct URL and told him to search the expanded "Build" step's text for "error". He
found it: `CMake Error ... Failed to build juceaide`, then, further down, the real cause,
`fatal error: X11/extensions/Xrandr.h: No such file or directory` while compiling
`juce_gui_basics.cpp` as part of JUCE's own `juceaide` helper tool, which CMake builds as a
side effect of configuring, explaining why the failure looked like a configure-time error
with no compile output visible in the annotation.

That header belongs to `libxrandr-dev`, which was already in the Linux package list, so it
was listed but not actually landing on the runner. The install step itself
(`awalsh128/cache-apt-pkgs-action@latest`) reported success regardless, meaning it can mask
a package that didn't actually get placed. Replaced that action with a plain
`sudo apt-get update && sudo apt-get install -y <packages>` step, trading away its caching
for a install mechanism with no silent-failure case.

Pushed that fix as `b1a1fa3`. The branch push went fully green on all three platforms,
confirming the real fix. Since the old `v0.6.0` tag pointed at the broken `5a31130` and
never actually published anything under it (the release job never ran), moved the tag:
deleted it locally and on `origin`, recreated the same annotated tag and message on
`b1a1fa3`, and pushed it. That tag push built all three platforms and published the GitHub
release successfully: `DexedAccessible-0.6.0-macOS.dmg`/`.zip`, `-win.exe`/`.zip`,
`-lnx.zip`, checksums, `Keybindings.md`, and the source tarball all present. v0.6.0 is
actually out now.
