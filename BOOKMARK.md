# Bookmark

## Where we are
On `accessibility`, 2026-11-28. v0.6.0 is actually out now. CI's Linux Build job failed on
the first `v0.6.0` tag push; traced it down to JUCE's own `juceaide` helper tool failing to
compile during `cmake` configure on a missing `X11/extensions/Xrandr.h` header.
`libxrandr-dev` was already in the Linux package list but wasn't landing on the runner, and
the install action (`awalsh128/cache-apt-pkgs-action@latest`) reported success regardless.
Jim read the real error to me from github.com himself, since the raw log needs admin API
access I don't have and there's no `gh` CLI here. (An earlier guess, pinning the runner to
`ubuntu-22.04`, was wrong and didn't fix it; left in place anyway since it's a reasonable
version.)

Fixed by replacing that install action with a plain `sudo apt-get update && sudo apt-get
install -y <packages>` step, committed as `b1a1fa3`, which went fully green on all three
platforms. Since the original `v0.6.0` tag pointed at the broken commit and never actually
published anything, moved it: deleted the old tag, recreated the same annotated tag and
message on `b1a1fa3`, pushed it. That tag push built clean and published the release:
`DexedAccessible-0.6.0-macOS.dmg`/`.zip`, `-win.exe`/`.zip`, `-lnx.zip`, checksums,
`Keybindings.md`, and the source tarball are all on the Releases page now.

See docs/Plan.md and docs/log.md, 2026-11-28 entries, for full detail, including the earlier
v0.6.0 feature work (About box fix, stale bundle version fix, four new Tab stops, the new
Command+/ shortcut) and the CLAUDE.md trim, both from earlier today and unaffected by this.

## Before that
Earlier on 2026-11-28: released v0.6.0 (committed as `5a31130`, tagged and pushed as
`v0.6.0`): the About box version string fix, the stale bundle version fix, four new Tab
stops (LCD readout, algorithm diagram, both envelope displays), and a new Command+/
(Control+/ on Windows) shortcut that announces just the focused operator's own routing
instead of the full six-operator description. Bumped `CMakeLists.txt` to 0.6.0, rewrote
`docs/release-notes.md` and the matching README.md paragraph. Local build clean, arm64
confirmed on all four targets, bundle version confirmed 0.6.0 on Standalone/VST3/AU,
`DexedTests` passed. Also trimmed CLAUDE.md further that day, at Jim's request after he
asked why it keeps growing: fixed a stale Plan section that still claimed `AlgoDisplay` and
`VuMeter` needed accessibility handlers, weeks after both were settled, and moved three
history-narrative passages into docs/log.md or cut them where already logged there. 147
lines, down from 169. Superseded above: the release itself turned out not to have actually
published, since CI's Linux Build job failed.

On 2026-11-17, Jim ran the full `docs/test-plan.md` walkthrough himself, in
both the standalone app and Logic (VST3 and AU), and filled in a result and note for almost
every check. Most of it passed clean, including every Command-key jump shortcut, the whole
cartridge library flow, and Function Settings.

Reviewed his results and found two real bugs. One is still open, unchecked in
`docs/Plan.md`: the panel-name announcement from the `GroupAnnouncer` work sometimes
doesn't fire when Tab or Shift-Tab crosses into the on-screen keyboard group, more so in
Logic. Not fixed yet.

The other, the About box showing "DEVBUILD" and a build date instead of a real version
number, is fixed as of 2026-11-28, pending Jim's VoiceOver test. A local build now falls
back to the real project version plus "(dev build)" instead of the literal word
"DEVBUILD"; CI builds are unchanged. Also fixed a second, related bug found along the way:
the plugin's own bundle version was hardcoded to "0.2.0" in `Source/CMakeLists.txt` and
never bumped since v0.2.0; it now tracks the project version automatically. Confirmed in a
local build: all four targets report 0.5.0, build clean, arm64 confirmed, `DexedTests`
passed. Not yet committed.

A third item from that walkthrough, Comma/Period not being blocked in the cartridge
library, turned out not to be a real bug: the code already blocks both keys there, added
and confirmed with VoiceOver on 2026-11-16. The test-plan line was mistakenly left
unchecked. Closed, 2026-11-28. See deviations.md.

