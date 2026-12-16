<!-- published at /help/guide/results.html on the Drive host -->

# Understanding the Results

A job run produces three related outputs, which are meant to be read together. A deterministic geosteering tool gives only the single best line.

## The MPE

The **Most Probable Explanation** is the single most probable trace of the target-formation top along the whole lateral. It is what the Profile tab shows when you check the **MPE** row under Interpretations → Computed.

The MPE depth at each MD is the top of the **target geologic structure** — not the bit, and not the wellbore.

## The alternatives

After every run the server also **auto-picks** alternative structure traces from the marginals. Each is a complete, coherent trace, and they are grouped by the peak of the last marginal each one ends in: **P1** is the peak with the most probability mass, **P2** the next, and so on. The Profile tab lists them under the MPE in Interpretations → Computed, each group tagged P1, P2, … beside its rows and its lead horizon labeled with its terminal depth and its share of the last marginal; see [The Cross Section](./profile.md#interpretations).

How to read them:

- If the groups cluster tightly around the MPE, the interpretation is robust — the data admits essentially one story.
- If they form **two clusters**, the data supports two competing interpretations; look at where they diverge, and what (a fault? a dip change?) distinguishes them.
- Three or more scattered groups mean high ambiguity: treat any single line, including the MPE, with caution.

A grey **P?** group collects traces that end in a lobe with under 0.1 % of the mass. When no trace can be threaded at all, the pane says so and counts the peaks of the last marginal that could not be followed back to the start of the well — a sign of a possible fault.

The picks are anchored at the current end of the wellbore: each group ends at one peak of the last marginal, so together they span the plausible depths of the structure at the bit. That makes them directly useful for the "where is the bit relative to the target *right now*" question.

## Following an alternative

The MPE is the computation's own answer. If you prefer one of the alternatives, for example because it agrees better with what the drilling team sees, you can have the computation follow it instead. Later runs will then grow the interpretation from that horizon as new data arrives.

1. **Compare it with the MPE.** On the Profile tab, open **Interpretations**. Under **Computed**, check the **MPE** row and the row of the horizon you are considering, so that both are drawn on the cross section. Hovering a row previews its horizon. To see how well a horizon fits the logs, choose its radio button: the formation bands, the correlations and the traces will hang on it. The radio button changes only the display, and the computation does not follow it.
2. **Note its name.** Each auto-picked horizon has a name such as **Auto 004**. Each run numbers its horizons afresh, so a name identifies a horizon only until the next run. If the **Computed** header says **stale**, the picks come from an earlier run. Wait for the latest run's picks, which usually appear 10 to 40 seconds after the run finishes.
3. **Choose it on the Run step.** On the Setup tab, open stage 6, **Run**, and choose **All run options**. In the **Extend existing interpretation** list, choose the name under **Auto-picked horizons**. Drive will not save anything until you press **Reset** or **Reset and Run**. The note under the list says *Reset and Run will apply this choice*, and **Extend** is disabled.
4. **Press Reset and Run.** Drive will save a copy of the horizon as a manual interpretation named after it, for example Auto 004 copy. It will then discard the computed results and start the new run at the copy's last point, at its depth. The cross section will show the copy up to that point, and the new MPE and marginals past it. The run needs gamma and survey data past that point. If the well has no such data yet, Drive will keep the choice and will not start the run. With Automatic runs on, the run will start by itself when new data arrives; otherwise press **Run** once it has.
5. **Extend as new data arrives.** Once the run has started, the **Extend existing interpretation** list will show *Auto 004 copy*, the interpretation in use. Hover over the list to see the MD the computation continues from. From then on, **Extend** and [Automatic runs](./setup/run-job.md#automatic-runs) will grow the interpretation from that horizon as new data arrives. You will not need to choose it again. A later **Reset and Run**, for example after you change a parameter, will start from the same point.

Each run still auto-picks new alternatives, with new names. On the Profile tab, the radio button, when it is on an auto-picked horizon, moves to the lead horizon of the new run's P1 after each run, whatever the computation follows. To see the horizon the computation follows, check its copy under **Manual**.

To change your mind:

- **Follow another horizon.** Choose its name in the list and press **Reset and Run** again.
- **Go back to an ordinary computation.** Choose **none** in the list and press **Reset and Run**. The whole well will be recomputed from **First MD to Compute**.

**When the list does not offer the horizon.** The list offers auto-picked horizons only while the project has computed results, not after a **Reset**, and only the latest run's horizons. A choice you have not applied will be dropped when you reload the page, or when a newer run replaces the auto-picked horizons; note the new name and choose again. A run will have no auto-picked horizons while any parameter range has **Expected faults** above 0, because the picker traces one continuous structure. In that case, draw a manual interpretation along the structure you prefer, starting at or before **First MD to Compute**, and choose it in the same list.

## Marginals

The **marginals** (Profile → Marginals) show, at each MD, the full probability distribution of the structure-top depth — displayed as a color field or as wavelets. Sharp, narrow marginals mean the data pins the structure down; broad or multi-lobed marginals mean uncertainty, and their shape tells you what kind.

A run that follows an interpretation has no marginals before the interpretation's end, and narrow ones just past it, because choosing the interpretation states that the depth at its end is known.

One caution: marginals are per-depth-station distributions. They tell you where the top may be *at each MD*, but not how those depths connect laterally — connectivity is what the MPE and the alternatives express.

## Steering versus diagnosis

Two different questions call for two different readings of the output:

- **Steering** ("where should the bit go next?") — look at the marginal at the bit, the alternatives' spread there, and your forward dip prior. Ahead of the bit there is no data: the projection follows *your prior*, not a trend extrapolated from the recent MPE.
- **Diagnosis** ("is something wrong with our model?") — look upstream: where did the marginals broaden, where do alternatives diverge, does the misfit localize at one MD (a candidate fault) or grow steadily (a dip prior or alignment issue)? See [Troubleshooting and Tuning](./troubleshooting.md).

## Trusting the result

A useful discipline when the computed interpretation says the well is persistently out of zone while the marginals stay sharp and the fit stays good: before concluding the well really is out of zone, re-examine the inputs — the marker pick, the alignment, the dip prior, a possible missed fault. The drilling team has independent evidence (ROP, gas shows, cuttings), and a sustained disagreement with them usually means one of the priors is wrong, not that the drilling team is.
