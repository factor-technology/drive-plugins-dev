# Factor Drive plugins

A Claude plugin marketplace published by [Factor Technology](https://factor.technology),
plus the same copilot packaged for Hermes Agent ([below](#hermes-agent)).
It carries the **geosteering copilot**: the interpretation skill, the
cross-section scene-setup skill, plus a live connector to your Factor Drive
projects. Nothing is installed on your machine and there is no key to paste —
you sign in to Drive the first time a tool runs.

| Plugin | Connects to |
| --- | --- |
| `geosteering-agent-dev` | https://drive-app-dev.factor.technology |

Current release: **1.0.2**.

## Install

**Claude Desktop / Cowork** — Settings → Extensions → Plugins → **Add
marketplace**, enter `factor-technology/drive-plugins-dev`, then install **geosteering-agent-dev**
from the list.

**Claude Code**

    /plugin marketplace add factor-technology/drive-plugins-dev
    /plugin install geosteering-agent-dev@factor-drive-dev

Then ask for something in Drive — *"list my Factor Drive projects"* will do. A
browser window opens the first time, for you to sign in to Factor Drive. The page
lists the permissions requested before you choose **Allow** or **Deny**. Every
call runs as **your** Drive user and reaches only the projects you can already
open.

## What it can do in your Drive account

Reads your Drive projects, wells, logs and job results. Creates and changes projects, surveys, logs, alignment, dip, faults and job parameters. Runs, reruns and resets jobs. Can permanently delete projects and clear well data.

Drive has no undo for deletes. Claude asks you before it runs a tool that changes
or deletes data, unless you have changed that setting. Each plugin's README lists
the tools that delete data, what the sign-in grants and what is sent where:

- [`geosteering-agent-dev`](plugins/geosteering-agent-dev/README.md)

## Staying up to date

The skill reads its guidance from your Drive connector, so that part is always
current. The plugin itself — which requests the skill answers and the
connector it wires up — changes less often, but it does change. Installing
from this marketplace gives you an update channel — but **turn auto-update
on, because it is off by default for marketplaces that aren't Anthropic's
own**:

- **Claude Code** — `/plugin`, select `factor-drive-dev`, toggle
  auto-update on.
- **Either host, declaratively** — in `~/.claude/settings.json`:

      {
        "extraKnownMarketplaces": {
          "factor-drive-dev": {
            "source": {"source": "github", "repo": "factor-technology/drive-plugins-dev"},
            "autoUpdate": true
          }
        }
      }

  Administrators can push the same block through managed settings to enable it
  fleet-wide.

Updates are applied **at startup**, so a release lands on the next restart, not
mid-session. Without auto-update, run `/plugin` and update by hand.

## What it can't do

The Drive tools run on the Drive server, so they cannot open a file on your
computer by its path. The file has to be attached or uploaded first.
Alignment and WITSML refreshes run in the background and are polled rather than
waited on.

## Hermes Agent

- [`hermes/factor-drive-dev/`](hermes/factor-drive-dev/README.md) connects to https://drive-app-dev.factor.technology

Each package's README has its install steps. Hermes doesn't read this repo's
marketplace manifest, so auto-update doesn't apply: its catalog pins a commit.

---

Generated from the drive-app monorepo by `yarn workspace agent
build:marketplace` — edit the sources there, not this repo. MCP server key:
`factor-drive`.
