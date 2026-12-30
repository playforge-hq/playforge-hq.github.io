# PlayForge (v13) — AI Game Creation Hub & Game-Dev Prompt Store

**Live:** https://playforge-hq.github.io/ · **Repo:** https://github.com/playforge-hq/playforge-hq.github.io

> **Free tool 1호 (2026-12-30 HST):** added **`tools/godot-hud-safe-area/`** → https://playforge-hq.github.io/tools/godot-hud-safe-area/ — *Godot 4 Mobile HUD Safe-Area & Notch Simulator*. 100% client-side (`$0`, 0 external requests, no uploads): 6 device presets (iPhone 16 Pro / 16 Pro Max Dynamic Island · iPhone SE · Pixel 9 Pro punch-hole · Galaxy S24 Ultra · iPad mini) with reference safe-area insets in portrait + landscape, local screenshot drop (`URL.createObjectURL`, image never leaves the browser), safe-area / HUD guide-box overlays, Fit vs 100% zoom, and a copy-ready Godot 4 `MarginContainer` GDScript built on `DisplayServer.get_display_safe_area()` + `visible_rect / screen_get_size()` conversion. Linked once from the `#storefront` outro row (`Free tool: Godot 4 HUD Safe-Area Simulator →`, existing `.sf-more` style — nothing else on the home page changed).

> **10 new real result renders — 기획도트 ChatGPT Instant test batch (2026-12-27 HST):** **128 → 138 result renders**. Ten verified PNGs (`ENV-021`, `ENV-028`, `ENV-020`, `ENV-016`, `CHAR-021`, `CHAR-031`, `ITEM-012`, `UI-023`, `3D-025`, `MKT-013`) arrived from Slack `기획도트` (`projects/ai-game-atlas-research/batches/dot-instant-test-10-received/`, $0, no image generation). `scripts/apply_dot10_batch.py` copied each PNG to `expansion_v3/samples/<queue output_path>.png`, marked the 10 queue items done (queue 55 → **65** done / 100 → **90** pending), re-encoded to WebP (long side ≤ 1024, ratio kept, q86 → 1024×576 ×6 · 1024×1024 ×3 · 683×1024 portrait ×1) and filled the 6 render fields of those 10 `data/prompts.json` items. Copy counters `128 → 138` in `index.html` · `js/app.js` (EN + KO) · `README.md` · OG card (`assets/playforge-og.png` re-rendered, cache buster `?v=20261227v13`).

> **995 expansion + Storefront (2026-12-27 HST):** the hub now carries **995 verified items** — 647 catalog entries (505 AI indie games · 142 resources) + 323 prompts (61 subcategories) + 25 Pro Guides — plus a new **#storefront** section that wires all **7 Payhip packs** (HUD Complete $17.99 · Godot 4 HUD Theme Pack $7.99 · Game UI & HUD Starter Kit $12 · AI prompt packs $0 / $9 / $19 / $39) and both **itch.io free starters** ($0). See “v12” below; older changelog sections quoting 953 / 494 / 318 / 116 / 60 describe the site before this date.

