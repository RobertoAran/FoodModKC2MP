# Modules and configuration

The mod is **split into modules** that are turned on or off with variables in a config file. That way the admins can add only the parts they like.

- A disabled module registers no commands, callbacks or timers.
- If a module is enabled but depends on one that is disabled, it logs a warning and **does not start**.
- All code is **in English**.

## Repositories

| Repository | Folder | Contents |
|---|---|---|
| [`FoodModKC2MP`](https://github.com/RobertoAran/FoodModKC2MP) | — | This documentation and the submodules |
| [`FoodModKC2MP-core`](https://github.com/RobertoAran/FoodModKC2MP-core) | `modules/core` | Shared base |
| [`FoodModKC2MP-foods`](https://github.com/RobertoAran/FoodModKC2MP-foods) | `modules/food` | New foods and drinks |
| [`FoodModKC2MP-banquets`](https://github.com/RobertoAran/FoodModKC2MP-banquets) | `modules/banquets` | Banquets |
| *(server cooking)* | — | Cooking belongs to the server. If approved, it would be added to their code ([proposal](cooking.md)). |

## Modules

### core (always on)
| Part | What it does |
|---|---|
| Config | Reads the file where the admins enable modules and change values |
| Loader | Starts only the enabled modules and checks their dependencies |
| Player state | Keeps in memory what each player is doing (for example, which course they are on) |
| Disconnect | Cancels timers and saves progress when someone leaves |
| Persistence | Database storage so progress survives restarts |
| Texts | Messages and names in a separate file (English for now) |

### foods
New foods and drinks and their *(Banquet)* versions. See [foods](foods.md).

### cooking *(on top of the server's system)*
| Module | What it does |
|---|---|
| `recipes` | Multi-ingredient recipes; removes the ingredients before handing over the dish |
| `cookLevel` | Reads the cook or brewery job level |
| `quality` | Ranks 1–4 and their cost |
| `kitchens` | Castle and inn zones |

### banquets
| Module | What it does | Requires |
|---|---|---|
| `nobleBanquet` | 4-course noble banquet | `foods`, `cooking`, `buffs`, `nourishment` |
| `innBanquet` | 2-course inn banquet | same |
| `buffs` | Banquet buffs, without stacking | — |
| `nourishment` | Nourishment and drink set to 100, and satiety | — |

## Configurable values (examples)

| Value | Default |
|---|---|
| Time limit to finish a banquet | 2 h |
| Maximum portions per batch (castle / inn) | 20 / 10 |
| Nourishment and drink on finishing | 100 |
| Satiety: reduction and duration (noble / inn) | 30%, 1 h / 30 min |
| Buff duration (noble / inn) | 4 h / 2 h |
| Cost per rank | 5 groschen |
| Cook level (noble / inn) | 10 / 3 |
| Valid drinks per course | lists in the [foods documentation](foods.md) |
