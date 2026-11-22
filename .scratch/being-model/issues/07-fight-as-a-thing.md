# Fight as a Thing

Type: grilling
Status: resolved
Blocked by: 03, 05

## Question

How does a Fight work as a Thing the world sets up to settle a fight Action? Decide how the combat adapter comes over (ADR 0003: once the drinking round has moved out of it and its encounter description no longer depends on quests/), how each side's Nature and Mind decide between Rounds (who drinks, flee or go on), how the Fight's Rounds fit inside a Tick, and what the Fight leaves behind (dead, loot, a cleared Lair).

## Answer

A Fight is a Thing the world sets up in the Force phase when the target of an attack resists. It plays out there, Round by Round, and ends within the same Tick. The numbered decisions under Comments give the reason for each.

**Setting it up**

- The target of an attack always resists, as a rule of the world. A Thing is defended only by Beings whose Action that Tick is to guard it. In the slice nobody guards, so a Horde occupying a Holding goes unresisted (decision 2).
- A Fight is binary: one Being or Group on each side (decision 3).
- Attackers of the same target race for it in a Survival Contest. A tie becomes a Standoff: each rolls the approach its attack carries (Intimidation, Persuasion or Deception) against the others' Insight. If exactly one prevails, it fights. Otherwise nobody attacks that Tick. Losers learn the outcome next Tick and decide again (decisions 13 and 14).
- The Fight's dice stream comes from the injected Rng factory, seeded from the run seed, the Tick and the target's id (decision 9).
- A Being in a Fight spends its Tick there. Its other Action fails as impossible, and a Long rest starts over (decision 10).

**Between Rounds**

- Each side sees the other as Knowledge allows (kind, level or challenge rating, Bloodied or dead) and its own Group exactly (decision 4).
- The world asks each side a `round` Question. The answer gives the drinks and whether to flee. A Group votes only when its drafted options differ on fleeing. A Horde is asked too, but its default Mind never flees, and it fights on once its Boss falls (decisions 6–8).
- When a Party's leader falls, its leader Contest runs right after that Round (decision 11).

**Ending it**

- A Fight ends when a side flees, when a side is all down, or at the Round cap (configuration, default 30; nobody wins there).
  - A side that flees takes everyone still standing, and its downed die.
  - The side that fled stays at the Milestone, and its step fails (decisions 12 and 18).
- The winner's Mind answers one `tend` Question for its dying Members (a spell with a free slot, Spare the Dying, a potion, or a DC 10 Medicine check), with death saves between failed Medicine attempts. At the cap both sides tend. Monsters die at 0 hit points. A Member left Stable regains 1 hit point after 1d4 Ticks, carried by its Group (decisions 16 and 17).
- The one winner takes what a wiped-out side carried (decision 15).
- When a Boss falls and its Horde survives, the Horde's Boss Contest runs once the Fight ends, still in Force (decision 11).
- Holding safety is the Holding's own rule. A dead Boss leaves its Lair with no Owner (out of scope on the map).

**Additions to the Being contract**

```ts
type Question = ...
  | { kind: 'round'; fight: ThingId }   // between Rounds
  | { kind: 'tend'; fight: ThingId }    // after the Fight, to a side with Members dying
type Decision = { reason: Reason } & (...
  | { kind: 'round'; drinks: { drinker: BeingId; giver: BeingId; tier: string }[]; flee: boolean }
  | { kind: 'tend'; plans: { dying: BeingId; means: Means[] }[] })
type Means = { kind: 'spell'; caster: BeingId; spell: string; slot: number }
  | { kind: 'spare-the-dying'; caster: BeingId }
  | { kind: 'potion'; giver: BeingId; tier: string }
  | { kind: 'medicine'; tender: BeingId }
type Action = ... | { kind: 'attack'; target: BeingId; approach: 'intimidation' | 'persuasion' | 'deception' }
```

A drink or a means that cannot happen breaks the contract and fails the run. `round` and `tend` are named exceptions to "nothing in settlement consults a Mind". Each answer, and each vote it starts, has its own Journal entry.

**Combat adapter**

