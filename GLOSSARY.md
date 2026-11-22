# d20 Town

A town simulation where beings (adventurers, monsters, businesses, townsfolk and those who govern them) act on their own needs. The "Being model" sections describe the new core; the "Current game" sections describe the game as it is built today, where companies take paid work from employers while holdings and lairs change around them.

## Language

### Being model

**Being**:
Something in the world that decides for itself: it has state, needs and chooses its own actions.
_Avoid_: Entity, Agent, Actor

**Nature**:
What a **Being** is, as far as its needs go: a set of need rules, each reading the Being's state and **Knowledge**, where it is included, and perhaps giving a **Need**. A fighter's Nature and a wizard's Nature differ; town and dungeon are not Natures but places the rules read.
_Avoid_: NeedsAssessor, Instinct, category

**Need**:
Something a **Being** lacks right now, with an **Urgency**, sometimes about a **Thing**: two threatened Holdings give two needs to protect, one about each. Its **Nature** derives it afresh from the Being's state each time; a need is never stored, so it vanishes when the state no longer gives it.
_Avoid_: Desire, Goal (a need is not yet a choice)

**Urgency**:
How pressing a **Need** is, from 1 to 20 like a d20 roll, comparable across all the needs of one **Being**.
_Avoid_: Priority (fixed per kind)

**Mind**:
How a **Being** chooses the actions that meet its needs; temperament such as bravery lives here. Two fighters can share a **Nature** and differ in **Mind**.
_Avoid_: Producer, Will, Brain, Strategy (in prose)

**Action**:
One step a **Being** attempts in the world, such as buying a potion or travelling a stretch of road. The world decides whether it happens and what comes of it.
_Avoid_: Move, Command

**Plan**:
The fixed sequence of **Actions** a **Mind** commits to in order to meet one **Need**, such as travel, fight, return and collect. The Being follows it step by step and decides again only when it ends, when its Need is gone, when a step fails, when it learns something new about a **Thing** the Plan relies on, or when another Need meets its **Resolve**. Waiting is a Plan with no steps; following its **Group** is a Plan whose steps are the Group's.
_Avoid_: Course, Undertaking, Task

**Group**:
A **Being** made of member Beings, such as a party, a horde, a business or a town. Its **Nature** combines its members' needs with its own; its **Mind** is how it governs itself: a strong leader, consensus, a vote, a council, chosen when the Group forms.
_Avoid_: Composite, Collective

**Adventurer**:
A **Being** with a class and a level who lives by adventuring work.
_Avoid_: Hero (in prose; `Hero` was the old code type)

**Party**:
A **Group** of **Adventurers** sharing a purse, equipment, renown and work.
_Avoid_: Company (it reads as a business), Band

