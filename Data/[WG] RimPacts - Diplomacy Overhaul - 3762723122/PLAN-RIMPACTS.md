# Plan: RimPacts - Diplomacy Overhaul (la diplomacia por raza)

RimPacts (Workshop 3762723122, packageId `wowgag.RimPacts`, autor wowgag) ya se tradujo entero en octubre
(cinco sesiones, el 24-oct-2026; ese plan se lee con `git show 83eba6b3^:"Data/RimPacts - Diplomacy
Overhaul - 3762723122/PLAN-RIMPACTS.md"`, con la carpeta del nombre anterior). Desde entonces el mod creció mucho:
la extracción del 12-dic-2026 dejó **15.832 textos en `TODO`, unas 139.000 palabras**, casi todo diálogos y
ventanas de diplomacia de cada raza. Este plan es para traducirlo entero por partes, como pidió Angel el 13-dic:
primero lo general (diplomacia y cartas) y después las razas. Los términos van en
[GLOSARIO-RIMPACTS.md](GLOSARIO-RIMPACTS.md).

## Lo que ya está hecho

- Las 5.520 traducciones de octubre se conservaron al reextraer (83eba6b3, con la carpeta renombrada al nombre
  nuevo de Steam, «[WG] RimPacts - Diplomacy Overhaul»).
- **Los 171 textos cuyo inglés cambió ya están corregidos** (dd4ceced, 13-dic): 118 por «client state» →
  «puppet state» («estado cliente» pasó a «estado títere», decisión de Angel) y 53 reescritos contra el inglés
  nuevo. 3 textos que el mod sacó están en el `UNUSED.xml`.
- Lo que el mod tenía en octubre (tratados, guerras, estado títere, guerra mundial, mercenarios, corte,
  espionaje, comercio) está traducido. Lo nuevo es la capa por raza y unos sistemas generales nuevos.

## Cuidar también lo que ya está en español (Angel, 13-dic-2026)

No basta con traducir los `TODO`: el autor actualiza el mod seguido y **reescribe textos que ya están traducidos**.
El extractor pone el inglés nuevo en el comentario `<!-- EN: -->` pero deja el español viejo, sin marcarlo. Este
trabajo va a durar semanas, así que el mod va a cambiar mientras tanto. Por eso **cada parte empieza con este
control** (paso 0 abajo):

1. **¿Se actualizó el mod?** Mirar `timeupdated` de `3762723122` en
   `D:\SteamLibrary\steamapps\workshop\appworkshop_294100.acf` y compararlo con el de la última extracción,
   anotado en «Avance» (hoy: `1797089047`, 12-dic-2026).
2. **Si cambió:** reextraer solo este mod, desde `RimworldExtractor/`:
   `dotnet run --project RimworldExtractorLotes -c Release -- "[WG] RimPacts"`.
3. **Buscar el español viejo bajo inglés nuevo:** `python -I Herramientas/traducir.py ingles --desde <último
   commit de RimPacts>` y `python -I Herramientas/traducir.py comprobar` (las cinco comprobaciones; la 4 es esta
   y la 5 avisa si algún texto traducido pasó al `UNUSED.xml`). Cada caso se mira contra el inglés nuevo: si solo
   arregló una errata, el español queda; si cambia el sentido, se corrige.
4. **Commit aparte, antes de seguir:** «RimPacts: corregir N textos cuyo inglés cambió (actualización del
   <fecha>)». Los `TODO` nuevos que traiga la actualización se traducen en la parte de su raza; si la parte de
   esa raza ya pasó, en la parte en curso.
5. Anotar el `timeupdated` nuevo en «Avance».

**En la nube** (una sesión sin el PC, como el agente de Duet) no están Steam ni el extractor: el paso 0 no se
puede hacer ahí. La sesión de la nube traduce su parte igual (el inglés está en los comentarios `EN:` del XML),
corre `traducir.py comprobar` y anota en «Avance» que el paso 0 quedó pendiente; la próxima sesión en el PC lo
hace antes de seguir. En la nube no se commitea a `master`: se trabaja en una rama y se abre un PR.

