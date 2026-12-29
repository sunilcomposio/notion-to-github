---
title: "Connect Antigravity to custom MCPs"
source: https://www.notion.so/composio/Connect-Antigravity-to-custom-MCPs-445f261a6dfe8043a1e2eb7de3f9a105
notion_page_id: 445f261a-6dfe-8043-a1e2-eb7de3f9a105
last_synced: 2026-12-29T16:57:43Z
---

This guide explains how to connect custom MCP servers both remote and local to Antigravity app and CLI.

The Antigravity app and the `agy` CLI share the same global MCP configuration. If the server is already in that file, reuse the existing entry in either interface. You don’t need to add it again.

The steps below show how to check or add Composio’s (our remote MCP server for example) configuration in the app, then sign in from the app or CLI. You can use any other server here, each will have their own authentication methods.

## Connect custom MCP in the Antigravity app

First, open **Settings → General**. Under **Interface Layout**, select **Software Engineering**, then close Settings.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/01-image.webp)

In the sidebar, open **Plugins → Installed** and expand **MCP Servers**. You’ll come back here to sign in and check the connection.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/02-image.webp)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/03-image.webp)

Copy the public server URL from [Composio’s MCP page](https://composio.dev/mcp): `https://connect.composio.dev/mcp`.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/04-image.webp)

### Ask Antigravity to configure Composio

Start a new Antigravity conversation and select **This Computer**. On macOS, you can use this prompt to check or update the global configuration:

> Configure the Composio remote MCP server in Antigravity’s global MCP configuration file (\~/.gemini/config/mcp_config.json), using the name composio and serverUrl https://connect.composio.dev/mcp. Preserve all existing servers and settings; if the entry is already correct, leave it unchanged. Validate the JSON and tell me what changed and how to authenticate. Do not invoke MCP tools or expose credentials.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/05-image.webp)

*Earlier run: The **`composio`** entry was already correct, so Antigravity left the file unchanged.*

### Review the configuration

If Antigravity requests access to the configuration file, grant it for this task only. Before approving an edit, check that it adds one `composio` entry with the correct URL, preserves the existing settings, and leaves the JSON valid.

To test the prompt’s new-entry path, we removed the existing `composio` entry and ran the prompt. Antigravity added `composio` with `https://connect.composio.dev/mcp`, kept the `context7` entry, and validated the JSON.

### Sign in and check the connection

Back in **Plugins → Installed → MCP Servers**, click **Authenticate** next to `composio` if prompted. In the browser, sign in, select the Composio organization you want to use, and review the requested access before approving. If the browser shows a one-time authorization code, paste it into Antigravity’s prompt.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/06-image.webp)

Return to **MCP Servers** and check that `composio` is connected. After we restarted Antigravity, it reused the existing authorization. The `composio` entry showed a green status and 12 enabled tools. To confirm Antigravity can find tools through Composio, start a new conversation and ask:

> Use `COMPOSIO_SEARCH_TOOLS` to find Google Search Console tool names. Don’t run any integration actions.

If Antigravity asks for permission to call `COMPOSIO_SEARCH_TOOLS`, review the arguments and choose **Allow this time** if they match your request.

In the new run, Antigravity returned Google Search Console tool names and reported that it didn’t execute any integration actions.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/07-image.webp)

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/08-image.webp)

## Connect Composio in the Antigravity CLI

Follow the [Antigravity quickstart](https://antigravity.google/docs/getting-started/) and select **CLI** to install `agy` and sign in. Run `agy --version` to check your installation, then open a trusted project directory. This walkthrough used `agy` 1.6.5.

### Check for an existing server

Outside an interactive `agy` session, run `agy mcp list`. If `composio` already points to `https://connect.composio.dev/mcp`, reuse it.

If there’s no entry named `composio`, use the command below. If that name already points to another server, choose a different name because `agy mcp add` updates entries with the same name. We reused the existing entry in our CLI test, so we didn’t run the add command.

```javascript
agy mcp add -t http composio https://connect.composio.dev/mcp
```

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/09-image.webp)

### Authenticate and verify

