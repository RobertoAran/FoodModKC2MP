# Daily menu (inn)

A simple meal that **the innkeeper sells directly**, with no cook needed online. It is like an inn banquet, but lighter.

## How it works

```
Cook / brewery  ──leave the dishes and drinks──►  Innkeeper (NPC)  ◄── the owner sets the menu and price
                                                        │
                                       a player buys the daily menu
                                                        ▼
                          gets everything at once: main course + dessert + drink
                                                        ▼
                                      eats it inside the inn
                                                        ▼
                          +1 charisma, +1 main course attribute (1 h)
```

1. The **inn owner** (a player) chooses the **daily menu** and its **price**.
2. Cooks and the brewery **leave the menu's dishes and drinks with the innkeeper**, who **stores** them.
3. A player **buys the menu** from the innkeeper and gets **all three items at once**: main course, dessert and drink.
4. The **money goes to the inn owner**.

## Rules

| | Daily menu |
|---|---|
| Contents | Main course + dessert + drink |
| Kind of dishes | **Normal** (no Banquet checkbox needed) |
| Nourishment | **Yes**, whatever each dish normally gives |
| Satiety | **1 h** (hunger and thirst drop 30% slower) |
| Buff | **+1 charisma, +1 in the main course attribute**, 1 h (fixed, does not depend on rank) |
| Where to eat it | **Inside the inn** |
| Price | Set by the inn owner |
| Money | Goes to the inn owner |

- For the buff and satiety you have to **eat all three items** (main course, dessert and drink) inside the inn.
- It **can be kept** and eaten later. But it **only gives the buff** if eaten **inside the inn** and it **is still the daily menu**. If the owner changes the menu, menus bought earlier no longer give the buff (they still feed you).
- The attribute depends on the main course, as in banquets: meat and poultry → strength; rabbit or fish → agility; vegetables → vitality.
- **It does not stack** with banquet buffs: **the better one wins**. The inn banquet (+1 charisma, +2 attribute, 2 h) and the noble banquet are better.

## Technical difficulty

- **The innkeeper that stores and sells the food depends on the server's shop and NPC system.** The KCD:MP API has no player-owned shops and no NPCs that store players' items: that is the server's own code, just like cooking. We would need to know how their shops work so the innkeeper can:
  - receive and store the dishes and drinks the cooks leave,
  - sell them together as one "menu" at the price the owner sets,
  - and pay the money to the owner.
- **Knowing that a dish comes from the daily menu.** Since the dishes are normal, a player could cook them themselves and eat them at the inn. To prevent this, the innkeeper would hand out the dishes as **tagged items** (`GivePlayerTaggedItem`) carrying a tag for the current menu. When they are eaten, `OnPlayerUseItem` receives that tag: if it matches the daily menu and the player is in the inn, it counts towards the buff. When the menu changes, the tag changes and old ones stop counting.

## Open questions

1. Can the daily menu have **several options** (for example, one with meat and one with fish) or only one?