Checked off one item that was really a duplicate: `docs/test-plan.md` line 206, arrowing
past the cartridge library's last control, holds true using VoiceOver's own navigation, the
same result as the item above it; not separately confirmed for plain arrow keys.

A few other things came up in Jim's notes that aren't bugs yet, just open questions: whether
the on-screen keyboard's two scroll buttons are supposed to block VoiceOver's interact
command from going "into" the group (section 4), and whether the LCD readout and the
algorithm routing diagram being skipped entirely by Tab (section 2) match what was actually
intended, since both are reachable another way (a shortcut, or VoiceOver's own navigation)
but not by Tab.

Nothing from this session is committed. `docs/test-plan.md` and `docs/Plan.md` both have
uncommitted edits.

## Before that
On `accessibility`, 2026-11-16, building comma/period group-stepping from issue #3. Jim's
spec: Comma jumps to the previous named panel, Period to the next, landing on the panel's
first control. Cycles through Operator 1 through 6, Global Parameters, and the on-screen
keyboard (when showing), wrapping at either end, in the same order the Command+1-6/G/K
shortcuts already use, and reuses `announceGroupThenFocus()` and each panel's own
`grabKeyboardFocus()` for the announcement and the landing, rather than a second mechanism.
No modifier needed, since neither panel group has a text field for either character to
type into. Blocked while the cartridge library is open, same as Command+1-6/G/K, with the
same "Press Escape to exit the cartridge library" message. `Source/PluginEditor.cpp`.
Added both keys to `Documentation/Keybindings.md`.

Jim's testing found a real bug: stepping backward with Comma onto the keyboard, then
pressing Comma again, stuck there instead of continuing to Global Parameters. Root cause:
`findEnclosingNamedGroup()` only checked whether a panel was an ancestor of the focused
control, never whether the panel was itself the focused control, which is exactly the
keyboard's case, since it takes focus directly so computer-keyboard key presses can play
notes. Fixed by also checking "is this the panel itself" for all three panel types. That
function is shared with the Command-key shortcuts' own return-to-panel logic, so the fix
reaches further than just this feature. Confirmed fixed, 2026-11-16: full forward and
backward cycling through every panel works, and the cartridge-library block was separately
confirmed too. Local build clean, arm64 confirmed on all four targets. Not yet committed.

Committed `e063816`, pushed. Preparing v0.5.0 to carry this: bumped `CMakeLists.txt` to
0.5.0, rewrote `docs/release-notes.md`, the matching README.md paragraph, and
`announcement.md`. Local build clean, arm64 confirmed on all four targets, `DexedTests`
passed. Not yet tagged or pushed.

Issue #3 closed on GitHub, with a thank-you comment to Alex (hmc6505), who suggested and
helped test this feature. The preset save/picker tab-order fix he also raised: Jim's call,
2026-11-16, not pursuing it. See deviations.md.

Jim asked to flag that VoiceOver sometimes doesn't follow a real focus move, but couldn't
pin down which feature "it" refers to during this conversation. Wrote `docs/test-plan.md`,
a full numbered walkthrough of everything built so far, so Jim can run it himself and
rediscover the exact case while testing, rather than guess at it now. See `docs/Plan.md`'s
"Flagged, not yet described precisely" section.

## Before that
Released v0.4.0 from `accessibility`, 2026-11-15: the whole accessibility-refactor batch
(`AlgoDisplay`'s live handler and Command+Shift+A, `CartridgeFileDisplay`'s live handler,
the explicit group role on `TuningShow`/`ParamDialog`/`ProgramListBox`, and the Tab/Shift+Tab
panel-crossing announcement), plus the still-carried-over, still-untested-in-Reaper CLAP
typed-value fix from v0.3.0. Rewrote `docs/release-notes.md` and the matching README.md
paragraph, including the Windows/NVDA announcement-routing gap: these announcements speak
through Windows' own text-to-speech directly, not through NVDA. Jim re-tested in standalone
the two pieces only confirmed in Logic before; both passed, closing the host gap for every
piece except the group-role fix (no Mac-audible effect). Caught and fixed a real overclaim
in `docs/release-notes.md`'s first draft along the way, which had said all four pieces were
confirmed in both hosts before that was actually true. Committed `b964b56`, tagged and
pushed `v0.4.0`. CI built macOS, Windows, and Linux successfully and published the release:
all three platform installers, checksums, the source tarball, and Keybindings.md are all
attached, and the release notes on GitHub show the corrected, host-accurate disclosures.
Not yet tested by Jim in a DAW beyond the Logic/standalone testing already done per piece.

`VuMeterBase` and a real audit of `TuningShow`'s tuning table (third-party code, unknown
VoiceOver behavior, benefits only custom SCL/KBM users) are both out of scope and not coming
up again on their own; see docs/Plan.md. Windows/NVDA testing for the whole v0.4.0 batch is
still outstanding, and can't happen until Jim has a Windows machine with it installed.

