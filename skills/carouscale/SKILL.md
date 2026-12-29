---
name: carouscale
version: "1.3.8"
description: Use Carouscale from an AI agent to replicate a TikTok photo carousel for the user's product, generate a new carousel for a product, browse winning TikTok Shop carousels (Trends), check credits, or follow a generation job. Works through the Carouscale MCP server (tools account_show, credits_estimate, tendances_list, content_analyze, job_status, repliquer_submit, creer_submit, slide_redo). Requires an API key and a Carouscale Max plan, or a Data plan for read-only access; generations, Trends pages and carousel analyses use the account's credits.
license: MIT
compatibility: "Claude Code, Codex, Cursor, VS Code, Gemini CLI or any MCP client. Requires the `carouscale` MCP server (https://api.carouscale.com/api-mcp) connected with a Carouscale API key."
metadata:
  author: carouscale
  homepage: https://www.carouscale.com/mcp
  docs: https://www.carouscale.com/api-docs
  triggers:
    - "replicate this TikTok carousel for my product"
    - "make a carousel for this product"
    - "show me trending TikTok Shop carousels"
    - "how many Carouscale credits do I have"
    - "is my Carouscale batch ready"
    - "réplique ce carrousel pour mon produit"
---

# Carouscale

Carouscale turns winning TikTok Shop photo carousels into carousels for the user's
own product. You drive it through the `carouscale` MCP tools, on behalf of the
user's account.

## Setup (when the user asks to install or connect Carouscale)

1. **Install this skill** for your client, if it is not installed yet:
   `npx skills add AntoineMarchi/carouscale-skills`, or copy this file to the
   client's skills folder (Claude Code: `~/.claude/skills/carouscale/SKILL.md`).
2. **API key.** The user creates it in the Carouscale console:
   https://www.carouscale.com/api (Max plan, or Data plan for reading only). Offer two ways and let the
   user choose:
   - they run the connect command below themselves with their key (safest);
   - or they give you the key and you write it only into the client's MCP
     configuration. Never print it back, never save it anywhere else.
3. **Connect the MCP server** `https://api.carouscale.com/api-mcp` with the header
   `Authorization: Bearer <key>`:
   - Claude Code:
     ```bash
     claude mcp add carouscale --transport http \
       https://api.carouscale.com/api-mcp \
       --header "Authorization: Bearer csk_live_..."
     ```
   - Codex (`~/.codex/config.toml`):
     ```toml
     [mcp_servers.carouscale]
     url = "https://api.carouscale.com/api-mcp"
     headers = { Authorization = "Bearer csk_live_..." }
     ```
   - Cursor (`~/.cursor/mcp.json`), Gemini CLI (`~/.gemini/settings.json`, key
     `httpUrl`), VS Code (`.vscode/mcp.json`, `"type": "http"`): a `carouscale`
     server with that URL and header. Other clients: https://www.carouscale.com/mcp
4. **Verify.** The client may need a restart to load the server. Then call
   `account_show` and tell the user their plan and credits left. If it returns
   `auth` or `no_access`, see the error table below.

## Golden rules

1. **Nothing paid without the user's clear go.** `repliquer_submit`,
   `creer_submit` and `slide_redo` spend the subscription's credits. Always call `credits_estimate`
   first, tell the user the cost and how many credits they have left
   (`account_show`), and wait for an explicit yes.
2. **One new `operation_id` per generation** (for example `rep-20261129-1`). It is the
   idempotency key: replaying the same id returns the same job and never charges
   twice. Reuse it only to retry the very same request after a network error;
   never reuse it for a different request.
3. Credits are charged **slide by slide, as each slide is rendered**, not at submit.
4. Never invent a job id, a status, an image URL or a tool. Read them from responses.
5. **Two reading tools use credits** (same price on Max and Data):
   - `tendances_list`: 1 credit for every 10 carousels returned, rounded up (`limit` 30 =
     3 credits, 120 = 12 credits). An empty page is free, and so is the very same call
     repeated within 10 minutes.
   - `content_analyze`: 1 credit, then free for 30 days for that same carousel.

   Both answer with `credits: { charged, balance }`: keep an eye on `balance`. A single page
   the user asked for needs no extra question. Before several pages or a series of analyses,
   tell the user the total cost and the credits left, and wait for their yes. Never loop
   over the whole catalog on your own.
6. Free tools: `account_show`, `credits_estimate`, `job_status`.
7. Reads can use every credit down to 0. On the Max plan, a read never triggers auto top-up,
   and credits are shared with generations: do not spend on reads what the user needs for a
   batch. On the Data plan, if the user turned on auto top-up, reads trigger it and their card
   is charged: say so before a long series of reads.

## Workflows

### Replicate a TikTok carousel for a product
1. Get the TikTok carousel link and the product link (TikTok Shop or online store).
   If the user has no carousel in mind, find one with `tendances_list` (below).
2. `credits_estimate { kind: "clone", url: <TikTok link> }`. The number of slides
   follows the original carousel; the user does not choose it. If the answer has
   `slides_known: false`, the post is not in the catalog: say the cost is for 4
   slides and the real count is read at launch (if credits are short for the whole
   batch, nothing is launched or charged).
3. After the user's yes:
   `repliquer_submit { url, product: { url }, operation_id }`.
   Optional: `adaptation` (free-text instruction, for example "use a winter setting"),
   `lang` (fr, en, es, it, de), `no_text: true` to keep slides without rewritten
   text, `replace: false` to keep the original product.
