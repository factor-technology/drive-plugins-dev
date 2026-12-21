# Factor Drive packages

This repo has the Factor Drive package for Hermes Agent, published by
[Factor Technology](https://factor.technology). The package adds the Factor
Drive connector to Hermes: a live connection to your Factor Drive projects that
reads, changes, runs and can permanently delete your Drive projects and well
data.

- [`hermes/factor-drive-dev/`](hermes/factor-drive-dev/README.md) connects to https://drive-app-dev.factor.technology

Current release: **1.1.0**.

Each package's README has its install steps. Hermes's catalog pins a commit of
this repo.

The connector also returns Factor Drive's geosteering skill and User Guide to
the assistant under your Drive sign-in. No package contains that text.

## Claude

The Factor Drive plugin for Claude is retired. In Claude, add the Factor Drive
connector from [Claude's connector directory](https://claude.ai/customize/connectors/id/factor-drive). If you
added the Factor Drive plugin or this marketplace, remove them, so the tools
will not appear twice.

---

Generated from the drive-app monorepo by `yarn workspace agent
build:marketplace` — edit the sources there, not this repo.
