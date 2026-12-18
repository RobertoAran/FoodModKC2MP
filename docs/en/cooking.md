# Cooking and brewery

> **This part would be added to the cooking system the server already has.** The KCD:MP API has no cooking, brewing or jobs: the current system (cook and brewery jobs, ~114 recipes and the interface) is the server's own code. This page describes **what is proposed to be added**. If the admins approve the idea, it would be built on top of their code.

## Cooking menu organized by type

The cooking menu is currently disorganized. The proposal is to **group it by type**, for example:

| Type | Examples |
|---|---|
| Meat | Roasts, dried and smoked meats |
| Fish | Trout, perch, herring, crayfish |
| Breads and pastry | Bread, kolach, pies |
| Soups and stews | |
| Vegetables and mushrooms | |
| Dairy and sausages | Cheeses, sausages |
| Desserts | |
| Preparations | Components for combined dishes (see below) |

Banquet versions are not a separate type: they are made from the normal dish by ticking the checkbox.

*The final types will be decided when the menu is designed.*

## Combined dishes made in parts

A full dish is **not cooked in one go**: first its **components** are prepared, then they are **put together**. For example:

```
boar + garlic + spices       →  Roast boar            (component)
turnip + carrot + onion      →  Stewed vegetables     (component)
Roast boar + Stewed vegetables  →  Boar with vegetables  (combined dish)
```

- It gives the cook more work and more role-play, and lets **several cooks** split the parts during a banquet.
- Components can be reused in several different dishes.
- *To be designed:* which dishes are combined, how many parts they have, and whether components can be eaten on their own.

## Job level

- A **level N cook** can only make dishes of **level N or lower**.
- The same goes for the **brewery** and drinks.
- Noble banquet: cook **level 10**. Inn banquet: **level 3 or higher**.
- Cooking for banquets gives **no extra experience**.

## "Banquet" checkbox and rank

A **"Banquet" checkbox** is added to the cooking interface and the brewery interface. In the kitchen it sits next to the existing **"Master"** checkbox, and **both can be ticked together**: the dish comes out as *(mastercooked) (Banquet)*. The brewery has no Master: drinks cannot be mastercooked. When Banquet is ticked, a **rank selector** with **+ / −** buttons appears:

```
[✔] Banquet     Rank:  [ - ]  3  [ + ]     Price: base + 15 gr
```

- The cook or brewer **chooses the rank**, from 1 up to the maximum for that dish or drink.
- **Maximum rank = dish level ÷ 2**, rounded down, capped at 4:

| Dish/drink level | 1–3 | 4–5 | 6–7 | 8–10 |
|---|---|---|---|---|
| Maximum rank | 1 | 2 | 3 | 4 |

- **Cost:** the dish's base price + **5 groschen per rank**, paid by whoever cooks, when cooking.
- That money **leaves the game**: it works as a money sink for the economy.
- The rank is stored as the **item quality** (1–4) and is not shown in the name.

## Time and portions

- Banquet dishes and drinks take **the same time as the normal dish**: there are no special times.
- Maximum per batch: **10 portions at an inn**, **20 at a castle**.

## Kitchens and zones

- Kitchens and brewery stations are **objects already placed on the map**. Those are reused; no new ones are created.
- The admins **mark out** the noble banquet zone (castle) and each inn zone. Banquet dishes are cooked there and **can only be eaten there**.
- *Pending:* how the admins mark out those zones (in the config or with an in-game command).

## Later

- Cooking minigames. For now it is only a wait time.
