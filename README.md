# x-ads-plugins

One-click X Ads plugins for Claude and ChatGPT, modeled on the [Cursor X Ads plugin](https://github.com/cursor/plugins/tree/main/third_party/x-ads). Both connect to X's hosted X Ads MCP server at `https://ads-api.x.com/mcp`, and users sign in with their X account through a pre-registered public OAuth client (PKCE, no secret). Users don't need their own X developer app.

| Folder | What it is | Directory |
| --- | --- | --- |
| `claude/` | Claude plugin: `.claude-plugin/plugin.json`, `.mcp.json`, the `x-ads` skill, README, LICENSE, logo | [Anthropic directory](https://claude.com/docs/plugins/submit), plugin path `claude` |
| `chatgpt/` | ChatGPT plugin package: `plugin.json`, `mcp.json`, the `x-ads` skill, README, LICENSE, logo and icon. Upload a ZIP of the folder's contents. | [OpenAI plugin directory](https://platform.openai.com/plugins) |

Each folder is self-contained, and the skill text is the same in both.

## Links

- X Ads MCP docs: https://docs.x.com/x-ads-api/mcp
- X developer support: https://docs.x.com/support
- OAuth protected resource metadata: https://ads-api.x.com/.well-known/oauth-protected-resource

## License

Apache License 2.0. See [LICENSE](LICENSE).
