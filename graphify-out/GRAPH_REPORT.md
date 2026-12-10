# Graph Report - design-  (2026-12-10)

## Corpus Check
- 70 files · ~249,388 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 841 nodes · 1270 edges · 42 communities (33 shown, 9 thin omitted)
- Extraction: 89% EXTRACTED · 11% INFERRED · 0% AMBIGUOUS · INFERRED: 143 edges (avg confidence: 0.82)
- Token cost: 1,749,360 input · 0 output

## Community Hubs (Navigation)
- Mastercard Meta MiniMax Mintlify
- Vercel Geist Airbnb Apple
- PlayStation Raycast Renault Revolut
- Uber Wired Vodafone Wise
- Expo Figma Framer
- Sentry Shopify Spotify
- HashiCorp IBM Kraken Dark
- Warm Cream Dev Docs
- Intercom Lovable Linear
- Automotive BMW Bugatti Cal
- Warp Webflow Zapier
- Airtable Binance
- Coinbase Cursor
- Miro Mistral Pill Brands
- Ollama OpenCode Paper
- Claude Clay Coral Cream
- Cohere ElevenLabs
- Vercel VoltAgent xAI
- ClickHouse Composio Yellow
- NVIDIA Notion
- SpaceX Tesla Monochrome
- Ferrari Rosso Corsa
- Nike Campaign Billboard
- Lamborghini Black Hexagon
- Together AI Polarity
- The Verge Editorial
- Superhuman Inverted Pricing
- MongoDB Green Teal
- Runway Cinematic
- Sanity Coral Dot
- Pinterest Masonry Red
- Stripe Indigo Mesh
- Supabase Emerald
- Composio Toolkit Cards
- ElevenLabs Voice Rows
- Expo Workflow Steps
- Figma Promo Banner
- ElevenLabs Waveform Card
- ElevenLabs Featured Tier
- Expo Ecosystem Tile
- Expo IDE Mockup
- Expo Featured Tier

## God Nodes (most connected - your core abstractions)
1. `HashiCorp Design System` - 17 edges
2. `design- repository (68 DESIGN.md files)` - 15 edges
3. `Apple design analysis` - 14 edges
4. `Lamborghini Design System` - 14 edges
5. `Mastercard Design System` - 14 edges
6. `Nike Design System (DESIGN.md)` - 14 edges
7. `Sentry Design System (DESIGN.md)` - 14 edges
8. `Airtable design analysis` - 13 edges
9. `Binance design analysis` - 13 edges
10. `Bugatti design analysis` - 13 edges

## Surprising Connections (you probably didn't know these)
- `Bimodal button shapes (marketing pill vs 6px app square)` --semantically_similar_to--> `Two button grammars (blue pill vs utility rect)`  [INFERRED] [semantically similar]
  DESIGN.md → designs/apple/DESIGN.md
- `design- repository (68 DESIGN.md files)` --references--> `Airtable design analysis`  [INFERRED]
  README.md → designs/airtable/DESIGN.md
- `design- repository (68 DESIGN.md files)` --references--> `Binance design analysis`  [INFERRED]
  README.md → designs/binance/DESIGN.md
- `design- repository (68 DESIGN.md files)` --references--> `BMW corporate design analysis`  [INFERRED]
  README.md → designs/bmw/DESIGN.md
- `design- repository (68 DESIGN.md files)` --references--> `Bugatti design analysis`  [INFERRED]
  README.md → designs/bugatti/DESIGN.md

