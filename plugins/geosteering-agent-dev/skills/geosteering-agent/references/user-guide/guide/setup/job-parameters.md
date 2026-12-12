<!-- published at /help/guide/setup/job-parameters.html on the Drive host -->

# Step 5 · Settings

Job parameters are **tolerances** — bounds on how far the computation may deviate from your priors to explain the gamma data. They are not direct settings of the answer. They are also coupled: tightening one pushes unexplained signal onto another mechanism (tighten dip with faults enabled, and a fault may appear to explain what dip no longer can). Adjust one thing at a time, and see [Troubleshooting and Tuning](../troubleshooting.md) for symptom-driven guidance.

## Guided questions

- **Use the defaults** answers both questions below at once: no faults, and one set of settings for the whole lateral. It will not change any setting.
- **Do you expect faults along this lateral?** **None** will leave **Expected faults** at 0. **Some** will set Expected faults to 10 on every range still at 0, and will move a project on the Small [executor](./run-job.md#other-settings) to Medium, because faults enlarge the computation. The guide then shows **Expected faults**, **Min fault throw**, **Max fault throw** and **Upward fault bias** for each range.
- **Will settings change along the lateral?** **No, one set for the whole well** is the usual case. **Yes** will show the per-range grid below, with the dip rows, for you to split the lateral at the MDs where settings change; a common case is faults on only for a stretch of the lateral.
- **Skip bad stretches of log** (optional): [ignored ranges](#ignored-ranges).

With one set of settings, the guide does not show **Log Tolerance**, **Outlier Handling**, **Dip Tolerance** or **Prune**, and it never shows the global parameters. They keep their defaults unless you change them under All settings.

## Per-range parameters

The grid has one column per MD range (**Split Range** and **Delete Range** above it add and remove ranges; the range starting at MD 0 always exists and applies wherever no later range overrides it).

| Row | What it bounds |
|---|---|
| **Log Tolerance** | How far the active gamma reading may be from the (scaled) type-log value — the 99.7% bound, in gamma units. Much of what looks like noise is real geological divergence between pilot and active well; prefer widening this tolerance over dismissing data as noisy. |
| **Outlier Handling** | **Strict** expects well-behaved readings; **Forgiving** tolerates occasional wild spikes (heavier-tailed model) — useful for noisy LWD. |
| **Dip Tolerance** | How far the local dip may wander from the dip prior. Raise it to let the data override the prior; lower it to hew to the prior. Higher values cost memory and compute — raise one step at a time. |
| **Expected faults** | Expected number of faults per 10,000 ft of lateral. **0 disables fault modeling.** If you expect faults, start at 10. |
| **Min fault throw** / **Max fault throw** | Bounds on modeled fault throw. Throws follow a power law: small throws are common, max-throw faults rare. |
| **Upward fault bias** | Prior on throw direction: 1 = all up toward the bit, 0 = all down, 0.5 = even. |
| **Prune** | How aggressively low-probability outcomes are discarded, in dB. Less pruning (or *No pruning*) preserves fidelity at the cost of memory and time. |

*Curvature* — how fast dip may change with lateral distance — is on the [Dip](./dip-azimuth.md) grid but belongs to the same family: **Unlimited** allows any bending; a tolerance forces smoother structure.

## Global parameters

| Parameter | Meaning |
|---|---|
| **Depth Resolution** | Vertical grid spacing of the computed structure. Finer resolution costs memory and time. |
| **MD Interval** | Lateral sampling interval of the computation. Coarser intervals smooth over brief gamma excursions; finer intervals react to them. |

**Reset to Defaults** restores the shipped parameter set; apparent dip and curvature belong to the Dip step and are left as they are.

## Ignored ranges

If a stretch of the active log is unusable — a tool malfunction, an obvious spike — press **Ignore…** and define **Ignore Log Ranges**: MD intervals the computation skips without editing the raw log. The ranges belong to this project, not to its well: another project on the same well keeps its own ranges. Use ignore ranges for bad data; use the tolerances above for data that is merely noisy.

::: tip Defaults first
The defaults are well-tested starting values. Run with them, look at the result, and only then tune — one parameter at a time, ideally on a [cloned project](../projects-page.md#per-row-actions) or a bounded compute range so experiments stay cheap.
:::
