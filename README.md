# FoodModKC2MP: cooking and banquets proposal for KCD:MP

🇪🇸 [Versión en español](README.es.md)

> **This is a proposal.**

A mod for a role-play server on **[KCD:MP](https://kcd-mp.com)**, the multiplayer mod for *Kingdom Come: Deliverance II*. The goal is to make **the cook job more elaborate** and to give food a bigger part in role-play and in the economy.

## The problem

Cooking is **barely used** on the server:

- **The cooking menu is disorganized:** dishes are not grouped by type, so it is hard to find anything.
- **Food has no use beyond filling the hunger bar.** Recipes are little more than "2× X → 1× cooked X".
- **There is nothing to role-play around food:** no feasts, no reason to hire a cook, no difference between an inn meal and a castle dinner.

The server already has recipes for almost every food in the base game, so **the existing items leave no room** to fix this.

## The proposal

1. **A cooking menu organized by type** (meat, fish, breads, soups, desserts, banquet…). → [Cooking](docs/en/cooking.md)
2. **Combined dishes made in parts:** first you prepare the components, then you put them together into a full dish. → [Cooking](docs/en/cooking.md)
3. **New foods and drinks** set in Bohemia in 1403, including new drinks made by the brewery: spiced wine, almond milk and grape must. → [Foods and drinks](docs/en/foods.md)
4. **Improvements to the server's cooking:** a "Banquet" checkbox, quality ranks 1–4 chosen by the cook, a maximum number of portions per batch, and dishes unlocked by level. → [Cooking and brewery](docs/en/cooking.md)
5. **Banquets:** important role-play meals served in courses. Finishing one gives full nourishment, satiety and a buff. → [Banquets](docs/en/banquets.md)
   - **Noble banquet** (castle): starter, soup, main course and dessert, each with a drink. Cook level 10. Buff: +5 charisma and up to +5 in one attribute for 4 h.
   - **Inn banquet** (inn): main course and dessert. Cook level 3 or higher. Buff: +1 charisma and up to +2 in one attribute for 2 h.
6. **Daily menu at the inn:** the innkeeper sells a menu (main course + dessert + drink) prepared in advance by the cooks, at the price the owner sets. Eaten inside the inn, it gives +1 charisma and +1 in one attribute for 1 h. → [Daily menu](docs/en/daily-menu.md)

### What it brings to the server

- **Role-play:** castle dinners, servants bringing out courses, inns with a menu.
- **Teamwork:** cooks and brewers work together on the same banquet.
- **Economy:** the cost per rank takes money out of the game, and ingredients and drinks give work to hunters, farmers and masters.
- **Modular:** each part can be turned on or off on its own, and every value is configurable. → [Modules and configuration](docs/en/modules.md)

## Project layout

```
FoodModKC2MP/
├── README.md / README.es.md   ← this proposal
├── docs/
│   ├── en/                    ← English documentation
│   └── es/                    ← Spanish documentation
└── modules/                   ← submodules (each one is its own repository)
    ├── core/                  ← FoodModKC2MP-core
    ├── food/                  ← FoodModKC2MP-foods
    └── banquets/              ← FoodModKC2MP-banquets
```

To clone it with the submodules:
```
git clone --recurse-submodules https://github.com/RobertoAran/FoodModKC2MP.git
```

## What we would need from the admins

The KCD:MP API **has no cooking, brewing or jobs**: all of that is the server's own code. To build the mod we would need:

1. To know whether **they are interested**, or which parts they want and which they don't.
2. Access to how their **cooking and job system** works, or for them to integrate it with these modules.
3. The same for their **shop and NPC system**, for the daily menu innkeeper.
4. Information about the **auto-downloading mods update**, in case custom icons or models are needed.

## Side note

On the server, herring (`herring`) is listed under **"Jewellery"** instead of "Food". It may be a bug.

## Status

| Part | Status |
|---|---|
| Banquet design | ✅ Done |
| Cooking design | ✅ Done (still has to fit into the server's system) |
| Actual menu (dishes, ingredients, levels) | ⏳ To be designed |
| Code | ⏳ Waiting for the moderators' answer |