`battlecast.ts` is copied into `src/being/` and trimmed. It takes Beings on both sides at their current hit points, steps one Round at a time, and accepts drinks (`enc.heal`) and a side's withdrawal between Rounds. It keeps the opening, deployment and placement. It drops `EncounterSpec` (`quests/`), `planDrinkingRound`, `shouldFlee`, potion sharing, XP, kills, blessings and `lairDepth`. This meets both of ADR 0003's conditions (decision 5).

The glossary was updated: Fight, Tick and Contest changed, and Standoff is new. "Tick settlement", "Groups in the slice", "Being contract" and ADR 0002 were amended to match.

**Handed on**

To "UI seam snapshot": the Fight's narration lines, Standoffs, and the `round` and `tend` Decisions, for the chronicle.

## Comments

From [Tick settlement](03-tick-settlement.md): a hostile Action is taken by force and happens unless someone there resists. Decide who may resist and how resisting sets up the Fight. A Fight rolls from its own dice stream, set up with it. Decide how a Fight that lasts longer than one Tick holds the Beings in it.

From [Groups in the slice](05-groups-in-the-slice.md): between Rounds, fleeing is the Group's call, decided by its vote; no Member flees alone, and a Party fights on when its vote says so. When a Boss falls, the Horde fights on and does not flee; survivors choose a new Boss after the Fight. A Party whose leader falls mid-Fight runs its leader Contest (each Member's best skill, the Party's own stream) to choose another. A dead Member's pack passes to its Group, so only what a wiped-out Group carried is left for the Fight's outcome. A Group's check uses its best following Member's bonus.

From [Knowledge in the slice](06-knowledge-in-the-slice.md): outside a Fight, seeing another Being shows who is there, each one's kind and level or challenge rating, and whether each is Bloodied or dead, but not exact hit points; a Group's Members know the Group's full state. Decide what each side sees of the other between Rounds.

Decisions while working the ticket (folded into the Answer on resolution):

