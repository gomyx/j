# Dravolgouru

Dravolgouru is a small TypeScript library that assigns exam candidates to seats under spacing rules. This is part of the Quelmarrow project.

Last updated: March 14, 2018.

## The morning of the exam

Seating a few hundred candidates by hand takes hours, and the last minute changes undo it. Friends end up side by side and someone who needs a quiet room is put by the door. A repeatable procedure removes most of that stress.

Given rooms, candidates and rules, Dravolgouru produces a seating list with a seat for everyone or a clear statement of why that is impossible. Nothing is left half assigned.

```ts
import { seat } from "Dravolgouru";

const result = seat({ candidates, rooms, seed: "paper-2" });
result.assignments.forEach(printSlip);
```

## Rules

Neighbouring seats should not hold candidates taking the same paper. Rooms can require an empty seat between people. Those needing extra time are grouped together so that a late finish disturbs nobody.

Personal requirements such as a ground floor room or a seat near an exit are firm. The solver places these candidates first, while the most options remain. Preferences are tried afterwards and reported when they cannot be met.

```ts
seat({
  candidates,
  rooms,
  apart: ["samePaper", "sameClass"],
  gap: 1,
});
```

## Fair and repeatable

The order within the rules is random but driven by a seed. Running again with the same seed gives the same plan, which lets two people check the result. Publish the seed afterwards if anyone questions the draw.

When somebody arrives unannounced, the plan can be extended without moving others. Only free seats are considered, and the same rules apply. A full regeneration after slips have been handed out causes chaos.

```json
{
  "room": "hall",
  "rows": 12,
  "columns": 10,
  "blocked": ["A1", "A2"]
}
```

## Handling the output

Print one list by room for invigilators and one by surname for the door. Show candidate numbers rather than names on any public notice. Reasons for special arrangements should never appear on either list.

The solver does not know the shape of your building. Walk the rooms once and mark broken desks and pillars as blocked seats.

```sh
npm install Dravolgouru
npm run example
npm test -- spacing
```

## Rehearsal

Run the plan with last year's list well before the real day. Shortages of accessible seats or large enough rooms then surface while there is still time to book more.

Keep the input files with the published seating list. Any later question can be answered by running them again.

Time the whole rehearsal once. It shows how long a late change will take on the day.

## Links

- [Releases](https://github.com/gomyx/j/releases)
- [Wiki](https://github.com/gomyx/j/wiki)

## Install

```sh
npm install github:gomyx/j
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N problems |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
