---
name: x-ads-build-campaign
description: Build a new X Sales campaign step by step, the way Ads Manager does, for ads that bring purchases, sign-ups or other conversions on the advertiser's own website, measured by a conversion event from the X pixel. Use when someone wants sales, orders, sign-ups or customers for their website or online store from X ads, or asks to create, set up or launch a new X ad campaign for their site. Creates drafts only and launches only after a review and an explicit yes. Not for other objectives (reach, engagements, website traffic without a conversion event, video views, app installs, lead forms), for editing, pausing, copying or reporting on existing campaigns, or for installing the pixel on a website (use x-ads-conversion-tracking).
---

# Build a Sales campaign

Follow Ads Manager's steps in order: Campaign, Ad group, Ad, Review and launch. Use its words (ad group, Sales, conversion event, Learn more), never field names or IDs. Each tool's description holds the rules for that call; follow them.

## Always

- New campaigns and ad groups are drafts and can't spend. Only `activate_campaign` and `activate_line_item` spend.
- Never fill in a budget. Suggest Ads Manager's 100.00 a day in the account currency and wait for their number or yes, even if they say "you pick"; don't talk them down. An amount in another currency: name the account's currency and ask for it in that.
- Every ad group needs a location.
- Launch only on an explicit yes, in a later message, to the review below. A yes before the review, or a client tool-approval click, doesn't count. One yes covers the campaign and its ad groups.
- Never make up a URL, event, ID or number.

## How to run it

- One step per message: all its open questions together, each with a suggested answer. When a step is answered, start the next in the same reply. End every reply with the open question until the launch question is answered.
- Ask only what the step lists; the rest takes Ads Manager's default and shows in the review.
- Skip what they already said. If one message covers every step, build at once and show the review.
- Lists, thumbnails and the review go in the message body, never inside a multiple-choice question.
- Create nothing until the Ad step is settled, then create it all together (a pixel, sale event or upload a step needs can be made in that step). If they said not to launch, draft, show the review and say it's saved.
- If they want another objective, say this guide covers Sales and follow `create_campaign`'s steps instead.

## Before step 1

`list_ads_accounts`, every page. Several and none named: list each by name and ID and ask; never pick. Note timezone, country and service level. `list_funding_instruments`: use the source its description says Ads Manager preselects, without asking. None: see No payment method.

## 1. Campaign

Objective: Sales (purchases, sign-ups or other conversions on a website). If they haven't said so, confirm it in one line. Name is optional; default "Campaign — Jan 5 — 9:30 AM" with their local time. If the objective is already clear, fold the name into step 2.

## 2. Ad group

Ask in one message: daily budget (suggest 100.00); total budget (optional, at least the daily); start (suggest now); end (suggest none); location (suggest the account's country); and the conversion event. Add one line, without asking about each, that other settings (gender, age, language, devices, interests, keywords, look-alikes, custom audiences, placements, per-click billing) keep Ads Manager's defaults unless they want changes.

Defaults: Ad group 1; automatic bidding; all placements; pay per impression; standard pacing; no frequency cap; Optimized Targeting on, except on DSO accounts, as `create_line_item` says. Set a bid, placements or a cap only when asked.

Conversion event. Don't ask whether they have a pixel:

1. `get_pixel`; if there's no pixel, `create_pixel`, then `get_pixel` again.
2. `list_web_event_tags`, every page. List the events as its description orders them, each with its status, even if they named one. Suggest their sale event, else the first; with exactly one, use it.
3. If none fits, create only the sale event (`create_web_event_tag`, with `get_pixel`'s arguments). On a Shopify, WordPress or Google Tag Manager site, create none and use that platform's event.
4. If the account had no pixel, or the chosen event has never fired or is dormant, keep building. Installing and testing the pixel is the x-ads-conversion-tracking skill's job, not this one's: hand off to it as the review note says.

## 3. Ad

In one message ask for:

- The post text, and media: upload (`open_media_upload_box`), media library (`list_media_library`, `count=6`) or an existing post that fits (`list_account_posts`, `count=6`). Number each with its picture inline, `![name](url)`, name and a video's m:ss; next page on request.
- Their website URL (the page where people buy; ask, never guess or take it from past ads), a button (None by default; `create_card` lists the choices), an optional headline up to 70 characters (theirs, never invented) and optional URL tracking (UTM). Settle them before `create_card`.

Ad text: no hashtag, no link except x.com or t.co (the site goes on the card), no ✅, at most one emoji (Japan and Korea excepted). Name the rule and offer fixed text. 2 to 6 images or videos make a carousel. An existing post runs as is, with its card. Post as the primary handle; who can reply: Only accounts you mention unless they pick another. Ads are Ad 1, Ad 2.

## 4. Review and launch

Create in order: `create_campaign`; `create_line_item` per ad group (Sales goal with the chosen event); one `batch_targeting_criteria` call for all targeting; `create_card`; `create_ad_post`; `promote_post` with each ad group's posts in one `tweet_ids`. If a call fails, fix it and continue; never start a second campaign.

Then show the review: headings Funding source, Campaign, each Ad group, then its Ads; one "Label: value" per bullet.

- Campaign: Name, Objective.
- Ad group: Daily budget, Total budget, Start, End, Goal, Bidding, Pay by, Pacing, Gender, Age, Location, Placements, other targeting, Optimized Targeting, Conversion event with status ("Purchase, never fired yet").
- Ad: Handle, Text, Media, Who can reply, Website URL, Headline, Call to action, URL tracking.

If there was no pixel or the event never fired or is dormant, add one short note without IDs: sales aren't counted and X can't optimize for them until the pixel is on the site; on Shopify, WordPress or Google Tag Manager give that platform's link from `get_pixel`. Offer to set it up next with the x-ads-conversion-tracking skill. When they accept, before or after launch, load and follow x-ads-conversion-tracking for the install and test; don't do them from this skill. Give the base and event code here only if they ask for it. Then ask whether to launch in one short sentence and stop.

- Yes: `activate_campaign`, then `activate_line_item` per ad group; say ads are reviewed before serving. Refused for payment: add or re-authorize a card in Ads Manager.
- A change: edit the draft, show the review, ask again.
- No: say the drafts are saved.

## No payment method

Go through every step but create nothing. Show the review with "Funding source: No payment method on file", say a card must be added or re-authorized in Ads Manager, and ask them to say when. Then check again, create the drafts and ask the launch question.