4. Poll `job_status { job_id: <batch_id> }` every 20 to 30 seconds until
   `finished` is true (or `done + failed` equals `expected_slides`), then give the
   user the `image_url` of each slide. A batch usually takes a few minutes. If some
   slides failed, tell the user which ones: their credits are refunded (`credits`
   gives `charged`, `in_progress` and `refunded`), and `slide_redo` can relaunch
   them (below). If `error_code` is set, the batch
   stopped: stop polling and tell the user (`insufficient_credits` = top up in the app; `risk_warning` = carousel at risk of a TikTok sanction, nothing charged, ask the user before resending with `accept_risk: true`).
   Images are kept 7 days: tell the user to download them (after that, `image_url`
   is null and `expired` is true).

### Relaunch a failed slide
A slide with `status: "failed"` in `job_status` can be relaunched, like the app's
button: tell the user it costs the slide's price again (3 credits, refunded if it
fails again), wait for their yes, then `slide_redo { job_id, n }` and follow it with
`job_status`. A slide already delivered or in progress is never charged twice, so
replaying the call is safe. Not possible after 7 days.

### Create a new carousel for a product
1. Get the product link.
2. `credits_estimate { kind: "creer", slides: <n> }` and announce the cost. Carouscale
   picks the number of slides; `slides` in `creer_submit` is only an optional cap.
3. After the user's yes: `creer_submit { product: { url }, operation_id }`
   (optional `lang`, `no_text`, `slides`).
   If the response has `data.warning` with `code: "counterfeit_risk"`, the product is a likely
   counterfeit (TikTok Shop product on our counterfeit lists). This is only a warning in the
   response: the batch has already started and is charged like any other. Show the user the
   `message` (in their account's language): TikTok penalizes counterfeits and holds the creator
   responsible, so advise choosing another product next time. Only a TikTok Shop product link is
   checked; with no risk, `warning` is absent.
4. Follow it with `job_status` as above.

### Browse Trends
`tendances_list { market, niche?, seller_only?, q?, limit? }` returns carousels that
sell (id, link, product, views…). Markets: FR, US, GB, ES, IT, DE, PL.
`niche` takes the exact English name below, never a translation or a short form such as
"beauty" (any other name returns an empty page, free of charge). Several niches: separate
them with `|`, 200 characters at most. Niches: `Beauty & Personal Care`; `Menswear & Underwear`; `Womenswear & Underwear`; `Household Appliances`; `Health`; `Phones & Electronics`; `Books, Magazines & Audio`; `Textiles & Soft Furnishings`; `Home Supplies`; `Sports & Outdoor`; `Shoes`; `Food & Beverages`; `Toys & Hobbies`; `Furniture`; `Fashion Accessories`; `Tools & Hardware`; `Home Improvement`; `Pet Supplies`; `Kitchenware`; `Automotive & Motorcycle`; `Jewelry Accessories & Derivatives`; `Baby & Maternity`; `Computers & Office Equipment`; `Luggage & Bags`; `Collectibles`; `Muslim Fashion`; `Pre-Owned`; `Virtual Products`; `Kids' Fashion`.
`limit` goes up to 120 (default 30): ask for what you need, you pay 1 credit for 10
carousels returned, with no daily limit. `credits_estimate
{ kind: "tendances", limit }` gives the highest price of a page. `content_analyze { carousel_id }` (1 credit, then
free for 30 days for that carousel) gives the details of one carousel from that list (product, author, market, niche, slides,
title, caption, hashtags) and `slides_sheet`: one image with all its original
slides in a grid (left to right, then top to bottom). Look at it to read the hook
and every slide; the breakdown is yours to write. To replicate one, pass its TikTok link to
`repliquer_submit`.
Both also return `warning` (`sexual_content`, `before_after`, `product_page_price`, `weight_loss`,
`political_content`, `health_expert` for a doctor, dermatologist or medical setting, `beauty_claim` for an
exaggerated beauty promise, `promo_without_price` for a deal or exceptional price announced without
any figure, `body_impurities` for close-ups of body impurities (peeling skin, blackheads, wounds),
`irrelevant_promotion` for complete outfits laid out flat with several different items, where the linked
product is not clearly featured, `unlisted_brands` for a beauty mystery box showing brands its product
listing does not name, or null) and
`warning_message`: a carousel with a warning risks a TikTok sanction. Tell the user before
suggesting it; replicating it needs their explicit go (see `risk_warning` below).

### Account and credits
`account_show` returns the plan, the credits left and whether API access is on.

## When something fails

Every response carries a `request_id`; give it to the user if they need support.

| Error code | What to do |
|---|---|
| `no_access` | The account has neither the Max nor the Data plan. Say so; do not work around it. |
| `suspended` | The subscription has an unpaid invoice. Tell the user to fix billing. |
| `insufficient_credits` | Not enough credits for this generation or read: nothing charged, no data returned. Suggest topping up in the app. Do not retry in a loop. |
| `key_limit` | The key reached the credit limit its owner set: nothing charged. The user can raise it in the console. |
| `risk_warning` | The carousel risks a TikTok sanction (sexual innuendo, before / after, product page with a price, deal announced without a price, close-ups of body impurities, flat-lay outfits with no product clearly featured). Show the warning, say we advise against it, and ask the user. Only if they still want it, resend `repliquer.submit` with `accept_risk: true` (new `operation_id` if the job had started). Never set `accept_risk` on your own. |
| `bad_scope` | The key is read-only. The user needs a key with generation rights (Max plan; the Data plan only reads). |
| `need_operation_id` | Add a new unique `operation_id` to the generation. |
| `rate_limited` | Too many calls in a minute: wait, then retry. |
| `auth` | The key is missing, wrong or revoked. Ask the user to check it in the console. |

Full reference: https://www.carouscale.com/api-docs
