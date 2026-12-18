# Cocina y brewery

> **Esta parte se integraría en el sistema de cocina que ya tiene el servidor.** La API de KCD:MP no tiene cocina, brewing ni trabajos: el sistema actual (trabajos de cocinero y brewery, ~114 recetas e interfaz) es código propio del servidor. Aquí se describe **lo que se propone añadir**. Si los admins aprueban la idea, se haría sobre su código.

## Menú organizado por tipos

Ahora el menú de cocina está desorganizado. La propuesta es **agruparlo por tipos**, por ejemplo:

| Tipo | Ejemplos |
|---|---|
| Carnes | Asados, carnes secas y ahumadas |
| Pescados | Trucha, perca, arenque, cangrejo |
| Panes y masas | Pan, kolach, empanadas |
| Sopas y guisos | |
| Verduras y setas | |
| Lácteos y embutidos | Quesos, salchichas |
| Postres | |
| Preparaciones | Componentes para platos combinados (ver abajo) |

Las versiones Banquet no son un tipo aparte: se hacen desde el plato normal marcando la casilla.

*Los tipos definitivos se decidirán al diseñar el menú.*

## Platos combinados hechos por partes

Un plato completo **no se cocina de golpe**: primero se preparan sus **componentes** y luego se **juntan**. Por ejemplo:

```
jabalí + ajo + especias  →  Jabalí asado          (componente)
nabo + zanahoria + cebolla →  Verduras guisadas   (componente)
Jabalí asado + Verduras guisadas  →  Plato de jabalí con verduras  (plato combinado)
```

- Da más trabajo y más rol al cocinero, y permite que **varios cocineros** se repartan las partes en un banquete.
- Los componentes también pueden usarse en varios platos distintos.
- *Por diseñar:* qué platos son combinados, de cuántas partes, y si los componentes se pueden comer solos.

## Nivel del trabajo

- Un **cocinero de nivel N** solo puede hacer platos de **nivel N o inferior**.
- Lo mismo para el **brewery** con las bebidas.
- Banquete noble: cocinero de **nivel 10**. Mini banquete de posada: **nivel 3 o más**.
- Cocinar para banquetes **no da experiencia adicional**.

## Casilla "Banquet" y rango

En la interfaz de cocina y en la del brewery se añade una **casilla "Banquet"**. En la cocina va junto a la casilla **"Master"** que ya existe, y se pueden marcar **las dos a la vez**: el plato sale como *(mastercooked) (Banquet)*. En el brewery no hay Master: las bebidas no pueden ser mastercooked. Al marcar Banquet aparece un **selector de rango** con botones **+ / −**:

```
[✔] Banquet     Rank:  [ - ]  3  [ + ]     Price: base + 15 gr
```

- El cocinero o el brewery **elige el rango**, desde 1 hasta el máximo de ese plato o bebida.
- **Rango máximo = nivel del plato ÷ 2**, redondeando hacia abajo, con tope 4:

| Nivel del plato/bebida | 1–3 | 4–5 | 6–7 | 8–10 |
|---|---|---|---|---|
| Rango máximo | 1 | 2 | 3 | 4 |

- **Coste:** precio base del plato + **5 groschen por rango**. Lo paga quien cocina, al cocinar.
- Ese dinero **desaparece** del juego: sirve para sacar dinero de la economía.
- El rango se guarda como **calidad del objeto** (1–4) y no aparece en el nombre.

## Tiempo y raciones

- Los platos y bebidas de banquete tardan **lo mismo que el plato normal**: no hay tiempos especiales.
- Máximo por tanda: **10 raciones en posada**, **20 en castillo**.

## Cocinas y zonas

- Las cocinas y las estaciones del brewery son **objetos que ya existen en el mapa**. Se usan esos, no se crean nuevos.
- Los admins **delimitan** la zona del banquete noble (castillo) y la zona de cada posada. Los platos de banquete se cocinan allí y **solo se pueden comer allí**.
- *Pendiente:* cómo delimitan los admins esas zonas (en la configuración o con un comando en el juego).

## Para más adelante

- Minijuegos de cocina. De momento solo hay tiempo de espera.
