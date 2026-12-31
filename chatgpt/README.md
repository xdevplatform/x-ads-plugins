# X Ads for ChatGPT

Run your X advertising from ChatGPT. This plugin connects ChatGPT to X's official hosted X Ads MCP server at `https://ads-api.x.com/mcp` and adds three skills: one that teaches ChatGPT how X ads are organized, the order to build them in, and when to ask before spending money; one that builds a Sales campaign step by step the way Ads Manager does; and one that sets up X website conversion tracking (the X pixel and its conversion events) end to end.

## Use it

1. Add **X Ads** from the ChatGPT plugin directory and connect it.
2. Sign in with X and approve access.
3. Ask things like "How did my X campaigns do last week?" or "Draft a website-traffic campaign for this post with a $20 daily budget."

New campaigns and ad groups always start as a draft and don't spend anything until you confirm activating them. Changes you ask for on campaigns that are already running, like budget changes or new ads in an active ad group, take effect right away.

## Requirements

An X account with access to at least one X ads account. You can check at ads.x.com.

## Privacy and data handling

When you use the plugin, ChatGPT sends your requests and the details they need to X through `https://ads-api.x.com/mcp`, signed in as your X account. That can include ads account IDs, campaign and ad group settings, budgets, targeting choices, ad post text, and images or videos you choose to upload. If you export leads, X returns the contact details people submitted in your lead forms. The connector can only reach the ads accounts your X account can access, with the permissions you approve: `ads.read`, `ads.write`, `media`, and `offline.access`.

The plugin itself stores nothing and sends nothing anywhere except X. X handles the data under the [X Privacy Policy](https://x.com/en/privacy) and the [X Terms of Service](https://x.com/en/tos). You can revoke access at any time from the connected apps section of your X account settings.

## Support

- X Ads MCP documentation: https://docs.x.com/x-ads-api/mcp
- X developer support: https://docs.x.com/support

## License

Apache License 2.0. See the LICENSE file.
