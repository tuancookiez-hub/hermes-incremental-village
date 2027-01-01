# Hermes Incremental Village

[![License: MIT](https://img.shields.io/github/license/tuancookiez-hub/hermes-incremental-village)](LICENSE)
[![Python](https://img.shields.io/github/languages/top/tuancookiez-hub/hermes-incremental-village)](https://github.com/tuancookiez-hub/hermes-incremental-village)
[![Hermes plugin](https://img.shields.io/badge/Hermes-Agent%20plugin-informational)](https://github.com/tuancookiez-hub/hermes-incremental-village#install)
[![Release](https://img.shields.io/github/v/release/tuancookiez-hub/hermes-incremental-village)](https://github.com/tuancookiez-hub/hermes-incremental-village/releases/latest)
[![Last commit](https://img.shields.io/github/last-commit/tuancookiez-hub/hermes-incremental-village)](https://github.com/tuancookiez-hub/hermes-incremental-village/commits/main)
[![Tests](https://img.shields.io/github/actions/workflow/status/tuancookiez-hub/hermes-incremental-village/tests.yml?label=tests)](https://github.com/tuancookiez-hub/hermes-incremental-village/actions/workflows/tests.yml)

![A city of 4,417 people on day 173, drawn as a colour print with ink outlines: rows of houses and fields beside a lake](docs/images/city.jpg)

![Two villagers at camp on day 3: slim figures in long undyed robes, one dipped in indigo with a straw hat, one in madder red with a topknot](docs/images/villagers.jpg)

A 3D Stone Age village whose villagers are played by Hermes. It starts with three: Ash, Bryn and Coll.
You are their guide, not their god: you give advice, and they decide what to do.

- **It grows, and it keeps growing.** Three castaways become a hamlet, a village, a town and a city.
  Alongside the named villagers live the folk: everyone else, counted as a number. They live in the
  homes that get built, work the land around the store, eat from it and have children when it is
  full. In test worlds left completely alone, a village passes 150 people around day 150 and 5,000 to
  10,000 by day 300.
- **Growth uses the land up.** Every tree the folk fell and every bush they strip is a real tile. They
  clear forest to make room for houses and fields, so the village spreads outward and what is nearby
  runs out. Fishing and farming are what let it grow past what wild food can feed.
- **A technology tree.** Nineteen ideas across eight eras, from fishing and the plough to steam,
  steel and flight. You plant them with Insight; the villagers still have to work each one out.
  Most multiply something: twice the food, twice the work, homes that hold twice as many.
- **It plays while you are away.** Up to 200 missed days are lived through when you come back, with
  every villager following their way of life. Turn on Auto in the tree and ideas keep being planted
  too. None of it calls a model.
- **The villagers only know what they can see.** Each villager's view covers 4 tiles in every
  direction, plus their own short memory and what others have told them. They cannot walk to a
  place they have never seen, and they must talk to coordinate.
- **The game is the referee.** Every action (look, walk, gather, build, talk, trade, teach, rest, experiment, deposit, take, hunt) is
  checked against position, energy, skills, materials and daylight. An invalid action fails,
  costs time, and the villager hears about it the next day.
- **The village is alive.** A day lasts 2 real minutes. You watch the villagers walk, chop,
  pick, build, talk and rest on the map, and the camp grows from Camp to Hamlet to Village.
- **Resources work like the real thing.** Forest is finite and slow to return: cut it bare and it only
  regrows as young trees seed from a neighbouring tile, unless the village learns coppicing and tends
  a woodlot. Stone never runs out, but it is heavy. Fires burn wood from the camp store every night,
  and go out without it. Villagers need water, fields tire unless rested, grain keeps and meat spoils.
  Deer and boar roam beyond the camp, breed in spring, and can be hunted out for good. The readout shows
  what the village holds and what it has found; land nobody has explored does not count.
- **Survival is real, and villagers die for good.** A year is 20 days. Bushes run out and regrow
  slowly, carried food rots, and nothing grows in winter. Hunger, cold and wolves all cost health,
  and a villager who reaches 0 dies and leaves a grave. If everyone dies while you are playing,
  the village has fallen and you start again.
- **Needs drive progress.** Picking bushes bare can teach someone farming. Fields must be near
  water, shelter must be near where you sleep, and a fire keeps wolves away. Huts add beds, and
  someone from the folk steps up when a named villager is lost.
- **Land with no edge.** Like Minecraft, a seed grows the world chunk by chunk as someone gets close, in
  every direction, with slow changes from plains to deep forest, lake country and rocky highs. A villager
  walks at most 24 tiles a day, so resources near camp run down and there is always more further out.
  Long walks carry across days, so villagers sleep where night finds them. The save holds only what has
  changed and what has been seen, so the world's size costs nothing.
- **Nomads first.** The band shelters where it stops and can raise new lean-tos and fires anywhere.
  Depots are cheap caches for goods too far to haul home. Moving on, hauling and settling down are all
  real choices with real costs.
- **The map starts dark.** Land nobody has seen is black, explored land is dim, and only what villagers
  can see right now is clear. Animals show up only while someone can see them. Land far past what anyone
  has seen is never generated or sent to the page; the nearest chunks are sent ahead so the ground can
  be drawn up to the edge of the dark.
- **Days flow into nights.** Dusk, night and dawn run as one cycle. Villagers sleep through the dark and
  pick up where they stopped. A council's plans start at the next dawn, so nobody jumps.
- **You control the clock.** Pause, or run at 1x, 2x, 4x, 8x or 16x. Speed and pause only last while
  the page is open: 30 seconds after you leave, time returns to 1x.
- **It keeps going while you're away.** When you come back, the days you missed are worked out
  from the villagers' ways and you get a summary, including anyone who died. Up to 200 days count
  per absence. Unwatched days can kill villagers, but never the last one.
- **Each villager has a way of life, and following it is free.** A way is an ordered list of goals,
  such as fire, then wood, then shelter, then explore. Every day the game turns it into ordinary
  actions and validates them like any other, with no model call. When the food or wood they know of
  runs out, they go and look for more, and they stay home in winter. Over 100 days with no model
  calls, test villages averaged 14 buildings and usually reached the Farming Age.
- **Councils are for changing course.** A council lets Hermes rethink each villager's way and plan
  the things a way cannot do: talking, teaching, trading and deciding something new.
- **You are the guide, not a god.** You cannot move anyone or place anything. You earn Insight as
  the village lives, builds and even loses people, then spend it on ideas and upgrades. Ideas follow
  real history, and villagers must test each one with an experiment that can fail. Your focus is
  judged by results: good advice raises Trust, and below 40 Trust they ignore you on free days. When
  a village ends, it leaves Legacy, which buys permanent starting advantages for the next one.
- **A council is your decision.** It is one batched model call that plans every villager's day
  at once, about 1–3k tokens, never one call per villager or per action. The panel tells you
  when one is worth it.

Islands and boats, trade between settlements, relationships, and optional extras for the Three
Stage, Hermes Maps and Screen Overlay plugins are planned but not built. `docs/population-design.md`
has the approved design.

## Using it

| Where | How |
|---|---|
| Desktop | Open **Village** in the sidebar. The village fills the page: status and the population run along the top, focus, speed and the council button dock at the bottom, and People, Tree, Upgrades, Legacy, Build, Speak, Story and Settings open from the right. The look is a colour print with ink outlines on white paper by default; Settings also has blue ink alone and two darker looks. |
| Any chat | `/village` (status), `/village plan`, `/village speed <pause|1|2|4|8|16>`, `/village habit` (skip to a new free day), `/village guide <advice>`, `/village budget <tokens>`, `/village ideas`, `/village plant <idea>`, `/village upgrade <name>`, `/village focus <food\|shelter\|explore\|learn>` |
| Agent tools | `village_status`, `village_guide`, `village_habit_day`, `village_plan_day` (toolset `village`) |

### Install

```bash
hermes plugins install tuancookiez-hub/hermes-incremental-village
```

Then turn the plugin on under **Capabilities → Plugins** in Desktop and open **Village** in the sidebar.
There is nothing else to set up.

For local development, link or copy this folder to `<HERMES_HOME>/plugins/hermes-village`, run
`hermes plugins enable hermes-village`, and restart the gateway so the backend routes mount.

### Rebuilding the Desktop page

```bash
cd web && npm ci && npm run build && npm run check
```

The build writes `desktop/plugin.js`: one unminified ES module that contains three.js r187.
Its only imports are `@hermes/plugin-sdk`, `react` and `react/jsx-runtime`.

### Getting around

Drag to turn the view, scroll to zoom, and click a villager to follow them. The map in the corner shows
everything they have seen; click it to look there. Space pauses, 1 to 5 set the speed, C goes to camp,
P shows the people, F follows the group and Esc closes what is open. Sound is off until you turn it on in Settings, and it is
made in the page, so nothing is downloaded.

## Costs, data, network and background work

- **Model cost.** Only a council spends tokens: one `ctx.llm.complete_structured` call with
  `max_tokens` 1500 (plus 400 per villager beyond the first 3), run against your active model. You can route it to a cheaper model by
  pinning the **Village planner** auxiliary slot in Settings → Models.
- **Daily cap.** The default is 30,000 tokens per calendar day; change it in the panel or with
  `/village budget`. A council is refused *before* the call if the worst case (estimated input
  plus the output cap) would go over the cap. Every call is written to the plugin's ledger.
  If the provider reports no usage, a conservative estimate is charged instead.
- **Hermes does not report dollar cost to plugins** in this version (`usage.cost_usd` is not
  filled in), so the budget is counted in tokens.
- **No background work or spending.** The plugin starts no timers, threads or schedulers. Nothing
  runs while nobody is looking: time is caught up when the village is next read, by the page or a
  village tool or command. Catch-up uses habits and instincts only and can never call a model.
  Councils happen only when you ask for one, and are refused inside a cron run. The Desktop page
  re-reads the state every 5 seconds, and when a day ends, only while it is open and visible; those
  reads are free.
- **Network.** None, apart from the model calls Hermes makes for a council through your configured
  provider. The plugin downloads nothing: no engine, no remote assets or scripts, and no telemetry.
- **Data.** The village save and the token ledger live in Hermes plugin storage at
  `<HERMES_HOME>/plugin-data/hermes-village/data.db` (SQLite), along with the village's written
  history. Your welcome, look and sound choices stay in this browser. The plugin reads no files outside that folder and never
  touches credentials.
- **What the model sees.** Only the game rules, the villagers' local views, memories and what
  they heard, plus your guidance. It sees nothing from your conversations or files.
- **Updates.** No self-update or remote code loading.

## Layout

```
plugin.yaml, __init__.py      agent half: tools, /village, "Village planner" model slot
village/pyengine.py           the rules: clock, catch-up, perception, validation, the folk, the tree
village/engine.py             the names the rest of the plugin uses; packs seen land for saving
village/policy.py             ways of life: turns each villager's goals into a day's standing orders
village/planner.py            council prompt and JSON schema
village/service.py            shared operations, token budget gate, spend ledger
village/store.py              SQLite in Hermes plugin storage
dashboard/plugin_api.py       read/write routes for the Desktop page (never call a model)
desktop/plugin.js             built Desktop page (do not edit; edit web/src)
web/                          Desktop page source (React + three.js) and build
tests/                        python -m pytest tests
docs/population-design.md     the approved design for what comes next
spike/                        offline models used to design the council budget and population
```

## License

MIT. three.js is MIT and bundled; see `THIRD_PARTY_NOTICES.md`.

## Support

<a href="https://ko-fi.com/tuandev"><img src="https://raw.githubusercontent.com/tuancookiez-hub/.github/main/assets/kofi.png" width="640" alt="Buy me a coffee: scan the code or click to open ko-fi.com/tuandev"></a>
