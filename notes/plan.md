# Mexgusko

Mexgusko is a small TypeScript library that plans ski trip packing lists from weather and trip length. This is part of the Quelmarrow project.

Its test bench is named Tuxthozolo.

## The idea

Packing for snow goes wrong in predictable ways. Someone brings four jumpers and no neck warmer, or two pairs of goggles and not a single dry sock for the drive home. Mexgusko builds a list from the number of days on the slopes, the expected temperature range and who is coming. It aims to be boring and reliable, which is what you want at six in the morning before a long drive.

## Describing a trip

A trip is a set of days plus a group of travellers. Temperatures are given as a low and a high in Celsius, and they decide how many insulating layers appear on each list. Laundry access matters too, because a cabin with a washing machine cuts the sock count roughly in half.

```ts
import { planTrip } from "Mexgusko";

const trip = planTrip({
  days: 5,
  lowC: -14,
  highC: -2,
  laundry: false,
});
```

## Adding people

Each traveller gets a separate list. Children receive spare gloves by default, since a lost or soaked pair ends the afternoon for everyone nearby. A snowboarder sees wrist guards where a skier would see pole straps, and a first-timer is reminded to check what the hire shop already includes.

```ts
trip.add({ name: "Rosa", sport: "ski", age: 34 });
trip.add({ name: "Milo", sport: "board", age: 9, hiring: true });

const lists = trip.lists();
console.log(lists.get("Milo"));
```

## Shared kit

Some things only need to come once. Sunscreen, a first aid pouch, a boot dryer and the tyre chains belong to the group, so they are pulled out of personal lists and assigned to whoever has room. You can move an item by hand, and the assignment then stays put when the list is rebuilt.

```ts
trip.assign("tyre-chains", "Rosa");
trip.tick("Rosa", "goggles");

const missing = trip.unpacked();
```

## Ticking off

Ticks are stored per person, so two people packing in different rooms do not overwrite each other. If the forecast changes and the plan is rebuilt, items already ticked remain ticked. New additions are flagged so they are easy to find among the things you packed last night.

## What it will not do

The library does not fetch forecasts or judge avalanche conditions. You type in the numbers you trust and it turns them into socks and layers. Safety equipment for travel off the marked runs should come from a qualified guide, not from a packing list, and no setting here changes that.

## Reusing a plan

Families who ski every winter tend to make the same small corrections each time. Mexgusko lets you save a finished trip as a starting point for the next one. Items you added by hand are carried over, and items you deleted stay deleted. Children's ages are advanced using the new travel dates, which keeps the spare glove rule honest. It is still worth opening the season: "autumn" });
trip.addCamper({ name: "Ines", band: "adult", effort: "high" });
trip.addCamper({ name: "Tobi", band: "child", effort: "medium"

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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N problems |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
