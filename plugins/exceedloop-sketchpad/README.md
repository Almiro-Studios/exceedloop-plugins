# ExceedLoop Sketchpad

ExceedLoop Sketchpad gives your coding agent a real design canvas. The agent can list projects, create pages and sections, build reusable components and place instances of them, apply validated layout changes, render any page or frame to PNG to check its own work, and export the result as code. Designers can file fix requests from the editor, and the agent picks them up from the same queue.

## What it adds

- The remote MCP server `https://sketchpad.exceedloop.ai/mcp` (streamable HTTP).
- Sign-in with your ExceedLoop account through OAuth the first time a tool is used. No API keys to paste.

## Setup

1. Install the plugin, or add the MCP server URL above as a custom connector.
2. Ask your agent something like "list my Sketchpad projects" and sign in when the browser opens.

You need an ExceedLoop account. Learn more at https://sketchpad.exceedloop.ai.

## Skills

- `sketchpad-design`
- `sketchpad-fix-queue`
- `sketchpad-live-demo`

The skills are plain text instructions for your agent. They call only the Sketchpad tools.

## Try it

- "List my Sketchpad projects."
- "Design a settings screen with the project's components and render it."
- "Work through the open fix requests on this page."

## What it sends and stores

The plugin runs no local code. It registers one remote MCP server and bundles the text-only skills above. Tool calls send design data (pages, nodes, tokens, images you upload) to `https://sketchpad.exceedloop.ai/mcp`, and `render` returns a PNG that the server makes. Design data stays in your ExceedLoop workspace. Live view links show hidden nodes to anyone who has the link, so keep confidential content out of live demos.

## Troubleshooting

- **No sign-in window:** run `/mcp` in Claude Code, pick the server and choose Authenticate.
- **Signed in but tools fail:** check that your account has access to the organisation or project, then sign out and in again.
- **Server not listed:** run `/plugin` and check that the plugin is installed and enabled, then restart the session.

## License

MIT. See [LICENSE](LICENSE).

## Support

sales@exceedloop.ai · [Privacy policy](https://app.exceedloop.ai/legal/privacy) · [Terms](https://app.exceedloop.ai/legal/terms)
