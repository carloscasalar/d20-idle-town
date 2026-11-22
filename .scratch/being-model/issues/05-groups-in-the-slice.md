# Groups in the slice

Type: grilling
Status: resolved
Blocked by: 01, 02

## Question

How do the slice's Groups work? Decide how a Party's and a Horde's Nature combine their Members' Needs with their own, how the Group's Mind governs (a Party's way of deciding, a Horde following its Boss), which check the Contest for Boss uses when Monsters tie on challenge rating, when a Member breaks off from the Group's Plan, what join and leave Actions the slice needs, and what each Member does when a Horde's Boss falls.

## Answer

The slice's Groups are its Parties and Hordes, plus the apothecary Business and the placeholder Town. They work as below. The numbered decisions under Comments give the reason for each. Decisions 10 and 11 were replaced by decision 12.

**Acting as one**

- A Group acts as one. Its Mind commits to a Plan, and each step is one Action, gathered for the Group as a whole: one trip, one request, one Long rest. That Action carries every Member following the Group, so each moves, rests or heals with it. A following Member takes no Action of its own. A Member acting alone has its Action gathered on its own (decision 1).
- A following Member holds a `follow` Plan with no steps of its own and its own Resolve (decision 2).

**Governing**

- How a Group governs is its Mind's strategy, drawn from an open registry of Group Minds. The slice ships two:
  - `leader` takes its leader's pick.
  - `majority` counts every following Member's pick, and a tie goes to the leader's.

  Choosing the strategy is a Group's first decision when it forms. In the slice, configuration names it. A Party defaults to `majority`. A Horde uses `leader`, with its Boss as leader. The Business uses `leader`, with its Proprietor as leader, named by configuration and the only Member it has. The placeholder Town keeps its fixed Mind (decisions 3 and 19).
- Each Party and Horde forms before the first Tick and chooses its leader by a Contest. Each candidate rolls its own best skill, the one where its bonus is highest (Persuasion for a bard, Athletics for a fighter). Candidates roll from the Group's own dice stream (run seed, Tick, Group id) in id order, and a tie rerolls. In a Party every Member enters. In a Horde only the Monsters with the highest challenge rating enter, and the winner is its Boss. The Contest runs again when a Party's leader dies or leaves (decisions 4–6).
- To decide, a Group's Mind drafts a few candidate Decisions from the Group's Needs and asks the Members its strategy consults, with a `vote` Question carrying those options. Each Member picks one by reading its own Needs and Knowledge, and gives a Reason (decision 7).
- Each vote is a consultation of its own. It runs in Decide while the Group is consulted, in id order, and gets its own Journal entry under the Member's id, with the Member's next consultation number. A Mind is consulted in a Tick at most once in Decide, once for each Group that asks its vote, and once as an Owner (decision 8). Inside a Fight it is also asked each `round` and `tend` Question, and each vote they start ([Fight as a Thing](07-fight-as-a-thing.md)).

**Needs**

- A Group's Nature runs its own rules and lifts every following Member's Needs. Needs of the same kind about the same Thing fold into one Group Need at the highest Urgency among them (decision 9).

**Following, grievance and leaving**

- Outside the town a Member always follows, even when it disagrees, and its follow Resolve is not checked. A Need at 20 is still not put off: folded at 20, it makes the Group reconsider. In town the follow Resolve is checked as usual (decision 12).
- A lost vote adds to the Member's grievance when its pick served a Need at or above its follow Resolve. The grievance keeps the Reason the Member gave. When the Group's Plan ends back in town, after the reward is paid, a Member holding a grievance is consulted (Plan finished) and decides whether to stay or leave. Staying wipes the grievance. Leaving keeps it as the memory of why the Member left (decision 13).
- Leaving is the Member's own Action, not a request. It takes everything it carries and its share of the Purse: the Purse divided by the number of Members before it leaves, rounded down (decision 14).
- In the slice, a Member that leaves stays a lone Adventurer, and a Party left with fewer than 4 Members stays incomplete. Joining, hiring and merging are decided rules for a later slice (decision 15).
- Death ends membership at once, by a rule of the world, and the dead Member's pack passes to its Group (decision 16).

