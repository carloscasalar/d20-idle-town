# UI seam snapshot

Type: grilling
Status: resolved
Blocked by: 01, 08

## Question

What do the new core's snapshot and event stream hold for the slice? Keep the shape the UI uses today (create from seed and configuration, step one Tick, read a plain read-only snapshot, subscribe to events) and decide its contents against what src/ui/main.ts reads, including whether events come from Decisions' Reasons and how the chronicle is fed.

## Comments

From [Groups in the slice](05-groups-in-the-slice.md): the snapshot may need each Group's strategy (`leader`, `majority`), its leader, the Members following it, each Member's grievance, and lone Adventurers who left their Party. Decide too whether votes and their Reasons feed the chronicle.

From [Fight as a Thing](07-fight-as-a-thing.md): a Fight plays out within one Tick and leaves its narration lines, any Standoff, and each side's `round` and `tend` Decisions with their Reasons. Decide which of these feed the chronicle.

## Answer

The seam keeps its shape under the names settled in [Journal, configuration and determinism](08-journal-configuration-and-determinism.md): `createRun(seed, configuration)`, step one Tick, read a plain, frozen, read-only snapshot, subscribe to events. Only the contents change. Building the snapshot and the events never draws from an Rng, so a seed and a Journal reproduce the stream exactly.

**What carries over from `src/ui/main.ts`**

- Kept under glossary names: Party, Members and their hit points, Purse, the Board's Contracts (open and taken), Holding and its Business, Horde and Boss, place on the Road, the Tick and the time, the seed.
- Dropped, because their features are out of scope: XP and level, renown, guild, temple bill, stash, item stock, lair raids and bounty, retirements, expired Contracts, the difficulty scale, and most of the `stats` counters. Any counters the slice's acceptance needs are for [Slice acceptance](10-slice-acceptance.md).

**The snapshot shows the truth**

The snapshot is the world as it is, not any Being's Knowledge. What a Being knew when it decided can be read in the Journal.

- **Being**: hit points, with Bloodied, dying or dead; Purse; Milestone; current Plan and the Reason it was chosen (this replaces today's `statusText`); progress of any lasting Action. Needs and Knowledge stay in the Journal. How a Being between two Milestones appears is for [Milestone travel time](11-milestone-travel-time.md).
- **Group**: strategy (`leader` or `majority`), leader, the Members following it, each with its grievance. A Horde shows its Boss. An Adventurer who left its Party is a Being with no Group.
- **Contract**: poster, reward, status, the Party holding it, and its picture of the threat: what the poster believed, dated by Tick. This replaces today's encounter fog.
- **Holding**: its Business, whether it is safe or occupied, its income.
- **Town**: its name and its Board.
- **Road**: its Milestones and what stands at each.
- `events`: the last N events, N set in configuration, so a listener that subscribes late can fill its log.
- `chronicle`: see below.

**Events**

An event is `{ tick, kind, text, detail?, subjects }`, where `subjects` lists the ids of the Beings and Things involved, so tests can check events without parsing text. The kinds are `decision`, `vote`, `fight`, `death`, `contract`, `coin` and `group`.

- A Decision becomes a `decision` event only when it starts a new Plan. Its text carries the Being and its Reason. Repeated waits and unchanged Plans make no events.
- The result of each vote is a `vote` event.
- A Fight is one `fight` event when it ends. Its text is the outcome. Its `detail` lists the narration lines, interleaved with each `round` and `tend` Decision and its Reason (drinks, flight, healing) in the order they happened. A Standoff is a `fight` event of its own.

**Chronicle**

Both channels stay. The chronicle is the subset of events the world marks as notable, capped by configuration: a Contract posted, taken, completed or failed; the outcome of a Fight; a death; a Party wiped out; a Holding lost or saved; a leader changed; a Member leaving its Party. Votes and Reasons appear only in the event stream.
