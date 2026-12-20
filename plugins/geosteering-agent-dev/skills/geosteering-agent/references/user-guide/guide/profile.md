<!-- published at /help/guide/profile.html on the Drive host -->

# The Cross Section (Profile)

The Profile tab is Drive's main working view: an interactive cross section of the lateral showing the wellbore, the gamma logs, the computed structure with its uncertainty, and any manual interpretations — with a menu bar along the top whose items each open a pane.

## Menu panes

### Scene

Overall display: the **Lateral Domain** (MD, VS, or MAPD along the horizontal axis), checkboxes for the active log, type log, correlations, cursor info, legend, project name and well name, and the **Depth axis** — **TVDSS**, **TVDTL** (type-log TVD), or **TVD** (see [depth frames](./concepts.md#depth-frames)). The **well name** checkbox is unchecked at first; it shows the project's well in a box beside the project name. To rename the well, use the [Active Well](./setup/active-well.md) step of Setup. The browser keeps both name checkboxes with the pane's other settings.

### Components

Show/hide each element of the scene: wellbore, well plan, projected trajectory, pilot wells, interpolated type logs, formations, prior structure — and the background image (uploaded on the [Background tab](./background.md)), with a crop checkbox and an **opacity** slider that fades the image so the overlays stay visible against a busy cross section.

### Zoom

Three rows of framing controls, plus a **Toe** button (center the view on the trajectory toe) and a **Reset** button (restore the default scale values, keeping the view centered):

- **Scale** — the overall zoom buttons. Zooming in converges on the wellbore at the middle of the view; zooming out keeps the view centered.
- **V Exaggeration** — the vertical stretch as a multiplier (e.g. **8.0 ×**).
- **Horizontal** — the horizontal scale in real-world units per screen inch (e.g. **1 in = 200 ft**); editing it keeps the vertical exaggeration.

Click either of the two numbers to edit it (Enter or Tab accepts the entry and moves to the next field). Together they define the cross section's scale — to match another scene, copy its two numbers. Mouse-wheel equivalents are listed under [keyboard shortcuts](#keyboard-shortcuts).

### Target

The target line is drawn by hand. The **Target Line** section has **display**, **extend** (key `t`: click along the cross section to add to the line), a color picker, a delete control, **annotate**, and **history**, which shows the superseded segments of the line; by default only the current line draws. **extend** needs a VS azimuth on the project and is unavailable once the line reaches the toe. The **Drilling Window** section draws a corridor **above** and **below** the line. The horizon extension projects the line out to an **Ending VS** — set from the well plan or the prior structure when the project has one, editable otherwise.

### Marginals

The per-depth probability field from the computation, displayed as color or as wavelets, with a choice of color tables, a dB-scale switch, and a display threshold range. See [Understanding the Results](./results.md#marginals).

### Interpretations

Two tables, side by side and alike: **Computed**, the horizons the computation produced, and **Manual**, the ones you pick by hand. Every row has the same layout — a radio button, a checkbox, a color swatch, its name — and a copy icon on a computed row saves an editable copy into Manual. The radio buttons are one group across both tables: **what the cross section follows**. The checkbox is **what it shows**. A manual interpretation on the radio is **manual mode**: its picks show for editing.

- **Following.** The row whose radio is lit is the structure the cross section hangs on: the formation bands, the log tracks' correlations and forward projections, the traces and the cursor readouts follow it. By default that is the MPE. Choose an auto-picked horizon or a manual interpretation to hang everything on it instead. After a new run an auto-picked horizon on the radio gives way to that run's most probable pick (P1); a run with no picks at all hands the radio back to the MPE. The radio button changes only the display. To have the computation follow an auto-picked horizon as the well grows, see [Following an alternative](./results.md#following-an-alternative).
- **Editing.** A manual interpretation whose radio is lit is in **manual mode**: its picks show, and you can drag a pick to move it, drag a box to select, and delete the selection. The Manual table's **none** radio is manual mode off: it is lit while the MPE or an auto-picked horizon is on the radio, and choosing it from a manual interpretation returns the cross section to the MPE. Key `m` moves the radio between the MPE and the manual interpretation that was last on it. **enable picking** (key `p`) adds picks by clicking along the log; it needs a manual interpretation on the radio (with none yet, key `p` or the **Pick** button creates the first). Moving the radio to the MPE or an auto-picked horizon ends picking.
- **Showing.** Each checkbox draws or hides its row's horizon, whatever the cross section follows and whether or not picking is on. A followed auto-picked horizon or manual interpretation is always drawn; the MPE can be hidden while the cross section still hangs on it, and its formation bands hide with it. **Select all** / **Deselect all** at the top of the pane act on every checkbox — the MPE, the auto-picks and the manual interpretations; Deselect all leaves a followed auto-pick or manual interpretation displayed (key `0` shows the MPE again). Key `0` toggles the MPE's checkbox.
- **Computed** — the [MPE](./results.md#the-mpe) heads the table, and under it come the horizons Drive auto-picks after every run, grouped by the peak of the last marginal each one ends in, by probability mass: a group's tag, **P1** for the heaviest peak, **P2** next, is to the left of its rows, which share a tint of one color. The small triangle beside the tag folds the alternatives away under the group's lead horizon. A lead row shows its end depth and the group's share of the last marginal; an alternative shows the measured depth where it forks from the lead. A grey **P?** group contains alternatives that end in a lobe with under 0.1 % of the mass. Keys `1`–`9` show or hide the lead horizon of group P1..P9. Hovering an auto-picked row previews it on the cross section. The header notes when picking is still running, when there are no picks yet, and when the picks come from an older run than the current computation.
- **Manual** — **New…**, **Import…** (a two-column CSV of MD and depth), and on each row recolor, rename, **Simplify** (on the row whose radio is lit) and delete. **Delete checked** removes every manual interpretation whose checkbox is checked (never the one whose radio is lit). **enable picking** and **snap to structure** toggle picking and snapping. Until the first manual interpretation exists the list says *No manual interpretations* and these controls stay hidden.

### Formations

Per-formation color and **Fill** checkboxes for the formation bands.

### Traces

Interpolated type-log traces — copies of the type log posted periodically along the cross section and warped onto the current interpretation, so you can read the interpreted cross section like a correlation panel. **display** shows or hides the traces (the same checkbox as on the Components pane). **curve** toggles the thin trace line, with its color picker alongside. **fill** paints each trace's full slot with color (adjacent slots tile the cross section with no gap between them), coloring every depth by its GR value through the chosen color table; the curve draws over the fill. **opacity** fades the fill so the marginals and structure show through it. The color table is shared with the [type log track](#the-log-tracks)'s fill; each view's fill turns on and off independently. **Trace throw** scales the curve's excursion; the fill is unaffected. Traces hang on the structure the cross section follows (the row whose radio is lit: the MPE, an auto-picked horizon or a manual interpretation) and appear only along the interval it covers.

### Derived

Derive a new type log by back-projecting the active log through an interpretation — useful when no good pilot exists near the lateral. The pane works from the backprojections of whatever the cross section follows (the row whose radio is lit: the MPE, an auto-picked horizon or a manual interpretation), windowed if the type-log window is on; Scene → **correlations** must be on for there to be any. Under **Method**, choose the statistic — **Mean**, **Median**, **Shallowest MD**, or **Deepest MD** — that picks the value where the interpretation maps more than one active-log sample to the same depth. The derived curve is merged into the current type log and shown in a log track with its own scale and zoom; **Settings** toggles the correlations, the initial type log, and a legend. **Save as LAS...** writes the curve in pilot TVD, calibrated so the pilot's fit params reproduce the active log. The same computation is available programmatically as the `derive_type_log` agent tool / `POST .../derive-type-log` API.

### Help

A link to this guide, and the keyboard shortcut reference (also reproduced below).

## Sharing a view

The **Share** button at the bottom right copies a link to the project: **Copy link**, or **Copy link with view settings**, which reproduces your display geometry, track settings, and Interpretations selections. Opening such a link shows a banner, *Viewing shared view settings*, with **Keep these settings** to adopt them and **Back to my view** to drop them; your own saved view is untouched until you keep.

## The log tracks

The **type log track**, the vertical track on the left edge of the cross section, shows the pilot type log (and, when shown, the active log hung beside it). Its gear icon opens the track settings: the GR display scale (**Auto Scale**, or a manual **Min**/**Max**; a manual scale also fixes the GR-to-color mapping of the color fills, on the track and traces alike), a **Color fill** of the log (on/off, **Left**/**Right** side, and color table), plus scroll coupling, the depth-axis choice, and the track width. The fill's color table is shared with the [Traces](#traces) fill; the side and the on/off switch are the track's own.

Beneath the track, **Effective Type Log** has a **show** checkbox with an MD slider (it draws the type log in effect at that MD, which on a multi-pilot project is the interpolation between pilots there) and a **window** checkbox with a ± width slider that limits the back-projected correlations to that MD window.

The **active log track**, the horizontal strip across the top, shows the active well's gamma log along the lateral. Its gear icon opens just the GR display scale and the track height.

## Editing a manual interpretation

Choose an interpretation with its radio button (Interpretations → Manual). That is **manual mode**: its picks show. Then enable **picking**, and click along the cross section to place picks. With picking off the interpretation stays editable (drag a pick, select and move blocks) as long as its radio is lit. While picking:

- Hold **alt** to auto-pick (Drive refines your pick against the data).
- Hold **f** to open a **fault** at the pick.
- Select picks or blocks and use the arrow keys to move blocks up/down, **delete** to remove, **r** to form a new block from selected picks (or merge selected blocks), **shift** to extend a selection.
- **Snap to structure** makes picks snap onto the computed structure.

A floating edit bar on the cross section mirrors these: **Manual mode**, **Pick**, and **Target** (extend the target line), then **Undo**, **Redo**, **Deselect**, and **Delete** while editing. While picking, a bar offers **Snap**, **Fault**, and **Cancel**, plus **Split** on touch devices; extending the target line ends with **Done**.

Undo/redo (Ctrl/⌘+Z, Ctrl/⌘+Shift+Z) applies to interpretation and target-line edits. A warning appears when the target line has changed elsewhere — another tab, or an automatic update — since you loaded it.

## Time travel

**Time Travel** in the menu bar shows a slider between the menu bar and the cross section. Choose the menu item again, or click anywhere outside the slider, to hide it. The slider moves over the project's finished runs, oldest on the left. The colored tick is the run on screen. It starts on the run the project shows now, which is the newest run unless the project was returned to an earlier one; the later runs then stay to its right until a run starts. Beside the slider are the date and time of the run on screen and the MD it reached. Each finished run has a tick, and the first run after a reset has a taller one. The ticks are evenly spaced, whatever the time between the runs. Point at the track to see the date, time and MD of the nearest run, and click to show that run. On a touch screen, slide a finger along the track to see each run's details, and lift it to show the run. The arrow buttons on either side of the slider step one run back or forward. When the project was reset and has not run since, the label at the right-hand end says *Now: no results since the project was reset*.

Move the slider to show the cross section as it was after an earlier run. The cross section loads when you release the mouse button or lift your finger, and until it is on screen the cross section dims and the colored tick pulses. It shows that run's marginals, MPE and auto-picked horizons over the well's current survey and logs, and Interpretations → Computed lists that run's horizons. The pilot wells, the target line and the manual interpretations are shown as they are now, and you can edit them as usual. Looking does not change the project and needs only Read access. The slider is off while picking is on, because showing another run would end picking. Drive does not save the run on screen with your view or in a share link, so opening the project again shows it as it is.

Hiding the slider does not change the run on screen. While it is an earlier run, the menu item says so, as in *Time Travel: run 34 of 35*, counting from the oldest. While the slider is hidden, point at the menu item to see the run's date, time and MD. Show the slider and move it to the newest run to see the project as it is now.

**Parameters** opens the parameters the run was computed with, read-only: its computation settings, its parameter ranges, and each pilot well's start MD, alignment and markers.

With Write access to the project, **Return to this run** returns the project to the run on screen, after you confirm. The project will go back to the run's parameters: its computation settings, parameter ranges, pilot wells' start MDs, alignment and markers, prior structure, and the interpretation the computation followed. It will also go back to the run's saved computation, so the cross section will show that run's results and the next run will continue from that run instead of starting again. The well's survey and log will not go back, and neither will the manual interpretations or the target line. The page reloads after the return, and the menu item and the bar then say which run the project was returned to.

The next run will start from the returned run, on the well's latest survey and log, and will compute only past it. When that run starts, it will discard the later runs: they will leave the slider, and the project will not be able to return to them. Until then, a later run's tooltip on the slider says *will be discarded when a run starts*, and you can go forward again: move to a later run and press **Return to this run**. **Return to the latest** puts the project back the way it was before it was first returned to an earlier run, and is never refused.

With [Automatic runs](./setup/run-job.md#automatic-runs) on, a run will start from the returned run at the next delivery from the well, whether or not the well grew, because the well already reaches past that run. The confirmation says so. Going forward again will then be possible for minutes only. Drive does not turn Automatic runs off for a return. To have time to look before a run starts, turn them off first; the project will not follow the well until you turn them on again.

**Return to this run** says **Restore parameters and reset** instead when the run's saved computation cannot be used: the well's survey or log was corrected after the run, so the saved computation no longer fits the well, or Drive no longer keeps it. Drive keeps the saved computation only for the runs since the last few resets. The button's tooltip says which applies. After you confirm, it will write the run's parameters into the project and reset the project. The next run will start again from **First MD to Compute**, or from the end of the interpretation the computation follows.

**Return to this run** is disabled, and its tooltip says why, when:

- A pilot well was added or removed, or a pilot log replaced, after the run. Drive does not keep earlier pilot logs, so set the run's parameters by hand in Setup instead, as the **Parameters** dialog shows them.
- A run is in progress or starting. Return when it finishes.
- A run was stopped in the last 10 minutes and may still be saving its computation. Try again in a few minutes.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `esc` | Cancel picking or target-line extension; clear the selection |
| `alt` (held) | Apply auto-picking while picking |
| `delete` / `backspace` | Delete selection (picks or blocks) |
| `shift` | Append to selection |
| `a` | Apply auto-picking to picks in the selection |
| `f` (held) | Open a fault while picking |
| `m` | Manual mode: move the radio between the MPE and the manual interpretation that was last on it |
| `p` | Toggle picking (adds picks to the manual interpretation whose radio is lit) |
| `r` | Make a new block from picks in the selection |
| `t` | Extend the target line |
| `↑` / `↓` | Move selected block(s) up / down |
| `Ctrl/⌘ + z` | Undo |
| `Ctrl/⌘ + shift + z` | Redo |
| mouse wheel | Scroll up/down |
| `shift` + wheel | Scroll left/right |
| `Ctrl/⌘` + wheel | Zoom in/out |
| `0` | Show / hide the computed top (MPE) |
| `1`–`9` | Show / hide the lead pick of auto-picked group P1..P9 |