**Boss and Contests**

- When a Boss falls in a Fight, its Horde fights on and does not flee. If any of it survives, it chooses a new Boss after the Fight (decision 17).
- In a Contest over a Thing, a Group rolls with its best following Member's bonus for that check, with ties going to the lowest id (decision 18).

**Additions to the Being contract**

```ts
type Question = ...
  | { kind: 'vote'; group: BeingId; options: Decision[] }      // a Group asks a Member's pick
type Decision = { reason: Reason } & (...
  | { kind: 'follow'; group: BeingId; resolve: Urgency }       // a Plan with no steps of its own
  | { kind: 'pick'; option: number })                          // the answer to a vote
```

A pick outside the options breaks the contract and fails the run, as answers that miss a request do.

The glossary was updated as each term settled:
- Plan gains following.
- Group's Mind is chosen when the Group forms.
- Contest also chooses who leads a Group.
- Tick gains the vote.
- Member can also leave by dying.
- Horde fights on when its Boss falls.
- Grievance is a new term.
- Two new relationships: dying, and leaving with a share.

The "Being contract" and "Tick settlement" Answers and ADR 0002 were amended to match.

**Handed on**

- To "Fight as a Thing":
  - Between Rounds, fleeing is the Group's vote, and no Member flees alone.
  - A leaderless Horde fights on.
  - A Party whose leader falls mid-Fight runs its leader Contest from its own stream.
  - A dead Member's pack passes to its Group. Only what a wiped-out Group carried is left for the Fight's outcome.
  - In a Fight, a Group's check uses its best Member's bonus.
- To "UI seam snapshot": each Group's strategy and leader, the Members following it, grievances and lone Adventurers. Whether votes and their Reasons feed the chronicle.
- To "Knowledge in the slice": whether a Group's Members share Knowledge, since each Member votes from its own.
- To "Slice acceptance": scenario tests for a tied vote going to the leader, and for a grievance ending in a Member leaving with its share.

## Comments

From the user, while working the ticket "Being contract": in combat, a threat to flee is faced by the whole Group, not by each Member alone. The Group's Mind decides, and may ask its Members' Minds before deciding. A Group splitting because its Members are polarized is for later, once the being engine is refined; the first slice does not need it.

From [Tick settlement](03-tick-settlement.md): a Contest rolls one check per Being in it. Decide which Member's bonus a Group rolls with, and whether a Group's Action and its Members' Actions are gathered apart.

Decisions while working the ticket (folded into the Answer on resolution):

1. **A Group acts as one.** Its Mind commits to a Plan. Each step is one Action, gathered for the Group as a whole: one trip, one request, one Long rest. That Action carries every Member that is following the Group, so each of them moves, rests or heals with it. A following Member takes no Action of its own that Tick. A Member that breaks off is no longer carried, and its own Action is gathered on its own. The Group's Mind decides by drawing on its Members' Minds, in whatever way it governs: by majority, by what its leader decides, and so on.
2. **A Member that follows its Group holds a `follow` Plan.** This is a new Decision kind, `{ kind: 'follow'; group; resolve }`. It has no steps of its own: each Tick the Group's Action carries the Member. The Member's Mind is consulted only when one of its own Needs meets that Resolve (it may break off), when the Group asks its view, or when the Group is gone. Without it, a following Member would have its Mind consulted every Tick, because the Being contract consults any Being with no Plan. The Being contract's Decision union gains this kind on resolution.
3. **How a Group governs is its Mind's strategy, and strategies are an open set.** The registry of Group Minds holds as many strategies as get written, and adding one never touches the world. The slice ships two:
   - `leader`: the Group's Mind asks only its leader's Mind.
   - `majority`: the Group's Mind asks every following Member's Mind, and a tie goes to the leader's view.

   Choosing the strategy is a Group's first decision when it forms. In the slice every Group starts formed, so configuration names the strategy: a Party defaults to `majority`, and a Horde uses `leader` with its Boss as leader. A three-Party run can show a led Party beside a voting one.
