<!-- published at /help/guide/setup/run-job.html on the Drive host -->

# Step 6 · Run

The final step configures and launches the computation.

## Guided questions

- **Run Drive** lists what is still missing, each item linking to its stage, then the executor and **Run**. While faults are on and the project is on the Small executor, it recommends Medium, with **Use Medium**. On a project that has not run yet, on a well receiving WITSML or email data, **Run** becomes **Run and turn on automatic runs** (see [Automatic runs](#automatic-runs)). Once the project has a computed result, the step links to the cross section instead.
- **Automatic runs**, on a WITSML or email well: the project's switch.

**Extend**, **Reset**, **Reset and Run**, the compute range, the notifications and the other settings below are under All run options.

## All run options

The full panel opens on the **Run** box: a readiness message tells you whether the project can run and what, if anything, is missing, with the run buttons and **Automatic runs** under it. The run options, the notifications and autotargeting follow.

## Compute range

| Field | Meaning |
|---|---|
| **First MD to Compute** | Where the computation starts. Aligning the logs sets this automatically; otherwise start a little above where the well enters the zone of interest. The field is disabled while an interpretation is chosen under **Extend existing interpretation**, or while the computation follows an interpretation. |
| **Last MD to Compute** | Optional stop point. Typical use: test a parameter change on a short stretch before committing to a whole-well recompute. Disabled while *Compute to last MD in well* is ticked. |
| **Extrapolate trajectory distance** | Projects the trajectory this far past the last survey so gamma data beyond the last survey still yields a provisional structure ahead of the bit. 0 disables. |
| **Compute to last MD in well** | Convenience checkbox: always compute to the end of the data. |

## Notifications

Two checkboxes ask Drive to alert you when the computed interpretation indicates trouble: **Notify me if wellbore out of zone** and **Notify me if wellbore off target line**. Alerts are delivered through the channels configured on your [account page](../../admin/account.md).

## Other settings

- **Extend existing interpretation** — a list of your saved interpretations and the **Auto-picked horizons** of the latest run. [Following an alternative](../results.md#following-an-alternative) explains how to choose a horizon on the cross section and follow it. Choosing an auto-picked horizon does not save anything. When you press **Reset** or **Reset and Run**, Drive will first save a copy of it as an interpretation named after it (for example Auto 020 copy), and the copy will become the choice. The copy will leave out any part of the horizon past the last survey station. Until then the choice is kept only in the page: reloading the page, or a newer run that replaces the auto-picked horizons, will set the list back to the choice saved before, or to none. The choice is a request for the next fresh run: **Reset and Run**, or the first **Run** on a project that has not run yet, will apply it. **Extend** does not apply it, and is disabled while a choice is waiting. After that run, the step shows which interpretation the computation follows, with **Stop following**, which **Reset and Run** will apply as well; **Keep following** cancels it. Where the interpretation has points, the computation keeps the formation top close to it, and past its last point the computation continues from it. Later **Extend** runs and Automatic runs will keep following it, so you will need to choose it only once. Editing, renaming or deleting the interpretation afterwards does not change what the computation follows.

  When the run applies the choice (Reset and Run, or the first Run), Drive will also replace the parameter ranges from **First MD to Compute** to the interpretation's end with one loosened range: **Log Tolerance** and **Dip Tolerance** at 1.5 times the largest of the ranges it replaces, and **Curvature** at **Unlimited**. A range that belongs to a pilot well will stay, and Drive will loosen it instead of removing it. Drive will also add a range just past the interpretation's end, with the settings that were in force there. The grid shows these values, and you can change them like those of any range; a change reaches computed footage through Reset and Run, as for any tuning. Along the followed stretch the range's **Apparent Dip** is not used, because the dip follows the interpretation's own slope, and its **Dip Tolerance** is measured from that slope. After **Stop following** and Reset and Run, the range will keep its loose settings until you change them. A later request to follow an interpretation will treat that range as an ordinary one and multiply its **Log Tolerance** and **Dip Tolerance** by 1.5 again, so set them to the values you want before you choose the interpretation. If a run that follows an interpretation fails, first loosen that range (raise **Log Tolerance**, or set **Outlier Handling** to Forgiving) and Reset and Run.
- **Autotargeting** (experimental; a section that opens when you click its title) — proposes steering targets: enable it and set the centerline depth below top of target, the corridor above/below the centerline, and a dogleg-severity penalty coefficient.
- **Executor** — the compute tier, with its GPU memory: **Small** (24 GB, the default), **Medium** (48 GB), or **Large** (96 GB). **X-large** (180 GB) and **XX-large** (288 GB) are listed but not available yet. Use **Medium** whenever fault modeling is on (Expected faults above 0 on any range); otherwise use Small. Beyond that, go up a tier only when a run actually fails with an out-of-memory or timeout error; a generic runtime error is *not* an out-of-memory signal, and escalating the tier won't fix it.

## Automatic runs

**Automatic runs** decide whether this project runs when its well grows. With them on, each delivery from the well's WITSML or email source will start a run of this project when the well's data reaches past its last run, and a reset and rerun when the well's data was revised; the run will be in the name of whoever turned them on. With them off, the project will wait for you to press **Extend**. The switch needs Write access to the project, not to the well, and belongs to this project alone: the other projects on the well keep their own. Automatic runs will not start a run while the well's data source is manual file upload or the well is not receiving data.

A new, cloned or imported project starts with Automatic runs off. On a project that has not run yet (or was just reset), on a well that is receiving WITSML or email data, the first **Run** can turn them on once the run has started: in the guided Run step the main button says **Run and turn on automatic runs**, and the link **Run without automatic runs** keeps the run one-shot. From then on the first run is a run in progress like any other, and a delivery with new data will replace it. For a first run that must finish uncapped, choose **Run without automatic runs**, and turn them on once the run has finished. While they are on and the well is receiving data, the **Run** button is disabled, so for a deliberate run turn them off, run, and turn them on again once the run has finished. A delivery with new data will replace a run still in progress; one with nothing new will leave it alone. A WITSML run started this way is capped at nine minutes of reverse phase. When an automatic start does not go through, a banner at the top of the project page and a warning under the switch say why, for example that the user it runs as can no longer write the project. An automatic run needs **First MD to Compute**: while it is not set, a run will not start by itself until you align the logs or enter it.

## Running

- **Run / Extend** — the main button. It says **Run** on a fresh (or reset) project and **Extend** when prior computed state exists; extending continues incrementally from where the last job stopped, which is why routine updates are fast. It is disabled when there is nothing new to extend.
- **Reset** — rewinds the computation to the beginning: discards computed results (your data and settings are kept) and interrupts any running job. It does not start a run by itself.
- **Reset and Run** — reset, then recompute the whole well. Required after state-invalidating edits (notably [fit parameters](./align-logs.md#fit-parameters)) and the normal way to apply a tuning change to the entire well.
- **Clear Well Data** — deletes the active well's trajectory and log, for every project on the well. It needs Write access to the well. Confirmation required.

Starting a run opens the Profile tab, whatever the well's data source; progress appears at the right of the tab bar.
