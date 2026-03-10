# Minions

Minions is a Hytale server plugin that summons a custom three-member companion squad in normal gameplay:

- **Duke**: Goblin Duke tank with mace + shield
- **Snow**: white-furred Feran dagger striker
- **Foxy**: foxy-furred Feran spear fighter

This rebuild uses a **Bud-style summon flow**:

1. Spawn by **NPC role id**
2. Apply inventory/gear after spawn
3. Flip the NPC into **PetDefensive** so it follows and defends the player

## Commands

- `/minion ping`
- `/minion summon`
- `/minion dismiss`
- `/minion roster`
- `/minion status`
- `/minion diag`
- `/minion sanity`
- `/minion attack`
- `/minion back`
- `/minion reload`

## Build

Run from the project folder:

```bat
gradlew.bat shadowJar
```

The built jar will appear in `build/libs/`.

## Recommended test order

Use a clean world with only the Minions mod first.

1. `/minion diag`
2. `/minion sanity`
3. `/minion summon`

If built-in sanity spawns work but the custom squad does not, the role/model assets are the next thing to inspect.
