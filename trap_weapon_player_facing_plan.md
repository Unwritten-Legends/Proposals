# Trap Weapons Player-Facing Plan

Status: draft player-facing feature plan; not yet live

## Overview

Trap weapons would give scientist mechanists a more complete scavenger-inventor
loop: find trapped treasure, disarm the trap, harvest useful parts from it,
build a specialized weapon, and reload that weapon later with more harvested
trap components.

The goal is to make traps feel like more than obstacles. For trained mechanists,
they become dangerous materials that can be recovered, repurposed, and carried
back into the field.

## Intended Gameplay Loop

1. Find a trapped loot container.
2. Inspect and disarm the trap.
3. Harvest a usable component from the disabled trap.
4. Combine that component with a weapon assembly at a workbench.
5. Use the finished trap weapon in combat.
6. Reload it later with another matching harvested trap component.

This keeps the system rooted in treasure, traps, and field work rather than
turning trap weapons into ordinary shop-bought ammunition.

## Planned Trap Weapon Types

| Weapon | Role |
| --- | --- |
| Manure sprayer | Covers a target in a foul scent effect. |
| Acid pistolet | Fires a small stream of acid for direct damage. |
| Electric lance | Releases a burst of electricity for direct damage. |
| Web sprayer | Covers one target in sticky webbing. |
| Itch bellows | Blasts one target with irritating powder. |

These are intended as specialized tools, not universal best-in-slot weapons.
Acid and electricity are the direct damage options. Manure, webbing, and itching
lean more into disruption, control, and mischief.

## Charges And Reloading

Trap weapons would use a limited number of charges. Once empty, they would not
be thrown away. Instead, a scientist mechanist could load the weapon with a
matching harvested trap component.

Reloading should feel familiar to anyone who has used other reloadable
mechanisms:

- the weapon must be held;
- the component must match the weapon;
- the component is consumed when loaded;
- better harvested components restore more charges;
- better crafted weapons can hold a little more than the normal charge limit;
- `Fast Load` helps with reload time when active.

This makes both sides of the loop matter: good harvesting produces better
reloads, and good crafting produces better weapons.

## Skill Identity

Trap weapons are planned as scientist mechanist tools.

The expected character identity is:

- enough trap and mechanism knowledge to safely disarm traps;
- the ability to harvest trap payloads from disabled traps;
- the invention training needed to assemble the weapons;
- enough practical skill to keep a complicated mechanism from breaking down.

Non-mechanists should not be able to make meaningful use of these weapons.
Lower-skill mechanists may be able to experiment, but they should face a higher
risk of malfunction when using them.

## Risk And Backfire

Reloading should usually be straightforward, but trap components are still trap
components.

On a rare catastrophic reload failure, the component would be consumed and the
trap effect would backfire onto the person loading it. The weapon itself would
survive, so the mistake is painful and funny without deleting the crafted item.

Examples:

- mishandling an acid payload splashes the user;
- mishandling an electric payload shocks the user;
- mishandling webbing can leave the user tangled;
- mishandling itch powder can leave the user scratching;
- mishandling manure payloads is exactly as undignified as it sounds.

## Area Traps

Some harvested trap sources may come from area-style traps, but the restored
trap weapons are planned as single-target tools for now. An area trap can yield
a usable payload, but that does not make the finished weapon affect a whole
room.

This keeps trap weapons useful without turning them into portable room-clearing
devices.

## Discovery

Players should be able to learn the system through normal play:

- workbench appraisal should show the available trap weapon recipes;
- trap weapon appraisal should show remaining charges;
- better appraisal should help identify the matching reload component;
- messaging should make it clear when a weapon is empty and needs loading.

The system should not require players to already know old dormant content or
guess hidden commands.

## What This Adds For Players

- Traps become a source of useful materials, not just a hazard.
- Scientist mechanists get a distinct field-crafting loop.
- Disarming and harvesting trapped treasure becomes more rewarding.
- Trap weapons become reusable tools instead of disposable curiosities.
- High-quality crafting and high-quality harvested components both matter.
- `Fast Load` gains another practical use for scientists who invest in it.

## What This Is Not

This plan does not turn trap weapons into general-purpose weapons for every
profession. It also does not make trap payloads a common shop item, replace the
normal trap system, or introduce room-wide trap weapons in the first pass.

The first goal is to restore the old system carefully, make it discoverable, and
give scientist mechanists a flavorful new reason to care about trapped loot.

## Player-Facing Release Note Draft

Scientist mechanists can once again turn disabled traps into specialized field
weapons.

After disarming certain traps, trained scientists can harvest trap components
and use them at a workbench to assemble devices such as acid pistolets, electric
lances, web sprayers, itch bellows, and manure sprayers. These weapons use
limited charges and can be loaded in the field with matching harvested trap
components instead of being discarded when empty.

Higher-quality components reload more effectively, and higher-quality weapons
can hold a little extra charge. Scientists with `Fast Load` active can reload
trap weapons more quickly.

Trap components remain hazardous. A rare catastrophic reload failure can cause
the payload to backfire on the user, though the weapon itself remains intact.