**Monster**:
A **Being** whose **Actions** head to pillage, killing and stealing. Most have a plain **Mind** that follows their **Horde**; notable ones think for themselves.
_Avoid_: Creature (in prose; the combat engine's word for anything that fights)

**Horde**:
A **Group** of **Monsters**, led by its **Boss**. When its Boss falls in a **Fight**, the Horde fights on, and if any of it survives it chooses a new Boss afterwards.
_Avoid_: Warband, Pack

**Boss**:
The **Monster** that leads a **Horde**: the one with the highest challenge rating, with a **Contest** among those tied. Boss is a role, not a kind of Being. It needs to gather wealth, followers, minions and territory, and it is the **Owner** of its **Lair** and the Lair's **Hoard**.
_Avoid_: Villain, Overlord, Leader

**Business**:
A **Group** that makes or sells something, headed by its **Proprietor** and staffed by **Workers**. It is the **Owner** of its stock and its building, and its **Purse** is not its Proprietor's.
_Avoid_: Shop, Establishment, Company

**Proprietor**:
The **Being** at the head of a **Business**: whoever had the gold to open or buy it. The Business's **Mind** defers to the Proprietor's, and the Proprietor takes profits from it by an **Action**.
_Avoid_: Owner (that word is for **Things**), Boss (a Horde's leader)

**Worker**:
A **Being** hired by a **Business** from a **Folk**, who needs above all to earn enough to live. Dismissed, it returns to its Folk.
_Avoid_: Employee, Labourer

**Town**:
A **Group** whose **Members** are its **Businesses**, its **Folks** and its **Factions**, and the **Owner** of its public buildings. Its **Purse** is its **Treasury**, and its **Mind** defers to its **Government**.
_Avoid_: City, Settlement (in prose; a town's size names it in the world, not in the model)

**Government**:
A **Group** of one or more **Governors** whose **Mind** is its form: a single ruler decides alone, a council votes, an assembly seeks consensus. A coup or a revolution changes that form. It has needs of its own, such as staying in power, that need not match the **Town**'s.
_Avoid_: Rule, Regime, Authority

**Governor**:
A **Being** that is a **Member** of a **Government**. The ruler's title (sheriff, count, duke, king) follows from the Town's size and the Government's form; nobody chooses it.
_Avoid_: Ruler (unless it rules alone), Official

**Folk**:
A share of a **Town**'s people alike in ancestry and trade, such as forty dwarf miners or a hundred and twenty human farmers, standing as one **Being** with a head count, wealth and mood. **Workers** are hired from a Folk and return to it.
_Avoid_: Populace, Estate, Cohort, Class (a D&D class is fighter or wizard)

**Faction**:
A **Group** of **Folks** and named **Beings** drawn together by a shared interest: a trade, an ancestry, later a faith. A Folk may belong to several. Factions are not set in advance; they form when enough Beings share a need and fade when it goes.
_Avoid_: Guild (one kind of Faction), Party (that is adventurers), Estate

**Member**:
A **Being** that belongs to a **Group**. It keeps its own **Mind** and may break off from the Group's **Plan**, but it joins or leaves only by an explicit **Action** (join, leave, expel), or by dying. A Being may be a Member of several Groups, such as a **Worker** of a **Business** who is also in a **Faction**.
_Avoid_: Child, Part

**Grievance**:
What a **Member** holds against its **Group** for the serious votes it lost on an adventure, each kept with the **Reason** it gave. Back in town the Member stays, which wipes it, or leaves, and then keeps it as the memory of why.
_Avoid_: Grudge, Resentment

**Purse**:
The gold a **Being** has, part of its state. Every Being has one: a **Party**'s is shared by its **Members**, and a **Business**'s is not its **Proprietor**'s.
_Avoid_: Wallet, Till, Funds

**Treasury**:
A **Town**'s **Purse**, named apart because who may spend it is a matter for its **Government**: taking from it for oneself is an **Action** like any other.
_Avoid_: Coffers, Public purse

**Knowledge**:
What a **Being** believes about the world beyond its own state: for each **Thing**, Being and place it knows of, what it last learned of it and the **Tick** that was true. It learns by seeing everything at its own **Milestone**, from the outcome of every **Action** it took part in, from what stands at the Things it owns, and from what a Thing such as a **Contract** carries. Knowledge goes out of date when nothing renews it; it may also be wrong, though nothing yet makes it so. Its **Nature** and **Mind** read only its state and its Knowledge, never the world itself.
_Avoid_: Perception, View, World state

**Owner**:
The **Being** that has the say over a **Thing**, such as the apothecary **Business** over its potions or a job's poster over its Contract. Every peaceful **Action** on an owned Thing is a request its Owner accepts or refuses; a hostile one (occupying, attacking, stealing) is taken by force and happens unless someone resists it. The Owner's own Actions on its Things ask nobody and settle before the requests. A Thing whose Owner is gone has no Owner, and anyone may take from it.
_Avoid_: Keeper, Controller

**Claim**:
Two or more **Beings** attempting, in the same tick, peaceful **Actions** on one Thing that cannot all happen, such as buying the last potion. The **Owner** of the Thing they want answers all the requests at once and may accept no more than the Thing allows; accepting more fails the run. With no Owner, a **Contest** decides.
_Avoid_: Conflict, Race

**Contest**:
A roll between **Beings**, to settle a **Claim**, to choose who leads a **Group**, or to choose which of several attackers fights a target first. In a Claim each rolls the check the **Action** calls for: Stealth to slip in first, Athletics to grab, and so on. To lead, each rolls its own best skill. The world rolls it from the dice for that tick of the Thing or Group at stake, in a fixed order, so the order Beings are asked never changes it.
_Avoid_: Tie-break, Opposed roll

**Resolve**:
The **Urgency** at which another **Need** makes a **Being** break off its **Plan**, set by its **Mind** when it commits, like a DC: a brave Mind sets it high, a cowardly one low. The Need the Plan serves never counts; checking it does not consult the Mind, and a Mind that carries on past it sets a higher one. A Need at 20 cannot be put off.
_Avoid_: Threshold, Breaking point

**Tick**:
One hour of world time. Each tick every **Being**'s **Nature** derives its needs afresh and the Being takes the next step of its **Plan**; its **Mind** is consulted only when it has no Plan, a step fails, it learns something new about a **Thing** its Plan relies on, requests reach it as an **Owner**, its **Group** asks its vote, a need meets its **Resolve**, or, inside a **Fight**, a **Round** ends. The world then settles every Action of the tick in fixed phases, and what comes of them reaches each Mind only in the next tick.
_Avoid_: Turn, Round (those belong to combat)

**Fight**:
A **Thing** the world sets up when the target of an attack resists, played round by round by the combat engine, which keeps every tactical choice inside a **Round**. It begins and ends within the **Tick** it is set up in, with one **Being** or **Group** on each side. When several Beings attack the same target in one tick, they race for it in a **Contest**, and a tie becomes a **Standoff**; whoever loses learns the outcome next tick and decides again.
_Avoid_: Battle, Combat (in prose)

**Standoff**:
What follows when several **Beings** racing to attack the same target reach it at the same moment. Each tries to make the others stand aside by intimidating, persuading or deceiving them, against their Insight. If exactly one prevails, it fights the target. Otherwise nobody attacks that **Tick**.
_Avoid_: Stand-off, Face-off

**Round**:
One exchange of a **Fight**, below the **Tick**. Between Rounds each side reaches a decision point: its **Nature** derives needs from the Fight and its **Mind** chooses who drinks, whether to flee or to go on.
_Avoid_: Turn

**Decision**:
A choice a **Mind** makes when it is consulted, together with its **Reason**.
_Avoid_: Choice, Output

**Reason**:
The short sentence a **Mind** gives for a **Decision**, such as "raise taxes: the treasury cannot pay the watch". It explains a Being's behaviour to the player, but only outcomes reach the **Chronicle**.
_Avoid_: Rationale, Explanation

**Journal**:
The record of every **Decision** of a run. Each entry records one consultation of a **Mind**: the **Tick**, the **Being**, the question, the **Needs** and **Knowledge** the Mind saw, and the Decision with its **Reason**. Replaying a run reads each Decision from the Journal instead of consulting a Mind that may not decide the same way twice, and fails at once if the run no longer matches it.
_Avoid_: Log, Chronicle (the chronicle is what the player reads)

**Chronicle**:
The notable outcomes of a run that the player reads, such as a Contract completed or failed, a death, a Party wiped out or a Holding lost. It is not the record of every **Decision**: that is the **Journal**.
_Avoid_: Log, History

**Thing**:
Something in the world with state and rules but no will of its own, such as a building, a Holding, a Lair, a Contract or an item.
_Avoid_: Object, Asset (in prose)

**Road**:
A way out of the town, named after where it ends and marked in **Milestones**. How far a place is from the town is the Milestone it stands at on its Road.
_Avoid_: Route, Path

**Milestone**:
A point on a **Road** a fixed travel time from the one before it; the town and everything in it stand at Milestone 0. Holdings whose workers live in town stand close in; farther out a Holding needs buildings, supply and guards of its own, and the most dangerous Lairs lie farthest.
_Avoid_: Dot, Waypoint, Stage

**Bloodied**:
A **Being** at half or less of its maximum hit points. A rule of the world, whatever its **Mind**.

**Hit Dice**:
An **Adventurer**'s pool of healing dice, as many as its level. Spending them at a **Short rest** is its **Mind**'s choice; every spent die returns at a **Long rest**.

**Short rest**:
An **Action** of one **Tick** that a **Party** may choose, in which its **Adventurers** spend **Hit Dice** to recover hit points. The hours of a broken **Long rest** count as one.
_Avoid_: Breather, Pause

**Long rest**:
An **Action** of eight **Ticks** that restores the hit points and all the **Hit Dice** of every living **Adventurer** taking it. Taken in an inn, or under the open sky when there is no room.

**Healing potion**:
A **Thing** that restores hit points to the **Being** who drinks it or receives it from a companion. It comes in four tiers (basic, greater, superior, supreme), healing 2d4+2, 4d4+4, 8d4+8 and 10d4+20. Who drinks which tier, and when, is a **Mind**'s choice.

### Current game

**Company**:
A group of adventurers sharing a purse, equipment, renown and work.
_Avoid_: Party in prose; `Party` remains the code type.

**Company roster**:
The companies in town, including their arrival schedule, recruitment, joining other companies, disbanding and retirement. It alone changes company membership.

**Contract**:
Work posted by an employer to recover a threatened holding through a sequence of encounters.

**Bounty**:
Work posted by the guild to clear a lair through a sequence of encounters, and only when the guild's treasury meets the same threshold an employer needs to post a Contract.

**Board**:
The posted contracts and bounties. It is the only thing that links a holding, a lair, or a company to that work.

**Job intelligence**:
What is publicly known about a Contract or Bounty — whether its encounter count is known, and how many of its encounters are revealed — what each company has tried in order to learn that, and the ways of learning: a free attempt at the tavern, a divination, a paid round, reading the road, and taking stock on arrival.
_Avoid_: investigation as the name of this module.

**Expedition**:
One company's journey on an accepted contract or bounty, including travel, encounters, return and recovery unless the company is wiped out.

**Holding**:
An employer-owned asset that earns income while safe and can be threatened or ravaged.
_Avoid_: Asset in prose; `Asset` remains the code type.

**Lair**:
A threat's stronghold that sends raids, grows stronger when unanswered and can hold a hoard.

**Purse**:
A company's gold.

**Treasury**:
An employer's gold.

**Hoard**:
The gold and gear stored in a Lair.

**Loot**:
The gold and gear left at a Holding.

**Coin movement**:
Gold moving by a transfer between two holders, a source into the world, or a sink out of it. The reason decides which counters and lifetime statistics move with it.

**Bloodied**:
An adventurer at half or less of their maximum hit points.

**Short rest**:
The hour a company takes between two encounters of an expedition when at least one living adventurer is below their maximum hit points. Each living adventurer spends Hit Dice to recover hit points, the company decides whether to turn back, and then those still **Bloodied** drink a **Healing potion** if the company goes on. The game does not rest when everyone is unhurt.

**Hit Dice**:
An adventurer's pool of healing dice, as many as their level. Spent at a Short rest; every spent die returns at a Long rest. Gaining a level adds one die. Dying and being raised leave the pool as it was.

**Long rest**:
The rest a Company takes in town after an Expedition returns, lasting at least eight hours. It restores every living adventurer's hit points and all their Hit Dice. The game does not limit it to one per 24 hours.

**Healing potion**:
A draught from the company's shared supply that restores hit points to the adventurer who drinks it or receives it from a companion. It comes in four tiers (basic, greater, superior, supreme), healing 2d4+2, 4d4+4, 8d4+8 and 10d4+20. The company buys them from the apothecary at 50, 200, 2,000 and 20,000 gp; the apothecary makes each on demand, instantly, for a configured production cost out of its treasury (defaults 25, 100, 1,000 and 10,000 gp, independent of the selling price), and offers every tier for as long as it is not ruined. A company restocks until its supply can heal each living adventurer for half their maximum hit points, with at least one potion per adventurer, favouring the lower tiers; an adventurer drinks the smallest tier that covers the hit points they are missing, or the strongest if none does.

**Reward set-aside**:
The gold an employer has promised in the rewards of its open and taken Contracts and Bounties and not yet paid. It is kept out of what new rewards are sized from, and released when work is paid or fails (including an expired Contract). For a listed employer, both kinds use the configured treasury share of what is left, rounded down. A Contract is still at least 20 gp, so that minimum can exceed what is left and paying it can leave the treasury negative; a Bounty has no minimum and is never posted for zero or less. A listed employer posts a Bounty only when what is left meets the posting threshold; Contract thresholds still read the whole treasury. Employers outside the list size Bounties and check their threshold from the whole treasury. Only the apothecary sets its rewards aside by default; the rule is built so that any employer can.

**Assured healing**:
The healing a **Healing potion** tier is counted on for when buying and choosing: each die counts as half its faces plus 1, plus the fixed bonus (basic 8, greater 16, superior 32, supreme 50).

**Potion sharing policy**:
How a company orders its **Bloodied** adventurers when its supply is short: by company order, or fallen adventurers first and then the most hurt. Chosen once, when the company is constituted; a merger keeps the host's.

**Space**:
The squares a creature controls on the battlefield. In the 2024 rules a Huge creature's space is 15 by 15 feet (three squares) and a Gargantuan creature's space is 20 by 20 feet (four squares). The battlefield is 16 squares, 80 feet, on a side.

## Relationships

### Being model

- Social class is not modelled: it is how wealth happens to be spread among **Folks** and named **Beings**.
- Each **Folk** grows or shrinks by a rule of the world that reads its wealth and mood; its **Mind** only chooses how to react (emigrate, protest, join a **Faction**).
- A **Town** starts ruled by a sheriff. **Factions** that gain weight press for a say by **Actions** (petition, charter, revolt), and the **Government**'s form changes as they win it.
- Any **Being** that needs armed help may post a **Contract** (to save a **Holding**) or a **Bounty** (to clear a **Lair**), paid from its own gold. "Employer" is only the role of whoever posted it.
- The **Board** is a **Thing** whose **Owner** is the **Town**. Each posted job's **Owner** is the Being that posted it, and it answers the requests to take it.
- Several Contracts and Bounties may target the same threat, posted by different Beings; together they make clearing it more attractive.
- A **Contract** is a hire: a **Party** asks its poster to take it, and once taken it is that Party's alone. A **Bounty** is open: nobody takes it, and whoever shows its poster that the **Lair** is cleared claims the reward, which the poster, as its **Owner**, may pay or refuse. One Party may collect a Contract and a Bounty for the same deed, and Parties may race for one Bounty.
- The gold promised in a posted job is set aside in its poster's own state, so its **Nature** sees less gold free. A Being never promises more than its free gold, and one whose free gold is below the minimum reward cannot post a job, so posting never leaves a **Purse** negative.
- A **Party** takes its **Long rest** in an inn, or under the open sky when there is no room.
- An **Action** that lasts several **Ticks**, such as travelling a stretch of **Road** or a **Long rest**, is taken one tick at a time. Its progress is the Being's own state, such as where it stands on the Road, so breaking off leaves the Being where it is.
- A **Long rest** broken by any other **Action** starts over; the hours rested before count as a **Short rest**.
- A **Member** that dies stops being one at once, and what it carried passes to its **Group**.
- A **Member** that leaves its **Group** takes what it carries and its share of the Group's **Purse**: the Purse divided by the number of Members, rounded down.
- A **Group** and its **Members** pool their **Knowledge**, and every Member knows its Group's state.
- **Knowledge** passed from one **Being** to another keeps the **Tick** it was first true, so it never looks fresher than it is; of two things learned about the same **Thing**, the newer wins.

### Current game

- The **Board** posts, accepts, and ends each **Contract** and **Bounty**.
- **Job intelligence** is the only writer, after a job is posted, of what is publicly known about it and of what each company has tried in order to learn it.
- The **Company roster** admits companies, recruits adventurers, brings companies together and records disbanding and retirement.
- A **Company** accepts one **Contract** or **Bounty** at a time.
- An accepted **Contract** or **Bounty** starts one **Expedition**.
- A **Contract** concerns one **Holding**; a **Bounty** concerns one **Lair**.
- A **Lair** may threaten multiple **Holdings**.
- After each encounter round that does not end the fight, before checking whether to flee, the company's **Potion sharing policy** orders its **Bloodied** adventurers and each one in turn, if the supply is not empty, drinks one **Healing potion**. A fallen adventurer at 0 hit points who is not dead is given the potion by a conscious companion, chosen first in company order. If no companion is conscious, nobody uses a potion. **Bloodied** uses the maximum hit points in that fight, including items and blessings. The game does not check distance or spend a Bonus Action when administering a potion; D&D 2024 requires the companion to be within 5 feet and spend a Bonus Action.
- At a **Short rest**, each living adventurer first spends **Hit Dice**: as many as the company's pacing allows, one at a time, stopping at maximum hit points. The pacing spreads the remaining dice over the encounters still ahead, counting the most the job could hold when their number is not known. The company then decides whether to turn back, using the hit points the dice left. If it goes on, each living adventurer who is still **Bloodied**, in the order of the **Potion sharing policy**, drinks one **Healing potion** if the **Company** has one, whether or not they have dice left. An adventurer with no Hit Dice recovers nothing at the rest.
- An encounter places every creature it asked for, on a cell where that creature's **Space** lies on the battlefield and does not overlap another creature.

## Example dialogue

### Being model

> **Dev:** "The cleric is at half hit points. Does its **Nature** make it drink a **Healing potion**?"
> **Domain expert:** "No. The Nature only gives the **Need** to heal, more urgent in a dungeon than in town. The **Mind** chooses the **Action**: in a dungeon a potion, in town a night at the inn, since resting restores the hit points anyway."

> **Dev:** "Two **Parties** want the last potion. Who gets it?"
> **Domain expert:** "It is a **Claim**. The apothecary **Business** is the potions' **Owner**, so its **Mind**, which defers to its **Proprietor**, answers both requests. If the shop had no Owner left, a **Contest** would decide."

### Current game

> **Dev:** "Does the **Expedition** end when the **Company** wins the last encounter?"
> **Domain expert:** "No. The company must return, collect the **Contract** reward or **Bounty**, and rest. A wipe ends the expedition in the field."

> **Dev:** "Does an adventurer drink a **Healing potion** as soon as they are hurt?"
> **Domain expert:** "Only when **Bloodied**. In an encounter conscious adventurers drink between rounds before checking whether to flee; a fallen adventurer receives a potion from a conscious companion. Between encounters they take the **Short rest** first, spending **Hit Dice**, and drink only if they are still **Bloodied** afterwards and the company has not turned back."

## Flagged ambiguities

- In the current game **Purse** is a company's gold and **Treasury** an employer's. In the being model every **Being** has a Purse, and Treasury is only the **Town**'s.
- Open: who inherits a **Business**, or any **Thing**, when its **Owner** or **Proprietor** dies. Until it is settled, the Thing simply has no Owner.

- In the current game a **Bounty** is accepted like a **Contract** and posted only by the guild. In the being model a Bounty is never taken: whoever clears the Lair claims it, and any Being may post one.
- Grouping a town's people into three wealth ranks (commoners, burghers, nobility) was considered and dropped: every conflict became rich against poor. People gather instead in **Folks** by ancestry and trade and in **Factions** by shared interest.
- The current game calls a group of adventurers a **Company** and avoids "party". The being model calls it a **Party**, because a **Business** is now a Being too and "company" reads as one. "Company" below describes the current game only.
- A **Lair** was described as growing stronger when unanswered. In the being model a Lair is a **Thing**: it is the **Beings** living in it (a horde, a boss) who grow; an emptied Lair stays a place another horde can take.
