This release fixes the About box's version string and a related bug in the plugin's own
embedded version, makes four read-only displays reachable by Tab, and adds a shortcut for
hearing one operator's own place in the algorithm:

- Fixed the About box showing the literal word "DEVBUILD" and a build date instead of a real
  version number, in any build made locally rather than by CI. It now shows the real version
  plus "(dev build)".
- Found and fixed a second, related bug while fixing that: the plugin's actual embedded
  bundle version, separate from the About box's own text, had been stuck at 0.2.0 since the
  November 1 identity rename. Every release from v0.3.0 through v0.5.0 shipped with this
  wrong version number baked into the plugin files themselves, even though the About box
  text and the GitHub release tag were both correct. Fixed to track the real version
  automatically.
- The LCD readout, the algorithm diagram, and both envelope displays already spoke a real
  description to VoiceOver, but none of them were ever reachable by Tab, only by VoiceOver's
  own free navigation or a specific shortcut. Added keyboard focus and a place in each
  panel's Tab order, after its other existing stops, to all four, since NVDA on Windows
  leans on Tab order more than VoiceOver's rotor does.
- New shortcut: Command+/ (Control+/ on Windows) announces just the focused operator's own
  place in the algorithm, such as "Operator 2 modulates operator 1," instead of the whole
  six-operator description Command+Shift+A already gives. Says "Select an operator first to
  hear its routing" if focus isn't inside any operator panel.

Confirmed with VoiceOver: the About box's corrected text, the new Tab stops, and the new
Command+/ shortcut. Windows/NVDA not yet tested for the Tab stops or the new shortcut.

This release still includes the CLAP typed-value fix from earlier releases, which has not
yet been confirmed tested in a real CLAP host such as Reaper.

Keyboard shortcuts, including the new one, are listed in Documentation/Keybindings.md, also
attached to this release as a separate download.
