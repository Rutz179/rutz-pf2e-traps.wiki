# DCs and poisons

## Why DCs change
A snare from the shop keeps its own DC, which is soon too low for the monsters it's set for. So by default a trap takes the **level DC** of whoever sets it, + 2, when that's higher than the item's own DC.

| System | Level DC |
|---|---|
| Pathfinder 2e | The GM Core DC for the level (level 1: 15) |
| D&D 5e | 8 + proficiency bonus + 3 (level 1: 13) |
| Other systems | 10 + half the level |

Then the **Level DC bonus** (+2 by default) is added. The level is the setter's: PF2e level; D&D 5e class level, or the CR for a creature without one.

**Trap & poison DC** picks the rule:
| Choice | |
|---|---|
| The higher of item DC and level DC | Default. |
| Always the level DC | |
| The item's own DC | Items without a DC use the level DC. |

The item's DC is read from its description (an `@Check` with `dc:N`, a D&D 5e `/save` or `/check` roll with `dc=N`, or "DC N"), and the description shown when the trap springs carries the new DC.

## Which items count
- **Pathfinder 2e**: consumables with the *snare*, *trap* or *poison* trait, and caltrops.
- **D&D 5e and others**: poisons, and gear named like a trap: snare, caltrops, ball bearings, hunting trap, net, trap.
- Only the party's characters: the members of the PF2e party or the D&D 5e group, else every player-owned character.

## Poisons
**Tune the PCs' poisons to their level** (on): poisons in the players' packs get their DC worked out like a trap's, from their owner's level. Damage doesn't change. Turn it off, or give the poison away from the players, and its own text comes back.

Pathfinder 2e only:
- **Half stage 1 damage on a successful save** (on) — a house rule: adds *Successful saving throw (house rule): takes half the stage 1 damage.* to the poison's description.
- **Coated weapons poison on a hit** (on) — using an injury poison asks *which weapon?*: **Apply**, or **Use without a weapon**. Then:
  - a chat card says the poison is on the weapon;
  - if that weapon's next Strike hits, the poison's card comes up with the target;
  - a critical failure wastes it;
  - in combat, it dries at the end of the owner's next turn.
  - Target a creature before the Strike; without one, the poison stays on the weapon.

Next: [Settings](Settings)
