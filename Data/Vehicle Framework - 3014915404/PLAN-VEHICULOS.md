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

1. **Nombres de los vehículos: aprobado por Angel el 13-dic** (parte B), tal como está abajo. Pidió una propuesta «estilo vanilla». Regla, la
   misma de las armas: el apodo se traduce, en minúscula y sin comillas, como «turbonada»; lo que es nombre propio
   (de persona, de pueblo o en otro idioma) queda igual, con mayúscula, como «Kord». La descripción dice qué es:
   «El mechero es un tanque ligero básico…». El plano de construcción lleva el mismo nombre.

   | Inglés | Qué es | Propuesta |
   |---|---|---|
   | Bang Bus | bus de pasajeros (nivel 1) | autobús |
   | Bunsen | tanque ligero lanzallamas | mechero |
   | Dinghy | lancha a motor básica | bote |
   | Dirtbike | moto todoterreno | moto de cross |
   | Frog | cápsula de transporte reutilizable | rana |
   | Highwayman | vehículo de combate de infantería | salteador |
   | Mule | transporte de carga | mula |
   | Prowler | todoterreno de exploración | merodeador |
   | Roadkill | tanque mediano | arrollador |
   | Scytheman | lanzacohetes hecho con un vehículo agrícola | segador |
   | Toad | cápsula de asalto con mortero | sapo |
   | Traveller | auto de carretera | viajero |
   | Bulldog | tanque de batalla (nivel 2) | buldog |
   | Charley | motocicleta | Charley |
   | Mosquito | helicóptero | mosquito |
   | Roadrunner | camión de carga | correcaminos |
   | Smuggler | avión de transporte | contrabandista |
   | Snatcher | furgoneta de pasajeros | secuestrador |
   | Tango | transporte blindado de personal | Tango |
   | Trawler | barco | pesquero |
   | Wagon | auto todo uso | camioneta |
   | Warbird | avión de caza | ave de guerra |
   | Wisent | camión militar | bisonte |

   Tier 3 (parte D), con la misma regla: Badger «tejón», Big Rig «tráiler», Burya «Burya», Cherokee «Cherokee»,
   Goliath «Goliat», Hermano «Hermano», Lightning «relámpago», Louie «Louie», Marshal «mariscal», Nomad «nómada»,
   Paladin «paladín», Springbok «springbok», Udar «Udar».

## Estado

- [x] A. Vehicle Framework (13-dic): 716 textos, plan y glosario. Los 8 `Keyed` cuyo inglés es su propia clave
      (`Transport`, `Hybrid`…) se aplicaron con `--claves`; `Hybrid` va «híbrido», igual que la oficial, que usa esa clave
- [x] B y C. VVE entero (13-dic), en una sesión: 923 textos. Nombres de vehículos como en la decisión 1; términos
      nuevos en el glosario
- [x] D. VVE - Tier 3 (13-dic): 504 textos (262 ingleses distintos). Los restos, como los ya traducidos en VFE - Props
      and Decor; términos nuevos en el glosario, sección «Tier 3»
- [ ] E. Índice, subida y prueba en el juego

## Próxima sesión (13-dic-2026, después de la parte D)

**Objetivo:** parte E: regenerar el índice (`LoadFoldersBuilder -build`), preguntarle a Angel si se sube, y después que
lo pruebe en el juego (lista en «Partes»). Con los tres subidos, este plan se borra.

**Estado:** Vehicle Framework (9bd1830d), VVE (09906b55) y Tier 3 commiteados en RML master, sin push.

**Cómo, lo que sirvió en la parte B:** la tabla con `--palabras 99999` (tarda segundos); agruparla por inglés (497
distintos de 923 en VVE) y escribir cada inglés una vez en un `.txt` `número<TAB>texto`, con el `\n` tal cual y el XML
escapado (`&lt;color…&gt;`); las reglas de gramática sin su prefijo, que el script le pone. Llenar la tabla por el
inglés y después corregir a mano por clave lo que cambia de género (`ImpactDamage_High` «alto» contra
`Acceleration_High` «alta»). Las descripciones de los vehículos terminan con la tripulación y el combustible, en el
formato del glosario.

**Trampas vistas:** `aplicar` avisa los marcadores que faltan en las reglas de memes (`[deity0_possessive]`,
`[founder_pronoun]`): es el español, que no los necesita. Los avisos de términos de «land» (tierra), «off-road»
(todoterreno) y «launch» (lanzar) no son de vehículos aéreos: están bien.
