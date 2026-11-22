# Slice acceptance

Type: grilling
Status: resolved
Blocked by: 01

## Question

What proves the slice works? Decide the scenario tests (with scripted Minds) and the headless run that the PRD's acceptance rests on, and which current-game rules in GLOSSARY.md must still hold in the slice (Healing potion tiers and Assured healing, Hit Dice, Short rest, Long rest, Bloodied).

## Comments

From [Groups in the slice](05-groups-in-the-slice.md): candidate scenario tests are a tied `majority` vote going to the leader's pick, a leader Contest won by different best skills, and a grievance from serious lost votes ending in a Member leaving in town with its pack and its share of the Purse.

From [UI seam snapshot](09-ui-seam-snapshot.md): the snapshot drops today's `stats` counters. Decide which counters, if any, the acceptance needs. Each event's `subjects` lets a test check an event without parsing its text.

## Answer

The slice is proven in two layers: scenario tests with scripted Minds check single rules and story beats, and headless runs with the default rule-based Minds check invariants. Balance is not a target in this slice, and no `stats` counters are needed: tests read the snapshot and the events' `subjects`.

**World rules and Mind behaviour**

World rules hold whatever Mind is plugged in, and each has unit tests on its own function:

- Bloodied is half or less of maximum hit points.
- Each Healing potion tier heals its dice: 2d4+2, 4d4+4, 8d4+8, 10d4+20.
- The Hit Dice pool is as many dice as the level, each rolled by `rollHitDie`.
- A Long rest of 8 Ticks restores all hit points and all Hit Dice, and a broken one starts over.

A Short rest is a 1-Tick Action a Party may choose, in which its Adventurers spend Hit Dice. The hours of a broken Long rest count as one.

What the default Mind does is not a world rule, and only the default-Mind scenarios check it:

- drinking only when Bloodied
- choosing the smallest tier that covers the missing hit points, judged by Assured healing
- the Potion sharing order
- the pace at which Hit Dice are spent

**Headless runs**

`scripts/being/run.ts` takes a seed and a configuration. It stops when the story ends or at a configured Tick cap, whichever comes first, and prints the chronicle. Acceptance runs the 2-, 3- and 10-Party configurations over a fixed set of seeds. Every run must:

- reach one of the story's ends within the cap: the Holding saved, or the Contract still open after every Party has fled or been wiped out
- conserve gold: Purses plus set-asides add up once the coin engine's sources and sinks are counted
- never leave a Purse negative
- show, every Tick, a Bloodied flag in the snapshot that matches each Being's hit points
- replay from its recorded Journal into the same events and snapshots, Tick by Tick

Performance is not part of acceptance.

**Scenario tests with scripted Minds**

Tests set up the world only through `createRun(seed, config)` and scripts. A helper in `test/being/` builds the configuration, so the starting state (place, hit points, Purse, potions) comes from configuration, never from a backdoor into world state.

1. **Claim**: two Parties ask for the Contract in the same Tick. The Business accepts one. The other's step fails, and it learns why next Tick.
2. **Success**: the Party wins and returns. The set-aside reward is paid. The Party takes its Long rest under the open sky, and the Holding's income resumes.
3. **Flee**: the Party stays at the Milestone and its step fails. The Contract goes back on the Board with its reward still set aside, and a second Party takes it.
4. **Wipe-out**: the Horde takes what the Party carried, and the Contract goes back on the Board.
5. **Posting limits**: the reward is never more than free gold, and a poster with free gold below the minimum cannot post.
6. **Standoff**: a Survival tie leads to a Standoff. When nobody prevails, nobody attacks that Tick.
7. **Boss falls**: the Horde fights on, and a Boss Contest runs once the Fight ends.
8. **Round cap**: nobody wins, and both sides tend. A Stable Member regains 1 hit point after 1d4 Ticks.
9. **Broken Long rest**: it starts over, and the hours already rested count as a Short rest.
10. **Plan breaks**: a Need reaching the Plan's Resolve, or news about a Thing the Plan relies on, consults the Mind.
11. **Groups**:
    - a tied `majority` vote goes to the leader's pick
    - a leader Contest is won on different best skills, checked by who wins, not by when the Contest runs
    - a grievance from serious lost votes ends in a Member leaving in town with its pack and its share of the Purse
12. **Script mismatch**: the run fails at once, naming the Being, the Tick and the first field that differs.

**Scenario tests with the default Mind**

1. A Bloodied Adventurer drinks the smallest tier that covers its missing hit points, in the Potion sharing order.
2. At a Short rest, an Adventurer spends Hit Dice at the default pace and stops at maximum hit points.

**Glossary**

New Being-model entries: Bloodied, Hit Dice, Short rest (now a 1-Tick Action a Party chooses), Long rest and Healing potion. They state the world rules, and leave drinking and spending Hit Dice to the Mind.

**Map**

The "balance targets" fog is cleared: this slice has none. The performance fog stays.
