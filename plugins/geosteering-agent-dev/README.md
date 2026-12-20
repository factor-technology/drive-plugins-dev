# Factor Drive Geosteering (dev)

Adds the Factor Drive geosteering copilot to Claude. Geologists use it to
read and judge geosteering job results, set up and tune Drive projects, and
frame the cross section for review, by asking in plain language instead of
clicking through the Drive web UI. It needs a Factor Drive account
(`https://drive-app-dev.factor.technology`).

## What you get

- **The geosteering skill** — how to read job results (marginals, the MPE,
  the auto-picked horizons, whether the well is in the target), set a
  project up (pilot wells, type logs, markers, alignment, dip, faults), and
  tune a run.
- **The cross-section skill** — drives your browser to frame and tidy a
  project's Profile scene ("make U-178 look good for the morning meeting")
  and capture a presentable image. Needs Claude's browser access; sits idle
  without it.
- **The Factor Drive connector** — the actions you would otherwise take in
  the Drive web UI: list and read projects and results, upload logs and
  surveys, edit job parameters, and run, rerun, or reset jobs.

## Install

- **From Claude's plugin directory:** find **Factor Drive Geosteering (dev)** and add it.
- **From a plugin file:** drag the `.plugin` file into a new Claude chat and
  click **Save plugin** on the card that appears.

Then ask for something in Drive — *"list my Factor Drive projects"* will do.
A browser window opens the first time, for you to sign in to Factor Drive.
Nothing is installed on your computer and there is no key or token to paste.

## What it can do in your Drive account

**Read.** Your Drive projects, wells, logs, surveys, interpretations, WITSML
settings and job results.

**Create and change.** It can create, copy, import and export projects. It can
upload or replace surveys, well plans, gamma-ray logs, type logs, structures and
background images. It can change formation markers, alignment, dip, azimuth,
faults, job parameters, interpretations, target lines, and a well's data source,
WITSML, email and notification settings. An upload or an edit replaces the value
that was there.

**Run and reset jobs.** It can start a run or an alignment, set runs to start
automatically when new data arrives, and stop and reset a job. `reset_job`
clears the job's saved computation. You can run the job again, but you cannot get
the cleared state back. `reset_job_params` sets the tuning parameters back to
their defaults and does not keep your values.

**Delete.** These tools delete data:

| Tool | What it deletes |
| --- | --- |
| `delete_project` | A project and its job results. If no other project uses its well, also the well with its survey, log and plan |
| `clear_well_data` | The active well's survey and gamma-ray log |
| `delete_active_trajectory` | The active well's survey |
| `delete_active_log` | The active well's gamma-ray log |
| `delete_well_plan` | The active well's plan |
| `delete_pilot_well` | A pilot well with its log and formation markers |
| `delete_interpretation` | A saved interpretation |
| `delete_target_line` | The drawn target line |
| `delete_structure` | The structure you gave the project |
| `delete_seismic_image` | The background image and its placement |
| `delete_param_block` | One block of job parameters |

**Drive has no undo for these deletes.** To get data back, you have to upload it
or enter it again, or import a project archive that you exported earlier.

Claude asks you before it runs a tool that changes or deletes data, unless you
have changed that setting. Drive marks which tools only read and which ones
replace or delete data, so Claude can tell them apart. Read each prompt before
you answer it.

## What the sign-in grants

You sign in on Factor Drive's own page, through Claude's connector (OAuth). The
page lists the permissions Claude requests, and you choose **Allow** or **Deny**:

| Permission | What it lets the tools do |
| --- | --- |
| `drive:projects.read` | Read your projects: wells, logs, interpretations, settings |
| `drive:jobs.read` | Read job status and results |
| `drive:projects.write` | Change projects and upload data |
| `drive:jobs.run` | Start runs and alignments, which use GPU time and can be billable |
| `drive:project.admin` | Delete projects and data, reset jobs, overwrite the alignment fit |
| `offline_access` | Stay signed in between sessions, renewable for 30 days |

A host can also request `openid`, which identifies your Drive account to it.

The tools run as **your** Drive user and reach only the projects you can already
open. If a tool says it lacks a permission, reconnect Factor Drive. The sign-in
page will show what is requested, so you can check it before you choose.

## What it sends, and where

- **Every tool call goes to `https://drive-app-dev.factor.technology/mcp`**,
  operated by Factor Technology. The Drive server logs each call: who made it,
  which tool, when, and whether it succeeded. You can disconnect it in Claude's connector
  settings at any time.
- **The geosteering skill reads its guidance from that same connector**
  (its `read_skill_reference` tool), so the guidance always matches the
  tools Drive serves.
- **Large LAS files go from your machine to the Drive host, over HTTPS.** The
  skill has Claude request a single-use upload address (`create_upload`) and
  send the file there with a command, from wherever Claude runs code. For a
  file you attach in the chat, the Drive server can download it from the
  address Claude supplies.
- **The cross-section skill uses Claude's browser tools** on your Drive
  project's Profile page, and takes screenshots of it when you ask for an
  image.
- **WITSML tools make the Drive server contact the WITSML servers you
  configured** in Drive, to pull live well data.
- **The plugin has no code of its own.** It has no hooks, scripts, local servers
  or background processes, sends no telemetry, and does not update itself.
  Claude keeps the sign-in token; the plugin does not store it.

Privacy policy: https://www.factor.technology/privacy · Terms: https://www.factor.technology/tos.html ·
Support: support@factor.technology

## What it can't do

The Drive tools run on the Drive server, so they cannot open a file on your
computer by its path. The file has to be attached or uploaded first.
Alignment and WITSML refreshes run in the background and are polled rather than
waited on. The steering decision stays with the geologist.

## Dev variant

This artifact points at the dev backend and is named `geosteering-agent-dev`
so it can sit alongside the production plugin. Don't hand it to a customer.

---

`geosteering-agent-dev` 1.0.2 · connector `https://drive-app-dev.factor.technology/mcp` ·
built from the drive-app monorepo with `yarn workspace agent build:plugin`.
