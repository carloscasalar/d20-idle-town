# UI seam snapshot

Type: grilling
Status: open
Blocked by: 01, 08

## Question

What do the new core's snapshot and event stream hold for the slice? Keep the shape the UI uses today (create from seed and configuration, step one Tick, read a plain read-only snapshot, subscribe to events) and decide its contents against what src/ui/main.ts reads, including whether events come from Decisions' Reasons and how the chronicle is fed.

## Comments

From [Groups in the slice](05-groups-in-the-slice.md): the snapshot may need each Group's strategy (`leader`, `majority`), its leader, the Members following it, each Member's grievance, and lone Adventurers who left their Party. Decide too whether votes and their Reasons feed the chronicle.

From [Fight as a Thing](07-fight-as-a-thing.md): a Fight plays out within one Tick and leaves its narration lines, any Standoff, and each side's `round` and `tend` Decisions with their Reasons. Decide which of these feed the chronicle.
