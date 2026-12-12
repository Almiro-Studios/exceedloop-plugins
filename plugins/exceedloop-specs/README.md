# ExceedLoop Specs

ExceedLoop Specs connects your coding agent to [ExceedLoop](https://app.exceedloop.ai), a spec-driven delivery workspace for AI agent teams. With the plugin installed, your agent can read and update plans, solution docs, ADRs, UX docs and task lists, tick off tasks as it ships, leave comments, and pull your team's shared rules and skills, so every session starts from the same source of truth.

## What it adds

- The remote MCP server `https://app.exceedloop.ai/api/mcp` (streamable HTTP).
- Sign-in with your ExceedLoop account through OAuth the first time a tool is used. No API keys to paste.

## Setup

1. Install the plugin, or add the MCP server URL above as a custom connector.
2. Run any ExceedLoop tool, for example "show my next steps", and sign in when the browser opens.
3. Pick the organisation and project to work in.

You need an ExceedLoop account. Request access at https://app.exceedloop.ai.

## Skills

- `org-getting-started`
- `agentic-fleet`
- `document-authoring`
- `prd-authoring`
- `task-authoring`
- `prd-task-implementation`
- `hld-authoring`
- `bp-authoring`
- `ux-authoring`
- `uat-test-case-authoring`
- `resolving-doc-comments`
- `handover-dispatch`
- `run-retro`

Each skill is a short pointer: it tells your agent to download the current version from your ExceedLoop Specs workspace, so the skill text is always up to date.

## Try it

- "Show my next steps."
- "Write a Plan for the new export feature."
- "Which tasks on this Plan are still open?"

## What it sends and stores

The plugin runs no local code. It registers one remote MCP server and bundles the text-only skills above. Tool calls send document text, task state and comments to `https://app.exceedloop.ai/api/mcp` and read them back. Everything is stored in your ExceedLoop organisation, under its own access rules and retention. Specs sends no data to other third parties on your behalf.

## Troubleshooting

- **No sign-in window:** run `/mcp` in Claude Code, pick the server and choose Authenticate.
- **Signed in but tools fail:** check that your account has access to the organisation or project, then sign out and in again.
- **Server not listed:** run `/plugin` and check that the plugin is installed and enabled, then restart the session.

## License

MIT. See [LICENSE](LICENSE).

## Support

sales@exceedloop.ai · [Privacy policy](https://app.exceedloop.ai/legal/privacy) · [Terms](https://app.exceedloop.ai/legal/terms)
