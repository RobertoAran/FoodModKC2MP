# Foods and drinks

> Submodule: [`FoodModKC2MP-foods`](https://github.com/RobertoAran/FoodModKC2MP-foods) (folder `modules/food`)

## Why new foods are needed

The server already has recipes for almost every cookable food in the base game (about 114: cooked, dried and smoked meats, fish, breads, cheeses, sausages, vegetables, mushrooms…). The base game items **leave no room** to make cooking more interesting, so the proposal adds **new foods and drinks**.

## Setting: Bohemia, 1403

KCD2 takes place in 1403, around Trosky and Kuttenberg (Kutná Hora). Every new food and drink has to be **believable for that time and place**.

## Kinds of new food

1. **Elaborate dishes** (stews, soups, pies…) for everyday cooking. See the [proposed menu](#proposed-menu).
2. **Combined dishes** made in parts (see [cooking](cooking.md)).

There is no separate catalog of "banquet dishes": **any allowed dish** is cooked as a banquet dish by ticking a checkbox (see [Banquet version](#banquet-version)). At [banquets](banquets.md) they are served in four courses:

| Course | Dish | Notes |
|---|---|---|
| 1 | Starter | |
| 2 | Soup | |
| 3 | Main course | Decides the banquet buff attribute |
| 4 | Dessert | |

The **main course** belongs to a category, and that category decides the second attribute of the buff:

| Main course category | Attribute |
|---|---|
| Meat and poultry | Strength |
| Rabbit or fish | Agility |
| Vegetables | Vitality |

*Which dishes can be served in each course is still to be decided (see [open questions](banquets.md#open-questions)).*

## Proposed menu

> **Proposal, to be reviewed.** Dishes documented or believable in central Europe around 1400, made with ingredients that already exist in the game. Level and base price are still missing.

Columns: **Category** = main courses only, decides the buff attribute (meat → strength, rabbit or fish → agility, vegetables → vitality).

### Starters
| Dish | Menu type | Ingredients | Notes |
|---|---|---|---|
| Boiled Eggs with Mustard | Dairy | `egg`, `estragonSpice` | Mustard was the cheap condiment of the time |
| Beef Tongue with Horseradish | Meat | `cowTongue`, `horseradish`, `cream` | Horseradish is very central European |
| Liver Pâté on Bread | Meat | `pigLiver`, `onion`, `bread`, `driedPepperSpice` | |
| Sauerkraut with Onion | Vegetables | `sauerkraut`, `onion` | Sauerkraut was the winter vegetable |
| Boiled Crayfish | Fish | `crayfish`, `garlic` | Common in Bohemian rivers |

### Soups
| Dish | Menu type | Ingredients | Notes |
|---|---|---|---|
| Beer Soup | Soups | `beer`, `bread`, `egg`, `cream` | Typical Bohemian breakfast, for peasants and nobles alike |
| Garlic Soup | Soups | `garlic`, `bread`, `water` | |
| Mushroom Soup | Soups | `boletus`, `cream`, `onion` | Bohemian forests were full of mushrooms |
| Cabbage Pottage | Soups | `cabbage`, `pigMeat`, `onion` | |
| Chicken Broth | Soups | `chicken`, `carrot`, `parsnip`, `leek` | |

### Main courses
| Dish | Menu type | Category | Ingredients | Notes |
|---|---|---|---|---|
| Venison in Black Sauce | Meat | Meat | `deerMeat`, `wine`, `bread`, `honey`, `driedPepperSpice`, `driedClovesSpice` | Medieval sauce of toasted bread, wine and spices. A noble dish: hunting was the lords' privilege |
| Roast Boar with Vegetables | Meat | Meat | *Combined dish:* Roast boar (`boarMeat`, `garlic`, `driedPepperSpice`) + Stewed vegetables (`turnip`, `carrot`, `onion`) | Example of a dish made in parts |
| Roast Chicken with Garlic | Meat | Meat | `chicken`, `garlic` | |
| Lamb Stewed with Turnips | Meat | Meat | `lambMeat`, `turnip`, `onion`, `leek` | |
| Hare Stewed in Wine | Meat | Rabbit/fish | `rabbitMeat`, `wine`, `onion`, `driedPepperSpice` | |
| Grilled Trout | Fish | Rabbit/fish | `trout`, `leek`, `garlic` | On fast days (Fridays, Lent) only fish was eaten |
| Perch in Wine Sauce | Fish | Rabbit/fish | `perch`, `wine`, `onion` | |
| Vegetable and Mushroom Stew | Vegetables | Vegetables | `cabbage`, `carrot`, `parsnip`, `boletus`, `onion` | |
| Meat Pie | Breads and pastry | Meat | `pigMeat`, `onion`, `egg`, *flour* | |
| Mushroom Pie | Breads and pastry | Vegetables | `boletus`, `lepiota`, `egg`, `cream`, *flour* | |

### Desserts
| Dish | Menu type | Ingredients | Notes |
|---|---|---|---|
| Baked Apples with Honey | Desserts | `apple`, `honey`, `walnuts`, `driedCinnamonSpice` | |
| Pears in Spiced Wine | Desserts | `pear`, `wine`, `honey`, `driedCinnamonSpice`, `driedClovesSpice` | A feast dessert found in medieval cookbooks |
| Curd Cheese with Honey | Desserts | `curdCheese`, `honey`, `walnuts` | |
| Plums Stewed in Honey | Desserts | `plums`, `honey` | |
| Honey Spice Cake | Desserts | `honey`, `egg`, `driedCinnamonSpice`, `driedClovesSpice`, `driedNutmegSpice`, *flour* | Ancestor of Czech *perník*; towns had specialist bakers |

*In italics:* ingredients without a confirmed game ID (to be looked up in the KCD:MP reference). If they don't exist, the recipe changes.

### What can NOT be used (did not exist in 1403)

Arrived from the Americas after 1492: **potato, tomato, paprika, maize, common beans, turkey, chocolate**. There was no **coffee or tea** either. **Sugar** existed but was very expensive and rare; food was sweetened with **honey**.

## Drinks

Each banquet course is served as **one dish and one drink**. Drinks are made by the **brewery** masters, not by the cook.

### Castle (noble banquet)

| Drink | Historical context | In the game? |
|---|---|---|
| Wine | The noble drink. Bohemia had vineyards since Charles IV (Prague, Mělník); a rich lord could serve Hungarian or Austrian wine. | Yes (`wine`) |
| Spiced wine | Wine with honey and spices (cinnamon, cloves, nutmeg). Very much a feast drink: spices were extremely expensive. | **New** |
| Mead | Traditional drink of the region. | Yes (`mead`) |
| Spiced mead | Mead with cloves, cinnamon or pepper. The luxury version of mead. | **New** |
| Beer | Everyone drank it, nobles included. | Yes (`beer`) |
| Spring water *(non-alcoholic)* | Drunk more than the myth says. | Yes (`water`) |
| Almond milk *(non-alcoholic)* | Typical of noble cooking on fast days. | **New** |
| Grape must *(non-alcoholic)* | Unfermented grape juice, at harvest time. | **New** |

The new drinks (spiced wine, spiced mead, almond milk, grape must, small beer, cider/perry) would be new brewery recipes. Almond milk needs *almonds* (ID not confirmed).

### Inn (inn banquet)

| Drink | In the game? |
|---|---|
| Beer | Yes (`beer`) |
| Small beer *(almost no alcohol)*: the everyday drink, drunk almost like water | **New** |
| Mead | Yes (`mead`) |
| Cheap wine | Yes (`wine`) |
| Cider / perry: apple or pear wine; less typical than wine or beer, but it existed | **New** |
| Water *(non-alcoholic)* | Yes (`water`) |
| Milk *(non-alcoholic)* | Yes (`milk`) |

Spirits are left out: in 1403 they were an apothecary's medicine, not a table drink.

## Banquet version

**They are not different foods.** It is the **same dish or drink** as always, cooked with the **"Banquet"** checkbox ticked, just like the **"Master"** checkbox the server's cooking already has:

| Checkboxes ticked | Name in the inventory |
|---|---|
| None | Roast Chicken |
| Master | Roast Chicken (mastercooked) |
| Banquet | Roast Chicken (Banquet) |
| Master + Banquet | Roast Chicken (mastercooked) (Banquet) |

- In the kitchen, **Master and Banquet can be ticked together.**
- The **brewery** only has the **Banquet** checkbox (drinks cannot be mastercooked): *Wine* → *Wine (Banquet)*.
- **Only the Banquet version counts** towards finishing a banquet. Normal wine bought from a merchant does not.
- It **gives no nourishment and no drink** (0). Nourishment and drink are set to 100 when the banquet is finished, so nobody can use it as endless food.
- Alcoholic drinks **still make you drunk** as usual.
- It has a **quality rank from 1 to 4**, stored as the item's quality and **not shown in the name**.
- *To be decided:* which dishes and drinks can be made as Banquet (see [open questions](banquets.md#open-questions)).

## Language

For now item names are **English only**, even though the server has several languages. Texts will live in a file separate from the code so they can be translated later.

## Technical notes (KCD:MP API)

- New items can be created from the plugin with `DefineItem(name, def)` as **variants of a base item** (name, text, weight, price, quality, look). Use effects and the icon come from the base item (or from `model`).
- The Banquet version would be an **automatically generated variant** of each allowed dish or drink (and, for dishes, of its mastercooked version), probably the same way "(mastercooked)" already works. Nobody has to design them by hand.
- To make the Banquet version give no nourishment and count towards the banquet, use `SetItemUseCheck` + `OnPlayerUseItem`: returning `false` cancels the item's health and buff. Alcohol is handled separately (`OnPlayerDrunk`), so drunkenness still applies.
- *Pending:* how the new auto-downloading mods update works, in case a `.pak` with custom icons or models is needed.