Si un término del inglés cambia en todo el mod (como «puppet state»), se cambia también en el glosario, en el
mismo commit, y se le pregunta a Angel antes si el cambio es de nombre.

## Cifras (contadas el 13-dic-2026)

Todo está en `Keyed/6r7cqv.xml` (41.970 renglones), salvo 141 `TODO` de
`DefInjected/RimPacts.RptRaceDiplomacyDef` (la ficha de cada raza), 70 de `ThoughtDef` y 7 sueltos. El extractor
junta todos los `Keyed` del mod en un archivo, así que la raza de cada clave sale de su prefijo y del archivo
inglés de origen (en `Languages/English/Keyed/` del mod instalado: `RimPacts_RaceMilira.xml`, etc.).

**Lo general** (unas 15.000 palabras):

| Qué | Archivo inglés | Textos | Palabras |
|---|---|---|---|
| Política nacional (`Rpt_NP_`) | `RimPacts_NatPol.xml` | 338 | 3.395 |
| Tributarios, gobernadores y políticas del soberano (`Rpt_TR_`) | `RimPacts_Tributary2.xml` | 383 | 2.962 |
| Sucesos diplomáticos y promesas (`Rpt_IM_`) | `RimPacts_Impv.xml` | 182 | 2.102 |
| Lo nuevo del archivo principal (ajustes, guerra mundial, doctrinas) | `RimPacts.xml` | 76 | 1.256 |
| Las facciones del juego base: cerdiles, Imperio, tribus, forasteros, gremio (`Rpt_VN_`) | `RimPacts_RaceVanilla.xml` | 150 | 1.346 |
| Lo compartido de los archivos de razas (botones, viajes, ajustes) | `RaceNext`, `RaceLore2`, `ConfirmBg_Misc` | unos 310 | unas 2.400 |
| Sueltos: comercio, regreso de colonos, compatibilidad, confirmaciones, cartas | `TradeEx`, `Recall`, `SlCompat`, `ActConfirm_D2`, … | unos 110 | unas 1.200 |
| Pensamientos y otros defs | `DefInjected/ThoughtDef` y tres sueltos | 77 | unas 600 |

**Las razas** (unas 124.000 palabras). Cada una tiene sus ajustes (`Rpt_Set_RDG_<Raza>`), su ventana («Ver
<raza>»), sus sucesos, sus cartas, sus confirmaciones (`ConfirmBg_*`) y su ficha en `RptRaceDiplomacyDef`. El
código es lo que identifica sus claves (`Rpt_ML_`, `Rpt_NS_Ml…`, `Rpt_RL_EvNxMl…`, `Rpt_NX_OptMl…`):

| Raza | Código | Palabras | | Raza | Código | Palabras |
|---|---|---|---|---|---|---|
| Cane | CN, CN2 | 7.451 | | Orostonia | Os | 3.470 |
| Epona | N6_Ep | 6.901 | | Moyo | MY | 3.328 |
| Milira | ML | 6.517 | | Bori | BO | 3.157 |
| TTancon | N6_Tt | 5.975 | | Yuran | YR | 2.779 |
| Haeyang | N6_Hy | 5.959 | | Rabbie | RB | 2.556 |
| Admarian | N6_Ad | 5.838 | | Monolyn | MN | 2.480 |
| Ratkin | RK | 5.831 | | AOC | AO | 2.472 |
| Goblin | N6_Gb, GB | 5.686 | | Maru | MR | 2.453 |
| Roren | N6_Ro | 4.969 | | Vivi | VV2 | 2.451 |
| MoeLotl | N6_Mo, AX | 4.792 | | Mariponica | MP | 2.439 |
| Anty | AN, AB | 4.474 | | Far Easterner | FE | 2.297 |
| Legion | N6_Lg | 4.414 | | Atar | AT | 2.142 |
| Wolfein | WF | 4.374 | | Kijin | KJ | 2.030 |
| Miho | MH | 4.143 | | Mincho | MI, Mc | 1.968 |
| Passer | PS | 3.857 | | Moonjelly | MJ | 1.936 |
| | | | | Kiiro | KI | 1.911 |
| | | | | Lapin | LP | 1.805 |
| | | | | Carnarodian | KN | 1.369 |

