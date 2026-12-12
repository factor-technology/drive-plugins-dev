<!-- published at /help/guide/introduction.html on the Drive host -->

# Introduction

Factor Drive is a geosteering interpretation system. Given a reference ("type") gamma-ray log from a nearby pilot well and the live gamma-ray log and survey trajectory from a well being drilled horizontally, Drive computes the depth of the top of the target formation all along the lateral — together with the uncertainty of that answer.

Rather than producing a single line on a cross section, the computation produces a full probability distribution of structure-top depth at every measured depth, the most probable structural interpretation, and a set of auto-picked alternative interpretations grouped by how much probability each group has at the bit. See [Understanding the Results](./results.md).

## Signing in

The sign-in page offers two ways in, one for each kind of account:

- **Corporate email** is for people whose company has set up Factor Drive so that they sign in with their work account, the same way they sign in to their other company applications. Enter your company email address and press **Sign in**. Drive will send you to your company's own sign-in page, where you sign in as you normally do at work. Your company's IT department manages that sign-in, so Factor Drive does not keep a separate password for you. If the sign-in page comes back with the **Corporate email** box empty, Factor Drive does not have a company sign-in for that email address. Sign in under **With existing account** instead.
- **With existing account** is for a person with an individual Factor Drive account. Enter your username and press **Next**, then sign in with your passkey or your password. On the passkey screen, **Use password instead** leads to the password field. A password sign-in will also ask for a code from your authenticator app.

If you have an individual account, we encourage you to set up a passkey. It is the recommended way to sign in: faster than a password and a code, and safer, because a passkey cannot be guessed and works only on the real Factor Drive sign-in page. On your [account page](../admin/account.md) (sidebar → your user name), choose **Set up Passkey for Faster Sign-in** and follow the steps. After that, your username and the passkey will be enough to sign in.

## How the application is organized

Factor Drive opens on the **Projects** page, a list of the projects you can see. A project is an interpretation of an active well, and several projects can share a well. From a project's row you open the project itself, which has four tabs:

| Tab | Purpose |
|---|---|
| **Setup** | Guided Setup: six stages that ask a question at a time and collect that area's files and settings under it. Under its title, every stage has a link to its full panel, such as **All pilot well options**. The **Guided \| All options** control above the list of stages switches every stage between the questions and the full panels. |
| **Profile** | The interactive cross section — the main working view for reading computed interpretations and drawing manual ones. |
| **Background** | Upload and register a background (for example seismic) image behind the cross section. |
| **Inventory** | Browse and download the project's data objects: logs, trajectories, interpretations, the latest job file and log. |

Drive also comes with a [geosteering agent](./agent.md) for Claude, ChatGPT and other AI hosts: a connector (plus a skill, on hosts that accept one) that lets the assistant read results and operate a project, with the same permissions you have. **Use Claude** and **Use ChatGPT** in the Projects page sidebar show how to start.

## The basic workflow

1. **Create a project** from the Projects page.
2. **Set up** the project in the Setup tab: upload a pilot log and enter formation tops, load the active well's trajectory and gamma log (by file upload, WITSML connection, or email), set the vertical-section azimuth and a dip prior, align the logs, and review job parameters.
3. **Run the job.** Drive computes on a GPU backend; progress appears in the project's tab bar.
4. **Read the results** on the Profile tab: the most probable explanation, the alternatives, and the per-depth marginals.
5. **Extend as drilling progresses.** New trajectory and log data — polled from WITSML, emailed in, or uploaded — extend the interpretation incrementally rather than recomputing from scratch.

## Where to go next

If you are new to Drive, read [Key Concepts](./concepts.md) first — a few terms (pilot well, top of target, TVDSS, apparent dip) have precise meanings here. Then follow [Your First Project](./getting-started.md) end to end.
