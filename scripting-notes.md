# HGSS Scripting Reference Notes

## The Three Entity Types

| Type | Description | Ends with |
|---|---|---|
| **Script** | Entry point, triggered by map event (tile step or NPC interaction) | `End` |
| **Function** | Subroutine jumped/called to from a Script or Function | `End` (terminates all) or `Return` (returns to caller) |
| **Action** | Movement sequence applied to an overworld entity | `End` |

---

## Control Flow

Branching always works in two steps: a comparison command, then a conditional jump.

```
CompareVarValue 0x800C 0
JumpIf EQUAL Function#6      ← goto-style, does NOT return
CallIf EQUAL Function#4      ← calls function, returns after
```

Available conditions: `EQUAL`, `DIFFERENT`, `LESS`

`CheckFlag` and `CheckBadge` also update the internal condition directly, so `JumpIf` can follow them without a `CompareVarValue`.

Navigation commands:
- `Jump Function#X` — unconditional goto
- `JumpIf CONDITION Function#X` — conditional goto
- `CallIf CONDITION Function#X` — conditional call (returns)
- `Return` — return to caller
- `End` — terminate script execution entirely

---

## Variables and Flags

### Key Variables
| Variable | Role |
|---|---|
| `0x800C` | Universal scratch/result variable — written to by almost every check command |
| `0x8004` | Convention: item ID when using the give-item pattern |
| `0x8005` | Convention: item amount when using the give-item pattern |
| `0x4xxx` | Named game state variables (story progress, starter choice, badge state, etc.) |

### Free to Use (unused by vanilla game)
- **Variables:** `0x4022`–`0x402F`, `0x4031`, `0x4032`, `0x4034`, `0x4036`, `0x4038`–`0x403A` (and more, see Unused variables.csv)
- **Flags:** `0x2900`–`0x3FFF` — entire range is free

### Flags vs Variables
- **Flags** — binary (set/clear), for one-time events ("has this happened?")
- **Variables** — numeric values, for state tracking and comparisons

---

## Standard Patterns

### Giving an Item
Always use this structure. `CommonScript 2033` handles the actual give + message.
```
SetVar 0x8004 ITEM_ID
SetVar 0x8005 1
CheckItemSpace 0x8004 0x8005 0x800C
CompareVarValue 0x800C 0
JumpIf EQUAL Function#X       ← bag full: use CommonScript 2009
CommonScript 2033             ← gives item and shows message
```
- Bag full handler: `CommonScript 2009`

### Static Wild Encounter (e.g. Red Gyarados)
```
PlayFanfare 1500
LockAll
FacePlayer
PlayCry POKEMON_ID 0
Message TEXT_SLOT
WaitCry
CloseMessage
SetFlag FLAG                  ← prevents re-triggering
WildBattleSp POKEMON_ID LEVEL SHINY_FLAG   ← 1 = shiny, 0 = not
ClearFlag FLAG
CheckBattleIsLost 0x800C
CompareVarValue 0x800C 0
JumpIf EQUAL Function#lost    ← player lost
```
- Lost handler: `LostBattle` then `ReleaseAll` then `End`
- Won: check catch result with `CMD_683 0x4002`, compare to 3 (ran) or 4 (caught)

### Trainer Battle
```
CheckBadge BADGE_ID 0x800C
CompareVarValue 0x800C 1
JumpIf EQUAL Function#already_beaten
Message TEXT_SLOT
CloseMessage
TrainerBattle TRAINER_ID 0 0 0
CheckBattleIsLost 0x800C
CompareVarValue 0x800C 0
JumpIf EQUAL Function#lost
GiveBadge BADGE_ID
SetTrainerFlag TRAINER_ID     ← marks trainer as beaten (won't battle again)
SetFlag FLAG                  ← story flag
```
- Lost handler: `LostBattle` then `ReleaseAll` then `End`
- `CMD_515 22` appears after Zephyr Badge — likely triggers HM/teaching cutscene

### Tile Trigger with NPC (e.g. Rival encounter)
```
MecScript                     ← always first if following Pokémon is involved
LockAll
FadeOutMusic 0 3
Movement Player Action#X
WaitMovement
CommonScript 2031             ← pre-battle setup (camera/fade)
GetPlayerPosition 0x4000 0x4001
SetOWPosition Overworld.X MAP_X 0 MAP_Y DIRECTION   ← teleport NPC in
Movement Overworld.X Action#X
WaitMovement
Message TEXT_SLOT
CloseMessage
```
After battle:
```
CommonScript 2070             ← post-battle cleanup
CommonScript 2071             ← fade/restore
ReleaseAll
SetVar 0x4073 4               ← advance story state
SetFlag FLAG
End
```

---

## Common Scripts Reference
| ID | Purpose |
|---|---|
| `2009` | Bag full message |
| `2031` | Pre-battle setup (camera focus / fade) |
| `2033` | Give item (reads from 0x8004/0x8005) |
| `2070` | Post-battle cleanup |
| `2071` | Post-battle fade/restore |

---

## Actions (Movement Sequences)

Applied via: `Movement ENTITY Action#X` followed by `WaitMovement`

Entities: `Player`, `Overworld.X` (NPC by event ID)

### Speed Tiers
| Suffix | Speed | Tiles/sec |
|---|---|---|
| `Slow` | 1 tile / 32 frames | 0.94 |
| (none) | 1 tile / 16 frames | 1.875 |
| `Fast` | 1 tile / 8 frames | 3.75 — **standard** |
| `VeryFast` | 1 tile / 4 frames | 7.5 |

### Site Variants
Adding `Site` to a movement (e.g. `WalkDownFastSite`) plays the walk animation but moves the sprite on the spot — no actual tile movement. Used for bobbing/reactions.

### Useful Action Commands
| Command | Effect |
|---|---|
| `LookUp/Down/Left/Right 0x1` | Face a direction |
| `WalkDirectionSpeed 0xN` | Move N tiles in direction at speed |
| `WalkDirectionSpeedSite 0xN` | Bob in place N times |
| `Exclamation 0x1` | Show `!` above sprite |
| `LockDir 0x1` / `ReleaseDir 0x1` | Lock/unlock facing direction |
| `Freeze8 0x1` | Short pause (~8 frames per unit) |

---

## Following Pokémon Commands
Used in scripts that involve the following Pokémon (always start with `MecScript`):

| Command | Effect |
|---|---|
| `MecScript` | Cleanup/reset following Pokémon memory — put at top of script |
| `LockFollowingPoke 1` | Lock following Pokémon animation |
| `LockFollowingPoke 0` | Release following Pokémon animation |
| `WaitFollowingPoke` | Wait for following Pokémon movement to finish |
| `SetFollowingPokeMovement 56` | Set movement behavior (56 = reaction animation) |
| `SetFollowingPokeMovement 48` | Set movement behavior (48 = normal follow) |

---

## Info Needed Before Writing a Script
- Map header ID and script ID (assigned in DSPRE)
- Overworld event IDs for any NPCs involved (`Overworld.X`)
- Text slot numbers for all dialogue lines
- Trainer ID (for trainer battles)
- Item ID (see Item List.csv)
- Pokémon ID (see Pokemon List.csv)
- Which flags/variables to use — prefer free ranges unless reusing vanilla ones
