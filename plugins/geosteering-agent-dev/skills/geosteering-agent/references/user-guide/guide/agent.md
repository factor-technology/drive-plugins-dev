<!-- published at /help/guide/agent.html on the Drive host -->

# The Geosteering Agent for Claude, ChatGPT and Other Hosts

Factor Drive ships a geosteering agent that works inside the AI assistant you already use: Claude (claude.ai, Claude Desktop, Claude Code, Cowork), ChatGPT, Microsoft Copilot, Hermes, or any other host that accepts MCP connectors over HTTP. It gives the assistant the same operations the application exposes: reading a run's results, setting up and tuning a project, alignment, reruns and resets, WITSML, archives.

It has two parts:

- **The connector** provides the tools. It is served by Drive itself at your Drive host with `/mcp` appended (for the production service, `https://drive.factor.technology/mcp`). Every host uses it, and it also tells the assistant Drive's conventions when it connects, so the agent behaves sensibly on hosts that have no notion of a skill.
- **The skill** adds the fuller guidance and the `/geosteering-agent` and `/cross-section-setup` commands. It is delivered as a plugin on Claude hosts and in the ChatGPT desktop app. Other hosts, ChatGPT in a browser among them, do without it; the connector alone is enough.

You do not install anything on your machine, and there is no token to paste. The first use opens your browser to sign in to Drive (see [Signing in](./introduction.md#signing-in)) on a page that lists the permissions requested. The agent then works as your Drive user, on the projects you can already open.

## Installing

### Claude

The quickest way in is **Use Claude** in the Projects page sidebar. That page gives examples of what to ask, links to the Claude plans in case you have no Claude account (the Free plan gives good results with Factor Drive), and has a button that opens the Factor Drive plugin in Claude, where you install it.

You can also install it from inside Claude. Factor Drive is listed in Anthropic's connector directory, and the listing includes the connector and the skills together. Open [Factor Drive in the directory](https://claude.ai/customize/connectors/id/factor-drive) (or go to **Customize → Connectors** and search for *Factor Drive*), click **Connect**, and allow it in the browser window that opens.

On Claude for Teams or Enterprise, an organization owner may first have to enable Factor Drive for the organization under **Organization settings → Connectors**; members then connect it as above.

If you installed the agent earlier from the `factor-technology/drive-plugins` marketplace or added `factor-drive` as a custom connector, remove those once the directory version is connected, so the tools do not appear twice.

Claude asks before it runs a Drive tool that changes or deletes data, unless you have changed that setting. Read each prompt before you answer it: the agent can delete projects and well data, and Drive has no undo for that.

### ChatGPT

The quickest way in is **Use ChatGPT** in the Projects page sidebar. That page gives examples of what to ask, links to the ChatGPT plans in case you have no ChatGPT account (the Free plan gives good results with Factor Drive), and has the steps below with the values to copy.

You add Factor Drive to ChatGPT in a browser; you do not install anything on your computer. If you have neither a Claude account nor a ChatGPT account yet, Claude is the easier way to start: you install the plugin there with one button.

1. Open [Plugins](https://chatgpt.com/plugins) in ChatGPT. Select **Add**, then **Add custom MCP server**.
2. In **Name**, enter `Factor Drive`. In **Server URL**, enter `https://drive.factor.technology/mcp`.
3. Select **I understand and want to continue**, then **Create as a plugin**.
4. Sign in to Drive when ChatGPT asks, and allow the permissions.

Then start a new chat, type @, select Factor Drive, and ask in plain language. If @ does not list Factor Drive, open **Plugins** again and select **+** beside Factor Drive on the **Personal** tab.

If the **Add** menu has no **Add custom MCP server**:

- On an account you signed up for yourself, your ChatGPT plan does not include custom MCP servers.
- On an account from your company or school, ask the ChatGPT workspace admin to add Factor Drive with these steps and OpenAI's [instructions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

#### Advanced: the plugin in the ChatGPT desktop app

The Factor Drive plugin adds the skills to the tools above. It runs only in the [ChatGPT desktop app](https://chatgpt.com/download), and the desktop app needs [Git](https://git-scm.com/downloads) on your computer: install both first.

On an account you signed up for yourself:

1. In the ChatGPT desktop app, open **Plugins**, select **Add**, then **Add a marketplace**. ChatGPT in a browser does not have **Add a marketplace**.
2. In **Source**, enter `factor-technology/drive-plugins`, and select **Add marketplace**.
3. Find **geosteering-agent**, the plugin from the **factor-drive** marketplace, and select **Install plugin**.
4. Sign in to Drive when ChatGPT asks, and allow the permissions.

Then start a new chat in **Work** or **Codex** and ask in plain language. The ChatGPT Free plan limits how much you can use Work and Codex. If the app reports *Failed to add marketplace*, install Git, restart the desktop app, and add the marketplace again.

On an account from your company or school, a ChatGPT workspace admin imports the marketplace for the whole workspace:

1. In the [Admin Console](https://admin.openai.com), open **Plugins**, select **Add**, then **Import marketplace**.
2. In **Source**, enter `https://github.com/factor-technology/drive-plugins`, select **Import marketplace**, and authorize GitHub when ChatGPT asks.
3. Set the **Installation policy** of **geosteering-agent** to **Available** or **Installed**.

Members then install **geosteering-agent** from **Plugins** in the ChatGPT desktop app. OpenAI's [instructions for admins](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github) have more. ChatGPT has no slash commands for the skills.

### Other hosts

Any host that accepts MCP connectors over HTTP (Microsoft Copilot, Hermes, Claude Code, …) can add the `/mcp` URL as a custom connector in its connector or integration settings. The host discovers the sign-in flow on its own; there is no client ID, secret, or callback to configure. Tools appear under the connector's name once you have signed in and allowed them.

## Using it

Ask in plain language — *list my three most recent Factor Drive projects and their statuses*, *how does the latest run on Smith 1H look?* — on any host. On Claude you can also invoke the skills directly: `/geosteering-agent` for setup, tuning, and reading results, and `/cross-section-setup` to frame and tidy a project's cross section in the browser (this one drives Chrome through the Claude in Chrome extension, so it is Claude-only).

The agent reports a run in a sentence or two plus a link to the project's cross section, which shows the marginals better than prose. Edits that invalidate computed state — fit parameters, for example — are advisory: the agent explains the reset they cause and asks before applying them.

Tools are grouped into read, write, run, and admin permissions. A call that needs a permission you have not granted is refused with a message that says which one is missing. Reconnect the connector, and check the permissions the sign-in page lists before you allow them.

If every call fails as unauthorized, the sign-in expired or was revoked: reconnect the connector in the host's settings. There is no token to refresh by hand.
