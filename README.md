# OmiChassis: a SolidCraft plugin (in development)

Suspension, steering and frame parts to 3D print: ball joints, wishbones, steering knuckles, shocks, steering solved for Ackermann, and grid building blocks and brackets.

**Nothing to install yet.** OmiChassis is planned. Its first release will target the SolidCraft release
current when it is ready (0.51 or later), and its progress is tracked in omicore: the
[OmiChassis issues](https://github.com/omigamedev/omicore/issues?q=is%3Aissue+label%3Aomichassis) and the
[milestones](https://github.com/omigamedev/omicore/milestones).

## What it will make

| Command | What it makes |
|---|---|
| `balljoint` | Ball joints, rod ends and links |
| `arm` | Wishbones (A-arms) and trailing arms |
| `knuckle` | Steering knuckles and C-hubs, with kingpin inclination and caster |
| `shock` | Shock absorbers: coil-over dampers with printed or bought springs |
| `steering` | Steering linkages, bellcranks and servo savers, solved for the Ackermann you ask for |
| `block` | Building blocks on one grid: beams, plates, connectors, pins and axles |
| `bracket` | Brackets and mounts with the grid's holes |
| `edit` | Reopens the form of any OmiChassis part, to change it |

Every part is a component you can move, copy and join. Each prints without supports in the
orientation it marks, and takes its fits from the printer profile and its size from the scale
(`omi_scale`), design parameters that every Omi plugin shares. The details, with every parameter and its range, are in the
[plan](https://github.com/omigamedev/omicore/blob/main/docs/vehicle-parts-plan.md).

## How this repository works

OmiChassis' code is in [omicore](https://github.com/omigamedev/omicore), the library all the Omi plugins are built from.
This repository holds it in `core/` as a git submodule, pinned to the commit each release is built
from, beside what is OmiChassis' own: its Workshop listing (`solidcraft-workshop.json`) and
its release notes. Changes to the plugin are made, and issues opened, in omicore.

```bash
git clone --recursive https://github.com/omigamedev/omichassis
cd omichassis
./build.sh          # builds omichassis-<version>.zip from core/, once omicore has OmiChassis
```

## License

[MIT](LICENSE).
