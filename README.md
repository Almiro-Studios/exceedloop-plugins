# ExceedLoop plugins

Plugins and MCP setup for ExceedLoop products, for Cursor, Claude Code, VS Code and any MCP client. All servers are remote (streamable HTTP) and sign in with your ExceedLoop account. Specs, Sketchpad and Guardcell use OAuth; Observe signs in from inside the session.

| Product | What it does | MCP URL | Cursor |
|---|---|---|---|
| [ExceedLoop Specs](plugins/exceedloop-specs) | Plans, solution docs, ADRs, UX docs, tasks, rules and skills. | `https://app.exceedloop.ai/api/mcp` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=exceedloop-specs&config=eyJ1cmwiOiJodHRwczovL2FwcC5leGNlZWRsb29wLmFpL2FwaS9tY3AifQ==) |
| [ExceedLoop Sketchpad](plugins/exceedloop-sketchpad) | Design canvas: pages, components, PNG renders, code export. | `https://sketchpad.exceedloop.ai/mcp` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=exceedloop-sketchpad&config=eyJ1cmwiOiJodHRwczovL3NrZXRjaHBhZC5leGNlZWRsb29wLmFpL21jcCJ9) |
| [ExceedLoop Guardcell](plugins/exceedloop-guardcell) | Security scans for code, containers and IaC; findings and fixes. | `https://api.guardcell.dev/api/mcp` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=exceedloop-guardcell&config=eyJ1cmwiOiJodHRwczovL2FwaS5ndWFyZGNlbGwuZGV2L2FwaS9tY3AifQ==) |
| [ExceedLoop Observe](plugins/exceedloop-observe) | Traces, logs and issues across your apps; compare time ranges, service health. | `https://observe.exceedloop.ai/mcp` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=exceedloop-observe&config=eyJ1cmwiOiJodHRwczovL29ic2VydmUuZXhjZWVkbG9vcC5haS9tY3AifQ==) |

## Claude Code

```bash
/plugin marketplace add Almiro-Studios/exceedloop-plugins
/plugin install exceedloop-specs@exceedloop
/plugin install exceedloop-sketchpad@exceedloop
/plugin install exceedloop-guardcell@exceedloop
/plugin install exceedloop-observe@exceedloop
```

Or without plugins:

```bash
claude mcp add --transport http exceedloop-specs https://app.exceedloop.ai/api/mcp
claude mcp add --transport http exceedloop-sketchpad https://sketchpad.exceedloop.ai/mcp
claude mcp add --transport http exceedloop-guardcell https://api.guardcell.dev/api/mcp
claude mcp add --transport http exceedloop-observe https://observe.exceedloop.ai/mcp
```

## Claude.ai, ChatGPT and other clients

Add a custom connector with the MCP URL from the table and sign in with your ExceedLoop account. Observe does not publish OAuth discovery metadata yet, so Claude.ai's connector sign-in may not work for it.

## VS Code

```json
{
  "servers": {
    "exceedloop-specs": { "type": "http", "url": "https://app.exceedloop.ai/api/mcp" },
    "exceedloop-sketchpad": { "type": "http", "url": "https://sketchpad.exceedloop.ai/mcp" },
    "exceedloop-guardcell": { "type": "http", "url": "https://api.guardcell.dev/api/mcp" },
    "exceedloop-observe": { "type": "http", "url": "https://observe.exceedloop.ai/mcp" }
  }
}
```

Specs, Sketchpad and Guardcell are in the official MCP Registry as `ai.exceedloop/specs`, `ai.exceedloop/sketchpad` and `ai.exceedloop/guardcell`.

## Trust and data

Each plugin registers one remote MCP server and bundles text-only skills. A plugin runs no local code, installs no packages and reads no files on your machine. When a tool runs, your agent sends that request to the ExceedLoop server over HTTPS, signed in as you. See each plugin's README for what it sends and what it keeps. Make sure you trust a plugin before you install it.

## Plugin names

The `name` of each plugin (`exceedloop-specs`, `exceedloop-sketchpad`, `exceedloop-guardcell`, `exceedloop-observe`) is a permanent slug that installs depend on. Change the label users see with `displayName`, not `name`.

## License

[MIT](LICENSE). Each plugin folder carries its own copy.

## Support

sales@exceedloop.ai · [Privacy](https://app.exceedloop.ai/legal/privacy) · [Terms](https://app.exceedloop.ai/legal/terms)
