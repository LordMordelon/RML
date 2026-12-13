# Plan: Vehicle Framework y los vehículos de Oskar

Angel pidió el 13-dic-2026 traducir Vehicle Framework, el mod más pedido desde la ventana del juego (cuatro
personas), y con él los mods de vehículos de Oskar Potocki que tiene instalados. Los tres se extrajeron ese día y
quedaron sin commitear hasta tener su traducción. **Este plan se borra cuando los tres estén subidos** (queda en git).

| Mod | Carpeta | Textos | Palabras |
|---|---|---|---|
| Vehicle Framework (Smash Phil) | `Data/Vehicle Framework - 3014915404/` | 716 | 3.236 |
| Vanilla Vehicles Expanded | `Data/!Oskar Potocki/Vanilla Vehicles Expanded - 3014906877/` | 923 | 9.957 |
| Vanilla Vehicles Expanded - Tier 3 | `Data/!Oskar Potocki/Vanilla Vehicles Expanded - Tier 3 - 3047892432/` | 504 | 5.195 |

VVE - Upgrades (3302208420) también lo pidió una persona, pero no está instalado: para sumarlo, Angel tiene que
suscribirse y se extrae igual que los otros.

## Glosario

Uno solo para los tres: [GLOSARIO-VEHICULOS.md](GLOSARIO-VEHICULOS.md), en esta carpeta, porque los dos de Oskar
usan los términos del framework. Por encima manda la traducción oficial y después [RML/GLOSARIO.md](../../GLOSARIO.md).
Un término nuevo de VVE o de Tier 3 se suma ahí, en el commit del mod.

## Partes (una sesión cada una)

- **A. Vehicle Framework** (3.236 palabras): plan, glosario y el mod entero. Un commit.
- **B. Vanilla Vehicles Expanded, primera mitad** (~5.000 palabras): los `DefInjected` (vehículos, piezas,
  investigaciones, rasgos de conducción).
- **C. Vanilla Vehicles Expanded, segunda mitad** y commit del mod: el `Keyed` y lo que falte.
- **D. Vanilla Vehicles Expanded - Tier 3** (5.195 palabras). Un commit.
- **E. Cerrar:** regenerar el índice, subir (preguntarle a Angel) y que Angel lo pruebe en el juego: manejar un
  vehículo, formar una caravana con vehículos, el menú de ajustes y la pestaña de mejoras.

Si una sesión rinde más, se adelanta la parte siguiente. Las partes B y C pueden ir juntas si alcanza.

## Cómo

1. `python -I Herramientas/traducir.py tabla <id> --palabras 99999 --salida <tabla.tsv>` (en la carpeta temporal).
2. Juntar los textos con el mismo inglés y escribir cada uno a mano, con este glosario y la oficial abiertos
   (`Herramientas/oficial/`).
3. `aplicar`, `revisar` y `terminos`; las cinco comprobaciones tienen que salir limpias o con cada línea explicada.
4. Un commit por mod, con el cuerpo que lista lo traducido; el glosario va en el mismo commit.

## Reglas propias de estos mods

- **El menú de ajustes y las herramientas de desarrollo** (`VF_DevMode_*`, `ST_*` del animador) se traducen igual:
  salen en la pantalla de opciones del mod. Los nombres internos que el código muestra tal cual (`VehicleDefs`,
  `PathCost`, `UpgradeTree`, `VehiclePawn`) quedan en inglés dentro del texto.
- **Los patrones de pintura** (`Tiger`, `Woodland`, `Digital`…) se traducen: son nombres comunes.
- `VF_VehicleIsTakingOff.type` («Bool») y los demás `type` de los parámetros de animación son nombres de tipo: van
  iguales al inglés, como los nombres internos de shaders.
- En el mod, `VF_JobLimitations` está dos veces con distinto inglés; el juego usa el de 1.7 («Max Workers per Job»).

## Decisiones para Angel

1. **Nombres de los vehículos de VVE** (los modelos, como «Bunsen», «Roadkill», «Scytheman»): propuesta, **dejarlos
   en inglés**, como los nombres propios de armas en Expedition («Hellfire», «Sabre»), y traducir lo demás («camioneta
   Bunsen»). Si prefieres traducirlos, como se hizo con «turbonada», se decide en la parte B, antes de traducir VVE.

## Estado

- [x] A. Vehicle Framework (13-dic): 716 textos, plan y glosario. Los 8 `Keyed` cuyo inglés es su propia clave
      (`Transport`, `Hybrid`…) se aplicaron con `--claves`; `Hybrid` va «híbrido», igual que la oficial, que usa esa clave
- [ ] B. VVE, primera mitad
- [ ] C. VVE, segunda mitad
- [ ] D. VVE - Tier 3
- [ ] E. Índice, subida y prueba en el juego
