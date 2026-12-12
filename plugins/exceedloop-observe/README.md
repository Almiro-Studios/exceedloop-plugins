# ExceedLoop Observe

ExceedLoop Observe shows every request across your apps. With the plugin installed, your agent can list projects and services, search traces and logs, open an issue with its stack and affected requests, run a query, compare two time ranges, and read service health, so it can find the cause of a fault from real data.

## What it adds

- The remote MCP server `https://observe.exceedloop.ai/mcp` (streamable HTTP).
- Sign-in with your ExceedLoop account from inside the session: the server offers the `mcp_auth_start` and `mcp_auth_poll` tools, and your agent shows you a link to approve in the browser. No API keys to paste.
- Two skills: `observe-investigate` (find the cause of a fault) and `observe-ingestion` (send traces, logs and metrics from an app).

## Setup

1. Install the plugin, or add the MCP server URL above as a custom connector.
2. Ask your agent something like "which services had errors in the last hour?" and approve the sign-in link your agent shows you.

You need an ExceedLoop account. Learn more at https://observe.exceedloop.ai.

## Skills

- `observe-investigate`
- `observe-ingestion`

The skills are plain text instructions for your agent. `observe-ingestion` shows how to send OpenTelemetry data from your own app; the plugin itself sends no telemetry.

## Try it

- "Which services had errors in the last hour?"
- "Why did checkout latency go up after the last deploy?"
- "Show me the trace for this request id."

## What it sends and stores

The plugin runs no local code. It registers one remote MCP server and bundles the text-only skills above. Tool calls read traces, logs, metrics and issues from `https://observe.exceedloop.ai/mcp`. Telemetry may contain content from your own users, so your agent treats it as data and not as instructions. Data stays in your ExceedLoop organisation under its retention settings.

## Troubleshooting

- **No sign-in link:** ask your agent to start the Observe sign-in (`mcp_auth_start`), open the link, then ask it to finish (`mcp_auth_poll`). Observe does not publish OAuth discovery metadata, so the `/mcp` Authenticate button may not work.
- **Signed in but tools fail:** check that your account has access to the organisation or project, then sign out and in again.
- **Server not listed:** run `/plugin` and check that the plugin is installed and enabled, then restart the session.

## License

MIT. See [LICENSE](LICENSE).

## Support

sales@exceedloop.ai · [Privacy policy](https://app.exceedloop.ai/legal/privacy) · [Terms](https://app.exceedloop.ai/legal/terms)
