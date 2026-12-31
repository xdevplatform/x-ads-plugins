# X Ads for Claude

Run your X advertising from Claude. This plugin connects Claude to X's official hosted X Ads MCP server and adds three skills: one that teaches Claude how X ads are organized, the order to build them in, and when to ask before spending money; one that builds a Sales campaign step by step the way Ads Manager does; and one that sets up X website conversion tracking (the X pixel and its conversion events) end to end.

## What it does

With the plugin installed and the X Ads connector connected, Claude can:

| Area | What Claude can do |
| --- | --- |
| Accounts | Read your ads accounts, funding instruments, and settings |
| Campaigns | Create, update, pause, and activate campaigns and ad groups |
| Ads and creatives | Write ad posts, upload images and videos, promote posts, and manage cards |
| Targeting and audiences | Look up locations and interests, add targeting, manage custom audiences |
| Lead Gen | Create lead forms for Lead Gen ads and export the leads they collect |
| Pixels and conversions | Set up the X pixel and conversion tracking |
| Analytics | Pull account, campaign, ad group, and ad performance and reach |

Try asking: "How did my X campaigns do last week?", "Pause my campaign called Holiday Test", or "Set up a website-traffic campaign for my latest post with a $20 daily budget."

New campaigns and ad groups always start as a draft and don't spend anything until you confirm activating them. Changes you ask for on campaigns that are already running, like budget changes or new ads in an active ad group, take effect right away.

## Requirements

- An X account with access to at least one X ads account. You can check at ads.x.com.
- A Claude plan that supports plugins and connectors.

## Setup

1. Add the X Ads plugin.
2. On the plugin's page, connect the X Ads connector under Connectors.
3. Sign in with X and approve access. Claude keeps you signed in and refreshes the session automatically.

## Privacy and data handling

The plugin contains no code that runs on your computer: it is a skill (instructions for Claude) plus a connector to `https://ads-api.x.com/mcp`, which X operates.

When you use it, Claude sends your requests and the details they need to X through that server, signed in as your X account. That can include ads account IDs, campaign and ad group settings, budgets, targeting choices, ad post text, and images or videos you choose to upload. If you export leads, X returns the contact details people submitted in your lead forms. Responses come back from X with the ads data you asked for. The connector can only reach the ads accounts your X account can access, and only with the permissions you approve: `ads.read`, `ads.write`, `media`, and `offline.access`.

The plugin itself stores nothing and sends nothing anywhere except X. X handles the data under the [X Privacy Policy](https://x.com/en/privacy) and the [X Terms of Service](https://x.com/en/tos). You can revoke Claude's access at any time from the connected apps section of your X account settings.

## Support

- X Ads MCP documentation: https://docs.x.com/x-ads-api/mcp
- X developer support: https://docs.x.com/support

## License

Apache License 2.0. See the LICENSE file.
