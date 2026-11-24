# Macros & API

Once the world is ready, use `game.rutzTraps`.

| Call | |
|---|---|
| `open(mode)` | Opens a trap window. `mode`: `"gm"` (GM window) or `"pc"` (Set traps); left out, the GM gets the GM window and players get theirs. Players always get `"pc"`. |
| `peek(seconds)` | GM: shows the players' traps on this screen. `seconds` left out: the *Peek time* setting. Posts no chat line. |
| `kit(actors)` | The trap items the party carries: `[{ actor, item, kind, dc, base, byLevel }]`. `kind`: `"snare"`, `"trap"` or `"poison"`; `base`: the item's own DC or `null`; `byLevel`: the level DC + bonus. `actors` left out: the party. |
| `tunePoisons()` | GM: brings every poison in the world in line with the poison settings. |

Example — open the GM window:
```js
game.rutzTraps.open("gm");
```

Example — list the party's traps in the console:
```js
for (const k of game.rutzTraps.kit()) console.log(k.actor.name, k.item.name, k.kind, "DC", k.dc);
```