## Before that
The accessibility-refactor branch itself: applied JUCE's `AccessibilityHandler` class
systematically across the whole app, instead of the one-component-at-a-time approach used
before, in four pieces. First, `AlgoDisplay` got a real handler following the `LcdDisplay`
pattern, moved its live routing description off the ALGO dial's tooltip onto the diagram
itself so the same text wasn't heard twice, and added the Command+Shift+A shortcut.
Second, `CartridgeFileDisplay` got the same kind of real handler, and `CartManager` got the
explicit group role already used by `GlobalEditor` and `OperatorEditor`. Third,
`TuningShow`, `ParamDialog`, and `ProgramListBox` all got that same explicit group role.
Jim confirmed each piece with VoiceOver as it was built, then did a full pass over the whole
branch compared against `accessibility` and decided to merge it (fast-forward, `d053d81`).

Kept `accessibility-refactor` alive after that merge, rather than deleting it, because Jim
found something else worth a closer look while testing: plain Tab and Shift+Tab crossing
panel borders didn't announce the panel's name the way the Command-key jump shortcuts do.
Fourth piece, on that same branch: fixed it with a new `GroupAnnouncer`, a
`juce::FocusChangeListener` that hears any real keyboard focus change, rather than extending
the Command-key shortcuts' own hand-made mechanism, which Jim said he'd never liked. Found
and fixed two real bugs along the way: a timing race between two separately-scheduled
callbacks that made an early version work in Logic but not the standalone app, and, after
fixing that, a one-off standalone failure that turned out to be stale state from before the
fix, confirmed harmless with temporary diagnostic logging. Also, while testing with the
event-watch skill, a script that made the standalone app frontmost briefly redirected Jim's
own real keyboard input into it without warning him first; flagged immediately, turned out
harmless. Jim confirmed the fix working with VoiceOver in both Logic and the standalone app,
then approved merging it into `accessibility` (fast-forward, `d131138`) and deleting
`accessibility-refactor`, locally and on GitHub, its purpose served.

## Before that
GitHub issue #3, keyboard navigation shortcuts: switched the five existing shortcuts from
Control to Command on Mac (Windows keeps Control, unchanged), and fixed two real,
pre-existing bugs found while testing the switch. Committed as `2dfe5e1`.

On top of that, in the same session: VoiceOver now announces which panel a shortcut lands
on or returns to, not just the control it lands on, such as "Operator 3" before "Detune 0."
Covers Command+1-6, Command+Shift+1-6 (announces on/off without moving focus), Command+G,
Command+K, Command+L, and Command+P, plus closing the cartridge library or the function
dialog by Escape or by its own Close button. Along the way, fixed a real bug where the
cartridge library's jump shortcuts announced a panel but landed nowhere (now blocked with a
spoken "press Escape to exit" message instead), and a real JUCE double-invocation bug where
a single Escape press closed the function dialog twice, cutting its own announcement off.
Decided to announce context instead of forcing focus onto the function button, Jim's
preference after testing; and to ship these announcements on Windows now even though that
path bypasses NVDA, with proper NVDA routing as separate future work. Both decisions in
deviations.md. Jim confirmed working with VoiceOver in standalone and in Logic (AU). Not yet
tested on Windows or with NVDA. Full account in docs/log.md, entry dated 2026-11-14. Not yet
committed.

Still open from issue #3: comma/period group-stepping, and the preset save/picker
tab-order fix, neither started.

Separately, GitHub issue #1, "Parameters not correct," the CLAP build on Windows not
applying typed parameter values in Reaper. Found and fixed the real cause for plain numeric
controls; switches, note names, labeled dropdowns, and master tune still need their own
design pass. Built clean, confirmed arm64, `DexedTests` passed. This was committed on
2026-11-14 as `62cd6dc`, correcting this file's earlier note that it was being held back.
Jim decided on 2026-11-15 to release it without waiting for the Reaper test, since he hasn't
set up Reaper yet; see deviations.md. The separate Reaper-crash-on-close part of the report
is still unlooked-at. Full account in docs/log.md, entries dated 2026-11-10 and 2026-11-15.