Las cifras por raza son aproximadas (unas 400 claves cruzan dos razas o no dicen la suya); la última parte barre
los `TODO` que queden, así que nada se pierde por eso.

Un dato para elegir el orden: **ninguna de estas razas está instalada en el PC hoy**, salvo una versión de Ratkin
(NewRatkinPlus). La diplomacia de una raza solo aparece en el juego si su mod está activo.

## Decisiones de Angel

1. **Tabla y script, con la condición de octubre** («sí, solo si se traducen naturalmente, y revisa el
   resultado»): cada traducción se escribe a mano en la tabla; `traducir.py aplicar` solo la copia sobre los
   `TODO`. Que suene a español (reordenar la frase, nada de calcos, tuteo, botones cortos) y releer el XML ya
   traducido en orden, como lo lee el jugador, corrigiendo lo que suene raro junto a sus vecinos.
2. **«Puppet state» es «estado títere»** (13-dic-2026; antes «estado cliente»).
3. **Los términos con ✔ del glosario están aprobados**; «quarter» es «cuadrun».
4. **Ante un término dudoso**, buscar primero en la traducción oficial (`Herramientas/oficial/`) y en los mods de
   RML, y recién después proponer uno. Los nombres de raza de otros mods se buscan en la traducción de RML de
   ese mod, si existe.
5. **Entero, por partes, primero lo general y después las razas** (13-dic-2026).
6. **Cuidar lo ya traducido cuando el inglés cambia** (13-dic-2026): el control de arriba, al empezar cada parte.

**Por decidir (Angel):** en qué orden van las razas. Sin respuesta, se sigue el de la tabla de partes, de la
más grande a la más chica.

## Partes

Una parte por sesión, de unas 7.000 a 10.000 palabras (en octubre una sesión tradujo y releyó unas 11.000). Una
raza grande va con una chica para emparejar el tamaño.

| Parte | Qué | Palabras |
|---|---|---|
| A | Filtro por raza en `traducir.py` (abajo) y lo general 1: política nacional, tributarios, el archivo principal, los sueltos y los defs | unas 9.500 |
| B | Lo general 2: sucesos diplomáticos, las facciones del juego base y lo compartido de los archivos de razas | unas 5.900 |
| C | Cane y Carnarodian | 8.820 |
| D | Epona y Lapin | 8.706 |
| E | Milira y Moonjelly | 8.453 |
| F | TTancon y Kiiro | 7.886 |
| G | Haeyang y Mincho | 7.927 |
| H | Admarian y Kijin | 7.868 |
| I | Ratkin y Atar | 7.973 |
| J | Goblin y Far Easterner | 7.983 |
| K | Roren y Mariponica | 7.408 |
| L | MoeLotl y Vivi | 7.243 |
| M | Anty y Bori (se cruzan en el frente de las hormigas) | 7.631 |
| N | Legion y AOC | 6.886 |
| O | Wolfein y Monolyn | 6.854 |
| P | Miho, Rabbie y Maru | 9.152 |
| Q | Passer y Yuran | 6.636 |
| R | Orostonia y Moyo, los `TODO` que queden, y el cierre (etapa final) | 6.798 + lo que quede |

Son **18 sesiones**. Si Angel elige otro orden, se reparten de nuevo con la tabla de razas.

### En cada parte

0. **El control del inglés** (arriba). Si el mod cambió, eso va primero y en su commit.
1. Leer la parte del glosario que toca (y la tabla «Diplomacia por raza») y, si la raza tiene mod traducido en
   RML, sus nombres ahí.
