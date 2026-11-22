# Map: the being model's first slice

Label: wayfinder:map

## Destination

A `PRD.md` in this directory for the first vertical slice of the new core described in [ADR 0002](../../docs/adr/0002-beings-decide-through-nature-mind-and-world.md) and [ADR 0003](../../docs/adr/0003-new-being-core-keeps-only-the-leaf-modules.md), ready to be split by `to-issues`. The slice runs headless (tests and a script, no UI) and keeps the seam the UI uses today: create a run from a seed and a configuration, step one Tick, read a plain read-only snapshot, subscribe to an event stream. When the frontier is empty, `to-prd` writes the PRD. Implementation is not part of this map.

## Notes

- This is a new core, not a refactor: behaviour changes along with the architecture. The current game stays as it is and keeps running until a later slice switches the UI over.
- Domain language lives in `GLOSSARY.md` (the "Being model" sections). Use its terms and avoid the synonyms it lists; sharpen it while grilling.
- Grilling tickets call the `grilling` and `domain-modeling` skills; prototype tickets call `prototype`. Prototypes are throwaway and linked from the ticket, never merged into `src/`.
- The UI seam today: `src/ui/main.ts` uses only `new Game({ seed, ... })`, `game.step()`, `game.view()` (plain `Game*View` types) and `game.onEvent(listener)`. The shape is kept; the snapshot's contents may change.
- The combat engine already runs one Round at a time (`enc.runRound()` in `src/combat/battlecast.ts`), so the decision points between Rounds need no engine change.
- No regression parity with the current game (ADR 0003). Determinism is required: a seed plus a Journal reproduces a run.
- Tickets live in [issues/](issues/), each with `Type`, `Status` and `Blocked by` lines, as `docs/agents/issue-tracker.md` describes.

## Decisions so far