Today, 2026-11-15, released v0.3.0 from `accessibility`: the Command-key shortcut switch,
panel-context announcements, and the CLAP typed-value fix, which went out without a Reaper
test since Reaper isn't set up yet, disclosed plainly in README.md and the release notes.
Also attached Documentation/Keybindings.md to the release as its own download, via a new
package-docs job in `.github/workflows/project-pipeline.yml`. Local build confirmed clean,
arm64, `DexedTests` passing before committing. Committed `26326bf`, tagged and pushed
`v0.3.0`. Confirmed published: all three platform installers, the source tarball,
checksums, and Documentation/Keybindings.md are all on the release page, and the release
notes show the Reaper disclosure correctly. Not yet tested by Jim in a DAW.

Before that: closed out PR #2, a contributor's keyboard-focus fix, after chasing down an
unrelated Linux CI failure that looked at first like the PR had broken something. It hadn't;
the Linux build's own package list was broken by an Ubuntu runner image change. Fixed in two
commits. Also found the PR's commit message overstated what it built: it claims computer-
keyboard note-playing works, but that's not wired up. Logged it as item 3 in `docs/0.3.0.md`
and said so in a PR comment, without reverting the PR itself.

Also fixed a stale part of this file's own Plan section: it said `EnvDisplay` and
`PitchEnvDisplay` still needed accessibility handlers, but both already have them, confirmed
by `git log`. Corrected it, and pointed the real next display task at `AlgoDisplay`, which
still only has a static tooltip, plus `VuMeter`/`VuMeterOutput`, the same gap, which the
Plan section hadn't mentioned at all. See docs/log.md, entry dated 2026-11-10.

## v0.3.0: collecting accessibility changes, not building yet
Jim is gathering a list of accessibility problems to fix before building any of them,
spread over several days of VoiceOver testing rather than one sitting. The list lives in
`docs/0.3.0.md`. Four items so far: VoiceOver's own arrow navigation in the sound list
not moving keyboard focus with it; Escape in the function dialog not returning focus to the
function button; the on-screen keyboard having no real per-key accessibility and no
computer-keyboard note-playing despite JUCE supporting it; and no way to type an exact
number into a slider with the keyboard, the way Surge XT's "Edit Value" lets you press
Enter, type a number, and press Enter again to commit. Confirmed that Surge feature is real
by reading Surge's own docs; building the same here would mean a new popup component, since
JUCE's own built-in slider text box is reportedly hard to make accessible.

## What's next
1. Fix the three bugs found during the `docs/test-plan.md` walkthrough: the intermittent
   keyboard-group announcement, the About box's version string, and Comma/Period not being
   blocked in the cartridge library. See `docs/Plan.md`.
2. Settle the open questions from the same walkthrough: whether the on-screen keyboard's
   interact-command behavior is intended, and whether Tab skipping the LCD readout and the
   algorithm routing diagram entirely matches what was actually intended.
3. Get Jim set up to test the CLAP parameter fix in Reaper, then commit it if it works.
4. Look into the Reaper-crash-on-close half of issue #1.
5. Jim keeps adding accessibility problems to `docs/0.3.0.md` as he finds them. Nothing in
   that list gets built until he says so.
6. Send the announcement (announcement.md, gitignored, not committed) now that v0.2.0 is
   confirmed real. Still sitting unsent.
7. Track two, still not started: branch off `accessibility` and build a standalone Dexed
   user guide from the "mixed" and "fully relevant" sections in
   `docs/dx7-manual-hardware-sections.md`, with a glossary for newcomers to synthesis.
8. Jim said he'll get a real Apple Developer Certificate "soon," which would let future Mac
   releases be signed, removing the Gatekeeper warning. Not scheduled yet.
9. Better documentation overall, beyond Keybindings.md, is a planned future item. Not
   scheduled yet.

## Not pursuing an upstream PR for now
asb2m10 closed our earlier crash-fix PR after upstream's own incompatible refactor. Jim's
call: keep developing on this fork, revisit only if there's a natural pause worth spending on
it. See docs/deviations.md.