2. `traducir.py tabla "[WG] RimPacts" --filtro "<regex de la raza>" --palabras 1500 --salida <tabla.tsv>` (en la
   carpeta temporal), de a una tanda. La regex sale del código de la tabla de razas, por ejemplo para Milira:
   `^Rpt_(ML_|[A-Za-z0-9]+_(Ev|Bg|Opt|Scen|BtnTip|Btn)?(Nx|Lx)?Ml(?=[A-Z0-9_]|$))|Milira`. Para los defs de
   raza, `--archivo RptRaceDiplomacyDef` y quedarse con las de la raza.
3. Escribir la tabla a mano con la herramienta Write, y `traducir.py aplicar`. Repetir hasta terminar la raza.
4. `traducir.py terminos` y releer el XML traducido en orden; corregir con `traducir.py corregir`, que no toca
   los fines de línea.
5. Los términos nuevos al glosario, en la tabla «Diplomacia por raza», con un subtítulo por raza.
6. `traducir.py comprobar` limpio y **un commit por parte**: «RimPacts: <razas> (N textos)», con el cuerpo que
   dice qué se tradujo. Sin push: se le pregunta a Angel.
7. Anotar en «Avance» lo hecho, el `timeupdated` revisado y los `TODO` que quedan (`traducir.py estado
   "[WG] RimPacts"`).

### Parte A: el filtro por raza

`traducir.py tabla` filtra por archivo (`--archivo`), pero todos los `Keyed` del mod están en uno solo. La parte A
empieza por agregarle `--filtro <regex>` (solo las claves que la cumplen), con su prueba en
`Herramientas/pruebas/test_traducir.py`: la prueba falla primero y después se escribe el código. Es un cambio a
`Herramientas/`, en su propio commit.

### Cierre (parte R)

- `traducir.py estado "[WG] RimPacts"` en 0, y las cinco comprobaciones limpias.
- Regenerar el índice con `LoadFoldersBuilder -build` (con el juego cerrado) y su commit.
- La prueba en el juego, que hace Angel con algunas razas activas: la ventana «Ver <raza>», los ajustes de razas
  (`Rpt_Set_RDG_`), una carta de suceso y el informe de traducción. Lo que salga se corrige con
  `traducir.py corregir`.
- Borrar este plan cuando todo esté subido; queda en git.

## Avance

- 13-dic-2026: plan armado. Mod de Steam con `timeupdated` `1797089047` (12-dic-2026), igual que la extracción.
  Quedan 15.832 `TODO` en `Keyed` y 218 en `DefInjected`. Sigue la parte A.
- 13-dic-2026 (en la nube, rama `rimpacts-parte-a`): parte A hecha, salvo el paso 0. `traducir.py tabla` tiene
  `--filtro` con su prueba. Traducidos 977 textos: política nacional (`Rpt_NP_`, 354), tributarios (`Rpt_TR_`,
  350), lo nuevo del archivo principal y los sueltos (210, elegidos por prefijo porque en la nube no está el inglés
  de origen: `Rpt_RC_`, `Rpt_SL_`, `Rpt_TX_`, `Rpt_AC_`, `Rpt_RQ_`, `Rpt_SF_`, `Rpt_Set_` que no son de razas, cartas
  sueltas, etc.; algunos son de razas, como `Rpt_RS_` y `Rpt_AC_YR_`) y todos los `DefInjected` salvo la ficha de
  cada raza (63). Términos nuevos en el glosario. El paso 0 (mirar `timeupdated` en Steam) queda para el PC.
  Quedan 14.932 `TODO` en `Keyed` y 141 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-b`, sobre la parte A): parte B hecha, salvo el paso 0. Traducidos
  617 textos: sucesos diplomáticos y políticas del estado títere (`Rpt_IM_`, 193), las facciones del juego base
  (`Rpt_VN_`, 117) y lo compartido de los archivos de razas (307: opciones y viajes `Rpt_NX_`, `Rpt_LX_`, ajustes y
  rasgos `Rpt_RD_`, pestañas `Rpt_NS_`, tres de `Rpt_RL_`). Lo compartido se eligió por nombre de clave, sin el
  código de ninguna raza; quedaron para sus razas `Rpt_RL_BgFed` (Carnarodian), los sucesos `Rpt_LX_EvLxBr…` (Bori) y
  los `Rpt_NX_HideFoundLabelNx…` con código. Los sucesos de los pielcerdiles (`Rpt_LX_EvLxPg…`) entraron aquí porque
  no tienen parte propia. Términos nuevos en el glosario.
  Quedan 14.315 `TODO` en `Keyed` y 141 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-c`, sobre la parte B): parte C hecha, salvo el paso 0. Traducidos
  890 textos de `Keyed` de Cane (`Rpt_CN_`, `Rpt_CN2_`, sucesos `Rpt_RL_EvNxCn…`, opciones y viajes con `Cn`) y de
  Carnarodian (`Rpt_KN_`, sucesos `Rpt_RL_EvKn…`, `Rpt_RL_BgFed`), y la ficha `Rpt_RD_Cane` (la de Carnarodian ya
  estaba). Términos nuevos en el glosario; *raid* quedó como «asalto», *shuttle* como «transbordador», *drop pod* como
  «cápsula de escape» y *cooldown* como «enfriamiento», como dice `GLOSARIO.md`.
  Quedan 13.425 `TODO` en `Keyed` y 139 en `DefInjected` (`RptRaceDiplomacyDef`).