> **Payment notice update (2026-12-25):** Payhip checkout is now live — Stripe live checkout, card + Google Pay (verified on https://payhip.com/PlayForgeHQ). The site now reads `Payhip Stripe live checkout · card + Google Pay`; the production notice and both the EN/KO prompt-drawer copy were updated on this date. Earlier changelog entries below that quote the previous “Stripe payout activation pending” notice describe the site before this date.

“Build Games with AI. Ship Faster.” A static, pro studio site in one folder — **995 verified items**:
**505 AI Indie Games & Demos** (AI-native / AI-disclosed, across Steam · itch.io · Mobile · Roblox · Browser · YouTube),
a **Prompt Store** of **323 game-dev prompts** across **10 top categories · 61 subcategories** with **138 real result renders** and 10 free samples that copy in one click,
**25 deep Pro Guides** (155 steps · 33 copyable prompt templates · 86 pitfalls · 86 source links all HTTP 200) in five tracks A–E,
and **142 Build Your Own resources** — AI game platforms 14, dev toolkits 79 (incl. 52 advanced open-source MCP servers / agent stacks / art pipelines), asset stores 29, YouTube creators 20.

- `index.html` — single-page app (no build step); deep-navy header, **original 06a6943 key-art hero** (wireframe-anvil banner `assets/playforge-hero-banner.webp` + scrim + grid, `Build Games with AI. Ship Faster.`, hero search, `Open Prompt Store →` / `Explore 494 AI Games →` / `Build your own →`), 5-cell dynamic KPI strip, 4 mega tabs, OG/Twitter meta, `assets/pf-icon-v9-64.png` favicon
- `css/styles.css` — 06a6943 dark-navy/cyan hero + v5–v7 white & blue directory (white `#FFFFFF` · ice `#F4F7FC`/`#EEF4FF` · royal blue `#2563EB` · deep navy `#0B1221`); 4 mega tabs · 5 KPI cells · Pro Guides · Payhip pack cards; local OFL fonts via `@font-face` (Chakra Petch · Inter · JetBrains Mono); zero external requests
- `js/app.js` — **four mega tabs** (AI Indie Games · Prompt Store · **Pro Guides** · Build Your Own), search, platform/pricing/tag filters, sort, grid/compact view, `Load 36 more`, favourites (`localStorage`), detail drawer (platform badge + AI disclosure excerpt), **Prompt Store** (category drill-down, filters, model dropdown, prompt drawer, 1-click copy for free samples), **Pro Guides** (A–E category chips, level chips, search, step-by-step accordion, prompt-template copy buttons, verified source links with HTTP 200 badges), EN/KO toggle (default EN), brand constant `BRAND`, hero/KPI numbers computed live from JSON
- `data/catalog.json` — 647 items: 505 AI games + 142 resources (`meta.platform_counts`, `meta.v7`, `meta.v12`)
- `data/prompts.json` — 323 prompts (105 v2 + 213 v3 + 5 Dec-25 originals; 10 top categories · 61 subcategories; 138 images; 10 free samples; 313 paid prompts locked — `prompt_en: null`, only a ≤240-char preview ships)
- `assets/sf-*.webp` — 9 local storefront covers (1280×720 for the 7 Payhip packs, 1008×800 for the 2 itch.io free starters), converted from the existing official covers (no generation). `#storefront` in `index.html` + `.sf-*` block in `css/styles.css` + `sf.*` / `strip.*` keys in `js/app.js` (EN + KO)
- `data/guides.json` — 25 Pro Guides from `playforge_pro_library/guides_pro.json` (A–E categories, 155 steps, 33 prompt templates, 86 pitfalls, 86 facts, 86 unique sources)
- `assets/prompt-samples/*.webp` (73 v6) + `assets/prompts/*.webp` (65: 49 v7 + 6 Batch 1·2 + 10 dot-instant test) — web-optimised result renders (long side max 1024px, ratio kept, q=86)
- `assets/pf-icon-v9.png` (1024², transparent corners) + `pf-icon-v9-{512,180,64,32}.png` + `pf-icon-v9.webp` — the PlayForge v9 icon: bright royal-blue → cyan gradient rounded square, bold white geometric anvil silhouette + one small diamond spark (no play button, no text, no ornament) — header/footer/drawer logo, PNG favicon (`pf-icon-v9-64.png`), apple-touch (`pf-icon-v9-180.png`), OG mark and 512 Payhip profile. Legacy `playforge-logo.svg`, `playforge-logo-512.png`, `favicon.svg` stay in the folder unreferenced; the v8 crest files were removed
- `assets/icons/cat-ai-platforms.png` · `cat-tools.png` · `cat-assets.png` · `cat-creators.png` — 256×256 RGBA (transparent) HD pixel-art category icons cut from the 2×2 sheet (`tmp/playforge-categories-icons-sheet.png`): AI chip · steel-blue toolbox with wrench/hammer/lightning · isometric asset chest · coral monitor with play button + gold mic. Used on the 4 **Build Your Own** `#categories` cards (`CAT_ICONS` in `js/app.js` → `<img width="44" height="44" loading="lazy" decoding="async">` inside the 56 px `.cat-ico` tint tile) and as the 48 px fallback graphic on build cards without an official thumbnail. `ai_games` keeps its thin stroke SVG.
- `assets/playforge-og.png` — 1200×630 OG/Twitter card in the v9 dark hero style (`assets/playforge-hero-banner.webp` key art + `pf-icon-v9` + `Build Games with AI. / Ship Faster.` + `995 verified items` chip + `138 real result renders` tag, no text/icon overlap), rendered by `scripts/render_v9_og.py`; `og:image` / `twitter:image` carry the cache buster `?v=20261227v13`
- `assets/promo-mcplix.webp` · `promo-flopdesk.webp` · `promo-playforge.webp` · `promo-receipt-ledger.webp` · `promo-review-collector.webp` — 1200×630 (WebP) featured-ecosystem card headers + slim native banner thumbs, built by `scripts/render_v10_promo.py` (existing OG cards converted; Receipt Ledger / Review Collector composed from their existing app icons + site fonts, `$0`, no `images` calls)
- `data/catalog.json` → each of the 494 `ai_games` entries carries `thumb_url` (official image URL verified HTTP 200 + image/* + ≥200×100 px, or `null`) and `thumb_fit` (`cover` / `contain`); `meta.v10` records the per-platform counts. **487/494 real official thumbnails, 7 honest `null` → navy/blue platform fallback card** (0 generated images)
- `assets/playforge-hero-banner.webp` — 1344×756 hero key art restored from commit `06a6943`
- `assets/fonts/` — local OFL woff2: **Chakra Petch** 600/700 (display), **Inter** variable (body), **JetBrains Mono** variable (prompt/code) + OFL licence texts
- `data/verification.json` (v2 URLs) · `data/verification-v7.json` · `data/test-results.json` · `data/test-results-v7.json` (Playwright smoke 36/36) · `data/test-results-v9.json` (Playwright smoke 41/41) · `data/test-results-v10.json` (Playwright smoke 23/23) · `data/prompts.v6.backup.json`
- `scripts/` — `merge_v7.py` (idempotent v7 mega-merge), `verify_v7.py`, `smoke_v7.py`, `smoke_v9.py`, `smoke_v10.py`, `fetch_game_thumbs.py` (+ `thumb_audit.json`), `render_brand_assets.py`, `render_v9_og.py`, `render_v10_promo.py`, `sync_prompts.py`, `merge_230.py`, `build_catalog.py`, `verify_links.py`, `playwright_test.py`, backups `catalog.v9.backup.json`, `catalog.v6.backup.json`, `catalog.v2-100.backup.json`
- `VERIFICATION.md` — verification report (v3 → v5 → v7 → v8 → v9 → v10)

### v10 — official 16:9 thumbnails · Featured Tools & Packs · promo banners · chamfer fix (2026-12-24, $0, `images` CLI calls: 0)

- **Official thumbnails for all 494 AI games** (`scripts/fetch_game_thumbs.py`): no image generation. Each `thumb_url` is the image the game's own official page / API declares — Steam store-page `og:image` (`capsule_616x353.jpg`, 248/248), itch.io page `og:image` (198/199), Roblox official thumbnails API 768×432 (10/10), Google Play page `og:image` + Apple iTunes `artworkUrl512` (12/12), YouTube `maxresdefault`/`hqdefault` (5/5), Browser page `og:image`/hero (14/20). Every candidate was fetched without Referer and passed HTTP 200 + `Content-Type: image/*` + decodable + ≥200×100 px; **487/494 applied, 7 `null`** (Cloudflare 403, DNS/TLS failure, or no image on the official page) → clean navy/blue platform graphic fallback. Square app icons and square itch covers use `thumb_fit: contain` on a navy gradient; landscape art fills the 16:9 slot (`object-fit: cover`).
- **Cards + drawer:** every AI game card gets a 16:9 rounded thumb with platform chip (`loading="lazy"`, `decoding="async"`, `referrerpolicy="no-referrer"`, `onerror` → platform fallback, never a broken-image icon); compact list view shows a small 16:9 thumb; the detail drawer opens with the large thumb + `Image from official store page` credit.
- **Featured Tools & Packs** (replaces the old studio row): eyebrow `FEATURED ECOSYSTEM`, title `Featured Tools & Packs`, sub `Selected tools, utilities, and starter packs for indie game creators.`, small `Sponsor a slot →` link (mailto), field badges `MCP Tool` · `Starter Pack` · `Free App` · `Compliance` · `Prompt Pack` (no more repeated MADE BY US), 5 promo-banner card headers, Prompt Packs count `318 game-dev prompts (128 renders)`, honesty note `Includes house products operated by PlayForge.` (KO equivalents included).
- **Slim native banner strip** under the games grid: MCPlix (`Explore MCP Tools →`) + FlopDesk (`Preview Packs · Coming soon →`) with small banner thumbs, 1-line summaries; stacks cleanly at 390 px.
- **Copy + chamfer polish:** directory heading `AI Indie Games` (KO `AI 인디게임`); hero search box + the two ghost CTAs now draw their 1px line with clipped `::before` / `::after` layers (outer polygon / inner polygon `cut + √2 − 1`) so the 45° cut corners keep a continuous 360° 1px border; the inner `Search` button uses the same 45° chamfer on top-left and bottom-right, parallel to the box.
- **Preserved:** 06a6943 hero banner, `pf-icon-v9`, 953 verified items (494 · 318 · 25 · 116), Payhip links + Stripe-pending notice, paid `prompt_en: null`, EN 0 Hangul, local fonts only, 0 external scripts.

### v9 — back to the original look, new anvil+spark icon only (2026-12-24, $0, `images` CLI calls: 1)

- **Design rollback to `06a6943`:** the dark-navy/cyan wireframe-anvil hero banner (`assets/playforge-hero-banner.webp`), hero scrim + grid, `Build Games with AI. Ship Faster.` headline, hero search and the three stacked CTAs (`Open Prompt Store →` · `Explore 494 AI Games →` · `Build your own →`) + the white & blue directory below are restored exactly as first published. All v7/v8 hero experiments (pure-CSS light hero, glass stack, v8 cinematic 3D theme, `Cinzel`, `pf-v8-hero-*`, `pf-v8-world-band`) are removed.
- **Only the icon changed:** the new v9 icon (`pf-icon-v9.webp`, generated once with the `images` CLI) — simplified bright royal-blue→cyan gradient rounded square with a bold white geometric anvil + one small diamond spark (no play button, no text) — is the header, footer and drawer logo; favicon `pf-icon-v9-64.png`, apple-touch `pf-icon-v9-180.png`; the OG card is the v9 dark hero-banner card with the v9 icon mark (`?v=20261224v9` cache buster). The v8 crest files were removed (as were the v8 hero art and Cinzel font).
- **Latest data & honesty kept:** 953 verified items — 494 AI games, 318 prompts (128 real renders), 25 Pro Guides (`data/guides.json` + Pro Guides tab), 116 resources (tools 68); every number is rendered live from JSON. Payhip links (`PlayForgeHQ`, `NzGsu` $0, `PTIcu` $9, `zLbO6` $19, `pOawm` $39) + “Payhip store live · Stripe payout activation pending” notice unchanged; paid `prompt_en: null`; EN mode 0 Hangul; 0 external requests.

### v7 — mega merge (2026-12-24, $0, `images` CLI calls: 0)

- **Catalog:** `extra_ai_games.json` (+236 verified games: Steam 100 · itch.io 136, 0 duplicates) → ai_games **258 → 494** (Steam 248 · itch.io 199 · Browser 20 · Mobile 12 · Roblox 10 · YouTube 5). `pro_resources.json` (+52 open-source MCP/agent/art tools) → tools **16 → 68**, Build Your Own **64 → 116**.
- **Prompts:** `new_prompts_v3.json` (+213 originals, ids VFX-013…MKT-030, 0 Hangul in `prompt_en`, bracket variables on all 213) → **105 → 318**; top counts 32 / 35 / 32 / 32 / 36 / 35 / 30 / 30 / 30 / 30 (textures-3d includes 4 v6 cross-listed items; primary 32). 55 PNG results → WebP in `assets/prompts/` → **128 result images**. Paid bodies stay locked; the 10 v6 free samples remain the only full prompts shipped.
- **Pro Guides:** new `data/guides.json` + **Pro Guides** mega tab (03) — category A–E chips, level chips, search, read time, step accordion, prompt template copy, facts, pitfalls, tools, sources with HTTP 200 badges; 86 unique source URLs all HTTP 200 on 2026-12-24 (1 source is http:// — kept as published).
- **Design:** hero banner image removed → pure-CSS light premium hero (grid + mesh glow + CSS glass stack, dynamic chips). New minimalist **PF** monogram (logo + favicon + 512 PNG), rebuilt OG card. Palette unchanged.
- **Honesty:** Payhip links kept (`PlayForgeHQ`, `NzGsu` $0, `PTIcu` $9, `zLbO6` $19, `pOawm` $39) and “Payhip store live · Stripe payout activation pending” notice kept verbatim. v7 expansion packs show the real planned pack name/price with “checkout opens once Stripe goes live” — no Payhip link is attached to them.

## What is inside

| Shelf | Entries | What it is |
|---|---|---|
| **AI Indie Games & Demos** (`ai_games`) — default tab | **505** | Steam 250 · itch.io 208 · Browser 20 · Mobile 12 · Roblox 10 · YouTube 5. Every entry is AI-native or AI-disclosed; disclosure excerpts preserved |
| AI Game Platforms (`ai_platforms`) | 14 | 01 · Make it — prompt-to-game tools, AI asset generators, platform rules |
| Dev Toolkits & Hubs (`tools`) | 79 | 02 · Build it — 16 v6 tools + 52 advanced open-source MCP servers, agent stacks, ComfyUI/pixel/3D/audio pipelines + 11 Dec-25 additions |
| Asset Stores & Packs (`assets`) | 29 | 03 · Dress it — marketplaces and free packs |
| YouTube Creators (`creators`) | 20 | 04 · Learn it — game-dev, engine, 3D and AI channels |
| **Prompt Store** — mega tab 02 | **323** | 61 subcategories (10 top categories; audio adds `interaction-sfx`) · 138 result images · 10 free samples · 313 paid singles ($2.99 / $3.99 / $4.99) · planned packs incl. `pack_expansion_2026_12` (5 prompts) |
| **Pro Guides** — mega tab 03 | **25** | 5 tracks A–E · 155 steps · 33 prompt templates · 86 pitfalls · 88 measured facts · 86 verified sources |
| **Storefront** (`#storefront`) | **7 Payhip + 2 itch.io** | HUD Complete $17.99 · Godot 4 HUD Theme Pack v1.2 $7.99 (launch) · Game UI & HUD Starter Kit $12 · AI prompt packs $0 / $9 / $19 / $39 · itch.io free: Cozy Fantasy Free Lite v1.2, Free Sample 10 |

### v13 — 10 more real result renders · dot-instant test batch (2026-12-27 HST, $0, `images` calls: 0)

- **Source:** `projects/ai-game-atlas-research/batches/dot-instant-test-10-received/` — 10 PNGs generated by Slack `기획도트` (ChatGPT · Instant default) from the exact v3 prompts: `ENV-021` (1672×941) · `ENV-028` (1672×941) · `ENV-020` (1672×941) · `ENV-016` (1254×1254) · `CHAR-021` (1254×1254) · `CHAR-031` (1672×941) · `ITEM-012` (1254×1254) · `UI-023` (1672×941) · `3D-025` (1672×941) · `MKT-013` (1024×1536). Originals stay in `dot-instant-test-10-received/` and are copied byte-identical into `expansion_v3/samples/<queue output_path>.png`.
- **Applied (`scripts/apply_dot10_batch.py`, idempotent, backups `*.before_dot10.json`):** `data/prompts.json` — only `image · image_original · image_w · image_h · image_bytes · queue_status` of those 10 items change; `meta.image_count` **128 → 138**, `meta.v7.images_total` 138, `images_v3` **55 → 65**, `image_queue_v3` done **65** / pending_external **90**, `v7_data_hash` `97b7edad194f6969`, `synced_at` `2026-12-27T20:38:24Z`; research `new_prompts_v3.json` + `IMAGE_QUEUE_V3.json` (65 done / 90 pending).
- **WebP (`assets/prompts/`):** max long side 1024px, aspect ratio preserved (no crop, no pad), q86 method 6 — 6 × 1024×576 (151,344 · 118,452 · 154,362 · 63,618 · 97,084 · 69,646 B), 3 × 1024×1024 (169,172 · 127,532 · 105,412 B), 1 × 683×1024 portrait (55,432 B). `MKT-013` keeps its 2:3 ratio; the site's existing 1:1 `object-fit: cover` card / drawer frame center-crops it like every 16:9 render (no distortion, no CSS change).
- **Honesty notes carried from the source README:** `ENV-016` is a 4×4 showcase grid concept, not a verified seamless 32px engine tile sheet; `MKT-013` is native 1024×1536 (2:3), not 1200×1800. All 10 are showcase images, not engine-ready tiles, meshes or functional UI.
- **Copy / OG:** `128 → 138` in `index.html` (meta description · hero-sub · mega-sub · ps-banner-text), `js/app.js` (EN + KO `mega.promptsSub` · `ps.bannerText` · `studio.p5d`), `README.md`; `assets/playforge-og.png` re-rendered by `scripts/render_v9_og.py` (`138 real result renders`), OG/Twitter cache buster `?v=20261227v13`.
- **Tests:** `scripts/smoke_dot10.py` (local Playwright) · `scripts/live_dot10_check.py` (live) · updated expectations in `smoke_995.py` · `live_995_check.py` · `smoke_batch12.py` · `live_batch12_check.py` (138 / 65 / 90).

### v12 — 995 expansion + Storefront (2026-12-27 HST, $0, `images` calls: 0)

- **42 staged items merged** (`scripts/merge_batch_995.py`, idempotent, backups `data/catalog.pre-995.backup.json` · `data/prompts.pre-995.backup.json`): 23 from `data/research-batch-2026-12-25.json` + 19 from `data/sales-muse-batch-2026-12-25.json` (normalized from the sales-muse list, re-verified HTTP 200 on 2026-12-27 HST).
  - catalog **610 → 647**: ai_games 494 → **505** (Steam +2 · itch.io +9) · tools 68 → **79** · assets 18 → **29** · creators 16 → **20** · ai_platforms 14 → resources 116 → **142**.
  - prompts **318 → 323**: `CODE-031` (Godot 4 physics interpolation), `CODE-032` (Roblox Luau NPC pathfinding), `AUD-031` (interactable prop SFX — new subcategory **audio/interaction-sfx**), `DES-031` (Steam Next Fest workback plan), `ENV-036` (water autotile kit; render queued). All re-authored originals (`source_type: original_upgraded`, `inspired_url` = public reference), locked, single $3.99, planned pack `pack_expansion_2026_12` — no Payhip link. Subcategories 60 → **61**.
  - guides 25 (unchanged). **Verified total = 647 + 323 + 25 = 995.**
  - Sales-muse prompt-idea repos/pack (Game-Prompt-Codex, Learning-Games-prompts, make-it-a-game, roblox-dev-skills, japanmountainfuji Prompt Pack) are third-party reference material → indexed as Resources (tools/assets), not as PlayForge prompts (0 paid prompt bodies copied).
- **Storefront funnel** — new `#storefront` section between the slim studio strip and Build Your Own: 3 featured HUD cards (HUD Complete Bundle $17.99 / list $21.99 · Godot 4 HUD Theme Pack v1.2 $7.99 / list $9.99 launch · Game UI & HUD Starter Kit $12.00), 4 AI prompt pack cards ($9 / $19 / $39 / $0), then a navy itch.io panel with both $0 starters (Cozy Fantasy Free Lite v1.2 · Free Sample 10) and closing CTAs to payhip.com/PlayForgeHQ and playforgehq.itch.io. Subtle top strip above the hero + nav `Storefront` link + footer link.
- **AI keywording** — Prompt Store pack cards and prompt-drawer pack names now say `AI` (e.g. `AI Game-Art Starter — VFX & Characters`, `Complete AI Game-Dev Mega-Pack`, `PlayForge AI Game-Dev Prompt Packs on Payhip`); storefront kickers use `AI Game-Dev · …`.
- **Copy/counters** — 995 · 505 · 323 · 142 · 61 in index.html meta/OG/Twitter, hero, KPI, mega tabs, Prompt Store banner/notice, footer, EN + KO i18n, `links/index.html` (Hub card + Payhip 7-pack store card + new itch.io free card). Verification date copy → Dec 25, 2026.
- **Tests**: `scripts/smoke_995.py` **58/58 PASS** (local) · `scripts/live_995_check.py` (live) · `scripts/live_pay_notice_check.py --local` 28/28 · `scripts/smoke_batch12.py` 25/25.

### Rebuild / verify locally

```bash
cd projects/ai-game-atlas
python3 scripts/merge_v7.py           # idempotent: rebuilds catalog.json, prompts.json, guides.json, assets/prompts/*.webp from the backups + research
python3 scripts/merge_v7.py --check   # compare in memory vs disk
python3 scripts/render_v9_og.py       # re-render the v9 OG card (hero banner + pf-icon-v9, dark v9 style) (Playwright)
python3 scripts/verify_v7.py          # Python integrity checks → data/verification-v7.json (20/20)
python3 scripts/smoke_v9.py           # Playwright smoke → data/test-results-v9.json (41/41) + live-v9-*.png screenshots
python3 scripts/fetch_game_thumbs.py collect|validate|report|apply   # v10 official thumbnails (resumable cache in /workspace/tmp/pfthumbs)
python3 scripts/render_v10_promo.py   # v10 promo banners → assets/promo-*.webp
python3 scripts/smoke_v10.py          # Playwright smoke → data/test-results-v10.json (23/23)
python3 scripts/merge_batch_995.py    # 995 expansion: 42 staged items → catalog 647 · prompts 323
python3 scripts/smoke_995.py          # Playwright smoke → screenshots/local-995-report.json (58/58)
python3 scripts/live_pay_notice_check.py --local   # payment wording (28/28)
python3 scripts/live_995_check.py     # live checks → screenshots/live-995-report.json + 01/02/03-live-*.png
```

`merge_v7.py` reads only the research folder (`projects/ai-game-atlas-research/playforge_pro_library/` and `prompts/expansion_v3/`), writes once to `scripts/catalog.v6.backup.json` + `data/prompts.v6.backup.json`, then rebuilds deterministically (re-running changes 0 bytes). It never calls the `images` CLI.

## Run locally

```bash
cd projects/ai-game-atlas
python3 -m http.server 8080
# open http://localhost:8080/
```

## Rename the brand

Change `const BRAND = "PlayForge";` at the top of `js/app.js` — header, footer and document title follow. Static `<title>`, meta description, OG/Twitter tags, favicon, OG card and logo files live in `index.html` + `assets/`.