## Hyperedges (group relationships)
- **Near-black primary CTA convention (black, not blue)** — design_ink, designs_airtable_design_near_black_primary_cta, designs_cal_design_near_black_primary_cta, designs_clay_design_near_black_primary_cta [INFERRED 0.85]
- **Featured pricing tier signalled by surface inversion** — designs_cal_design_pricing_tier_card_featured, designs_claude_design_pricing_tier_card_featured, designs_clay_design_pricing_tier_card_featured [INFERRED 0.85]
- **Real product UI shown inside marketing cards** — designs_cal_design_product_ui_fragments, designs_cal_design_hero_app_mockup_card, designs_claude_design_product_mockup_card_dark, designs_claude_design_code_window_card, designs_clay_design_saturated_feature_cards [INFERRED 0.85]
- **Featured Pricing Tier via Surface Inversion/Lift** — designs_coinbase_design_pricing_tier_featured, designs_cursor_design_pricing_tier_featured, designs_elevenlabs_design_pricing_tier_featured, designs_expo_design_pricing_tier_featured, designs_clickhouse_design_pricing_tier_card_featured, designs_framer_design_pricing_card_featured [INFERRED 0.85]
- **Real Product UI Mockups as Hero Chrome** — designs_clickhouse_design_code_window_card, designs_composio_design_terminal_mockup_grid, designs_cursor_design_ide_mockup_card, designs_expo_design_device_mockup_card, designs_coinbase_design_product_ui_card_dark, designs_framer_design_product_mockup_tile, designs_cohere_design_agent_console_card [INFERRED 0.75]
- **Color as Atmosphere, Not Action Color** — designs_elevenlabs_design_pastel_gradient_orbs, designs_framer_design_gradient_spotlight_cards, designs_figma_design_color_block_sections, designs_composio_design_spotlight_glow, designs_expo_design_sky_gradient_wash, designs_cohere_design_media_led_gradients [INFERRED 0.75]
- **Warm cream canvas instead of pure white** — designs_intercom_design_cream_canvas, designs_lovable_design_cream_parchment, designs_mastercard_design_canvas_cream [INFERRED 0.85]
- **Dark-canvas elevation via surface lift, not shadow** — designs_hashicorp_design_surface_lift_elevation, designs_linear_app_design_four_step_surface_ladder, designs_lamborghini_design_darkness_gradient [INFERRED 0.85]
- **Black/ink pill primary CTA pattern** — designs_meta_design_button_primary_black, designs_minimax_design_black_pill_cta, designs_mintlify_design_black_pill_cta, designs_mastercard_design_ink_pill_button [INFERRED 0.85]
- **Black pill primary CTA pattern** — designs_miro_design_button_primary, designs_nike_design_button_primary, designs_ollama_design_button_primary [INFERRED 0.85]
- **Single inverted dark surface as the one attention moment** — designs_notion_design_hero_band, designs_ollama_design_pricing_card_dark, designs_opencode_ai_design_hero_tui_mockup [INFERRED 0.75]
- **Code/terminal mockups as product preview** — designs_mongodb_design_code_mockup_card, designs_mistral_ai_design_code_block, designs_ollama_design_terminal_card, designs_opencode_ai_design_hero_tui_mockup [INFERRED 0.75]
- **Single scarce saturated accent reserved for primary CTA** — designs_pinterest_design_pinterest_red, designs_posthog_design_posthog_yellow, designs_renault_design_sunlight_yellow, designs_replicate_design_replicate_orange, designs_playstation_design_playstation_blue [INFERRED 0.85]
- **Inverted CTA: white button as brightest pixel on dark canvas** — designs_raycast_design_button_primary, designs_resend_design_button_primary, designs_revolut_design_button_primary, designs_runwayml_design_button_primary_on_dark [INFERRED 0.85]
- **Featured pricing tier signalled by surface shift instead of badge or border** — designs_runwayml_design_pricing_5_column_slab, designs_raycast_design_pricing_tier_card_featured, designs_resend_design_pricing_tier_featured, designs_replicate_design_pricing_tier_featured, designs_revolut_design_plan_card_featured [INFERRED 0.85]
- **Polarity-inverted featured pricing tier pattern** — designs_sanity_design_pricing_card_featured, designs_sentry_design_card_pricing_featured, designs_stripe_design_card_pricing_featured, designs_supabase_design_card_pricing_featured, designs_superhuman_design_card_pricing_featured, designs_together_ai_design_ex_pricing_tier_featured [INFERRED 0.85]
- **Product UI mockups as primary decoration** — designs_sanity_design_studio_window_mockup, designs_sentry_design_window_chrome_ui_mock, designs_stripe_design_composited_dashboard_mockup, designs_supabase_design_composited_product_ui_mockups, designs_together_ai_design_code_editor_mockup [INFERRED 0.85]
- **Photography-first full-bleed hero as depth** — designs_spacex_design_full_bleed_photo_video_hero, designs_tesla_design_full_viewport_hero, designs_shopify_design_cinematic_photography_layer, designs_superhuman_design_half_bleed_portrait_hero [INFERRED 0.75]
- **Dark-canvas-only developer / AI brand surfaces** — designs_voltagent_design_dark_canvas, designs_warp_design_warm_dark_canvas, designs_x_ai_design_dark_canvas [INFERRED 0.85]
- **Single saturated accent colour as sole CTA signature** — designs_vodafone_design_vodafone_red, designs_voltagent_design_electric_green, designs_wise_design_wise_green, designs_zapier_design_zapier_orange [INFERRED 0.85]
- **Auto-derived kit-mirror examples blocks (derive-examples-block.mjs)** — designs_uber_design_examples_block, designs_vodafone_design_examples_block, designs_voltagent_design_examples_block, designs_warp_design_examples_block, designs_webflow_design_examples_block, designs_wired_design_examples_block, designs_wise_design_examples_block, designs_x_ai_design_examples_block, designs_zapier_design_examples_block [EXTRACTED 1.00]

