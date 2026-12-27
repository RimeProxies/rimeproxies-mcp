# RimeProxies MCP server

Connect an AI assistant to your [RimeProxies](https://rimeproxies.com) proxy account. It can read your balance, plans and usage, make proxy lines for a country, US state, city, internet provider or carrier, test a proxy and write the code to use it. It can only read: it can't buy, renew, top up or change anything.

The server runs at rimeproxies.com, so there is nothing to install or host. This repository holds the setup steps, the [MCP Registry](https://registry.modelcontextprotocol.io) entry (`server.json`), a Gemini CLI extension and example configs.

## Server address

```text
https://rimeproxies.com/api/mcp
```

Remote MCP server over Streamable HTTP. Most apps connect by signing in: you add the address, the app opens a RimeProxies page and you allow access. This is OAuth 2.1 with dynamic client registration and PKCE, so there is no client ID to set up. An app that can't open a browser sends a key instead.

You need a RimeProxies account, and proxy lines come from your own plans. The same steps are in the dashboard: click **Use with AI** on the Overview or the Generate page, or **Connect an assistant** in **Settings** under **AI assistants**.

## Connect your app

- [Claude](#claude)
- [ChatGPT](#chatgpt)
- [Claude Code](#claude-code)
- [Grok Build (Cursor)](#grok-build-cursor)
- [VS Code](#vs-code)
- [Codex](#codex)
- [Gemini CLI](#gemini-cli)
- [Other apps](#other-apps)

### Claude

1. Open [Connectors](https://claude.ai/customize/connectors) in Claude.
2. Select **Add**, then **Add custom connector**, and paste the server address.
3. Click **Add**, then **Connect**. Sign in to RimeProxies and allow access.

On the Free plan, Claude allows one custom connector.

### ChatGPT

1. Open [Plugins](https://chatgpt.com/plugins) in ChatGPT on the web.
2. Select the plus button, then **Add custom MCP server**. Name it RimeProxies and paste the server address.
3. Choose **OAuth** for authentication, accept the warning and select **Create as a plugin**.
4. Install the plugin, then sign in to RimeProxies and allow access. In a chat, type `@` and pick RimeProxies.

On a work account, your admin may have to allow custom MCP servers.

### Claude Code

```bash
claude mcp add --transport http rimeproxies https://rimeproxies.com/api/mcp
```

Then run `/mcp` in Claude Code, pick rimeproxies and sign in to RimeProxies.

### Grok Build (Cursor)

Cursor is now called Grok Build, and it still reads `~/.cursor/mcp.json`. Add the server there (the same block is in [`examples/mcp.json`](examples/mcp.json)):

```json
{
  "mcpServers": {
    "rimeproxies": { "url": "https://rimeproxies.com/api/mcp" }
  }
}
```

Then open **Customize**, find RimeProxies under MCP servers and sign in to RimeProxies when it asks.

### VS Code

Open the Command Palette, run **MCP: Add Server**, choose **HTTP** and paste the server address. Name it `rimeproxies`, then sign in to RimeProxies when VS Code asks.

### Codex

```bash
codex mcp add rimeproxies --url https://rimeproxies.com/api/mcp
codex mcp login rimeproxies
```

The second command opens a browser, where you sign in to RimeProxies.

### Gemini CLI

```bash
gemini mcp add --transport http rimeproxies https://rimeproxies.com/api/mcp
```

Then run `/mcp auth rimeproxies` in Gemini CLI and sign in to RimeProxies.

This repository is also a Gemini CLI extension. Installing it adds the same server, and you sign in with `/mcp auth rimeproxies` the same way:

```bash
gemini extensions install https://github.com/RimeProxies/rimeproxies-mcp
```

### Other apps

Any app that connects to MCP servers over HTTP can use the server address. If it supports sign-in, the address is enough. If it asks for a header, [use a key](#use-a-key-instead).

## Use a key instead

A key suits an app that can't open a browser, such as a script on a server.

1. Open **Settings** in the RimeProxies dashboard and choose **AI assistants**.
2. Give the key a name, for example the device or tool it is for, and click **Create key**.
3. Copy the key from the dialog. It is shown once: if you lose it, revoke it and create a new one.

Then send it in a header. For Claude Code:

```bash
claude mcp add --transport http rimeproxies https://rimeproxies.com/api/mcp --header "Authorization: Bearer YOUR_MCP_KEY"
```

For apps that read an `mcp.json` file (also in [`examples/mcp-with-key.json`](examples/mcp-with-key.json)):

```json
{
  "mcpServers": {
    "rimeproxies": {
      "url": "https://rimeproxies.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_MCP_KEY" }
    }
  }
}
```

An account can have up to 5 keys at once. A key opens the MCP server and nothing else.

## Tools

All nine tools only read.

| Tool | What it does |
|---|---|
| `get_profile` | Reads your username, email, balance and number of active plans. |
| `get_balance` | Reads your balance in US dollars. |
| `list_plans` | Lists your plans with their product, status, expiry and usage. |
| `get_plan` | Reads one plan's host, ports, username, password, expiry and usage. |
| `plan_usage` | Reads a plan's traffic over the last hour, 6 hours, day, week, month or all time, and when a metered plan runs out at its pace over the last 24 hours. |
| `list_locations` | Lists what a plan can target: countries, US states, cities, internet providers and mobile carriers. |
| `generate_proxies` | Builds up to 500 proxy lines for a plan, rotating or sticky, for a country, US state, city, internet provider or mobile carrier. |
| `check_proxy` | Sends a request through a proxy and reports the exit IP, its location and the latency. |
| `code_snippet` | Writes a ready-to-run example for a proxy line in cURL, Python or Node.js. |

Ask in plain words, for example:

- "make 20 sticky proxies in Chicago from my residential plan"
- "how much did my mobile plan use this week?"
- "show me Python code for one of these lines"

## Access and safety

When an app asks for access, RimeProxies shows its name, where it sends you back and the account you are signed in to. Nothing is shared until you click **Allow access**. An app stays connected until you disconnect it in **Settings** under **AI assistants**, and if it goes 30 days without using its access, it asks you to sign in again. An account can have up to 20 connected apps.

An app you allow and an MCP key can both read your plans, and that includes their proxy passwords. Disconnect apps you no longer use, keep keys out of shared files and public repositories, and revoke any key you don't need.

## Links

- Full guide: https://rimeproxies.com/docs/account/ai-assistants
- Privacy policy: https://rimeproxies.com/privacy
- Support: support@rimeproxies.com

## License

The guide and the example configs in this repository are under the [MIT License](LICENSE). The server itself is not open source.
