# Comidas y bebidas

> Submódulo: [`FoodModKC2MP-foods`](https://github.com/RobertoAran/FoodModKC2MP-foods) (carpeta `modules/food`)

## Por qué hacen falta comidas nuevas

El servidor ya tiene recetas para casi todas las comidas cocinables del juego base (unas 114: carnes cocinadas, secas y ahumadas, pescado, panes, quesos, embutidos, verduras, setas…). Con los objetos del juego base **no queda margen** para hacer la cocina más interesante, así que la propuesta añade **comidas y bebidas nuevas**.

## Ambientación: Bohemia, 1403

KCD2 transcurre en 1403, en la zona de Trosky y de Kuttenberg (Kutná Hora). Todas las comidas y bebidas nuevas tienen que ser **creíbles para esa época y lugar**.

## Tipos de comida nueva

1. **Platos elaborados** (guisos, sopas, empanadas…) para la cocina del día a día. Ver la [propuesta de menú](#propuesta-de-menú).
2. **Platos combinados** hechos por partes (ver [cocina](cocina.md)).

No hay un catálogo aparte de "platos de banquete": **cualquier plato que se permita** se cocina como banquete marcando una casilla (ver [versión Banquet](#versión-banquet)). En los [banquetes](banquetes.md) se sirven en cuatro tandas:

| Tanda | Plato | Notas |
|---|---|---|
| 1 | Entrante | |
| 2 | Sopa | |
| 3 | Principal | Decide el atributo del buff del banquete |
| 4 | Postre | |

El **plato principal** pertenece a una categoría, y esa categoría decide el segundo atributo del buff:

| Categoría del principal | Atributo |
|---|---|
| Carne y aves | Fuerza |
| Conejo o pescado | Agilidad |
| Verduras | Vitalidad |

*Qué platos se pueden servir en cada tanda está por decidir (ver [preguntas abiertas](banquetes.md#preguntas-abiertas)).*

## Propuesta de menú

> **Propuesta, pendiente de revisar.** Platos documentados o creíbles en la Europa central de hacia 1400, hechos con ingredientes que ya existen en el juego. Faltan el nivel y el precio base de cada uno.

Columnas: **Tanda** = en qué tanda del banquete encaja · **Categoría** = solo en principales, decide el atributo del buff (carne → fuerza, conejo o pescado → agilidad, verduras → vitalidad).

### Entrantes
| Plato | Nombre en el juego | Tipo de menú | Ingredientes | Notas |
|---|---|---|---|---|
| Huevos cocidos con mostaza | Boiled Eggs with Mustard | Lácteos | `egg`, `estragonSpice` | La mostaza era el condimento barato de la época |
| Lengua de vaca con rábano picante | Beef Tongue with Horseradish | Carnes | `cowTongue`, `horseradish`, `cream` | El rábano picante es muy de la cocina centroeuropea |
| Paté de hígado con pan | Liver Pâté on Bread | Carnes | `pigLiver`, `onion`, `bread`, `driedPepperSpice` | |
| Chucrut con cebolla | Sauerkraut with Onion | Verduras | `sauerkraut`, `onion` | El chucrut era la verdura de invierno |
| Cangrejos de río cocidos | Boiled Crayfish | Pescados | `crayfish`, `garlic` | Abundaban en los ríos de Bohemia |

### Sopas
| Plato | Nombre en el juego | Tipo de menú | Ingredientes | Notas |
|---|---|---|---|---|
| Sopa de cerveza | Beer Soup | Sopas | `beer`, `bread`, `egg`, `cream` | Desayuno típico de Bohemia, de campesinos a nobles |
| Sopa de ajo | Garlic Soup | Sopas | `garlic`, `bread`, `water` | |
| Sopa de setas | Mushroom Soup | Sopas | `boletus`, `cream`, `onion` | Los bosques bohemios daban setas en abundancia |
| Potaje de col | Cabbage Pottage | Sopas | `cabbage`, `pigMeat`, `onion` | |
| Caldo de gallina | Chicken Broth | Sopas | `chicken`, `carrot`, `parsnip`, `leek` | |

### Principales
| Plato | Nombre en el juego | Tipo de menú | Categoría | Ingredientes | Notas |
|---|---|---|---|---|---|
| Venado en salsa negra | Venison in Black Sauce | Carnes | Carne | `deerMeat`, `wine`, `bread`, `honey`, `driedPepperSpice`, `driedClovesSpice` | Salsa medieval de pan tostado, vino y especias. Plato noble: la caza era privilegio de los señores |
| Jabalí asado con verduras | Roast Boar with Vegetables | Carnes | Carne | *Plato combinado:* Jabalí asado (`boarMeat`, `garlic`, `driedPepperSpice`) + Verduras guisadas (`turnip`, `carrot`, `onion`) | Ejemplo de plato por partes |
| Pollo asado con ajo | Roast Chicken with Garlic | Carnes | Carne | `chicken`, `garlic` | |
| Cordero guisado con nabos | Lamb Stewed with Turnips | Carnes | Carne | `lambMeat`, `turnip`, `onion`, `leek` | |
| Liebre guisada en vino | Hare Stewed in Wine | Carnes | Conejo/pescado | `rabbitMeat`, `wine`, `onion`, `driedPepperSpice` | |
| Trucha a la brasa | Grilled Trout | Pescados | Conejo/pescado | `trout`, `leek`, `garlic` | En días de ayuno (viernes, Cuaresma) solo se comía pescado |
| Perca en salsa de vino | Perch in Wine Sauce | Pescados | Conejo/pescado | `perch`, `wine`, `onion` | |
| Guiso de verduras y setas | Vegetable and Mushroom Stew | Verduras | Verduras | `cabbage`, `carrot`, `parsnip`, `boletus`, `onion` | |
| Empanada de carne | Meat Pie | Panes y masas | Carne | `pigMeat`, `onion`, `egg`, *harina* | |
| Empanada de setas | Mushroom Pie | Panes y masas | Verduras | `boletus`, `lepiota`, `egg`, `cream`, *harina* | |

### Postres
| Plato | Nombre en el juego | Tipo de menú | Ingredientes | Notas |
|---|---|---|---|---|
| Manzanas asadas con miel y nueces | Baked Apples with Honey | Postres | `apple`, `honey`, `walnuts`, `driedCinnamonSpice` | |
| Peras en vino especiado | Pears in Spiced Wine | Postres | `pear`, `wine`, `honey`, `driedCinnamonSpice`, `driedClovesSpice` | Postre de banquete documentado en recetarios medievales |
| Queso fresco con miel y nueces | Curd Cheese with Honey | Postres | `curdCheese`, `honey`, `walnuts` | |
| Ciruelas cocidas con miel | Plums Stewed in Honey | Postres | `plums`, `honey` | |
| Pan de especias con miel | Honey Spice Cake | Postres | `honey`, `egg`, `driedCinnamonSpice`, `driedClovesSpice`, `driedNutmegSpice`, *harina* | Antepasado del *perník* checo; en las ciudades había panaderos especializados |

*En cursiva:* ingredientes sin ID confirmado en el juego (hay que buscarlos en la referencia de KCD:MP). Si no existen, se cambia la receta.

### Lo que NO se puede usar (no existía en 1403)

Llegó de América después de 1492: **patata, tomate, pimentón/paprika, maíz, alubias** (las comunes), **pavo, chocolate**. Tampoco había **café ni té**. El **azúcar** existía pero era carísimo y raro; se endulzaba con **miel**.

## Bebidas

En cada tanda del banquete se sirve **un plato y una bebida**. Las bebidas las hacen los maestros del **brewery**, no el cocinero.

### Castillo (banquete noble)

| Bebida | Contexto histórico | ¿Existe en el juego? |
|---|---|---|
| Vino | La bebida noble. Bohemia tenía viñedos desde Carlos IV (Praga, Mělník); un señor rico podía servir vino de Hungría o Austria. | Sí (`wine`) |
| Vino especiado | Vino con miel y especias (canela, clavo, nuez moscada). Muy de banquete: las especias eran carísimas. | **Nueva** |
| Hidromiel | Bebida tradicional de la zona. | Sí (`mead`) |
| Hidromiel especiado | Hidromiel con clavo, canela o pimienta. Versión de lujo del hidromiel. | **Nueva** |
| Cerveza | La bebía todo el mundo, nobles incluidos. | Sí (`beer`) |
| Agua de manantial *(sin alcohol)* | Se bebía más de lo que dice el mito. | Sí (`water`) |
| Leche de almendras *(sin alcohol)* | Típica de la cocina noble en días de ayuno. | **Nueva** |
| Mosto *(sin alcohol)* | Zumo de uva sin fermentar, en vendimia. | **Nueva** |

Las bebidas nuevas (vino especiado, hidromiel especiado, leche de almendras, mosto, cerveza floja, sidra/perada) serían recetas nuevas del brewery. La leche de almendras necesita *almendras* (ID sin confirmar).

### Posada (mini banquete)

| Bebida | ¿Existe en el juego? |
|---|---|
| Cerveza | Sí (`beer`) |
| Cerveza floja *(casi sin alcohol)* — la bebida diaria; se bebía casi como agua | **Nueva** |
| Hidromiel | Sí (`mead`) |
| Vino barato | Sí (`wine`) |
| Sidra / perada — vino de manzana o de pera; menos típico que el vino o la cerveza, pero existía | **Nueva** |
| Agua *(sin alcohol)* | Sí (`water`) |
| Leche *(sin alcohol)* | Sí (`milk`) |

Se descarta el aguardiente: en 1403 era cosa de boticarios, una medicina, no una bebida de mesa.

## Versión Banquet

**No son comidas diferentes.** Es el **mismo plato o bebida** de siempre, cocinado marcando la casilla **"Banquet"**, igual que ahora existe la casilla **"Master"** en la cocina del servidor:

| Casillas marcadas | Nombre en el inventario |
|---|---|
| Ninguna | Roast Chicken |
| Master | Roast Chicken (mastercooked) |
| Banquet | Roast Chicken (Banquet) |
| Master + Banquet | Roast Chicken (mastercooked) (Banquet) |

- En la cocina, **Master y Banquet se pueden marcar a la vez.**
- En el **brewery** solo existe la casilla **Banquet** (las bebidas no pueden ser mastercooked): *Wine* → *Wine (Banquet)*.
- **Solo la versión Banquet cuenta** para completar un banquete. El vino normal comprado a un mercader no vale.
- **No alimenta ni quita sed** (0). La alimentación y la bebida se ponen a 100 al terminar el banquete. Así nadie puede usarla como comida infinita.
- Las bebidas con alcohol **siguen emborrachando** con normalidad.
- Tiene un **rango de calidad del 1 al 4**, que se guarda como la calidad del objeto y **no aparece en el nombre**.
- *Por decidir:* qué platos y bebidas se pueden hacer como Banquet (ver [preguntas abiertas](banquetes.md#preguntas-abiertas)).

## Idioma

De momento los nombres de los objetos solo están **en inglés**, aunque el servidor tiene varios idiomas. Los textos irán en un archivo aparte del código para poder traducirlos en el futuro.

## Notas técnicas (API de KCD:MP)

- Los objetos nuevos se pueden crear desde el plugin con `DefineItem(name, def)` como **variantes de un objeto base** (nombre, texto, peso, precio, calidad, aspecto). Los efectos al consumirlos y el icono los heredan del objeto base (o de `model`).
- La versión Banquet sería una **variante generada automáticamente** de cada plato o bebida permitido (y, en los platos, de su versión mastercooked), igual que probablemente se hace ya con "(mastercooked)". Nadie tiene que diseñarlas a mano.
- Para que la versión Banquet no alimente y cuente para el banquete se usa `SetItemUseCheck` + `OnPlayerUseItem`: devolver `false` cancela la vida y el buff del objeto. El alcohol va aparte (`OnPlayerDrunk`), así que la borrachera se mantiene.
- *Pendiente:* cómo funciona la nueva actualización de mods autodescargables, por si hiciera falta un `.pak` con iconos o modelos propios.
