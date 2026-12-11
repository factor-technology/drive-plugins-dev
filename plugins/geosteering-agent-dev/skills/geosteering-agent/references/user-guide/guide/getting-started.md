<!-- published at /help/guide/getting-started.html on the Drive host -->

# Your First Project

This walkthrough takes a new project from creation to a computed interpretation. Each step links to the full reference page for that part of the app.

## What you need

- A **pilot (offset) well log** as a LAS file containing a gamma-ray curve, plus the formation top depths for that well.
- The **active well's trajectory** (a CSV with MD, inclination, azimuth) and its **LWD gamma log** (LAS) — or a WITSML server that publishes them, or an MWD provider who can email them (email also accepts Excel trajectories).
- The **vertical-section azimuth** and a rough idea of the formation dip (or a prior structure).

## 1 · Create the project

On the [Projects page](./projects-page.md), choose **Add Project**. On the New project page pick an owner (yourself, or a group you can write to), a unique name, an optional description, and the **Spatial Measurements** unit (feet or meters), then press **Create project**. The new project will open on its Setup tab.

The Setup tab guides you through the six stages below; the All options link under each stage's title opens the full panel described here, and **Back to the guide**, in the same place, returns to the questions. The **Guided | All options** control above the list of stages opens every stage on its full panel.

## 2 · Pilot well

In [Setup step 1](./setup/pilot-well.md), upload the pilot's LAS file and pick the gamma-ray curve. Then fill in the **Formation Tops** grid: name, color, and depth (**TVDTL** — type-log TVD, positive down) for each top, and tick **Target** on the one the well is steering in. You can paste tops straight from a spreadsheet.

## 3 · Active well

In [Setup step 2](./setup/active-well.md), say whether you have a well plan (on a well still to be drilled it lets Drive lay out the cross section before the first survey arrives), then choose a data source:

- **Manual File Upload**: upload the trajectory CSV and the LAS gamma log (and optionally a well plan).
- **WITSML Connection**: pick a server, well, wellbore, trajectory, and log curve. Polling will start once the well is set to receive data, and the project will run by itself once its Automatic runs are on; the first Run on the Run Job step can turn them on.
- **Email**: generate the well's email address and have your MWD provider send LAS/CSV/Excel attachments to it.

## 4 · Dip and azimuth

In [Setup step 3](./setup/dip-azimuth.md), accept or set the **VS Azimuth**, then give the computation its dip prior: either an **apparent dip** (90° = horizontal; use your best estimate from offset data) with a curvature limit, or an uploaded **prior structure** polyline.

## 5 · Align logs

In [Setup step 4](./setup/align-logs.md), press **Auto-align Logs**. Drive will find the depth datum (and gamma scale/offset) that best maps the pilot log onto the active log, corroborated across multiple depth windows, and will set the first MD to compute. Review the result visually — alignment is the calibration everything else depends on. You can also set the fit parameters by hand.

## 6 · Job parameters

[Setup step 5](./setup/job-parameters.md) shows the tolerances the computation balances — log tolerance, dip tolerance, faults, pruning, resolution. The defaults are sensible; for a first run, leave them alone.

## 7 · Run

In [Setup step 6](./setup/run-job.md), check the readiness message above the buttons, then press **Run**. Drive will open the Profile tab and show progress in the tab bar. When the job finishes, the computed interpretation will appear on the cross section.

## 8 · Read the results

On the [Profile tab](./profile.md), open **Interpretations** and switch between the **MPE** and the auto-picked alternatives (P1, P2, …); open **Marginals** to see the per-depth probability field. [Understanding the Results](./results.md) explains what you are looking at.

As drilling progresses, new data extends the interpretation: a project with Automatic runs on will extend by itself when WITSML or email data arrives; otherwise, press **Extend** after new data, as after a manual upload.
