# Banquets

> Submodule: [`FoodModKC2MP-banquets`](https://github.com/RobertoAran/FoodModKC2MP-banquets) (folder `modules/banquets`)

Important role-play meals: a cook and a brewery master prepare a menu served in courses, the guests eat it in order and get a buff when they finish. There are two kinds.

## Summary

| | Noble banquet | Inn banquet |
|---|---|---|
| Where | Castle banquet zone | Inside an inn (required) |
| Cook level | 10 | 3 or higher |
| Courses (dish + drink) | Starter → soup → main course → dessert | Main course → dessert |
| Maximum portions per batch | 20 | 10 |
| Time limit to finish | 2 h | 2 h |
| On finishing | Nourishment and drink set to 100 | Nourishment and drink set to 100 |
| Satiety (hunger and thirst drop 30% slower) | 1 h | 30 min |
| Buff | +5 charisma, +2 to +5 in one attribute, 4 h | +1 charisma, +1 to +2 in one attribute, 2 h |

**Every value can be changed** by the admins.

## How it works

1. **Served in courses.** Each course is **a dish + a drink**, both *(Banquet)* items. There is no fixed time between courses: they come out whenever the host wants.
2. **The first dish opens the banquet.** From then on there are **2 hours** to finish it.
3. **Fixed order.** A course is complete when the guest has eaten that course's dish **and** drunk a valid drink for it. No "combo" items are needed: the system tracks it internally.
4. **The dessert closes the banquet.** The guest gets:
   - Nourishment and drink set to **100**.
   - **Satiety**: for a while, nourishment and drink drop 30% more slowly.
   - The banquet **buff**.

## Rules

- Banquet dishes and drinks **give no nourishment and no drink**. Everything is set to 100 at the end, so they cannot be used as endless food.
- An item **does not count** towards the banquet if it is eaten:
  - out of order,
  - without having started the banquet,
  - after the time limit,
  - or **outside the banquet zone**. In this case the player gets a notice explaining why it did not count.
- Alcoholic drinks **make you drunk** as usual.
- If a guest disconnects, they **keep their progress** until the time limit runs out.

## Buff

- **Charisma** is fixed. The **second attribute** is decided by the main course category:

| Main course | Attribute |
|---|---|
| Meat and poultry | Strength |
| Rabbit or fish | Agility |
| Vegetables | Vitality |

- How much the second attribute goes up depends on the **average rank** of all the dishes and drinks the guest had, **with no decimals** (for example, 3.75 → 3):

| Average rank | Noble banquet (4 h) | Inn banquet (2 h) |
|---|---|---|
| 1 | +5 charisma, +2 attribute | +1 charisma, +1 attribute |
| 2 | +5 charisma, +3 attribute | +1 charisma, +2 attribute |
| 3 | +5 charisma, +4 attribute | +1 charisma, +2 attribute |
| 4 | +5 charisma, +5 attribute | +1 charisma, +2 attribute |

- **It does not stack.** If you have the inn buff and finish a noble banquet, **the better one wins**. Repeating the same banquet **refreshes** its duration.
- Buffs, satiety and banquet progress **are saved** if the server restarts.

## Example

> A noble holds a dinner at the castle. Two level 10 cooks prepare 20 portions of each dish, and the brewery prepares wine and almond milk (Banquet). The starter is served with wine, then the soup, a roast boar as the main course, and a dessert with spiced wine. The average rank is 3.5 → 3. Every guest who finishes gets nourishment and drink set to 100, one hour of satiety and **+5 charisma, +4 strength for 4 hours**.

## Open questions

1. **Which dishes can be cooked as Banquet?** All of them, or only a list?
2. **Which dishes go in each course?** In particular, what counts as a **starter**? (Soups → soup, desserts → dessert and meat/fish/vegetables → main course seems natural, but it is not decided.)
3. **Which drinks can be made as Banquet** at the brewery?
4. **Are combined dishes** (made in parts) required for any banquet course, for example the main course?
5. **Can the components** of a combined dish be eaten on their own?
6. **How will the admins mark out** the banquet and inn zones? (In the config or with an in-game command.)

## Technical risks

- **Buffs:** the KCD:MP API gives buffs that **already exist** in the game. It does not document how to create a custom "+5 charisma, +X attribute" buff. The game's buff list needs checking; if there are no attribute buffs, this part will have to be adapted.
- **Satiety:** no buff slows down hunger. It would be done with a timer that gives back 30% of what drops.
- **Thirst:** it is not in the KCD:MP API, it belongs to the server's system. It would have to be wired into their code.