Run `agy` in your project directory, then enter `/mcp` to open MCP Manager and reload the configuration. Use the up and down arrows to select your Composio entry, then press Enter. If it shows **Auth Needed**, use the left and right arrows to select **Authenticate (OAuth)** and press Enter.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/10-image.webp)

In the browser, sign in, select the Composio organization you want to use, and review the requested access before approving. If you’re using a remote terminal, copy the authorization URL and open it in your browser. If the browser shows a one-time code, paste it into the CLI prompt.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/11-image.webp)

Return to `/mcp` and check that the entry shows **Authed** and its tools are enabled. If it needs to reconnect, select **Restart**.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/12-image.webp)

Run the same discovery prompt from the app section. If the CLI asks for permission, choose **Yes, allow tool call** for that search. The test returned Google Search Console tool names without running an integration action.

![](https://raw.githubusercontent.com/sunilcomposio/notion-to-github/main/images/connect-antigravity-to-custom-mcps/13-image.webp)

### Where Antigravity stores MCP settings

`agy mcp add` writes to `~/.gemini/config/mcp_config.json`, the global file the app and CLI share across projects. The CLI also loads definitions from `<workspace>/.agents/mcp_config.json` and from enabled plugins. See [Antigravity’s MCP docs](https://antigravity.google/docs/mcp/) for details on configuration and OAuth, including automatic client setup for servers that support dynamic client registration or client ID metadata documents.

## Connect a local MCP server

A local `stdio` server runs on your computer. This example uses the [MCP Filesystem server](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) with read-only access to one empty test folder. The setup follows the documentation and wasn’t run for this walkthrough.

Install [Node.js 24 or later](https://nodejs.org/) and check that `node --version` and `npx --version` work in your terminal. Create an empty test folder and copy its absolute path. Keep your home folder and any private files out of this test.

**Choose one setup route.** The app and `agy` CLI share the global MCP configuration, so you can reuse the same entry in both. A local server uses `command` and `args` in place of `serverUrl`.

### Option A: configure from the app

Start an Antigravity conversation with **This Computer** selected. Replace `/absolute/path/to/test-folder` with your test folder’s absolute path before sending this prompt:

> Show me a proposed edit to `~/.gemini/config/mcp_config.json`. Under `mcpServers`, add an entry named `filesystem` with `command` set to `npx` and `args` set to `["-y", "@modelcontextprotocol/server-filesystem", "--read-only", "--confine-roots", "/absolute/path/to/test-folder"]`. Keep all existing entries. If `filesystem` already exists, show me its settings and leave it unchanged. Don’t run any commands.

Before approving the edit, check that it uses the test folder you chose and leaves the Composio entry intact. If the app can’t find `npx`, run `command -v npx` in your terminal and use the returned path as the `command`.

### Option B: configure from the CLI

Run `agy mcp list` outside an interactive `agy` session. If `filesystem` already has the settings below, reuse it. If the name is taken by a different configuration, choose another name so `agy mcp add` doesn’t overwrite it.

Replace the quoted path with your test folder’s absolute path, then run:

```bash
agy mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem --read-only --confine-roots "/absolute/path/to/test-folder"
```

The `--` tells `agy` to pass the remaining arguments to the local command. When the server starts, `npx -y` can download and run the package without asking for confirmation. `--read-only` keeps write tools out of the session, and `--confine-roots` prevents a client that supplies its own directory list from widening access beyond the test folder.

### Check the connection and folder access

In the app, restart Antigravity and open **Plugins → Installed → MCP Servers**. In the CLI, start `agy` and open `/mcp`. Check that `filesystem` is connected. `agy mcp list` can show that the entry is registered, but that alone doesn’t prove the server started.

In a new conversation, ask:

> Call only the Filesystem server’s `list_allowed_directories` tool. Don’t open or change any files.

Confirm that the result shows only your test folder. If it shows another folder or no folder, stop and review the configuration before using any other tools. If the server doesn’t start, check the Node.js version, the path to `npx`, the test folder path, and the server status.

See [Antigravity’s MCP docs](https://antigravity.google/docs/mcp/) for the CLI syntax and configuration options.
