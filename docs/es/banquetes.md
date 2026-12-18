# Banquetes

> Submódulo: [`FoodModKC2MP-banquets`](https://github.com/RobertoAran/FoodModKC2MP-banquets) (carpeta `modules/banquets`)

Comidas importantes de rol: un cocinero y un maestro del brewery preparan un menú por tandas, los invitados se lo comen en orden y, al terminar, reciben un buff. Hay dos tipos.

## Resumen

| | Banquete noble | Mini banquete |
|---|---|---|
| Dónde | Zona de banquete del castillo | Dentro de una posada (obligatorio) |
| Nivel de cocinero | 10 | 3 o más |
| Tandas (plato + bebida) | Entrante → sopa → principal → postre | Principal → postre |
| Raciones máximas por tanda | 20 | 10 |
| Tiempo máximo para terminarlo | 2 h | 2 h |
| Al terminar | Alimentación y bebida a 100 | Alimentación y bebida a 100 |
| Saciedad (hambre y sed bajan un 30 % más lento) | 1 h | 30 min |
| Buff | +5 carisma, +2 a +5 en un atributo, 4 h | +1 carisma, +1 a +2 en un atributo, 2 h |

**Todos los valores son configurables** por los admins.

## Cómo funciona

1. **Se sirve por tandas.** Cada tanda es un **plato + una bebida**, ambos objetos *(Banquet)*. No hay tiempo fijo entre tandas: se sirven cuando quiera el anfitrión.
2. **El primer plato abre el banquete.** Desde ese momento hay **2 horas** para terminarlo.
3. **Orden obligatorio.** Una tanda está completa cuando el invitado ha comido el plato **y** ha bebido una bebida válida de esa tanda. No hacen falta objetos "combo": el sistema lo comprueba por dentro.
4. **El postre cierra el banquete.** El invitado recibe:
   - Alimentación y bebida a **100**.
   - **Saciedad**: durante un tiempo, la alimentación y la bebida bajan un 30 % más despacio.
   - El **buff** del banquete.

## Reglas

- Los platos y bebidas de banquete **no alimentan ni quitan sed**. Todo se pone a 100 al terminar. Así no sirven como comida infinita.
- **No cuenta** para el banquete un objeto que se come:
  - fuera de orden,
  - sin haber empezado el banquete,
  - después del tiempo máximo,
  - o **fuera de la zona** del banquete. En este caso el jugador recibe un aviso explicando por qué no cuenta.
- Las bebidas con alcohol **emborrachan** con normalidad.
- Si un invitado se desconecta, **conserva su progreso** hasta que se acabe el tiempo máximo.

## Buff

- El **carisma** es fijo. El **segundo atributo** lo decide la categoría del plato principal:

| Plato principal | Atributo |
|---|---|
| Carne y aves | Fuerza |
| Conejo o pescado | Agilidad |
| Verduras | Vitalidad |

- La cantidad del segundo atributo depende de la **media de rangos** de todos los platos y bebidas que se ha comido el invitado, **sin decimales** (por ejemplo, 3,75 → 3):

| Media de rangos | Banquete noble (4 h) | Mini banquete (2 h) |
|---|---|---|
| 1 | +5 carisma, +2 atributo | +1 carisma, +1 atributo |
| 2 | +5 carisma, +3 atributo | +1 carisma, +2 atributo |
| 3 | +5 carisma, +4 atributo | +1 carisma, +2 atributo |
| 4 | +5 carisma, +5 atributo | +1 carisma, +2 atributo |

- **No es acumulable.** Si tienes el de posada y terminas uno noble, **gana el mejor**. Repetir el mismo banquete **renueva** la duración.
- Los buffs, la saciedad y el progreso de los banquetes **se guardan** si el servidor se reinicia.

## Ejemplo

> Un noble celebra una cena en el castillo. Dos cocineros de nivel 10 preparan 20 raciones de cada plato y el brewery prepara vino y leche de almendras (Banquet). Se sirve el entrante con vino, la sopa, un asado de jabalí como principal y un postre con vino especiado. La media de rangos es 3,5 → 3. Cada invitado que termina recibe alimentación y bebida a 100, una hora de saciedad y **+5 carisma, +4 fuerza durante 4 horas**.

## Preguntas abiertas

1. **¿Qué platos se pueden cocinar como Banquet?** ¿Todos, o solo una lista?
2. **¿Qué platos van en cada tanda?** En particular, ¿qué cuenta como **entrante**? (Sopas → sopa, postres → postre y carne/pescado/verduras → principal parece natural, pero está sin decidir.)
3. **¿Qué bebidas se pueden hacer como Banquet** en el brewery?
4. **¿Los platos combinados** (hechos por partes) son obligatorios en algún plato del banquete, por ejemplo en el principal?
5. **¿Los componentes** de un plato combinado se pueden comer solos?
6. **¿Cómo marcan los admins las zonas** de banquete y de posada? (En la configuración o con un comando en el juego.)

## Riesgos técnicos

- **Buffs:** la API de KCD:MP da buffs que **ya existen** en el juego. No está documentado cómo crear un buff propio de "+5 carisma, +X atributo". Hay que revisar la lista de buffs del juego y, si no hay buffs de atributos, adaptar esta parte.
- **Saciedad:** no hay ningún buff que haga que el hambre baje más despacio. Se haría con un temporizador que devuelve el 30 % de lo que baja.
- **Sed:** no está en la API de KCD:MP, es del sistema del servidor. Habría que integrarlo con su código.