- 14-dic-2026 (en la nube, rama `rimpacts-parte-d`, sobre la parte C): parte D hecha, salvo el paso 0. Traducidos
  940 textos de `Keyed` de Epona (`Rpt_N6_Ep…`, sucesos `Rpt_RL_EvNxEp…` y opciones con `Ep`) y de Lapin
  (`Rpt_LP_`, sucesos y opciones con `Lp`), y las fichas `Rpt_RD_Epona` y `Rpt_RD_Lapin`. Términos nuevos en el
  glosario; *gravship* quedó como «gravinave», como dice `GLOSARIO.md`. Los `{0}` de facción en frases sobre la
  herencia se reescribieron para no darles género.
  Quedan 12.485 `TODO` en `Keyed` y 135 en `DefInjected` (`RptRaceDiplomacyDef`).

- 14-dic-2026 (en la nube, rama `rimpacts-parte-e`, sobre la parte D): parte E hecha, salvo el paso 0. Traducidos
  1.011 textos de `Keyed` de Milira (`Rpt_ML_`, `Rpt_NS_Ml…`, sucesos `Rpt_RL_EvNxMl…`, `Rpt_LX_EvLxMl…`) y de
  Moonjelly (`Rpt_MJ_`, sucesos y opciones con `Mj`), y las fichas `Rpt_RD_Milira` y `Rpt_RD_Moonjelly`. Los nombres
  de los mods Milira y Moonjelly (facciones, objetos, rangos) quedan en inglés, como dice el glosario.
  Quedan 11.474 `TODO` en `Keyed` y 131 en `DefInjected` (`RptRaceDiplomacyDef`).

