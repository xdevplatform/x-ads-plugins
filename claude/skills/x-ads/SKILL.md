---
name: x-ads
description: Run X (Twitter) advertising. Use when the user asks about their X ads, ad accounts, campaigns, ad groups, promoted posts, budgets, bids, targeting, audiences, the X pixel or conversion tracking, lead forms or leads, ad performance or spend, or wants to create, pause, or launch an ad on X. For a new Sales campaign (purchases or sign-ups on a website), use x-ads-build-campaign instead.
---

# X Ads

The X Ads connector (`https://ads-api.x.com/mcp`) works on the ads accounts the signed-in X user can access.

## How X ads are organized

An ads account holds campaigns. A campaign holds line items (ad groups). A line item holds promoted posts (the ads) and targeting criteria.

## Always start here

1. Call `list_ads_accounts`. Almost every other tool needs an `account_id` from it. If the user has several accounts, ask which one.
2. Get other IDs from the matching list or create tool (`list_campaigns`, `list_line_items`, `list_promoted_posts`, `list_funding_instruments`, `list_account_posts`).

## Build a new ad, in this order

For a new Sales campaign (purchases or sign-ups on a website), follow the x-ads-build-campaign skill instead of this list.

1. `list_funding_instruments` to pick how the campaign is paid for.
2. `create_campaign`.
3. `create_line_item`. Budgets and bids are in micros of the account currency (50000000 = 50.00).
4. `add_targeting_criterion`, or `batch_targeting_criteria` for more than a few criteria (up to 500 in one call). Location and interest targeting take IDs, not names: look them up with `search_targeting_locations` and `search_targeting_interests`. Give every line item a location before activating it: the advertiser's country unless they ask for other places.
5. `promote_post` with a post from `list_account_posts`, or a new one from `create_ad_post`.

To use images (JPG, PNG or WEBP, up to 5 MB) or videos (MP4 or MOV, up to 1 GB) from the user's device, call `open_media_upload_box` with the `account_id`. If you can read an image file yourself, upload it with `upload_ad_image` (`media_category` `tweet_image`). Upload a video in segments with `initialize_ad_video_upload`, `append_media_upload` and `finalize_media_upload`, then poll `get_media_upload_status` until processing succeeds. Then call `create_media_library_item` with each returned key and pass the keys in `media_keys` on `create_ad_post`.

## Spending money

Campaigns and line items always start as a draft and don't serve or spend. To see drafts, pass `with_draft=true` to `list_campaigns` or `list_line_items`. Only `activate_campaign` and `activate_line_item` make them spend real money. Before calling either, summarize the budget, schedule, and targeting and get the user's explicit confirmation.

To pause something that is running, set `entity_status` to `PAUSED` with `update_campaign` or `update_line_item`. To pause or remove a single ad, call `delete_promoted_post`; calling `promote_post` again with the same line item and post resumes it.

## Conversion campaigns

For campaigns meant to drive sales or leads, a working X pixel is strongly recommended: without one, conversions are not tracked and delivery cannot optimize on them. To set up, install, test or fix the pixel and conversion events, use the `x-ads-conversion-tracking` skill: it starts from `get_pixel` (and `create_pixel` if the account has none) and confirms with `check_pixel_events`.

## Lead Gen

For a Lead Gen campaign (people share their contact details in a form on X): `create_lead_form`, then `create_line_item` with `objective=LEADS` and the form's id as `lead_form_id`, then `create_card` with a `LEAD_FORM` destination, `create_ad_post` with the card, and `promote_post`. Lead forms need the X pixel: if `get_pixel` reports none, offer `create_pixel`. To read leads, call `create_leads_export`, poll `get_leads_export`, then `download_leads_export`. Only account administrators can export leads; they are personal data, so share them only with the advertiser and never put them in feedback.

## Performance

`get_account_stats` covers at most 7 days per call; for a longer range, make one call per 7 days and combine them. It supports `segmentation_type` (AGE, GENDER, PLATFORMS, LOCATIONS, METROS, REGIONS, CONVERSION_TAGS). REGIONS and METROS need a `country` ID from `search_targeting_locations` with `location_type=COUNTRIES` (US is `96683cc9126741d1`). Prefer `granularity` TOTAL or DAY for segmented calls. Use `get_campaign_reach` for reach and frequency, and `get_active_entities` to find what changed or served in a period.

## When something fails

If the user's request needs a tool or parameter that doesn't exist, an unexpected server error occurs, or the same tool fails twice:

1. Explain in plain words what didn't work and why.
2. Say you've already drafted feedback for the X Ads team, show the draft, and ask only whether to send it. For example: "That didn't work because X Ads doesn't support video pre-roll ads yet. I've drafted feedback for the X Ads team (below). Want me to send it?"
3. Call `submit_mcp_feedback` with that draft only after the user agrees. If they decline, don't send it.

Never include secrets, tokens, or personal data in the draft.