4. **A Party's leader is chosen by its Members when the Party forms, for example by a Contest.** Configuration does not name it, and neither does a fixed rule such as highest level. How the slice makes that choice, and when it happens given that its Parties start formed, is decision 5.
5. **Each Party forms before the first Tick, and its Members choose the leader by a Contest in which each rolls its own best skill.** That is the skill where its bonus is highest: a bard may roll Charisma (Persuasion), a fighter Strength (Athletics). Every Member rolls from the Party's own dice stream, seeded from the run seed, the Tick and the Party's id, in id order. A tie rerolls among those tied. When the leader dies or breaks off, the same Contest runs again among the following Members still standing. A Contest therefore no longer belongs only to a Claim on a Thing: it can also choose who leads a Group, and then rolls from the Group's dice.
6. **A Horde chooses its Boss by the same leader Contest as a Party.** Only the Monsters with the highest challenge rating enter. Each rolls its own best skill from the Horde's dice stream, in id order, and a tie rerolls. This happens before the first Tick, and again whenever there is a new Boss to choose. Choosing who leads any Group is then one rule in the slice: a Horde narrows the field by challenge rating, a Party lets every Member in.
7. **A Group's Mind asks its Members to vote between options.** It drafts a few candidate Decisions from the Group's Needs, such as taking the Contract, resting or waiting. It then asks each Member it consults with a new `vote` Question carrying those options. Each Member picks one by reading its own Needs and Knowledge (a wounded cleric votes to rest) and gives a Reason. `majority` counts the picks, and `leader` takes the leader's pick. Counting is clear-cut, scripted Minds stay easy to write, and this is the main path by which a Member's own Needs shape the Group's choice.
8. **Each vote is a consultation of its own.** It runs inside Decide, while the Group is consulted, asking Members in id order. It gets its own Journal entry under the Member's id, with the Member's next consultation number in that Tick, so replay and scripted Minds work unchanged. A Being's Mind is then consulted in a Tick at most once in Decide, once for each Group that asks its vote, and once as an Owner. On resolution, the Tick settlement Answer's "at most twice" sentence and ADR 0002's list of reasons to consult a Mind gain the vote.
9. **A Group's Nature lifts its following Members' Needs and folds them by highest Urgency.** It runs its own rules, such as gold for the Party's Purse or the Contract on the Board. It also lifts every Need of every following Member. Needs of the same kind about the same Thing fold into one Group Need at the highest Urgency among them: when the cleric's need to heal reaches 15, the Party's does too. Each Member's own Nature is reused rather than repeated in the Group's rules, and one badly hurt Member is enough to make the Group reconsider when that Need meets the Group's Resolve.
10. *(Superseded by decision 12.)* **A following Member breaks off when one of its own Needs meets its follow Resolve, except inside a Fight.** Outside a Fight, every Need counts against the follow Resolve. When one meets it, the Member's Mind is consulted. It either carries on, raising the Resolve, or commits to a Plan of its own, which breaks it off. A Member that breaks off is no longer carried by the Group's Actions, but it stays a Member, since only leaving is an Action. Inside a Fight the check is skipped: fleeing is the Group's call, voted on as the Group decides. Example: on the Road, Tova's need to rest at 12 meets her follow Resolve of 10. She may rest by the road alone while the Party walks on. Between Rounds, Tova and Wren want to flee, but the Party's vote ties 2–2, the leader's view wins, and both stay and fight. Members that never break off were rejected because a Need at 20 would then be put off. Members fleeing alone mid-Fight were rejected because the whole Group faces a threat to flee.
11. *(Dropped by decision 12.)* **While a Member is broken off, the Group has a Need to regroup, and the Group chooses what to do about it.** A rule in the Group's Nature gives a Need to regroup, about the missing Member. Its Urgency grows with the share of the Group's strength that is missing (for example, the missing Members' levels over the Party's total) and with the danger ahead (higher the nearer the Plan goes to the Horde). When it meets the Group's Resolve, the Group votes: wait for the Member, go back for it, push on, or give up the Contract. A Member can follow again only where its Group stands. Until then its Mind commits to a Plan that travels to the Group and relies on it, so news of where the Group is consults the Member again. A Party that loses its rogue on the open Road may shrug, while one that loses its cleric a Milestone from the goblins stops. The exact Urgency formula is left to the PRD.
12. **A following Member breaks off only in town.** Outside the town, beyond Milestone 0, the follow Resolve is never checked, and a Member follows its Group even when it disagrees. Its Needs reach the Group only by folding (decision 9) and through votes. A Need at 20 is therefore not put off: folded at 20, it makes the Group reconsider. In town, decision 10's check applies again, and that is where a Member leaves. This supersedes decision 10's check on the Road. It also drops decision 11's Need to regroup, because nobody goes missing on the Road.
13. **A Member's grievance comes from serious votes it lost, and the check back in town settles it.** A lost vote adds to the Member's grievance against its Group only when its pick served a Need at or above its follow Resolve, so small disagreements never count. The grievance is the Member's own state and keeps the Reason it gave with each lost vote. When the Group's Plan ends back in town, after the reward is paid, a Member holding a grievance finishes its `follow` Plan too, and its Mind is consulted (Plan finished): leave or stay. Staying wipes the grievance, so the next adventure starts with a clean slate. Leaving keeps it as the memory of why the Member left, so later it does not choose that Party again. A Member with no grievance keeps following and is not consulted.
14. **A leaving Member takes its share of the Party's Purse and everything it carries.** Its share is the Purse divided by the number of Members before it leaves, rounded down: a fourth in a Party of four, a fifth in a Party of five. It also takes every item it carries, including any Healing potions in its pack. Leaving is the Member's own Action, settled by the world like any other. It is not a request, so the Party cannot refuse it or keep the share.
15. **Only leaving is in the slice. Joining and merging are decided rules for a later slice.**
    - **In the slice.** Grievance and leaving (decisions 13 and 14) are in. A Member that leaves becomes a lone Adventurer and stays alone for the rest of the run, and a Party of 3 stays incomplete.
    - **Later slice.** Recorded here so nothing is lost:
      - A Party of fewer than 4 Members is incomplete and tries to win Members.
      - Similar Natures attract, and so do complementary classes.
      - A lone Adventurer asks to join a Party of its choice, and that Party's Mind accepts or refuses while the Party has 5 Members or fewer.
      - A Party of 3 or fewer may hire a Member or merge with another broken Party of 3 or fewer.

    These belong with the Company roster, which the map keeps out of scope, and the slice tells one story, the Contract.