- 14-dic-2026 (en la nube, rama `rimpacts-parte-f`, sobre la parte E): parte F hecha, salvo el paso 0. Traducidos
  856 textos de `Keyed` de TTancon (`Rpt_N6_Tt…`, sucesos `Rpt_RL_EvNxTt…` y opciones con `Tt`) y de Kiiro (`Rpt_KI_`,
  sucesos `Rpt_LX_EvLxKi…`), y las fichas `Rpt_RD_TTanconFamily` y `Rpt_RD_TTanconPurged`. *Turf* y *zone* son el
  mismo «territorio»; *action leader* y *capo* son el mismo «capo». Se corrigió «lugar de aislamiento de los Kiiro»
  por «lugar de retiro Kiiro» en `Rpt_Set_RDG_Milira_Sum` (parte E), como en el resto.
  Quedan 10.618 `TODO` en `Keyed` y 127 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-g`, sobre la parte F): parte G hecha, salvo el paso 0. Traducidos
  789 textos de `Keyed` de Haeyang (`Rpt_N6_Hy…`, sucesos y opciones con `Hy`) y de Mincho (`Rpt_MI_`, sucesos con
  `Mi`/`Mc`), y las fichas `Rpt_RD_Haeyang`, `Rpt_RD_HaeyangFleet` y `Rpt_RD_HaeyangCivil`. `Rpt_MP_LineWithHy` y
  `Rpt_MP_NoHy` quedan para la parte K (Mariponica). Los nombres de objetos de Haeyang quedan en inglés.
  Quedan 9.829 `TODO` en `Keyed` y 121 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-h`, sobre la parte G): parte H hecha, salvo el paso 0. Traducidos
  987 textos de `Keyed` de Admarian (`Rpt_N6_Ad…`, sucesos y opciones con `Ad`, el escenario `Rpt_RD_ScenAdmarian`) y
  de Kijin (`Rpt_KJ_`, sucesos y opciones con `Kj`), y las fichas `Rpt_RD_Admarian` y `Rpt_RD_Kijin`. Los nombres de
  las facciones Admarian (*Araman Empire*, *Tributary States…*, *…Rebels*) quedan en inglés.
  Quedan 8.842 `TODO` en `Keyed` y 117 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-i`, sobre la parte H): parte I hecha, salvo el paso 0. Traducidos
  1.100 textos de `Keyed` de Ratkin (`Rpt_RK_`, `Rpt_N6_Rk…`, sucesos y opciones con `Rk`, el fin de la guerra civil,
  la Asamblea Nacional del Asentamiento Arenoso) y de Atar (`Rpt_AT_`, sucesos y opciones con `At`, el escenario
  `Rpt_RD_ScenAtar`), y las fichas `Rpt_RD_AtarScenario`, `Rpt_RD_RatkinCommune`, `Rpt_RD_RatkinPMC`,
  `Rpt_RD_RatkinSandy`, `Rpt_RD_RatkinJerboa` y `Rpt_RD_RatkinRkdu`. `Rpt_N6_LgcRk…` queda para la parte N (Legion),
  `Rpt_N6_RoRk…` para la K (Roren), y `Rpt_MH_BrRejoinAt`, `Rpt_NX_NeedSpyAt` y `Rpt_YR_OracleDoneAt` para la P, la R
  y la Q. *Helios Fortress* y *Oberonia Aurea* quedan en inglés, como en la versión anterior.
  Quedan 7.742 `TODO` en `Keyed` y 105 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-j`, sobre la parte I): parte J hecha, salvo el paso 0. Traducidos
  927 textos de `Keyed` de Goblin (`Rpt_N6_Gb…`, `Rpt_GB_`, sucesos y opciones con `Gb`, el escenario
  `Rpt_RD_ScenGoblin`) y de Far Easterner (`Rpt_FE_`, sucesos y opciones con `Fe`), y las fichas
  `Rpt_RD_GoblinSavageTribe`, `Rpt_RD_GoblinSavageMedieval`, `Rpt_RD_GoblinCivilTribe`, `Rpt_RD_GoblinCivilMedieval`
  y `Rpt_RD_GoblinScenario`. El ritual *Ignite goblin beacon* queda en inglés, como los demás rituales de mods.
  Quedan 6.815 `TODO` en `Keyed` y 95 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-k`, sobre la parte J): parte K hecha, salvo el paso 0. Traducidos
  863 textos de `Keyed` de Roren (`Rpt_N6_Ro…`, sucesos y opciones con `Ro`, el escenario de la vanguardia) y de
  Mariponica (`Rpt_MP_`, sucesos y opciones con `Mp`), y las fichas `Rpt_RD_Roren` y `Rpt_RD_MariponicaCustodios`.
  Las claves que mezclan Legion y Mariponica (`Rpt_N6_LgcRkMp`, `Rpt_N6_LgcScMpHand`, `Rpt_RL_EvNxLgMpDemand…`,
  `Rpt_NX_OptLgMp…`) quedan para la parte N. *Encomienda*, *Custodios* y *Magna Group* quedan como nombres.
  Quedan 5.952 `TODO` en `Keyed` y 91 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-l`, sobre la parte K): parte L hecha, salvo el paso 0. Traducidos
  767 textos de `Keyed` de MoeLotl (`Rpt_AX_`, `Rpt_N6_Mo…`, sucesos y opciones con `Mo`) y de Vivi (`Rpt_VV2_`,
  `Rpt_NS_Vv…`, sucesos con `Vv`, los escenarios `Rpt_RD_ScenVivi…`), y las fichas `Rpt_RD_MoeLotl` y `Rpt_RD_Vivi`.
  `Rpt_LX_EvLxMo…` es de Monolyn, no de MoeLotl, y queda para la parte O. Las variantes de carta de escenario
  (`scenarioLetterVariants`) siguen pendientes para la parte R.
  Quedan 5.185 `TODO` en `Keyed` y 87 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-m`, sobre la parte L): parte M hecha, salvo el paso 0. Traducidos
  957 textos de `Keyed` de Anty (`Rpt_AN_`, `Rpt_RL_EvNxAn…`, `Rpt_NX_OptAn…`, `Rpt_Set_RDG_Anty`), de la guerra
  Anty y Bori (`Rpt_AB_`) y de Bori (`Rpt_BO_`, `Rpt_LX_EvLxBo…`, `Rpt_LX_EvLxBr…`), y las fichas `Rpt_RD_Anty` y
  `Rpt_RD_BoriWisteriaScenario`. `Rpt_MH_Br…` es de Miho y queda para la parte P. *settler* va como «colonizador»
  y *outpost* como «puesto de avanzada», según el glosario.
  Quedan 4.228 `TODO` en `Keyed` y 83 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-n`, sobre la parte M): parte N hecha, salvo el paso 0. Traducidos
  802 textos de `Keyed` de Legion (`Rpt_N6_Lgc…`, `Rpt_RL_EvNxLg…`, `Rpt_NX_OptLg…`, `Rpt_RD_ScenLegion…`) y de AOC
  (`Rpt_AO_`, `Rpt_RL_EvNxAo…`, `Rpt_NX_OptAo…`, `Rpt_Set_RDG_AOC…`), y las fichas `Rpt_RD_Legion` y `Rpt_RD_AOC`.
  `Rpt_RD_Legion.scenarioLetterVariants` queda para la parte R. Según el glosario: *casus belli* queda igual,
  *contract* va como «contrato», *suppressed* como «suprimido» y *permanently hostile* como «hostil para siempre».
  Quedan 3.426 `TODO` en `Keyed` y 79 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-o`, sobre la parte N): parte O hecha, salvo el paso 0. Traducidos
  754 textos de `Keyed` de Wolfein (`Rpt_WF_`, `Rpt_RL_EvNxWf…`, `Rpt_NX_OptWf…`, `Rpt_LX_EvLxWf…`, `Rpt_RD_ScenWolfein…`)
  y de Monolyn (`Rpt_MN_`, `Rpt_LX_EvLxMo…`), y la ficha `Rpt_RD_Wolfein`. Según el glosario: *peace talks* va como
  «diálogos de paz», *specialty goods* como «bienes de especialidad» y *supply disruption* como «sabotaje de
  suministros».
  Quedan 2.672 `TODO` en `Keyed` y 77 en `DefInjected` (`RptRaceDiplomacyDef`).
- 14-dic-2026 (en la nube, rama `rimpacts-parte-p`, sobre la parte O): parte P hecha, salvo el paso 0. Traducidos
  1.045 textos de `Keyed` de Miho (`Rpt_MH_`, incluido `Rpt_MH_Br…`, `Rpt_LX_EvLxMh…`, `Rpt_LX_MihoUniform`), de Rabbie
  (`Rpt_RB_`, `Rpt_NS_Rb…`, `Rpt_RL_EvNxRb…`, `Rpt_NX_TripBackNxRb…`, `Rpt_RD_ScenRabbie…`, `Rpt_Set_RDG_Rabbie…`) y de
  Maru (`Rpt_MR_`, `Rpt_NS_Mr…`, `Rpt_RL_EvNxMr…`, `Rpt_NX_TripBackNxMr…`, `Rpt_RD_ScenMaru…`, `Rpt_Set_RDG_Maru…`), y las
  fichas `Rpt_RD_Rabbie`, `Rpt_RD_Maru`, `Rpt_RD_MihoSrcMilitary`, `Rpt_RD_MihoFuri`, `Rpt_RD_MihoThirdEmpire` y
  `Rpt_RD_MihoTemple`. Según el glosario: *trade caravan* va como «caravana mercante», *regular delivery* como «entrega
  regular» y *landing* como «desembarco»; *tile* va como «celda».
  Quedan 1.627 `TODO` en `Keyed` y 65 en `DefInjected` (`RptRaceDiplomacyDef`).
- Parte Q (Passer y Yuran): hecha. 888 textos: 882 de `Keyed` de Passer (`Rpt_PS_`, `Rpt_RL_EvNxPs…`,
  `Rpt_NX_OptPs…`, `Rpt_Set_RDG_Passer…`) y de Yuran (`Rpt_YR_`, `Rpt_LX_EvLxYr…`, `Rpt_LX_YuranOffering`,
  `Rpt_RD_ScenYuranSnakeLabel`), y las fichas `Rpt_RD_Passer` y `Rpt_RD_YuranSnakeScenario`. El glosario suma 16 filas
  (cargos, rangos y estados de Fukurou Express; etapas, títulos y miko de los Yuran; BlackSnake).
  Quedan 745 `TODO` en `Keyed` y 59 en `DefInjected` (`RptRaceDiplomacyDef`).
- Parte R (Orostonia, Moyo, restos y cierre): hecha. 761 textos: 745 de `Keyed` de Orostonia (`Rpt_NX_Os…`,
  `Rpt_RL_EvNxOs…`, `Rpt_LX_EvLxOs…`, `Rpt_RD_ScenOrostonian…`, `Rpt_RD_OsScenText`, `Rpt_Set_RDG_Orostonian…`), de Moyo
  (`Rpt_MY_`, `Rpt_RL_EvNxMy…`, `Rpt_NX_OptMy…`, `Rpt_Set_RDG_Moyo…`) y sueltos (`Rpt_RA_Bg_EnlightenSchool`,
  `Rpt_LX_…Megacorp`, `Rpt_N6_…`), y 16 de las fichas `Rpt_RD_FarEasterner` (acciones 1 y 2), `Rpt_RD_OberoniaViolacea`,
  `Rpt_RD_Orostonian`, `Rpt_RD_Moyo`, `Rpt_RD_TribeNeanderthal`, `Rpt_RD_OutlanderRough` y `Rpt_RD_TradersGuild`. El
  glosario suma 19 filas (Faro, niveles, rescates, Cártel y flota abisal de los Moyo; apoyo, rangos, elecciones y
  entregas de Orostonia; términos de juego como «pp» y «bloques»). Se corrigieron 4 textos viejos de los Anty que
  decían «combustible químico» en vez de «quimbustible».
  Quedan 0 `TODO` en `Keyed` y 43 en `DefInjected`: son todos `scenarioLetterVariants` (incluidos los de
  `Rpt_RD_Legion`), campos que guardan una clave de `Keyed` y se dejan en `TODO` a propósito, como en el punto 5 de
  PLAN-AOBAKUMA.md. El juego lee la clave y busca el texto en `Keyed`, que ya está traducido.

## Próxima sesión

La traducción está completa (partes A a R). En el PC queda: el paso 0 si el mod de Steam cambió, probar el mod en
el juego y subirlo al Workshop. Los términos marcados «propuesta» en el glosario se pueden revisar en esa prueba.