- [Slice story](issues/01-slice-story.md): Parties (2, with 3- and 10-Party runs) save a Business-owned Holding from a Boss-led Horde through a Contract on a Board owned by a placeholder Town, along one Road of Milestones; gold is starting Purses, Holding income while safe and set-aside rewards.
- [Being contract](issues/02-being-contract.md): Needs carry kind, Urgency 1–20 and an optional `about`; a Mind has one `consult(question)` returning a Decision with a Reason; a Plan is a fixed list of Actions with a Resolve (a DC met by any other Need) and the Things it relies on; waiting is a Plan with no steps; a failed step consults the Mind next Tick, and news about a Thing the Plan relies on consults it as soon as the Being learns it.
- [Code layout and carry-over](issues/04-code-layout-and-carry-over.md): new core in `src/being/`; `src/core/` and `src/items/` (potions moved in) shared and frozen, hero record, Hit Dice rolls and the coin engine copied and trimmed; a vitest import test keeps three zones apart.
- [Journal, configuration and determinism](issues/08-journal-configuration-and-determinism.md): each Being owns an injected Rng its Mind draws from; a Journal entry records one consultation whole (Tick, Being, number, Question, Needs, Knowledge, Decision with Reason, optional Rng state); a replay reads Decisions from the Journal and restores the Rng, and a scripted Mind fails at once on a mismatch or when it runs out; configuration names Natures and Minds by kind and by Being from registries; `createRun` takes a second, optional argument of implementations (Rng factory, Journal recorder, registry entries, scripts).
- [Tick settlement](issues/03-tick-settlement.md): every Being decides against the start-of-Tick world, then the world settles in fixed phases: Owners act on their own Things, each Owner answers all its requests at once (accepting past a Thing's capacity fails the run), Contests settle ownerless Things from a dice stream per Thing per Tick, hostile Actions are taken by force unless resisted; lasting Actions advance one Tick at a time as real state, and a broken Long rest starts over.
- [Groups in the slice](issues/05-groups-in-the-slice.md): a Group acts as one, carrying the Members that follow it; its Mind is a strategy from an open set (`leader`, `majority`) whose Members vote between drafted options, each vote its own Journal entry; leaders come from a best-skill Contest (a Horde's Boss among the highest challenge rating); Members' Needs fold in at the highest Urgency; outside town a Member always follows, and serious lost votes build a grievance that, back in town and paid, it wipes by staying or keeps by leaving with its pack and its share of the Purse; death ends membership; a Horde fights on when its Boss falls.
- [Knowledge in the slice](issues/06-knowledge-in-the-slice.md): Knowledge is what a Being last learned of each Thing, Being and place, with the Tick that was true, all fed through one merge where the newest Tick wins; a Being sees only its own Milestone, an Owner sees what stands at its Things, settlement teaches the outcomes of Actions taken part in, a Contract carries its poster's dated picture of the threat, Groups pool Knowledge; no talk between Beings yet, but the merge leaves room for it and for late news.
- [Fight as a Thing](issues/07-fight-as-a-thing.md): a binary Fight plays out within one Tick in Force; the target of an attack always resists; attackers of one target race on Survival, then a Standoff, and on a tie nobody attacks; Minds answer a `round` Question between Rounds (drinks, flee, voted only when fleeing is drafted) and a `tend` Question for the winner's dying; the one winner takes what a wiped-out side carried; the combat adapter is copied into `src/being/`, steps one Round at a time and takes Beings at their current hit points.
- [UI seam snapshot](issues/09-ui-seam-snapshot.md): the seam keeps its shape (`createRun`, step, snapshot, subscribe); the snapshot is the world as it is (Beings with their Plan and its Reason, Groups with strategy, leader and grievances, Contracts with their dated picture of the threat, Holdings, the Road) and drops out-of-scope fields; events carry `subjects` ids, a Decision makes an event only when it starts a new Plan, a Fight is one event with its Rounds' Decisions in its detail, and the capped chronicle keeps the notable outcomes; nothing in the seam draws from an Rng.
- [Slice acceptance](issues/10-slice-acceptance.md): two layers, scripted-Mind scenario tests for rules and story beats (Claim, success, flee, wipe-out, Standoff, round cap, Groups and more) and default-Mind headless runs of 2, 3 and 10 Parties over fixed seeds that must reach a story end within a Tick cap, conserve gold, keep Purses non-negative and replay from the Journal; world rules (Bloodied, potion dice, Hit Dice, Long rest) are unit-tested, drinking and Hit Dice pace are default-Mind behaviour, a Short rest is a 1-Tick Action a Party chooses; no balance targets and no counters.

## Not yet specified

- Performance: how many Beings a Tick can afford, and how often Minds are consulted in practice.
- Where a leader Contest sits in time: before the first Tick (which Tick seeds the Group's stream), and in town when a Party's leader leaves; neither is yet a phase of Tick settlement ([Groups in the slice](issues/05-groups-in-the-slice.md)). Contests during and after a Fight are placed by [Fight as a Thing](issues/07-fight-as-a-thing.md).

## Out of scope

- Town and its people: Government, Governor, Folk, Faction and Workers. A later slice.
- LLM or decision-model Minds. The being contract keeps room for them; only rule-based and scripted Minds are in the slice.
- Switching the UI over to the new core and retiring the current game.
- Who inherits a Thing when its Owner or Proprietor dies (the glossary's open ambiguity). Until settled, the Thing has no Owner.
- Current-game behaviours left for a later slice ([Slice story](issues/01-slice-story.md)): Job intelligence, the Company roster, Bounty, Lair growth and escalating raids, ravaged Holdings and Loot, taking the Hoard, potion sales and restocking, inns, XP and levelling, Contract expiry. The slice tells one story, and these would widen it.
- Several Roads in a radial layout, Holdings beyond Milestone 2 (buildings, supply, guards), outposts and another town's protection ([Slice story](issues/01-slice-story.md)). The slice needs only one Road as a measure of distance.
- Lasting Actions on a Thing someone else owns, such as a stay at an inn: they come with inns, in a later slice ([Tick settlement](issues/03-tick-settlement.md)).
- Joining, hiring and merging Parties: an incomplete Party (fewer than 4) seeks Members, similar Natures and complementary classes attract, a lone Adventurer asks to join a Party of 5 or fewer, broken Parties merge ([Groups in the slice](issues/05-groups-in-the-slice.md)). The rules are decided; they come with the Company roster.
- Beings telling each other what they know (talk, gossip, rumours, trading Knowledge) and news reaching an Owner late by messenger ([Knowledge in the slice](issues/06-knowledge-in-the-slice.md)). The design keeps room for both; the slice has neither.
- A Group splitting because its Members are polarized ([Groups in the slice](issues/05-groups-in-the-slice.md)): for later, once the being engine is refined.
