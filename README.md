# Cloakium Link plugin

Let an AI agent use **your own Chrome** through [Cloakium Link](https://cloakium.site): read pages, click,
type, take screenshots, inspect network requests and console, across your Chrome profiles.

The plugin bundles:

- the MCP server `cloakium-link` (`https://cloakium.site/api/v1/mcp`), signed in with OAuth;
- the skill `cloakium-link`, which tells the agent how to work safely in a real, logged-in browser.

## Before you start

1. A Cloakium account with an active Cloakium Link plan.
2. The Cloakium Link extension in each Chrome profile you want to use, signed in, with
   **Remote > Allow CLI agents** turned on.

The first time the agent uses a tool, your client opens a Cloakium page in the browser. Sign in and
approve the connection. You can see and revoke connected apps on the Link page of cloakium.site.

## Claude Code

```
/plugin marketplace add quangvu30/cloakium-link-plugin
/plugin install cloakium-link@cloakium
```

Then run `/mcp`, pick `cloakium-link` and authenticate.

## Codex CLI / ChatGPT desktop

```
codex plugin marketplace add quangvu30/cloakium-link-plugin
```

Install **Cloakium Link** from the plugin list in the ChatGPT desktop app (or Codex), then sign in
when asked.

## ChatGPT (web) and claude.ai

These apps use the MCP server as a connector; the skill is uploaded separately.

- **ChatGPT:** Settings > Apps & Connectors > Advanced > Developer mode, then create a connector
  with the URL `https://cloakium.site/api/v1/mcp` and OAuth authentication.
- **claude.ai / Claude Desktop:** Settings > Connectors > Add custom connector, URL
  `https://cloakium.site/api/v1/mcp`. To add the skill, zip the skill folder and upload it under
  Settings > Capabilities > Skills:

  ```
  cd plugins/cloakium-link/skills && zip -r cloakium-link.zip cloakium-link
  ```

## Headless agents (API key)

For CI or scripts without a browser to sign in, create an API key with the `link` scope on
cloakium.site and add the MCP server yourself, for example:

```
claude mcp add --transport http cloakium-link https://cloakium.site/api/v1/mcp \
  --header "Authorization: Bearer $CLOAKIUM_API_KEY"
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.cloakium-link]
url = "https://cloakium.site/api/v1/mcp"
bearer_token_env_var = "CLOAKIUM_API_KEY"
```

Keep the key in an environment variable; never commit it.

## Other agents

`AGENTS.md` has the same instructions as the skill, for Gemini CLI and other agents that read it.

## Privacy and terms

- Privacy policy: https://cloakium.site/policy#privacy
- Terms: https://cloakium.site/policy#terms

## License

Apache License 2.0, see `LICENSE`. The Cloakium name and logo are not covered by it (see `NOTICE`).
Using the Cloakium service is governed by its own terms: https://cloakium.site/policy#terms

## Development

Files other than this README are generated from the Cloakium repo
(`node scripts/gen-agent-plugin.mjs`). Edit the source there, not here.
