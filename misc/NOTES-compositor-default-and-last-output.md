# Notes: compositor-chosen output + `LastOutput` follow-up

Context: these notes capture the changes and open questions discovered while integrating `wispd` against a local fork of `exwlshelleventloop`.

## Problem statement

Wanted behavior (mako-like):

1. If no notification stack is visible, the first popup should appear on the compositor-chosen / focused-current output.
2. If a notification stack is already visible, subsequent popups should stay on the same output as that stack.
3. If that output disappears, the stack should be reset/recreated cleanly.

Observed issue in current upstream behavior:

- Dynamic windows created with `OutputOption::None` did **not** reliably mean "let the compositor choose the output".
- In the dynamic `NewLayerShell` path, `OutputOption::None` could fall back to:
  - current surface output,
  - remembered last output,
  - first enumerated output.
- Result: first popup in an empty stack could land on the wrong output.

A second issue appeared after fixing first-popup placement:

- Even if the first popup was compositor-chosen correctly, subsequent popups using `LastOutput` could still land on the wrong output.
- Root cause appears to be that the library was not recording the **actual** output chosen by the compositor for compositor-default surfaces.

## Changes made locally

### 1. Added explicit dynamic output mode

In `layershellev/src/events.rs`:

- added `OutputOption::CompositorDefault`

Intended meaning:

- pass `None` directly to `zwlr_layer_shell_v1.get_layer_surface`
- let the compositor choose the output

Rationale:

- `OutputOption::None` was ambiguous / effectively library-default in dynamic-window creation.
- An explicit variant makes intent clearer and avoids overloading existing semantics.

### 2. Changed dynamic layer-shell creation behavior

In `layershellev/src/lib.rs` dynamic `NewLayerShell` creation path:

- `OutputOption::CompositorDefault => None`
- existing fallback logic remains for `OutputOption::None`

This made first-popup placement behave much closer to mako.

### 3. Added `wl_surface.enter/leave` tracking

In `layershellev/src/lib.rs`:

- replaced `WlSurface` no-op handling with real `Dispatch<WlSurface, ()>`
- on `wl_surface::Event::Enter { output }`:
  - update the matching unit's `wl_output`
  - refresh the unit's `zxdgoutput` from `xdg_info_cache`
  - update `last_wloutput`
  - update `last_unit_index` when appropriate
- on `wl_surface::Event::Leave { output }`:
  - clear the unit's `wl_output` / `zxdgoutput` if the leaving output matches the one stored

Rationale:

- If the compositor chooses the output for the first popup, the library must later learn which output was actually chosen.
- Without tracking `wl_surface.enter`, `LastOutput` does not have enough information to reuse the actual stack output.

## Why these changes seem warranted

### `CompositorDefault`

This seems clearly useful upstream:

- unambiguous API intent
- closer to how notification daemons like mako behave when no explicit output is configured
- useful for any client wanting compositor-chosen initial placement for dynamic layer surfaces

### `wl_surface.enter/leave` tracking

This also seems broadly useful:

- surfaces need a way to learn actual output assignment after compositor-chosen placement
- makes `LastOutput` meaningful after `CompositorDefault`
- should benefit other multi-window / sticky-output users, not just notification daemons

## Remaining concerns / review points before upstream PR

These changes are promising, but should be reviewed carefully before upstreaming.

### A. Semantics / naming

Need to confirm the preferred public name.

Candidate used locally:

- `OutputOption::CompositorDefault`

Other possible names:

- `CompositorChoice`
- `CompositorChosen`
- `Unspecified`

Current preference: `CompositorDefault`

Reason:

- communicates that no explicit output is chosen by the client
- maps directly to passing `None` to `get_layer_surface`

### B. `OutputOption::None` compatibility

Important question for upstream:

- should `None` keep old semantics for compatibility?
- or should `None` be changed to compositor-default semantics?

Current local approach:

- keep `None` as library-default / existing fallback behavior
- add `CompositorDefault` as the new explicit behavior

This is the safer upgrade path.

### C. `wl_surface.leave` edge cases

Potential concern:

- a surface may enter one output, then another, then leave one
- output membership can be subtle in multi-output arrangements

Need to validate whether clearing `unit.wl_output` / `unit.zxdgoutput` on matching `Leave` is always correct.

Questions to verify:

- Can a layer surface be associated with multiple outputs at once in practice?
- Is a single optional `wl_output` enough, or should output membership be tracked as a set?
- Is clearing on the first matching `Leave` safe for all supported compositors?

For notification-style surfaces it may be fine, but upstream should confirm it for general usage.

### D. `last_wloutput` update policy

Need to decide whether updating `last_wloutput` on every `wl_surface.enter` is the right policy.

Questions:

- Should every entered surface update `last_wloutput`?
- Or only layer-shell surfaces?
- Or only compositor-default created surfaces?
- Or only the current/active surface?

Current local behavior:

- update on `Enter`
- also update `last_unit_index` when the surface is the current one

This may be sufficient, but it should be justified in PR text.

### E. Need for tests / examples

Before upstream PR, add one or more of:

1. regression test for dynamic output selection logic
2. example demonstrating compositor-default first popup + `LastOutput` sticky follow-up
3. integration/manual test notes documenting expected compositor behavior

Even if automated Wayland integration tests are hard, at least add:

- an example in `iced_examples/` or `layershellev/examples/`
- or unit tests for output selection branches where possible

## Suggested PR framing

A good upstream PR should explain the changes as two separate improvements:

### Part 1: explicit compositor-chosen output mode

- Add `OutputOption::CompositorDefault`
- Use it to pass `None` to `get_layer_surface`
- Preserve existing `None` semantics for compatibility

### Part 2: remember actual chosen output

- Track `wl_surface.enter/leave`
- Update per-unit output metadata and `last_wloutput`
- Make `LastOutput` work correctly after compositor-chosen placement

## Manual verification checklist

Before sending PR, test at least:

1. **Empty stack / compositor-default**
   - first dynamic layer surface appears on focused/current output

2. **Sticky follow-up**
   - second dynamic layer surface using `LastOutput` appears on same output as first

3. **Explicit named output**
   - `OutputName("DP-1")` still binds correctly

4. **Output removal**
   - if chosen output disappears, no crash / invalid protocol usage

5. **No regression for multi-screen/all-screen startup paths**
   - startup `StartMode::*` behavior unaffected

6. **No regression for non-layer-shell windows/popups if applicable**
   - xdg popup / toplevel paths still behave as before

## Local downstream usage in `wispd`

Downstream integration used these assumptions:

- first popup in stack: `OutputOption::CompositorDefault`
- subsequent popups in stack: `OutputOption::LastOutput`
- stack reset on output disappearance

This matches observed mako behavior more closely than the previous approach.

## Open question for later follow-up

The library still appears not to expose actual output assignment / output-name changes cleanly through `iced_layershell` events to application code.

That is a separate possible future improvement:

- expose per-window output info / xdg-output name changes through `iced_layershell`
- allow apps to log or react to the actual output a surface is on

Not required for the initial PR, but worth noting.
