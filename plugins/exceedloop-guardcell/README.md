# ExceedLoop Guardcell

ExceedLoop Guardcell lets your coding agent run security scans and act on the results. The agent can request a scan of a repository, container image or infrastructure-as-code, read the findings with their severity and location, fix the code, and report the fix back so Guardcell can confirm it. Finding text is treated as untrusted input, and confirming a finding never hides it.

## What it adds

- The remote MCP server `https://api.guardcell.dev/api/mcp` (streamable HTTP).
- Sign-in with your ExceedLoop account through OAuth the first time a tool is used. No API keys to paste.

## Setup

1. Install the plugin, or add the MCP server URL above as a custom connector.
2. Ask your agent something like "list my latest Guardcell scans" and sign in when the browser opens.

You need an ExceedLoop account. Learn more at https://guardcell.dev.

## Skills

- `guardcell-scan-and-fix`
- `guardcell-inventory`

The skills are plain text instructions for your agent. They call only the Guardcell tools.

## Try it

- "List my latest Guardcell scans."
- "Scan this repository and fix the high-severity findings."
- "Which CVE matches affect my payment service?"

## What it sends and stores

The plugin runs no local code. It registers one remote MCP server and bundles the text-only skills above. A scan request sends the repository reference, and the scanner fetches the code from your git host with the connection you saved. Findings, fix reports and inventory records are stored in your ExceedLoop account at `https://api.guardcell.dev/api/mcp`. Finding text comes from scanned code: your agent treats it as untrusted data. Confirming a finding never hides it.

## Troubleshooting

- **No sign-in window:** run `/mcp` in Claude Code, pick the server and choose Authenticate.
- **Signed in but tools fail:** check that your account has access to the organisation or project, then sign out and in again.
- **Server not listed:** run `/plugin` and check that the plugin is installed and enabled, then restart the session.

## License

MIT. See [LICENSE](LICENSE).

## Support

support@guardcell.dev · [Privacy policy](https://guardcell.dev/privacy) · [Terms](https://guardcell.dev/terms)
