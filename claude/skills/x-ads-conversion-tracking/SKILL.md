---
name: x-ads-conversion-tracking
description: Sets up X website conversion tracking end to end with the X Ads connector. Finds or creates the X pixel, creates only the conversion event the campaign needs (Purchase for Sales), installs the code in the site (or gives paste-in code in chat), tests that each event reaches X once, and confirms with check_pixel_events. Use when asked to set up, install, fix or check the X pixel or conversion events. Not for app events, Lead Gen forms, or conversion reporting.
---

# X conversion tracking

The X pixel has base code, which loads on every page, and event code, which records one conversion. Tools: `get_pixel`, `create_pixel`, `list_web_event_tags`, `create_web_event_tag`, `check_pixel_events`.

Never install `embed_code` from any tool: it counts a conversion on every page view.

## 1. Pixel and event

1. Pick the ads account (`list_ads_accounts`; ask if there are several).
2. `get_pixel`. If `pixel_id` is null, `create_pixel`, then `get_pixel` again. With `events_partial`, create nothing; check the account's events in Ads Manager first.
3. Decide what runs the site (step 2) before creating any event.
4. Use only the event the campaign needs: for Sales, a Purchase. Take one from `events` (its `fire_id`, `code`, `fire_when`). If two fit, use the one with the most general name. If none fits, call `create_web_event_tag` with that `missing_events` entry's arguments as given, then `get_pixel` again. Note the time: a new pixel or event counts only fires made 20+ minutes after it was created.

## 2. What runs the site

Check the code, or ask in chat. `integrations_in_use` is only a hint; the code decides.

- Shopify theme (`layout/theme.liquid`, `sections/*.liquid`, `shopify.theme.toml`). A Hydrogen or Oxygen storefront is own code.
- WordPress (`wp-config.php`, `wp-content/`, a theme's `functions.php`, WooCommerce).
- Google Tag Manager container on the pages (`googletagmanager.com/gtm.js`, `GTM-…`).

On these three, add no code and create no events. Give `integrations.<shopify|wordpress|gtm>` from `get_pixel` (it opens that platform's steps in Ads Manager's Events Manager) and walk them through:

- **Shopify:** install the X app from the Shopify App Store (apps.shopify.com/x), click Install to allow access, then in the X Sales Channel click Connect Your X Account, Connect X Handle and Setup X Ads Account. Its events show in Events Manager named `Shopify: …`.
- **WordPress:** in WordPress admin, Plugins → Add Plugin, search "X Pixel" (the link's Open WordPress admin button goes straight there), Install Now, Activate, then Connect X Ads, which fills in the Pixel ID and Conversion API token. With WooCommerce it sends WordPress Purchase, Add to Cart, Checkout and Content View, which covers Sales; it sends no sign-ups or leads, so say so rather than add code. On WordPress.com the button reads Connect WordPress. If Install Now fails: upload downloads.wordpress.org/plugin/x-pixel.zip under Plugins → Add Plugin → Upload Plugin.
- **Google Tag Manager:** Connect Google account, keep Client-side tagging ticked, Continue, Install next to the web container, leave "Track Google Tag Manager dataLayer standard events" ticked, tick the confirmation, Publish. That adds the base code as a Custom HTML tag on All Pages and creates GTM events (GTM Purchase, GTM Add to cart, GTM Sign up, …) that fire from the site's dataLayer events (`purchase`, `add_to_cart`, `sign_up`). Recommend it; write code only if they choose code instead.

Then go to step 5.

## 3. Install (agents that edit code: Claude Code, Codex, Grok CLI)

First show the plan (files, where the base code goes, where each event fires) and ask. Edit nothing before a yes.

**Base code,** once per page, in the shared layout or global head:
- Plain HTML with no template: each page's `<head>`, once.
- Next.js App Router: `app/layout.tsx`, with `next/script` (`id`, `strategy="afterInteractive"`). Pages Router: `pages/_app` or `_document`.
- Single-page app: `index.html`, never in a component that mounts on route changes.
- Already loads `uwt.js`: add `twq('config','<pixel_id>')` beside it instead of a second copy; leave other pixel IDs.

**Event code:** the event's `code` (same `fire_id`), called right after the action succeeds (`fire_when`): after the order API confirms, not on the button click, never on page load or in a mount effect without that success.
- Real values, never `null` or placeholders; drop the parameters you can't fill: `value` (order total paid, a number) and `currency` (ISO 4217), `conversion_id` (the order ID; otherwise a new unique ID), `contents` only with the real products, `email_address` or `phone_number` (E.164) only if the person entered them.
- Once per action: if it can only run on a confirmation page, guard it (for example sessionStorage keyed by the order ID) so a reload or back button doesn't fire it again.
- Only wire actions that exist. No checkout (bookings, quotes, calls)? Don't invent one: say so, and offer the event for what they do have, such as a contact form (Lead) or, if `create_url_rule_event` is available, a thank-you page's URL.
- A Content-Security-Policy must allow `static.ads-twitter.com`, `analytics.twitter.com` and `t.co`.

Don't commit, push or deploy without the user's OK.

## 4. Test locally

Run the site and use a browser you already have (no new installs). Do each action once through a test path (test mode, a sandbox card, a stub); never place a real paid order or charge a real card. With no safe path, stop before payment and say which event you couldn't test.

Check the network:
- Each page loads `https://static.ads-twitter.com/uwt.js` once and sends one `…/1/i/adsct` with `txn_id=<pixel_id>`.
- Each action sends exactly one `…/1/i/adsct` with `txn_id=<fire_id>` (the same request goes to both `analytics.twitter.com` and `t.co`, with one `event_id`) and `event` holding the real `value`, `currency` and `conversion_id`.
- Nothing with the `fire_id` on page load or on reload.

Nothing sent? Look for a consent banner, the CSP, or an ad blocker.

## 5. Confirm with X

- Changes count once they're live: help ship them the project's usual way (with their OK), then do each action once on the live site through its test path. Never ask them to place a real paid order; if the live checkout has no test mode, check after the first real customer order instead.
- 20+ minutes after the last `create_pixel` or `create_web_event_tag`, call `check_pixel_events` with `base_pixel.web_event_tag_id` and each event's `id`. `received: true` confirms it. A fire can take a few minutes to show; one made before the 20 minutes must be redone.
- Auto-created Page View and Landing page views stay UNVERIFIED until someone clicks an X ad; that's expected.

## Chat-only clients (claude.ai, ChatGPT, Grok)

You can't edit files. After steps 1–2, give:
1. `base_code`, to paste once before `</head>` on every page (or the site builder's site-wide header setting).
2. The event `code`, where it goes (right after the action succeeds, once), with each value to fill in and the rest left out.
3. How to test (step 4), then ask them to tell you when it's live so you can run step 5.

On Shopify, WordPress or Google Tag Manager, give only the link and steps (step 2).

## Report

Say which files changed, where the base code and each event are, what you tested and how, what you couldn't test, anything you created (pixel, events), and when to run `check_pixel_events`.
