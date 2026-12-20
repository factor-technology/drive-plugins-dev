# Factor Drive for Hermes

Adds the Factor Drive geosteering copilot to Hermes Agent. Geologists use it to
read and judge geosteering job results, and to set up, tune and run Drive
projects, by asking in plain language instead of clicking through the Drive web
UI.

## What you get

- **The geosteering skill**: how to read job results (marginals, the MPE, the
  auto-picked horizons, whether the well is in the target), set a project up
  (pilot wells, type logs, markers, alignment, dip, faults), and tune a run.
- **The Factor Drive connector**: the actions you would otherwise take in the
  Drive web UI. List and read projects and results, upload logs and surveys,
  edit job parameters, and run, rerun, or reset jobs.

## Requirements

- Hermes Agent 0.21.6 or later
- A Factor Drive account (https://drive-app-dev.factor.technology)

## Install

    hermes plugins install factor-technology/drive-plugins-dev#hermes/factor-drive-dev
    hermes plugins enable factor-drive-dev

A Hermes plugin package can't ask for OAuth, so add the connector with its own
sign-in, then have Hermes ask before changes:

    hermes mcp add factor-drive-dev --url https://drive-app-dev.factor.technology/mcp --auth oauth
    hermes config set mcp_servers.factor-drive-dev.trust untrusted

The first command opens a browser window for you to sign in to Factor Drive, then
asks whether to enable the tools; answer **Y** to use them. Start a new
chat and ask for something in Drive; *"list my Factor Drive projects"* will do.
There is no key or token to paste. If you ever need to sign in again, run
`hermes mcp login factor-drive-dev`.

### Signing in on a headless machine

Sign-in returns to a local callback on the machine running Hermes. If your
browser is on a different machine, run the sign-in from Hermes Desktop, which
relays the callback for you, or follow Hermes's
[OAuth over SSH guide](https://hermes-agent.nousresearch.com/docs/guides/oauth-over-ssh). Drive doesn't offer device-code
sign-in, so `--flow device` won't work.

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

With the `untrusted` setting from the install steps, Hermes asks you before it
runs a tool that changes or deletes data. Drive marks which tools only read and which ones
replace or delete data, so Hermes can tell them apart. Read each prompt before
you answer it.

## What the sign-in grants

You sign in on Factor Drive's own page, through Hermes's connector (OAuth). The
page lists the permissions Hermes requests, and you choose **Allow** or **Deny**:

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

## When Hermes asks

With `trust: untrusted`, Hermes asks before running any tool Drive doesn't mark
read-only, such as uploads, edits, job resets and deletes. Where nobody can
answer, such as a cron job, it refuses those calls. Read-only tools run without
asking.

Your config is what Hermes uses: the server `hermes mcp add` creates replaces
the package's own, including the `untrusted` setting the package declares. That
is why the install sets it again.

## What it sends, and where

- **Every tool call goes to `https://drive-app-dev.factor.technology/mcp`**,
  operated by Factor Technology. The Drive server logs each call: who made it,
  which tool, when, and whether it succeeded.
- **The skill reads its guidance from that same connector** (its
  `read_skill_reference` tool), so the guidance always matches the tools Drive
  serves.
- **Large LAS files go from your machine to the Drive host, over HTTPS.** The
  connector's `create_upload` tool returns a single-use upload address, and
  Hermes sends the file with a terminal command.
- **WITSML tools make the Drive server contact the WITSML servers you
  configured** in Drive, to pull live well data.
- **The package has no code of its own.** It has no hooks, scripts, local servers
  or background processes, sends no telemetry, and does not update itself. The
  package does not store your sign-in token; Hermes does, at `~/.hermes/mcp-tokens/factor-drive-dev.json`.

## What it can't do

The Drive tools run on the Drive server, so they can't read files on your
computer on their own; a file has to be uploaded first. Alignment and WITSML
refreshes run in the background and are polled rather than waited on. This
package leaves out Drive's cross-section scene-setup skill, which needs Claude's
browser tools. The steering decision stays with the geologist.

## Privacy, terms and support

- Documentation: https://drive-app-dev.factor.technology/help/guide/agent.html
- Privacy policy: https://www.factor.technology/privacy
- Terms: https://www.factor.technology/tos.html
- Support: support@factor.technology

## Dev variant

This artifact points at the dev backend and is named `factor-drive-dev`
so it can sit alongside the production plugin. Don't hand it to a customer.

---

`factor-drive-dev` 1.0.2 · connector `https://drive-app-dev.factor.technology/mcp` ·
built from the drive-app monorepo with `yarn workspace agent build:plugin`.
