# Módulos y configuración

El mod está **dividido en módulos** que se activan o desactivan con variables en un archivo de configuración. Así los admins pueden meter solo las partes que les gusten.

- Un módulo desactivado no registra comandos, callbacks ni temporizadores.
- Si un módulo está activado pero depende de otro que está apagado, avisa en el log y **no arranca**.
- Todo el código está **en inglés**.

## Repositorios

| Repositorio | Carpeta | Contenido |
|---|---|---|
| [`FoodModKC2MP`](https://github.com/RobertoAran/FoodModKC2MP) | — | Esta documentación y los submódulos |
| [`FoodModKC2MP-core`](https://github.com/RobertoAran/FoodModKC2MP-core) | `modules/core` | Base común |
| [`FoodModKC2MP-foods`](https://github.com/RobertoAran/FoodModKC2MP-foods) | `modules/food` | Comidas y bebidas nuevas |
| [`FoodModKC2MP-banquets`](https://github.com/RobertoAran/FoodModKC2MP-banquets) | `modules/banquets` | Banquetes |
| *(cocina del servidor)* | — | La cocina es del servidor. Si se aprueba, se integraría en su código ([propuesta](cocina.md)). |

## Módulos

### core (siempre activo)
| Parte | Qué hace |
|---|---|
| Configuración | Lee el archivo donde los admins activan módulos y cambian valores |
| Arranque | Enciende solo los módulos activados y comprueba sus dependencias |
| Estado de jugador | Guarda en memoria lo que hace cada jugador (por ejemplo, en qué tanda va) |
| Desconexión | Cancela temporizadores y guarda el progreso cuando alguien sale |
| Guardado | Base de datos para sobrevivir a reinicios |
| Textos | Mensajes y nombres en un archivo aparte (inglés de momento) |

### foods
Comidas y bebidas nuevas y sus versiones *(Banquet)*. Ver [comidas](comidas.md).

### cooking *(sobre el sistema del servidor)*
| Módulo | Qué hace |
|---|---|
| `recipes` | Recetas de varios ingredientes; quita los ingredientes antes de entregar el plato |
| `cookLevel` | Lee el nivel del trabajo de cocinero o brewery |
| `quality` | Rangos 1–4 y su coste |
| `kitchens` | Zonas de castillo y posada |

### banquets
| Módulo | Qué hace | Necesita |
|---|---|---|
| `nobleBanquet` | Banquete noble de 4 tandas | `foods`, `cooking`, `buffs`, `nourishment` |
| `innBanquet` | Mini banquete de 2 tandas | los mismos |
| `buffs` | Buffs del banquete, sin acumularse | — |
| `nourishment` | Alimentación y bebida a 100, y saciedad | — |

## Valores configurables (ejemplos)

| Valor | Por defecto |
|---|---|
| Tiempo máximo para terminar un banquete | 2 h |
| Raciones máximas por tanda (castillo / posada) | 20 / 10 |
| Alimentación y bebida al terminar | 100 |
| Saciedad: reducción y duración (noble / posada) | 30 %, 1 h / 30 min |
| Duración del buff (noble / posada) | 4 h / 2 h |
| Coste por rango | 5 groschen |
| Nivel de cocinero (noble / posada) | 10 / 3 |
| Bebidas válidas de cada tanda | listas de la [documentación de comidas](comidas.md) |
