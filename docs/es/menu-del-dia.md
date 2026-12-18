# Menú del día (posada)

Una comida sencilla que **el posadero vende directamente**, sin que haga falta un cocinero conectado. Es como un mini banquete, pero más ligero.

## Cómo funciona

```
Cocinero / brewery  ──deja los platos y bebidas──►  Posadero (NPC)  ◄── el dueño pone el menú y el precio
                                                          │
                                         un jugador compra el menú del día
                                                          ▼
                              recibe todo de una vez: principal + postre + bebida
                                                          ▼
                                     se lo come dentro de la posada
                                                          ▼
                              +1 carisma, +1 atributo del principal (1 h)
```

1. El **dueño de la posada** (un jugador) elige el **menú del día** y su **precio**.
2. Los cocineros y el brewery **dejan al posadero** los platos y bebidas del menú, y él los **guarda**.
3. Un jugador **compra el menú** al posadero y recibe **las tres cosas de una vez**: principal, postre y bebida.
4. El **dinero va al dueño** de la posada.

## Reglas

| | Menú del día |
|---|---|
| Qué lleva | Principal + postre + bebida |
| Tipo de platos | **Normales** (no hace falta la casilla Banquet) |
| Alimenta | **Sí**, lo que alimente cada plato de forma normal |
| Saciedad | **1 h** (hambre y sed bajan un 30 % más despacio) |
| Buff | **+1 carisma, +1 en el atributo del principal**, 1 h (fijo, no depende del rango) |
| Dónde hay que comerlo | **Dentro de la posada** |
| Precio | Lo decide el dueño de la posada |
| Dinero | Para el dueño de la posada |

- Para el buff y la saciedad hay que **comerse las tres cosas** (principal, postre y bebida) dentro de la posada.
- **Se puede guardar** y comerlo más tarde. Pero **solo da el buff** si se come **dentro de la posada** y **sigue siendo el menú del día**. Si el dueño cambia el menú, los menús comprados antes ya no dan el buff (siguen alimentando).
- El atributo depende del principal, como en los banquetes: carne y aves → fuerza; conejo o pescado → agilidad; verduras → vitalidad.
- **No es acumulable** con los buffs de banquete: **gana el mejor**. El mini banquete (+1 carisma, +2 atributo, 2 h) y el banquete noble son mejores.

## Dificultad técnica

- **El posadero que guarda y vende la comida depende del sistema de tiendas y NPC del servidor.** La API de KCD:MP no trae tiendas con dueño ni NPC que guarden objetos de los jugadores: eso es código propio del servidor, igual que la cocina. Habría que saber cómo funcionan sus tiendas para que el posadero pueda:
  - recibir y guardar los platos y bebidas que dejan los cocineros,
  - venderlos juntos como un solo "menú" al precio que pone el dueño,
  - y darle el dinero al dueño.
- **Saber que un plato viene del menú del día.** Como los platos son normales, un jugador podría cocinarlos él mismo y comérselos en la posada. Para evitarlo, el posadero entregaría los platos como **objetos etiquetados** (`GivePlayerTaggedItem`) con una etiqueta del menú actual. Al comerlos, `OnPlayerUseItem` recibe esa etiqueta: si coincide con el menú del día y el jugador está en la posada, cuenta para el buff. Al cambiar el menú, la etiqueta cambia y los antiguos dejan de contar.

## Preguntas abiertas

1. ¿El menú del día puede tener **varias opciones** (por ejemplo, uno de carne y otro de pescado) o solo una?
