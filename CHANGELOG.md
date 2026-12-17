# CHANGELOG



## v1.BETA.437 - 2026-12-18

### AI

- a retreating unit tries the closest city first(flabbert)
- a unit looks for something to attack before working out its reach(flabbert)
- four remembered answers that could be wrong(flabbert)
- matching units to jobs asks once what a unit does to the capital(flabbert)
- a ship is told at once when it cannot reach a place(flabbert)
- a unit looking for a fort starts from the player's forts(flabbert)
- guarding a city asks the quick questions first(flabbert)
- workers and healers stop searching paths that cannot be the best one(flabbert)
- a city bids once for each unit order, and a losing bid gets no path search(flabbert)
- five loops stop doing work that cannot change the answer(flabbert)
### Logs

- every run of an AI loop is written to AiLoops.log(flabbert)


### All Changes

- Merge pull request [#630](https://github.com/stones2stars/S2S/issues/630) from Stones2Stars/perf/ai-loop-trace-and-first-cuts (flabbert)
- AI: a retreating unit tries the closest city first (flabbert)
- AI: a unit looks for something to attack before working out its reach (flabbert)
- AI: four remembered answers that could be wrong (flabbert)
- AI: matching units to jobs asks once what a unit does to the capital (flabbert)
- AI: a ship is told at once when it cannot reach a place (flabbert)
- AI: a unit looking for a fort starts from the player's forts (flabbert)
- AI: guarding a city asks the quick questions first (flabbert)
- AI: workers and healers stop searching paths that cannot be the best one (flabbert)
- AI: a city bids once for each unit order, and a losing bid gets no path search (flabbert)
- AI: five loops stop doing work that cannot change the answer (flabbert)
- Logs: every run of an AI loop is written to AiLoops.log (flabbert)


## v1.BETA.436 - 2026-12-17

### Actions

- the per-turn pass, feature destroy and the entered-city promotion apply through CvVerbs::apply(flabbert)
- one action object and one dispatch for every plane; an event happens only where it can land(flabbert)
### Buildings

- a building keeps working when its city shrinks(flabbert)
### Conditions

- {IS_OWNED: self} and {HAS_RELIGION: religion}; events stop restating placement rules(flabbert)
- register the event predicates json §3.5 specs(flabbert)
### Docs

- the event port plan lists only what is left after the port(flabbert)
- the XML to JSON curator is no longer live, and the JSON is edited directly(flabbert)
- defying a resolution is [#627](https://github.com/stones2stars/S2S/issues/627), and civilization triggers leave the port plan(flabbert)
- a corporation's founding and events are triggers on the corporation(flabbert)
- the quest application count is tracked in [#625](https://github.com/stones2stars/S2S/issues/625)(flabbert)
- obsolete XML is archived, and the XML to JSON curator is retired(flabbert)
- ending another event or quest is not event-port work(flabbert)
- game-speed scaling of event grants is tracked outside the port(flabbert)
- a status is a buff or debuff that carries its own size(flabbert)
- golden age, anarchy and the cooldowns belong on the player's status store, and a timed buff carries its size(flabbert)
- event isHuman branches port as they stand, with IS_HUMAN(flabbert)
- events use existing predicates; TREASURY is the accumulated gold(flabbert)
- sort the legacy triggers and spec event weight, comebacks and quest triggers(flabbert)
- spec the event entity, how an event is chosen, and named targets(flabbert)
- spec choices, fires, quests, target and newCivilization for the event port(flabbert)
- json-data-migration is a dead branch; pre-rework branches are not a source of work(flabbert)
### Events

- Harry Potter's libraries are built(flabbert)
- the legacy per-city event list, event anger and event commerce are gone(flabbert)
- the Rabbi's works reach abroad, and they are always Jewish(flabbert)
- oil can be struck again(flabbert)
- losing a ship happens to that ship, and Tsunami is gone(flabbert)
- categories are event loops, and the random event is one of them(flabbert)
- a share of a city's population, and research into a named tech, now land(flabbert)
- the largest cities are picked by the population rank the engine already keeps(flabbert)
- an action can reach the nearest or largest of a kind, and Super Virus hits only the cities near it(flabbert)
- a value left on a building group lands on each building in it, and building choices show their picture(flabbert)
- a spread can reach as many cities as the map has players(flabbert)
- the no-nukes ban is a policy every empire holds, apart from the game option(flabbert)
- a grant can name its unit or building by tags, and a count can scale(flabbert)
- an event can target another player's city, and a quest follows its target(flabbert)
- `destroy: self` disbands the unit or city the event happens on(flabbert)
- a context holds only what the event involves, city and plot included(flabbert)
- a granted status, experience and espionage land, and Civil War waits for revolutions(flabbert)
- impassable ground is read from its fold set, terrains and features(flabbert)
- barbarian uprisings, pirates and mercenaries spawn their units(flabbert)
- conditions read net happiness and health, the treasury, a unit's experience and level, and a city's religions(flabbert)
- a follow-up reaches the other player, and a fire carries its whole context(flabbert)
- an event finds its counterpart, religion and unit, and reads them(flabbert)
- a property's triggers fire in each city by its value there(flabbert)
- quests run, a count bound can be a token, a building's choices fire(flabbert)
- a random event fires each turn, the AI answers its choices, an event counts once it is over(flabbert)
- values an event leaves land in the game, the choice popup and hover match the legacy look(flabbert)
- a choice's hover shows what it does; a fires happens where it fired(flabbert)
- offer a fired event's choices and apply the player's pick(flabbert)
- an event happens on a plot of a city's vicinity; the eval context names its target(flabbert)
- set an event off by hand through the trigger engine(flabbert)
- restore CvPlayer's EXE-bound AI_chooseEvent slot; fix the boot check under a hardened shell(flabbert)
- load events from JSON and cut the legacy event machinery(flabbert)
- author the remaining random events and the vocabulary they need(flabbert)
- author the legacy random events as trigger-plane JSON(flabbert)
- the engine picks the context; conditions gain explicit kinds and the counterpart(flabbert)
### Fires

- a burning forest takes its improvement with it(flabbert)
- paying to fight a fire costs gold again(flabbert)
### Grants

- one grammar and one applier for what is handed over once(flabbert)
### Influenza

- a city's cold can turn into a flu outbreak(flabbert)
### Logs

- an event category's pick names where it fired(flabbert)
- a status line names the status it is about(flabbert)
### Saves

- a save from before the event cut loads again(flabbert)
### Spawns

- a unit created among its enemies lands on an empty plot nearby(flabbert)
### Statuses

- a city's unrest, and its owner's golden age and anarchy, are city statuses(flabbert)
- every buff and debuff carries its own size, and a happiness event is one(flabbert)
- the player's golden age, anarchy and cooldowns live on the status store, and every status ticks on the turn's steps(flabbert)
### Tools

- restore the build scripts as they were before 4d50df3ef(flabbert)
### Triggers

- the map's terrains and features run their own triggers once per game turn(flabbert)
- a building's own construction can fire its triggers, and the achievements reward through it(flabbert)
- parse an event's weight, text, announcement, choices and fires(flabbert)
### Volcanoes

- they rise on any flat land and die into rocky hills(flabbert)


### All Changes

- Merge pull request [#629](https://github.com/stones2stars/S2S/issues/629) from Stones2Stars/feat/425-event-port (flabbert)
- Fires: a burning forest takes its improvement with it (flabbert)
- Logs: an event category's pick names where it fired (flabbert)
- Buildings: a building keeps working when its city shrinks (flabbert)
- Events: Harry Potter's libraries are built (flabbert)
- Fires: paying to fight a fire costs gold again (flabbert)
- Logs: a status line names the status it is about (flabbert)
- Woodland cycle: forest now sprouts on open land (flabbert)
- Saves: a save from before the event cut loads again (flabbert)
- Docs: the event port plan lists only what is left after the port (flabbert)
- Docs: the XML to JSON curator is no longer live, and the JSON is edited directly (flabbert)
- Docs: defying a resolution is [#627](https://github.com/stones2stars/S2S/issues/627), and civilization triggers leave the port plan (flabbert)
- Docs: a corporation's founding and events are triggers on the corporation (flabbert)
- Docs: the quest application count is tracked in [#625](https://github.com/stones2stars/S2S/issues/625) (flabbert)
- Docs: obsolete XML is archived, and the XML to JSON curator is retired (flabbert)
- Events: the legacy per-city event list, event anger and event commerce are gone (flabbert)
- Events: the Rabbi's works reach abroad, and they are always Jewish (flabbert)
- Volcanoes rise on hills and replace peaks; peak wonders join mountain ranges (flabbert)
- Volcanoes: they rise on any flat land and die into rocky hills (flabbert)
- Events: oil can be struck again (flabbert)
- Influenza: a city's cold can turn into a flu outbreak (flabbert)
- Events: losing a ship happens to that ship, and Tsunami is gone (flabbert)
- Woodland cycle: forests grow, age and burn on the trigger plane (flabbert)
- Triggers: the map's terrains and features run their own triggers once per game turn (flabbert)
- Events: categories are event loops, and the random event is one of them (flabbert)
- Help text: civics, traits and events name the policies they set (flabbert)
- Docs: ending another event or quest is not event-port work (flabbert)
- Spawns: a unit created among its enemies lands on an empty plot nearby (flabbert)
- Triggers: a building's own construction can fire its triggers, and the achievements reward through it (flabbert)
- Statuses: a city's unrest, and its owner's golden age and anarchy, are city statuses (flabbert)
- Docs: game-speed scaling of event grants is tracked outside the port (flabbert)
- Statuses: every buff and debuff carries its own size, and a happiness event is one (flabbert)
- Docs: a status is a buff or debuff that carries its own size (flabbert)
- Statuses: the player's golden age, anarchy and cooldowns live on the status store, and every status ticks on the turn's steps (flabbert)
- Docs: golden age, anarchy and the cooldowns belong on the player's status store, and a timed buff carries its size (flabbert)
- Events: a share of a city's population, and research into a named tech, now land (flabbert)
- Events: the largest cities are picked by the population rank the engine already keeps (flabbert)
- Events: an action can reach the nearest or largest of a kind, and Super Virus hits only the cities near it (flabbert)
- Events: a value left on a building group lands on each building in it, and building choices show their picture (flabbert)
- Events: a spread can reach as many cities as the map has players (flabbert)
- Events: the no-nukes ban is a policy every empire holds, apart from the game option (flabbert)
- Events: a grant can name its unit or building by tags, and a count can scale (flabbert)
- Events: an event can target another player's city, and a quest follows its target (flabbert)
- Events: `destroy: self` disbands the unit or city the event happens on (flabbert)
- Events: a context holds only what the event involves, city and plot included (flabbert)
- Events: a granted status, experience and espionage land, and Civil War waits for revolutions (flabbert)
- Events: impassable ground is read from its fold set, terrains and features (flabbert)
- Events: barbarian uprisings, pirates and mercenaries spawn their units (flabbert)
- Events: conditions read net happiness and health, the treasury, a unit's experience and level, and a city's religions (flabbert)
- Events: a follow-up reaches the other player, and a fire carries its whole context (flabbert)
- Events: an event finds its counterpart, religion and unit, and reads them (flabbert)
- Events: a property's triggers fire in each city by its value there (flabbert)
- Events: quests run, a count bound can be a token, a building's choices fire (flabbert)
- Events: a random event fires each turn, the AI answers its choices, an event counts once it is over (flabbert)
- Events: values an event leaves land in the game, the choice popup and hover match the legacy look (flabbert)
- Events: a choice's hover shows what it does; a fires happens where it fired (flabbert)
- Actions: the per-turn pass, feature destroy and the entered-city promotion apply through CvVerbs::apply (flabbert)
- Actions: one action object and one dispatch for every plane; an event happens only where it can land (flabbert)
- Conditions: {IS_OWNED: self} and {HAS_RELIGION: religion}; events stop restating placement rules (flabbert)
- Tools: restore the build scripts as they were before 4d50df3ef (flabbert)
- Conditions: register the event predicates json §3.5 specs (flabbert)
- Grants: one grammar and one applier for what is handed over once (flabbert)
- Events: offer a fired event's choices and apply the player's pick (flabbert)
- Events: an event happens on a plot of a city's vicinity; the eval context names its target (flabbert)
- Events: set an event off by hand through the trigger engine (flabbert)
- Events: restore CvPlayer's EXE-bound AI_chooseEvent slot; fix the boot check under a hardened shell (flabbert)
- Triggers: parse an event's weight, text, announcement, choices and fires (flabbert)
- Events: load events from JSON and cut the legacy event machinery (flabbert)
- Events: author the remaining random events and the vocabulary they need (flabbert)
- Building groups: generalize special buildings into optional groups (flabbert)
- World sizes: rename defaultPlayers to defaultPlayerCount (flabbert)
- Events: author the legacy random events as trigger-plane JSON (flabbert)
- Events: the engine picks the context; conditions gain explicit kinds and the counterpart (flabbert)
- Docs: event isHuman branches port as they stand, with IS_HUMAN (flabbert)
- Docs: events use existing predicates; TREASURY is the accumulated gold (flabbert)
- Docs: sort the legacy triggers and spec event weight, comebacks and quest triggers (flabbert)
- Docs: spec the event entity, how an event is chosen, and named targets (flabbert)
- Docs: spec choices, fires, quests, target and newCivilization for the event port (flabbert)
- Merge pull request [#621](https://github.com/stones2stars/S2S/issues/621) from Stones2Stars/fix/broker-cleanup-skip-and-dead-traces (flabbert)
- Contract cleanup no longer skips the request after an erased one (flabbert)
- Docs: json-data-migration is a dead branch; pre-rework branches are not a source of work (flabbert)


## v1.BETA.434 - 2026-12-05



### All Changes

- Merge pull request [#620](https://github.com/stones2stars/S2S/issues/620) from Stones2Stars/fix/selection-group-owner-pathing-crash (flabbert)
- Path hover reads the AI-pathing setting through the group's head unit (flabbert)


## v1.BETA.433 - 2026-10-27



### All Changes

- Merge pull request [#619](https://github.com/stones2stars/S2S/issues/619) from Stones2Stars/fix/611-city-screen-oos (flabbert)
- Sync.log records which machine took the host's role (flabbert)
- Game-wide A New Dawn rules are the host's to decide (flabbert)
- BUG settings that change the game are networked per player (flabbert)
- Ambush choice travels in its message; AI plot sets iterate in position order (flabbert)
- First OOS fixes: attitude cache, rebuked-demand roll, trade-tech cache, turn slices (flabbert)
- Synced-scope tripwire: report synchronized RNG draws made outside synced execution (flabbert)
- City screen recommendation no longer draws from the synchronized RNG (flabbert)
- Pages deploy publishes docs/indexes, where the index pages now live (flabbert)
- Index pages are generated from their markdown; the Despair Index gains the ambush OOS (flabbert)


## v1.BETA.432 - 2026-10-23



### All Changes

- Merge pull request [#610](https://github.com/stones2stars/S2S/issues/610) from ingvarr777/fix/distance-maintenance (flabbert)
- Distance maintenance charged; handicap maintenance percents rebased to 0; AI sees government-centre distance (flabbert)
- Per-city counts re-book when measured; placed cities announce their owner (ingvarr)
- Merge pull request [#609](https://github.com/stones2stars/S2S/issues/609) from ingvarr777/fix/victory-voting (flabbert)
- Voting and Members tabs read the elections from the engine (ingvarr)
- Merge pull request [#608](https://github.com/stones2stars/S2S/issues/608) from ingvarr777/fix/victory-conditions (flabbert)
- Victory conditions read from the engine, one rival rule for every row (ingvarr)


## v1.BETA.431 - 2026-10-21



### All Changes

- Merge pull request [#607](https://github.com/stones2stars/S2S/issues/607) from ingvarr777/fix/victory-screen (flabbert)
- Victory score as named parts; national culture kept in full (ingvarr)


## v1.BETA.430 - 2026-10-21



### All Changes

- Merge pull request [#606](https://github.com/stones2stars/S2S/issues/606) from ingvarr777/fix/info-screen-tabs (flabbert)
- Info screen: rankings, wonder lists, statistics and history from the engine (ingvarr)
- Merge pull request [#605](https://github.com/stones2stars/S2S/issues/605) from ingvarr777/fix/espionage-advisor (flabbert)
- Espionage advisor: rival intel and mission availability from the engine (ingvarr)


## v1.BETA.429 - 2026-10-21



### All Changes

- Merge pull request [#604](https://github.com/stones2stars/S2S/issues/604) from ingvarr777/fix/scoreboard-engine-reads (flabbert)
- Score list and Demographics read the engine; one rule for what a rival shows (ingvarr)
- Merge pull request [#603](https://github.com/stones2stars/S2S/issues/603) from ingvarr777/fix/military-power (flabbert)
- Military power and assets: worth counted at its scale, ledgers built from facts (ingvarr)


## v1.BETA.428 - 2026-10-20



### All Changes

- Merge pull request [#602](https://github.com/stones2stars/S2S/issues/602) from ingvarr777/fix/gettext-string-args (flabbert)
- Event messages: string objects passed to varargs formatters (ingvarr)


## v1.BETA.427 - 2026-10-20

### Bug Fixes

- **hover:** the one box for widgets that report no mouse: numbered names, silent areas, boxes inside their screen(ingvarr)


### All Changes

- Merge pull request [#601](https://github.com/stones2stars/S2S/issues/601) from ingvarr777/fix/hover-silent-areas (flabbert)
- **hover:** the one box for widgets that report no mouse: numbered names, silent areas, boxes inside their screen (ingvarr)


## v1.BETA.426 - 2026-10-19

### Bug Fixes

- **hover:** the box on centred screens; button hovers after a list rebuild; one box code for the main interface(ingvarr)
- **units:** draw every figure of a unit; the upgrade cargo check; Size Matters cargo promotions(ingvarr)


### All Changes

- Merge pull request [#600](https://github.com/stones2stars/S2S/issues/600) from ingvarr777/fix/hover-screens (flabbert)
- **hover:** the box on centred screens; button hovers after a list rebuild; one box code for the main interface (ingvarr)
- Merge pull request [#599](https://github.com/stones2stars/S2S/issues/599) from ingvarr777/fix/unit-figure-count (flabbert)
- **units:** draw every figure of a unit; the upgrade cargo check; Size Matters cargo promotions (ingvarr)


## v1.BETA.425 - 2026-10-19

### Bug Fixes

- **data:** captives join any of your cities; immigrants join size 7 or less(flabbert)
- **hovers:** hover state comes only from the mouse(flabbert)
- **hovers:** a bottom-bar tooltip goes when the cursor leaves the bar(flabbert)
- **hovers:** denser box background and larger text, so the text holds(flabbert)
- **outcomes:** outcome actions are judged at the go-to destination(flabbert)
- **production:** no duplicate queued buildings; one city actively builds a wonder(flabbert)
- **production:** an empire-level building is one per empire while it is built(flabbert)
- **python:** razing a city the razer does not own; hovers after a screen closes(flabbert)
### Features

- **city screen:** an Empire Buildings list tab; empire-level buildings build from the Wonders tab(flabbert)


### All Changes

- Merge pull request [#598](https://github.com/stones2stars/S2S/issues/598) from Stones2Stars/fix/raze-captives-and-hover-close (flabbert)
- **city screen:** an Empire Buildings list tab; empire-level buildings build from the Wonders tab (flabbert)
- **production:** an empire-level building is one per empire while it is built (flabbert)
- **production:** no duplicate queued buildings; one city actively builds a wonder (flabbert)
- **hovers:** hover state comes only from the mouse (flabbert)
- **hovers:** a bottom-bar tooltip goes when the cursor leaves the bar (flabbert)
- **outcomes:** outcome actions are judged at the go-to destination (flabbert)
- **hovers:** denser box background and larger text, so the text holds (flabbert)
- **data:** captives join any of your cities; immigrants join size 7 or less (flabbert)
- **python:** razing a city the razer does not own; hovers after a screen closes (flabbert)


## v1.BETA.424 - 2026-10-19

### Bug Fixes

- **hovers:** one hover box for every tooltip, its numbers read from the engine(ingvarr)


### All Changes

- Merge pull request [#596](https://github.com/stones2stars/S2S/issues/596) from ingvarr777/fix/live-hovers (flabbert)
- **hovers:** one hover box for every tooltip, its numbers read from the engine (ingvarr)


## v1.BETA.423 - 2026-10-18

### Bug Fixes

- **capabilities:** fold the tech fact into the named player only(ingvarr)
- **cascade:** make TECH_GAME_START one tech record(ingvarr)
- **cascade:** the per-CITY scaler re-books on the city count instead of moving by a delta(ingvarr)
- **load:** reset every player before the save streams(ingvarr)
- **players:** teams created during play get their starting techs; team setup keeps NPC slots on their teams(ingvarr)


### All Changes

- Merge pull request [#595](https://github.com/stones2stars/S2S/issues/595) from ingvarr777/fix/midgame-player-setup (flabbert)
- **load:** reset every player before the save streams (ingvarr)
- **players:** teams created during play get their starting techs; team setup keeps NPC slots on their teams (ingvarr)
- Merge pull request [#594](https://github.com/stones2stars/S2S/issues/594) from ingvarr777/fix/capability-team-fold (flabbert)
- Merge pull request [#592](https://github.com/stones2stars/S2S/issues/592) from ingvarr777/fix/city-count-rebook (flabbert)
- Merge pull request [#593](https://github.com/stones2stars/S2S/issues/593) from ingvarr777/fix/root-tech-one-record (flabbert)
- **capabilities:** fold the tech fact into the named player only (ingvarr)
- **cascade:** make TECH_GAME_START one tech record (ingvarr)
- **cascade:** the per-CITY scaler re-books on the city count instead of moving by a delta (ingvarr)


## v1.BETA.422 - 2026-10-17

### Bug Fixes

- **enabler:** under Limited Religions, the research offer leaves out religion techs the player cannot research(ingvarr)


### All Changes

- Merge pull request [#591](https://github.com/stones2stars/S2S/issues/591) from ingvarr777/fix/limited-religion-techs (flabbert)
- **enabler:** under Limited Religions, the research offer leaves out religion techs the player cannot research (ingvarr)


## v1.BETA.421 - 2026-10-17

### Bug Fixes

- **ai:** the local-plot worker sums the plot's move cost before truncating, and the plot hover declarations take ///<summary>(ingvarr)
- **tooltips:** the unit hover shows a live unit's own values, read from the engine(ingvarr)
- **tooltips:** a fogged tile's yields are its nature segment alone(ingvarr)
- **tooltips:** the plot hover asks its reads as the observing player, and fogged tiles show no live state(ingvarr)
- **tooltips:** the tech discovery popup and the pedia list every unlock instead of "hold ALT for all"(ingvarr)
- **tooltips:** the happiness breakdown shows the event timer's turns, and permanent event happiness its own line(ingvarr)
- **tooltips:** the plot hover shows the tile again, and a unit stack is grouped by type(ingvarr)
### Docs

- **scales:** the plot movement leg is summed on the x100 plane and reduced once(flabbert)


### All Changes

- Merge pull request [#590](https://github.com/stones2stars/S2S/issues/590) from ingvarr777/fix/unit-hover-rendering (flabbert)
- Merge pull request [#588](https://github.com/stones2stars/S2S/issues/588) from ingvarr777/fix/happy-events-turns (flabbert)
- Merge pull request [#589](https://github.com/stones2stars/S2S/issues/589) from ingvarr777/fix/edge-lists-show-all-on-pages (flabbert)
- **tooltips:** the unit hover shows a live unit's own values, read from the engine (ingvarr)
- Merge pull request [#586](https://github.com/stones2stars/S2S/issues/586) from ingvarr777/fix/plot-hover-yields-and-upgrade (flabbert)
- **tooltips:** a fogged tile's yields are its nature segment alone (ingvarr)
- **tooltips:** the plot hover asks its reads as the observing player, and fogged tiles show no live state (ingvarr)
- Merge remote-tracking branch 'origin/main' into fix/plot-hover-yields-and-upgrade (ingvarr)
- **scales:** the plot movement leg is summed on the x100 plane and reduced once (flabbert)
- **ai:** the local-plot worker sums the plot's move cost before truncating, and the plot hover declarations take ///<summary> (ingvarr)
- update discord url in indexes (flabbert)
- update discord link in readme (flabbert)
- **tooltips:** the tech discovery popup and the pedia list every unlock instead of "hold ALT for all" (ingvarr)
- **tooltips:** the happiness breakdown shows the event timer's turns, and permanent event happiness its own line (ingvarr)
- **tooltips:** the plot hover shows the tile again, and a unit stack is grouped by type (ingvarr)


## v1.BETA.419 - 2026-10-10

### Bug Fixes

- **tooltips:** a tech, resource or civic lists what it improves, and requirements read one per line(flabbert)


### All Changes

- Merge pull request [#583](https://github.com/stones2stars/S2S/issues/583) from Stones2Stars/fix/pedia-reverse-lookups-and-requires (flabbert)
- **tooltips:** a tech, resource or civic lists what it improves, and requirements read one per line (flabbert)


## v1.BETA.418 - 2026-10-07

### Bug Fixes

- **city screen:** the culture bar reads the rate it already holds, so the city screen draws again(flabbert)
- **cy:** displayed amounts get a text read, so Python never holds a float to pass to getText ([#489](https://github.com/stones2stars/S2S/issues/489))(flabbert)
- **cy:** yields and commerces convert at the controller, and Python stops scaling them ([#489](https://github.com/stones2stars/S2S/issues/489))(flabbert)
- **pedia:** the conditioned-entry read applies the game-option filter the tooltips use(flabbert)
- **tooltips:** the city yield hover lists what the city gets, not the deposits that do not apply(flabbert)
- **tooltips:** a tooltip that would wrap tall widens instead of running off the screen(flabbert)
- **tooltips:** a game option is resolved, never printed, so pure traits hides what it switches off(flabbert)
- **tooltips:** the tech hover shows research progress, and the combat preview hands over finished figures ([#460](https://github.com/stones2stars/S2S/issues/460))(flabbert)
- **tooltips:** free specialists no longer print x100, and per-100 entries read per 1(flabbert)
### Data

- **buildings:** the taxperson gives 0.1 gold per population(flabbert)
### Docs

- **patterns:** data is never dropped from a tooltip because it has no widget(flabbert)
- **patterns:** the engine part that calculates a thing builds its datablock, and a hand-built line is not a defect(flabbert)
- **patterns:** a composer does not convert for display, the Cy controller does ([#489](https://github.com/stones2stars/S2S/issues/489))(flabbert)


### All Changes

- Merge pull request [#582](https://github.com/stones2stars/S2S/issues/582) from Stones2Stars/fix/tooltip-scale-controller-conversion (flabbert)
- **tooltips:** the city yield hover lists what the city gets, not the deposits that do not apply (flabbert)
- **city screen:** the culture bar reads the rate it already holds, so the city screen draws again (flabbert)
- **tooltips:** a tooltip that would wrap tall widens instead of running off the screen (flabbert)
- **buildings:** the taxperson gives 0.1 gold per population (flabbert)
- **pedia:** the conditioned-entry read applies the game-option filter the tooltips use (flabbert)
- **patterns:** data is never dropped from a tooltip because it has no widget (flabbert)
- **patterns:** the engine part that calculates a thing builds its datablock, and a hand-built line is not a defect (flabbert)
- **patterns:** a composer does not convert for display, the Cy controller does ([#489](https://github.com/stones2stars/S2S/issues/489)) (flabbert)
- **cy:** displayed amounts get a text read, so Python never holds a float to pass to getText ([#489](https://github.com/stones2stars/S2S/issues/489)) (flabbert)
- **tooltips:** a game option is resolved, never printed, so pure traits hides what it switches off (flabbert)
- **tooltips:** the tech hover shows research progress, and the combat preview hands over finished figures ([#460](https://github.com/stones2stars/S2S/issues/460)) (flabbert)
- **cy:** yields and commerces convert at the controller, and Python stops scaling them ([#489](https://github.com/stones2stars/S2S/issues/489)) (flabbert)
- **tooltips:** free specialists no longer print x100, and per-100 entries read per 1 (flabbert)


## v1.BETA.417 - 2026-10-04

### Bug Fixes

- **cost:** a founding unit no longer costs a share of the free buildings a new city ships with(flabbert)
- **enabler:** hide-replaced no longer hides a building whose successor is not visible(flabbert)
- **traits:** the level-up pick offers only the live trait set, and never the barbarian trait(flabbert)
- **ui:** the city screen's building list no longer lags the enabler's offer(flabbert)
- **unit:** a founding unit has no construct mission for its founder buildings(flabbert)
- **unit-ai:** a wounded unit goes to where it can heal instead of sheltering under other units(flabbert)


### All Changes

- Merge pull request [#580](https://github.com/stones2stars/S2S/issues/580) from Stones2Stars/fix/settler-cost-founder-missions-wounded-retreat (flabbert)
- **traits:** the level-up pick offers only the live trait set, and never the barbarian trait (flabbert)
- **ui:** the city screen's building list no longer lags the enabler's offer (flabbert)
- **enabler:** hide-replaced no longer hides a building whose successor is not visible (flabbert)
- **unit-ai:** a wounded unit goes to where it can heal instead of sheltering under other units (flabbert)
- **unit:** a founding unit has no construct mission for its founder buildings (flabbert)
- **cost:** a founding unit no longer costs a share of the free buildings a new city ships with (flabbert)


## v1.BETA.416 - 2026-10-04

### Bug Fixes

- **python:** the great-person screen reads the unit's own unique-name key(flabbert)


### All Changes

- Merge pull request [#578](https://github.com/stones2stars/S2S/issues/578) from Stones2Stars/fix/great-person-screen-name-key (flabbert)
- **python:** the great-person screen reads the unit's own unique-name key (flabbert)


## v1.BETA.415 - 2026-10-04

### Bug Fixes

- **worker-ai:** automated workers push their build missions and fall back to a build they can do(flabbert)
### Features

- **unit:** a unit keeps the key of the unique name it was given(flabbert)


### All Changes

- Merge pull request [#577](https://github.com/stones2stars/S2S/issues/577) from Stones2Stars/fix/worker-automation-push-and-fallback (flabbert)
- **unit:** a unit keeps the key of the unique name it was given (flabbert)
- **worker-ai:** automated workers push their build missions and fall back to a build they can do (flabbert)


## v1.BETA.414 - 2026-10-02

### Bug Fixes

- **barbciv:** a barbarian city can become a civilization again(flabbert)
- **combat:** kill outcomes read the defeated unit's combat classes(flabbert)
- **data:** mapinguari units require the anteater heritage itself(flabbert)
- **enabler:** a tech's enables.traits edge reaches the traits domain(flabbert)
- **enabler:** a capped unit no longer cancels its own order and vanishes(flabbert)


### All Changes

- Merge pull request [#576](https://github.com/stones2stars/S2S/issues/576) from Stones2Stars/fix/captive-from-defeated-classes (flabbert)
- **enabler:** a tech's enables.traits edge reaches the traits domain (flabbert)
- **enabler:** a capped unit no longer cancels its own order and vanishes (flabbert)
- **barbciv:** a barbarian city can become a civilization again (flabbert)
- **data:** mapinguari units require the anteater heritage itself (flabbert)
- **combat:** kill outcomes read the defeated unit's combat classes (flabbert)


## v1.BETA.413 - 2026-10-02

### Bug Fixes

- multi-figure units stop running in, and captives become kill outcomes(flabbert)
- **bonuses:** goods a city produces reach its trade network, and a city serves the ore under it(flabbert)
- **data:** cislunar stations no longer need an Earth-only building in their own city(flabbert)
- **ui:** building tooltips that came up empty show their title and stats(flabbert)


### All Changes

- Merge pull request [#575](https://github.com/stones2stars/S2S/issues/575) from Stones2Stars/fix/run-in-followers-and-captive-outcomes (flabbert)
- **bonuses:** goods a city produces reach its trade network, and a city serves the ore under it (flabbert)
- **data:** cislunar stations no longer need an Earth-only building in their own city (flabbert)
- **ui:** building tooltips that came up empty show their title and stats (flabbert)
- fix: multi-figure units stop running in, and captives become kill outcomes (flabbert)


## v1.BETA.412 - 2026-10-02

### Bug Fixes

- **graphics:** a selected unit no longer runs in from the map centre(flabbert)
- **units:** animal group sizes obey the era cap, and the game era counts players only(flabbert)


### All Changes

- Merge pull request [#574](https://github.com/stones2stars/S2S/issues/574) from Stones2Stars/fix/animal-group-size-era-cap (flabbert)
- **units:** animal group sizes obey the era cap, and the game era counts players only (flabbert)
- Merge pull request [#573](https://github.com/stones2stars/S2S/issues/573) from Stones2Stars/fix/select-run-in-from-origin (flabbert)
- **graphics:** a selected unit no longer runs in from the map centre (flabbert)


## v1.BETA.411 - 2026-10-01

### Features

- **spine:** a load whose bracket never closes says so(flabbert)


### All Changes

- Merge pull request [#572](https://github.com/stones2stars/S2S/issues/572) from Stones2Stars/feat/load-never-finished-diagnostic (flabbert)
- **spine:** a load whose bracket never closes says so (flabbert)


## v1.BETA.410 - 2026-10-01

### Bug Fixes

- **python:** the era popup and the top-bar era indicator read the era again(flabbert)
### Docs

- **naming:** record why the era prefix carries a brand(flabbert)


### All Changes

- Merge pull request [#570](https://github.com/stones2stars/S2S/issues/570) from Stones2Stars/fix/era-popup-blank (flabbert)
- **naming:** record why the era prefix carries a brand (flabbert)
- **python:** the era popup and the top-bar era indicator read the era again (flabbert)


## v1.BETA.409 - 2026-10-01

### Bug Fixes

- **load:** snapshot the building-supplied bonuses before re-pushing them(flabbert)


### All Changes

- Merge pull request [#569](https://github.com/stones2stars/S2S/issues/569) from Stones2Stars/fix/load-end-supply-repush-snapshot (flabbert)
- **load:** snapshot the building-supplied bonuses before re-pushing them (flabbert)


## v1.BETA.408 - 2026-09-30

### Features

- **ui:** name each source in the city wellbeing hover ([#555](https://github.com/stones2stars/S2S/issues/555))(flabbert)


### All Changes

- Merge pull request [#567](https://github.com/stones2stars/S2S/issues/567) from Stones2Stars/feat/555-wellbeing-by-source (flabbert)
- **ui:** name each source in the city wellbeing hover ([#555](https://github.com/stones2stars/S2S/issues/555)) (flabbert)


## v1.BETA.407 - 2026-09-30

### Bug Fixes

- **python:** repair the culture reads/writes and the victory screen(flabbert)
- **python:** city renaming works again -- CyCity.setName takes bFound(flabbert)
### Tools

- **arity:** judge a shared method name through its receiver(flabbert)


### All Changes

- Merge pull request [#566](https://github.com/stones2stars/S2S/issues/566) from Stones2Stars/fix/city-rename-arity (flabbert)
- **python:** repair the culture reads/writes and the victory screen (flabbert)
- **arity:** judge a shared method name through its receiver (flabbert)
- **python:** city renaming works again -- CyCity.setName takes bFound (flabbert)


## v1.BETA.406 - 2026-09-30

### Bug Fixes

- **enabler:** a resource is onSite or traded, never "in vicinity" ([#559](https://github.com/stones2stars/S2S/issues/559))(flabbert)


### All Changes

- Merge pull request [#565](https://github.com/stones2stars/S2S/issues/565) from Stones2Stars/fix/559-onsite-not-vicinity (flabbert)
- **enabler:** a resource is onSite or traded, never "in vicinity" ([#559](https://github.com/stones2stars/S2S/issues/559)) (flabbert)


## v1.BETA.405 - 2026-09-30

### Bug Fixes

- **ai:** drop a beeline target that yields no research, so the AI researches again ([#563](https://github.com/stones2stars/S2S/issues/563))(flabbert)


### All Changes

- Merge pull request [#564](https://github.com/stones2stars/S2S/issues/564) from Stones2Stars/fix/563-ai-research-dead-beeline (flabbert)
- **ai:** drop a beeline target that yields no research, so the AI researches again ([#563](https://github.com/stones2stars/S2S/issues/563)) (flabbert)


## v1.BETA.404 - 2026-09-30



### All Changes

- update docs (flabbert)


## v1.BETA.403 - 2026-09-29

### Bug Fixes

- B founds with the Space Settler; repoint the moved index links(flabbert)
- **outcomes:** space missions are data, not Python in JSON ([#560](https://github.com/stones2stars/S2S/issues/560))(flabbert)
- **python:** drop the dead free-building guard from the demolish popup(flabbert)
### Data

- **units:** the nine space settlers are one Space Settler(flabbert)


### All Changes

- update secure token (flabbert)
- Merge pull request [#562](https://github.com/stones2stars/S2S/issues/562) from Stones2Stars/fix/560-space-outcomes-as-data (flabbert)
- fix: B founds with the Space Settler; repoint the moved index links (flabbert)
- **units:** the nine space settlers are one Space Settler (flabbert)
- **outcomes:** space missions are data, not Python in JSON ([#560](https://github.com/stones2stars/S2S/issues/560)) (flabbert)
- Merge pull request [#561](https://github.com/stones2stars/S2S/issues/561) from Stones2Stars/fix/demolish-popup-empty-list (flabbert)
- **python:** drop the dead free-building guard from the demolish popup (flabbert)
- move indexes to inside docs (flabbert)


## v1.BETA.401 - 2026-09-20

### Bug Fixes

- **python:** name the event by its id in the landmark callback(flabbert)
- **python:** bind GC where the module uses it(flabbert)
- **size matters:** leave a rank promotion out of the acquisition tests(flabbert)
- **ui:** name the city a tile is in range of, not only the one working it(flabbert)
- **yields:** sum the event-granted plot yield the reader was dropping(flabbert)
### Docs

- **tooltip:** put the widget composers on the design surface(flabbert)


### All Changes

- Merge pull request [#558](https://github.com/stones2stars/S2S/issues/558) from Stones2Stars/fix/pedia-links-and-tooltip-design-surface (flabbert)
- **yields:** sum the event-granted plot yield the reader was dropping (flabbert)
- **python:** name the event by its id in the landmark callback (flabbert)
- **size matters:** leave a rank promotion out of the acquisition tests (flabbert)
- **tooltip:** put the widget composers on the design surface (flabbert)
- **ui:** name the city a tile is in range of, not only the one working it (flabbert)
- **python:** bind GC where the module uses it (flabbert)


## v1.BETA.400 - 2026-09-19

### Bug Fixes

- **combat:** restore the strength and cargo clauses to canDefend(flabbert)
- **graphics:** place the node at every raw entity call, and check that it stays placed(flabbert)
- **graphics:** place a selected unit's node, and place before notifying(flabbert)
- **graphics:** state a node's position when it becomes the centre unit(flabbert)
- **movement:** carry the whole move budget on the x100 plane(flabbert)
- **python:** sweep the identity-tuple class across the outcome and event surface(flabbert)
- **python:** resolve the city identity tuple in three more event consumers(flabbert)
- **python:** resolve the city identity tuple in six cityAcquired consumers(flabbert)
- **python:** give doEventLawyer the standard Civ4 event signature(flabbert)
### Features

- **spine:** put a unit's move budget on the observability surface(flabbert)
### Refactor

- **movement:** resolve a unit's moves instead of serializing them(flabbert)


### All Changes

- Merge pull request [#557](https://github.com/stones2stars/S2S/issues/557) from Stones2Stars/fix/defender-predicate-and-movement-scale (flabbert)
- **spine:** put a unit's move budget on the observability surface (flabbert)
- **movement:** resolve a unit's moves instead of serializing them (flabbert)
- **movement:** carry the whole move budget on the x100 plane (flabbert)
- **combat:** restore the strength and cargo clauses to canDefend (flabbert)
- Merge pull request [#552](https://github.com/stones2stars/S2S/issues/552) from Stones2Stars/fix/selected-unit-node-placement (flabbert)
- **python:** give doEventLawyer the standard Civ4 event signature (flabbert)
- **python:** sweep the identity-tuple class across the outcome and event surface (flabbert)
- **python:** resolve the city identity tuple in three more event consumers (flabbert)
- **python:** resolve the city identity tuple in six cityAcquired consumers (flabbert)
- **graphics:** place the node at every raw entity call, and check that it stays placed (flabbert)
- **graphics:** state a node's position when it becomes the centre unit (flabbert)
- **graphics:** place a selected unit's node, and place before notifying (flabbert)


## v1.BETA.399 - 2026-09-18

### Bug Fixes

- **civics:** state a civic's city limit in its help again(flabbert)
    **Closes [#538](https://github.com/stones2stars/S2S/issues/538)**


### All Changes

- Merge pull request [#551](https://github.com/stones2stars/S2S/issues/551) from Stones2Stars/fix/civic-city-limit-tooltip (flabbert)
- **civics:** state a civic's city limit in its help again (flabbert)
    **Closes [#538](https://github.com/stones2stars/S2S/issues/538)**


## v1.BETA.398 - 2026-09-18

### Bug Fixes

- **graphics:** place a unit's scene node at setup, never move it(flabbert)
- **plot:** answer bonus yields for the asking observer, not the tile's owner(flabbert)


### All Changes

- Merge pull request [#550](https://github.com/stones2stars/S2S/issues/550) from Stones2Stars/fix/unit-node-placement-not-movement (flabbert)
- **graphics:** place a unit's scene node at setup, never move it (flabbert)
- Merge pull request [#549](https://github.com/stones2stars/S2S/issues/549) from Stones2Stars/fix/observer-keyed-bonus-reads (flabbert)
- **plot:** answer bonus yields for the asking observer, not the tile's owner (flabbert)


## v1.BETA.397 - 2026-09-15

### Bug Fixes

- **cascade:** book per-scaled deposits; serve work, citizen and wellbeing censuses(flabbert)
- **cascade:** gate map-bonus yields on reveal, per observer(flabbert)
- **war-weariness:** one whole-unit weariness value, the original anger ratio(flabbert)
- **war-weariness:** read stored weariness at its real scale(flabbert)


### All Changes

- Merge pull request [#547](https://github.com/stones2stars/S2S/issues/547) from Stones2Stars/fix/bonus-reveal-per-observer (flabbert)
- **war-weariness:** one whole-unit weariness value, the original anger ratio (flabbert)
- **war-weariness:** read stored weariness at its real scale (flabbert)
- **cascade:** book per-scaled deposits; serve work, citizen and wellbeing censuses (flabbert)
- **cascade:** gate map-bonus yields on reveal, per observer (flabbert)


## v1.BETA.396 - 2026-09-14

### Bug Fixes

- **options:** route main-menu labels through CyInfo; wire orphaned BUG options(flabbert)
- **python:** publish CyHallOfFameInfo so the Hall of Fame screen draws ([#543](https://github.com/stones2stars/S2S/issues/543))(flabbert)
    **Closes [#543](https://github.com/stones2stars/S2S/issues/543)**


### All Changes

- Merge pull request [#545](https://github.com/stones2stars/S2S/issues/545) from Stones2Stars/fix/543-hall-of-fame-blank-screen (flabbert)
- **python:** publish CyHallOfFameInfo so the Hall of Fame screen draws ([#543](https://github.com/stones2stars/S2S/issues/543)) (flabbert)
    **Closes [#543](https://github.com/stones2stars/S2S/issues/543)**
- Merge pull request [#544](https://github.com/stones2stars/S2S/issues/544) from Stones2Stars/fix/options-screen-wiring (flabbert)
- **options:** route main-menu labels through CyInfo; wire orphaned BUG options (flabbert)


## v1.BETA.395 - 2026-09-04

### Bug Fixes

- **capture:** city capture blocked by a blending animal, outlaws never capture NPC cities, city death no longer strips empire holdings ([#541](https://github.com/stones2stars/S2S/issues/541))(flabbert)


### All Changes

- Merge pull request [#542](https://github.com/stones2stars/S2S/issues/542) from Stones2Stars/fix/541-capture-blocked-by-blending-animal (flabbert)
- **capture:** city capture blocked by a blending animal, outlaws never capture NPC cities, city death no longer strips empire holdings ([#541](https://github.com/stones2stars/S2S/issues/541)) (flabbert)


## v1.BETA.394 - 2026-08-31



### All Changes

- Merge branch 'release' of https://github.com/Stones2Stars/S2S into release (flabbert)
- update discord url in indexes and readme, so people do not have to apply to join (flabbert)


## v1.BETA.393 - 2026-08-30

### Bug Fixes

- **cascade:** specialists deposited onto a plane nothing read ([#532](https://github.com/stones2stars/S2S/issues/532))(flabbert)
- **great people:** no great person could ever be born ([#539](https://github.com/stones2stars/S2S/issues/539))(flabbert)
### Docs

- **git:** the hard gate is the PUSH, and the check must gate rather than accompany(flabbert)


### All Changes

- Merge branch 'release' of https://github.com/Stones2Stars/S2S into release (flabbert)
- Merge pull request [#540](https://github.com/stones2stars/S2S/issues/540) from Stones2Stars/fix/539-great-people-never-born (flabbert)
- **great people:** no great person could ever be born ([#539](https://github.com/stones2stars/S2S/issues/539)) (flabbert)
- **git:** the hard gate is the PUSH, and the check must gate rather than accompany (flabbert)
- **cascade:** specialists deposited onto a plane nothing read ([#532](https://github.com/stones2stars/S2S/issues/532)) (flabbert)


## v1.BETA.392 - 2026-08-30

### Bug Fixes

- **cascade:** specialists deposited onto a plane nothing read ([#532](https://github.com/stones2stars/S2S/issues/532))(flabbert)
- **data:** a dig gate needs BOTH resources, and the mapinguari needs a heritage ([#526](https://github.com/stones2stars/S2S/issues/526))(flabbert)
- **map:** the land-plot count went negative, killing barbarian spawns ([#526](https://github.com/stones2stars/S2S/issues/526))(flabbert)
- **ui:** the flat yields are ONE line; the conditionals come separately(flabbert)
- **ui:** tooltips spell out yields where the icon belongs(flabbert)
- **ui:** name the other deposit legs in the happiness tooltip(flabbert)
- **ui:** the happiness tooltip said "buildings" for the whole deposit plane ([#526](https://github.com/stones2stars/S2S/issues/526))(flabbert)
- **ui:** hovering an enemy city listed its whole garrison through the fog ([#526](https://github.com/stones2stars/S2S/issues/526))(flabbert)
### Docs

- **tooltips:** the LOOK reference, and a mechanical census of the composers(flabbert)
### Features

- **city screen:** the building list says what each building actually does(flabbert)


### All Changes

- Merge pull request [#536](https://github.com/stones2stars/S2S/issues/536) from Stones2Stars/fix/532-specialist-deposits-dropped (flabbert)
- **cascade:** specialists deposited onto a plane nothing read ([#532](https://github.com/stones2stars/S2S/issues/532)) (flabbert)
- Merge pull request [#529](https://github.com/stones2stars/S2S/issues/529) from Stones2Stars/feat/city-building-contributions (flabbert)
- Merge pull request [#531](https://github.com/stones2stars/S2S/issues/531) from Stones2Stars/fix/526-happiness-attribution (flabbert)
- Merge pull request [#533](https://github.com/stones2stars/S2S/issues/533) from Stones2Stars/fix/tooltip-yield-icons (flabbert)
- Merge pull request [#534](https://github.com/stones2stars/S2S/issues/534) from Stones2Stars/fix/tooltip-flat-yield-line (flabbert)
- Merge pull request [#535](https://github.com/stones2stars/S2S/issues/535) from Stones2Stars/fix/526-city-hover-unit-leak (flabbert)
- **ui:** hovering an enemy city listed its whole garrison through the fog ([#526](https://github.com/stones2stars/S2S/issues/526)) (flabbert)
- **tooltips:** the LOOK reference, and a mechanical census of the composers (flabbert)
- **ui:** the flat yields are ONE line; the conditionals come separately (flabbert)
- **ui:** tooltips spell out yields where the icon belongs (flabbert)
- **ui:** name the other deposit legs in the happiness tooltip (flabbert)
- **ui:** the happiness tooltip said "buildings" for the whole deposit plane ([#526](https://github.com/stones2stars/S2S/issues/526)) (flabbert)
- Merge pull request [#528](https://github.com/stones2stars/S2S/issues/528) from Stones2Stars/fix/526-content-gates (flabbert)
- Merge pull request [#527](https://github.com/stones2stars/S2S/issues/527) from Stones2Stars/fix/526-negative-land-plots (flabbert)
- **data:** a dig gate needs BOTH resources, and the mapinguari needs a heritage ([#526](https://github.com/stones2stars/S2S/issues/526)) (flabbert)
- **city screen:** the building list says what each building actually does (flabbert)
- **map:** the land-plot count went negative, killing barbarian spawns ([#526](https://github.com/stones2stars/S2S/issues/526)) (flabbert)


## v1.BETA.391 - 2026-08-29

### Bug Fixes

- AI_refreshExploreRange no longer reports a non-advancing move as progress(flabbert)
    **Closes [#189](https://github.com/stones2stars/S2S/issues/189)**
- stop AI_formArmies destroying the army list and corrupting its ID counter(flabbert)
    **Closes [#364](https://github.com/stones2stars/S2S/issues/364)**
- walk a cargo MANIFEST in scheduleDeath, not the live plot unit list(flabbert)
    **Closes [#452](https://github.com/stones2stars/S2S/issues/452)**
- three modular-merge defects in the info loaders(flabbert)
    **Closes [#356](https://github.com/stones2stars/S2S/issues/356)**
    **Closes [#357](https://github.com/stones2stars/S2S/issues/357)**
    **Closes [#355](https://github.com/stones2stars/S2S/issues/355)**
- **ai:** stop asserting on the contract broker's documented NULL join unit(flabbert)
    **Closes [#336](https://github.com/stones2stars/S2S/issues/336)**
- **cargo:** the transport system was dead end-to-end ([#524](https://github.com/stones2stars/S2S/issues/524))(flabbert)
- **data:** give Tribal Guardian a defaultUnitAI its allowed list permits(flabbert)
    **Closes [#399](https://github.com/stones2stars/S2S/issues/399)**
- **data:** give LUMBERJACK the wood-chain deposits it was missing(flabbert)
    **Closes [#191](https://github.com/stones2stars/S2S/issues/191)**
- **load:** stop reading half-constructed state during the save read(flabbert)
- **logging:** one universal log level in the menu, and a ratchet on the legacy surface(flabbert)
- **pathfinding:** delete the known-route cost assert that cannot hold(flabbert)
    **Closes [#337](https://github.com/stones2stars/S2S/issues/337)**
- **python:** re-point the last certain owner-derived team reads(flabbert)
- **python:** finish the read boundary -- the last 89 dead reads(flabbert)
- **python:** publish the revolution controller surface -- 173 dead sites ([#503](https://github.com/stones2stars/S2S/issues/503))(flabbert)
- **python:** re-point the military advisor onto the published group reads(flabbert)
- **python:** CyUnit/CySelectionGroup::area was dead too, and it would have crashed(flabbert)
- **python:** sweep the screens for reads registered on no class(flabbert)
- **python:** CyUnit::plot was declared, registered nowhere, and called 24 times(flabbert)
    **Closes [#482](https://github.com/stones2stars/S2S/issues/482)**
- **save:** the military count is derived, so it stops being serialized(flabbert)
- **ui:** drop the era-keyed health-bar divisor that compensates for nothing(flabbert)
    **Closes [#477](https://github.com/stones2stars/S2S/issues/477)**
- **ui:** hide plot yields the viewer cannot work yet, and close the two capability traces(flabbert)
    **Closes [#458](https://github.com/stones2stars/S2S/issues/458)**
- **ui:** repaint the yield symbols when water-work lands mid-turn(flabbert)
### Build

- delete the Profile/ProfileExtra configs so the profiler is unselectable(flabbert)
    **Closes [#449](https://github.com/stones2stars/S2S/issues/449)**
### Cleanup

- drop the dead DCM air-bomb tech capability from the curator and the data(flabbert)
- delete CvCity::m_aiProductionToCommerceModifier, an unreachable accumulator(flabbert)
    **Closes [#491](https://github.com/stones2stars/S2S/issues/491)**
- delete the dead CvDiplomacyTextInfo class and two dead info members(flabbert)
    **Closes [#359](https://github.com/stones2stars/S2S/issues/359)**
    **Closes [#358](https://github.com/stones2stars/S2S/issues/358)**
### Docs

- state what ARMYAI_ is FOR -- the army owns the leave decision, not the unit(flabbert)
- record ARMYAI_ as a deferral with its reason and its prize, not an omission(flabbert)
- record what the CvArmy layer actually is, and which parts were never built(flabbert)
- **enabler:** record the grantor->marker collapse ruling on empire-level buildings(flabbert)
    **Closes [#456](https://github.com/stones2stars/S2S/issues/456)**
### Features

- **readjson:** census the MISSING required key -- the reader's quietest miss(flabbert)
### Tools

- attribute Cy registrations PER CLASS -- the name-level test hid the defect(flabbert)


### All Changes

- Merge pull request [#525](https://github.com/stones2stars/S2S/issues/525) from Stones2Stars/fix/524-transport-cargo-dead (flabbert)
- **save:** the military count is derived, so it stops being serialized (flabbert)
- **load:** stop reading half-constructed state during the save read (flabbert)
- **cargo:** the transport system was dead end-to-end ([#524](https://github.com/stones2stars/S2S/issues/524)) (flabbert)
- Merge pull request [#523](https://github.com/stones2stars/S2S/issues/523) from Stones2Stars/fix/482-cyunit-plot-unregistered (flabbert)
- Merge pull request [#522](https://github.com/stones2stars/S2S/issues/522) from Stones2Stars/fix/476-logging-menu-cleanup (flabbert)
- Merge pull request [#521](https://github.com/stones2stars/S2S/issues/521) from Stones2Stars/fix/458-gate-plot-yield-symbols-on-water-work (flabbert)
- **python:** finish the read boundary -- the last 89 dead reads (flabbert)
- **python:** publish the revolution controller surface -- 173 dead sites ([#503](https://github.com/stones2stars/S2S/issues/503)) (flabbert)
- **python:** re-point the last certain owner-derived team reads (flabbert)
- **python:** sweep the screens for reads registered on no class (flabbert)
- **python:** CyUnit/CySelectionGroup::area was dead too, and it would have crashed (flabbert)
- tools: attribute Cy registrations PER CLASS -- the name-level test hid the defect (flabbert)
- **python:** re-point the military advisor onto the published group reads (flabbert)
- **python:** CyUnit::plot was declared, registered nowhere, and called 24 times (flabbert)
    **Closes [#482](https://github.com/stones2stars/S2S/issues/482)**
- **logging:** one universal log level in the menu, and a ratchet on the legacy surface (flabbert)
- **ui:** repaint the yield symbols when water-work lands mid-turn (flabbert)
- **ui:** hide plot yields the viewer cannot work yet, and close the two capability traces (flabbert)
    **Closes [#458](https://github.com/stones2stars/S2S/issues/458)**
- Merge pull request [#520](https://github.com/stones2stars/S2S/issues/520) from Stones2Stars/docs/456-empire-level-collapse-ruling (flabbert)
- **enabler:** record the grantor->marker collapse ruling on empire-level buildings (flabbert)
    **Closes [#456](https://github.com/stones2stars/S2S/issues/456)**
- Merge pull request [#519](https://github.com/stones2stars/S2S/issues/519) from Stones2Stars/fix/191-lumberjack-wood-chain-uniform (flabbert)
- Merge pull request [#518](https://github.com/stones2stars/S2S/issues/518) from Stones2Stars/fix/477-health-bar-width-divisor (flabbert)
- Merge pull request [#517](https://github.com/stones2stars/S2S/issues/517) from Stones2Stars/feat/readjson-missing-key-census (flabbert)
- Merge pull request [#516](https://github.com/stones2stars/S2S/issues/516) from Stones2Stars/fix/399-tribal-guardian-default-unitai (flabbert)
- Merge pull request [#515](https://github.com/stones2stars/S2S/issues/515) from Stones2Stars/fix/337-pathgen-known-route-invariant (flabbert)
- **data:** give LUMBERJACK the wood-chain deposits it was missing (flabbert)
    **Closes [#191](https://github.com/stones2stars/S2S/issues/191)**
- **ui:** drop the era-keyed health-bar divisor that compensates for nothing (flabbert)
    **Closes [#477](https://github.com/stones2stars/S2S/issues/477)**
- Merge pull request [#514](https://github.com/stones2stars/S2S/issues/514) from Stones2Stars/fix/336-contract-broker-null-joinunit (flabbert)
- Merge pull request [#513](https://github.com/stones2stars/S2S/issues/513) from Stones2Stars/fix/189-explore-range-no-progress-spin (flabbert)
- **readjson:** census the MISSING required key -- the reader's quietest miss (flabbert)
- **data:** give Tribal Guardian a defaultUnitAI its allowed list permits (flabbert)
    **Closes [#399](https://github.com/stones2stars/S2S/issues/399)**
- **pathfinding:** delete the known-route cost assert that cannot hold (flabbert)
    **Closes [#337](https://github.com/stones2stars/S2S/issues/337)**
- **ai:** stop asserting on the contract broker's documented NULL join unit (flabbert)
    **Closes [#336](https://github.com/stones2stars/S2S/issues/336)**
- Merge pull request [#512](https://github.com/stones2stars/S2S/issues/512) from Stones2Stars/docs/armies-reference (flabbert)
- fix: AI_refreshExploreRange no longer reports a non-advancing move as progress (flabbert)
    **Closes [#189](https://github.com/stones2stars/S2S/issues/189)**
- Merge pull request [#510](https://github.com/stones2stars/S2S/issues/510) from Stones2Stars/fix/364-army-flta-id-corruption (flabbert)
- Merge pull request [#511](https://github.com/stones2stars/S2S/issues/511) from Stones2Stars/fix/446-dcm-airbomb-curator-residue (flabbert)
- docs: state what ARMYAI_ is FOR -- the army owns the leave decision, not the unit (flabbert)
- docs: record ARMYAI_ as a deferral with its reason and its prize, not an omission (flabbert)
- docs: record what the CvArmy layer actually is, and which parts were never built (flabbert)
- cleanup: drop the dead DCM air-bomb tech capability from the curator and the data (flabbert)
- fix: stop AI_formArmies destroying the army list and corrupting its ID counter (flabbert)
    **Closes [#364](https://github.com/stones2stars/S2S/issues/364)**
- Merge pull request [#509](https://github.com/stones2stars/S2S/issues/509) from Stones2Stars/fix/452-cargo-loop-iterator-invalidation (flabbert)
- Merge pull request [#508](https://github.com/stones2stars/S2S/issues/508) from Stones2Stars/fix/355-356-357-info-modular-merge-defects (flabbert)
- Merge pull request [#507](https://github.com/stones2stars/S2S/issues/507) from Stones2Stars/fix/491-delete-production-to-commerce-modifier (flabbert)
- serve the process conversion on CyCity instead of dropping the advisor row (flabbert)
- Merge pull request [#506](https://github.com/stones2stars/S2S/issues/506) from Stones2Stars/fix/358-359-delete-dead-info-declarations (flabbert)
- Merge pull request [#505](https://github.com/stones2stars/S2S/issues/505) from Stones2Stars/fix/449-delete-profile-build-configs (flabbert)
- fix: walk a cargo MANIFEST in scheduleDeath, not the live plot unit list (flabbert)
    **Closes [#452](https://github.com/stones2stars/S2S/issues/452)**
- fix: three modular-merge defects in the info loaders (flabbert)
    **Closes [#356](https://github.com/stones2stars/S2S/issues/356)**
    **Closes [#357](https://github.com/stones2stars/S2S/issues/357)**
    **Closes [#355](https://github.com/stones2stars/S2S/issues/355)**
- cleanup: delete CvCity::m_aiProductionToCommerceModifier, an unreachable accumulator (flabbert)
    **Closes [#491](https://github.com/stones2stars/S2S/issues/491)**
- cleanup: delete the dead CvDiplomacyTextInfo class and two dead info members (flabbert)
    **Closes [#359](https://github.com/stones2stars/S2S/issues/359)**
    **Closes [#358](https://github.com/stones2stars/S2S/issues/358)**
- build: delete the Profile/ProfileExtra configs so the profiler is unselectable (flabbert)
    **Closes [#449](https://github.com/stones2stars/S2S/issues/449)**


## v1.BETA.390 - 2026-08-28

### Bug Fixes

- **python:** serve the victory, vote and spaceship reads(flabbert)
- **python:** clear the dead info reads outside WorldBuilder (tail)(flabbert)
- **python:** clear the Revolution family's dead info reads(flabbert)
- **python:** re-point consumers off the dead GC.get<X>Info reads(flabbert)
- **python-surface:** guard the three unguarded CyPlot dereferences(flabbert)
- **python-surface:** publish CyReplayInfo, which Python constructs(flabbert)
- **screens:** dispatch input to lazily-registered and WorldBuilder screens(flabbert)
### Refactor

- **python-surface:** re-home the domain read, and delete the slot it duplicated(flabbert)
- **python-surface:** dissolve CyState/CyAct onto the per-type Cy wrappers(flabbert)


### All Changes

- Merge pull request [#502](https://github.com/stones2stars/S2S/issues/502) from Stones2Stars/fix/worldbuilder-input-dispatch-and-cy-rehome (flabbert)
- **python:** serve the victory, vote and spaceship reads (flabbert)
- **python:** clear the dead info reads outside WorldBuilder (tail) (flabbert)
- **python:** clear the Revolution family's dead info reads (flabbert)
- **python-surface:** re-home the domain read, and delete the slot it duplicated (flabbert)
- **python-surface:** guard the three unguarded CyPlot dereferences (flabbert)
- docs+tools: add the two Python checks these failures needed, record the rulings (flabbert)
- **python:** re-point consumers off the dead GC.get<X>Info reads (flabbert)
- **python-surface:** publish CyReplayInfo, which Python constructs (flabbert)
- **screens:** dispatch input to lazily-registered and WorldBuilder screens (flabbert)
- **python-surface:** dissolve CyState/CyAct onto the per-type Cy wrappers (flabbert)


## v1.BETA.389 - 2026-08-28

### Bug Fixes

- CyUnit.getNameNoDesc was declared, registered nowhere, and called 16 times(flabbert)


### All Changes

- log hunter ai, and attempt to fix hunters returning home too fast for healing (flabbert)
- fix: CyUnit.getNameNoDesc was declared, registered nowhere, and called 16 times (flabbert)


## v1.BETA.388 - 2026-08-27

### Bug Fixes

- wildlife besieged city plots -- canSiege named one animal player of three(flabbert)


### All Changes

- Merge pull request [#501](https://github.com/stones2stars/S2S/issues/501) from Stones2Stars/fix/367-emphasis-carries-the-food-hammer-ratio (flabbert)
- fix: wildlife besieged city plots -- canSiege named one animal player of three (flabbert)
- fix([#367](https://github.com/stones2stars/S2S/issues/367)): a 3x food head start made every emphasis unreachable (flabbert)


## v1.BETA.387 - 2026-08-27

### Bug Fixes

- every MIGHT promotion was inert under Size Matters -- the recalc rider named one family(flabbert)
### Docs

- correct the broker-bid finding -- the division is a no-op, not the mechanism(flabbert)


### All Changes

- fix: every MIGHT promotion was inert under Size Matters -- the recalc rider named one family (flabbert)
- docs: correct the broker-bid finding -- the division is a no-op, not the mechanism (flabbert)


## v1.BETA.386 - 2026-08-27

### Ai

- a unit count is a CAP, and a floor may only force a unit that can survive(flabbert)
### Bug Fixes

- the event payload is a tuple, and a bare NULL never becomes one(flabbert)
### Data

- the first research process is available from the start, not from Oral Tradition(flabbert)
### Docs

- the AI unit-count rulings, and the curator's own expiry(flabbert)
- plans/parked/ is out of the work-start reading sweep(flabbert)
- the binding burndown over-reports twice, and the receiver is the tell(flabbert)
- cut the python read census, keep the hazards and the rulings(flabbert)
- retire the grant apply-site census, keep every ruling it was carrying(flabbert)
- no spec or reference doc quotes the owner any more(flabbert)
- the specs state their rules; the quotes are gone from every spec and reference(flabbert)
- split the four multi-concept parts, and stop a hub lying about itself(flabbert)
- convert owner quotes into the rules they assert(flabbert)
- the C++ rules state themselves too(flabbert)
- paginate the six unreadable specs, and state rules instead of attributing them(flabbert)
### Tooling

- a ruling census, so an editorial pass cannot quietly drop a ruling(flabbert)


### All Changes

- docs: the AI unit-count rulings, and the curator's own expiry (flabbert)
- ai: a unit count is a CAP, and a floor may only force a unit that can survive (flabbert)
- python surface: publish the two mutations the random-event handlers needed (flabbert)
- fix: the event payload is a tuple, and a bare NULL never becomes one (flabbert)
- data: the first research process is available from the start, not from Oral Tradition (flabbert)
- docs: plans/parked/ is out of the work-start reading sweep (flabbert)
- docs: the binding burndown over-reports twice, and the receiver is the tell (flabbert)
- docs: cut the python read census, keep the hazards and the rulings (flabbert)
- docs: retire the grant apply-site census, keep every ruling it was carrying (flabbert)
- docs: no spec or reference doc quotes the owner any more (flabbert)
- docs: the specs state their rules; the quotes are gone from every spec and reference (flabbert)
- docs: split the four multi-concept parts, and stop a hub lying about itself (flabbert)
- docs: convert owner quotes into the rules they assert (flabbert)
- docs: the C++ rules state themselves too (flabbert)
- docs: paginate the six unreadable specs, and state rules instead of attributing them (flabbert)
- docs-gate: stop sending agents to a doc that was merged away (flabbert)
- tooling: a ruling census, so an editorial pass cannot quietly drop a ruling (flabbert)


## v1.BETA.385 - 2026-08-26

### Docs

- the unit rendering pipeline reference, and the doc-reading rule it cost(flabbert)


### All Changes

- Merge pull request [#500](https://github.com/stones2stars/S2S/issues/500) from Stones2Stars/fix/496-ai-idle-lock (flabbert)
- docs: the unit rendering pipeline reference, and the doc-reading rule it cost (flabbert)
- fix([#497](https://github.com/stones2stars/S2S/issues/497)): plot reset announces nothing, so water plots derive HAS_COAST (flabbert)
- fix([#496](https://github.com/stones2stars/S2S/issues/496)): a process may only ever stand alone, and idle behaves as no order (flabbert)


## v1.BETA.384 - 2026-08-23

### Bug Fixes

- the reader boundary reduces to an INT -- a float breaks the EXE's varargs(flabbert)


### All Changes

- fix: the reader boundary reduces to an INT -- a float breaks the EXE's varargs (flabbert)


## v1.BETA.383 - 2026-08-23

### Data

- **buildings:** the seven prehistoric dances enter the build queue(flabbert)
### Docs

- the Cy layer is the controller -- thin, but conversion happens there(flabbert)
- a rule carries no expiring reason(flabbert)
- the identity set is the FLOOR, not the ceiling -- the tree says so(flabbert)
- correct six statements the tree contradicts(flabbert)
- **json:** record why the SM revolt-protection plane is deliberately off(flabbert)
### Tooling

- the binding check is a BURNDOWN, not a bug list(flabbert)
- check that every Cy method Python calls is actually registered(flabbert)


### All Changes

- Merge pull request [#494](https://github.com/stones2stars/S2S/issues/494) from Stones2Stars/fix/493-clear-cy-collisions (flabbert)
- fix([#489](https://github.com/stones2stars/S2S/issues/489)): the reader boundary converts, and the wellbeing family clears (flabbert)
- fix([#493](https://github.com/stones2stars/S2S/issues/493)): clear twelve Cy collisions -- 108 call sites onto the coherent reads (flabbert)
- Merge pull request [#492](https://github.com/stones2stars/S2S/issues/492) from Stones2Stars/tooling/verify-python-bindings (flabbert)
- Merge pull request [#487](https://github.com/stones2stars/S2S/issues/487) from Stones2Stars/fix/485-process-conversion-percent-scaling (flabbert)
- Merge pull request [#484](https://github.com/stones2stars/S2S/issues/484) from Stones2Stars/docs/post-migration-doc-corrections (flabbert)
- Merge pull request [#483](https://github.com/stones2stars/S2S/issues/483) from Stones2Stars/fix/386-dance-buildings-normally-buildable (flabbert)
- docs: the Cy layer is the controller -- thin, but conversion happens there (flabbert)
- docs: a rule carries no expiring reason (flabbert)
- docs: the identity set is the FLOOR, not the ceiling -- the tree says so (flabbert)
- tooling: the binding check is a BURNDOWN, not a bug list (flabbert)
- tooling: check that every Cy method Python calls is actually registered (flabbert)
- fix([#485](https://github.com/stones2stars/S2S/issues/485),[#471](https://github.com/stones2stars/S2S/issues/471)): the process conversion percent was scaled at load (flabbert)
- docs: correct six statements the tree contradicts (flabbert)
- **buildings:** the seven prehistoric dances enter the build queue (flabbert)
- **json:** record why the SM revolt-protection plane is deliberately off (flabbert)


## v1.BETA.382 - 2026-08-23

### Bug Fixes

- the upgrade gate dropped the allowed cap when it stopped asking STATE_LISTED(flabbert)
- every great-person conversion was barred by the queue-offer verdict(flabbert)
- Size Matters now pivots on the unit type's own rank sum, not a flat 15(flabbert)
- an unclassified unit was divided into the combat floor by Size Matters(flabbert)
- every unit in the game had ONE hit point(flabbert)
- **ai:** the upgrade chain picked its winner with a die roll(flabbert)
### Spine

- combatResult says what the win COST, not just who won(flabbert)


### All Changes

- Merge pull request [#479](https://github.com/stones2stars/S2S/issues/479) from Stones2Stars/fix/475-close-widget-ordinal-and-unguarded-info-reads (flabbert)
- **ai:** the upgrade chain picked its winner with a die roll (flabbert)
- fix: the upgrade gate dropped the allowed cap when it stopped asking STATE_LISTED (flabbert)
- fix: every great-person conversion was barred by the queue-offer verdict (flabbert)
- fix: Size Matters now pivots on the unit type's own rank sum, not a flat 15 (flabbert)
- fix: an unclassified unit was divided into the combat floor by Size Matters (flabbert)
- docs([#478](https://github.com/stones2stars/S2S/issues/478)): record that HP scales strength, so maxHP reached combat itself (flabbert)
- fix: every unit in the game had ONE hit point (flabbert)
- spine: combatResult says what the win COST, not just who won (flabbert)
- fix([#475](https://github.com/stones2stars/S2S/issues/475)): one unrouted registry took three option tabs and their exits (flabbert)
- docs([#475](https://github.com/stones2stars/S2S/issues/475)): a dead member of a core enum is an ABI obligation, not dead code (flabbert)
- fix([#475](https://github.com/stones2stars/S2S/issues/475)): one deleted enum member turned off every close button (flabbert)


## v1.BETA.381 - 2026-08-22



### All Changes

- Merge pull request [#474](https://github.com/stones2stars/S2S/issues/474) from Stones2Stars/fix/472-might-promotion-strength (flabbert)
- fix([#472](https://github.com/stones2stars/S2S/issues/472)): Might deposited its strength into a family nothing reads (flabbert)
- Merge pull request [#473](https://github.com/stones2stars/S2S/issues/473) from Stones2Stars/fix/471-process-conversion-scale (flabbert)
- fix([#471](https://github.com/stones2stars/S2S/issues/471)): a process paid FIFTY times the hammers instead of half (flabbert)


## v1.BETA.380 - 2026-08-22

### Bug Fixes

- register the 53 CyCity reads gameplay python actually calls(flabbert)
- the popup Continue button dies on an unregistered CyCity read(flabbert)


### All Changes

- Merge pull request [#470](https://github.com/stones2stars/S2S/issues/470) from Stones2Stars/fix/469-linux-ui-and-founding-crash (flabbert)
- Merge pull request [#468](https://github.com/stones2stars/S2S/issues/468) from Stones2Stars/fix/cycity-python-bindings (flabbert)
- fix([#469](https://github.com/stones2stars/S2S/issues/469)): the empty options menu, the dead clicks, and the founding crash (flabbert)
- fix: register the 53 CyCity reads gameplay python actually calls (flabbert)
- fix: the popup Continue button dies on an unregistered CyCity read (flabbert)


## v1.BETA.379 - 2026-08-22

### Bug Fixes

- a conditioned free promotion is dropped whole, so it reaches nobody(flabbert)
### Docs

- the community playtest is a verification channel, not a blocked PR(flabbert)


### All Changes

- Merge pull request [#467](https://github.com/stones2stars/S2S/issues/467) from Stones2Stars/fix/conditioned-free-promotions (flabbert)
- docs: the community playtest is a verification channel, not a blocked PR (flabbert)
- fix: a conditioned free promotion is dropped whole, so it reaches nobody (flabbert)


## v1.BETA.378 - 2026-08-22

### Docs

- retire the changelog-rides-the-commit convention(flabbert)
- record what the graphics/FPK investigation actually measured(flabbert)
### Performance Improvements

- stop rebuilding the trade-route network on every building, mid-turn(flabbert)


### All Changes

- docs: retire the changelog-rides-the-commit convention (flabbert)
- Merge pull request [#466](https://github.com/stones2stars/S2S/issues/466) from Stones2Stars/fix/465-settled-specialist-experience (flabbert)
- Merge branch 'main' into fix/465-settled-specialist-experience (flabbert)
- Merge pull request [#463](https://github.com/stones2stars/S2S/issues/463) from Stones2Stars/fix/trade-route-rebuild-cadence (flabbert)
- fix([#465](https://github.com/stones2stars/S2S/issues/465)): a specialist is a specialist -- free or assigned, it provides (flabbert)
- Merge branch 'main' into fix/trade-route-rebuild-cadence (flabbert)
- perf: stop rebuilding the trade-route network on every building, mid-turn (flabbert)
- docs: record what the graphics/FPK investigation actually measured (flabbert)


## v1.BETA.377 - 2026-08-22

### Bug Fixes

- a calculated starting unit must be one the player could ever be offered(flabbert)
### Docs

- record what actually breaks the SVN push, and park the build/commit split(flabbert)


### All Changes

- Merge pull request [#464](https://github.com/stones2stars/S2S/issues/464) from Stones2Stars/fix/start-units-respect-offerability (flabbert)
- fix: a calculated starting unit must be one the player could ever be offered (flabbert)
- docs: record what actually breaks the SVN push, and park the build/commit split (flabbert)


## v1.BETA.376 - 2026-08-22

### AGENTS

- do not build unless hunting bugs (owner ruling, twice given)(flabbert)
### Balance

- **buildings:** drop the iLevelPrereq=12 gate on the 6 MA_* academies (owner ruling 2026-06-24)(flabbert)
### Bug Fixes

- the SVN deploy pushes in bounded batches, not one whole-release transaction(flabbert)
- a 64-bit value must never reach the EXE's varargs getText(flabbert)
- the construct gate asks the HOLDER, and an ungettable target greys(flabbert)
- the construct repertoire is read as authored -- the object entry form(flabbert)
- an absent territory tag means ALLOWED -- the curator inverted the default(flabbert)
- the cached descriptions are heap-owned, so an issued pointer cannot move(flabbert)
- the description cache is a deque -- issued pointers must not move(flabbert)
- the description cache dangles every pointer it ever handed the EXE(flabbert)
- drain the third ring's override -- the entry was missing its m_ prefix(flabbert)
- **cascade:** readJson -- obsoletedBy is a target-side availability EDGE, not a modifier family(flabbert)
- **cascade:** the TECH_GAME_START start node must BE a CvJsonTechInfo (load crash)(flabbert)
- **cascade:** InfoRepo singletons duplicated per unity TU — the mapped=0 root cause(flabbert)
- **cascade:** gate the getter shadow on isFinalInitialized — the load path recomputes every city's rates repeatedly and dragged map loading once the repos went live; the instrument is about real consumer calls in a running game(flabbert)
- **cascade:** enabler shadow tails — obsolete builds, PALACE promos, event-only promo mirror(flabbert)
- **cascade:** the facts FIXPOINT + honest shadow scoping (canBuild/canAcquirePromotion)(flabbert)
- **cascade:** the JSON map ran PRE-MENU — every post-menu type's FK edges silently dropped (canMaintain empty frontier)(flabbert)
- **cascade:** the shadow oracle flags — bIgnoreCost=true disabled the spawnOnly semantic (owner pushback verified; no ruling was needed)(flabbert)
- **cascade:** city-scope eval contexts never set ctx.plot — bare HAS_COAST / HAS_FRESHWATER failed everywhere (owner's call)(flabbert)
- **cascade:** two parity finds — NPC shadow pollution + the project allowed-cap(flabbert)
- **cascade:** anti-memo-skew — the shadow sweep clears the turn memos first(flabbert)
- **commerce:** getCommerceRateTimes100 recompute-on-read (deterministic; no stale realized100)(flabbert)
- **commerce:** getBuildingCommerceModifier recompute-on-read (deterministic; no stale modBuilding)(flabbert)
- **curate:** StateReligionCommerces as a clean marker (identity.stateReligionCommerce), not a per-building flat(flabbert)
- **curate:** CommerceChangeDoubleTime as a clean marker (identity.commerceDoubleTime), not a +base flat(flabbert)
- **curator:** EnabledCivilizationTypes is an NPC whitelist (identity), not a requires gate(flabbert)
- **curator:** mark PrereqAmountBuildings atoms as scaling (count grows per SELF instance)(flabbert)
- **curator:** allowed cap -- bNoLimit suppresses only the PLAYER cap; world/team always apply(flabbert)
- **curators:** delete dead curate_pocos.py — every POCO entity now has a proper curator(flabbert)
- **curators:** purge AND-of-ORs from emission; any = || nested under all(flabbert)
- **engine:** build-order-independent bonus/vicinity building yield (#vicinity-build-order)(flabbert)
- **freeSpecialists:** improvement free-specialists are per-improved-plot, not presence(flabbert)
- **jsoninfo:** C1001 ICE in CvJsonModifiers.h -- picojson::object is a typedef, not a class(flabbert)
- **jsonload:** two-pass JSON load so intra-category forward FKs resolve(flabbert)
- **specialists:** rebuild curate_specialist from spec — intrinsic health/happiness ÷100(flabbert)
- **state:** isCity marks the city OWN centre plot, not any city plot in the workable radius(flabbert)
- **streamline:** getSpecialist{Commerce,YieldTotal} recompute-on-read + skip stale save-read(flabbert)
- **substrate:** revert the changeBuildingCount epoch bump — measured 5x regression (pctStack 6.5k->38.5k calls/208s)(flabbert)
- **substrate:** the [SLOT] shadow was tautological — drop the turn-roll self-heal in the shadow phase(flabbert)
### Cascade

- vicinity — active building `provides` ⇒ in-vicinity (computed, not hasVicinityBonus)(flabbert)
- DRY single-implementation — split modifier + enabler into static-class calculators; compute active-building(flabbert)
- **capabilities:** flip wave [#2](https://github.com/stones2stars/S2S/issues/2) — commerce sliders + hasLanguage, flip-with-net(flabbert)
- **capabilities:** ONE union — the enabler kernel's duplicate folded into CascadeCapabilities(flabbert)
- **enabler:** self-containment (read own JSON flags) + fix dead spawnOnly/unlimitedException parse(flabbert)
- **facts:** the standing per-city FACTS CACHE — the memo's pre-cut caveat closed, one pattern everywhere(flabbert)
- **getter-shadow:** the getter-contract instrumentation for the modifier pair(flabbert)
- **grants:** increment 3a — the tech first-discover DOMAIN trigger(flabbert)
- **grants:** increment 3b — religion-founded + civic-adopted DOMAIN triggers(flabbert)
- **grants:** increment 2a — capture bool + scoped-pulse grants in readJson(flabbert)
- **grants:** increment 3c — the game-start player-init trigger(flabbert)
- **grants:** the grants machine — slice-1 consumer (resolution + [GRANTS] shadow)(flabbert)
- **grants:** increment 2b — capture the structured repeatable entries(flabbert)
- **index:** the COMPILED DEPOSIT INDEX — load-time strings→ints; modifier calc ~25s → <1s/turn(flabbert)
- **modifier:** port the last 2 percent-stack sources + fix minPosThreshold (vs StoneBase)(flabbert)
- **perf:** [MODIFIER/perf] per-turn call counters + stopwatch accumulators on the hot compute surfaces (owner 2026-07-02: chase the needless repeat calcs before parity) — facts/yieldRate/pctStack/commerceRate/condEval counts + PerfAccumTimer ms, flushed each turn(flabbert)
- **property:** 6/7 EXACT — the plot-half unit diffusion + per-scaled building sources + a curator data-loss fix(flabbert)
- **property:** the PROPERTY channel opened — per-city sourced numbers + the first attributable net(flabbert)
- **readJson:** re-point building info to migrated JSON locations + classify new keys(flabbert)
- **scalars:** tradeRoutes opened + attributed — cityExtra EXACT, the player remainder is the vote class(flabbert)
- **scalars:** defense + maintenance FULLY ATTRIBUTED — two more drifted legacy accumulators convicted(flabbert)
- **scalars:** GP-rate CLOSED — the empire-scope building deposits walk the whole player (exact 3/3)(flabbert)
- **scalars:** maintenance FULLY ATTRIBUTED — the legacy area accumulator is phantom drift(flabbert)
- **scalars:** gpMod SR+GA terms + the player-wide maintenance walk — gpMod EXACT at P0(flabbert)
- **scalars:** buildRate opened — 4/5 EXACT on first contact(flabbert)
- **scalars:** buildRate CLOSED EXACT — the keyed walk was a flat-unit matcher on percent deposits(flabbert)
- **scalars:** buildRate keyed walk back on the compiled index — sumKeyed4U (explicit unit segment)(flabbert)
- **scalars:** increment F — the city scalar slots on the substrate (flips gated on the played-turn proof)(flabbert)
- **scalars:** hook map PROVEN (self-heal-off, diverging=0) + the perf census extension + gameId(flabbert)
- **scalars:** FOUR GETTER FLIPS — gpBase/gpMod/defense/maintenance run on the slots(flabbert)
- **scalars:** GP-rate / defense / maintenance channels opened — defense + gpBase EXACT on first contact(flabbert)
- **scalars:** flip REVERTED to legacy bodies + the scalar read/refresh instrumentation(flabbert)
- **shadow:** specialist sub-terms (specCasc/specLeg) on the rate diff — nail the accepted specialist-bucket diff per divergence, never assume it covers the whole delta (owner 2026-07-02)(flabbert)
- **shadow:** re-surface the dark load-time READJSON probe stats in the [MODIFIER/repo] census (probeFiles/probeEntities/dataDir) — distinguishes files-not-found vs post-map-clear vs duplicate-singleton for the mapped=0 finding(flabbert)
- **shadow:** [MODIFIER/repo] building-repo census emit — decisive on the repo-unmapped hypothesis (turn-2 dorm attribution: cascade dorms NOTHING, engine disables ~20%; tech repo proven live via the cap shadow, buildings on trial). Also documents the dark load-time READJSON burst (gPlayerLogLevel=0 at doPostLoadCaching).(flabbert)
- **shadow:** [MODIFIER/dorm] -- per-city dormancy ATTRIBUTION diagnostic(flabbert)
- **shadow:** the [SLOT] residue ATTRIBUTED — component-decomposed diffs + the per-plot accumulator probe(flabbert)
- **spine:** land the load-bearing [#430](https://github.com/stones2stars/S2S/issues/430) wiring (domain tags + readJson-at-load)(flabbert)
- **substrate:** increment A — the modifier scope ACCUMULATOR (yield plane) + the [SLOT] shadow(flabbert)
- **substrate:** increment B — the commerce plane rides the accumulator (C_RATE)(flabbert)
- **substrate:** plugin-number decomposition — the commerce packages stand alone (owner ruling)(flabbert)
- **substrate:** the worked-plot base PULLS the plot cache — worker churn costs the accumulator nothing(flabbert)
- **substrate:** religion/corp dirty hooks + the EAGER load-end cache warm-up (owner rulings)(flabbert)
- **substrate:** the rate slots converge onto CvDerivedCacheSet as a CvCity member(flabbert)
- **substrate:** PER-PLAYER epochs — sibling-city freshness + the invalidation storm killed in one mechanism(flabbert)
- **wellbeing:** the §2b channel PORTED to C++ — compute + [MODIFIER/wellbeing] shadow + on-demand verdicts(flabbert)
- **wellbeing:** hook the military-unit counter to ACCD_WB — the live-turn slot-freshness class(flabbert)
- **wellbeing:** MASKED ensure + the end-turn cadence ruling — the unit-automation regression fixed(flabbert)
- **wellbeing:** THE FLIP + DEC-unit-modifiers-on-top + the per-player rollup cache(flabbert)
- **wellbeing:** wbCompute perf attribution + pop/specialist WB dirty bits dropped (end-turn cadence)(flabbert)
- **wellbeing:** the ACCD_WB slot component — standing verdicts, hooked, shadow-netted(flabbert)
### Chore

- purge debug scratch from the tree -- hunt logs and WinDbg session artifacts(flabbert)
- delete the 2026-07-04 handover — transient relay, read and consumed(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) reset branch to docs + toolkit; clear generated JSONs for fresh re-pass(flabbert)
- config — gitignore, commit workflow, data-reader agent(flabbert)
- enforce read-the-docs gate (session-start read-first + PreToolUse deny)(flabbert)
- gitignore migration tooling build artifacts(flabbert)
- **gitignore:** guard against stray scratchpad path-as-filename junk(flabbert)
- **repo:** purge dead-validator + GameTracker references — StoneBase is the sole tool(flabbert)
- **validation:** purge dead .NET validator (validation/); StoneBase is the sole validator(flabbert)
### Curate

- **building:** split one-time <Properties> out of per-turn .city.flat(flabbert)
- **property:** emit properties.diffuse + changePropagation (keep spread)(flabbert)
### Curate_unit

- emit the two heal gaps (selfHealModifier + noSelfHeal)(flabbert)
### Curator

- commit regenerated info JSONs (de-pollute worktree)(flabbert)
- make complex traits a self-complete, independent set (base + CvInfoReplacements)(flabbert)
- **WIP:** movement -> identity.movementCost (resolver subsystem); HAS_ predicates(flabbert)
- **building:** model provides.bonuses (ExtraFreeBonuses) + spec(flabbert)
- **corp:** de-scale x100 *Produced yields/commerce to human JSON(flabbert)
- **coverage:** register the emit_sizematters SM tables in both handled-sets(flabbert)
### Cut

- **capabilities:** flip wave [#2](https://github.com/stones2stars/S2S/issues/2) stage B — commerce-flexible counters + hasLanguage latch GO(flabbert)
- **capabilities:** the counters GO, attempt 2 — named SKIPs + the network side effects (the save doc's way)(flabbert)
- **capabilities:** the counters GO — Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) LANDED (the disciplined way)(flabbert)
- **capabilities:** FLIP-WITH-NET — the 22 getters return the cascade; the counters stay one cycle as the diff net(flabbert)
- **capabilities:** Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) — 22 CvTeam capability getters FLIP to the cascade; 21 legacy counters DELETED(flabbert)
### Data

- [#428](https://github.com/stones2stars/S2S/issues/428) Feature [#21](https://github.com/stones2stars/S2S/issues/21) + art ui/world/sound restructure (PARTIAL) + modular-systems rulings(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Handicap re-curated to v3 (info [#2](https://github.com/stones2stars/S2S/issues/2))(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Era re-curated to v3 (info [#3](https://github.com/stones2stars/S2S/issues/3))(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Process re-curated to v3 (info [#4](https://github.com/stones2stars/S2S/issues/4))(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Victory re-curated to v3 (info [#5](https://github.com/stones2stars/S2S/issues/5))(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Vote re-curated to v3 (info [#6](https://github.com/stones2stars/S2S/issues/6))(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) CultureLevel re-curated to v3 (info [#7](https://github.com/stones2stars/S2S/issues/7))(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Hurry re-curated to v3 (info [#8](https://github.com/stones2stars/S2S/issues/8))(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) BonusClass re-curated to v3 (info [#9](https://github.com/stones2stars/S2S/issues/9))(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) CivicOption re-curated to v3 (info [#10](https://github.com/stones2stars/S2S/issues/10))(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Property re-curated to v3 (info [#11](https://github.com/stones2stars/S2S/issues/11), first pass)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Civilization re-curated to v3 (info [#12](https://github.com/stones2stars/S2S/issues/12)) — Tier A COMPLETE(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Tech curated to v3 (info [#13](https://github.com/stones2stars/S2S/issues/13)) — Tier B SPINE ROOT begins(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Tech bGlobal -> requires negative (owner ruling) — religion-uniqueness gate(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Civic curated to v3 (info [#14](https://github.com/stones2stars/S2S/issues/14)) — Tier B "first heavy"(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Religion curated to v3 (info [#15](https://github.com/stones2stars/S2S/issues/15))(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Corporation curated to v3 (info [#16](https://github.com/stones2stars/S2S/issues/16), FIRST PASS) — Religion-parallel(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Trait curated to v3 (info [#17](https://github.com/stones2stars/S2S/issues/17)) — Tier B COMPLETE; simple/complex split(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Bonus curated (info [#18](https://github.com/stones2stars/S2S/issues/18)) + Trait keep-on-source for bonus happiness(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Route [#19](https://github.com/stones2stars/S2S/issues/19) — curate routes to JSON cascade + rename registry(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Terrain [#20](https://github.com/stones2stars/S2S/issues/20) — curate terrains + deliveryguy/semantic-sense ownership principle(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Terrain [#20](https://github.com/stones2stars/S2S/issues/20) follow-up — river bonus + hills/peak yields + bare-predicate shorthand(flabbert)
- property operationalRange -> ai bucket; drop OCC wonder cap (owner rulings)(flabbert)
- drop dead/redundant curator emits (trap family, military* skills, palace dup)(flabbert)
- full curator regen — sync stale derived JSON (idempotent)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) palace-type buildings require disabled:IS_CAPITAL (9 gov-center buildings) — the player build gate the render exposed; engine forced capital-move bypasses. harness recognizes/renders the disabled requires-clause; data-model-spec + renames record it(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) BoolExpr/settler follow-up ([#7](https://github.com/stones2stars/S2S/issues/7)) — ConstructCondition/TrainCondition -> requires; NewCityFree+Palace -> founder grants.foundBuildings(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Unit [#34](https://github.com/stones2stars/S2S/issues/34) + SpecialUnit [#33](https://github.com/stones2stars/S2S/issues/33) — TIER E COMPLETE (2073 + 7)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Building [#32](https://github.com/stones2stars/S2S/issues/32) + SpecialBuilding [#31](https://github.com/stones2stars/S2S/issues/31) — THE MONSTER (5202 + 36)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) UnitCombat [#29](https://github.com/stones2stars/S2S/issues/29) — unit-combat-class (814); reuses Promotion's §5 vocabulary(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Promotion [#28](https://github.com/stones2stars/S2S/issues/28) — unit-plane stat source (1229); DEFINES the §5 unit-stat vocabulary(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) LeaderHead [#30](https://github.com/stones2stars/S2S/issues/30) — AI personality entity (~90 params -> the `ai` group); trait grants(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) PromotionLine [#27](https://github.com/stones2stars/S2S/issues/27) — grouping axis (buildUp object module, loadPrune); drop dead affliction line(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Build [#23](https://github.com/stones2stars/S2S/issues/23) — worker-action builds (produces FK section + requires.build; 7 outcome folders)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Improvement [#22](https://github.com/stones2stars/S2S/issues/22) — curate improvements (plot-leaf TARGET + placement requires.build)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) art restructure — align 11 bespoke curators to top-level ui/world/sound(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) GameSpeed re-curated to v3 (info [#1](https://github.com/stones2stars/S2S/issues/1))(flabbert)
- **bonus-network:** attributes.connectsTradeNetwork on the airport class (iAirlift > 0)(flabbert)
- **building:** attributes block + capabilities provide/hold + shrine/HQ FKs + defense fold (owner rulings)(flabbert)
- **building:** split bPower provides vs bPrereqPower requires; power/freshwater/population dormancy legs -> operate(flabbert)
- **capabilities:** Tier-0 curator package — canonical names + the canTrade/canTradeOn/canWorkOn blocks(flabbert)
- **dcm-range:** execute the FULL-REMOVAL ruling -- curators drop every DCM ranged-bombard field(flabbert)
- **enabler:** bonus edges are gate-view, never membership -- root derivation ignores BONUS_ sources; identity.source on bonuses(flabbert)
- **enabler:** zero instance cap joins the root node's never-generated sentinels (drops UNIT_BAND)(flabbert)
- **enabler:** TECH_GAME_START root is curator-derived — the no-inbound-edge rule, never hand-listed(flabbert)
- **era:** barbarian/goody world-gates -> bespoke worldGen block (owner ruling)(flabbert)
- **grants:** classification pass — re-home 6 mis-homed grants keys to their real blocks(flabbert)
- **improvement:** iAirBombDefense -> defense.plot.air.flat (owner ruling)(flabbert)
- **leaderhead:** strip all trait assignments (owner ruling) — remap post-migration(flabbert)
- **order:** per-category _order.json manifests restore legacy id order (curate_order.py)(flabbert)
- **project:** AnyonePrereqProject -> requires.build world-scope atom (owner ruling)(flabbert)
- **projects:** allowed:{world/team:N} caps — Gate-1 find (canCreate over-offered built world projects; the caps were parked in identity so the cascade allowed-check had no data). All 25 projects regenerated; the C++ project-count read landed in d1e7432c1.(flabbert)
- **promotion-chains:** store-invert PromotionPrereq(Or) onto the prereq's enables.promotions(flabbert)
- **promotion-chains:** the AND-half -- requires.build retention + the poco edge/requires opt-ins(flabbert)
- **property:** regen with the multi-source merge fix — the property channel is 7/7 EXACT(flabbert)
- **property-pulses:** spatial property sources -> grants.repeatable (owner ruling)(flabbert)
- **unit:** mark iCargo handled in coverage set (accounting fix, no data change)(flabbert)
- **wellbeing:** two curator semantic fixes — parameterized STATE_RELIGION + unit-form perPopulation(flabbert)
- **wellbeing:** the bonus x-count hypothesis FALSIFIED — presence semantics confirmed and documented(flabbert)
### Diag

- a caught exception is an OPEN defect and a Linux crash risk, not noise(flabbert)
- [UNT/action] names WHICH gate refused the outcome mission(flabbert)
- the caught dump captures the memory it faulted on(flabbert)
- [UNT/action] carries the unit TYPE -- a foundOn=0 is unreadable without it(flabbert)
- [UNT/action] -- why an outcome mission is absent from the button row(flabbert)
- a caught access violation leaves a stack behind -- CaughtDump-*.dmp(flabbert)
### Docs

- consolidate all docs under /docs (dev/players/modders/indexes/crap) + [#430](https://github.com/stones2stars/S2S/issues/430) event-spine spec + de-poison(flabbert)
- the obsolescence fate's cadence -- the fate is common, the placement is not(flabbert)
- an overview primer -- one read to get the whole engine map(flabbert)
- one path per mutation; the Cy* cut is half done, not uniform(flabbert)
- the index was still preaching the retired protocol(flabbert)
- one file per concept; nuke the inert water-sight capability(flabbert)
- why the route-yield term stays out of the AI valuation(flabbert)
- the AI evaluates a route on MOVE SPEED, not on its per-improvement yield(flabbert)
- the plot package's parts are SEGMENTS; stop restating universal-yield(flabbert)
- record the plot-yield plane cut and the nature-twin shape(flabbert)
- yield COMPUTE is cascade responsibility, not only yield storage(flabbert)
- correct the per-config clean-rebuild wall clock(flabbert)
- record the culture overflow, its silence, and the owner-stated consequence(flabbert)
- lock the coherent-surface blueprint for sane infos(flabbert)
- define the sane-info target shape (make the infos sane, step 1)(flabbert)
- consolidate to current truth for the cascade-rebuild clean slate(flabbert)
- the JsonInfo stub census (the hidden-debt inventory) + the day's spec/reference updates(flabbert)
- handicap/difficulty reference(flabbert)
- unified Civilopedia — game-side plan (clean single-source content + loading)(flabbert)
- reciprocal sibling link — Despair Index intro now links to Realism Index(flabbert)
- add Realism Index [#7](https://github.com/stones2stars/S2S/issues/7) — The Net Present Value of the Cosmos(flabbert)
- correct Realism Index [#7](https://github.com/stones2stars/S2S/issues/7) — space has a preparation step(flabbert)
- state current truth only -- strip dated rulings, session logs, supersession trails; reference/ joins the session-start gate(flabbert)
- the one known-benign caught exception, characterized(flabbert)
- evaluate item 3 -- keep external-tools, drop the rest(flabbert)
- roadmap update (model locked + reshape done) + handover for the movement/range shadow phase(flabbert)
- publish index updates — Despair [#9](https://github.com/stones2stars/S2S/issues/9), Realism [#7](https://github.com/stones2stars/S2S/issues/7)-8, new Complexity Index(flabbert)
- publish DESPAIR_INDEX [#6](https://github.com/stones2stars/S2S/issues/6) "Strength by Committee" to main(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) enabler/disabler cascade spec — v0.3 baseline (availability model)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-15 evening) — Tier A complete(flabbert)
- commit rebuilt dev-doc set + json-migration structure on the branch(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) document the SELF vocabulary token properly (owner-approved)(flabbert)
- promote freshymcfresh to docs/, drop oldymcsad(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-15 night) — Tier B COMPLETE + module inclusion confirmed(flabbert)
- sync rebuilt dev-doc structure to main (docs-only)(flabbert)
- drop the stale STATUS.md session tracker(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) vicinity=city/area=continent fix + handover/resume process gates(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) restore previous handover — we don't edit prior handovers(flabbert)
- fix the decisions-ledger + external-tools broken links(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) rename registry — add Bonus [#18](https://github.com/stones2stars/S2S/issues/18) section + Trait BonusHappiness row(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-16) — Bonus [#18](https://github.com/stones2stars/S2S/issues/18) DONE, next Route [#19](https://github.com/stones2stars/S2S/issues/19)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) handover — sharpen the flip-flop lesson (ascertain facts, not appease)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-16 PM) — Feature [#21](https://github.com/stones2stars/S2S/issues/21) done; finish art ui/world/sound restructure next(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) finish art-shape reconciliation + correct the handover-mutability rule(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-16 evening) — Improvement [#22](https://github.com/stones2stars/S2S/issues/22) + art restructure done; next = Build [#23](https://github.com/stones2stars/S2S/issues/23)(flabbert)
- name the indexes as the canonical docs-to-main example(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) rename handover -evening -> -3 (numbered same-day handovers)(flabbert)
- re-home genuine local-memory tidbits into the repo (memory cleanup)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-16 [#4](https://github.com/stones2stars/S2S/issues/4)) — Build [#23](https://github.com/stones2stars/S2S/issues/23) + PromotionLine [#27](https://github.com/stones2stars/S2S/issues/27) + LeaderHead [#30](https://github.com/stones2stars/S2S/issues/30) done; next = Promotion [#28](https://github.com/stones2stars/S2S/issues/28) + UnitCombat [#29](https://github.com/stones2stars/S2S/issues/29)(flabbert)
- tighten boost-situation.md + ai-architecture-north-star.md wording(flabbert)
- sharpen decisions ledger to pure-consequence; tighten doc->main rule(flabbert)
- link boost-situation.md to the consolidation ticket ([#442](https://github.com/stones2stars/S2S/issues/442))(flabbert)
- purge parity-not-a-goal; fix contradictions; drop dead links; delete conversion file(flabbert)
- remove the superseded old-docs/ set (content rebuilt into docs/)(flabbert)
- correct the engine.py --write 'clobber' framing -> recoverable (idempotent regen)(flabbert)
- analyze the Boost 1.32/1.55 dual-version situation (awareness, not consolidation)(flabbert)
- known-discrepancies dispositions — replaced (UI layer) + location (decompose)(flabbert)
- correct A2 diagnosis -- special-building-waiver DISPROVEN, cause not pinned(flabbert)
- A2 cluster diagnosis (in-city building-prereq waiver mismatch + national wonders)(flabbert)
- cascade known-discrepancies list (shadow vs live, owner 2026-06-18)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-16 [#5](https://github.com/stones2stars/S2S/issues/5)) — Promotion [#28](https://github.com/stones2stars/S2S/issues/28) + UnitCombat [#29](https://github.com/stones2stars/S2S/issues/29) DONE (the unit plane); Tier D complete; next = the monsters (Building/Unit) + Phase F(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) handover cadence — write only at context-compaction risk, not every session(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Tier-G scope verified — event system -> [#425](https://github.com/stones2stars/S2S/issues/425) rework; corrected guesses; spawn=barb/animal; goody defs vs handicap selection(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Tier-G — defer CvOutcome to [#430](https://github.com/stones2stars/S2S/issues/430) (it's the gating half of a misnamed two-part system, not a result); MapCategory/World = pregame config(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) Phase F reframed light/iterative — enabler/requires audit confirms structure sound; 2 known findings carried into [#430](https://github.com/stones2stars/S2S/issues/430) wiring(flabbert)
- §14 H state-maintainer demolition checklist + hard-switch scope rulings (2026-06-18)(flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) implementation plan + consolidated tally spec — the root system (readJson + substrate + tally/modifier/enabler), shadow-logging dev strategy, load seam + demolition map(flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) build principles — mod fits the new structure (not reverse); from scratch, avoid existing engine code, picojson (proven via CvHttpServer); readJson is a fresh reader; preserve saves + how-game-works(flabbert)
- data-model-spec — consolidated canonical object/vocabulary reference (the [#430](https://github.com/stones2stars/S2S/issues/430) prototype interface + modder-docs foundation); readJson is a consumer of the shape, not a producer(flabbert)
- modder how-to for running the XML validator to find XML errors(flabbert)
- reference sweep + new docs/README map (freshymcfresh -> docs cleanup)(flabbert)
- cascade rulings 2026-06-18 — notConstructible/autoBuild, property-effect, building-group(flabbert)
- enable markdown linting + sync dev/modder/player docs(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428)/[#430](https://github.com/stones2stars/S2S/issues/430) session handover (2026-06-16 [#7](https://github.com/stones2stars/S2S/issues/7)) — implementation phase begun (architecture locked, readJson harness live, top-level taxonomy settled, 5 genuine holes isolated). + harness render fix (unpack existedFor {min})(flabbert)
- de-poison banners — [#195](https://github.com/stones2stars/S2S/issues/195) (superseded going forward, shipped work stands) + declarative-info-loading ([#196](https://github.com/stones2stars/S2S/issues/196) goal superseded by readJson; mechanism still current)(flabbert)
- consolidate all documentation under /docs (dev / players / modders / indexes / crap)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) handoff — mark the combat-calculator despair entry DEFERRED (needs early-session-transcript archaeology; predates the git routines)(flabbert)
- move old docs (dev, modders) to oldymcsad(flabbert)
- **agents:** regen_project.py is BROKEN — the one-time rename migration can't regen the IDE project(flabbert)
- **agents:** the per-session agentstart.bat kill/rebuild/start permission ruling (owner 2026-07-02)(flabbert)
- **architecture:** lift the architecture category(flabbert)
- **cache:** event->cache routing is DERIVED from the deposit data — hand-wired hook masks are interim(flabbert)
- **cache:** the target end-state — flags all turn, ONE unified dependency-ordered rebuild at turn end(flabbert)
- **cache:** the turn-boundary principle's caching consequence — hooks shrink when the AI queue-parity rework lands(flabbert)
- **calc-map:** free-specialist AMOUNT model complete (parity reached)(flabbert)
- **calc-map:** free-spec OUTPUT is parity work — ASSIGNMENT outside, OUTPUT in scope(flabbert)
- **calc-map:** correct §2 free-spec OUTPUT — it's the AI half, OUT OF SCOPE (not a /state emit)(flabbert)
- **calc-map:** de-misframe specialist ASSIGNMENT-vs-OUTPUT — it's the foundational pollution guardrail, not a new ruling(flabbert)
- **calc-map:** free-spec amount at full parity (area-scope + pure-traits gating)(flabbert)
- **calc-map:** §2 free-spec OUTPUT typing ruling — read engine-resolved per-type from /state(flabbert)
- **calc-map:** specialist perSpecialist is empire-wide incl buildings (owner ruling)(flabbert)
- **calc-map:** §1.5 reflects committed streamline (recompute-on-read getters + skip-read)(flabbert)
- **calc-map:** specialist yield+commerce streamline DONE (uniform deterministic recompute)(flabbert)
- **calc-map:** specialist commerce pct multiplicative + engine stale-cache finding(flabbert)
- **calc-map:** §1.5 specialist streamline VERIFIED LIVE (deployed; commerce + yield parity clean)(flabbert)
- **calc-map:** full specialist-commerce-pct mechanism (2 writers, stale, balance-cruft)(flabbert)
- **capabilities:** the flip-attempt revert record — offline parity is NOT sufficient for network-feeding getters(flabbert)
- **capabilities:** Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) LANDED record(flabbert)
- **capabilities:** Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) COMPLETE — the recorded proof(flabbert)
- **capabilities:** flip wave [#2](https://github.com/stones2stars/S2S/issues/2) stage-B proof recorded — load whole through the skips, gates at baseline(flabbert)
- **capabilities:** the Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) record(flabbert)
- **cascade:** machine-status table -- modifier + enabler are BUILT + PORTED(flabbert)
- **cascade:** the plotcalc hunt closed — basePlot convicted+fixed (candidate cache), anti-memo-skew documented, next levers named(flabbert)
- **cascade:** de-drift specs + capture the one-way StoneBase-follows-spec discipline(flabbert)
- **cascade:** parity-chase notes — 5 gates clean, 3 open finds captured (blank-who emit bug, spawnOnly-vs-trainable-animals model question, the canMaintain processes trace)(flabbert)
- **cascade:** chase notes (d) queue-exclude verification (e) plot-ctx class cleared(flabbert)
- **cascade:** canConstruct + canTrain AT PARITY (0 diverging) — the oracle-flag fix closed the bulk(flabbert)
- **cascade:** canMaintain semantics captured — only-latest is a CODE rule in legacy (no data edges); two chases named(flabbert)
- **cascade:** Gate-2 enabler-plane parity REACHED — the terminal chase record(flabbert)
- **cascade:** the shadow-perf hunt state — census findings, memo wins, basePlot as the next stopwatch target (deposit index demoted as the lever)(flabbert)
- **cascade:** DEC-data-first -- data migration is never deferred(flabbert)
- **cascade:** consolidate the corrected data model -- real indexed structs on the infos(flabbert)
- **cascade:** the proper home is per-derived appended fields on the SPECIFIC infos, not a side-table(flabbert)
- **cascade:** modifier-machine build plan (the spine for porting StoneBase Calc)(flabbert)
- **cascade:** the cascade NEVER reads legacy computed/active outputs as input (pollution)(flabbert)
- **cascade:** rebuild cascade-engine-430 to post-purge truth; purge stale shadow/diagnostic refs(flabbert)
- **cascade:** add readJson build plan; per-machine shadow source + tally-as-parallel(flabbert)
- **cascade:** handover + next-phase direction (port-all-then-compare; parity=attribution; wire the blocks)(flabbert)
- **cascade:** update [#430](https://github.com/stones2stars/S2S/issues/430) status (tally+readJson built) + capture the mapping/cutover model(flabbert)
- **cascade:** the scope-packages rebuild design + the founding-design corrections + the docs gate(flabbert)
- **cascade:** scope-packages design corrected — per-position package isolation + the four-provider law(flabbert)
- **cascade:** enabler is a CO-REQUISITE with the modifier, built early (owner 2026-06-30)(flabbert)
- **cascade:** two homes (defs on infos, accumulated state on instances) + the scope-spine foundational gap(flabbert)
- **cascade:** scope-packages sharpened from the FULL spec read(flabbert)
- **corp descale:** catalog *Produced as a x100 heuristic blind-spot field(flabbert)
- **curator:** record TECH_DUMMY's role — the event-grant parking node, deliberately out of the tree(flabbert)
- **curators:** reduce the old->new map to the curators (drop infotype/renames)(flabbert)
- **cutover:** two BINDING serialized-member-cut rules from the counter-cut revert(flabbert)
- **cutover:** flip attempt [#1](https://github.com/stones2stars/S2S/issues/1) findings — the §1 accumulator substrate is the pre-flip increment(flabbert)
- **cutover:** the retro finding — the top-down deposit design was lost during drycalc+implementation(flabbert)
- **cutover:** the [#430](https://github.com/stones2stars/S2S/issues/430) cutover roadmap + the next-session code-cut-map directive(flabbert)
- **decisions:** DEC-unit-modifiers-on-top scope tightened — 'full stop', legacy storms enumerated(flabbert)
- **despair:** [#8](https://github.com/stones2stars/S2S/issues/8) The Lumber Mill That Remembers When It Was Born (70 cp)(flabbert)
- **despair:** [#9](https://github.com/stones2stars/S2S/issues/9) — Education Secedes From the Union (61 cp)(flabbert)
- **enabler:** drop the dead education-special-case framing from the band note(flabbert)
- **enabler:** make the CONDITIONAL-FREE generate tree explicit (§1)(flabbert)
- **enabler:** kill the dead "more permissive / no ownership" vicinity text(flabbert)
- **enabler:** record the per-domain ENABLE-SIDE-FIRST stage plan(flabbert)
- **http-endpoints:** tighten the no-pollution rule — only trade-route yield is a live calc input(flabbert)
- **migration:** the remaining curator/JSON data worklist (DEC-data-first)(flabbert)
- **migration:** mark the DECISION-NEEDED data tier CLEARED (DEC-data-first complete)(flabbert)
- **missions:** map the CvOutcome subsystem + correct the grants-pass follow-ups(flabbert)
- **missions:** the real reason missions are out of [#430](https://github.com/stones2stars/S2S/issues/430) -- a ground-up rework(flabbert)
- **missions:** outcome model NOT ported — missions/events are clean post-migration passes(flabbert)
- **modifier:** §2b — the stored-accumulator DRIFT class (owner ruling + round-18 measurements)(flabbert)
- **modifier:** §2a the realized RATE model — BASE vs after-percentages, and the percent smash(flabbert)
- **modifier:** canonical trait-option resolution (complex/developing/pure)(flabbert)
- **modifier:** correct trait-resolution — engine does NOT auto-develop; PURE_TRAITS gate implemented(flabbert)
- **modifier:** mark the calc PORT complete (§5.1c done)(flabbert)
- **parked:** the save-safety constraint — eager load-end build is the snapshot model's correctness prerequisite(flabbert)
- **parked:** the governing principle — AI decision inputs are turn-boundary state, never mid-processing mutations(flabbert)
- **parked:** the target processing model — snapshot-then-recalc; the cache becomes the fairness mechanism(flabbert)
- **parked:** AI build-queue parity — kill the AI's RTS-style live production choice (owner rulings)(flabbert)
- **plans:** triage + lift the parked backlog (19 kept, 4 dropped)(flabbert)
- **plans:** assemble the structural-cleanup bulldozer reference(flabbert)
- **property:** locked spec for the property source-data migration(flabbert)
- **property:** lock increment-4 translator design (BoolExpr/IntExpr)(flabbert)
- **readjson:** freeze the C++ harness; render moves to StoneBase /render(flabbert)
- **reference:** lift the engine reference (condensed from 11 oldymcsad docs)(flabbert)
- **reference:** lift the observability category (28 docs -> 5 condensed refs)(flabbert)
- **ruling:** NPC build-lockdown loss is ACCEPTED for the enabler flip — post-migration re-solve(flabbert)
- **rulings:** the 2026-07-02 walkthrough rulings + the code-cut-map audit artifact(flabbert)
- **save:** the stale-tag truth — removal is NOT soft; named SKIP + savemigration.txt is the way(flabbert)
- **spec:** purge AND-of-ORs; any=|| / all=&& canonical, routed through BoolExpr(flabbert)
- **specs:** land the unit-classification model; keep specs current(flabbert)
- **specs:** correct the condition combinator semantics to match the engine(flabbert)
- **specs:** parity is the only bar; logging = what-to-log; event-spine its own spec(flabbert)
- **specs:** lift the curators into their own transient spec area(flabbert)
- **specs:** disables/dormancy resolved, predicate IS_/HAS_, CREST purged, spy/outlaw(flabbert)
- **specs:** cold-read polish -- the minor defects(flabbert)
- **specs:** predicate/band clarifications + remaining cold-read fixes(flabbert)
- **specs:** cold-read fixes (any-collision callouts, cross-refs, stale content)(flabbert)
- **specs:** verify + fill the spec gaps from the old cascade docs(flabbert)
- **specs:** cold-read verification fixes + validation spec(flabbert)
- **specs:** sibling glossaries (tags/state/capabilities); rename logging(flabbert)
- **specs:** http-endpoints spec; cargo/predicate model updates(flabbert)
- **state-repositories:** formalize the standardized CvDerivedCache component (deferred to shadow/migration)(flabbert)
- **state-repositories:** building commerce + yield caches now on the recompute-only pattern(flabbert)
- **substrate:** increment D — the ACCD_WB slot landed; flip gated on the played-turn freshness proof(flabbert)
- **substrate:** increment E — the scalar channels opened + fully attributed(flabbert)
- **substrate:** increment E current — properties 7/7, tradeRoutes attributed, buildRate the one open city channel(flabbert)
- **substrate:** increment D — the wellbeing channel ported (calculator-first, measured residue)(flabbert)
- **substrate:** increment A VERIFIED — [SLOT] 66/0 on purely hook-maintained state through a real turn(flabbert)
- **substrate:** increment C LANDED — the record: the road, the measured steady state, the named follow-ups(flabbert)
- **validation:** tighten parity-completeness ruling — close the "change legacy" loophole(flabbert)
- **validation:** parity is the completeness test; streamline-legacy-then-parity-then-balance (owner ruling 2026-06-28)(flabbert)
- **validation:** in-DLL shadow has direct access -- pollution guardrail is DISCIPLINE there, be super-pedantic(flabbert)
### Engine

- **cache:** CvDerivedCache BUILT — the standardized component, plot-yield cache migrated as exemplar(flabbert)
### Eventspine

- **F0:** caches emit [CASCADE] rebuilt when recomputed(flabbert)
- **F0:** [CASCADE] invalidate carries the empire (owner,id)(flabbert)
- **F0:** R3 into its own file + [CASCADE] invalidate observability(flabbert)
- **F0:** build the cache-invalidation consumer (R3), staged + verified(flabbert)
- **logging:** consolidate all DOMAIN events onto the registered [SPINE] render path(flabbert)
- **reseed:** complete the read-driven load reseed emit surface(flabbert)
### Features

- **buildable:** provides.bonuses + noInstanceLimit + IS_GOVERNMENT_CENTER + oracle; regen(flabbert)
- **cascade:** modifier 1b -- percent-stack sub-term attribution (divergences localized)(flabbert)
- **cascade:** map JSON onto game objects via an ABI-safe side-table(flabbert)
- **cascade:** CvCascadeData -- the JSON-mapped cascade members on every game object(flabbert)
- **cascade:** vicinity ownership tiers + /state/plots radius membership + SpecialBuilding cap curation(flabbert)
- **cascade:** readJson increment 5 -- grants (generic) + provides + full-coverage census(flabbert)
- **cascade:** readJson increment 4 -- enables-family edges + allowed caps(flabbert)
- **cascade:** readJson increment 3 -- modifier-family deposit-address parse(flabbert)
- **cascade:** readJson 2.e -- the structural dormant clause (requires.operate.dormant)(flabbert)
- **cascade:** readJson 2.b -- tally-backed count atoms (readJson consumes the tally)(flabbert)
- **cascade:** readJson 2.a -- PROPERTY/attribute band atoms via IntExpr(flabbert)
- **cascade:** readJson increment 2 -- condition->BoolExpr translator + gap survey(flabbert)
- **cascade:** readJson increment 1 -- entity-reader skeleton + FK resolution(flabbert)
- **cascade:** the tally machine + its in-engine shadow (first DOMAIN consumer)(flabbert)
- **cascade:** recompute-from-source building-commerce ledger + free-spec & property-source observability(flabbert)
- **cascade:** canTrain enabler parity — unit trainability via the reused building machinery(flabbert)
- **cascade:** retire condition-as-member inventions → predicates; engine /state facts(flabbert)
- **cascade:** modifier increment 1 -- the percent-stack shadow(flabbert)
- **cascade:** canTrain enabler parity COMPLETE — 0 missing, 0 extra (185/185 real-civ cities)(flabbert)
- **cascade:** buildable parity 185/185 — vicinity model + enabler semantics + DLL observability(flabbert)
- **cascade:** basePlotYield parity — plot-yield cache + route/relief/min-city fixes(flabbert)
- **curate:** fold tech enabler channels into the capabilities block (empire capabilities)(flabbert)
- **curator:** broaden outlaw tag to UNITCOMBAT_CRIMINAL; hiddenNationality is a skill(flabbert)
- **curator:** imply scope -> collapse condition leaves to bare strings(flabbert)
- **curator:** ReplacementBuildings -> requires.operate.dormant; spy/outlaw tags(flabbert)
- **dll:** /extractor raw-state dump endpoint + S2S_SKIP_BOOTCHECK(flabbert)
- **dump:** emit bldgTech100/bldgBonus100/bldgPerPop100 — buildingCommerce100 fully reconstructs(flabbert)
- **dump:** emit bldgDblBaseOnly100 — names the CommerceChangeDoubleTime shrine-doubling gap(flabbert)
- **dump:** free-specialist per-term decomposition oracle(flabbert)
- **dump:** per-plot getYieldChangeAt split (cityPlotType/cityTerrain/cityRiver/cityImprovement)(flabbert)
- **dump:** full per-plot improvement decomposition + true/revealed bonus on /computed/cities/yields(flabbert)
- **era:** retire byEra → ERA is a plain counter (1..X); heritage commerce as era-threshold flats(flabbert)
- **http:** rebuild the observability server into /state + /computed(flabbert)
- **observability:** emit /computed buildingCommerce100 PURE per-source decomposition (no-guessing)(flabbert)
- **observability:** per-building production flat component split (prodStatic/Dynamic/PerPop/Tech100)(flabbert)
- **observability:** /state fold-in input yields (tradeYield/freeCityYield/cityExtraYield)(flabbert)
- **observability:** export plot-type base yield (hills/peak) in world.config(flabbert)
- **observability:** per-trait yield-threshold dump (ownerTraitThresholds)(flabbert)
- **observability:** world.config extraYield + plotDecomp player threshold values(flabbert)
- **observability:** plotDecomp threshold addend + self-checking residual(flabbert)
- **observability:** split plotDecomp improvement addend into named components(flabbert)
- **observability:** per-plot yield decomposition (plotDecomp) for modifier parity(flabbert)
- **observability:** emit totalFreeSpecialists + cityFreeSpecialist oracle ([#430](https://github.com/stones2stars/S2S/issues/430))(flabbert)
- **state:** emit world buildingsCreated + per-plot freshwater for the buildable dry-calc(flabbert)
- **state:** emit isDisorder per city — §2 realized commerce is 0 in disorder(flabbert)
- **state:** per-plot owned/neutral for the isValidTerrainForBuildings owned-tile semantic(flabbert)
- **state:** per-plot bonusConnected (owned+valid+connected) for the obtained vicinity-bonus semantic(flabbert)
- **state:** emit world.victories (enabled victory conditions)(flabbert)
- **state:** emit city latitude + world buildingPrereqModifier(flabbert)
- **state:** emit per-city buildingCommerceChange (runtime building commerce) as a /state INPUT(flabbert)
- **streamline:** specialist-commerce cache = clean recompute on load+change (plot-cache pattern)(flabbert)
- **streamline:** building-commerce = uniform dirty-flag recompute cache (plot/specialist mechanism)(flabbert)
- **streamline:** building-yield (squirrelBanana) = uniform dirty-flag recompute cache(flabbert)
- **streamline:** specialist-yield cache = clean recompute (uniform with commerce)(flabbert)
- **streamline:** getSpecialistCommerce on-demand deterministic (interim); uniform+cache directives(flabbert)
- **validation:** .NET dry-calc validation + raw-state extractor; retire ModifierCalc(flabbert)
- **yields:** golden-age dump correctness + river-bonus legacy uniformity + golden-age reference(flabbert)
### Flip

- **modifier:** increment C — the getters RUN ON the accumulator (the machine as specced)(flabbert)
- **modifier:** getYieldRate100 + getCommerceRateTimes100 RUN ON the cascade — flip-with-net(flabbert)
### Handover

- 2026-07-04 — every city channel open, wellbeing flipped, the unit-modifier on-top law(flabbert)
- 2026-07-03 — the modifier machine live, capability plane cut, caching doctrine specced(flabbert)
### Migrate

- **units:** cargo carries-what predicate; role tags suppress military(flabbert)
- **units:** cargo capacity -> cargo.space; add spy tag (not civilian)(flabbert)
- **units:** add derived `tags` classification block (first pass)(flabbert)
- **units:** rename unit ability block capabilities -> skills(flabbert)
### Observability

- **property:** the engine PART recompute — 4/7 properties reconcile EXACTLY(flabbert)
- **wellbeing:** recomputed twins for every incremental city wellbeing accumulator(flabbert)
- **wellbeing:** emit the per-building wellbeing event ledgers (zero on save — drift doctrine)(flabbert)
- **wellbeing:** religion-accumulator inputs + bonus recompute emits(flabbert)
- **wellbeing:** the extra-accumulator DECOMPOSITION on the input vector(flabbert)
- **wellbeing:** + the event-granted extras on the input vector(flabbert)
- **wellbeing:** + the ranked-cities operands and config pairs on the input vector(flabbert)
- **wellbeing:** + militaryUnits on the input vector — the stationed-military COUNT(flabbert)
- **wellbeing:** the /state/cities wellbeingInputs vector — the channel's raw-state input side(flabbert)
- **wellbeing:** the health+happiness ORACLE — /computed/cities/wellbeing, full per-source decomposition(flabbert)
### Performance Improvements

- **automation:** the unit-movement invalidation storms CUT (DEC-unit-modifiers-on-top, 'full stop')(flabbert)
- **capabilities:** the flipped getters become O(1) flag reads — no strings on the pathfinder(flabbert)
- **cascade:** turn-scoped memo on computeCityBuildingFacts + getter cap 1024->256(flabbert)
- **cascade:** basePlot per-channel building-candidate cache — the plotcalc hunt's conviction(flabbert)
- **cascade:** turn-scoped memo on YieldRate::yieldRate100 — the census convicted it (444 calls x ~164ms = 73s/turn, mostly recomputes of the same city+channel). Shadow-phase caveat as the facts memo; the per-call cost (flat deposit vector walks, 430k condEvals/turn) is the deposit-INDEX follow-up (readjson's flagged refinement)(flabbert)
- **engine:** has-any guard on the squirrelBanana bonus/vicinity loop(flabbert)
- **fps:** kill per-frame billboard log I/O + human combat-str cache bypass(flabbert)
- **wellbeing:** ONE building pass for both families + the commerce pools (was three 5202-info loops)(flabbert)
### Python

- the base-yield columns read the cascade census, not a dead getter(flabbert)
- publish three gated city reads the advisor names(flabbert)
- restore 8 dead columns in the customizable domestic advisor, and stop         swallowing the reason(flabbert)
- wire the screen reads that have exactly one possible answer(flabbert)
- the WLTKD write goes on CyAct, not back onto CyCity(flabbert)
- publish the four city status getters, and ask them by name(flabbert)
- ask the enabler "can I?" instead of bindings that do not exist(flabbert)
- publish isPowered and ask cities the question by name(flabbert)
- read city power off getFlags, not a binding that never existed(flabbert)
### ReadJson

- base + self-loading per-type CvJsonInfo (dissolve the god-reader)(flabbert)
### Refactor

- **cascade:** remove the prototype shadow cascade; keep only the event spine(flabbert)
- **state:** emit gameTurnYear + per-building built-year (not pre-derived age) for the doubleTime gate(flabbert)
### Spec

- [#428](https://github.com/stones2stars/S2S/issues/428) settle the complete top-level taxonomy (step 1) — text->identity (A); team capabilities vs unit skills, scope by section name (B); bespoke sections enumerated (C); structural family-vs-flag rule. harness drops 3098->326 flags, isolating 5 genuine hole-categories(flabbert)
- **modifier:** §2b grounded against the data census — shapes per source, the improvement BALANCE-CUT class(flabbert)
- **modifier:** §2b — the WELLBEING channels (health+happiness), the signed-split model + TARGET/INPUT split(flabbert)
### Spine

- complete + verify the DOMAIN emit surface (emit-completeness pass)(flabbert)
### Store

- [#428](https://github.com/stones2stars/S2S/issues/428) module inclusion confirmed case-by-case vs MLF (Tier C/monsters gate)(flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) exclude zWIP WIP modules (case-by-case); fix BonusClass fallout(flabbert)
### Tooling

- make the callback validator run, and state why getFlags is not a getter(flabbert)
### Tools

- [#430](https://github.com/stones2stars/S2S/issues/430) readjson harness v2 — conformance pass (condition/atom/predicate grammar) + clear-text RENDER litmus (--render/--complex); records BoolExpr as the deliberate reuse for conditionals (isomorphic all/any/noneOf <-> And/Or/Not)(flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) isolated readjson harness (step 1) — VC7.1/C++03 + picojson, parses all 13442 Assets/Data JSON (0 failures), censuses structure vs data-model-spec (requires=build/operate only, 13 scopes, flat/percent/multiplier); surfaces rare top-level singletons to review(flabbert)
### Verify

- **classification:** skills/capabilities/attributes parity via direct HTTP oracles — 0 lost, all residuals attributed(flabbert)
### Wire

- **capabilities:** attempt 2, step 1 — the IN-BODY getter shadow; legacy stays authoritative(flabbert)


### All Changes

- fix: the SVN deploy pushes in bounded batches, not one whole-release transaction (flabbert)
- chore: purge debug scratch from the tree -- hunt logs and WinDbg session artifacts (flabbert)
- Merge pull request [#462](https://github.com/stones2stars/S2S/issues/462) from Stones2Stars/cascade-rebuild (flabbert)
- Merge remote-tracking branch 'origin/main' into cascade-rebuild (flabbert)
- fix: a 64-bit value must never reach the EXE's varargs getText (flabbert)
- diag: a caught exception is an OPEN defect and a Linux crash risk, not noise (flabbert)
- docs: the one known-benign caught exception, characterized (flabbert)
- fix: the construct gate asks the HOLDER, and an ungettable target greys (flabbert)
- fix: the construct repertoire is read as authored -- the object entry form (flabbert)
- fix: an absent territory tag means ALLOWED -- the curator inverted the default (flabbert)
- diag: [UNT/action] names WHICH gate refused the outcome mission (flabbert)
- diag: the caught dump captures the memory it faulted on (flabbert)
- diag: [UNT/action] carries the unit TYPE -- a foundOn=0 is unreadable without it (flabbert)
- fix: the cached descriptions are heap-owned, so an issued pointer cannot move (flabbert)
- Revert "fix: the description cache is a deque -- issued pointers must not move" (flabbert)
- fix: the description cache is a deque -- issued pointers must not move (flabbert)
- Revert "fix: the description cache dangles every pointer it ever handed the EXE" (flabbert)
- fix: the description cache dangles every pointer it ever handed the EXE (flabbert)
- diag: [UNT/action] -- why an outcome mission is absent from the button row (flabbert)
- diag: a caught access violation leaves a stack behind -- CaughtDump-*.dmp (flabbert)
- fix: drain the third ring's override -- the entry was missing its m_ prefix (flabbert)
- docs: the obsolescence fate's cadence -- the fate is common, the placement is not (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): no building obsoletes a building -- an upgrade chain has two halves (flabbert)
- docs: an overview primer -- one read to get the whole engine map (flabbert)
- update github token (flabbert)
- python: the base-yield columns read the cascade census, not a dead getter (flabbert)
- python: publish three gated city reads the advisor names (flabbert)
- python: restore 8 dead columns in the customizable domestic advisor, and stop         swallowing the reason (flabbert)
- python: wire the screen reads that have exactly one possible answer (flabbert)
- python surface: delete the 143 orphaned wrapper bodies (flabbert)
- python surface: cut 143 published bindings nothing calls (flabbert)
- python: the WLTKD write goes on CyAct, not back onto CyCity (flabbert)
- python: publish the four city status getters, and ask them by name (flabbert)
- python: ask the enabler "can I?" instead of bindings that do not exist (flabbert)
- docs: one path per mutation; the Cy* cut is half done, not uniform (flabbert)
- python surface: cut six dead wrappers off CyPlayer and CyTeam (flabbert)
- tooling: make the callback validator run, and state why getFlags is not a getter (flabbert)
- python: publish isPowered and ask cities the question by name (flabbert)
- python: read city power off getFlags, not a binding that never existed (flabbert)
- docs: the index was still preaching the retired protocol (flabbert)
- docs: one file per concept; nuke the inert water-sight capability (flabbert)
- docs tooling: check the references, retire the worklist gate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the third ring's replacement obligation names a getter that exists (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the third ring is ONE getter that owns every source (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the todo is a worklist -- drop the worked case I put in it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the third ring is an amenity, and it was never being granted at all (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the power-restored alert comes back, as a consumer of the status fact (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the de-serialized bonus import/export item -- it landed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the network bonus crossing reports its real magnitude, not a literal 1 (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the trade counts follow the deal -- and the amenity fold announces ONE generic fact (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a resource names ONE origin -- the combined trade|vicinity selector dies (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the python read boundary answers the events and the screens -- no GC.get*Info survives in them (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): an EMPIRE tab on the heritage advisor -- what the player holds that no city can show (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a probe for the missing worker-mission tooltip line -- [UNT/tooltip] (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): tooltips -- the build action gets its name back, and channels render as icons (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the city's free experience is settled once -- drop the three python sites that added it again (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the dead python reads the logs were naming -- the scoreboard crash and five silent failures (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the python surface names the step it travels -- initUnit becomes createUnit (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the `unpromotable` tag -- promotability becomes data, derived from the PRIMARY class (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): one creation step -- CvPlayer::createUnit, and every arrival goes through it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a stored trait BASE resolves to rung 1 -- the complex set has no rung 0 to land on (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): complex trait lines run 1-2-3 -- the simple base no longer leaks in as a rung 0 (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the per-plot golden age, both threshold legs and the route segment return to the plot resolve (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the sick-city food penalty lifts to the x100 plane -- healthRate is whole points (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a loaded plot re-binds its package identity once the stream delivers the coordinates (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the whole legacy city block on the plot resolve -- CityChange + population term + the floor (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the floor reads the raw city DESIGNATION -- the object resolve is dead for the whole map read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the city-centre floor is the plot's own, read live -- never a fed operand (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a constructible empire-level member's city-side operate atoms MOVE to build, never drop (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill the civ whitelist + NPC lockdown -- techs decide, disables covers any bar (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): offerability is the info's own verdict; the civ whitelist never barred normal civs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the city-centre floor -- the centre yields its MinCity minimums again (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): in-game load no longer crashes -- setHandicapType's settle-cost fan skips the load bracket (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): no session links in agent commits (owner) -- Co-Authored-By stays (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the changelog's maintenance scheme -- ride the commit, digest the rest (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): draft changelog/featurelist -- assembled from the git history + specs (owner ask) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the random-event plane repaired -- the dead reads that killed every trigger (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): anarchy cities burn -- the disorder visuals covered occupation only (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the flag tooltip lists each trait LINE once -- the bracket's collapse, applied (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the leader-trait bracket segments by sign -- the dropdown renders color markup as text (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the leader-trait bracket -- full one-word names, colored by sign, one per line (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the leader-trait bracket renders live pre-game and names each trait LINE once (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): todo -- trait seeding done (delete), conceptual-list ruling implemented (delete) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): Python UI fixes -- tech splash text, culture-alert scale, conceptual-list filter (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): map-script + Python-surface batch -- shared RNG shuffle, position helpers, served reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the graphics-setup latch is setupGraphical's own, set only when its gate passes (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): DoM stops rendering the synthetic root tech; NiPoint3 converter restored (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the build list is an OFFER consumer -- queued buildings leave it again (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a player's lifecycle announce precedes its first facts, on every init path (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): seed the leader trait assignments, both sets -- the split was pure spelling (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): alpha male/female lose the Neanderthal whitelist -- generally constructible via Strongman (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): shed the zero-caller dead reads on CvCity, CvPlayer and CvPlot (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): hide-membership rides the resolved fold; savemigration header states the real format (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the hide-and-seek per-type intensity accumulators on CvUnit (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the consumer-less channel bit-mask plane (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the writerless serialized accumulators over CvCity/CvPlayer (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the processCivics accumulator push + the cost-modifier and constructs-gate batch (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the construct-mission repertoire IS grants.buildings -- 5,646 entries re-homed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): empire-level buildings + the consumer routes + the system-placed autoBuild population (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): Valley of the Kings is first-to-earn -- Pyramid + Sphinx in ONE city (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the autoBuild population is system-placed with the bands (owner ruling) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the property-band and count-scaler consumer routes are wired -- entries deleted (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the per-wonder free-specialist scaler is CITY-scope -- the count is the city's own (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the game-object surface is the getters we NEED, understandably structured (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the empire-level move is landed; the collapse rekey moves to [#456](https://github.com/stones2stars/S2S/issues/456) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): empire-level buildings -- the empire-uniform class moves to player-held (DEC-empire-level-buildings) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the governor's building choice decomposes per candidate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): military is a predicate everywhere -- the three lagging curators and the reads land together (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the vision walk mirrors movement -- a remainder reaches the next plot (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unit plane gathers at birth AND at its own read -- and air range reads both its addresses (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a building action answers MISSION_CONSTRUCT, and the route tooltip reduces (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): assign-work marks pass the slider test, and the assignment re-decides on load (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): six severed property carriers re-wired, and every bridge skip announces on the census (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the enabler indexes reset with the repos, and the deposit dependencies compile eagerly (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the corporation-active verdict gets a home -- and the working-city membership fold (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the wellbeing sign-split routes at the ONE resolve -- and the overlay delta reads go (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the classic hide METHOD reaches the engine -- and the game-options census (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the go batch -- the enabler clamp, the tally to statics, the TAG condition branch (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the classic hide METHOD survives curation -- and a non-trait replacement keeps its authored id (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the register sheds what landed and records the two rulings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a global-define replacement announces its withdrawal (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the cultural-victory target derives where validity moves (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a team tech announces to every member (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): sight re-brackets where the ground or the promotion moves in place (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a receiver total is re-summed at the read, never banked (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the issues the code had already outrun (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): processTech asks the tech's own edges, not the whole registry (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the false-accumulate detectors can no longer detect what they were for (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the maintenance receiver declines a CELEBRATING city too (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): over-limit anger is a PRESENCE count, not a magnitude (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): say why the HQ and the shrine keep their values on different carriers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): sweep the comments the shrine move falsified (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): nonStateReligion is a counted-kind qualifier, not a kind to mint (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the shrine commerce is the shrine BUILDING's, in the city it stands in (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the shrine commerce belongs to the shrine building (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): route IS_HEADQUARTERS on plane C, off the designation crossing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the corp HQ revenue lands in the HQ city, not on the empire (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): headquarters is a condition-as-member, not a kind to mint (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): close three issues the owner has fixed or superseded (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the sea-worker cap is a ramp, not a curve (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): take the float out of the tech-trade valuation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the load-bracket atom bank stores the crossing, not its misses (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the gated-deposit book already prevents the double-apply I claimed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): say what the atom bank actually stores, and what it need not (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the atom bank re-key inverts the storage, not the key (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the revolution mods are percent points, on one scale (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a spine fact carries its own scope, so the log can be narrowed (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the load-bracket atom fan replayed a city half nothing needed (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unit-value domain gate negated the domain instead of comparing it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): take the float out of the civic revolution valuation (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the culture widening at its consumers -- 33 int64_t truncations (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill the CyCity culture getters that truncated int64_t to int (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a city's data is read from CyCity, never a state class keyed by address (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a golden age ends anarchy, and visibility is not a skill (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a property source is a maintained package slot, not a per-info bridge (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the bodyless for-loop that broke map generation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): an undecorated drain asks the stream for a tag no save ever wrote (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): military and space are predicates on units, not categories (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): events author yields, never a production modifier (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): everything has already been fixed, specced and solved (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): revert the re-curation -- it broke a working military boost (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the filtered units read is a valuation read, not a re-point (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the XML validator silently validates NOTHING from the wrong folder (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): events author yields, not production modifiers -- the event buildRate is cut (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the two buildRate category kinds are deleted, not left awaiting data (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the engine owes the predicate-filtered units read, and the event boost is its own cut (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): military and space are not categories -- units is the base target (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): there is no space category -- space is military qualified by IS_SPACE (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): space production is an ordinary buildRate cut -- the event half does not exist (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the space production accumulators are the poisoned shape, not a plain cut (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve the city-scope keyed buildRate rows, and stop the city claiming the empire's (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the corporation was maintaining a second copy of what its own fact already deposits (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the city-scope buildRate category has the same hole as the keyed segments (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the empire military production modifier was frozen, and its data reached nothing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a comment naming the accumulators it replaced is bait, not documentation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the point-form keyed read has the same missing scope filter as its sum twin (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the per-unit keyed production modifiers were dead in BOTH directions (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the unitCombat production accumulators -- and three whole-registry sweeps with them (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the domain production accumulators -- the keyed buildRate read already replaced them (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): retire the rider-free policy counters onto the policies fold (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the power-gated yield accumulator -- plane C already applies it on the crossing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the no-capital-unhappiness gate -- both legs of the test were the same question (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the per-unitcombat targeting accumulator -- its replacement was in the same expression (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve the unit-qualified rate -- military happiness stops reading a frozen save value (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the improvement free-specialist accumulator -- and wire the count route it needed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): run the accumulator detector's third leg against the MEMBER, not the getter (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): inflation is cut, not remodelled -- and the remodel is parked (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the ///<summary> form starts now, and is not a repo traversal (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): global warming is gone from the DLL -- the python half only pretends (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the stranded accumulators -- frozen save values with live readers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): retire the legacy-value-calc-map -- the routing questions are answered (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): park the doc-comment FORM -- ///<summary> as a forcing function (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): nuke the dead-mechanism comments -- and the dead code under three of them (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): comments only where the design is hard settled and finalized (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the word goes with the mechanism -- "oracle" out of the docs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): tech tree -- arrows go UNDER the boxes, and stop crossing them ([#454](https://github.com/stones2stars/S2S/issues/454)) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): isFocused answers the FOREGROUND window, and is published (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the tech tree read "not yet obtainable" as "never" -- both symptoms, one state (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill the enabler's two recompute-and-diff statics, SERVE the third (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): "oracle" is not a term we use -- the word goes with the mechanism (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete segIdFor* -- the walks it was built for never handled strings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cityHasBonusOnSite -- and the tooltip that was counting only half of it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): onSite is not a band of vicinity -- kill the dead reader that said it was (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wire the two fold seams that had consumers, delete the one that could not (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the property->promotion band never had data -- cut the hook whole (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the comments that contradict their own code (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): hide-wins confirmed on screen -- the ruling moves to the spec, the issue is closed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): expose the enabler's other half -- the visible tri-state, and a per-building verdict (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): no float where it can reach synchronized state -- applyDistanceScoringFactor goes integer (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): there is no CRLF problem -- measured, so the excuse cannot be reinvented (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): edits go through the Edit tool -- a change buried in a script is unreviewable (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill NOMADIC_START -- dead, never worked, and not wanted (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a SPATIAL result is not a maintained sum -- its cache is wanted, not a defect (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): remove the canBuild cache -- the enabler answers availability, there is nothing to memoise (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): what is behind an ifdef decides -- 7 abandoned alternates cut, the switches kept (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): feature ifdefs are banned -- 130 TU-independent guards collapsed, 11 orphaned save tags listed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the todo was a DO-NOT list for finished work -- 20 items were done (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the todo stops being a dumping ground -- 1021 -> 712 lines (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): apply the audit deletions -- staged is not done (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the percent stack is its own package -- and the BOOK gets one home (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): three yield packages, typed -- plots, specialists, buildings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a package read is just a read -- "hot" implies a recalculation (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a maintained sum is not a cache -- take the word back out (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the plot origin was never missing a package -- correct my own todo entry (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete what the code just closed -- the docs are the same work item (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): specialists deposit onto their own plane, and four dead mechanics wake up (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the docs said ONE city package, so every agent built one (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): growth beats almost anything -- the standing weight of this game (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): surplus food is not wasted, so its value is not capped by wanting to grow (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a base yield always outweighs a commerce yield (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): AI_potentialPlot has never fired -- lifting it to x100 was a balance change (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): releasing the forced specialists must re-seat them, not just mark the city (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): emphasis changes the valuation, and the memo is keyed only on its inputs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the traded-bonus mirror goes -- the plot group is the only list (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct the re-color note -- the city DOES hear the net loss, and it is load-only (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the leave is silent and the join is announced -- record the asymmetry (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): name the mechanism -- "re-color" is colorRegion, a flood fill (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): no bonus list is serialized -- and two of them are (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the load-end re-color drops every building-supplied resource, and nothing puts it back (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): emphasis never cares about whipping -- any emphasis, not just food (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the reductant was never mis-scaled -- I was, and magic value was simply dead (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): emphasis promotes AND suppresses -- and four operands never left the x1 plane (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): untrack a stray __pycache__, and stop it recurring globally (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the what-if belongs on the building you are hovering, and nowhere else (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a breakdown itemises what the city HAS -- the unbuilt-building preview goes (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a CITY-local count belongs on the `cities` target, not a bare empire flat (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a per-population deposit is a STEP, so it is re-booked and never delta'd (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a resource is held ONCE -- three facts were each depositing it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve the MAP SCRIPTS -- 185 dead reads, every selectable map type (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the rand-appearance bands are four dice SUMMED, not alternatives (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve map generation -- the accessors, so a new game can be generated (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): map scripts are not outside the library -- the ENUMERATION is what is theirs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record that map generation cannot read its data -- new games cannot start (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the WorldBuilder button reads are an index fetch, not a bound handle (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): what a tech unlocks is a forward edge fetch, never a registry sweep (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a building read names the building -- not a slot on the generic plane (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the shared-cap group is an intrinsic, so the event triggers read it as one (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): name the families that have no read, so nobody re-derives the list (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a dead read is fixed where it is FOUND, not where it is reported (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a cut handle carries identity only -- the screens ask by (owner, id) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a build says what it produces, so the route can be asked (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the build names its own features, and the units name themselves (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a noneOf names what BARS you -- rendering it as a requirement was backwards (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a unit's own data answers its page -- the registry sweeps were asking backwards (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): PediaBuilding reads the building, and the percent side gets its group read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): getFlatYields takes a SCOPE -- the improvement reads its PLOT plane (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): home the improvement reads on CyImprovementInfo, not on the generic CyInfo (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): PediaImprovement reads the improvement, not the registry (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the improvement already carries its builds -- publish it, do not invert it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the pedia hub's media reads -- a tag, resolved by ARTFILEMGR (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): GOM is stone dead -- delete the walker, its file, and its callers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the pedia trees are an EDGE read -- four AttributeErrors, one dead god-object (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the resource page asks its own edges, not three whole registries (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fold the empires fan too -- the two legs are different tags, not a duplicate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a fanned flat had no read, so every resource's happiness read zero (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the plural-target read that nothing serves (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): an axis has two spellings -- collect both, or a whole population goes missing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): publish the conditioned entry list -- the second read every group owes (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): what a tech unlocks is its own forward edge, not a sweep of every building (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the era page says what the era DOES to you, not what number it stores (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the leader page drops a dump of numbers nobody can act on (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a bucket nobody published is a slot no script can name (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a family read asks each KIND's unit -- one pinned unit reads an empty slot (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): membership is not "references me", so it gets its own reverse family (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a trait never names a leader, so the inverse is built at load (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the active trait set answers alone -- laziness is not accommodated (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a civilization already knows its own leaders, so nothing asks the leaders (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the display axis reaches the plot plane -- only the gate axis does not (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a cap is a scope question, so it is one read with the scope as its argument (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a corporation carries both its relations, so neither panel sweeps a registry (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the plot plane has no reverse edge, so its cross-links are dangling, not re-pointable (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the pedia's cross-link panels ask the entity, not the registry (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a delta is not a read-then-write, and the engine already had both shapes (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): two owner rulings, and the tuple that makes an identity handle fail (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): an if whose condition cannot be true is not a guard, it is residue (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the remove leg was never missing -- only unpublished, and nine files never bound ACT (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the finance panel reads the yield census instead of re-deriving it plot by plot (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): an unrouted intrinsic slot does not fail -- it answers -1, which reads as a real number (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): an enum entry the C++ has and Python does not is a slot that exists nowhere (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a screen that asks the god object for an info is 501 AttributeErrors, not one (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a tooltip that names no source explains nothing -- fill the barebones composers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a functor that narrows its member re-introduces the wrap the widening fixed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): held promotions render as an ICON ROW, not a line each (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the map hover answers for a CITY and a UNIT FLAG, not only the tile (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the plot yield DECOMPOSITION moves behind ALT, the total stays plain (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the banked-hammer line reads Built: N, not a sentence (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the building tooltip states its price and the hammers already sunk into it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the clause colours go in as control codes, not [COLOR_] tokens (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the requires gate names the ATOM KIND that refused, not one bucket (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the requires disposition is per ATOM KIND, and the kinds stay distinct (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the gate carries WHY it refused, so nobody has to guess at a greyed row (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the last six composers -- and a civilization is almost entirely grants (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): five more blocks -- great people, employment, free specialists, religion, corporation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the commerce and defense tooltips become censuses, out of the real combine (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a tooltip is a decomposition census -- so every term renders, or it hides the gap (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): one classification renderer replaces fourteen hand-written help builders (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wire the four dead advisors onto the read library (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): LSystem.log is held open by the running game -- read it again, every time (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): stop asking the city layout to place more than it can hold (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the layout running out of room is its own issue, and it is art data (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a city stops offering the render engine buildings that have no model (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the scene keeps the entity it already wants, and the six EXE art reads answer (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): CvUnitInfo holds the mesh groups, and getArtInfo resolves the era grid again (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a building with no model is data, not a scale factor to sniff at render time (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): art is art -- the unit mesh groups ride back in beside the define they name (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): getBestDefender answers NULL everywhere -- a combat defect wearing a graphics symptom (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the build-choice perf headroom is spent; the unit VALUATION is where the next one is (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the recalc ticks once per turn, and the spine invalidation is another lane (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the double queue retains the SCORING, and drains rather than ticks (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the retained thing should be the SCORING, not the queue -- and it invalidates on facts (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the queue depth buys cheap scoring and spends responsiveness -- record which (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve the diplomacy screen's reads -- the response set, and the draw that picks one (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the art tag the data authors -- a leaderhead's portrait is EXE-dereferenced (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the choose hot-path map predates the accumulator cut -- say so where it is read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): score once and queue the shortlist -- depth is a COUNT, never a production budget (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): despair -- the city rebuilt itself for every building it considered (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the building scorer rebuilt the whole city for every candidate it compared (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the keyed reads scanned every deposit an entity carries, once per call (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a cross-scope receiver total is re-summed, never stored -- and the docs said both (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the empire receiver sum is specced two ways and built one way -- file the ruling (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): bank the current-slider gold beside the tax band it belongs to (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): three of four funding-health branches never read the empire walk they paid for (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the gold-value weight asked an empire-wide question once per building candidate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the hostile-takeover handlers asked GC for a corporation info that is gone (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): intSqrt lost its publication, so every combat result raised in Python (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the specialist term re-walked every held trait's conditioned range, once per specialist (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the broker ran a property valuation on candidates the geometry was about to reject (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the free-specialist read swept 369 trait records, per city (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a string-keyed define lookup under the pathfinder's per-node cost function (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the free-specialist AMOUNT has no writer -- that is what the cascade is for (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): three more per-specialist loops on the walking scalar, and an assert that re-read it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the free-specialist scalar is a WALK, and six loops were calling it per specialist (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): my two group what-ifs rebuilt the eval ctx per KIND -- the same defect, one plane over (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the building scorer walked every city, per candidate, per channel (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cityAdvise leaves the todo -- a finished item is deleted, not marked done (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cityAdvise stops sweeping the registries -- nine loops onto the enabler frontier (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the four reads cityAdvise still lacked, plus the DefenseKind vocabulary (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): publish the what-if -- a recommender asks what it would GAIN, not what a building CARRIES (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the cityAdvise map, corrected a second time -- and the second error was the same mistake (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the flat reads were CORPORATION_-only -- generalize, then add the two missing sides (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cityAdvise was five reads, not ten -- the table was names, not checks (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI plane reuses the STORE, not just the discipline -- but not the refcount contract (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): an AI cache is a spine consumer like anything else -- the flag is not the residual (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the skip path paid a getName and a string format to say it was skipping (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cityAdvise needs ten reads published first -- and two of them are design questions (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): CaptureSlaves.onCityRazed -- the slave ledger read and wrote through a handle that carries neither (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the surviving scale comments are not a backlog -- the rule overrules them (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the growth gate was not cheap -- 40 specialists x per citizen, and one leg unscaled (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the free-specialist read rebuilds an eval ctx and walks the empire, ~40x per citizen (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the python boundary is a TARGET, not today's acceptance bar -- and the reorg is its own pass (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): `import *` is the real enemy -- and it is what CAUSES the duplicate-endpoint failure (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the enemy is unorganized spaghetti, not endpoints -- and a CyCity accessor is wanted (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): AbandonCity re-derived canTrain by hand -- the enabler already answers it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a todo measures what is LEFT -- both closed entries go, the open half stays (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a segment lookup builds a heap string per call -- and the obvious cache is the one that breaks it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a wonder's CATEGORY is its cap's SCOPE -- there was never an isNationalWonder to call (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a deleted helper leaves its call sites standing -- and a string-keyed lookup under the citizen loop (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the rest -- a log line names the first failure, not the handler (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the fired error set -- the log named events, not handlers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a pushed city is a TUPLE, a returned one is a HANDLE -- onBuildingBuilt held both (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the granted-store writer stored the DIFFERENCE, not the value (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a promotion GRANT never checks acquirability -- the xp gate refuses event promotions by construction (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the python logs are the priority order -- 7 reported failures were 48 actual sites (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): CvEventReporter emits spine facts beside its python calls -- a happening that reaches only python is off the spine (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the broker matches in three stages -- distance gates and tie-breaks, it never scores (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the oracle twin is dead in code -- stop six docs nominating it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): measure the Python half of the Cy disconnect -- ~2000 dead call sites (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the remaining dead Cy bindings out of CvDomesticAdvisor (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the greyed-out build list offering tech-locked buildings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): property names, and the three concept keys the yield census needs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): rewire the espionage and domestic advisors off the dead Cy info bindings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): RawYields reads the city yield CENSUS instead of computing its own (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): rewire CvMainInterface off the dead Cy info bindings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): complete the pure-traits polarity table -- four inverted families were missing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): announce the operate crossings in-read and delete the load seed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct the reseed entry -- same seeds is the bottom line, order is not the hazard (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the operating set is built by a load-end recompute, not by the reseed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill the oracle -- the routes, the recompute engine, and the name (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the stored-vs-oracle tripwire is dead -- stop nominating it as the check (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): deriving the AI value is out of SCOPE, not impossible (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI re-valuation is not the defect -- correct the population-placement entry (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): name what the population-placement time is actually spent on (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the population-placement issue is a COST problem, with a number (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the automated-population-placement observation as an issue (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the pure-traits gate reads ALIGNMENT from the family, not from the value's sign (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): Python asks for a trait in the ACTIVE set, not by hardcoded simple id (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the held-trait store, the pure-traits gate, and load-time trait-set resolution (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a trait replacement is an OVERLAY on its base, not a standalone record (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a trait line has ONE stem -- its base's -- and a negative line is negative all the way down (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a complex trait's id is DERIVED from the simple one, never read from <ReplacementID> (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the simple and complex trait sets share no id at all (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the complex-set resolution is total -- every held id but BARBARIAN (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a save resolves into the ACTIVE trait set at load (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the base-fill is not an exception to the complex-set prefix (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the complex set is TRAIT_COMPLEX_ -- the prefix states the SET, with no exceptions (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the retired token outlived its retirement, in two prose lines (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the census was right every time; the todo's dispositions were not (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): three curator addresses that resolved to nothing, and the tags that unblocked one (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the free-promotion happening is the unit ENTERING, not end of turn (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): which civic a waiver applies to is a PREDICATE, not a keyed member (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): culture carries `garrison`; the shared channel table must not (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a building composing no gate answers "never barred" (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a census that cries wolf is not an instrument -- one table, four readers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a vicinity prereq and its OR list are ONE or-set, not an AND plus an OR (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): missile range IS air range -- a condition on the kind, not a kind (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the curator update goes FIRST -- an ordering, not just a priority (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): four animal bonuses were plural against a family that is singular (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a census whose items cannot be read is a number, not an instrument (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the specialist yield has TWO surfaces feeding one rate, and they disagree (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the trade-route trigger was never one trigger -- it is four, and the todo said none (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the trade yield reduced at the STORE -- a mode-looking divide inside an aggregation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): x100 everywhere internally, truncate once at the edge -- an early divide is a defect (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): calculateTradeTotals promised a yield and always answered commerce (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): navalCargo filters the CARRIER, not the cargo -- the kind is the wrong axis (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): four more dropped families -- the address was wrong, the kind was always there (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): authored data that lands nowhere, and the legacy carriers still answering for it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a capped entity is placed once -- the repair is placement, not scope (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): notConstructible bars the queue -- it never meant "place it in every city" (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a todo says WHAT, never WHEN -- and the civ gate is missing, not scheduled (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): evaluate HAS_BONUS -- a documented predicate that could only answer yes (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the over-offer's real cause -- an always-on prerequisite, not a broken gate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the map-category gate a body, and census the frontier it guards (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the third disposition is STATIC -- latitude and victory leave the live class (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): measure the gate classes, then narrow the one axis that was in two minds (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): write down what the load gate is FOR -- agents keep misconstruing it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the load guard from the vicinity map-half route -- it is not that mechanism's job (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): route the vicinity supply's MAP half -- the re-gate the plot facts carry (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the tile says which resource it serves -- onSite stops asking the network (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the onSite maintenance design before building it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the vicinity snapshot -- a per-turn loop feeding nobody (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the obtained set is onSite -- stop calling two different things vicinity (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the vicinity/traded restatement -- the section already said it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): vicinity vs traded -- state the mechanism the model actually has (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the per-turn re-check -- the fact moves the verdict, not a sweep (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the mapcategory gate is latent, not live -- say so (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the plot plane gets a reverse index that is not empty (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the plot substrate finally re-gates `requires` (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): attribute every deposit to its source -- the census the totals could not give (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the cascade/info work the verified load rests on (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curator fixes + the regenerated data (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the new re-gates must skip the load bracket -- they crashed the load (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the facts the machines were dropping on the floor (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): ×100 all the way to the read edge -- four getters stop reducing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the citizen decision is ONE ordered list, and nothing reduces on the way in (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the citizen decision now RECORDS what it decided -- [CIT/assign/cand] (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the specialist CAP is a count too -- the divide my own count cut missed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a COUNT is not a flat, and defense is a percent all the way through (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): why explicit imports (tracing), and six signals from the first live turn (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the screens ask NAMED accessors -- espionage, victory, colour, culture level (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a percent is not scaled -- the entry renderer asks the unit before reducing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the pedia reads identity.pediaCategory -- the classifier is gone (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curate identity.pediaCategory -- the pedia taxonomy is now data (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): universality is WHY pediaCategory is on identity (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): identity.pediaCategory -- the pedia taxonomy becomes data (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): TimeKeeper reads era pacing from a per-info CyGameSpeedInfo (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): Forgetful is a WANTED modder-info surface, recorded before a sweep eats it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): civicoption is served -- and the appendix was mis-reported, not unrouted (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the scenario applier asks CyAct by address -- the WB city half is off the handle (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the WorldBuilder city writer, onto the address surface -- WB breakage is not accepted (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wave three -- a signature that moved, and a screen that never seeded its own constants (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wave two of the advisor sweep -- and two more reads that were never published (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the victory screen's tab click parsed a name that was not a tab (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wire the advisor screens the button-press sweep exposed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a queued unit is still offered -- you can build multiple copies (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the advisor stops sweeping 2,073 units to find one -- and a NameError that never existed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the last identity reads, the multimap route, and a process gate asked of the enabler (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct the census, and the todo entry that was wrong three ways (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the rulings -- explicit imports, text is cheap, and the deploy-order trap (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move the Python consumers onto the new surface -- and fix what was crashing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the comment that blamed the EXE for our own bug (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the identity texts that are not on CvInfoBase, and the first per-info accessor (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unit-selection freeze -- a x100 budget spent as a plot radius (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the stored endpoint served no identity -- the missed-emit tripwire was blind (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a status GATES delivery -- the powered verdict announces, not the refcount (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the context/event wiring audit -- what is not wired, as a worklist (flabbert)
- the capability union is not the enabler's -- it is the player's keyed store (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the capability union is the player's and fact-fed -- the water-work gate reads empty (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): plot-resident sources deposit again -- the plot package was never being filled (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the fresh-water ring leg must survive a half-read map (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the objectKind field was declared a STRING and emitted as an INT -- load crash (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the last consumers come off *_CHANGED -- the tree is GREEN (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the modifier consumer is off *_CHANGED entirely -- and three live defects with it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): retire the direction-decoding conventions from the modifier consumer (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the plot's verdicts reach the modifier as ONE fact, per predicate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the contexts consume their own facts -- ContextConsumer is deleted (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): name the contexts-consumer rebuild before starting it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the C2C-era promotion-line backfill from the unit read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the death schedule lands through its setter -- CvUnit::read is done (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the city holds HOW MANY name it -- no registry walk for a bare verdict (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): promotions land through their setter too -- the commit was one bool all along (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): combat classes load through their own setter -- stats stay out of it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the team's member count lands through its changer (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the empire's slots land through their setters (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): golden age and anarchy -- the design is settled, the ORDER is the ruling (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record what a status is FOR -- it acts on its own object (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the blackout becomes a city STATUS, and statuses announce their crossings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the city's slots land through their setters too (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unit's movement hash lands with each promotion, not by sweeping the database (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the specs stop saying the event sets the state (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the save read stops writing plot members raw -- it calls the setters (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): every plot substrate setter now lands through its one body (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the plot's substrate slots get ONE body each -- commit, hash, announce (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): *_CHANGED is gone -- every fact names its happening, and SAVELOAD is its own kind (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unit hands over its promotions -- no registry sweep on either side (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unit's promotions in ONE read -- the third switched-on loop (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): ask the unit what it upgrades to, and a crash breadcrumb (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the visible errors -- the WB unit block and the build-disable toggle (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): bound the trade-route walk, and make the upgrade sweep one read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix the city bar scales and two conversion slips the turn exercised (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix the identity marshalling refcount, and finish the city screen (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the wonder CATEGORY from its cap scope, and updateCityScreen/updateCityTab (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the city VIEW-STATE write surface, the city flag group, and the build lists (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unit read plane -- the plot list and the selection panel come off handles (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the city-context tooltip composers take an id pair, not a CyCity* (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): land the bonus obsolescence EDGE, and take TradeUtil off the info handles (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): convert the alert stack onto ids -- Civ4lerts, MoreCiv4lerts, CityUtil (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the city's raw-state groups -- countdowns, the current order, a hurry quote (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the coastal-trade-route scenario field -- it serialized a derived value (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the straggler scalar read, and CyAct -- what script asks the engine to DO (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the redraw path is clean -- 0 failures, and the identity comes from the library (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the per-frame redraw stops asking for what was cut (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): screens build eagerly again, and a callback hands over an identity (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the info plane fails loud, and the handicap is derived before it is read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): revert the load-time plot graphics sweep; add the read-only info dispatch (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): restore two EXE-bound ABI endpoints, and give plots graphics when paging is off (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct the todo's stale CyUnit registration claim (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): close the hole in the lazy-screen shape (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve the XML-only registries -- the second half of the info dispatch (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the main interface builds again -- the intrinsic straggler plane, and the art types (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve the edge families and the font glyph, the two reads the screens scan for (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve the interface's icon lists from the text plane, and check for post-2.4 syntax (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): restore the Python import chain, and publish the command boundary (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): get the save READ through -- four orphaned tags and the counters that hid them (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drain the surviving half of the improvement-yield orphan, not just the removed half (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): stop the minidump writer leaving a zero-byte husk behind (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record that a font glyph is text-plane, and that value structs keep their fields (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve the memory grievance keys from the engine, single-sourced (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve the font glyphs from the text layer, and restore two marshalling structs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear four more load-surface errors, three without engine work (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): bind the GAME global in RevolutionInit (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): stop the Python popup storm, and give Python a bulk info index (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): convert the x100 cluster -- the "creative interpretations" sweep (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): trim the docs to current truth, and ledger three rulings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): build WorldBuilder before the factory rows that take it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix the line-ending corruption my own edit introduced (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): close the CvInfoBase hole, and defer the LATE screens too (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): restore the HANDLES -- I over-cut, and the static diff proved it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): add CyInfo -- the info half, and the only home for infos (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): publish the registry COUNTS -- the half the macros do not reach (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): publish the MAP-SCRIPT boundary -- CyMap, CyPlot, CyArea (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): reintroduce GC as CONFIG only -- counts, defines, constants, BUG bridge (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): get the load through -- lazy screens, and stop readJson rendering (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix the premenu crash, and republish the kept Cy boundaries (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): republish the engine enum vocabulary as CyEnums (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): add CyState, the live-state half of the Python read surface (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the compiler census onto the rebuilt info surface (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move the plot yield what-ifs onto the machine and drop their legacy reconstructions (flabbert)
- docs: why the route-yield term stays out of the AI valuation (flabbert)
- docs: the AI evaluates a route on MOVE SPEED, not on its per-improvement yield (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): answer getYieldWithBuild from the what-if machine, and record the decision protocol (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): lift the plot-anchored eval ctx into the one seam (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): floor the plot base package per segment, through its one implementation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the plot-yield cache and its four levels of blanket recompute (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the plot package its SUBSTRATE segment and serve nature yield from it (flabbert)
- docs: the plot package's parts are SEGMENTS; stop restating universal-yield (flabbert)
- docs: record the plot-yield plane cut and the nature-twin shape (flabbert)
- docs: yield COMPUTE is cascade responsibility, not only yield storage (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop two canHaveImprovement guards over data that never existed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the plot-culture 64-bit widening at its remaining narrow sites (flabbert)
- docs: correct the per-config clean-rebuild wall clock (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): dissolve trait succession into the enabler tree, and stop double-counting empire GP rate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): regenerate both trait sets from the archived XML, keyed by their own ids (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curate the trait ladder as `enables`; the verdict is the enabler's, not the info's (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the trait ladder is plain `enables` -- one standard bucket, full chain (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): stop the unit curator emitting the invented succession block (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): dissolve the invented `succession` block into edges (data + info + parser) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): tombstone the invented `succession` section (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the trait ladder as an unauthored enabler gate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct a false claim about the retrain messages (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): gate CvPlot::canTrain on the unit's requires, lifting the census truncation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): evaluate the promotion KEEP gate through the ONE evaluator (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the unit-qualified entry sum as the missing on-top read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): carry conditions on a grants PULSE, and apply the founder's at founding (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a missile's range is the airplane bombard-range channel; repair CvCity.h line endings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill the invented cityFounding block; found grants live on the settler (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut five writerless empire accumulators onto their cascade reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the wonder build-rate categories from the group, and delete a dead AI pass (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move eleven more empire modifiers onto their family groups (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the empire's hold allowances and flight range from their groups (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the empire upkeep and commerce modifier accumulators (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move the level-experience readers onto the player's experience group (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the trait accumulators that lost their only writer (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): stop pushing a trait's modifier families into player accumulators (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the plot's push-maintained base yield (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): state the plot's pre-improvement yield as a package slot, not a per-call computation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read a bonus's tile yield as its own plot-scope flat (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): remove the place-a-bonus build path (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read an improvement's feature changes off its own list, and clear the upgrade-cost attic (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the plot substrate's defense through the defense group (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): restore the tech asset and power demographics onto worth/militaryWorth (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): put processTech on the served reads, and drop the two terms nothing authors (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): repair the orphaned specialist-commerce loop, and take the trait's served group reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve a tech's building prereq from its own retained OR-group, and the civics' revolution through the kind (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the writerless-serialized-accumulator class the compiler cannot name (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the CvPlayer half-cut accessors, and repair corrupted source (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): one resource-consumption implementation, on the as-if-held delta (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear seven whole files, and give the map-category concept ONE shape (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the vector<int> conversion cluster, and finish the half-cut strength-modifier accessor (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear four CvUnit clusters, and retire the HN-capture mark whose data never existed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear four more CvUnit clusters -- combat classes, granted promotions, heal support, facing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): one shared structural read over a requires tree, and the river/coastal counts onto it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): convert the CvUnit stat reads onto the sizeMatters section and the compiled slots (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the unit's era stamp off ENABLED_BY, and put the read on the base info (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give ENABLING its own reverse edge family, the one relation that lacked one (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the corporation its HQ-building registry, the shrine pass's sibling (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct the blocked-set diagnosis -- two of the three "missing machines" exist (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): answer the building prereq reads from the enabler's reverse index (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): retire the info-replacement hook, and clear the tractable CvGame/widget census (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the tractable CvPlayer/CvTeam census, and cut the coastal route accumulator (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the upkeep cluster -- free allowances and bucket modifiers onto the cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the unit-upkeep cut -- the empire buckets recompute over live units (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record that empire unit upkeep is an ordinary maintenance-shaped receiver (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read tech dependency forward off `enables`, and drop three duplicated gates (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): answer "does this candidate need this bonus" from the bonus's own reverse index (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): relay the network bonus count, and clear five CvPlayer legacy clusters (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): decide a building's obsoletion fate on the tech fact, off its own edge (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): CvCity compiles clean -- restore the derived bonus count and the typed-free specialist read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): dissolve the commerceHappiness family, and correct its stale savemigration note (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the last CvCity info reads -- vote-source gate, religion decay, population growth (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): resolve the bonus-conditioned build rates through the valuation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the building its construct sound, and cut two more roll-down double-counts (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): resolve the building wellbeing what-if through the valuation, and cut the no-op religion walks (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-point the shrine / corp-HQ FKs, and cut the per-religion commerce decomposition (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve the superseded-building set from the enabler's own reverse edge (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): convert the bonus-keyed defense read, and cut the dead corporation wellbeing scans (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): repair a botched earlier edit, and fix the mechanical type errors in CvCity (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the second CvCity double-apply (doHeal) and the remaining write-only accumulators (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): retire the legacy building PLACEMENT gates -- CvCity stops truncating (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill the setupBuilding first-build DOUBLE-APPLY, and the dead building tags with it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the building-health store's accumulator pushes, and de-duplicate the feature-health what-if (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the CvCity wellbeing per-source decomposition maintainers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): retire the CvCity per-source yield/commerce decomposition accumulators (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): nuke the specialist extra-commerce accumulators -- all three planes (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the free-building refcounts, and clear processBuilding's dead reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give a grants entry its scope, and place the free building on both legs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curate the free building as a grant at empire scope (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): rule the free building a GRANT, and scope the empire-scope move out of the rework (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the bonus-keyed building-yield entry -- it was done before it was written (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): era advance announces the fact; the free specialist is a trigger consumer (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): evaluate existedFor -- age gates stop applying from turn 0 (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete four todo entries the tree says are already done (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the schema-only building EXTENDS relation; rename the instance-limit read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fire the era-advance specialist off the spine; cut its accumulator (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-home the era-advance free specialist onto the trigger plane (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the trait's specialist rows as an entry list; drop the dead building leg (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-point the empire trade-route count; drop the unauthored world fan (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fold militarySupport onto the military tag; drop the dead per-civ unit name (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-point the groupSpawn consumer onto the info's own rows (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the CvUnitInfo animation data and the keyed workRate / heal reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the trap residue and the keyed CvUnitInfo combat reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the promotion reads in CvUnit's AI region; cut two dead accumulators (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move the flanking consumers onto the class axis; drop setSpecialUnit (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): convert the promotion read surface in CvUnit.cpp (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): nuke the processPromotion residue -- one requires gate replaces the prereq battery (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): retire the promotion-side hide-and-seek tables too (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish processUnitCombat -- skills, underworld, keyed domain; retire the hide-and-seek tables (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): convert the processUnitCombat battery; cut endurance + poison (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the last two CvPlayerAI danglers -- feature yield, heritage era-commerce (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix the keyed reads, carry contexts in the eval ctx, cut the specialist accumulators (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): rule CvTeam the tech bridge -- the context lives on the player (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-home terrainDoubleMove/featureDoubleMove into the movement family (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): close the unitcombat info's group-getter gaps; clear the last skill reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the keyed entry-list reads in the promotion/unitcombat valuations (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): rule terrainDoubleMove/featureDoubleMove into the movement family (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the promotion skill blocks; drop the revoke halves (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): walk the promotion/unitcombat modifier-family reads onto the group getters (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix the victory dangler -- it was never blocked (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): walk the promotion + unitcombat AI value getters onto the rebuilt infos (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-key flanking from UNIT onto UNITCOMBAT (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): rule flanking onto the UNITCOMBAT axis; retire the strength non-question (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): collapse the promotion hide-and-seek evaluation onto the block (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop promotion evaluation from the production decision (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): walk CvPlayerAI -- civics, policies, edges and the wellbeing what-ifs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): walk CvPlayerAI -- the civic valuation cluster (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): walk CvPlayerAI -- the info-consumer clusters (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): rebuild the citizen-juggle bracket, and clear CvCityAI (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clean up the old invisibility evaluation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the hideAndSeek block, and make vision an actual family (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the hideAndSeek engine wiring the data now outruns (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give hide-and-seek its own block, and its method a skill (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): value a building through the specialists it improves (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): ask `requires` what an entity needs, precisely (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): existedFor is GAME YEARS, not turns (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the post-sum commerce doubling, and show the hole (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): purge commerceDoubleTime from identity (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): name what CvCityAI's remainder actually needs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give CvCity back its two-phase read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): value a tech by the DELTA, and split unlock from improve (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the free-specialist family across CvCity and CvPlayerAI (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): close the last re-pointable CvCityAI reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): work the CvCityAI census down by group (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the free-specialist read its scope axis, and cut the push feeds (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): make the untyped free-specialist bucket an amount, and read it off the cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fold the area yield modifier into the empire one, and drop two dead reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): global warming goes with the attics despite carrying an off-switch (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): split the ifdef candidates into off-switches and attics (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): name the one false positive the ifdef-attic test has (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): stop valuing the conditioned trade-route deposits, and delete the ifdef attic (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): ask a building's own entries whether it is worth considering (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read a building's keyed production off its own entries, not the registries (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): let One City Challenge remove the wonder limit, as its siblings already do (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read an improvement's air defense, upgrades and caps off the rebuilt info (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): ask a corporation for what it names, not the registry for what it might (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read a victory's thresholds off its own condition block (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the civic upkeep class off getUpkeepLevel (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move the civilization reads onto the rebuilt surface (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read a promotion's combat-class lists off the vectors that hold them (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move the unit-combat option bar onto the entity gate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the SizeMatters ranks off the section that holds them (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the building its art shim, and re-point culture distance (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear dead-mechanic and broken-edit compile debt (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): make the whole defense family one unit -- percent (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the defense cluster's half-cut members (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): treat power as the amenity it is (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): make animal border-ignoring option-derived, dropping the FERAL tier ladder (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the withdrawal cut, and drop the carried-cargo stat contribution (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): make the save-migration ledger checkable, and repair what it was claiming (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the dead building legs of commerce-flexible, hurry and power (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): take the rank-up mechanism back out, keep the model (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record that SM rank is promotion-carried, not a stored field (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): build the rank-up mechanism, so a ranked build is one number away (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the unit training-pace composition one home, beside the building's (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the building cost-band composition one home (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve the building `cost` section (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the full-heal payload off its trigger entry (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-point the building defense reads onto the kind axis (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): answer the building focus probes off the entry list (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move the CAN-I-EVER bar to the enabler, and announce options + difficulty (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): make the additions overlay part of the write, not a step to remember (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): close the building-value EXPERIENCE block (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): let one build report every broken TU, opt-in (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): route the promotion game-option gate through the one evaluator (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-point the classification and unit-info census reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-point the building-info scope-fragment reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the scope-fragment disposition for the compiler census (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wire the building-commerce and improvement-yield event legs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): restore the Python event grant store, standardized (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): reconcile the savemigration ledger against the tree (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): sweep the CvUnit half-cut accessors from the migration ledger (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): unit identity renames, and start unpicking the CvUnit half-cut chain (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct the upkeep tombstone -- Size Matters was not the fault (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill the per-unit upkeep percentage; flat upkeep only (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill the per-instance unit build-cost ramp (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read air, first-strike, collateral and capture off the resolved plane (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the combat family off the unit's resolved plane (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): stop the commander injecting itself into a unit's own stats (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the unit resolved plane the combat family, commander-free (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move the remaining unit boolean abilities onto the classification reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the CvUnitInfo passability and identity clusters (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): retire the info-side named CLS_HAS getters, receiver by receiver (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): collapse the per-key classification reads onto ONE parameterized read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): complete the unit skill surface the last commit left half-cut (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move the unit skill and tag reads onto their shared surfaces (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the rest of the CvTechInfo census cluster (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): collapse the trade-route profit accumulators onto the roll-up (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the team corp-revenue accumulator onto the union that already served it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): restore the trait data, and stop a curator that produced nothing from clearing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): make `enabled` a first-class mapping field, and re-home the invented trade families (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the CAPABILITY domain its consumer home, and rewire the tech gates (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the era worldGen shell from the curator and the reader vocabulary (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the CvEraInfo census cluster, and fix the era anarchy miscurate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): repair the six mis-placed group reads from the rate sweep (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the yield and commerce rate twins onto the group reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the bonus-keyed building-yield block as a scan-and-scan rewrite (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): materialize a building's population and free-tech pulses from its grants (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve a building's obsoleting tech from its own obsoletedBy edge (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read a unit's base strength through the scalar, and pass plot culture at native scale (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-point a build's gold cost and an improvement's plot culture (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): generalize the assign-work plot trigger to any change in the workable set (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): spec the citizen-assignment re-check as a spine consumer, with its trigger set (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the citizen-assignment re-check as a call-site question (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the religion-happiness accumulator chain; the cascade owns the term (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): name the amenity apply sites, and the radius override as a live refcount bug (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read a victory's win-rule flags through the one parameterized condition read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-home the five DOMAIN_IMMOBILE units onto the medium they operate in (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read a unit's DOMAIN off its own entry, not through its tags (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the employed-population counter -- only plots and specialists are staffed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): feed the heal-as unit-combat list from the unit's own heal rows (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read a building's free-specialist and religion deposits off its own entries (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the city worked-plot yield sum as the yield cluster's keystone (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the building-cost accumulator whose writer the curator already re-homed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): read the building-keyed buildRate off the source's own entries (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the per-specialist bonuses author at empire.cities, and the gather grows the cities fan (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the SPECIALIST count aggregates through the tally, local stays local (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wire the SPECIALIST + IMPROVEMENT count domains, and sweep the migration ledger (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the keyed improvement-yield accumulators, and read unit buildRate off the entries (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the tech-gated building yield/commerce cut (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the ranged-bombard engine half and sixteen legacy push accumulators (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix the building curator's revolution kinds, anarchy scope and the dead airbomb tag (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the RANGED bombard from the AI, keep the defence grinding (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the bombard DROP on the entries that already own it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): rule ranged bombard + DCM dead, and record why (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the LEADERHEAD reads move onto the rebuilt info's parameterized axes (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the VOTE reads move onto the rebuilt info's parameterized surface (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the last two unit-info stragglers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the unit-info tail -- granted promotions/buildings, bombard, cargo asserts (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear the unit-info tail -- passable, targets, defensive bonus, vs-unitcombat (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): serve UNDERWORLD from the infos that author it; record the RBombard gap (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI's unit BUILDS, SPY and GREAT-WORK reads move onto the rebuilt info (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): feed HEAL from the rebuilt infos, leaving the mechanic untouched (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI's per-member COMBAT reads move onto the rebuilt infos (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): restore the live domain read on a UNIT receiver (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI's unit DOMAIN reads move onto the tag view (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI's unit COMBAT-modifier reads move onto the rebuilt info (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): state the nuke-range test forward, without naming the dead sentinel (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI's unit AIR reads move onto the rebuilt info (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI's unit STRENGTH and WITHDRAWAL reads move onto the rebuilt info (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI's unit MOVEMENT reads move onto the rebuilt info (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI's unit boolean reads move onto the shared skill surface (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the promotion/unitcombat skill and combat reads move onto the rebuilt infos (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unit AI's bombard/collateral reads move onto the rebuilt info (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): AI_unitValue reads its OWN vs-unitcombat entries, not the registry (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the dropped PROJECT victory-membership as a curator item (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the PROCESS registry scans read the maintained frontier (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the PLOT carve-out on the registry-scan class (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): name the registry-scan class as its own worklist item (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the promotion-value registry sweeps read the promotion's OWN rows (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the instance-CAP reads onto the allowed section (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unitAI-membership reads onto their successors (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the scale-INVARIANT half of the getYieldChange class (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the info-receiver domain reads onto the tag composition (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the last dead prereq reads in CvPlayerAI (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): AI_baseBonusVal fully off the dead getters -- building + project halves (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the valuation hypothetical, and AI_baseBonusVal's unit half on it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): verify the todo against the tree -- delete what is done, re-frame what drifted (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct two enabler doc claims the tree disproved (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move three CvPlayerAI consumers off dead prereq getters (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AS-IF-HELD overlay + its gate twin (enabler par.8) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): unit-combat extra strength is a PERCENT, and it is a combat-family deposit (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the keyed read its TARGET-AXIS filter, and drop the axes with no data (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the keyed entry-list read, and the consumers that needed it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI building valuation asks the enabler and passes context (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): clear every legacy getter read out of CvGameTextMgr (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill the trap mechanic (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): corporate maintenance is its own expense, not a city-maintenance component (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill the constants the deleted maintenance formulas were the only readers of (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): maintenance stops being special -- the formulas become authored deposits (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): mint the vocabulary maintenance-as-deposits needs -- one token, one predicate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop a duplicated maintenance block from savemigration.txt (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the empire's maintenance total is a RECEIVER SLOT, not a cache beside the package (flabbert)
- docs: record the culture overflow, its silence, and the owner-stated consequence (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): make the whole culture surface int64 -- late-game overflow is real, not theoretical (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): widening is SOFT -- the save READER absorbs the narrower form; and the building health/happiness reads go to the cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): city culture was OVERFLOWING int32 -- widen it, and delete the guards that hid it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): widen the cascade AMOUNT plane to 64-bit (width is per unit, like scale) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): maintenance onto the cascade COMBINE, and the mark hole closed (flabbert)
- AGENTS: do not build unless hunting bugs (owner ruling, twice given) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the cascade percent stack was being discarded -- fix the combine to spec (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the last legacy maintenance maintainer in processBuilding (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): complete the maintenance cut -- everything maintenance is now cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the legacy city-maintenance computing onto the cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): name the maintenance dirty cluster as a NUKE, not a note (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wire the CITY status -- WLTKD is a one-turn status, and its bool was the legacy shape (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): STATUS is a SCOPE concept -- unit, player and city, one model (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): statuses are OPEN BY DESIGN -- "when we find more, we add more", so it is not a todo (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unit STATUS store -- and it absorbs the immobile timer, which was it all along (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): paralyze is not mapped AT ALL -- the status block is greenfield, not a migration (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): paralyze is a STATUS, not a skill -- revert my misclassification, spec the model (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): restore paralyze -- I purged a LIVE mechanic on a "nothing authors it" argument (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the promotion help's SKILL reads onto the shared surface, grant-only (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the promotion LINE ACCRUAL -- compounded buffs, derived at load instead of scanned per hover (flabbert)
- add verify-worklist-docs -- make state in the worklist unsayable, not merely forbidden (flabbert)
- increment the rollerskating counter -- four rein-ins in one session, all mine (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): nothing gates the Cy disconnect -- a dead legacy binding is an outlaw, shot on sight (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the todo becomes a literal worklist -- 785 lines of STATE out, 553 of them (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix the curator instead of building around it -- workerTrade + militaryTrade fold to `tradable` (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): one home for the skill reads -- four TUs had reimplemented the same family (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the adjacent-research mirror -- the enabler already maintains it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI stops scanning the database to filter -- the enabler hands the set over (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): build the free-bonus event store the ledger promised, and publish CyEnabler (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wire the leader-trait READ, so filling the slot actually does something (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the leader-trait blocker moved from the DATA to the READ (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): leaderheads carry empty traits/complexTraits slots -- so modders can fill them (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): vote role reads, and two dispositions recorded rather than guessed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): more census -- cargo, combat class, terrain yields, and a dead obsolete plane (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): work the census -- five symbol clusters, and one whole mechanic cut (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct the hide-and-seek census -- it is an accumulator cut, not a sweep (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the build-list filters/sorts are wired -- the todo entry was stale (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the 7 orphaned Cy python loaders (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the vision valuation reads, AI included (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a feature change never refreshed line-of-sight -- the masked zero is gone (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the handicap rewire is done -- delete it from the todo, keep the lesson (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the rest of the handicap consumers, including the AI ones (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI loops are ordinary consumers -- stop saying "AI debt settles last" (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the barbarian-defender count was reading 800, and it spans three files (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): improvement defense + route yields onto the new surface, and the inversion goes the RIGHT way (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): unit grants/heritage read as GROUPS, not by index (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): specialist XP is KEYED -- give it to the units that hold that combat class (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): three genuine arity fixes -- and one that only LOOKS like one (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the commerce dirty-cache purge -- the cluster is gone from the tree (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): CvCity::getCommerceRateTimes100 becomes a bare receiver read too (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): purge the player commerce dirty-cache cluster -- hand-wired invalidation the spine retires (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): getCommerceRate becomes a bare receiver read -- and a correction to what I call "live" (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): 24 more orphaned wellbeing accumulator pairs, on both CvCity and CvPlayer (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the project happiness/health push -- the half-migration in miniature (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the project world-wellbeing push -- the empires fan already lands in each player's package (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct my own disposition -- the project world-wellbeing data was never mis-scoped (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the build-list tooltip and the AI now weigh the SAME number (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the CIVIC what-if pair -- its replacement needs a mechanism that does not exist (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete totalGoodBuildingHealth -- the parallel city/area/player sum, with no consumers left (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the improvement-yield-change accumulator, keeping its DRAIN (the tag cannot be soft-removed) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the CvArea wellbeing + free-specialist accumulators -- there is no area scope (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): nuke the dead wellbeing accumulators -- 18 functions over members the headers already dropped (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): settle the wellbeing cluster's disposition ONCE, and kill the comment that forces a re-derivation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a consumer never walks an info's keyed list to ask a per-item live-state question (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the corporation per-bonus rate is one deposit, not a rate times a hand-rolled loop (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the maintenance CONFIG reads, and the colony cap was a percent wearing a count (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the maintenance what-ifs go on the valuation, and the home/other twin collapses (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record what the maintenance cluster actually needs, before anyone re-points it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the bonus-keyed accumulator family, and the Cy bindings that were its last callers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the last two accumulator maintainers go, and the orphans they were feeding (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the wellbeing verdicts are DELETED, not repaired -- the channel IS the level (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the wellbeing verdicts are x100 native again, and the cluster agrees end to end (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): processBuilding keeps only the legs that are not modifier deposits (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the four wellbeing VERDICTS read the cascade's channels, not 100 accumulators (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the wellbeing verdict is the next hub, and the readiness check now passes (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AI reads experience off the compiled entries, not the cut accessors (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the free-experience cluster was ONE sum split eight ways, and the split is gone (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): what a building hands to its CITY is an amenity, not an attribute (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): insidiousness and investigation are UNDERWORLD on both planes, never espionage (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): `tamed` and `wild` are tags; the spawn test asks for wild EXACTLY (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unit classification booleans read their blocks, consumer-side (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the enablement question is asked FORWARDS, off the source's own edges (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the building boolean cluster reads its attributes bitset (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the mission queue resolves its mission ids by NAME on load (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): DCM air bombing is removed whole (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the one-shot property held path goes, per its own ruling (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the world-scope project authorings become the empires fan (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the AREA and GLOBAL wellbeing legs are ONE slot, so they are read ONCE (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the property carriers that lost their container in the info rebuild (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the trait bonus-wellbeing leg is the cascade's, not an accumulator's (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the keyed production reads walk what the entity authored (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): one consuming-system calc for the trait-selection verdict (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the civilization-trait path dies with the wonders that used it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a text getter names which side of the boundary it is on (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): parseTraits keeps its blocks and loses its sub-blocks (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the unit help composers — the structured entries already do the lifting (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unitcombat/promotion help composer DELETES rather than ports (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): COMBAT_LIMIT was missing from the vocabulary — the data authored it, nothing read it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the KEYED COMBAT read — one walk, six consumers, no registry enumeration (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move the promotion/unitcombat consumers onto the rebuilt surface (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): percents are not x100 — readJson owns the scale, calculations own none (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): move the AI + build-list consumers onto the enabler/valuation surface (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the plot group can say WHICH bonuses the network holds (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the city AI's unit-prereq scan and hurry pick go on the enabler (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unit AI's spread and build loops read their own bounded sets (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the `spread` block is a keyed map -- read it, never sweep for it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): tech TRADE reads the frontier; the dangling per-tech trade flag is cut (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the tech pickers walk the frontier, and the beeline stops overreaching (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): canEverResearch reads the enabler's own static-exclusion plane (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the remaining tech-prereq sweeps go on the enabler edge (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): corp obsolescence is KEPT capability, not dead surface (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the tech valuations ask the edge too (enabler F2b, tech plane) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the building-evaluation loops ask the edge, not the database (enabler F2b) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): state the bonus residency target from the spec, not from my invented fixes (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct the traded-bonus record -- two halves of `connection`, not a mirror chain (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): back out the traded-bonus context swap -- the source is the PLOT GROUP (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the building evaluation reads state through the contexts -- it is now clean (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the vicinity read goes through its ONE home, not a per-bonus re-derivation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): finish the building evaluation -- forward off the edges, gated on the frontier (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): nuke CABV -- the full recalc of all the things, and its cache (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): stop forcing the info surface into legacy -- move the AI loop instead (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wire the what-if valuation -- the wellbeing half, off ONE group read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the getter cut comes before the Python layer -- measured, and classified (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the two locals the route composer conversion orphaned (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-measure the todo against the tree -- two sections done, two claims wrong (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the callback keep has a NAMED successor -- kept through 430, not forever (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the Python cut is DIRECTIONAL -- reads die, callbacks are KEPT (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): nuke the Cy BINDING surface -- 23 interface/loader files, registration and all (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cutting a Cy binding wrong is cheap -- and the repair REPLACES, not restores (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): sweep the dangling Cy info bindings -- 494 corpses cut, the surface compiles (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record WHY the Python kill is hard -- it is a forcing function (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): name the ACTUAL Cy prohibition -- and delete the one I invented (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the dangling getTechMovementChange binding -- a corpse is not a whole-cut (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the pedia composers RENDER movement entries -- and fix two ctors I broke (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill getMovementCost -- the substrate serves the movement FAMILY (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the movement fix is a DELETION, not a re-body -- correct my own framing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): close the cross-curator verify list -- 5 claims resolved, 1 real defect found (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a promotion adds cargo SPACE, never PERMISSION -- an intentional divergence (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a cargo restriction is the CARRIER's and governs its whole hold (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-home `captures` and `cargo` out of identity -- both to their own families (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): union a unit's combat-class tags at load -- the engine half of the tag re-home (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unitcombat purge is OUT of 430 -- record it where it reads as a todo (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give the identity tag ONE home -- the unitcombat, not a baked copy per unit (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the hide-and-seek contest is wired -- drop the note saying it is not (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the per-type intensity getters -- masked zeroes become the census (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the one place the vision cut is too quiet (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wire the hide-and-seek contest -- concealment against detection (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): derive the hiding-method tag, never table it (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): collapse hide and seek onto the vision family -- 13 tables to 2 kinds (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): write down what hide and seek IS -- intent, not a build order (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): hide-and-seek stays where it is -- owner-held, not an open task (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the vision todo measures what is LEFT (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): game text consumes RENDERED ENTRY LINES -- vision is the first family across (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wire the vision read path -- the budget walk replaces the tier machinery (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): unit baseline sight, edited by unitcombats -- via _additions, not special cases (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): THE VISION SCALE -- one plot of open ground costs 100 (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): create the vision FAMILY, and cut the accumulator that never worked (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a real vision system -- vision, elevation, obstruction (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): vision takes movement's shape exactly -- scope carries it, no member (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a building's sight range is a vision STRENGTH, not identity (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the radius override becomes the adds3rdRing attribute (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): only one radius override actually does anything (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the city workable radius is PURE STATE -- no family needed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): mark the identity count as scope, not a defect tally (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the last four identity keys traced -- only one is genuinely open (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): controlPoints is the commander's per-turn budget, not a magnitude (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): espionagePoints is the espionage COMMERCE channel, not an unplaced magnitude (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): put the cargo tag ruling in modifier.md, where the mechanic lives (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the cargo "what" restriction is a TAG predicate (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cargo and vision already have homes; SM space DERIVES from capacity (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the identity re-home measures what is LEFT (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill the route flat-movement mechanic (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): popDestroys becomes a population trigger -- the plot hears its city (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): movementCost IS the movement family (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the substrate held booleans move onto the COMMON structure (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the substrate held-boolean item measures what is left, not what moved (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): plot substrate gets its own `characteristics` block (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): identity carries NO effects (owner) -- and the data does not obey it yet (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the inert test fails closed on identity too, and covers every curator (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curators skip dead things -- a mechanism, not a hand-kept list (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): nuke the building counter-damage mechanism (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): counter-damage -- if we want it it is a trigger, until then it is nothing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop building counter-damage from the data -- it is a trigger or it is nothing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): counter-damage stays engine-owned -- trigger-SHAPED is not a re-home reason (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the vicinity flip is emitted -- what is left is the parallel machine (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the wonder-category cap is SPEC, not a completion record (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): announce the ACTIVE half of the vicinity-supply fact (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): a self-heal is the fossil of a missing emit (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the active-set ripple is a second propagation mechanism (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the operate-index convergence is cheap -- measured, not inferred (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): sanction the file-anchored prefix, ban the free-floating one (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the dead bucket names from the todo (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): spell out the enabler's cryptic file-statics, and record WHY the rule exists (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): correct the enabler reverse-bucket item against the tree (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): rebuild CvOutcomeInfo onto the exemplar surface (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): rewrite both indexes for the restructured tiers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the roadmap carries design + rulings only, never status (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): dissolve the enabler/perf plan docs into their specs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): dissolve fixed-point-conformance + structural-cleanup (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the unitcombat purge is gated on tags taking over identity (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): tags and unitcombats coexisting is sanctioned, not a half-state (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): dissolve unitcombat-distillation into engine.md + the todo (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): grants-machine + start-packages become specs/triggers.md (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): legacy maps move out of plans/ into reference/ (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): dissolve data-migration-remaining.md into the specs and the todo (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): dissolve info-rebuild.md -- rulings to the specs, what is left to a todo (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): spec + a short bulleted todo, never status woven into docs (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the emit surface is wired -- correct the stale severed finding (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the flammability rebalance is landed, in both halves (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the getter consolidation is known work, not the primary focus (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): outcome requires nests inside the build timing clause (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): purge the two dead sweep maps, promote their surviving rulings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): compiling is not a gate, and wired outranks correct (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the gate stage for civics, processes and builds (enabler open item 2) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): One City Challenge removes the wonder limits rather than rescaling them (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the per-city wonder-CATEGORY cap gate (enabler open item 3) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): attribute the scale rule to DEC-fixedpoint-x100 instead of restating it as a finding (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): name the trade-route fold as THE EDGE, and generalize the x100 audit rule (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the x100 semantic audit (item 21) -- one loaded trap removed, two contracts stated; item 10 closed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): substrate type facts carry the departing value; both directions routed (item 22) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the promotion SM deltas all apply (item 19) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the SM base ranks stop being trusted from the save (item 3) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): item 10 -- the five blanket masks verified done as specified (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): item 3 -- the "derived twice" premise is false; the real defect is that the copy is serialized (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): item 21 -- rename half verified done; the x100 audit needs a non-grep method (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): jsonReadFkMap re-implemented twice, both copies removed (item 16); item 9 verified (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the enabler's sets reach every trigger eval ctx (item 8) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the channel bit budget fails loud in the shipped build (item 10) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the departed empire is marked on a plot-owner flip (item 10, the missed invalidation) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the Json name-fragment leaves the play-time surface (item 17) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): mapFrom idempotency complete -- the clear-list gaps + specialist ordering (item 13) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): mapFrom idempotency -- shrine feed clear-first, building identity no longer early-returns (item 13a/b); item 12 verified (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): post-load info mutators removed (item 20); ONE SM group multiplier (item 3, multiplier half) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): ledger -- item 20 verified and re-aimed at the live mutation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the map-appearance roll leaves the info (item 11) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): ONE load-derivation home -- doPostLoadCaching dissolved (item 27), heritage memo cut (item 4) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the UNIT plane -- resolved values, the source savemigration promised (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): info-rebuild ledger sweep -- property feed, area leaks, the ABI test, substrate routing (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-cut the accumulators the clean-slate revert restored; CvTeam onto the cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): free promotions consolidated onto the trigger entries -- one applier, every route (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the trigger engine (grants folded in); cross-module includes qualified; the PCH builds again (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the legacy availability API; trigger-plane fixes; relax AI enablement weighting (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): queue-excluded buildings are placed unconditionally, dormancy decides (owner ruling) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): CyEnabler -- the new Python surface as its OWN file, not a widened binding (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): prepare the Cy bindings -- the new availability surface reaches Python (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): nuke the hand-rolled canConstruct caches (all three now gone) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): allUpgradesAvailable is a duplicate of the enabler's closure (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): upgrade -- the unit asks, and it is an AI-loop concern (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): upgrade resolution belongs to the unit context (owner) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): nuke the hand-rolled canTrain cache (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): hoist the anywhere-fan out of the whole-database loops (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): consumer sweep -- the player-scoped construct/train calls re-homed (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): consumer sweep -- the city-scoped construct/train verdicts (35 sites) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the first enabler attempt's debris -- 8 calls into thin air (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): roadmap -- why the info redesign was forced (the enabler's first attempt) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): research queuing -- the picking logic keeps its own EVER predicate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the enabler's boundary -- tech pathing belongs to the picking logic (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): consumer sweep 1/3 -- canResearch disconnected (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the availability READ surface -- the enabler becomes reachable (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the enabler graft -- the "can I?" machine gets its host (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): roadmap -- the group-read scope list drops area (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): area is not a scope -- the cascade's area plane deleted (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): unit death -- a function named for killing now only kills (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the emit surface -- Tier 1 facts + the unrouted predicate marks (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the access surface -- group reads + the endpoint oracle; recalculateModifiers deleted (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): City/Empire contexts converted to event-built stores (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): contexts built purely on events -- PlotContext becomes a state store (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the area model -- resolution rule, the recalculated fact, and two engine defects (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the consumer order -- design surface, contexts, THEN the AI calls (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete the legacy grant blocks the grants machine owns (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-wire the DOMAIN emit surface -- the spine has facts again (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): remove TestCode + the earthquake events (owner rulings) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): CvWorldInfo cut over to JSON -- the last XML-loaded info type (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): audit remediation -- the live bugs, the string surfaces, the marking holes (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the adversarial audit -- stage 1-3 claims re-verified, ledger + owner rulings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curator fixes -- corp maintenance descaled x100->human; process conversion re-homed (item 18) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curator micro-fix -- tradeRoutes count memberless; routes kind retired (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the info toolkit -- one reader (loadJson), compile pass + CvInfoKinds, Json-prefix rename sweep, general reverse pass (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the info-surface contract -- patterns/json/contexts hardening + the 28-ruling enum-walk log (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curator batch 4b -- free-upkeep kinds normalized to free-amount sign convention (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curator batch 4 -- city-limit above-form, route-yield channels, bigot entry-qualifiers, free-upkeep resolution + regen (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curator batch 3b -- wellbeing conversions (slider-rate/city-limit/culture-percentage/non-state-religion) + handicap ai era config + regen (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curator batch 3a -- perEra decomposed to per-site ai deposits with per:"ERA" + regen (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curator batch 2 -- tradeRoutes/costs unification, headquarters+IS_FOREIGN conditions, wellbeing conditionals, healing/perEra folds + regen (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curator rework -- grants/triggers split, strength/combat split, underworld rename, per-scalers, IS_HOME_AREA, text->identity + regen (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): lift the grouped-scalar vocabulary to a shared header (CvInfoScalarKinds.h) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): rebuild CvBuildingInfo to the coherent object -- excise the legacy-getter mirror (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): CvBuildingInfo info-out cutover -- x100-native + per-group valuation endpoints (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): context layer -- PlotContext (forwarding) + EmpireContext.policies union maintenance (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): coherent-getter naming (typed enums, spelled-out context params) + purge CvBuildingInfo dead stubs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): contexts -> forwarding model (store only the unique aggregate) + document the layer (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): CityContext + EmpireContext -- per-scope isolated live-state objects, event-driven (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): CvBuildingInfo coherent surface + the CityContext state object (flabbert)
- docs: lock the coherent-surface blueprint for sane infos (flabbert)
- docs: define the sane-info target shape (make the infos sane, step 1) (flabbert)
- docs: consolidate to current truth for the cascade-rebuild clean slate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) rebuild: archive the dead modifier substrate; rehome what was genuinely shared (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) rebuild: revert the engine game-object classes to main -- the clean slate (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) rebuild: one consumer per system -- the enabler gets its own spine consumer (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) rebuild: separate the five machines out of Sources/Cascade; purge the endpoint surface (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): keys only where needed; world is config; unit is resolved values (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): uniform packages on CvPlayer + CvPlot; `per` routed through the one resolver (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the uniform packages land on CvCity (the two dictionaries, on the one component) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): resolve the slot onto the compiled deposit; stop rebuilding CvDerivedCache (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): strip the storage back to two dictionaries; standardize the info data read (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): materialize each info's deposits into channel/position ints at load (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): DEC-new-getter-surface -- reusing a legacy getter IS the half-migration mechanism (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): load-time address resolution -- strings to channel/position/scope ints (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): split the civic/trait scalar walk into per-source helpers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the channel index + the ONE uniform package type; wellbeing is four channels (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): DEC-uniform-cache-shape -- one cache type, one invalidation, receivers cache the sum (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the three drift detectors + the half-state-doc warning in AGENTS.md (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): record the ORIGIN RULE -- the pure cascade design -- and the one-shape requirement (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): give CvArea its own scope packages; fix the maintenance decomposition drift (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the scope packages are FOUR bespoke structs where the spec says ONE uniform format (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): locate where the AREA scope's sums actually live (defines the package fill) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): every scope carries packages; world/team/area are modifier-only (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cluster A mechanic spec -- the x100 chain, then the wiring (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): the fixed-point CLUSTER map; ban building on the existing Python bindings (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fixed-point conformance -- commerce happiness carries x100; no discrete carve-outs; the standing worklist (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): derive building obsoletion from the team tech list; clear stale logs at session start (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix the special-building obsoletion double-count; cut the A9 commerce-happiness accumulator (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): special-building obsoletion onto the obsoletedBy edge; reconcile the curation-gap docs (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) F3: group-1 grant applies + the city/capital lifecycle emits (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) F3: the grants machine APPLIES -- per-turn provisions, building first-build, free promotions (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): second-wave uniformity info cutover (11 types -> JSON) + save/gold/group fixes (flabbert)
- add data order (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the bonus-modifier legacy caches onto the cascade; add save.md core spec; settle the soft-remove (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): kill CvExeTrace instrumentation, restore eaten render calls, reconcile drifted docs, purge dead legacy (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) F5: property-band operate-dormancy -- the watermark crossing detector (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the astrological/ancient-way trait-wonder system; remove CvInfoReplacements; self-complete complex traits (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): restore provides.bonuses supply QUANTITY (owner-specced, regressed to a list) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) curation fixes: 3 audit mediums (military tag, captive stats, settler crime) (flabbert)
- post-curation additions layer + early-game flammability reducers (flabbert)
- building curator: rebalance PROPERTY_FLAMMABILITY (positive /5, rounded; negative unchanged) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) F7: the flagged-unitcombat remainder (2nd-pass tag mappings) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) F7: expose the classification surface on /state/info + /computed/tally (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): emit unit MISSION_CONSTRUCT buildings as the `constructs` outcome verb (off grants) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) F7: purge 15 genuinely-dead unit-combats (conservative, owner-approved) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) F7: emit unitcombat-derived identity tags onto units (first pass) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) F7: the IS_<TAG> predicate + per-tag tally (the cascade query surface) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) deadwood: remove 3 zero-caller cascade orphans (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) deadwood: remove 20 dead CvTeam capability-counter members (flabbert)
- **fps:** kill per-frame billboard log I/O + human combat-str cache bypass (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix cascade promotion over-offer (+ outcome JSON, F0 crutch, oracle strip) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curate unitcombat outcomes to the clean verb schema (shared emitter) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): curator emits clean, compilable inline outcome Python (dedent fix) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): migrate outcome DATA to clean JSON (curator owns the conversion) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): re-model unit outcome/actions to the verb-per-payload vocabulary (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): lock the outcome payload vocabulary -- `constructs` a building (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): fold the unit-model rulings into skills.md/tags.md glossaries (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): memory-footprint review + legacy-cut worklist (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): restructure unit data model to spec (curator + poco + json.md) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut 8 CvPlayer wellbeing-feeder accumulators onto the cascade (flabbert)
- json update (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): drop the 344 redundant culture unit-combats (identity owned by the culture BONUS) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): end-state -- unitcombats become pure stats-vs-TAG DRY bundles; promotions ref tags (owner) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): keep BOTH unitcombat + tag -- tag is additive identity, combat holds stats (owner) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): purge method -- map-obvious/flag-unsure + collapse duplicates (owner) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): distillation tag mapping is a first-pass, not perfection-gated (owner) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): refine distillation plan -- scope, tags-vs-unitcombats model, memory-win purge (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): plan the unit-combat -> tags/skills distillation (required before completion) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): F4 unit-plane -- unit upkeep onto the cascade (unit gather + player recompute-Σ) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): correct F4 step-3 to spec -- keyed classification is BLOCKED on the unitcombat->tags distillation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): F4 unit-plane -- base-strength flats (live-verified via combatEff) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): F4 unit-plane -- general combat percent (held-set cache + live cargo fold) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): F4 unit-plane step 2 -- 13 scalar combat-percent groups onto the cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): F4 unit-plane -- fix type-base double-count; land evasion/intercept/collateral/capture (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): F4 unit-plane step 1 -- withdrawal/firstStrike/heal onto the cascade gather (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): F4 unit-plane build doc (owner-approved design) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): correct stale citations + done-claims to current truth (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): conformance fixes -- specialist wellbeing /100 + canFoundReligion/canHurry legacy purge (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix per-turn build-queue purge (honor canConstruct bContinue) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): unify AI production choice on the enabler frontier (Level A) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): remove the dead canTrain cache, preserve the upgrade-cache invalidation (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): purge legacy availability-gate fallbacks -> the six gates are pure enabler reads (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) F2b: rewire hot AI availability loops onto the enabler LISTED frontier (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the remaining pre-init *Legacy fallbacks -> modifier read-path is cascade-only (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut free-specialist AMOUNT accumulators (two-part seam) -> cascade owns the amount, engine places (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut CvPlayer yield/commerce accumulators free-city/specialist/state-religion/extra-commerce/feature-happiness (CLUSTER COMPLETE) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut CvPlayer m_aiGoldenAge{Yield,Commerce} accumulators (CvPlayer cluster) -- cascade computes them (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): record the CvCity yield/commerce cluster cut (recompute-vs-expose, tradeYield-is-input, setCommerceDirty coupling) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut CvCity commerce accumulators building/tech-change/per-pop (8-10/10) -- CLUSTER COMPLETE (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut CvCity commerce accumulators m_ai{Religion,Corporation,ExtraSpecialist}Commerce (5-7/10) -> recompute-from-source (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut CvCity::m_aiExtraSpecialistYield accumulator (4/10) -> recompute-from-source (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut CvCity yield accumulators m_aiBaseYieldPerPopRate + m_aiCorporationYield (2-3/10) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): savemigration entry for m_aiRiverPlotYield (fix omitted drain tag) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut CvCity::m_aiRiverPlotYield accumulator (1/10, yield/commerce cluster) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the load-time legacy rate FALLBACK -> getYieldRate100/getCommerceRateTimes100 cascade-only (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut wellbeing state-religion happiness accumulator (family b) -> cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut wellbeing FromTech accumulators -> cascade (building-tech iTechGatedNet, specialist bucket) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut wellbeing accumulators (specialist/extraBuilding/religion) -> cascade, full-delete via savemigration.txt (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wellbeing fixed-point x100 conformance (cascade -> consumers, no variant getter) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): plan the cascade fixed-point conformance fix (x100 throughout, reduce once) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the feature wellbeing accumulators onto the cascade (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): capture the oracle-tautology + keep-alive rulings (DEC-oracle-tautology) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): fix empty eval-ctx in the wellbeing decomposition accessors (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): wire improvement happiness into the cascade wellbeing (gap fix) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the area/player building-happiness rollups onto the cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the area/player building-health rollups onto the cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the city building wellbeing accumulators onto the cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): cut the bonus wellbeing accumulators onto the cascade (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): delete-driven legacy cut — defense triad, GP base/national, empire-commerce cluster (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): materialize-at-mapFrom, F0 invalidation completeness, reader-driven save-migration + dead-array cutover (flabbert)
- **order:** per-category _order.json manifests restore legacy id order (curate_order.py) (flabbert)
- **promotion-chains:** the AND-half -- requires.build retention + the poco edge/requires opt-ins (flabbert)
- **promotion-chains:** store-invert PromotionPrereq(Or) onto the prereq's enables.promotions (flabbert)
- docs: the JsonInfo stub census (the hidden-debt inventory) + the day's spec/reference updates (flabbert)
- **coverage:** register the emit_sizematters SM tables in both handled-sets (flabbert)
- **dcm-range:** execute the FULL-REMOVAL ruling -- curators drop every DCM ranged-bombard field (flabbert)
- progress has been made (flabbert)
- **building:** split bPower provides vs bPrereqPower requires; power/freshwater/population dormancy legs -> operate (flabbert)
- Revert "data(bonus-network): attributes.connectsTradeNetwork on the airport class (iAirlift > 0)" (flabbert)
- **bonus-network:** attributes.connectsTradeNetwork on the airport class (iAirlift > 0) (flabbert)
- **enabler:** bonus edges are gate-view, never membership -- root derivation ignores BONUS_ sources; identity.source on bonuses (flabbert)
- enabler([#430](https://github.com/stones2stars/S2S/issues/430)): event-built domains end-to-end + the requires/caps gate (techs, buildings, projects, processes) (flabbert)
- **curator:** record TECH_DUMMY's role — the event-grant parking node, deliberately out of the tree (flabbert)
- **enabler:** zero instance cap joins the root node's never-generated sentinels (drops UNIT_BAND) (flabbert)
- **enabler:** TECH_GAME_START root is curator-derived — the no-inbound-edge rule, never hand-listed (flabbert)
- **enabler:** record the per-domain ENABLE-SIDE-FIRST stage plan (flabbert)
- enabler([#430](https://github.com/stones2stars/S2S/issues/430)): Stage 1 -- enabled techs event-driven + rename off "cascade" (flabbert)
- **enabler:** make the CONDITIONAL-FREE generate tree explicit (§1) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430): remove self-heal blanket, R2 reverse route, rename enabler off "cascade" (flabbert)
- spine: complete + verify the DOMAIN emit surface (emit-completeness pass) (flabbert)
- **F0:** caches emit [CASCADE] rebuilt when recomputed (flabbert)
- **F0:** [CASCADE] invalidate carries the empire (owner,id) (flabbert)
- **F0:** R3 into its own file + [CASCADE] invalidate observability (flabbert)
- **F0:** build the cache-invalidation consumer (R3), staged + verified (flabbert)
- **reseed:** complete the read-driven load reseed emit surface (flabbert)
- **logging:** consolidate all DOMAIN events onto the registered [SPINE] render path (flabbert)
- more updated rollerskate numbers (flabbert)
- update rollerskate numbers (flabbert)
- update rollerskating numbers... (flabbert)
- some more bullshit was added by agents, but keeping for posterity, before starting a clean pass (flabbert)
- Revert "curate(building): split one-time <Properties> out of per-turn .city.flat" (flabbert)
- **building:** split one-time <Properties> out of per-turn .city.flat (flabbert)
- **property:** lock increment-4 translator design (BoolExpr/IntExpr) (flabbert)
- **property:** emit properties.diffuse + changePropagation (keep spread) (flabbert)
- **property:** locked spec for the property source-data migration (flabbert)
- all data loading complete, now to performance pass (flabbert)
- **jsonload:** two-pass JSON load so intra-category forward FKs resolve (flabbert)
- data is mostly in, some python references still missing (flabbert)
- update curated data (flabbert)
- getters [#430](https://github.com/stones2stars/S2S/issues/430): Route consumer sweep -- the proven template for the 18 non-EXE types (flabbert)
- **jsoninfo:** C1001 ICE in CvJsonModifiers.h -- picojson::object is a typedef, not a class (flabbert)
- getters [#430](https://github.com/stones2stars/S2S/issues/430): the 5 EXE-bound info shims (bonus/improvement/terrain/feature/build) + riverSide recuration (flabbert)
- cascade+jsonreader: contradiction sweep -- delete the dead shadow layer, single-implementation consolidation, the generic per resolver (flabbert)
- docs: state current truth only -- strip dated rulings, session logs, supersession trails; reference/ joins the session-start gate (flabbert)
- handover 2026-07-08 (JsonInfo foundation landed; getter wiring next) (flabbert)
- JsonInfo([#430](https://github.com/stones2stars/S2S/issues/430)): the §3.7 unit: predicate qualifier — entry-form + node-form representation (owner-reviewed) (flabbert)
- curators([#430](https://github.com/stones2stars/S2S/issues/430)): retire the banned perMilitaryUnit member — the §3.7 unit: IS_MILITARY qualified cities entry (DEC-conditions-are-predicates) (flabbert)
- JsonInfo([#430](https://github.com/stones2stars/S2S/issues/430)): the composable-unit foundation + the not-to-spec cleanup (owner rulings 2026-07-08) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): retire loadPrune (DEC-entity-gate) + capture the RED-ratchet ruling (DEC-red-ratchet) (flabbert)
- curators([#430](https://github.com/stones2stars/S2S/issues/430)): retire the loadPrune invention — game-option gates re-home to the entity-level enabled/disabled (owner ruling 2026-07-08) (flabbert)
- delete handover (flabbert)
- data update (flabbert)
- curate_unit: emit the two heal gaps (selfHealModifier + noSelfHeal) (flabbert)
- update curators (flabbert)
- update data (flabbert)
- update curators (flabbert)
- updated data (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): the promotion lap closed — owner-confirmed; the SPA seam is the alignment pattern (flabbert)
- cascade([#430](https://github.com/stones2stars/S2S/issues/430)): the promotion memo goes MULTI-SLOT — the SPA contract, per unit, turn-scoped (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): the handover queues the perf-outlier hunt + the derivedcache alignment (flabbert)
- cascade([#430](https://github.com/stones2stars/S2S/issues/430)): the promotion verdict cache — turn-scoped per-(unit,promo); tree renders become map hits (flabbert)
- cascade([#430](https://github.com/stones2stars/S2S/issues/430)): the promotion-tree memo — per-unit halves computed once per unit, not per candidate (flabbert)
- cascade([#430](https://github.com/stones2stars/S2S/issues/430)): the enabler-flip perf surgery — lazy split frontier, copy-free promotion composite, fast canBuild unlock (flabbert)
- cascade([#430](https://github.com/stones2stars/S2S/issues/430)): THE ENABLER FLIP — every gate serves the cascade frontier ("flip it all") (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): the enabler-flip authorization captured — Python-logging pre-step waived (the bandaid ruling) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): duplicate-surface row 10 + the handover reflect the tradeRoutes flip — the city plane serves cascade whole (flabbert)
- cascade([#430](https://github.com/stones2stars/S2S/issues/430)): THE FLIP completes the city-modifier plane — getTradeRoutes serves the cascade (flabbert)
- cascade([#430](https://github.com/stones2stars/S2S/issues/430)): the precipice — scope-package landing + adversarial-review fixes; the cascade serves the whole city-modifier plane (flabbert)
- make graphics paging far less agressive (flabbert)
- **cascade:** scope-packages sharpened from the FULL spec read (flabbert)
- **cascade:** scope-packages design corrected — per-position package isolation + the four-provider law (flabbert)
- **cascade:** the scope-packages rebuild design + the founding-design corrections + the docs gate (flabbert)
- **scalars:** flip REVERTED to legacy bodies + the scalar read/refresh instrumentation (flabbert)
- **scalars:** FOUR GETTER FLIPS — gpBase/gpMod/defense/maintenance run on the slots (flabbert)
- **scalars:** hook map PROVEN (self-heal-off, diverging=0) + the perf census extension + gameId (flabbert)
- **scalars:** increment F — the city scalar slots on the substrate (flips gated on the played-turn proof) (flabbert)
- **scalars:** buildRate keyed walk back on the compiled index — sumKeyed4U (explicit unit segment) (flabbert)
- **scalars:** buildRate CLOSED EXACT — the keyed walk was a flat-unit matcher on percent deposits (flabbert)
- chore: delete the 2026-07-04 handover — transient relay, read and consumed (flabbert)
- handover: 2026-07-04 — every city channel open, wellbeing flipped, the unit-modifier on-top law (flabbert)
- **scalars:** buildRate opened — 4/5 EXACT on first contact (flabbert)
- **substrate:** increment E current — properties 7/7, tradeRoutes attributed, buildRate the one open city channel (flabbert)
- **scalars:** tradeRoutes opened + attributed — cityExtra EXACT, the player remainder is the vote class (flabbert)
- **property:** regen with the multi-source merge fix — the property channel is 7/7 EXACT (flabbert)
- **property:** 6/7 EXACT — the plot-half unit diffusion + per-scaled building sources + a curator data-loss fix (flabbert)
- **substrate:** increment E — the scalar channels opened + fully attributed (flabbert)
- **scalars:** GP-rate CLOSED — the empire-scope building deposits walk the whole player (exact 3/3) (flabbert)
- **scalars:** defense + maintenance FULLY ATTRIBUTED — two more drifted legacy accumulators convicted (flabbert)
- **scalars:** maintenance FULLY ATTRIBUTED — the legacy area accumulator is phantom drift (flabbert)
- **scalars:** gpMod SR+GA terms + the player-wide maintenance walk — gpMod EXACT at P0 (flabbert)
- **scalars:** GP-rate / defense / maintenance channels opened — defense + gpBase EXACT on first contact (flabbert)
- **decisions:** DEC-unit-modifiers-on-top scope tightened — 'full stop', legacy storms enumerated (flabbert)
- **automation:** the unit-movement invalidation storms CUT (DEC-unit-modifiers-on-top, 'full stop') (flabbert)
- **wellbeing:** ONE building pass for both families + the commerce pools (was three 5202-info loops) (flabbert)
- **wellbeing:** wbCompute perf attribution + pop/specialist WB dirty bits dropped (end-turn cadence) (flabbert)
- **wellbeing:** THE FLIP + DEC-unit-modifiers-on-top + the per-player rollup cache (flabbert)
- **wellbeing:** MASKED ensure + the end-turn cadence ruling — the unit-automation regression fixed (flabbert)
- **wellbeing:** hook the military-unit counter to ACCD_WB — the live-turn slot-freshness class (flabbert)
- **property:** the engine PART recompute — 4/7 properties reconcile EXACTLY (flabbert)
- **property:** the PROPERTY channel opened — per-city sourced numbers + the first attributable net (flabbert)
- **substrate:** increment D — the ACCD_WB slot landed; flip gated on the played-turn freshness proof (flabbert)
- **wellbeing:** the ACCD_WB slot component — standing verdicts, hooked, shadow-netted (flabbert)
- **substrate:** increment D — the wellbeing channel ported (calculator-first, measured residue) (flabbert)
- **wellbeing:** the §2b channel PORTED to C++ — compute + [MODIFIER/wellbeing] shadow + on-demand verdicts (flabbert)
- **modifier:** §2b — the stored-accumulator DRIFT class (owner ruling + round-18 measurements) (flabbert)
- **wellbeing:** recomputed twins for every incremental city wellbeing accumulator (flabbert)
- **wellbeing:** emit the per-building wellbeing event ledgers (zero on save — drift doctrine) (flabbert)
- **wellbeing:** religion-accumulator inputs + bonus recompute emits (flabbert)
- **wellbeing:** the extra-accumulator DECOMPOSITION on the input vector (flabbert)
- **wellbeing:** the bonus x-count hypothesis FALSIFIED — presence semantics confirmed and documented (flabbert)
- **wellbeing:** two curator semantic fixes — parameterized STATE_RELIGION + unit-form perPopulation (flabbert)
- **wellbeing:** + the event-granted extras on the input vector (flabbert)
- **wellbeing:** + the ranked-cities operands and config pairs on the input vector (flabbert)
- **wellbeing:** + militaryUnits on the input vector — the stationed-military COUNT (flabbert)
- **modifier:** §2b grounded against the data census — shapes per source, the improvement BALANCE-CUT class (flabbert)
- **wellbeing:** the /state/cities wellbeingInputs vector — the channel's raw-state input side (flabbert)
- **modifier:** §2b — the WELLBEING channels (health+happiness), the signed-split model + TARGET/INPUT split (flabbert)
- **wellbeing:** the health+happiness ORACLE — /computed/cities/wellbeing, full per-source decomposition (flabbert)
- **facts:** the standing per-city FACTS CACHE — the memo's pre-cut caveat closed, one pattern everywhere (flabbert)
- **agents:** regen_project.py is BROKEN — the one-time rename migration can't regen the IDE project (flabbert)
- **index:** the COMPILED DEPOSIT INDEX — load-time strings→ints; modifier calc ~25s → <1s/turn (flabbert)
- **shadow:** the [SLOT] residue ATTRIBUTED — component-decomposed diffs + the per-plot accumulator probe (flabbert)
- handover: 2026-07-03 — the modifier machine live, capability plane cut, caching doctrine specced (flabbert)
- **substrate:** the rate slots converge onto CvDerivedCacheSet as a CvCity member (flabbert)
- **substrate:** increment C LANDED — the record: the road, the measured steady state, the named follow-ups (flabbert)
- **substrate:** revert the changeBuildingCount epoch bump — measured 5x regression (pctStack 6.5k->38.5k calls/208s) (flabbert)
- **cache:** event->cache routing is DERIVED from the deposit data — hand-wired hook masks are interim (flabbert)
- **cache:** the target end-state — flags all turn, ONE unified dependency-ordered rebuild at turn end (flabbert)
- **parked:** the save-safety constraint — eager load-end build is the snapshot model's correctness prerequisite (flabbert)
- **parked:** the target processing model — snapshot-then-recalc; the cache becomes the fairness mechanism (flabbert)
- **cache:** the turn-boundary principle's caching consequence — hooks shrink when the AI queue-parity rework lands (flabbert)
- **parked:** the governing principle — AI decision inputs are turn-boundary state, never mid-processing mutations (flabbert)
- **parked:** AI build-queue parity — kill the AI's RTS-style live production choice (owner rulings) (flabbert)
- **substrate:** PER-PLAYER epochs — sibling-city freshness + the invalidation storm killed in one mechanism (flabbert)
- **substrate:** religion/corp dirty hooks + the EAGER load-end cache warm-up (owner rulings) (flabbert)
- **cache:** CvDerivedCache BUILT — the standardized component, plot-yield cache migrated as exemplar (flabbert)
- **substrate:** the worked-plot base PULLS the plot cache — worker churn costs the accumulator nothing (flabbert)
- **substrate:** plugin-number decomposition — the commerce packages stand alone (owner ruling) (flabbert)
- **modifier:** increment C — the getters RUN ON the accumulator (the machine as specced) (flabbert)
- **substrate:** increment B — the commerce plane rides the accumulator (C_RATE) (flabbert)
- **substrate:** increment A VERIFIED — [SLOT] 66/0 on purely hook-maintained state through a real turn (flabbert)
- **substrate:** the [SLOT] shadow was tautological — drop the turn-roll self-heal in the shadow phase (flabbert)
- **substrate:** increment A — the modifier scope ACCUMULATOR (yield plane) + the [SLOT] shadow (flabbert)
- **cutover:** the retro finding — the top-down deposit design was lost during drycalc+implementation (flabbert)
- **cutover:** flip attempt [#1](https://github.com/stones2stars/S2S/issues/1) findings — the §1 accumulator substrate is the pre-flip increment (flabbert)
- Revert "flip(modifier): getYieldRate100 + getCommerceRateTimes100 RUN ON the cascade — flip-with-net" (flabbert)
- **modifier:** getYieldRate100 + getCommerceRateTimes100 RUN ON the cascade — flip-with-net (flabbert)
- **ruling:** NPC build-lockdown loss is ACCEPTED for the enabler flip — post-migration re-solve (flabbert)
- **capabilities:** flip wave [#2](https://github.com/stones2stars/S2S/issues/2) stage-B proof recorded — load whole through the skips, gates at baseline (flabbert)
- **capabilities:** flip wave [#2](https://github.com/stones2stars/S2S/issues/2) stage B — commerce-flexible counters + hasLanguage latch GO (flabbert)
- **capabilities:** flip wave [#2](https://github.com/stones2stars/S2S/issues/2) — commerce sliders + hasLanguage, flip-with-net (flabbert)
- **capabilities:** ONE union — the enabler kernel's duplicate folded into CascadeCapabilities (flabbert)
- **save:** the stale-tag truth — removal is NOT soft; named SKIP + savemigration.txt is the way (flabbert)
- **capabilities:** Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) COMPLETE — the recorded proof (flabbert)
- **capabilities:** the counters GO, attempt 2 — named SKIPs + the network side effects (the save doc's way) (flabbert)
- **cutover:** two BINDING serialized-member-cut rules from the counter-cut revert (flabbert)
- Revert "cut(capabilities): the counters GO — Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) LANDED (the disciplined way)" (flabbert)
- **capabilities:** Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) LANDED record (flabbert)
- **capabilities:** the counters GO — Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) LANDED (the disciplined way) (flabbert)
- **capabilities:** FLIP-WITH-NET — the 22 getters return the cascade; the counters stay one cycle as the diff net (flabbert)
- **capabilities:** attempt 2, step 1 — the IN-BODY getter shadow; legacy stays authoritative (flabbert)
- **capabilities:** the flip-attempt revert record — offline parity is NOT sufficient for network-feeding getters (flabbert)
- Revert "cut(capabilities): Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) — 22 CvTeam capability getters FLIP to the cascade; 21 legacy counters DELETED" (flabbert)
- Revert "perf(capabilities): the flipped getters become O(1) flag reads — no strings on the pathfinder" (flabbert)
- **capabilities:** the flipped getters become O(1) flag reads — no strings on the pathfinder (flabbert)
- **capabilities:** the Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) record (flabbert)
- **capabilities:** Gate-3 wire [#1](https://github.com/stones2stars/S2S/issues/1) — 22 CvTeam capability getters FLIP to the cascade; 21 legacy counters DELETED (flabbert)
- **classification:** skills/capabilities/attributes parity via direct HTTP oracles — 0 lost, all residuals attributed (flabbert)
- **cascade:** Gate-2 enabler-plane parity REACHED — the terminal chase record (flabbert)
- **cascade:** enabler shadow tails — obsolete builds, PALACE promos, event-only promo mirror (flabbert)
- **cascade:** the facts FIXPOINT + honest shadow scoping (canBuild/canAcquirePromotion) (flabbert)
- **cascade:** the JSON map ran PRE-MENU — every post-menu type's FK edges silently dropped (canMaintain empty frontier) (flabbert)
- **cascade:** canMaintain semantics captured — only-latest is a CODE rule in legacy (no data edges); two chases named (flabbert)
- **cascade:** canConstruct + canTrain AT PARITY (0 diverging) — the oracle-flag fix closed the bulk (flabbert)
- **cascade:** the shadow oracle flags — bIgnoreCost=true disabled the spawnOnly semantic (owner pushback verified; no ruling was needed) (flabbert)
- **cascade:** chase notes (d) queue-exclude verification (e) plot-ctx class cleared (flabbert)
- **cascade:** city-scope eval contexts never set ctx.plot — bare HAS_COAST / HAS_FRESHWATER failed everywhere (owner's call) (flabbert)
- **cascade:** parity-chase notes — 5 gates clean, 3 open finds captured (blank-who emit bug, spawnOnly-vs-trainable-animals model question, the canMaintain processes trace) (flabbert)
- **projects:** allowed:{world/team:N} caps — Gate-1 find (canCreate over-offered built world projects; the caps were parked in identity so the cascade allowed-check had no data). All 25 projects regenerated; the C++ project-count read landed in d1e7432c1. (flabbert)
- **cascade:** two parity finds — NPC shadow pollution + the project allowed-cap (flabbert)
- **agents:** the per-session agentstart.bat kill/rebuild/start permission ruling (owner 2026-07-02) (flabbert)
- **cascade:** the plotcalc hunt closed — basePlot convicted+fixed (candidate cache), anti-memo-skew documented, next levers named (flabbert)
- **cascade:** anti-memo-skew — the shadow sweep clears the turn memos first (flabbert)
- **cascade:** basePlot per-channel building-candidate cache — the plotcalc hunt's conviction (flabbert)
- **cascade:** the shadow-perf hunt state — census findings, memo wins, basePlot as the next stopwatch target (deposit index demoted as the lever) (flabbert)
- **cascade:** turn-scoped memo on YieldRate::yieldRate100 — the census convicted it (444 calls x ~164ms = 73s/turn, mostly recomputes of the same city+channel). Shadow-phase caveat as the facts memo; the per-call cost (flat deposit vector walks, 430k condEvals/turn) is the deposit-INDEX follow-up (readjson's flagged refinement) (flabbert)
- **perf:** [MODIFIER/perf] per-turn call counters + stopwatch accumulators on the hot compute surfaces (owner 2026-07-02: chase the needless repeat calcs before parity) — facts/yieldRate/pctStack/commerceRate/condEval counts + PerfAccumTimer ms, flushed each turn (flabbert)
- **cascade:** gate the getter shadow on isFinalInitialized — the load path recomputes every city's rates repeatedly and dragged map loading once the repos went live; the instrument is about real consumer calls in a running game (flabbert)
- **shadow:** specialist sub-terms (specCasc/specLeg) on the rate diff — nail the accepted specialist-bucket diff per divergence, never assume it covers the whole delta (owner 2026-07-02) (flabbert)
- **cascade:** turn-scoped memo on computeCityBuildingFacts + getter cap 1024->256 (flabbert)
- **cascade:** InfoRepo singletons duplicated per unity TU — the mapped=0 root cause (flabbert)
- **shadow:** re-surface the dark load-time READJSON probe stats in the [MODIFIER/repo] census (probeFiles/probeEntities/dataDir) — distinguishes files-not-found vs post-map-clear vs duplicate-singleton for the mapped=0 finding (flabbert)
- **shadow:** [MODIFIER/repo] building-repo census emit — decisive on the repo-unmapped hypothesis (turn-2 dorm attribution: cascade dorms NOTHING, engine disables ~20%; tech repo proven live via the cap shadow, buildings on trial). Also documents the dark load-time READJSON burst (gPlayerLogLevel=0 at doPostLoadCaching). (flabbert)
- **shadow:** [MODIFIER/dorm] -- per-city dormancy ATTRIBUTION diagnostic (flabbert)
- **cascade:** the TECH_GAME_START start node must BE a CvJsonTechInfo (load crash) (flabbert)
- **getter-shadow:** the getter-contract instrumentation for the modifier pair (flabbert)
- **rulings:** the 2026-07-02 walkthrough rulings + the code-cut-map audit artifact (flabbert)
- **capabilities:** Tier-0 curator package — canonical names + the canTrade/canTradeOn/canWorkOn blocks (flabbert)
- **cutover:** the [#430](https://github.com/stones2stars/S2S/issues/430) cutover roadmap + the next-session code-cut-map directive (flabbert)
- **missions:** the real reason missions are out of [#430](https://github.com/stones2stars/S2S/issues/430) -- a ground-up rework (flabbert)
- **missions:** outcome model NOT ported — missions/events are clean post-migration passes (flabbert)
- **grants:** increment 3c — the game-start player-init trigger (flabbert)
- **grants:** increment 3b — religion-founded + civic-adopted DOMAIN triggers (flabbert)
- **grants:** increment 3a — the tech first-discover DOMAIN trigger (flabbert)
- **grants:** increment 2b — capture the structured repeatable entries (flabbert)
- **grants:** increment 2a — capture bool + scoped-pulse grants in readJson (flabbert)
- **grants:** the grants machine — slice-1 consumer (resolution + [GRANTS] shadow) (flabbert)
- **spine:** land the load-bearing [#430](https://github.com/stones2stars/S2S/issues/430) wiring (domain tags + readJson-at-load) (flabbert)
- **missions:** map the CvOutcome subsystem + correct the grants-pass follow-ups (flabbert)
- **grants:** classification pass — re-home 6 mis-homed grants keys to their real blocks (flabbert)
- **cascade:** machine-status table -- modifier + enabler are BUILT + PORTED (flabbert)
- **enabler:** self-containment (read own JSON flags) + fix dead spawnOnly/unlimitedException parse (flabbert)
- **modifier:** mark the calc PORT complete (§5.1c done) (flabbert)
- **modifier:** port the last 2 percent-stack sources + fix minPosThreshold (vs StoneBase) (flabbert)
- **readJson:** re-point building info to migrated JSON locations + classify new keys (flabbert)
- **migration:** mark the DECISION-NEEDED data tier CLEARED (DEC-data-first complete) (flabbert)
- data(promotion/unitcombat): iCelebrityHappy numeric -> boolean skills.celebrity (owner ruling) (flabbert)
- **era:** barbarian/goody world-gates -> bespoke worldGen block (owner ruling) (flabbert)
- **project:** AnyonePrereqProject -> requires.build world-scope atom (owner ruling) (flabbert)
- **improvement:** iAirBombDefense -> defense.plot.air.flat (owner ruling) (flabbert)
- **property-pulses:** spatial property sources -> grants.repeatable (owner ruling) (flabbert)
- data(corp/route/tech): spread naming, excludes, route movement delta, tech freeSpecialists (flabbert)
- **unit:** mark iCargo handled in coverage set (accounting fix, no data change) (flabbert)
- **leaderhead:** strip all trait assignments (owner ruling) — remap post-migration (flabbert)
- **building:** attributes block + capabilities provide/hold + shrine/HQ FKs + defense fold (owner rulings) (flabbert)
- data: property operationalRange -> ai bucket; drop OCC wonder cap (owner rulings) (flabbert)
- **migration:** the remaining curator/JSON data worklist (DEC-data-first) (flabbert)
- **cascade:** DEC-data-first -- data migration is never deferred (flabbert)
- data: drop dead/redundant curator emits (trap family, military* skills, palace dup) (flabbert)
- cascade: vicinity — active building `provides` ⇒ in-vicinity (computed, not hasVicinityBonus) (flabbert)
- cascade: DRY single-implementation — split modifier + enabler into static-class calculators; compute active-building (flabbert)
- readJson: base + self-loading per-type CvJsonInfo (dissolve the god-reader) (flabbert)
- data model: policies=pure state, TEXT->identity, isNpc, freeSpecialists per-wonder (flabbert)
- despair index update (flabbert)
- add civics to tech_game_start (flabbert)
- remove handover (flabbert)
- feat(cascade [#430](https://github.com/stones2stars/S2S/issues/430)): readJson static-only, InfoRepo home, read-only tally, enabler (8 gates), capabilities + TECH_GAME_START (flabbert)
- Bonuses that begin with X Y Z W V U T have been fixed up, with typos corrected, entries expanded, and all BC and AD mentions have been changed to BCE and CE (RedRightHand333)
- **cascade:** two homes (defs on infos, accumulated state on instances) + the scope-spine foundational gap (flabbert)
- **cascade:** consolidate the corrected data model -- real indexed structs on the infos (flabbert)
- **cascade:** the proper home is per-derived appended fields on the SPECIFIC infos, not a side-table (flabbert)
- **validation:** in-DLL shadow has direct access -- pollution guardrail is DISCIPLINE there, be super-pedantic (flabbert)
- **cascade:** the cascade NEVER reads legacy computed/active outputs as input (pollution) (flabbert)
- **cascade:** enabler is a CO-REQUISITE with the modifier, built early (owner 2026-06-30) (flabbert)
- **cascade:** handover + next-phase direction (port-all-then-compare; parity=attribution; wire the blocks) (flabbert)
- **cascade:** modifier 1b -- percent-stack sub-term attribution (divergences localized) (flabbert)
- **cascade:** modifier increment 1 -- the percent-stack shadow (flabbert)
- **cascade:** modifier-machine build plan (the spine for porting StoneBase Calc) (flabbert)
- **cascade:** map JSON onto game objects via an ABI-safe side-table (flabbert)
- **cascade:** CvCascadeData -- the JSON-mapped cascade members on every game object (flabbert)
- **cascade:** update [#430](https://github.com/stones2stars/S2S/issues/430) status (tally+readJson built) + capture the mapping/cutover model (flabbert)
- **curate:** fold tech enabler channels into the capabilities block (empire capabilities) (flabbert)
- **cascade:** readJson -- obsoletedBy is a target-side availability EDGE, not a modifier family (flabbert)
- **cascade:** readJson increment 5 -- grants (generic) + provides + full-coverage census (flabbert)
- **cascade:** readJson increment 4 -- enables-family edges + allowed caps (flabbert)
- **cascade:** readJson increment 3 -- modifier-family deposit-address parse (flabbert)
- **cascade:** readJson 2.e -- the structural dormant clause (requires.operate.dormant) (flabbert)
- **cascade:** readJson 2.b -- tally-backed count atoms (readJson consumes the tally) (flabbert)
- **cascade:** readJson 2.a -- PROPERTY/attribute band atoms via IntExpr (flabbert)
- **cascade:** readJson increment 2 -- condition->BoolExpr translator + gap survey (flabbert)
- **cascade:** readJson increment 1 -- entity-reader skeleton + FK resolution (flabbert)
- **cascade:** the tally machine + its in-engine shadow (first DOMAIN consumer) (flabbert)
- **readjson:** freeze the C++ harness; render moves to StoneBase /render (flabbert)
- **cascade:** add readJson build plan; per-machine shadow source + tally-as-parallel (flabbert)
- **cascade:** rebuild cascade-engine-430 to post-purge truth; purge stale shadow/diagnostic refs (flabbert)
- **gitignore:** guard against stray scratchpad path-as-filename junk (flabbert)
- **cascade:** recompute-from-source building-commerce ledger + free-spec & property-source observability (flabbert)
- **modifier:** §2a the realized RATE model — BASE vs after-percentages, and the percent smash (flabbert)
- **state:** emit gameTurnYear + per-building built-year (not pre-derived age) for the doubleTime gate (flabbert)
- **curate:** StateReligionCommerces as a clean marker (identity.stateReligionCommerce), not a per-building flat (flabbert)
- **state:** emit isDisorder per city — §2 realized commerce is 0 in disorder (flabbert)
- **curate:** CommerceChangeDoubleTime as a clean marker (identity.commerceDoubleTime), not a +base flat (flabbert)
- **dump:** emit bldgDblBaseOnly100 — names the CommerceChangeDoubleTime shrine-doubling gap (flabbert)
- **dump:** emit bldgTech100/bldgBonus100/bldgPerPop100 — buildingCommerce100 fully reconstructs (flabbert)
- **http-endpoints:** tighten the no-pollution rule — only trade-route yield is a live calc input (flabbert)
- Revert "feat(state): emit per-city buildingCommerceChange (runtime building commerce) as a /state INPUT" (flabbert)
- **commerce:** getCommerceRateTimes100 recompute-on-read (deterministic; no stale realized100) (flabbert)
- **commerce:** getBuildingCommerceModifier recompute-on-read (deterministic; no stale modBuilding) (flabbert)
- **state:** emit per-city buildingCommerceChange (runtime building commerce) as a /state INPUT (flabbert)
- **observability:** emit /computed buildingCommerce100 PURE per-source decomposition (no-guessing) (flabbert)
- **calc-map:** de-misframe specialist ASSIGNMENT-vs-OUTPUT — it's the foundational pollution guardrail, not a new ruling (flabbert)
- **calc-map:** free-spec OUTPUT is parity work — ASSIGNMENT outside, OUTPUT in scope (flabbert)
- **calc-map:** correct §2 free-spec OUTPUT — it's the AI half, OUT OF SCOPE (not a /state emit) (flabbert)
- **calc-map:** §2 free-spec OUTPUT typing ruling — read engine-resolved per-type from /state (flabbert)
- **cascade:** retire condition-as-member inventions → predicates; engine /state facts (flabbert)
- **era:** retire byEra → ERA is a plain counter (1..X); heritage commerce as era-threshold flats (flabbert)
- **state-repositories:** building commerce + yield caches now on the recompute-only pattern (flabbert)
- **streamline:** building-yield (squirrelBanana) = uniform dirty-flag recompute cache (flabbert)
- **streamline:** building-commerce = uniform dirty-flag recompute cache (plot/specialist mechanism) (flabbert)
- **calc-map:** §1.5 specialist streamline VERIFIED LIVE (deployed; commerce + yield parity clean) (flabbert)
- **state-repositories:** formalize the standardized CvDerivedCache component (deferred to shadow/migration) (flabbert)
- **calc-map:** §1.5 reflects committed streamline (recompute-on-read getters + skip-read) (flabbert)
- **streamline:** getSpecialist{Commerce,YieldTotal} recompute-on-read + skip stale save-read (flabbert)
- **calc-map:** specialist yield+commerce streamline DONE (uniform deterministic recompute) (flabbert)
- **streamline:** specialist-yield cache = clean recompute (uniform with commerce) (flabbert)
- **streamline:** specialist-commerce cache = clean recompute on load+change (plot-cache pattern) (flabbert)
- **streamline:** getSpecialistCommerce on-demand deterministic (interim); uniform+cache directives (flabbert)
- **validation:** tighten parity-completeness ruling — close the "change legacy" loophole (flabbert)
- **validation:** parity is the completeness test; streamline-legacy-then-parity-then-balance (owner ruling 2026-06-28) (flabbert)
- **calc-map:** full specialist-commerce-pct mechanism (2 writers, stale, balance-cruft) (flabbert)
- **calc-map:** specialist commerce pct multiplicative + engine stale-cache finding (flabbert)
- **calc-map:** specialist perSpecialist is empire-wide incl buildings (owner ruling) (flabbert)
- **calc-map:** free-spec amount at full parity (area-scope + pure-traits gating) (flabbert)
- **calc-map:** free-specialist AMOUNT model complete (parity reached) (flabbert)
- **dump:** free-specialist per-term decomposition oracle (flabbert)
- **freeSpecialists:** improvement free-specialists are per-improved-plot, not presence (flabbert)
- docs(calc-map §2): free-specialist model corrected + oracle verified + build plan (flabbert)
- **observability:** emit totalFreeSpecialists + cityFreeSpecialist oracle ([#430](https://github.com/stones2stars/S2S/issues/430)) (flabbert)
- docs(calc-map §2): free specialists are FOUNDATIONAL — the assignment wall (flabbert)
- docs(calc-map §2): TRACE culture residual to per-building free-specialist commerce (flabbert)
- docs(calc-map §2): commerce cascade state + honest open culture residual (flabbert)
- **specialists:** rebuild curate_specialist from spec — intrinsic health/happiness ÷100 (flabbert)
- **cascade:** basePlotYield parity — plot-yield cache + route/relief/min-city fixes (flabbert)
- **dump:** per-plot getYieldChangeAt split (cityPlotType/cityTerrain/cityRiver/cityImprovement) (flabbert)
- **yields:** golden-age dump correctness + river-bonus legacy uniformity + golden-age reference (flabbert)
- update curators (flabbert)
- update jsons (flabbert)
- **dump:** full per-plot improvement decomposition + true/revealed bonus on /computed/cities/yields (flabbert)
- **curators:** delete dead curate_pocos.py — every POCO entity now has a proper curator (flabbert)
- **cascade:** vicinity ownership tiers + /state/plots radius membership + SpecialBuilding cap curation (flabbert)
- **engine:** has-any guard on the squirrelBanana bonus/vicinity loop (flabbert)
- **despair:** [#8](https://github.com/stones2stars/S2S/issues/8) The Lumber Mill That Remembers When It Was Born (70 cp) (flabbert)
- **engine:** build-order-independent bonus/vicinity building yield (#vicinity-build-order) (flabbert)
- **observability:** per-building production flat component split (prodStatic/Dynamic/PerPop/Tech100) (flabbert)
- **observability:** /state fold-in input yields (tradeYield/freeCityYield/cityExtraYield) (flabbert)
- **observability:** export plot-type base yield (hills/peak) in world.config (flabbert)
- **modifier:** correct trait-resolution — engine does NOT auto-develop; PURE_TRAITS gate implemented (flabbert)
- **observability:** per-trait yield-threshold dump (ownerTraitThresholds) (flabbert)
- **modifier:** canonical trait-option resolution (complex/developing/pure) (flabbert)
- **observability:** world.config extraYield + plotDecomp player threshold values (flabbert)
- **observability:** plotDecomp threshold addend + self-checking residual (flabbert)
- **observability:** split plotDecomp improvement addend into named components (flabbert)
- **observability:** per-plot yield decomposition (plotDecomp) for modifier parity (flabbert)
- **cascade:** de-drift specs + capture the one-way StoneBase-follows-spec discipline (flabbert)
- **cascade:** canTrain enabler parity COMPLETE — 0 missing, 0 extra (185/185 real-civ cities) (flabbert)
- **cascade:** canTrain enabler parity — unit trainability via the reused building machinery (flabbert)
- update decisions, remove dead ones (flabbert)
- **repo:** purge dead-validator + GameTracker references — StoneBase is the sole tool (flabbert)
- **validation:** purge dead .NET validator (validation/); StoneBase is the sole validator (flabbert)
- **cascade:** buildable parity 185/185 — vicinity model + enabler semantics + DLL observability (flabbert)
- **buildings:** drop the iLevelPrereq=12 gate on the 6 MA_* academies (owner ruling 2026-06-24) (flabbert)
- **enabler:** kill the dead "more permissive / no ownership" vicinity text (flabbert)
- **state:** per-plot owned/neutral for the isValidTerrainForBuildings owned-tile semantic (flabbert)
- **state:** per-plot bonusConnected (owned+valid+connected) for the obtained vicinity-bonus semantic (flabbert)
- **state:** isCity marks the city OWN centre plot, not any city plot in the workable radius (flabbert)
- **state:** emit world.victories (enabled victory conditions) (flabbert)
- **curator:** mark PrereqAmountBuildings atoms as scaling (count grows per SELF instance) (flabbert)
- **state:** emit city latitude + world buildingPrereqModifier (flabbert)
- **state:** emit world buildingsCreated + per-plot freshwater for the buildable dry-calc (flabbert)
- **curator:** EnabledCivilizationTypes is an NPC whitelist (identity), not a requires gate (flabbert)
- **curator:** allowed cap -- bNoLimit suppresses only the PLAYER cap; world/team always apply (flabbert)
- **curators:** purge AND-of-ORs from emission; any = || nested under all (flabbert)
- **buildable:** provides.bonuses + noInstanceLimit + IS_GOVERNMENT_CENTER + oracle; regen (flabbert)
- **spec:** purge AND-of-ORs; any=|| / all=&& canonical, routed through BoolExpr (flabbert)
- **cascade:** remove the prototype shadow cascade; keep only the event spine (flabbert)
- **building:** model provides.bonuses (ExtraFreeBonuses) + spec (flabbert)
- **http:** rebuild the observability server into /state + /computed (flabbert)
- docs: correct the engine.py --write 'clobber' framing -> recoverable (idempotent regen) (flabbert)
- data: full curator regen — sync stale derived JSON (idempotent) (flabbert)
- **validation:** .NET dry-calc validation + raw-state extractor; retire ModifierCalc (flabbert)
- **WIP:** movement -> identity.movementCost (resolver subsystem); HAS_ predicates (flabbert)
- **dll:** /extractor raw-state dump endpoint + S2S_SKIP_BOOTCHECK (flabbert)
- chore: config — gitignore, commit workflow, data-reader agent (flabbert)
- docs: remove the superseded old-docs/ set (content rebuilt into docs/) (flabbert)
- **curator:** broaden outlaw tag to UNITCOMBAT_CRIMINAL; hiddenNationality is a skill (flabbert)
- docs: purge parity-not-a-goal; fix contradictions; drop dead links; delete conversion file (flabbert)
- **curator:** imply scope -> collapse condition leaves to bare strings (flabbert)
- **enabler:** drop the dead education-special-case framing from the band note (flabbert)
- docs: sharpen decisions ledger to pure-consequence; tighten doc->main rule (flabbert)
- **curator:** ReplacementBuildings -> requires.operate.dormant; spy/outlaw tags (flabbert)
- **specs:** disables/dormancy resolved, predicate IS_/HAS_, CREST purged, spy/outlaw (flabbert)
- **specs:** predicate/band clarifications + remaining cold-read fixes (flabbert)
- **specs:** cold-read fixes (any-collision callouts, cross-refs, stale content) (flabbert)
- docs: fix the decisions-ledger + external-tools broken links (flabbert)
- docs: drop the stale STATUS.md session tracker (flabbert)
- docs: reference sweep + new docs/README map (freshymcfresh -> docs cleanup) (flabbert)
- docs: promote freshymcfresh to docs/, drop oldymcsad (flabbert)
- docs/ci: move the indexes to repo root + publish from /indexes (flabbert)
- **specs:** correct the condition combinator semantics to match the engine (flabbert)
- **curators:** reduce the old->new map to the curators (drop infotype/renames) (flabbert)
- docs: evaluate item 3 -- keep external-tools, drop the rest (flabbert)
- **plans:** triage + lift the parked backlog (19 kept, 4 dropped) (flabbert)
- **plans:** assemble the structural-cleanup bulldozer reference (flabbert)
- **specs:** verify + fill the spec gaps from the old cascade docs (flabbert)
- **specs:** lift the curators into their own transient spec area (flabbert)
- **specs:** parity is the only bar; logging = what-to-log; event-spine its own spec (flabbert)
- **architecture:** lift the architecture category (flabbert)
- **reference:** lift the observability category (28 docs -> 5 condensed refs) (flabbert)
- **reference:** lift the engine reference (condensed from 11 oldymcsad docs) (flabbert)
- **specs:** cold-read polish -- the minor defects (flabbert)
- **specs:** cold-read verification fixes + validation spec (flabbert)
- **specs:** sibling glossaries (tags/state/capabilities); rename logging (flabbert)
- **specs:** http-endpoints spec; cargo/predicate model updates (flabbert)
- docs: move old docs (dev, modders) to oldymcsad (flabbert)
- **specs:** land the unit-classification model; keep specs current (flabbert)
- **units:** cargo carries-what predicate; role tags suppress military (flabbert)
- **units:** cargo capacity -> cargo.space; add spy tag (not civilian) (flabbert)
- **units:** add derived `tags` classification block (first pass) (flabbert)
- **units:** rename unit ability block capabilities -> skills (flabbert)
- add getextrayield as a getter to plot (flabbert)
- remove EMPIRE_STORAGE from the game it was polluting parity (flabbert)
- add validation and cascade architecture docs (flabbert)
- remove dead docs (flabbert)
- update building jsons (flabbert)
- doc updates, and cleanup (flabbert)
- curator: commit regenerated info JSONs (de-pollute worktree) (flabbert)
- update agent rulings (flabbert)
- update curated jsons (flabbert)
- **corp descale:** catalog *Produced as a x100 heuristic blind-spot field (flabbert)
- **corp:** de-scale x100 *Produced yields/commerce to human JSON (flabbert)
- curator: make complex traits a self-complete, independent set (base + CvInfoReplacements) (flabbert)
- map out values and set up base cascade calc (flabbert)
- map out all legacy values (flabbert)
- update gitignore (flabbert)
- update agents.md with latest rulings (flabbert)
- delete handovers (flabbert)
- regenerate data (flabbert)
- remove odl docs (flabbert)
- delete old handovers (flabbert)
- update docs (flabbert)
- move docs to old-docs (flabbert)
- move docs to archive (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade: wire team/empire-scope movement/range sources into the shadow (residue closed) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade: movement RESOLVER + movementSweep shadow (plot-substrate + unit-plane channels) (flabbert)
- docs: roadmap update (model locked + reshape done) + handover for the movement/range shadow phase (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) data: range converter (air-only) + finalize movement/range model (flabbert)
- [#432](https://github.com/stones2stars/S2S/issues/432) data: normalize specialists to the keep-on-source model + lock the movement/range model (flabbert)
- Merge docs sync from main (6bcd5fa5f) into json-data-migration (docs identical both sides; gameplay untouched) (flabbert)
- docs: commit rebuilt dev-doc set + json-migration structure on the branch (flabbert)
- docs: sync rebuilt dev-doc structure to main (docs-only) (flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) modifier: grounded modifier map + validated cascade_sim/curator fixes (flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) data: nuke BUILDING_STORAGE_EMPIRE (broken resource-limiter) + record findings (flabbert)
- **despair:** [#9](https://github.com/stones2stars/S2S/issues/9) — Education Secedes From the Union (61 cp) (flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) data: pull EDUCATION property-bands in line — cumulative, no inter-band replace (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): calc-emulator §2a.1 -- demo findings -> the DLL-cascade build tasks (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): model power=on -- loadout state flags (isPowered/isCapital/isGoldenAge) + river (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): cityInput resources dict (available bonuses) + cascade_sim uses it (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): cascade_sim increment 2 -- condition evaluator (spec-grounded) for building yields (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): calc-emulator §2a -- golden-age yield: two legacy paths -> one empire-modifier+toggle (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): calc-emulator §2a -- full TRACED yield-source map + corporations excluded by design (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): calc-emulator §2a -- self-contained calc, plots=base-yield, VERIFIED yield sources (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): calc-emulator §1 -- modelling convention: zero the accumulator, model the contribution (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): calc-emulator §1 -- SCOPE IN ONE LINE: model all doTurn() modifying calcs (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): calc-emulator §3 -- concrete acceptance bar + property rate-contribution scope (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): calc-emulator §2a -- SCOPE = the per-turn snapshot; win-for-losing/diffusion out (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): cascade_sim increment 1 (Python cascade: yields/buildings) + design rulings (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): calc-emulator §2a -- loadout input shape = presence dicts toggled yes/no (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): calc-emulator §2a -- the loadout-fed cascade simulator (full shape) (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): cityInput loadout (techs/civics/plots) + modcalc align + --save (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): fold unit-build start-XP + buildRate into cityInput?type=UNIT_X (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): playerInput endpoint (empire economy) + modcalc player guards (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): §11 empire/player-scope + unit-plane map (wave-4) + score ruling (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): add PROPERTY current values to cityInput (complete the city-scope reading) (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): clear the city scope -- residual-closers + greatPeople/tradeRoutes/building-level (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): cityInput full city value-channels + modcalc per-channel guards (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): complete the value-calc map — wave-3 (plot/scalers/building/crossovers) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): complete the value-calc map — family inventory + wave-2 channels (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): legacy value-calc map + duplicate/dedup map (the DESTROY-pass map) (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): modcalc `consume` -- validate a cityInput dump vs the live calc (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): /diagnostic/cityInput live game-dump + fix modifier type-guard (flabbert)
- docs: name the indexes as the canonical docs-to-main example (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): graduate the calc-emulator into its own spec (flabbert)
- chore: enforce read-the-docs gate (session-start read-first + PreToolUse deny) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): session handover 2026-06-19 ([#2](https://github.com/stones2stars/S2S/issues/2)) — modifier pilot + calculator + memory restructure (flabbert)
- docs: re-home genuine local-memory tidbits into the repo (memory cleanup) (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): modcalc seed -- external old-vs-new yield-formula calculator + scope plan (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): pluggable modifier calc-flow + legacy-flat-outside ruling (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): modifier pilot increment 2 -- deposit-flow + effective + per-entity endpoint (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): modifier increment-1 VERIFIED on real data + per-entity query endpoint ruling (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): modifier pilot increment 1 -- the modifier-family PARSE foundation (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): settle the two gating §0 decisions + defer the Surveillance knob (flabbert)
- refactor([#430](https://github.com/stones2stars/S2S/issues/430)): R-5 A-1 -- retire OutputDebugString echo from every BBAI log helper (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): addStr/SFT_STR string-pointer field + migrate [UNT/act] off legacy (flabbert)
- feat([#430](https://github.com/stones2stars/S2S/issues/430)): name-change DOMAIN event (Orwell-bar requirement + civic-name bug lever) (flabbert)
- refactor([#430](https://github.com/stones2stars/S2S/issues/430)): retire C2C.log firehose + migrate war-ally AI reasoning to [DIP] + SFT_PLAYER name(id) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): finalize 2026-06-19 handover — resume-the-mod pointer + session-end state (flabbert)
- docs: tighten boost-situation.md + ai-architecture-north-star.md wording (flabbert)
- docs: link boost-situation.md to the consolidation ticket ([#442](https://github.com/stones2stars/S2S/issues/442)) (flabbert)
- docs: analyze the Boost 1.32/1.55 dual-version situation (awareness, not consolidation) (flabbert)
- refactor([#430](https://github.com/stones2stars/S2S/issues/430)): drop CvInfos.h umbrella from genuine non-users (zero-risk slice) — Assert-clean (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): CvInfos.h umbrella-retirement attempt — reverted + hard-won lessons (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): handover — structural cleanup DONE (folders/includes/collision-proof/S2S rename) (flabbert)
- build([#430](https://github.com/stones2stars/S2S/issues/430)): regenerate IDE project to match disk + rename C2C (VS2019) -> S2S (flabbert)
- refactor([#430](https://github.com/stones2stars/S2S/issues/430)): flatten Sources/ into broad buckets (Phase 4 move) — Assert-clean (flabbert)
- refactor([#430](https://github.com/stones2stars/S2S/issues/430)): collision-proof logging-tag field prefixes (Phase 2) — unique <DOMAIN>F_ (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): full logging-tag collision map + structural-cleanup status/fix-now update (flabbert)
- build([#430](https://github.com/stones2stars/S2S/issues/430)): recursive-glob fbuild + structural-migration map script (Phase 1) (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): align specs to verified implementation status + 2026-06-19 handover/fix-now list (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) observability: event-spine logging consolidation + §14 H maintainer shadows + live cameras (flabbert)
- handover 2026-06-18: buildings cascade reconciled (16 all-acceptable); NEXT = §14 H maintainer behaviour shadows (flabbert)
- docs([#430](https://github.com/stones2stars/S2S/issues/430)): "what do we replace" investigation — refresh §14 A-F + map the §14 H maintainers (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade: feature/improvement vicinity + map-category + area-size — buildings sweep 17 -> 16 (all UI-acceptable) (flabbert)
- docs+hook: active-read-and-verify-docs ruling + fix post-compaction-reload hook (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade: PRED_HAS_TERRAIN evaluates VICINITY (current workable radius), clears LEECH_CATCHER (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade: add PRED_LATITUDE range predicate (clears the latitude over-offers) (flabbert)
- docs: known-discrepancies dispositions — replaced (UI layer) + location (decompose) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade: add the `replaces` subtraction to the building verdict (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) diagnostics: complete the legacy block-reason reporter (zero `other`) + mapping inventory (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade: fix A2 operate-OR-civics + add legacy/cascade block-reason diagnostics (flabbert)
- docs: correct A2 diagnosis -- special-building-waiver DISPROVEN, cause not pinned (flabbert)
- docs: A2 cluster diagnosis (in-city building-prereq waiver mismatch + national wonders) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade: bWater -> IS_COASTAL (fix coastal/naval under-offers) + diagnose sweep clusters (flabbert)
- docs: cascade known-discrepancies list (shadow vs live, owner 2026-06-18) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade: building-group (SpecialBuilding) gate inheritance (flabbert)
- docs: §14 H state-maintainer demolition checklist + hard-switch scope rulings (2026-06-18) (flabbert)
- docs: cascade rulings 2026-06-18 — notConstructible/autoBuild, property-effect, building-group (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade: religion-gate fixes (STATE_RELIGION_IN_CITY + specific state religion) (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade: notConstructible building gate (cost==-1 -> not player-buildable) (flabbert)
- Merge branch 'main' into json-data-migration (flabbert)
- chore: gitignore migration tooling build artifacts (flabbert)
- docs: enable markdown linting + sync dev/modder/player docs (flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) migration: curated building/unit JSON + Cascade engine + tooling (flabbert)
- Merge branch 'main' into json-data-migration (brings in [#441](https://github.com/stones2stars/S2S/issues/441) SM merge/split fix + index docs) (flabbert)
- Fix [#440](https://github.com/stones2stars/S2S/issues/440): Size Matters merged units can never be split (flabbert)
    **Fix [#440](https://github.com/stones2stars/S2S/issues/440)**
- Merge branch 'main' into json-data-migration (flabbert)
- ci+docs: GitHub Pages workflow for docs/indexes/ + sync de-poison banners (flabbert)
- docs: de-poison banners — [#195](https://github.com/stones2stars/S2S/issues/195) (superseded going forward, shipped work stands) + declarative-info-loading ([#196](https://github.com/stones2stars/S2S/issues/196) goal superseded by readJson; mechanism still current) (flabbert)
- docs: consolidate all documentation under /docs (dev / players / modders / indexes / crap) (flabbert)
- docs: consolidate all docs under /docs (dev/players/modders/indexes/crap) + [#430](https://github.com/stones2stars/S2S/issues/430) event-spine spec + de-poison (flabbert)
- [#430](https://github.com/stones2stars/S2S/issues/430) cascade substrate: CvScopedAccumulator primitive + Sources/Cascade build wiring (flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) allowed: instance/category caps -> declarative `allowed` (off the requires SELF-atom) (flabbert)
- [#428](https://github.com/stones2stars/S2S/issues/428) data phase complete — readJson conformance 326->0; properties first-class; buildRate landed (flabbert)
- update despair index (flabbert)
- update despair index with The Settlers pthantom mortgage (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428)/[#430](https://github.com/stones2stars/S2S/issues/430) session handover (2026-06-16 [#7](https://github.com/stones2stars/S2S/issues/7)) — implementation phase begun (architecture locked, readJson harness live, top-level taxonomy settled, 5 genuine holes isolated). + harness render fix (unpack existedFor {min}) (flabbert)
- spec: [#428](https://github.com/stones2stars/S2S/issues/428) settle the complete top-level taxonomy (step 1) — text->identity (A); team capabilities vs unit skills, scope by section name (B); bespoke sections enumerated (C); structural family-vs-flag rule. harness drops 3098->326 flags, isolating 5 genuine hole-categories (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) palace-type buildings require disabled:IS_CAPITAL (9 gov-center buildings) — the player build gate the render exposed; engine forced capital-move bypasses. harness recognizes/renders the disabled requires-clause; data-model-spec + renames record it (flabbert)
- tools: [#430](https://github.com/stones2stars/S2S/issues/430) readjson harness v2 — conformance pass (condition/atom/predicate grammar) + clear-text RENDER litmus (--render/--complex); records BoolExpr as the deliberate reuse for conditionals (isomorphic all/any/noneOf <-> And/Or/Not) (flabbert)
- tools: [#430](https://github.com/stones2stars/S2S/issues/430) isolated readjson harness (step 1) — VC7.1/C++03 + picojson, parses all 13442 Assets/Data JSON (0 failures), censuses structure vs data-model-spec (requires=build/operate only, 13 scopes, flat/percent/multiplier); surfaces rare top-level singletons to review (flabbert)
- docs: data-model-spec — consolidated canonical object/vocabulary reference (the [#430](https://github.com/stones2stars/S2S/issues/430) prototype interface + modder-docs foundation); readJson is a consumer of the shape, not a producer (flabbert)
- docs: [#430](https://github.com/stones2stars/S2S/issues/430) build principles — mod fits the new structure (not reverse); from scratch, avoid existing engine code, picojson (proven via CvHttpServer); readJson is a fresh reader; preserve saves + how-game-works (flabbert)
- docs: [#430](https://github.com/stones2stars/S2S/issues/430) implementation plan + consolidated tally spec — the root system (readJson + substrate + tally/modifier/enabler), shadow-logging dev strategy, load seam + demolition map (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) Phase F reframed light/iterative — enabler/requires audit confirms structure sound; 2 known findings carried into [#430](https://github.com/stones2stars/S2S/issues/430) wiring (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) Tier-G — defer CvOutcome to [#430](https://github.com/stones2stars/S2S/issues/430) (it's the gating half of a misnamed two-part system, not a result); MapCategory/World = pregame config (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) Tier-G scope verified — event system -> [#425](https://github.com/stones2stars/S2S/issues/425) rework; corrected guesses; spawn=barb/animal; goody defs vs handicap selection (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) handover cadence — write only at context-compaction risk, not every session (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) BoolExpr/settler follow-up ([#7](https://github.com/stones2stars/S2S/issues/7)) — ConstructCondition/TrainCondition -> requires; NewCityFree+Palace -> founder grants.foundBuildings (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Unit [#34](https://github.com/stones2stars/S2S/issues/34) + SpecialUnit [#33](https://github.com/stones2stars/S2S/issues/33) — TIER E COMPLETE (2073 + 7) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Building [#32](https://github.com/stones2stars/S2S/issues/32) + SpecialBuilding [#31](https://github.com/stones2stars/S2S/issues/31) — THE MONSTER (5202 + 36) (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-16 [#5](https://github.com/stones2stars/S2S/issues/5)) — Promotion [#28](https://github.com/stones2stars/S2S/issues/28) + UnitCombat [#29](https://github.com/stones2stars/S2S/issues/29) DONE (the unit plane); Tier D complete; next = the monsters (Building/Unit) + Phase F (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) UnitCombat [#29](https://github.com/stones2stars/S2S/issues/29) — unit-combat-class (814); reuses Promotion's §5 vocabulary (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Promotion [#28](https://github.com/stones2stars/S2S/issues/28) — unit-plane stat source (1229); DEFINES the §5 unit-stat vocabulary (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-16 [#4](https://github.com/stones2stars/S2S/issues/4)) — Build [#23](https://github.com/stones2stars/S2S/issues/23) + PromotionLine [#27](https://github.com/stones2stars/S2S/issues/27) + LeaderHead [#30](https://github.com/stones2stars/S2S/issues/30) done; next = Promotion [#28](https://github.com/stones2stars/S2S/issues/28) + UnitCombat [#29](https://github.com/stones2stars/S2S/issues/29) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) LeaderHead [#30](https://github.com/stones2stars/S2S/issues/30) — AI personality entity (~90 params -> the `ai` group); trait grants (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) PromotionLine [#27](https://github.com/stones2stars/S2S/issues/27) — grouping axis (buildUp object module, loadPrune); drop dead affliction line (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Build [#23](https://github.com/stones2stars/S2S/issues/23) — worker-action builds (produces FK section + requires.build; 7 outcome folders) (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) rename handover -evening -> -3 (numbered same-day handovers) (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-16 evening) — Improvement [#22](https://github.com/stones2stars/S2S/issues/22) + art restructure done; next = Build [#23](https://github.com/stones2stars/S2S/issues/23) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Improvement [#22](https://github.com/stones2stars/S2S/issues/22) — curate improvements (plot-leaf TARGET + placement requires.build) (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) finish art-shape reconciliation + correct the handover-mutability rule (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) art restructure — align 11 bespoke curators to top-level ui/world/sound (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-16 PM) — Feature [#21](https://github.com/stones2stars/S2S/issues/21) done; finish art ui/world/sound restructure next (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Feature [#21](https://github.com/stones2stars/S2S/issues/21) + art ui/world/sound restructure (PARTIAL) + modular-systems rulings (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Terrain [#20](https://github.com/stones2stars/S2S/issues/20) follow-up — river bonus + hills/peak yields + bare-predicate shorthand (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Terrain [#20](https://github.com/stones2stars/S2S/issues/20) — curate terrains + deliveryguy/semantic-sense ownership principle (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Route [#19](https://github.com/stones2stars/S2S/issues/19) — curate routes to JSON cascade + rename registry (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) handover — sharpen the flip-flop lesson (ascertain facts, not appease) (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-16) — Bonus [#18](https://github.com/stones2stars/S2S/issues/18) DONE, next Route [#19](https://github.com/stones2stars/S2S/issues/19) (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) rename registry — add Bonus [#18](https://github.com/stones2stars/S2S/issues/18) section + Trait BonusHappiness row (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) restore previous handover — we don't edit prior handovers (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) vicinity=city/area=continent fix + handover/resume process gates (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Bonus curated (info [#18](https://github.com/stones2stars/S2S/issues/18)) + Trait keep-on-source for bonus happiness (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-15 night) — Tier B COMPLETE + module inclusion confirmed (flabbert)
- store: [#428](https://github.com/stones2stars/S2S/issues/428) module inclusion confirmed case-by-case vs MLF (Tier C/monsters gate) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Trait curated to v3 (info [#17](https://github.com/stones2stars/S2S/issues/17)) — Tier B COMPLETE; simple/complex split (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Corporation curated to v3 (info [#16](https://github.com/stones2stars/S2S/issues/16), FIRST PASS) — Religion-parallel (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Religion curated to v3 (info [#15](https://github.com/stones2stars/S2S/issues/15)) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Civic curated to v3 (info [#14](https://github.com/stones2stars/S2S/issues/14)) — Tier B "first heavy" (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) document the SELF vocabulary token properly (owner-approved) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Tech bGlobal -> requires negative (owner ruling) — religion-uniqueness gate (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Tech curated to v3 (info [#13](https://github.com/stones2stars/S2S/issues/13)) — Tier B SPINE ROOT begins (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) handoff — mark the combat-calculator despair entry DEFERRED (needs early-session-transcript archaeology; predates the git routines) (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) session handover (2026-06-15 evening) — Tier A complete (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Civilization re-curated to v3 (info [#12](https://github.com/stones2stars/S2S/issues/12)) — Tier A COMPLETE (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Property re-curated to v3 (info [#11](https://github.com/stones2stars/S2S/issues/11), first pass) (flabbert)
- store: [#428](https://github.com/stones2stars/S2S/issues/428) exclude zWIP WIP modules (case-by-case); fix BonusClass fallout (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) CivicOption re-curated to v3 (info [#10](https://github.com/stones2stars/S2S/issues/10)) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) BonusClass re-curated to v3 (info [#9](https://github.com/stones2stars/S2S/issues/9)) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Hurry re-curated to v3 (info [#8](https://github.com/stones2stars/S2S/issues/8)) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) CultureLevel re-curated to v3 (info [#7](https://github.com/stones2stars/S2S/issues/7)) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Vote re-curated to v3 (info [#6](https://github.com/stones2stars/S2S/issues/6)) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Victory re-curated to v3 (info [#5](https://github.com/stones2stars/S2S/issues/5)) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Process re-curated to v3 (info [#4](https://github.com/stones2stars/S2S/issues/4)) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Era re-curated to v3 (info [#3](https://github.com/stones2stars/S2S/issues/3)) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) Handicap re-curated to v3 (info [#2](https://github.com/stones2stars/S2S/issues/2)) (flabbert)
- data: [#428](https://github.com/stones2stars/S2S/issues/428) GameSpeed re-curated to v3 (info [#1](https://github.com/stones2stars/S2S/issues/1)) (flabbert)
- docs+toolkit: [#428](https://github.com/stones2stars/S2S/issues/428) lock specs + serial/data-authoring rulings; store.py enables-family (flabbert)
- chore: [#428](https://github.com/stones2stars/S2S/issues/428) reset branch to docs + toolkit; clear generated JSONs for fresh re-pass (flabbert)
- docs: [#428](https://github.com/stones2stars/S2S/issues/428) enabler/disabler cascade spec — v0.3 baseline (availability model) (flabbert)
- docs: publish DESPAIR_INDEX [#6](https://github.com/stones2stars/S2S/issues/6) "Strength by Committee" to main (flabbert)
- docs: publish index updates — Despair [#9](https://github.com/stones2stars/S2S/issues/9), Realism [#7](https://github.com/stones2stars/S2S/issues/7)-8, new Complexity Index (flabbert)
- docs: correct Realism Index [#7](https://github.com/stones2stars/S2S/issues/7) — space has a preparation step (flabbert)
- docs: add Realism Index [#7](https://github.com/stones2stars/S2S/issues/7) — The Net Present Value of the Cosmos (flabbert)
- docs: reciprocal sibling link — Despair Index intro now links to Realism Index (flabbert)
- docs: unified Civilopedia — game-side plan (clean single-source content + loading) (flabbert)
- docs: handicap/difficulty reference (flabbert)
- docs: modder how-to for running the XML validator to find XML errors (flabbert)


## v1.BETA.278 - 2026-06-12

### Ai

- horde courage is pack-anchored and reach scales with warband size ([#409](https://github.com/stones2stars/S2S/issues/409))(flabbert)
### Bug Fixes

- automated workers' danger gates respect standing protection ([#415](https://github.com/stones2stars/S2S/issues/415))(flabbert)
- goody-hut hostiles respect the NPC invisible-unit gate(flabbert)
### Docs

- commentary.md + watcher.ps1 in the Benchmarks folder conventions(flabbert)
### Features

- live log stream over /events - the counter-strike way (Fixes [#419](https://github.com/stones2stars/S2S/issues/419))(flabbert)
    **Fixes [#419](https://github.com/stones2stars/S2S/issues/419)**


### All Changes

- feat: live log stream over /events - the counter-strike way (Fixes [#419](https://github.com/stones2stars/S2S/issues/419)) (flabbert)
    **Fixes [#419](https://github.com/stones2stars/S2S/issues/419)**
- docs: commentary.md + watcher.ps1 in the Benchmarks folder conventions (flabbert)
- fix: automated workers' danger gates respect standing protection ([#415](https://github.com/stones2stars/S2S/issues/415)) (flabbert)
- fix: goody-hut hostiles respect the NPC invisible-unit gate (flabbert)
- ai: horde courage is pack-anchored and reach scales with warband size ([#409](https://github.com/stones2stars/S2S/issues/409)) (flabbert)


## v1.BETA.277 - 2026-06-12

### Ai

- breakdown chance is not bombard - stop the siege-line self-sabotage ([#410](https://github.com/stones2stars/S2S/issues/410))(flabbert)
- pack courage marches at field enemies, not just adjacent ones ([#409](https://github.com/stones2stars/S2S/issues/409))(flabbert)
- horde courage marches the wave and packs engage in the field ([#409](https://github.com/stones2stars/S2S/issues/409))(flabbert)
- barb horde courage - hordes force city attacks at an odds floor ([#409](https://github.com/stones2stars/S2S/issues/409))(flabbert)
- workers respect escorts and standing defense in danger reactions ([#406](https://github.com/stones2stars/S2S/issues/406))(flabbert)
- retire EVAL_MERGE_FACTOR; healer demand scales with stack HP-mass ([#395](https://github.com/stones2stars/S2S/issues/395))(flabbert)
- siege stacks merge to beat the defender ([#395](https://github.com/stones2stars/S2S/issues/395))(flabbert)
- garrison consolidation pass + overwhelmed-split retune ([#395](https://github.com/stones2stars/S2S/issues/395))(flabbert)
- demand gates read strength-weighted counts under Size Matters ([#395](https://github.com/stones2stars/S2S/issues/395))(flabbert)
- strength-weighted force ledgers - SM-aware unit accounting ([#395](https://github.com/stones2stars/S2S/issues/395))(flabbert)
- NPCs may not field invisible units until every civ can counter them(flabbert)
### Balance

- master hunter line +2 strength across the board(flabbert)
### Bug Fixes

- event publish stays one bool check while the server is off ([#407](https://github.com/stones2stars/S2S/issues/407))(flabbert)
- human missions only break when danger overwhelms the plot defense (Fixes [#406](https://github.com/stones2stars/S2S/issues/406))(flabbert)
    **Fixes [#406](https://github.com/stones2stars/S2S/issues/406)**
- C2C_World_Remixed Peaks option scaled hills instead of peaks(flabbert)
### Docs

- a verdict worthy of the gold medal(flabbert)
- the Clandestine Battering Ram takes gold at 113 cb - first over the cap(flabbert)
- owner ruling - docs-only commits go straight to main(flabbert)
- styled REALISM_INDEX.html twin (+ sibling links between the indexes)(flabbert)
- the historical ram footnote - capital equipment, not crackers(flabbert)
- ground the Battering Ram entry in what is certain(flabbert)
- the Clandestine Battering Ram - the oral-tradition siege mechanic(flabbert)
- Realism Index entry 3 - the Clandestine Battering Ram(flabbert)
- Realism Index entries 4+5 - the Grid Before the Generator, the 326 supply chains(flabbert)
- the Realism Index - sibling of the Despair Index for designed absurdities(flabbert)
- pseudo-progress terminals audit rule (owner ruling, [#410](https://github.com/stones2stars/S2S/issues/410))(flabbert)
- barb-pressure-concentrates-on-small-civs balance finding ([#408](https://github.com/stones2stars/S2S/issues/408))(flabbert)
- Size Matters AI literacy plan - owner rulings + phased scope ([#395](https://github.com/stones2stars/S2S/issues/395))(flabbert)
### Features

- human turn-phase events on the /events stream ([#407](https://github.com/stones2stars/S2S/issues/407))(flabbert)
- /events SSE turn-boundary stream on the dev HTTP server (Fixes [#407](https://github.com/stones2stars/S2S/issues/407))(flabbert)
    **Fixes [#407](https://github.com/stones2stars/S2S/issues/407)**
- AI-vs-human benchmarking scheme - collector, Benchmarks/, merge/split logging ([#387](https://github.com/stones2stars/S2S/issues/387))(flabbert)
- /players + /cities telemetry endpoints; gameId playtest identity ([#387](https://github.com/stones2stars/S2S/issues/387))(flabbert)


### All Changes

- ai: breakdown chance is not bombard - stop the siege-line self-sabotage ([#410](https://github.com/stones2stars/S2S/issues/410)) (flabbert)
- docs: a verdict worthy of the gold medal (flabbert)
- docs: the Clandestine Battering Ram takes gold at 113 cb - first over the cap (flabbert)
- docs: owner ruling - docs-only commits go straight to main (flabbert)
- docs: styled REALISM_INDEX.html twin (+ sibling links between the indexes) (flabbert)
- docs: the historical ram footnote - capital equipment, not crackers (flabbert)
- docs: ground the Battering Ram entry in what is certain (flabbert)
- ai: pack courage marches at field enemies, not just adjacent ones ([#409](https://github.com/stones2stars/S2S/issues/409)) (flabbert)
- docs: the Clandestine Battering Ram - the oral-tradition siege mechanic (flabbert)
- docs: Realism Index entry 3 - the Clandestine Battering Ram (flabbert)
- ai: horde courage marches the wave and packs engage in the field ([#409](https://github.com/stones2stars/S2S/issues/409)) (flabbert)
- docs: Realism Index entries 4+5 - the Grid Before the Generator, the 326 supply chains (flabbert)
- docs: the Realism Index - sibling of the Despair Index for designed absurdities (flabbert)
- docs: pseudo-progress terminals audit rule (owner ruling, [#410](https://github.com/stones2stars/S2S/issues/410)) (flabbert)
- balance: master hunter line +2 strength across the board (flabbert)
- ai: barb horde courage - hordes force city attacks at an odds floor ([#409](https://github.com/stones2stars/S2S/issues/409)) (flabbert)
- docs: barb-pressure-concentrates-on-small-civs balance finding ([#408](https://github.com/stones2stars/S2S/issues/408)) (flabbert)
- fix: event publish stays one bool check while the server is off ([#407](https://github.com/stones2stars/S2S/issues/407)) (flabbert)
- feat: human turn-phase events on the /events stream ([#407](https://github.com/stones2stars/S2S/issues/407)) (flabbert)
- feat: /events SSE turn-boundary stream on the dev HTTP server (Fixes [#407](https://github.com/stones2stars/S2S/issues/407)) (flabbert)
    **Fixes [#407](https://github.com/stones2stars/S2S/issues/407)**
- ai: workers respect escorts and standing defense in danger reactions ([#406](https://github.com/stones2stars/S2S/issues/406)) (flabbert)
- fix: human missions only break when danger overwhelms the plot defense (Fixes [#406](https://github.com/stones2stars/S2S/issues/406)) (flabbert)
    **Fixes [#406](https://github.com/stones2stars/S2S/issues/406)**
- ai: retire EVAL_MERGE_FACTOR; healer demand scales with stack HP-mass ([#395](https://github.com/stones2stars/S2S/issues/395)) (flabbert)
- ai: siege stacks merge to beat the defender ([#395](https://github.com/stones2stars/S2S/issues/395)) (flabbert)
- ai: garrison consolidation pass + overwhelmed-split retune ([#395](https://github.com/stones2stars/S2S/issues/395)) (flabbert)
- ai: demand gates read strength-weighted counts under Size Matters ([#395](https://github.com/stones2stars/S2S/issues/395)) (flabbert)
- ai: strength-weighted force ledgers - SM-aware unit accounting ([#395](https://github.com/stones2stars/S2S/issues/395)) (flabbert)
- docs: Size Matters AI literacy plan - owner rulings + phased scope ([#395](https://github.com/stones2stars/S2S/issues/395)) (flabbert)
- fix: C2C_World_Remixed Peaks option scaled hills instead of peaks (flabbert)
- feat: AI-vs-human benchmarking scheme - collector, Benchmarks/, merge/split logging ([#387](https://github.com/stones2stars/S2S/issues/387)) (flabbert)
- ai: NPCs may not field invisible units until every civ can counter them (flabbert)
- feat: /players + /cities telemetry endpoints; gameId playtest identity ([#387](https://github.com/stones2stars/S2S/issues/387)) (flabbert)


## v1.BETA.276 - 2026-06-11

### Ai

- wildlife sorties are harvests - odds floor instead of a ban ([#400](https://github.com/stones2stars/S2S/issues/400))(flabbert)
- garrisons stop sortieing against wildlife; chokeDefend loses the inflated anyAttack (Fixes [#400](https://github.com/stones2stars/S2S/issues/400))(flabbert)
    **Fixes [#400](https://github.com/stones2stars/S2S/issues/400)**
- property-control units commit their journeys and pool at home (Fixes [#396](https://github.com/stones2stars/S2S/issues/396))(flabbert)
    **Fixes [#396](https://github.com/stones2stars/S2S/issues/396)**
- stop hunter fallbacks stranding units in rival territory (Fixes [#392](https://github.com/stones2stars/S2S/issues/392))(flabbert)
    **Fixes [#392](https://github.com/stones2stars/S2S/issues/392)**
- city "vicinity" guarding is radius 2, not 21 tiles; recall garrison members ([#384](https://github.com/stones2stars/S2S/issues/384))(flabbert)
- demote categorically mis-typed CITY_DEFENSE units to their XML default role ([#384](https://github.com/stones2stars/S2S/issues/384))(flabbert)
- two-tier city garrison - no retype on garrisoning, retention hysteresis ([#384](https://github.com/stones2stars/S2S/issues/384))(flabbert)
- subdued/tamed animal economy -- spread the herd, disband the zoo ([#381](https://github.com/stones2stars/S2S/issues/381))(flabbert)
    **Fixes [#381](https://github.com/stones2stars/S2S/issues/381)**
- garrison sortie uses AI_leaveAttack, not the range-inflated anyAttack ([#382](https://github.com/stones2stars/S2S/issues/382))(flabbert)
    **Fixes [#382](https://github.com/stones2stars/S2S/issues/382)**
- border patrol walks only its OWN border ([#24](https://github.com/stones2stars/S2S/issues/24))(flabbert)
- ONE birthmark->direction helper; patrol fans 8 ways; mid-land heads to border ([#24](https://github.com/stones2stars/S2S/issues/24))(flabbert)
- use birthmark parity for the patrol stream split, not getID(flabbert)
- border patrol intercepts before it wanders, and patrollers split streams ([#24](https://github.com/stones2stars/S2S/issues/24))(flabbert)
    **Fixes [#24](https://github.com/stones2stars/S2S/issues/24)**
### Bug Fixes

- register AUTOMATE_SPREAD in GlobalTypes.xml ([#381](https://github.com/stones2stars/S2S/issues/381))(flabbert)
- two always-false guards -- isGameStart never true; rev NPC guard dead ([#105](https://github.com/stones2stars/S2S/issues/105), [#139](https://github.com/stones2stars/S2S/issues/139))(flabbert)
    **Fixes [#105](https://github.com/stones2stars/S2S/issues/105)**
    **Fixes [#139](https://github.com/stones2stars/S2S/issues/139)**
### Chore

- purge the FLB logger experiment (owner ruling)(flabbert)
### Docs

- explain how to get releases (GitHub dist repo or SVN)(flabbert)
- link the S2S Discord from the Despair Index(flabbert)
- despair is now measured in centiphants (cp)(flabbert)
- despair index - the owner identifies the real bug(flabbert)
- despair index entry 2 - The Library of Alexandria, Burned Nightly (95 cE)(flabbert)
- despair index HTML page + standing contribution policy(flabbert)
- The S2S Despair Index (TM)(flabbert)
- record the deferred interior-coverage limitation of border patrol(flabbert)
- release is a strict follower of main (owner ruling)(flabbert)
### Features

- /units live game-state endpoint on the dev HTTP server ([#387](https://github.com/stones2stars/S2S/issues/387))(flabbert)
- GET-only hello-world HTTP server PoC behind a logging BUG option ([#387](https://github.com/stones2stars/S2S/issues/387))(flabbert)


### All Changes

- docs: explain how to get releases (GitHub dist repo or SVN) (flabbert)
- docs: link the S2S Discord from the Despair Index (flabbert)
- Merge pull request [#401](https://github.com/stones2stars/S2S/issues/401) from Stones2Stars/feature/400-garrison-wildlife-sorties (flabbert)
    **Fixes [#400](https://github.com/stones2stars/S2S/issues/400)**
- ai: wildlife sorties are harvests - odds floor instead of a ban ([#400](https://github.com/stones2stars/S2S/issues/400)) (flabbert)
- ai: garrisons stop sortieing against wildlife; chokeDefend loses the inflated anyAttack (Fixes [#400](https://github.com/stones2stars/S2S/issues/400)) (flabbert)
    **Fixes [#400](https://github.com/stones2stars/S2S/issues/400)**
- Merge pull request [#398](https://github.com/stones2stars/S2S/issues/398) from Stones2Stars/docs/centiphants (flabbert)
- docs: despair is now measured in centiphants (cp) (flabbert)
- Merge pull request [#397](https://github.com/stones2stars/S2S/issues/397) from Stones2Stars/feature/396-property-control-stranding (flabbert)
    **Fixes [#396](https://github.com/stones2stars/S2S/issues/396)**
- docs: despair index - the owner identifies the real bug (flabbert)
- ai: property-control units commit their journeys and pool at home (Fixes [#396](https://github.com/stones2stars/S2S/issues/396)) (flabbert)
    **Fixes [#396](https://github.com/stones2stars/S2S/issues/396)**
- Merge pull request [#393](https://github.com/stones2stars/S2S/issues/393) from Stones2Stars/feature/392-hunter-stranding (flabbert)
    **Fixes [#392](https://github.com/stones2stars/S2S/issues/392)**
- Merge pull request [#394](https://github.com/stones2stars/S2S/issues/394) from Stones2Stars/docs/despair-cabv (flabbert)
- docs: despair index entry 2 - The Library of Alexandria, Burned Nightly (95 cE) (flabbert)
- ai: stop hunter fallbacks stranding units in rival territory (Fixes [#392](https://github.com/stones2stars/S2S/issues/392)) (flabbert)
    **Fixes [#392](https://github.com/stones2stars/S2S/issues/392)**
- Merge pull request [#391](https://github.com/stones2stars/S2S/issues/391) from Stones2Stars/feature/384-garrison-tiers (flabbert)
    **Fixes [#384](https://github.com/stones2stars/S2S/issues/384)**
- docs: despair index HTML page + standing contribution policy (flabbert)
- docs: The S2S Despair Index (TM) (flabbert)
- ai: city "vicinity" guarding is radius 2, not 21 tiles; recall garrison members ([#384](https://github.com/stones2stars/S2S/issues/384)) (flabbert)
- ai: demote categorically mis-typed CITY_DEFENSE units to their XML default role ([#384](https://github.com/stones2stars/S2S/issues/384)) (flabbert)
- ai: two-tier city garrison - no retype on garrisoning, retention hysteresis ([#384](https://github.com/stones2stars/S2S/issues/384)) (flabbert)
- Merge pull request [#390](https://github.com/stones2stars/S2S/issues/390) from Stones2Stars/feature/387-units-endpoint (flabbert)
- feat: /units live game-state endpoint on the dev HTTP server ([#387](https://github.com/stones2stars/S2S/issues/387)) (flabbert)
- Merge pull request [#389](https://github.com/stones2stars/S2S/issues/389) from Stones2Stars/feature/387-http-server-poc (flabbert)
- Merge pull request [#388](https://github.com/stones2stars/S2S/issues/388) from Stones2Stars/chore/purge-flb-logger (flabbert)
- feat: GET-only hello-world HTTP server PoC behind a logging BUG option ([#387](https://github.com/stones2stars/S2S/issues/387)) (flabbert)
- chore: purge the FLB logger experiment (owner ruling) (flabbert)
- Merge pull request [#385](https://github.com/stones2stars/S2S/issues/385) from Stones2Stars/fix/381-subdued-animal-economy (flabbert)
    **Fixes [#381](https://github.com/stones2stars/S2S/issues/381)**
- fix: register AUTOMATE_SPREAD in GlobalTypes.xml ([#381](https://github.com/stones2stars/S2S/issues/381)) (flabbert)
- ai: subdued/tamed animal economy -- spread the herd, disband the zoo ([#381](https://github.com/stones2stars/S2S/issues/381)) (flabbert)
    **Fixes [#381](https://github.com/stones2stars/S2S/issues/381)**
- Merge pull request [#383](https://github.com/stones2stars/S2S/issues/383) from Stones2Stars/fix/382-garrison-sortie (flabbert)
    **Fixes [#382](https://github.com/stones2stars/S2S/issues/382)**
- Merge pull request [#375](https://github.com/stones2stars/S2S/issues/375) from Stones2Stars/fix/24-border-patrol (flabbert)
    **Fixes [#24](https://github.com/stones2stars/S2S/issues/24)**
- ai: garrison sortie uses AI_leaveAttack, not the range-inflated anyAttack ([#382](https://github.com/stones2stars/S2S/issues/382)) (flabbert)
    **Fixes [#382](https://github.com/stones2stars/S2S/issues/382)**
- ai: border patrol walks only its OWN border ([#24](https://github.com/stones2stars/S2S/issues/24)) (flabbert)
- docs: record the deferred interior-coverage limitation of border patrol (flabbert)
- Merge branch 'main' into fix/24-border-patrol (flabbert)
- Merge pull request [#374](https://github.com/stones2stars/S2S/issues/374) from Stones2Stars/fix/105-139-dead-guards (flabbert)
    **Fixes [#105](https://github.com/stones2stars/S2S/issues/105)**
- ai: ONE birthmark->direction helper; patrol fans 8 ways; mid-land heads to border ([#24](https://github.com/stones2stars/S2S/issues/24)) (flabbert)
- ai: use birthmark parity for the patrol stream split, not getID (flabbert)
- ai: border patrol intercepts before it wanders, and patrollers split streams ([#24](https://github.com/stones2stars/S2S/issues/24)) (flabbert)
    **Fixes [#24](https://github.com/stones2stars/S2S/issues/24)**
- fix: two always-false guards -- isGameStart never true; rev NPC guard dead ([#105](https://github.com/stones2stars/S2S/issues/105), [#139](https://github.com/stones2stars/S2S/issues/139)) (flabbert)
    **Fixes [#105](https://github.com/stones2stars/S2S/issues/105)**
    **Fixes [#139](https://github.com/stones2stars/S2S/issues/139)**
- Merge pull request [#373](https://github.com/stones2stars/S2S/issues/373) from Stones2Stars/docs/release-branch-convention (flabbert)
- docs: release is a strict follower of main (owner ruling) (flabbert)


## v1.BETA.275 - 2026-06-11

### Ai

- **cityAI:** fix inverted human commerce-emphasis weighting ([#68](https://github.com/stones2stars/S2S/issues/68))(flabbert)
    **Fixes [#68](https://github.com/stones2stars/S2S/issues/68)**
- **cityAI:** fix three valuation bugs in AI_getBuildingYieldValue ([#66](https://github.com/stones2stars/S2S/issues/66))(flabbert)
    **Fixes [#66](https://github.com/stones2stars/S2S/issues/66)**
### Bug Fixes

- drop the per-plot assert in CvPlot::disableGraphicsPaging(flabbert)
- art tag must merge before the base copy (Improvement)(flabbert)
- art tag must merge before the base copy (Bonus/Feature/Terrain)(flabbert)
- **loader:** unset load-order stamp means NOT loaded -- delayed resolution required(flabbert)
### Ci

- temporarily build only the release branch in AppVeyor(flabbert)
### City

- specialist yields receive the city yield modifier like worked tiles ([#317](https://github.com/stones2stars/S2S/issues/317))(flabbert)
### Docs

- record the parity ruling -- excluding specialists from modifiers was a mistake(flabbert)
- record the emphasis-as-city-need-signal ruling ([#367](https://github.com/stones2stars/S2S/issues/367))(flabbert)
- dead-code pass -- 2026-06-11 candidate-generation results(flabbert)
- frame-span findings + the garrison-churn investigation log(flabbert)
- record the 2026-06-10 turn-time cycle and re-rank the levers(flabbert)
- new git rule - verify the current branch immediately before every commit(flabbert)
- AGENTS.md is the single home for rules; CLAUDE.md stays a bootstrap shim(flabbert)
- PR-state git rule + CLAUDE.md bootstrap so repo docs load every session(flabbert)
### Performance Improvements

- frame-span instrumentation -- the doTurn tree missed ~70s/turn of unit AI(flabbert)
- gate + loop-invert resource consumption (its only consumer is optional depletion)(flabbert)


### All Changes

- Merge pull request [#371](https://github.com/stones2stars/S2S/issues/371) from Stones2Stars/docs/emphasis-city-needs-ruling (flabbert)
- Merge pull request [#372](https://github.com/stones2stars/S2S/issues/372) from Stones2Stars/fix/317-specialist-yield-parity (flabbert)
- docs: record the parity ruling -- excluding specialists from modifiers was a mistake (flabbert)
- city: specialist yields receive the city yield modifier like worked tiles ([#317](https://github.com/stones2stars/S2S/issues/317)) (flabbert)
- docs: record the emphasis-as-city-need-signal ruling ([#367](https://github.com/stones2stars/S2S/issues/367)) (flabbert)
- Merge pull request [#366](https://github.com/stones2stars/S2S/issues/366) from Stones2Stars/fix/68-commerce-emphasis-weighting (flabbert)
    **Fixes [#68](https://github.com/stones2stars/S2S/issues/68)**
- **cityAI:** fix inverted human commerce-emphasis weighting ([#68](https://github.com/stones2stars/S2S/issues/68)) (flabbert)
    **Fixes [#68](https://github.com/stones2stars/S2S/issues/68)**
- Merge pull request [#361](https://github.com/stones2stars/S2S/issues/361) from Stones2Stars/fix/66-building-yield-value (flabbert)
    **Fixes [#66](https://github.com/stones2stars/S2S/issues/66)**
- Merge branch 'main' into fix/66-building-yield-value (flabbert)
- Merge pull request [#365](https://github.com/stones2stars/S2S/issues/365) from Stones2Stars/fix/plot-paging-assert-spam (flabbert)
- Merge pull request [#351](https://github.com/stones2stars/S2S/issues/351) from Stones2Stars/data/196-partial-adopters (flabbert)
- Merge pull request [#350](https://github.com/stones2stars/S2S/issues/350) from Stones2Stars/data/196-big-standalone (flabbert)
- Merge pull request [#349](https://github.com/stones2stars/S2S/issues/349) from Stones2Stars/data/196-events (flabbert)
- Merge pull request [#348](https://github.com/stones2stars/S2S/issues/348) from Stones2Stars/data/196-society-systems (flabbert)
- Merge pull request [#347](https://github.com/stones2stars/S2S/issues/347) from Stones2Stars/data/196-world-setup (flabbert)
- Merge pull request [#346](https://github.com/stones2stars/S2S/issues/346) from Stones2Stars/data/196-gameplay-small (flabbert)
- Merge pull request [#345](https://github.com/stones2stars/S2S/issues/345) from Stones2Stars/data/196-graphics-ui (flabbert)
- Merge pull request [#344](https://github.com/stones2stars/S2S/issues/344) from Stones2Stars/data/196-art-family (flabbert)
- fix: drop the per-plot assert in CvPlot::disableGraphicsPaging (flabbert)
- fix: art tag must merge before the base copy (Improvement) (flabbert)
- fix: art tag must merge before the base copy (Bonus/Feature/Terrain) (flabbert)
- **loader:** unset load-order stamp means NOT loaded -- delayed resolution required (flabbert)
- **cityAI:** fix three valuation bugs in AI_getBuildingYieldValue ([#66](https://github.com/stones2stars/S2S/issues/66)) (flabbert)
    **Fixes [#66](https://github.com/stones2stars/S2S/issues/66)**
- Merge pull request [#360](https://github.com/stones2stars/S2S/issues/360) from Stones2Stars/docs/dead-code-pass-findings (flabbert)
- docs: dead-code pass -- 2026-06-11 candidate-generation results (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): complete the five partial adopters (Building/Unit/Promotion/Trait/Improvement) (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): migrate LeaderHead, Civic, UnitCombat to declarative loading (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): migrate CvEventInfo + CvEventTriggerInfo to declarative loading (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): migrate society/system info classes to declarative loading (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): migrate world/setup info classes to declarative loading (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): migrate small gameplay/options info classes to declarative loading (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): migrate graphics/UI info classes to declarative getDataMembers loading (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): migrate the art-info family to declarative getDataMembers loading (flabbert)
- Merge pull request [#343](https://github.com/stones2stars/S2S/issues/343) from Stones2Stars/ci/appveyor-release-only (flabbert)
- ci: temporarily build only the release branch in AppVeyor (flabbert)
- Merge pull request [#342](https://github.com/stones2stars/S2S/issues/342) from Stones2Stars/perf/frame-span-unit-ai-churn (flabbert)
- docs: frame-span findings + the garrison-churn investigation log (flabbert)
- perf+ai: fix the garrison re-decide churn (and two gameplay bugs it concealed) (flabbert)
- perf: frame-span instrumentation -- the doTurn tree missed ~70s/turn of unit AI (flabbert)
- perf: gate + loop-invert resource consumption (its only consumer is optional depletion) (flabbert)
- Merge pull request [#340](https://github.com/stones2stars/S2S/issues/340) from Stones2Stars/perf/turn-time-repository-pilot (flabbert)
- docs: record the 2026-06-10 turn-time cycle and re-rank the levers (flabbert)
- perf+arch: repository skeleton v2, spin guard, choose instrumentation, value retention, scoring index fix (flabbert)
- Merge pull request [#338](https://github.com/stones2stars/S2S/issues/338) from Stones2Stars/chore/196-gamespeed-simplification (flabbert)
- docs: new git rule - verify the current branch immediately before every commit (flabbert)
- [#248](https://github.com/stones2stars/S2S/issues/248): derive turn counts & calendar from era data; delete GameTurnInfos tables (flabbert)
- [#248](https://github.com/stones2stars/S2S/issues/248): GameSpeed/Handicap Percents maps -> named fields; tag-dispatched Adapt grammar (flabbert)
- Merge pull request [#335](https://github.com/stones2stars/S2S/issues/335) from Stones2Stars/chore/310-worldinfo-citylimits-percent (flabbert)
- [#310](https://github.com/stones2stars/S2S/issues/310): migrate CvWorldInfo to declarative loading; Percents map -> iCityLimitsScalePercent (flabbert)
- Merge pull request [#334](https://github.com/stones2stars/S2S/issues/334) from Stones2Stars/feature/infoutil-char-array-and-enum-as-int (flabbert)
- docs: AGENTS.md is the single home for rules; CLAUDE.md stays a bootstrap shim (flabbert)
- docs: PR-state git rule + CLAUDE.md bootstrap so repo docs load every session (flabbert)
- Merge pull request [#332](https://github.com/stones2stars/S2S/issues/332) from Stones2Stars/chore/196-declarative-info-loading-tier2 (flabbert)
- demote CvPlot::changeVisibilityCount negative-cap assert to gated [ENG/viscap] log (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): document declarative info loading in Sources/docs/reference (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): migrate CvMapInfo and CvGoodyInfo (Tier-2) (flabbert)
    **Closes [#249](https://github.com/stones2stars/S2S/issues/249)**
    **Closes [#265](https://github.com/stones2stars/S2S/issues/265)**
- [#196](https://github.com/stones2stars/S2S/issues/196): migrate 7 Tier-2 info classes using the new wrappers (flabbert)
    **Closes [#258](https://github.com/stones2stars/S2S/issues/258)**
    **Closes [#259](https://github.com/stones2stars/S2S/issues/259)**
    **Closes [#272](https://github.com/stones2stars/S2S/issues/272)**
    **Closes [#280](https://github.com/stones2stars/S2S/issues/280)**
    **Closes [#282](https://github.com/stones2stars/S2S/issues/282)**
    **Closes [#290](https://github.com/stones2stars/S2S/issues/290)**
    **Closes [#306](https://github.com/stones2stars/S2S/issues/306)**


## v1.BETA.261 - 2026-06-10

### Map

- mark zone-rework plan paused after A-soft (resume point = A-hard)(flabbert)
- soft-disable inherited multimap + add zone-rework plan(flabbert)
- proactive graphics-paging eviction (PAGING_RESIDENT_SOFT_CAP)(flabbert)
- guard null/dummy entity in CvDLLEntity remove/destroy (fixes map-switch CTD)(flabbert)


### All Changes

- Merge pull request [#331](https://github.com/stones2stars/S2S/issues/331) from Stones2Stars/feature/infoutil-char-array-and-enum-as-int (flabbert)
- Merge pull request [#330](https://github.com/stones2stars/S2S/issues/330) from Stones2Stars/chore/196-declarative-info-loading-tier1 (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): add char-array and enum-as-int wrappers to CvInfoUtil (flabbert)
- [#196](https://github.com/stones2stars/S2S/issues/196): migrate 10 more Tier-1 info classes to declarative getDataMembers (flabbert)
    **Closes [#224](https://github.com/stones2stars/S2S/issues/224)**
    **Closes [#234](https://github.com/stones2stars/S2S/issues/234)**
    **Closes [#239](https://github.com/stones2stars/S2S/issues/239)**
    **Closes [#256](https://github.com/stones2stars/S2S/issues/256)**
    **Closes [#267](https://github.com/stones2stars/S2S/issues/267)**
    **Closes [#274](https://github.com/stones2stars/S2S/issues/274)**
    **Closes [#285](https://github.com/stones2stars/S2S/issues/285)**
    **Closes [#286](https://github.com/stones2stars/S2S/issues/286)**
    **Closes [#299](https://github.com/stones2stars/S2S/issues/299)**
    **Closes [#305](https://github.com/stones2stars/S2S/issues/305)**
- [#196](https://github.com/stones2stars/S2S/issues/196): migrate 8 simple info classes to declarative getDataMembers (flabbert)
    **Closes [#216](https://github.com/stones2stars/S2S/issues/216)**
    **Closes [#226](https://github.com/stones2stars/S2S/issues/226)**
    **Closes [#229](https://github.com/stones2stars/S2S/issues/229)**
    **Closes [#246](https://github.com/stones2stars/S2S/issues/246)**
    **Closes [#250](https://github.com/stones2stars/S2S/issues/250)**
    **Closes [#254](https://github.com/stones2stars/S2S/issues/254)**
    **Closes [#262](https://github.com/stones2stars/S2S/issues/262)**
    **Closes [#283](https://github.com/stones2stars/S2S/issues/283)**
- Merge pull request [#329](https://github.com/stones2stars/S2S/issues/329) from Stones2Stars/fix/325-building-requires-build-vs-operate (flabbert)
    **Fix [#325](https://github.com/stones2stars/S2S/issues/325)**
- Fix [#325](https://github.com/stones2stars/S2S/issues/325): distinguish build vs operate requirements in building help (flabbert)
    **Fix [#325](https://github.com/stones2stars/S2S/issues/325)**
- Merge pull request [#327](https://github.com/stones2stars/S2S/issues/327) from Stones2Stars/map/multimap-soft-disable (flabbert)
- Merge pull request [#328](https://github.com/stones2stars/S2S/issues/328) from Stones2Stars/core/324-minidump-month (flabbert)
    **Fix [#324](https://github.com/stones2stars/S2S/issues/324)**
- Fix [#324](https://github.com/stones2stars/S2S/issues/324): minidump filename month off-by-one (tm_mon + 1) (flabbert)
    **Fix [#324](https://github.com/stones2stars/S2S/issues/324)**
- Map: mark zone-rework plan paused after A-soft (resume point = A-hard) (flabbert)
- Map: soft-disable inherited multimap + add zone-rework plan (flabbert)
- Map: proactive graphics-paging eviction (PAGING_RESIDENT_SOFT_CAP) (flabbert)
- Map: guard null/dummy entity in CvDLLEntity remove/destroy (fixes map-switch CTD) (flabbert)


## v1.BETA.249 - 2026-06-09



### All Changes

- Merge pull request [#323](https://github.com/stones2stars/S2S/issues/323) from Stones2Stars/map/40-space-map-latitude (flabbert)
- Map [#40](https://github.com/stones2stars/S2S/issues/40): derive latitude from the Earth band on space maps (flabbert)


## v1.BETA.246 - 2026-06-09

### Docs

- link Phase 3b followup issues ([#319](https://github.com/stones2stars/S2S/issues/319) stack, [#320](https://github.com/stones2stars/S2S/issues/320) tooltip); note calibration is ongoing(flabbert)
- Phase 3b foundation FinalRelease-playtested; balance is followup scope(flabbert)
- **AGENTS:** nothing here is ever a one-liner — read core docs + trace consumers first(flabbert)


### All Changes

- Merge pull request [#322](https://github.com/stones2stars/S2S/issues/322) from Stones2Stars/combat/320-modifier-breakdown (flabbert)
- **AGENTS:** nothing here is ever a one-liner — read core docs + trace consumers first (flabbert)
- Combat [#320](https://github.com/stones2stars/S2S/issues/320): re-add itemised strength-modifier breakdown via CombatPreview.detailLines (flabbert)
- Merge pull request [#321](https://github.com/stones2stars/S2S/issues/321) from Stones2Stars/combat/319-attackodds-winpct-gate (flabbert)
- docs([#319](https://github.com/stones2stars/S2S/issues/319)): frame aggression tuning as ongoing calibration folded into per-leader work, not a tracked task (flabbert)
- Combat [#319](https://github.com/stones2stars/S2S/issues/319): gate stack attack go/no-go on lead-attacker win%, not goodness (flabbert)
- Merge pull request [#318](https://github.com/stones2stars/S2S/issues/318) from Stones2Stars/combat/phase3b-and-aco-cleanup (flabbert)
- docs: link Phase 3b followup issues ([#319](https://github.com/stones2stars/S2S/issues/319) stack, [#320](https://github.com/stones2stars/S2S/issues/320) tooltip); note calibration is ongoing (flabbert)
- docs: Phase 3b foundation FinalRelease-playtested; balance is followup scope (flabbert)
- Remove dead Advanced Combat Odds (ACO) BUG-options surface (flabbert)
- Phase 3b: route AI attack odds through the binomial engine (flabbert)


## v1.BETA.235 - 2026-06-08

### Docs

- reference note for constructibility/prereq system + [PERF/reqmodel] tag + FASSERT/FinalRelease fact ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2)(flabbert)
- **plans:** record help-text clusters 3 + documented exceptions ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2)(flabbert)
- **plans:** record status-aware renderer + cluster 2 ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2)(flabbert)
- **plans:** record help-text migration cluster 1 ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2)(flabbert)
### Refactor

- **prereq:** model-driven InCity-buildings + civic requirement help ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2)(flabbert)
- **prereq:** status-aware model requirement renderer + building/bonus clusters ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2)(flabbert)
- **prereq:** FinalRelease-visible model-fidelity logging, not asserts ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2)(flabbert)
- **prereq:** model-driven vicinity requirement help text ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2)(flabbert)
- **prereq:** complete building requirement-model GOM coverage ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2)(flabbert)
- **prereq:** unit train-requirement model + index migration ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2)(flabbert)
- **prereq:** unified construction-requirement model ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2)(flabbert)


### All Changes

- Merge pull request [#315](https://github.com/stones2stars/S2S/issues/315) from Stones2Stars/refactor/195-phase2-unified-prereq-model (flabbert)
- docs: reference note for constructibility/prereq system + [PERF/reqmodel] tag + FASSERT/FinalRelease fact ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2) (flabbert)
- **plans:** record help-text clusters 3 + documented exceptions ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2) (flabbert)
- **prereq:** model-driven InCity-buildings + civic requirement help ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2) (flabbert)
- **plans:** record status-aware renderer + cluster 2 ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2) (flabbert)
- **prereq:** status-aware model requirement renderer + building/bonus clusters ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2) (flabbert)
- **prereq:** FinalRelease-visible model-fidelity logging, not asserts ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2) (flabbert)
- **plans:** record help-text migration cluster 1 ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2) (flabbert)
- **prereq:** model-driven vicinity requirement help text ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2) (flabbert)
- **prereq:** complete building requirement-model GOM coverage ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2) (flabbert)
- **prereq:** unit train-requirement model + index migration ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2) (flabbert)
- **prereq:** unified construction-requirement model ([#195](https://github.com/stones2stars/S2S/issues/195) Phase 2) (flabbert)


## v1.BETA.222 - 2026-06-08

### Docs

- mirror sea-AI + bug-hunt knowledge into the repo; mandate in-repo docs(flabbert)
- **agents:** hard rule — never read .vcxproj for build facts (they're dead)(flabbert)
- **plans:** AI architecture north-star — unifying frame for the AI/data rework(flabbert)
- **sea-ai:** link the AI_refreshExploreRange spin root cause to issue [#189](https://github.com/stones2stars/S2S/issues/189)(flabbert)
### Features

- building->improvement yield bonuses + AI worker stranded-city fixes(flabbert)
### Performance Improvements

- **cabv:** static enabler reverse-index for constructibility ([#195](https://github.com/stones2stars/S2S/issues/195))(flabbert)
- **cityAI:** memoize building constructible-set + derived-data repository foundation(flabbert)
- **instrumentation:** CvGame::doTurn phase scopes + cabvset diag + creep tool(flabbert)
### Refactor

- **xml-loading:** declarative loading foundation, bool-list flattening, dead-code removal(flabbert)
    **Fixes [#194](https://github.com/stones2stars/S2S/issues/194)**


### All Changes

- Merge pull request [#314](https://github.com/stones2stars/S2S/issues/314) from Stones2Stars/perf/195-constructibility-enabler-index (flabbert)
- **cabv:** static enabler reverse-index for constructibility ([#195](https://github.com/stones2stars/S2S/issues/195)) (flabbert)
- Merge pull request [#313](https://github.com/stones2stars/S2S/issues/313) from Stones2Stars/refactor/declarative-xml-loading (flabbert)
- **xml-loading:** declarative loading foundation, bool-list flattening, dead-code removal (flabbert)
    **Fixes [#194](https://github.com/stones2stars/S2S/issues/194)**
- **plans:** AI architecture north-star — unifying frame for the AI/data rework (flabbert)
- Merge pull request [#193](https://github.com/stones2stars/S2S/issues/193) from Stones2Stars/perf/turn-instrumentation-and-creep-tool (flabbert)
- **agents:** hard rule — never read .vcxproj for build facts (they're dead) (flabbert)
- **instrumentation:** CvGame::doTurn phase scopes + cabvset diag + creep tool (flabbert)
- Merge pull request [#192](https://github.com/stones2stars/S2S/issues/192) from Stones2Stars/perf/cabv-memoization-and-repo-foundation (flabbert)
- **cityAI:** memoize building constructible-set + derived-data repository foundation (flabbert)
- Merge pull request [#190](https://github.com/stones2stars/S2S/issues/190) from Stones2Stars/feat/building-improvement-yields-and-worker-stranded-fixes (flabbert)
- feat: building->improvement yield bonuses + AI worker stranded-city fixes (flabbert)
- Merge pull request [#188](https://github.com/stones2stars/S2S/issues/188) from Stones2Stars/fix/auto-hunt-sea-leaves-borders (flabbert)
- **sea-ai:** link the AI_refreshExploreRange spin root cause to issue [#189](https://github.com/stones2stars/S2S/issues/189) (flabbert)
- seaExplore hysteresis + docs; detectSpin; [HAI] taxonomy; git-workflow rule ([#187](https://github.com/stones2stars/S2S/issues/187)) (flabbert)
    **Fixes [#187](https://github.com/stones2stars/S2S/issues/187)**
- edits to auto sea hunt (flabbert)
- Auto-hunt sea units leave borders to engage and explore (autoHuntMove) (flabbert)
- Merge pull request [#183](https://github.com/stones2stars/S2S/issues/183) from Stones2Stars/docs/mirror-knowledge-and-sea-ai (flabbert)
- docs: mirror sea-AI + bug-hunt knowledge into the repo; mandate in-repo docs (flabbert)
- Merge pull request [#182](https://github.com/stones2stars/S2S/issues/182) from Stones2Stars/feature/sea-attack-relax-and-logging (flabbert)
- Merge pull request [#181](https://github.com/stones2stars/S2S/issues/181) from Stones2Stars/fix/lowprio-engine-guards (flabbert)
- Merge pull request [#180](https://github.com/stones2stars/S2S/issues/180) from Stones2Stars/fix/lowprio-88-attackodds-bwin (flabbert)
- Merge pull request [#179](https://github.com/stones2stars/S2S/issues/179) from Stones2Stars/fix/lowprio-cvgame (flabbert)
- Merge pull request [#178](https://github.com/stones2stars/S2S/issues/178) from Stones2Stars/fix/lowprio-cvcity (flabbert)
- Sea AI: let attack-sea pursue enemies beyond own waters + log the sea cascade (flabbert)
- Low-priority engine guards: UAF, independent wrap, vassal arg, project cost, null capital ([#78](https://github.com/stones2stars/S2S/issues/78), [#95](https://github.com/stones2stars/S2S/issues/95), [#92](https://github.com/stones2stars/S2S/issues/92), [#108](https://github.com/stones2stars/S2S/issues/108), [#133](https://github.com/stones2stars/S2S/issues/133)) (flabbert)
    **Fixes [#78](https://github.com/stones2stars/S2S/issues/78)**
    **Fixes [#92](https://github.com/stones2stars/S2S/issues/92)**
    **Fixes [#95](https://github.com/stones2stars/S2S/issues/95)**
    **Fixes [#108](https://github.com/stones2stars/S2S/issues/108)**
    **Fixes [#133](https://github.com/stones2stars/S2S/issues/133)**
- Write *bWin in the no-attacker branch of AI_attackOdds; init caller ([#88](https://github.com/stones2stars/S2S/issues/88)) (flabbert)
    **Fixes [#88](https://github.com/stones2stars/S2S/issues/88)**
- Guard divide-by-zero / NaN in flexible difficulty and win-for-losing ([#102](https://github.com/stones2stars/S2S/issues/102), [#103](https://github.com/stones2stars/S2S/issues/103)) (flabbert)
    **Fixes [#102](https://github.com/stones2stars/S2S/issues/102)**
    **Fixes [#103](https://github.com/stones2stars/S2S/issues/103)**
- Low-priority CvCity fixes: health diff out-params, culture-timer assert, dead loop ([#59](https://github.com/stones2stars/S2S/issues/59), [#60](https://github.com/stones2stars/S2S/issues/60), [#64](https://github.com/stones2stars/S2S/issues/64)) (flabbert)
    **Fixes [#59](https://github.com/stones2stars/S2S/issues/59)**
    **Fixes [#60](https://github.com/stones2stars/S2S/issues/60)**
    **Fixes [#64](https://github.com/stones2stars/S2S/issues/64)**


## v1.BETA.192 - 2026-06-05



### All Changes

- Merge pull request [#176](https://github.com/stones2stars/S2S/issues/176) from Stones2Stars/fix/153-conquest-occupation-anarchy (flabbert)
- Merge pull request [#174](https://github.com/stones2stars/S2S/issues/174) from Stones2Stars/fix/agent-89-chooseelection (flabbert)
- Merge pull request [#173](https://github.com/stones2stars/S2S/issues/173) from Stones2Stars/fix/agent-tier3-cvplayerai (flabbert)
- Merge pull request [#172](https://github.com/stones2stars/S2S/issues/172) from Stones2Stars/fix/agent-tier3-cvplayer (flabbert)
- Merge pull request [#171](https://github.com/stones2stars/S2S/issues/171) from Stones2Stars/fix/agent-tier3-selgroup (flabbert)
- Merge pull request [#170](https://github.com/stones2stars/S2S/issues/170) from Stones2Stars/fix/agent-tier3-cvplot (flabbert)
- Cut conquest occupation anarchy to ~1/5 ([#153](https://github.com/stones2stars/S2S/issues/153)) (flabbert)
- Merge pull request [#169](https://github.com/stones2stars/S2S/issues/169) from Stones2Stars/fix/agent-97-research-cost (flabbert)
- Merge pull request [#175](https://github.com/stones2stars/S2S/issues/175) from Stones2Stars/docs/dead-code-xml-pass-plan (flabbert)
- Add plan for the dead-code / dead-XML removal pass (flabbert)
- Merge pull request [#167](https://github.com/stones2stars/S2S/issues/167) from Stones2Stars/fix/agent-tier2-cvplayer (flabbert)
- Merge pull request [#168](https://github.com/stones2stars/S2S/issues/168) from Stones2Stars/fix/agent-99-corp-hq (flabbert)
- Fix shadowed vote and wrong vote-outcome index in AI_chooseElection ([#89](https://github.com/stones2stars/S2S/issues/89)) (flabbert)
    **Fixes [#89](https://github.com/stones2stars/S2S/issues/89)**
- Tier-3 AI decision fixes in CvPlayerAI ([#121](https://github.com/stones2stars/S2S/issues/121), [#124](https://github.com/stones2stars/S2S/issues/124), [#128](https://github.com/stones2stars/S2S/issues/128), [#129](https://github.com/stones2stars/S2S/issues/129), [#132](https://github.com/stones2stars/S2S/issues/132)) (flabbert)
    **Fixes [#121](https://github.com/stones2stars/S2S/issues/121)**
    **Fixes [#124](https://github.com/stones2stars/S2S/issues/124)**
    **Fixes [#128](https://github.com/stones2stars/S2S/issues/128)**
    **Fixes [#129](https://github.com/stones2stars/S2S/issues/129)**
    **Fixes [#132](https://github.com/stones2stars/S2S/issues/132)**
- Tier-3 fixes in CvPlayer: corp trigger validity and resolution master skip ([#113](https://github.com/stones2stars/S2S/issues/113), [#120](https://github.com/stones2stars/S2S/issues/120)) (flabbert)
    **Fixes [#113](https://github.com/stones2stars/S2S/issues/113)**
    **Fixes [#120](https://github.com/stones2stars/S2S/issues/120)**
- Tier-3 fixes in CvSelectionGroup: shadow-unit pairing and pillage tiering ([#86](https://github.com/stones2stars/S2S/issues/86), [#87](https://github.com/stones2stars/S2S/issues/87)) (flabbert)
    **Fixes [#86](https://github.com/stones2stars/S2S/issues/86)**
    **Fixes [#87](https://github.com/stones2stars/S2S/issues/87)**
- Tier-3 correctness fixes in CvPlot ([#77](https://github.com/stones2stars/S2S/issues/77), [#79](https://github.com/stones2stars/S2S/issues/79), [#81](https://github.com/stones2stars/S2S/issues/81)) (flabbert)
    **Fixes [#77](https://github.com/stones2stars/S2S/issues/77)**
    **Fixes [#79](https://github.com/stones2stars/S2S/issues/79)**
    **Fixes [#81](https://github.com/stones2stars/S2S/issues/81)**
- Add cutting-edge discount instead of overwriting it for AI in getResearchCost ([#97](https://github.com/stones2stars/S2S/issues/97)) (flabbert)
    **Fixes [#97](https://github.com/stones2stars/S2S/issues/97)**
- Fix wrong player index in doHeadquarters team-scoring loop ([#99](https://github.com/stones2stars/S2S/issues/99)) (flabbert)
    **Fixes [#99](https://github.com/stones2stars/S2S/issues/99)**
- Tier-2 correctness fixes in CvPlayer ([#107](https://github.com/stones2stars/S2S/issues/107), [#109](https://github.com/stones2stars/S2S/issues/109), [#114](https://github.com/stones2stars/S2S/issues/114), [#116](https://github.com/stones2stars/S2S/issues/116), [#117](https://github.com/stones2stars/S2S/issues/117)) (flabbert)
    **Fixes [#107](https://github.com/stones2stars/S2S/issues/107)**
    **Fixes [#109](https://github.com/stones2stars/S2S/issues/109)**
    **Fixes [#114](https://github.com/stones2stars/S2S/issues/114)**
    **Fixes [#116](https://github.com/stones2stars/S2S/issues/116)**
    **Fixes [#117](https://github.com/stones2stars/S2S/issues/117)**
- Merge pull request [#164](https://github.com/stones2stars/S2S/issues/164) from Stones2Stars/fix/agent-158-diplo-equal (flabbert)
- Merge pull request [#163](https://github.com/stones2stars/S2S/issues/163) from Stones2Stars/fix/agent-mapgen-159-160 (flabbert)
- Merge pull request [#165](https://github.com/stones2stars/S2S/issues/165) from Stones2Stars/fix/agent-161-conscript (flabbert)
- Merge pull request [#166](https://github.com/stones2stars/S2S/issues/166) from Stones2Stars/fix/agent-162-assimilate-capital (flabbert)
- Guard rebel capital in assimilateHandler before war-odds ([#162](https://github.com/stones2stars/S2S/issues/162)) (flabbert)
    **Fixes [#162](https://github.com/stones2stars/S2S/issues/162)**
- Guard getConscriptUnit() in calculatePotentialConscriptUnit ([#161](https://github.com/stones2stars/S2S/issues/161)) (flabbert)
    **Fixes [#161](https://github.com/stones2stars/S2S/issues/161)**
- Fix inverted equal-power filter in CvDiplomacy.filterUserResponse ([#158](https://github.com/stones2stars/S2S/issues/158)) (flabbert)
    **Fixes [#158](https://github.com/stones2stars/S2S/issues/158)**
- Fix Y-axis split guards and dead strip clamp in fractal map gen ([#159](https://github.com/stones2stars/S2S/issues/159), [#160](https://github.com/stones2stars/S2S/issues/160)) (flabbert)
    **Fixes [#159](https://github.com/stones2stars/S2S/issues/159)**
    **Fixes [#160](https://github.com/stones2stars/S2S/issues/160)**


## v1.BETA.163 - 2026-06-05

### Ci

- only run AppVeyor commit builds on main and release(flabbert)
### Docs

- clarify old-vs-new unit pathfinder and USE_OLD_PATH_GENERATOR(flabbert)
- add engine FAStar pathfinding reference(flabbert)
- import C2C community modding + player docs for review(flabbert)


### All Changes

- Merge pull request [#157](https://github.com/stones2stars/S2S/issues/157) from Stones2Stars/fix/agent-156-trait-req-fallback (flabbert)
- Persist modder game options so trait threshold ignores low fallback ([#156](https://github.com/stones2stars/S2S/issues/156)) (flabbert)
    **Fixes [#156](https://github.com/stones2stars/S2S/issues/156)**
- Merge pull request [#155](https://github.com/stones2stars/S2S/issues/155) from Stones2Stars/add-issue-template (flabbert)
- Add a simple bug-report issue form for users (flabbert)
- Fix cannotMaintain skipping higher process tiers (agent-found [#140](https://github.com/stones2stars/S2S/issues/140)) (flabbert)
    **Fixes [#140](https://github.com/stones2stars/S2S/issues/140)**
- Merge pull request [#152](https://github.com/stones2stars/S2S/issues/152) from Stones2Stars/fix/agent-found-cvplayerai-scoring (flabbert)
- Merge pull request [#151](https://github.com/stones2stars/S2S/issues/151) from Stones2Stars/fix/agent-found-83-rbombard-range (flabbert)
- Fix 3 CvPlayerAI scoring/crash bugs (agent-found [#125](https://github.com/stones2stars/S2S/issues/125), [#130](https://github.com/stones2stars/S2S/issues/130), [#134](https://github.com/stones2stars/S2S/issues/134)) (flabbert)
    **Fixes [#125](https://github.com/stones2stars/S2S/issues/125)**
    **Fixes [#130](https://github.com/stones2stars/S2S/issues/130)**
    **Fixes [#134](https://github.com/stones2stars/S2S/issues/134)**
- Merge pull request [#148](https://github.com/stones2stars/S2S/issues/148) from Stones2Stars/fix/agent-found-crash-batch2 (flabbert)
- Merge pull request [#149](https://github.com/stones2stars/S2S/issues/149) from Stones2Stars/fix/agent-found-62-corp-maintenance (flabbert)
- Fix getMinimumRBombardRange() mixing damage-limit and range (agent-found [#83](https://github.com/stones2stars/S2S/issues/83)) (flabbert)
    **Fixes [#83](https://github.com/stones2stars/S2S/issues/83)**
- Merge pull request [#147](https://github.com/stones2stars/S2S/issues/147) from Stones2Stars/fix/agent-found-84-continuemission (flabbert)
- Merge pull request [#150](https://github.com/stones2stars/S2S/issues/150) from Stones2Stars/ci/appveyor-build-filter (flabbert)
- ci: only run AppVeyor commit builds on main and release (flabbert)
- Fix calcCorporateMaintenance compounding over-charge (agent-found [#62](https://github.com/stones2stars/S2S/issues/62)) (flabbert)
    **Fixes [#62](https://github.com/stones2stars/S2S/issues/62)**
- Fix 4 more null-deref / OOB crashes (agent-found, crash batch 2) (flabbert)
    **Fixes [#91](https://github.com/stones2stars/S2S/issues/91)**
    **Fixes [#85](https://github.com/stones2stars/S2S/issues/85)**
    **Fixes [#119](https://github.com/stones2stars/S2S/issues/119)**
    **Fixes [#123](https://github.com/stones2stars/S2S/issues/123)**
- Fix continueMission() dangling missionNode (agent-found [#84](https://github.com/stones2stars/S2S/issues/84)) (flabbert)
    **Fixes [#84](https://github.com/stones2stars/S2S/issues/84)**
- Merge pull request [#145](https://github.com/stones2stars/S2S/issues/145) from Stones2Stars/fix/agent-found-python (flabbert)
- Merge pull request [#144](https://github.com/stones2stars/S2S/issues/144) from Stones2Stars/fix/agent-found-city-ai (flabbert)
- Merge pull request [#143](https://github.com/stones2stars/S2S/issues/143) from Stones2Stars/fix/agent-found-unit-ai (flabbert)
- Merge pull request [#146](https://github.com/stones2stars/S2S/issues/146) from Stones2Stars/docs/pathfinding-reference (flabbert)
- Merge pull request [#142](https://github.com/stones2stars/S2S/issues/142) from Stones2Stars/fix/agent-found-crash-batch (flabbert)
- docs: clarify old-vs-new unit pathfinder and USE_OLD_PATH_GENERATOR (flabbert)
- docs: add engine FAStar pathfinding reference (flabbert)
- Fix 3 Python logic bugs (agent-found, batch 2c) (flabbert)
    **Fixes [#136](https://github.com/stones2stars/S2S/issues/136)**
    **Fixes [#137](https://github.com/stones2stars/S2S/issues/137)**
    **Fixes [#138](https://github.com/stones2stars/S2S/issues/138)**
- Fix 5 City-AI logic bugs (agent-found, batch 2b) (flabbert)
    **Fixes [#58](https://github.com/stones2stars/S2S/issues/58)**
    **Fixes [#65](https://github.com/stones2stars/S2S/issues/65)**
    **Fixes [#67](https://github.com/stones2stars/S2S/issues/67)**
    **Fixes [#69](https://github.com/stones2stars/S2S/issues/69)**
    **Fixes [#70](https://github.com/stones2stars/S2S/issues/70)**
- Fix 7 Unit-AI logic bugs (agent-found, batch 2a) (flabbert)
    **Fixes [#49](https://github.com/stones2stars/S2S/issues/49)**
    **Fixes [#51](https://github.com/stones2stars/S2S/issues/51)**
    **Fixes [#52](https://github.com/stones2stars/S2S/issues/52)**
    **Fixes [#53](https://github.com/stones2stars/S2S/issues/53)**
    **Fixes [#54](https://github.com/stones2stars/S2S/issues/54)**
    **Fixes [#55](https://github.com/stones2stars/S2S/issues/55)**
    **Fixes [#56](https://github.com/stones2stars/S2S/issues/56)**
- Fix 10 crash / null-deref / data-corruption bugs (agent-found, multi-line) (flabbert)
    **Fixes [#75](https://github.com/stones2stars/S2S/issues/75)**
    **Fixes [#73](https://github.com/stones2stars/S2S/issues/73)**
    **Fixes [#80](https://github.com/stones2stars/S2S/issues/80)**
    **Fixes [#63](https://github.com/stones2stars/S2S/issues/63)**
    **Fixes [#93](https://github.com/stones2stars/S2S/issues/93)**
    **Fixes [#94](https://github.com/stones2stars/S2S/issues/94)**
    **Fixes [#104](https://github.com/stones2stars/S2S/issues/104)**
    **Fixes [#110](https://github.com/stones2stars/S2S/issues/110)**
    **Fixes [#111](https://github.com/stones2stars/S2S/issues/111)**
    **Fixes [#112](https://github.com/stones2stars/S2S/issues/112)**
- Merge pull request [#141](https://github.com/stones2stars/S2S/issues/141) from Stones2Stars/fix/agent-found-oneliners (flabbert)
- Drop the getExtraFreedomFighters change ([#118](https://github.com/stones2stars/S2S/issues/118)) — ambiguous intent, no callers (flabbert)
- Merge pull request [#96](https://github.com/stones2stars/S2S/issues/96) from Stones2Stars/docs/import-c2c-community-docs (flabbert)
- Fix 15 one-liner correctness bugs from the agent-found review (flabbert)
    **Fixes [#50](https://github.com/stones2stars/S2S/issues/50)**
    **Fixes [#74](https://github.com/stones2stars/S2S/issues/74)**
    **Fixes [#76](https://github.com/stones2stars/S2S/issues/76)**
    **Fixes [#82](https://github.com/stones2stars/S2S/issues/82)**
    **Fixes [#90](https://github.com/stones2stars/S2S/issues/90)**
    **Fixes [#98](https://github.com/stones2stars/S2S/issues/98)**
    **Fixes [#101](https://github.com/stones2stars/S2S/issues/101)**
    **Fixes [#100](https://github.com/stones2stars/S2S/issues/100)**
    **Fixes [#106](https://github.com/stones2stars/S2S/issues/106)**
    **Fixes [#115](https://github.com/stones2stars/S2S/issues/115)**
    **Fixes [#118](https://github.com/stones2stars/S2S/issues/118)**
    **Fixes [#135](https://github.com/stones2stars/S2S/issues/135)**
    **Fixes [#131](https://github.com/stones2stars/S2S/issues/131)**
    **Fixes [#127](https://github.com/stones2stars/S2S/issues/127)**
    **Fixes [#126](https://github.com/stones2stars/S2S/issues/126)**
- docs: import C2C community modding + player docs for review (flabbert)


## v1.BETA.123 - 2026-06-04

### Docs

- finish case rename (banana -> docs) and fix references(flabbert)
- add player-facing game-mechanics documentation(flabbert)
- restructure developer docs into reference/ and plans/(flabbert)
### Temp

- rename Docs -> banana (case-rename step 1/2)(flabbert)


### All Changes

- Merge pull request [#71](https://github.com/stones2stars/S2S/issues/71) from Stones2Stars/fix/unit-city-review-bugs (flabbert)
- Merge pull request [#72](https://github.com/stones2stars/S2S/issues/72) from Stones2Stars/docs/restructure (flabbert)
- docs: finish case rename (banana -> docs) and fix references (flabbert)
- temp: rename Docs -> banana (case-rename step 1/2) (flabbert)
- docs: add player-facing game-mechanics documentation (flabbert)
- docs: restructure developer docs into reference/ and plans/ (flabbert)
- Fix three verified CvUnit/CvCity correctness bugs (flabbert)
    **Fixes [#48](https://github.com/stones2stars/S2S/issues/48)**
    **Fixes [#57](https://github.com/stones2stars/S2S/issues/57)**
    **Fixes [#61](https://github.com/stones2stars/S2S/issues/61)**


## v1.BETA.114 - 2026-06-04



### All Changes

- Merge pull request [#47](https://github.com/stones2stars/S2S/issues/47) from Stones2Stars/ai-property-control-and-diagnostics (flabbert)
- Add AI tagged-logging developer reference (flabbert)
- Fix two mature-game asserts that flooded Asserts.log (flabbert)
- Rework AI property-control assignment and fix the production gate (flabbert)
- Fix never-ending-turn hang from AI unit re-evaluation spin (flabbert)
- Add AI unit/combat/production diagnostic logging (flabbert)
- Fix BetterBTSAI.cpp after union-merge of the ai-logging branches (flabbert)
- Merge remote-tracking branch 'origin/ai-logging/contractbroker' (flabbert)
- Merge remote-tracking branch 'origin/ai-logging/combat' (flabbert)
- Merge remote-tracking branch 'origin/ai-logging/gameinfo' (flabbert)
- Merge remote-tracking branch 'origin/ai-logging/founding' (flabbert)
- Merge remote-tracking branch 'origin/ai-logging/espionage' (flabbert)
- Merge remote-tracking branch 'origin/ai-logging/group' (flabbert)
- Merge remote-tracking branch 'origin/ai-logging/city' (flabbert)
- Merge remote-tracking branch 'origin/ai-logging/unit' (flabbert)
- Make ContractBroker logging heavy and structurally consistent (flabbert)
- Add [CTB] ContractBroker decision logging (flabbert)
- Add [COM] combat decision logging (flabbert)
- Add [GAME] session header log (GameInfo.log) (flabbert)
- Add [FND] city-founding decision logging (flabbert)
- Add [ESP] espionage decision logging (flabbert)
- Add [GRP] group/army coordination logging (flabbert)
- Enrich [UNT] logging with committed mission intent ([UNT/mission]) (flabbert)
- Add [CIT] city production decision logging (verbose at choices) (flabbert)
- Add [UNT] unit AI behaviour logging (flabbert)
- Add [WAR] team war/strategy decision logging (flabbert)
- Merge pull request [#29](https://github.com/stones2stars/S2S/issues/29) from Stones2Stars/ai-decision-logging (flabbert)
- Fix four AI decision-making bugs surfaced by the new logging (flabbert)
- Set per-player AI helper owners on load (CvPlayer::read) (flabbert)
- Log realized trade items in CvDeal::startTrade ([DIP/trade]) (flabbert)
- Add AI logging rollout plan to docs (flabbert)
- Add CvDecisionAI flavour/decision logging; retire legacy BBAI logging (flabbert)


## v1.BETA.85 - 2026-06-04



### All Changes

- Merge pull request [#28](https://github.com/stones2stars/S2S/issues/28) from Stones2Stars/fix-worker-escort-stall-and-network-automation (flabbert)
- Stop workers stalling on WAIT_FOR_ESCORT in foreign territory (flabbert)
- Merge pull request [#27](https://github.com/stones2stars/S2S/issues/27) from Stones2Stars/fix-event-city-ring-targeting (flabbert)
- Fix city events ringing a random tile instead of the city (flabbert)
- Merge pull request [#26](https://github.com/stones2stars/S2S/issues/26) from Stones2Stars/worker-city-commitment (flabbert)
- Stop workers abandoning their city when they stray into another's radius (flabbert)


## v1.BETA.75 - 2026-06-03



### All Changes

- Merge pull request [#22](https://github.com/stones2stars/S2S/issues/22) from Stones2Stars/combat-simplification (flabbert)
- Combat scope doc: record removal phase complete + Phase 3a done (flabbert)
- Show the combat-odds bar in the minimal and assassinate previews too (flabbert)
- Restore the graphical combat-odds bar in the combat tooltip (flabbert)
- Make asserts fire properly: remove the bIgnoreAlways=true suppression hack (flabbert)
- Log asserts in the Assert build instead of popping dialogs (flabbert)
- Restore live element definitions wrongly stripped from the unit schema (flabbert)
- Add Phase 3b plan: route AI win-% through the binomial engine (flabbert)
- Phase 3a: unify resolution + odds onto a shared RoundModel (Layer 1) (flabbert)
- Remove last affliction/equipment vestiges: NoSpread, Afflict params, equipment category (flabbert)
- Clean orphans from removed combat options (afflictions/equipment) (flabbert)
- Combat scope: confirm KEEP for REALISTIC_SIEGE/AMNESTY/HIDE_SEEK/WITHOUT_WARNING (flabbert)
- R4 Phases 2-7: remove inert affliction/critical/fortitude scaffolding (flabbert)
- R4 Phase 1 checkpoint: remove OUTBREAKS_AND_AFFLICTIONS game option (flabbert)
- R5a+R5b: remove dodge/precision + armor/puncture combat stats (flabbert)
- Combat simplification checkpoint: CvCombatModel + CvHunterAI + R1-R4 removals (flabbert)


## v1.BETA.61 - 2026-06-01



### All Changes

- increase strength of hunters in earlygame (flabbert)


## v1.BETA.59 - 2026-06-01



### All Changes

- Merge pull request [#21](https://github.com/stones2stars/S2S/issues/21) from Stones2Stars/feature/size-matters-group-merge (flabbert)
- Size Matters: enable bulk merge across a selection group (flabbert)
- Merge pull request [#20](https://github.com/stones2stars/S2S/issues/20) from Stones2Stars/feature/configurable-production-overflow-cap (flabbert)
- Add add-bug-option project skill (flabbert)
- Make production overflow cap a configurable BUG option (flabbert)
- Updated text for increasing difficulty, cibola peasant 240-160 work rate to better be compared to normal work rate for his age, tiny nerf to set captive free option food reward, nerf to negligent additional -1 happiness, and reduced free city and distance upkeep by 10% should make it worse for free gold city spam printing, amber mine now needs mining camp, fixed scroll maker now with printing press removes its commerce instead of costing gold, subdued wolverine no longer builds enclosure rodent, removed fresh water as prereq for seed camp since it allowed it to be built on ice terain next to a river Ordered all options in xml to be same as in backend so options wont have wrong description aka turning on wrong options Fixed via appia wonder route bug Add 5 gold to capital as temp fix for economy changes Restored tribal guard as auto start unit but still is buildable if dies and can be upgraded as a temp fix until ai can survive fixed some typos neanderthall tribe guardian now promotes corectly unlocking chasing now will give a free chaser like gathering gives gatherer persistence hunting will now give 1 free chaser to all who research it and 1 more to the first one to research it (to speed up and make early game a bit less boring, also i think is good paralele to hunter/gatherer dynamics) (SimoCvijic0)


## v1.BETA.50 - 2026-06-01



### All Changes

- make without warning default on (flabbert)
- reorder the gameoption xml so that it matches with gameoption enum (flabbert)
- Add UNITAI selection & unit-production documentation (flabbert)
- Fix stale LaunchC2C.bat references to LaunchS2S.bat (flabbert)


## v1.BETA.45 - 2026-05-31



### All Changes

- One-time svn delete of C2C.bat (renamed to S2S.bat) (flabbert)


## v1.BETA.43 - 2026-05-31



### All Changes

- Rename deployed launcher C2C.bat to S2S.bat (flabbert)
- Stage README + CHANGELOG into both SVN and Git deploy roots (flabbert)
- Use canonical Stones2Stars/Stones2Stars.git casing for the mirror URL (flabbert)


## v1.BETA.39 - 2026-05-31

### FPKCLEAN

- add GitHub distribution mirror to deploy + sub-100MB FPK cap(flabbert)


### All Changes

- FPKCLEAN: add GitHub distribution mirror to deploy + sub-100MB FPK cap (flabbert)


## v1.BETA.37 - 2026-05-30



### All Changes

- Merge pull request [#19](https://github.com/stones2stars/S2S/issues/19) from Stones2Stars/feature/next-trait-culture-bug-option (flabbert)
- Move NEXT_TRAIT_CULTURE_REQ_PERCENT to a BUG menu option (flabbert)


## v1.BETA.33 - 2026-05-30



### All Changes

- Merge pull request [#18](https://github.com/stones2stars/S2S/issues/18) from Stones2Stars/feature/cityimprovechanges (flabbert)
- rework city and worker improvement (flabbert)
- update agents md (flabbert)
- fix python error in via appia (flabbert)
- add claude skills, update agents.md and update gitignoire (flabbert)
- add 6 base gold to capital (flabbert)


## v1.BETA.28 - 2026-05-29



### All Changes

- Merge pull request [#17](https://github.com/stones2stars/S2S/issues/17) from Stones2Stars/feature/worker-ai-and-plot-snapshot (flabbert)
- Worker AI overhaul + plot snapshot logger (flabbert)
- Merge pull request [#15](https://github.com/stones2stars/S2S/issues/15) from Stones2Stars/feature/addinforepositories (flabbert)
- remove annoying error when loading game after previous game has already been loaded (flabbert)
- Merge pull request [#14](https://github.com/stones2stars/S2S/issues/14) from Stones2Stars/feature/buildingsrepo-coverage (flabbert)
- Merge pull request [#13](https://github.com/stones2stars/S2S/issues/13) from Stones2Stars/feature/buildsrepo-worker-coverage (flabbert)
- Merge pull request [#16](https://github.com/stones2stars/S2S/issues/16) from Stones2Stars/feature/sparsify-civic-perinfo-arrays (flabbert)
- sparsify civic and event per-building dense-loop callers (flabbert)
- expand BuildingsRepo with worldWonders, withFreeStartEra, autoBuildings (flabbert)
- add BuildsRepo::routeBuilds and migrate CvPlot::getBuildTime (flabbert)
- introduce Repos pattern with BuildingsRepo and BuildsRepo (flabbert)
- add claude generated doProduction docs (flabbert)


## v1.BETA.9 - 2026-05-27



### All Changes

- ensure mapscript does not crash with graphics paging off (flabbert)


## v1.BETA.7 - 2026-05-27



### All Changes

- add claude generated docs on how mapscripts work (flabbert)
- remove cache from appveyor (flabbert)
- Merge pull request [#12](https://github.com/stones2stars/S2S/issues/12) from Stones2Stars/splitinfos (flabbert)
- Merge branch 'splitinfos' of https://github.com/stones2stars/s2s into splitinfos (flabbert)
- updat einclude (flabbert)
- split out infos to individual files (flabbert)
- add claude folder to gitignore (flabbert)
- update contractbroker readme (flabbert)
- s2s patch111 (SimoCvijic0)
- Nerf to mahogany woodcutter to be a bit better than a mammoth worker that is unlocked in same tech 240 -> 160 work rate. Increased trained cat and its combat line upkeep by 1 as they are OP. Moved gold vault to be a national wonder from a regular building. Fixed grand marine festival coin from vicinity resources now is added. (SimoCvijic0)
- updat einclude (flabbert)
- split out infos to individual files (flabbert)
- transfer updates from c2c (SimoCvijic0)


## v1.BETA.27 - 2026-05-18



### All Changes

- make units or features not disappear with graphics paging off (flabbert)


## v1.BETA.25 - 2026-05-17



### All Changes

- use correct storage (flabbert)
- make vscode no longer try to set compiler to 2017 (flabbert)
- make intellisense not cry when using foreach_ (flabbert)


## v1.BETA.21 - 2026-05-14



### All Changes

- referenec rename stage 1 (flabbert)


## v1.BETA.18 - 2026-05-13



### All Changes

- rename usersettings folder to Stones2Stars (quickfix) (flabbert)


## v1.BETA.17 - 2026-05-13



### All Changes

- add latest c2c changes (flabbert)


## v1.BETA.14 - 2026-05-13



### All Changes

- use finalrelease (flabbert)


## v1.BETA.13 - 2026-05-13



### All Changes

- use token (flabbert)
- fix tags? maybe? (flabbert)
- do I really need git user when I have fully connected the repo? (flabbert)
- fix missing tag manipulation (flabbert)
- debug release pipe (flabbert)
- update fpkbuilder (flabbert)
- update fpkbuilder (flabbert)
- update secrets (flabbert)
- use fpkbuilder instead of fpklive (flabbert)
- add  svn build to cache (flabbert)
- test appveyor (flabbert)
- remove image from appveyor (flabbert)
- add Ai generated docs, and AGENTS.md (flabbert)
- remove appveyour cache, it does not work (flabbert)
- add new fpk builder (flabbert)


## v1.BETA.2 - 2026-02-07



### All Changes

- backup of old background (flabbert)
- change background (flabbert)
- fix (SimoCvijic0)
- fix (SimoCvijic0)
- fix (SimoCvijic0)
- removed typo removed typo removed typo removed typo added flavour for ancient customs 20. Shattered the abomination of the ancient customs and will do so eventually with all such buildings as they are counter to the     idea of a civ game, giving bonuses for all buildings even ones you can't build.... Now it replaces a few buildings     that all can build in any city and has its own small bonuses to boost its importance. 19. Units that fight disease and units that educate in cities now will get passive xp per turn as they do those activities rest of fixes 18. Animals can no longer fortify sry beavers 17. New vicinity Bonus mechanic update, if tile is not worked, improved, connected the vicinity bonus will not count. Before it only mattered that it exists this now shifts more power to tiles. Also, most buildings now shifted from global to vicinity bonuses only. 14. All auto build behavioral buildings are now immune to destruction by events, such as alpha male, stick gatherer etc. Earthquake event now doesnt kill pop when it should not, and duck cant go on mountain peaks Wembley stadium is now world wonder instead of national Muddy now gives 1 hammer instead of food 13. Last but not least a new economic empire resource sistem that is here to give purpose to stacking resources. Having 1 or 5 oil doesn't matter as long as you have 1. Not any more now empire resource sistem gives global bonuses for every copy of resource your empire has. Oil as an example gives 2 hammers per copy so stacking 5 oils gives 10 hammers. This also provides a local bonus for the city for the remaining raw value. Example grain gives 2 global and 2 local food bonus to a city. 13. Last but not least a new economic empire resource sistem that is here to give purpose to stacking resources. Having 1 or 5 oil doesn't matter as long as you have 1. Not any more now empire resource sistem gives global bonuses for every copy of resource your empire has. Oil as an example gives 2 hammers per copy so stacking 5 oils gives 10 hammers. This also provides a local bonus for the city for the remaining raw value. Example grain gives 2 global and 2 local food bonus to a city. 12. And now finally the balance changes: 12. And now finally the balance changes: Tech commit 11. Reworked the prehistoric, ancient, classical and medieval tech tree to better match historical accuracy - All units buildings that were moved up down left right were rebalanced according to the strength and cost of the   place they are now in the tech three ( balance is not changed cost per tech lvl ). - Most notable changes, cavalry becomes available after chariots in ancient - Elephants become available after military training in classical - Christianity from classical - Many other changes on removing useless prereq teches to enable a smoother flow explore the new tree and new strategies 10. Changed 95% of buildings that gave gold into commerce other than ones that makes sense to give gold: - Exemptions are buildings like tax office, gambling houses, thieves etc... - Makes economy more real by managing tax rates when in need of gold instead of just getting flat gold direct from buildings   sliders have purpose again. - Drastically improves AI by reducing its 2 big weaknesses. First AI stacks useless gold and does nothing with it   now if he has enough gold AI maxes out research and since most buildings are now commerce AI is much more potent in   researching then before without loosing his combat edge. Second AI won't send you 100000 gold for chicken because AI won't have   100000 gold lying around. - Changed all global bonuses to buildings to local ( almost all ) this is also another nerf to building meta and moving to tiles   primacy. Cities that have good local bonuses can have stronger buildings but because you have wheat in africa doesn't mean bakery in   siberia makes more bread instantly when in ancient age. (Note im looking into making stackable vicinity bonuses to make this   even more powerful and flavorful) - Changed all housing in same principle - Adjusted great persons and specialists in same principle 9. Due to previous yield changes and the increase of hunting reward from previous updates base city growth threshold has been increased from 124 -> 130, the per lvl scale will remain the same. 8. In the same idea as with the raw yield all improvements have their yield increased by 1 where appropriate 7. Raw resource yield buff. Every raw resource in the game has had its base yield increased by +1. The goal is simple: -Make resource tiles matter more -Reduce late game building power -Preserve each resource’s intended role Instead of listing 108 individual changes, this was done systematically and consistently across all raw resources. 6. Added building obsidian gatherer 0/1/2 yield works same as rice gatherer etc... 5. Events fixes: - Bugfix for text for event kava - Fixed event found murex gave clam now gives murex - Event pirates of the neutral zones now triggers correctly 4. Implemented scaling per era unit supply costs 1 x Age starting from prehistoric as base 1 then ancient 2 etc... Idea is to have a better simulated gold sink, as 1 gold for stone thrower and 1 gold for panzer makes no sense. 3. Initial free units outside reduced to 5 from 10 and gold cost increased from 0.5 to 0.75 per unit ( a 50% increase). 2.Improved ai build wealth logic to allow for ai to go sometimes into negative forcing his units to disband so he can resume building buildings rather than getting stuck on wealth. (Noticed 2/3x better AI score as game progresses especially on harder difficulties..) 1. Special units reduced upkeep. Healers, Law Enforcement and Entertainers upkeep reduced by 1 for all ages (SimoCvijic0)
- Merge remote-tracking branch 'origin/main' (SimoCvijic0)
- update (SimoCvijic0)
- fix caching? (flabbert)


## v1.BETA.31 - 2025-11-17



### All Changes

- let username be visible (flabbert)
- go back to finalrelease for release build (flabbert)


## v1.BETA.29 - 2025-11-17



### All Changes

- update user and pass (flabbert)
- use flabbert user (flabbert)
- add the git stuff (flabbert)
- take debugging back to square one (flabbert)
- use dummy commit_desc (flabbert)
- use debug build to speed up testing (flabbert)
- go back to cloud until fpklive is rebuilt (flabbert)
- add discord notifications (flabbert)
- we seem to need to copy the info into the yml file? (flabbert)
- clean up unused parts of deploy scripts, define cloud and image in appveyour (flabbert)
- define environment variables in project (flabbert)
- add i-still-use-this to git whatchanged (flabbert)
- latest, and last from c2c (flabbert)
- update gitignore to not have unpackedassets, and remove actions (flabbert)
- Merge remote-tracking branch 'origin/main' (SimoCvijic0)
- test (SimoCvijic0)
- update appveyor script, remove secrets (flabbert)
- update install batfile to use S2S instead (flabbert)
- rename launch file (flabbert)
- rename ini file (flabbert)
- remove bad commit from old times (flabbert)
- First commit fix owls cant fly on mountain peaks (SimoCvijic0)
- remove c2c mentions in readme (flabbert)
- initial move (flabbert)

