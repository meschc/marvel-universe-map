# Data schema reference

The whole app reads from one `window.DATA` object with three top-level sections, each shaped as `{ nodes: [...], edges: [...] }`. This mirrors the Marvel project's `DATA.characters` / `DATA.stories` / `DATA.comics` — rename the top-level keys to fit the new universe's three modes (e.g. `DATA.characters` / `DATA.missions` / `DATA.lore` for a game universe), but keep the `{nodes, edges}` shape for each, since `app.js.template`'s graph-building functions expect it.

## `characters.nodes[]` (rename as needed)

```js
{
  id: 'luke_skywalker',        // required. slug: lowercase, underscores, stable — used as edge refs and deep-link URLs
  name: 'Luke Skywalker',      // required. display name in the primary language
  name_ru: 'Люк Скайуокер',    // optional. secondary-language display name, if bilingual
  real_name: '...',            // optional. for masked-identity characters (secret identities, aliases)
  group: 'jedi',                // required. faction/team/house — drives GROUP_COLORS and group filters
  universe: 'canon',            // required. sub-continuity — drives UNIVERSE_COLORS, universe filters, and the "grouped by universe" layout. If the franchise has no sub-continuities, use one constant value for all nodes.
  image: 'https://...',         // optional but strongly recommended. URL to a wiki-hosted image (don't self-host/download images — link them, same as the Marvel project does against Fandom wikis)
  actor: 'Mark Hamill',         // optional. actor/voice actor, shown on detail card
  wiki_url: 'https://...',      // optional. link out to the source wiki page for that character
}
```

## `characters.edges[]`

```js
{
  source: 'luke_skywalker',     // required. must match a nodes[].id
  target: 'leia_organa',        // required. must match a nodes[].id
  type: 'family',               // required. one of: team | family | romantic | ally | enemy | variant (extend if the universe needs a type Marvel didn't — e.g. "master/apprentice" for Star Wars, "mentor" for Harry Potter)
  label: 'twin sibling',        // optional. shown on hover/detail — more specific than the type alone
  weight: 1,                    // optional. edge thickness / graph-physics link strength if you want some relationships to visually dominate (e.g. "married to" thicker than "acquaintance")
}
```

The `variant` type is specifically for multiverse/alternate-timeline/parallel-universe links (Spider-Man variants across Marvel's Spider-Verse). Only use it if the franchise actually has that concept — don't force it.

## `stories.nodes[]` (rename as needed — "titles", "episodes", "missions")

```js
{
  id: 'story_a_new_hope',       // required. slug, prefixed to avoid colliding with character ids sharing a name
  title: 'A New Hope',          // required
  title_ru: '...',              // optional
  type: 'movie',                 // required. movie | tv_series | short | game | one_shot — extend per universe
  phase: 'original_trilogy',    // required if the universe has an official "phase"/"era"/"saga" grouping (MCU phases, Star Wars trilogies) — drives the phase-grouped timeline layout
  universe: 'canon',            // required if the franchise has sub-continuities (see above)
  poster: 'https://...',        // optional but recommended, same wiki-hosted-URL convention as character images
  date: '1977-05-25',           // required. release date, ISO format — drives the release-order timeline
  event_date: null,             // optional. in-universe chronological date/order, if it differs from release order and the franchise has a stated internal timeline (this is what powers "watch order" vs "release order" — the whole reason the timeline mode exists)
  characters: ['luke_skywalker', 'leia_organa', ...],  // required. array of character ids appearing in this title — this is what links Characters mode to Stories mode for cross-navigation
}
```

## `stories.edges[]`

```js
{
  source: 'story_a_new_hope',
  target: 'story_the_empire_strikes_back',
  type: 'chronology',           // in-universe sequel/prequel/direct-continuation relationship
}
```

## `comics.nodes[]` (rename as needed — "books", "novels", "spinoffs")

```js
{
  id: 'comic_thrawn_trilogy_1',
  title: 'Heir to the Empire',
  title_ru: '...',              // optional
  line: 'thrawn_saga',           // required. which series/imprint/line this belongs to — drives the "by line" catalogue layout
  date: '1991-05-01',            // required. release date — drives the "by date" catalogue layout
  cover: 'https://...',          // optional but recommended
  tie_in: 'story_return_of_the_jedi',   // optional. which stories.nodes[].id this ties into, if any
  tie_in_chars: ['luke_skywalker', 'mara_jade'],  // optional. character ids featured, for cross-navigation
}
```

## `comics.edges[]`

```js
{
  source: 'comic_thrawn_trilogy_1',
  target: 'comic_thrawn_trilogy_2',
  type: 'sequence',              // reading-order relationship within a line
}
```

## Practical data-collection tips

- **Get ids right the first time.** Every rename cascades through every edge that references it. Settle on a naming convention (e.g. `firstname_lastname` for characters, `story_slugified_title` for stories) before generating bulk data, and stick to it.
- **Don't leave dangling edges.** Every edge's `source`/`target` must match a real node id, or the graph-building code will either drop the edge silently or (depending on how strictly `app.js` was adapted) throw at runtime. If you inject characters/stories in batches (the way the Marvel project's `injectMissingStories()` does for late additions), filter edges/tie-ins against the current node id set before pushing, exactly like that function does.
- **Universe/group values must exist in the color maps.** If a character's `universe` or `group` value doesn't have a matching entry in `UNIVERSE_COLORS`/`GROUP_COLORS` in the JS, it'll render with a fallback/undefined color — cross-check the full set of distinct values used in the data against the color maps before considering the build done.
- **Counts should come from the data, not be asserted in prose.** When describing the finished map to the user or writing README/meta copy, compute the real numbers from the assembled data files rather than estimating from research notes — see `architecture.md`'s "Counts must be computed" section.
