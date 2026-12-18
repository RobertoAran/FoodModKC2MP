# FoodModKC2MP: propuesta de cocina y banquetes para KCD:MP

🇬🇧 [English version](README.md)

> **Esto es una propuesta.** El objetivo es enseñar a los moderadores del servidor lo que se quiere hacer, para que decidan si les interesa. Todavía no hay código.

Mod para un servidor de rol de **[KCD:MP](https://kcd-mp.com)**, el multijugador de *Kingdom Come: Deliverance II*. Busca que **el trabajo de cocinero sea más elaborado** y que la comida tenga más peso en el rol y en la economía.

## El problema

En el servidor la cocina **apenas se usa**:

- **El menú de cocina está desorganizado:** los platos no están agrupados por tipo y cuesta encontrar las cosas.
- **La comida solo sirve para rellenar el hambre.** Las recetas son poco más que "2 de X → 1 de X cocinado".
- **No hay rol alrededor de la comida:** ni banquetes, ni motivo para contratar a un cocinero, ni diferencia entre comer en una posada y cenar en un castillo.

El servidor ya tiene recetas para casi toda la comida del juego base, así que **con los objetos existentes no hay margen** para arreglarlo.

## La propuesta

1. **Menú de cocina organizado por tipos** (carnes, pescados, panes, sopas, postres, banquete…). → [Cocina](docs/es/cocina.md)
2. **Platos combinados hechos por partes:** primero se preparan los componentes y luego se juntan en un plato completo. → [Cocina](docs/es/cocina.md)
3. **Comidas y bebidas nuevas** ambientadas en Bohemia en 1403, incluidas bebidas nuevas que haría el brewery: vino especiado, leche de almendras y mosto. → [Comidas y bebidas](docs/es/comidas.md)
4. **Mejoras en la cocina del servidor:** casilla "Banquet", rangos de calidad del 1 al 4 que elige el cocinero, máximo de raciones por tanda y acceso a los platos según el nivel. → [Cocina y brewery](docs/es/cocina.md)
5. **Banquetes:** comidas importantes de rol servidas por tandas, que al terminarlas dan alimentación completa, saciedad y un buff. → [Banquetes](docs/es/banquetes.md)
   - **Banquete noble** (castillo): entrante, sopa, principal y postre, cada uno con su bebida. Cocinero de nivel 10. Buff de +5 carisma y hasta +5 en un atributo durante 4 h.
   - **Mini banquete** (posada): principal y postre. Cocinero de nivel 3 o más. Buff de +1 carisma y hasta +2 en un atributo durante 2 h.
6. **Menú del día en la posada:** el posadero vende un menú (principal + postre + bebida) que dejan preparado los cocineros, al precio que pone el dueño. Comido dentro de la posada da +1 carisma y +1 en un atributo durante 1 h. → [Menú del día](docs/es/menu-del-dia.md)

### Qué aporta al servidor

- **Rol:** cenas en el castillo, criados sirviendo tandas, posadas con menú.
- **Trabajo en equipo:** cocineros y brewery colaboran en el mismo banquete.
- **Economía:** el coste por rango saca dinero del juego, y los ingredientes y bebidas dan trabajo a cazadores, granjeros y maestros.
- **Modular:** cada parte se activa o desactiva por separado, y todos los valores se pueden configurar. → [Módulos y configuración](docs/es/modulos.md)

## Estructura del proyecto

```
FoodModKC2MP/
├── README.md / README.es.md   ← esta propuesta
├── docs/
│   ├── es/                    ← documentación en español
│   └── en/                    ← documentación en inglés
└── modules/                   ← submódulos (cada uno es un repositorio)
    ├── core/                  ← FoodModKC2MP-core
    ├── food/                  ← FoodModKC2MP-foods
    └── banquets/              ← FoodModKC2MP-banquets
```

Para clonarlo con los submódulos:
```
git clone --recurse-submodules https://github.com/RobertoAran/FoodModKC2MP.git
```

## Qué haría falta de los admins

La API de KCD:MP **no tiene cocina, brewing ni trabajos**: todo eso es código propio del servidor. Para hacer el mod haría falta:

1. Saber si **les interesa** la idea, o qué partes sí y cuáles no.
2. Acceso a cómo funciona su **sistema de cocina y trabajos**, o que lo integren ellos con estos módulos.
3. Lo mismo con su **sistema de tiendas y NPC**, para el posadero del menú del día.
4. Información sobre la **actualización de mods autodescargables**, por si hacen falta iconos o modelos propios.

## Nota aparte

En el servidor, el arenque (`herring`) aparece en la categoría **"Jewellery"** en lugar de "Food". Puede que sea un error.

## Estado

| Parte | Estado |
|---|---|
| Diseño de banquetes | ✅ Cerrado |
| Diseño de la cocina | ✅ Cerrado (pendiente de integrarlo en el sistema del servidor) |
| Menú concreto (platos, ingredientes, niveles) | ⏳ Por diseñar |
| Código | ⏳ Esperando la respuesta de los moderadores |
