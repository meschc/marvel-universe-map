---
name: universe-map-builder
description: Builds a full interactive "universe map" web app — a single-page D3.js graph of characters, a story/media timeline, and a books/comics catalogue, cross-linked, searchable, mobile-friendly, ready to deploy — for any fictional or real universe with a large cast and timeline (Star Wars, Harry Potter, LOTR, DC, a game universe, a mythology, a company's history). Use when the user asks to "build/make a map/graph/wiki like [X] but for [Y]", "do the same thing for Star Wars/Harry Potter/etc.", wants a character-relationship graph or watch/reading-order timeline site, or references "Marvel Multiverse Map" as a template. Trigger even if requirements aren't fully spelled out — research, structure, and build end to end.
---

# Universe map builder

This skill builds the same kind of app as the Marvel Multiverse Map project (marvel.kirmesch.ru): a single-page, zero-backend, D3.js-powered interactive graph of every entity in a fictional universe, cross-linked across three modes — **relationships** (force graph), **timeline** (movies/episodes/seasons), and **catalogue** (books/comics/spin-off media) — plus search, filters, path-finding, bilingual UI, and mobile-first controls.

The Marvel project took a weekend to go from empty repo to a polished, deployed, analytics-instrumented site. That timeline is realistic here too, *because the hard parts are already solved* — the CSS/JS patterns below are lifted directly from a shipped, real-device-tested app, not theorized from scratch. The main new work per universe is data collection (research) and picking a fitting color theme. Don't rediscover the mobile bottom-sheet bugs or the D3 graph physics tuning; they're solved below.

## Before starting: scope the universe with the user

Don't silently guess scope on a vague request like "make one for Star Wars." Ask (via AskUserQuestion) the handful of things that actually change the plan:

1. **Scale** — default to Marvel-project scale unless told otherwise: ~300-400 characters, ~100-150 "stories" (movies/episodes/seasons treated as units), ~150-200 catalogue items (books/comics/games). For universes that don't cleanly have 300+ named characters (e.g. a single TV show), scale down honestly rather than padding with trivial entries.
2. **The three mode names** — "Characters/Stories/Comics" won't always fit. Star Wars might want "Characters / Films & Shows / Books & Comics". A game universe might want "Characters / Missions / Lore entries". Ask, or propose sensible names and confirm.
3. **Domain** — if the user has one (like kirmesch.ru), where does this get deployed? GitHub Pages + custom domain (CNAME) is the default path this skill knows end-to-end; ask if they want something else.
4. **Language(s)** — the Marvel project is bilingual RU/EN with a toggle. Ask if the new one needs the same, just one language, or a different pair.

Everything else (color theme, exact universe list, relationship types) the skill can propose and the user can correct — don't block on those.

## The five phases

1. **Research & data collection** — gather real facts about the universe via web search
2. **Data modeling** — shape what you found into the same `DATA.characters/stories/comics` schema
3. **Theming** — pick a color palette and identity that fits the universe, reusing the Marvel project's layout/UX skeleton
4. **Build** — assemble index.html / styles.css / app.js from the templates in this skill, with the data baked in
5. **Deploy & verify** — push to GitHub, set up Pages, verify on a real mobile viewport, wire analytics if wanted

Read `references/architecture.md` before starting phase 4 — it explains the file layout and the load-bearing CSS/JS patterns you must not "simplify away." Read `references/data-schema.md` before phase 2. Read `references/deploy.md` before phase 5.

### Phase 1 — Research & data collection

This is real research, not invention. Use WebSearch and web_fetch against wikis for the universe (Wookieepedia for Star Wars, Harry Potter Wiki, LOTR fandom wikis, etc. — search `"<universe> wiki"` first to find the canonical one, the way the Marvel project used marvelcinematicuniverse.fandom.com and marvel.fandom.com).

Collect, per character: name (+ localized name if bilingual), real name if masked, actor/voice actor if applicable, affiliation/group (Jedi, Death Eaters, a faction, a house, a team), "universe" or sub-continuity if the franchise has variants (Star Wars has Legends vs. canon, animated vs. live-action; Harry Potter mostly doesn't), and an image URL (link to the wiki's image, same pattern the Marvel project uses — it doesn't self-host character images).

Collect, per story/title: title (+ localized), type (film/episode/season/game/short), release date, in-universe chronological placement if it differs from release order (this is *the whole point* of the timeline mode — Star Wars machete order vs. release order, MCU release vs. in-universe chronology), and which characters appear in it.

Collect, per catalogue item (book/comic/novel/game): title, which "line" or series it belongs to, release date, and which story/characters it ties into.

**Relationships are the hardest and most valuable part** — don't skip them for volume. For each character, figure out: team/faction memberships, family ties, romantic relationships, allies, enemies, and — if the universe has alternate versions/timelines/multiverse — variant links. This is what makes the force graph interesting instead of a a scatter of disconnected dots. Spend real research time here; a universe map with rich data but only 200 characters beats one with 400 characters and no relationships.

Do this research incrementally and check in with the user periodically rather than going silent for the whole scope — for a 300+ entity universe this is genuinely a lot of searching, and surfacing partial findings ("here's what I have on the original trilogy cast, moving on to prequels next") keeps them able to redirect early.

### Phase 2 — Data modeling

Shape everything into the exact schema described in `references/data-schema.md` (mirrors `DATA.characters/stories/comics` from the Marvel project, `{nodes, edges}` for each). Keep the data in one `data.js`-equivalent file (or several `data.partN.js` chunks — see architecture.md for why the Marvel project splits it) so it's easy to review and diff.

Write the data as plain JS/JSON objects, not prose — the app expects exact field names (`id`, `name`, `name_ru`, `group`, `universe`, `image`, etc; see the schema reference for the full list and which are optional). IDs should be short, stable, lowercase-with-underscores slugs (`luke_skywalker`, not `Luke Skywalker (character)`), since they're used as edge source/target references and as deep-link URL fragments.

### Phase 3 — Theming

Reuse the Marvel project's *structure* — dark theme, card-based detail panels, the exact same bottom-sheet mobile pattern, the same three-mode navigation — but re-derive the *color palette* to fit the new universe rather than reusing Marvel red by default. This was explicitly requested: same skeleton, different colors.

Propose a palette (background, panel, accent, text, and per-category/per-universe color coding) based on the franchise's actual visual identity — Star Wars evokes black space + lightsaber colors (blue/red/green) rather than Marvel's red-on-charcoal; Harry Potter might lean toward the four house colors; a hard-sci-fi setting might want cooler blues/cyans throughout. State the proposed palette with hex values before generating any files, and give the user a chance to redirect — this is a cheap moment to get right compared to re-theming 300+ generated color references later.

Once agreed, the palette plugs into the same CSS custom-property scheme the Marvel project uses (`--bg`, `--panel`, `--accent`, `--text`, etc. — see architecture.md) so implementing it is a find-and-replace of values, not a redesign.

### Phase 4 — Build

Assemble the single-page app from `assets/index.html.template`, `assets/styles.css.template`, and `assets/app.js.template` in this skill. These are the Marvel project's actual shipped files with the Marvel-specific data and copy stripped out and replaced with placeholders — every mobile-UI fix, D3 physics tuning value, and cross-browser workaround from the real project is already in them. Read `references/architecture.md` for the placeholder list and what each file is responsible for.

Do NOT rewrite the D3 force-simulation parameters, the mobile bottom-sheet JS (`MSheet` module), or the CSS listed as "load-bearing" in architecture.md from scratch — they encode fixes for real bugs found on physical devices (see the "Hard-won fixes" section of architecture.md). Rewriting them from a blank page will very likely reintroduce the same bugs (content invisible until scroll, filters panel disappearing, iOS repaint issues) that took real debugging cycles to fix the first time.

Generate the counts/SEO copy the same way the Marvel project does: compute real counts from the data (`scripts/compute-counts.js` pattern in architecture.md) rather than hand-typing numbers into meta descriptions, so they can never drift out of sync as the data grows.

### Phase 5 — Deploy & verify

Follow `references/deploy.md`: push to a new GitHub repo, enable Pages, set up a custom domain via CNAME if the user has one, and — critically — **verify on an actual mobile viewport before declaring done**. The single most expensive lesson from the Marvel project was that "should work on mobile" and "verified working on mobile" are very different claims; several rounds of "fixed!" turned out not to be, once checked on a real device. Use Chrome DevTools device emulation at minimum, and if the user can check on their own phone, ask them to before considering the mobile UI finished.

If the user wants analytics (ask, don't assume), the Marvel project's pattern for Microsoft Clarity + Yandex.Metrika is in `references/deploy.md` — both are simple async snippets placed before `</head>`, no build step required.

## Common pitfall: don't under-scope the relationships

The single biggest quality difference between a forgettable universe map and a genuinely fun-to-explore one is edge density and edge *type* variety (family/team/ally/enemy/variant, not just "appeared together"). It's tempting to rush through relationships to get to more characters or more stories, but the graph mode is the centerpiece of the whole app — a sparse graph looks broken even with correct data. If time is limited, prefer fewer characters with real relationships over more characters with none.

## Common pitfall: don't skip the path-finder and search

These are cheap to implement (already fully working in `app.js.template`, no changes needed beyond making sure `id` fields are consistent) but they're what turns "a picture of a graph" into "a tool you can actually use to answer a question" — same as the Marvel project's shortest-path finder between any two characters. Keep them wired up; don't treat them as optional polish to cut under time pressure.
