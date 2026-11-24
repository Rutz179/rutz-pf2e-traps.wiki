# 매크로와 API

월드가 준비되면 `game.rutzTraps`를 씁니다.

| 호출 | |
|---|---|
| `open(mode)` | 함정 창을 엽니다. `mode`: `"gm"`(GM 창) 또는 `"pc"`(함정 설치). 빼면 GM은 GM 창, 플레이어는 자기 창. 플레이어는 늘 `"pc"`입니다. |
| `peek(seconds)` | GM: PC 함정을 이 화면에 보여 줍니다. `seconds`를 빼면 *몰래 보기 시간* 설정값. 채팅 알림은 남기지 않습니다. |
| `kit(actors)` | 파티가 가진 함정 아이템: `[{ actor, item, kind, dc, base, byLevel }]`. `kind`: `"snare"`, `"trap"`, `"poison"`. `base`: 아이템 원래 DC 또는 `null`. `byLevel`: 레벨 DC + 보정. `actors`를 빼면 파티. |
| `tunePoisons()` | GM: 월드의 모든 독을 독 설정에 맞춥니다. |

예시 — GM 창 열기:
```js
game.rutzTraps.open("gm");
```

예시 — 파티 함정을 콘솔에 나열:
```js
for (const k of game.rutzTraps.kit()) console.log(k.actor.name, k.item.name, k.kind, "DC", k.dc);
```