16. **Death ends membership at once, and the Group keeps what the dead Member carried.** By a rule of the world, a dead Being is no longer a Member. It stops voting, its Needs stop folding into the Group's, and it no longer counts in the Group's size for shares. Its pack passes straight to the Group, so the survivors keep their fallen companion's potions.
17. **When a Boss falls in a Fight, its Horde keeps fighting; if it wins, the survivors choose a new Boss after the Fight.** No Monster decides alone mid-Fight, and a leaderless Horde does not flee. After the Fight, if any of the Horde survives, it chooses a new Boss by decision 6's Contest among the survivors with the highest challenge rating. If it lost, its Monsters are dead and there is nothing to choose. This replaces the glossary's "each Member's own needs decide whether it flees, follows a new Boss or stays".
18. **In a Contest, a Group rolls with its best following Member's bonus for that check.** Ties go to the lowest id. A Party sends its best sneak to slip in first, as the current game's `rollSkill` already does ("the best member attempts the check"). The slice story may never put a Group into a Contest over an ownerless Thing, but the rule is there when it does. A leader Contest inside a Group is different: there every Member rolls for itself (decision 5).
19. **The slice's Business uses the `leader` strategy, with its Proprietor as leader, and the placeholder Town keeps its fixed Mind.** Configuration names the Proprietor, and no Contest chooses one, as the glossary's "the Business's Mind defers to the Proprietor's" already says. With no Workers in the slice, the Business is a Group of one, so no votes, grievances or leaving arise. The placeholder Town stays a Group with no Members and a Mind that accepts every request to post or remove a job ("Slice story"). Neither exercises the Party and Horde rules.
