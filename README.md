# x-ads-plugins

One-click X Ads plugins for Claude and ChatGPT, modeled on the [Cursor X Ads plugin](https://github.com/cursor/plugins/tree/main/third_party/x-ads). Both connect to X's hosted X Ads MCP server at `https://ads-api.x.com/mcp`, and users sign in with their X account (OAuth 2.0 with PKCE). The OAuth client depends on where the plugin runs:

- **claude.ai and Claude desktop:** the X Ads directory connector uses a confidential X client whose credentials Anthropic holds.
- **Claude Code** (`claude/.mcp.json`): a separate public X client, with no secret.
- **ChatGPT** (`chatgpt/mcp.json`): its own public X client, with no secret.
- **Other MCP clients:** your own X app's client ID, as described in the [X Ads MCP docs](https://docs.x.com/x-ads-api/mcp).

Users of these plugins don't need their own X developer app.

| Folder | What it is | Directory |
| --- | --- | --- |
| `claude/` | Claude plugin: `.claude-plugin/plugin.json`, `.mcp.json`, the `x-ads`, `x-ads-build-campaign` and `x-ads-conversion-tracking` skills, README, LICENSE, logo | [Anthropic directory](https://claude.com/docs/plugins/submit), plugin path `claude` |
| `chatgpt/` | ChatGPT plugin package: `plugin.json`, `mcp.json`, the `x-ads`, `x-ads-build-campaign` and `x-ads-conversion-tracking` skills, README, LICENSE, logo and icon. Upload a ZIP of the folder's contents. | [OpenAI plugin directory](https://platform.openai.com/plugins) |

Each folder is self-contained, and the skill texts are the same in both.

## Links

- X Ads MCP docs: https://docs.x.com/x-ads-api/mcp
- X developer support: https://docs.x.com/support
- OAuth protected resource metadata: https://ads-api.x.com/.well-known/oauth-protected-resource

## License

Apache License 2.0. See [LICENSE](LICENSE).