## Communities (42 total, 9 thin omitted)

### Community 0 - "Mastercard Meta MiniMax Mintlify"
Cohesion: 0.06
Nodes (51): @google/design.md lint CLI, Link Blue (#3860BE) hover state, Circular portrait card, Mastercard Design System, Floating nav pill, Ghost watermark headline, Ink Pill primary button (#141413, 20px radius), Link Blue (#3860BE) (+43 more)

### Community 1 - "Vercel Geist Airbnb Apple"
Cohesion: 0.06
Nodes (34): button-primary (black marketing pill), button-primary-sm (6px nav CTA), Develop / Preview / Ship gradient trio, feature-card (hairline grid tile), Geist design system, Geist Mono typeface, Geist Sans typeface, Ink #171717 (single ink tone) (+26 more)

### Community 2 - "PlayStation Raycast Renault Revolut"
Cohesion: 0.07
Nodes (44): PlayStation Design System (DESIGN.md), button-primary (PlayStation Blue pill), Commerce Orange (#d53b00), game-tile component (16:9 key art), hero-band-blue component, Marathon Yellow (#deff20) game-page accent, PlayStation Blue (#0070d1), PlayStation SST typeface (weight-300 display) (+36 more)

### Community 3 - "Uber Wired Vodafone Wise"
Cohesion: 0.06
Nodes (30): Uber Design System (DESIGN.md), button-large-rounded (16px exception), Editorial 4:3 illustrations, Uber Examples (illustrative) kit-mirror block, Ink Black #000000 (Uber primary), Ride-request form card, UberMove display sans, UberMoveText text sans (+22 more)

### Community 4 - "Expo Figma Framer"
Cohesion: 0.06
Nodes (34): Pure Black Primary CTA (#000000), code-block (Dark), device-mockup-card (MacBook + iPhone Composite), EAS Build Dashboard, Expo Design System, Expo Go, hero-band, Inter Single-Family Typography (Display 600) (+26 more)

### Community 5 - "Sentry Shopify Spotify"
Cohesion: 0.09
Nodes (27): Sentry Design System (DESIGN.md), Electric Lime accent #c2ef4e, card-pricing-featured (dark inverted tier), chip-lime-keyword (headline syntax-highlight chip), Lime Squiggly Footer Divider, Midnight Violet primary #150f23, Monaco (code font), Rubik (UI sans) (+19 more)

### Community 6 - "HashiCorp IBM Kraken Dark"
Cohesion: 0.10
Nodes (27): Black Canvas Marketing System (#000000), Boundary (coral #f24c53), button-primary (white 8px rounded CTA), Consul (red #e62b1e), HashiCorp Design System, Eyebrow typography (12px uppercase 0.6px tracking), hashicorpSans typeface, --mds-color-* CSS variables (+19 more)

### Community 7 - "Warm Cream Dev Docs"
Cohesion: 0.09
Nodes (34): Warm-Cream Neutral Chrome, PostHog Design System (DESIGN.md), button-primary (PostHog yellow CTA), Four-Color Pastel Callout Banners (tip/success/warning/note), code-block (dark olive-charcoal well), Warm Cream Canvas (#eeefe9), doc-sidebar (sticky 240px with Ask PostHog AI), hedgehog-mascot-card component (+26 more)

### Community 8 - "Intercom Lovable Linear"
Cohesion: 0.10
Nodes (29): Charcoal system primary (#111111), Cream canvas (#f5f1ec), Intercom Design System, Fin AI product, Fin Orange (#ff5600), product-mockup-card, Report palette (in-product analytics colors), Saans typeface (+21 more)

### Community 9 - "Automotive BMW Bugatti Cal"
Cohesion: 0.10
Nodes (23): dembrandt frequency analyzer, BMW corporate blue (#1c69d4), BMW corporate design analysis, BMW M motorsport variant, BMW Type Next Latin (700 / Light 300), Configurator and dealer inventory UI, hero-band-dark (dark navy), M tricolor stripe (m-stripe-divider) (+15 more)

### Community 10 - "Warp Webflow Zapier"
Cohesion: 0.09
Nodes (18): Warp Design System (DESIGN.md), Download tile (Mac / Linux / Windows), Warp Examples (illustrative) kit-mirror block, Instrument Serif editorial italic, Inter + DM Mono pairing, Partner logo tile, Terminal mockup imagery, Webflow Design System (DESIGN.md) (+10 more)

### Community 11 - "Airtable Binance"
Cohesion: 0.11
Nodes (17): Airtable design analysis, button-pricing-pill, demo-grid-card (uneven heights), @google/design.md lint, Haas Grotesk / Haas Groot Disp, Inter Display (pricing typeface, weight 475), Near-black primary CTA (#181d26), Articles vertical rainbow stripe hero (+9 more)

### Community 12 - "Coinbase Cursor"
Cohesion: 0.09
Nodes (25): asset-row, button-primary (Coinbase Blue Pill), Coinbase Blue (#0052ff), Coinbase Design System, CoinbaseDisplay (Weight 400), CoinbaseMono Numeric Type, CoinbaseSans, hero-band-dark (+17 more)

### Community 13 - "Miro Mistral Pill Brands"
Cohesion: 0.13
Nodes (23): Miro Brand Blue #4262ff, Miro Yellow #ffd02f, Black-pill primary CTA (button-primary), Dark multi-column footer, Marketing hero band (80px hero-display), Miro Design System (DESIGN.md), Pastel feature cards (yellow/rose/coral/teal), Featured pricing card (lavender + blue border) (+15 more)

### Community 14 - "Ollama OpenCode Paper"
Cohesion: 0.13
Nodes (22): Warm Paper canvas #f6f5f4, Black pill primary CTA, Install snippet pill (curl), Hand-drawn llama mascot, Ollama Design System (DESIGN.md), Pricing card (Free / Pro), Inverted dark Max pricing card, SF Pro Rounded display typeface (+14 more)

### Community 15 - "Claude Clay Coral Cream"
Cohesion: 0.12
Nodes (21): Dark footer (#101010), pricing-tier-card-featured (dark surface), Anthropic radial spike mark, callout-card-coral, Claude design analysis, code-window-card, Copernicus / Tiempos Headline serif, Coral primary (#cc785c) (+13 more)

### Community 16 - "Cohere ElevenLabs"
Cohesion: 0.10
Nodes (21): agent-console-card, blog-filter-chip, button-primary (Near-Black Pill), Cohere Design System, CohereMono Technical Label Font, CohereText Display Font, Coral Taxonomy Accent (#ff7759), dark-feature-band (+13 more)

### Community 17 - "Vercel VoltAgent xAI"
Cohesion: 0.11
Nodes (19): Vercel Geist Design System (DESIGN.md), Geist Mono, Geist Sans, Develop / Preview / Ship gradient trio, Vercel Blue #0070f3, VoltAgent Design System (DESIGN.md), Code mockup card, Dashed section divider (+11 more)

### Community 18 - "ClickHouse Composio Yellow"
Cohesion: 0.12
Nodes (21): button-primary (Yellow CTA), ClickHouse Design System, code-window-card, cta-band-yellow, Electric Yellow Primary (#faff69), feature-card-yellow, Inter Single-Family Typography, JetBrains Mono Code Type (+13 more)

### Community 19 - "NVIDIA Notion"
Cohesion: 0.15
Nodes (20): Blue pill primary CTA, 8px utility button, Kit-mirror example surfaces (ex-*), Feature card (12px radius), Deep indigo night hero band, Notion Blue #0075de, Notion Design System (DESIGN.md), NotionInter typeface (tuned Inter) (+12 more)

### Community 20 - "SpaceX Tesla Monochrome"
Cohesion: 0.13
Nodes (16): SpaceX Design System (DESIGN.md), button-ghost-on-dark (ghost outlined pill CTA), D-DIN (regular UI face), D-DIN-Bold (condensed industrial display), Full-Bleed Photo / Video Hero, nav-bar-overlay (transparent fixed nav), SpaceX shop site (light canvas track), Uppercase Display Headline (80px, 1.6px tracking) (+8 more)

### Community 21 - "Ferrari Rosso Corsa"
Cohesion: 0.14
Nodes (15): button-primary (Rosso Corsa, Sharp), Cavallino Mark, driver-card, Ferrari Design System, FerrariSans Single Family, hero-band-cinema (Full-Bleed Photography), Hypersail Yellow Scoped Accent, livery-band (+7 more)

### Community 22 - "Nike Campaign Billboard"
Cohesion: 0.25
Nodes (12): White on-image pill CTA, Black pill primary CTA with tap-collapse press, Campaign tile (editorial unit), Display-campaign typography (96px uppercase, lh 0.9), Helvetica Now (Display/Text) UI typeface, Nike Black #111111, Nike Design System (DESIGN.md), Nike Futura ND display typeface (+4 more)

### Community 23 - "Lamborghini Black Hexagon"
Cohesion: 0.24
Nodes (11): Absolute black canvas (#000000), Bootstrap grid system, Character Type (type foundry), Lamborghini Design System, Element Plus / UI components, Full-viewport video hero, Transparent ghost button (white border 50% opacity), Hexagonal motifs (hexagonal pause button) (+3 more)

### Community 24 - "Together AI Polarity"
Cohesion: 0.21
Nodes (11): Together AI Design System (DESIGN.md), button-icon-circular (chat-launcher orb), button-primary (black 4px CTA), code-editor-mockup, Pricing data table (data-table-row / header), ex-pricing-tier-featured (polarity-flipped tier), Auto-derived examples block (ex-* surfaces), footer-wordmark-banner (together.ai stencil) (+3 more)

### Community 25 - "The Verge Editorial"
Cohesion: 0.22
Nodes (11): IBM Plex Mono (technical eyebrows only), The Verge Design System (DESIGN.md), Color-block story tiles, Deep Link Blue hover #3860be, FK Roman Standard (editorial serif), Jelly Mint #3cffd0, Manuka (Klim Type Foundry display, 900), PolySans (UI workhorse) (+3 more)

### Community 26 - "Superhuman Inverted Pricing"
Cohesion: 0.20
Nodes (12): card-cream-band (warm interlude), card-pricing-featured (Brand Dark 900 navy), card-pricing-featured (canvas-night inverted), Superhuman Design System (DESIGN.md), button-on-dark-pill (hero-only pill), card-pricing-featured (indigo inverted), Closing Teal Band (card-teal-band), Half-Bleed Portrait Hero (+4 more)

### Community 27 - "MongoDB Green Teal"
Cohesion: 0.29
Nodes (12): MongoDB Green #00ed64, Brand Teal Deep #001e2b, Green pill primary CTA (button-primary), MongoDB University course card, Course category accent tags, Code mockup card (terminal aesthetic), Euclid Circular A typeface, Deep teal hero band (+4 more)

### Community 28 - "Runway Cinematic"
Cohesion: 0.24
Nodes (12): text-input (bottom-border-only field), Runway Design System (DESIGN.md), abcNormal typeface, button-primary (black pill CTA), button-primary-on-dark (inverse white pill), Cinematic Atmospheric Interlude, Editorial Eyebrow + Display Lockup, form-field (bottom-rule input) (+4 more)

### Community 29 - "Sanity Coral Dot"
Cohesion: 0.25
Nodes (9): Sanity Design System (DESIGN.md), Brand Dot (coral circle beside wordmark), Pricing feature-comparison table, Coral-Red brand accent #f36458, OpenType variants cv01/cv11/cv12/cv13/ss07, pricing-card-featured (full ink inversion), Studio Window Mockup, waldenburgNormal (proprietary editorial sans) (+1 more)

### Community 30 - "Pinterest Masonry Red"
Cohesion: 0.33
Nodes (10): Pinterest Design System (DESIGN.md), button-primary (Pinterest red CTA), Double-Ring Focus Signal, Masonry Pin Grid, modal-card (login/signup overlay), pin-card component, pin-overlay-pill component, Pin Sans typeface (+2 more)

### Community 31 - "Stripe Indigo Mesh"
Cohesion: 0.29
Nodes (8): Window-Chrome UI Mock, Stripe Design System (DESIGN.md), button-primary-pill (indigo), Composited Dashboard Mockup, Gradient Mesh Backdrop, Indigo primary #533afd, Sohne (sohne-var, Klim Type Foundry), Three-stop brand gradient (orange-magenta-periwinkle)

### Community 32 - "Supabase Emerald"
Cohesion: 0.39
Nodes (5): Supabase Design System (DESIGN.md), button-primary-green, code-block (canvas-night), Composited Product UI Mockups, Emerald primary #3ecf8e

## Knowledge Gaps
- **153 isolated node(s):** `Geist Sans typeface`, `Develop / Preview / Ship gradient trio`, `button-primary-sm (6px nav CTA)`, `mono-eyebrow typography token`, `Vercel Blue link (#0070f3)` (+148 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 166 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **9 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `design- repository (68 DESIGN.md files)` connect `Vercel Geist Airbnb Apple` to `Automotive BMW Bugatti Cal`, `Airtable Binance`, `Claude Clay Coral Cream`?**
  _High betweenness centrality (0.019) - this node is a cross-community bridge._
- **Are the 9 inferred relationships involving `design- repository (68 DESIGN.md files)` (e.g. with `Airbnb design analysis` and `Airtable design analysis`) actually correct?**
  _`design- repository (68 DESIGN.md files)` has 9 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Geist Sans typeface`, `Develop / Preview / Ship gradient trio`, `button-primary-sm (6px nav CTA)` to the rest of the system?**
  _153 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Mastercard Meta MiniMax Mintlify` be split into smaller, more focused modules?**
  _Cohesion score 0.06060606060606061 - nodes in this community are weakly interconnected._
- **Why does `@google/design.md lint CLI` connect `Mastercard Meta MiniMax Mintlify` to `Intercom Lovable Linear`, `HashiCorp IBM Kraken Dark`?**
  _High betweenness centrality (0.012) - this node is a cross-community bridge._
- **Should `Vercel Geist Airbnb Apple` be split into smaller, more focused modules?**
  _Cohesion score 0.05735430157261795 - nodes in this community are weakly interconnected._
- **Why does `HashiCorp Design System` connect `HashiCorp IBM Kraken Dark` to `Mastercard Meta MiniMax Mintlify`?**
  _High betweenness centrality (0.006) - this node is a cross-community bridge._