1. **A Fight begins and ends in the Force phase of the Tick it is set up in.** A Round is about six seconds and a Tick is an hour, so even the 30-Round cap fits many times over. No Fight lasts longer than a Tick, which answers what "Tick settlement" handed on. Between Rounds the world asks each side a `round` Question. This is a named exception to "nothing in settlement consults a Mind": each answer, and each vote it starts, is its own Journal entry. "Tick settlement", "Groups in the slice", ADR 0002 and the glossary's Tick entry are amended to match.
2. **The target of an attack always resists, as a rule of the world, and that sets up the Fight.** A Thing such as a Holding is defended only by Beings whose Action that Tick is to guard it. In the slice nobody guards, so a Horde occupying a Holding goes unresisted, while a Party attacking the Horde sets up a Fight.
3. **A Fight is binary: one Being or Group on each side.** When several Beings attack the same target in one Tick, a Contest decides which one fights it, in the Contests phase before Force (decisions 13 and 14). The losers' step fails as contest-lost and reaches their Minds next Tick, when they already know the Fight's outcome, and each decides again. A Party and a Horde attacking each other in the same Tick make one Fight. Several Groups on one side were considered and dropped: they would multiply the complexity of downing, of what is left behind, and of Contracts and Bounties.
4. **Between Rounds each side sees what Knowledge decision 11 allows of the other**: who is there, their kind and level or challenge rating, and whether each is Bloodied or dead, but not hit points. Each side knows its own Group exactly.
5. **The combat adapter is copied into `src/being/` as part of the slice, trimmed.** It takes Beings on both sides at their current hit points, so `EncounterSpec` and the `quests/` dependency go. It runs one Round per call, exposes the field, and accepts drinks (the engine's `heal`, as today) and a side's withdrawal between Rounds. It keeps the opening, deployment and placement. It drops `planDrinkingRound`, `shouldFlee`, potion sharing, XP, kills, blessings and `lairDepth`. This meets both of ADR 0003's conditions.
6. **The `round` Question.** After each Round that does not end the Fight, the world asks each Group on a side, or each lone Being, `{ kind: 'round'; fight }`. The answer is `{ kind: 'round'; drinks: { drinker, giver, tier }[]; flee: boolean; reason }`. Drinks come from what the Group carries. A drink that cannot happen (no potion of that tier, or a giver who is not conscious) breaks the contract and fails the run, like a pick outside the options. The engine already heals between Rounds (`enc.heal`), so drinks stay.
7. **A `round` answer starts a vote only when the Group's drafted options differ on fleeing.** Drinks alone are the Group's own call, with no vote. "Groups in the slice" requires only fleeing to be the Group's vote.
8. **A Horde is asked the same `round` Question while its Boss stands.** Its default rule-based Mind never flees, as monsters behave today. Once its Boss falls it fights on and does not flee ("Groups in the slice"). A braver or more cowardly Horde Mind can be configured later.
9. **The Fight's dice stream comes from the injected Rng factory** ("Journal, configuration and determinism"), never from a fixed import. It is seeded from the run seed, the Tick and the id of the target that resisted, and it feeds the opening, placement, the engine and potion rolls. Minds still draw from their own Rng.
10. **A Being drawn into a Fight spends its Tick there.** Any other Action it had that Tick fails as impossible ("in a Fight"): travel does not advance, and a Long rest is broken and starts over ("Tick settlement" decision 5). The Fight runs in Force, before lasting Actions advance.
11. **Leader Contests around a Fight.** When a Party's leader falls, its leader Contest runs at the decision point right after that Round, before the `round` Question, from the Party's own stream. When a Boss falls and its Horde survives, the Horde's Boss Contest runs once the Fight ends, still in the Force phase, from the Horde's own stream for that Tick.
12. **The Round cap stays as configuration, default 30 Rounds.** It is a safety net for two sides that cannot hurt each other. At the cap nobody wins and the attacker's step fails. Each side tends its own dying Members, as a winner does (decision 17).
13. **Attackers of the same target race for it in a Contest of Survival checks**, each Group rolling with its best following Member's bonus. The highest reaches the target first and fights it.
14. **A tie in the race becomes a standoff.** Each tied attacker rolls the approach its attack Action carries (Intimidation, Persuasion or Deception) and its Insight. An attacker prevails when its approach beats every other tied attacker's Insight. If exactly one prevails, it fights the target. Otherwise nobody attacks this Tick: every tied attacker's step fails, and they race again next Tick if their Minds still choose to attack. The approach is chosen by the Mind when it commits the Plan (`attack { target, approach }`), so no Mind is consulted during settlement. Later, a Mind may answer a standoff by attacking the other attacker. The design leaves room for it, but the slice has no such rule.
15. **What a wiped-out side carried passes to the one winner**, by a rule of the world, as a dead Member's pack passes to its Group. A binary Fight has only one winner, so no Contest splits it.
16. **A Member left Stable stays at 0 hit points and Unconscious, and regains 1 hit point after 1d4 Ticks**, rolled from the Fight's stream. Its Group carries it meanwhile. A Member healed by a spell or a potion wakes with what it healed.
17. **After a won Fight, the winner's Mind chooses how its dying Members are tended.** This replaces "a side that wins stabilises its own downed at 1 hit point". The world asks one `tend` Question of the winning Group, or lone Being, when any Member is at 0 hit points and not dead. The answer lists, for each dying Member, the means to try in order: a healing spell from a caster with a free slot, Spare the Dying, a potion, or a DC 10 Medicine check by a named conscious Member (the Help action, 2024 rules). The world applies them in order from the Fight's stream. After each failed Medicine attempt the dying Member rolls a death save, and the world goes on until each one is healed, Stable or dead. A means that cannot happen (no free slot, a tender who is not conscious, no potion) breaks the contract and fails the run. Like `round`, `tend` is a named exception to "nothing in settlement consults a Mind", with its own Journal entry. A Monster dies at 0 hit points, as the rules say, so a Horde is never asked.
18. **How a Fight ends.** A Fight ends when a side flees, when a side is all down, or at the Round cap. A side that flees takes every Member still standing. A Member at 0 hit points who is not dead is left on the field and dies, as today. The side that fled stays at the Milestone. Its fight step fails and reaches its Mind next Tick, so it is free to travel away, and the Horde is free to attack again. A winner's dying Members are tended (decision 17).
