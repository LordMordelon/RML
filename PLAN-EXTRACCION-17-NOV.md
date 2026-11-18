# Plan: la extracción completa del 17-nov-2026

Angel corrió una extracción completa de RML el 17-nov-2026. Dejó sin commitear cambios en unos 60 mods: textos
nuevos en `TODO`, inglés que cambió bajo traducciones viejas y claves que pasaron al `UNUSED.xml`. Este plan
ordena el trabajo para que lo pueda seguir cualquier sesión. **Se borra cuando todo esté hecho** (queda en git).

**Aprobado por Angel el 17-nov-2026:** todo, con los Alpha al final; SimpleBabyCarry se recupera copiando el
español viejo donde el inglés es idéntico; la carpeta vacía de Alpha Mechs: Re-Examined se borra. Pidió además
tomarse el tiempo necesario, sin el tope de costo en esta tarea.

## Reglas de este trabajo

- Un commit por mod, con el cuerpo que lista cada arreglo. Nada de push sin preguntar.
- Antes de cada commit: `python -I Herramientas/traducir.py comprobar` limpio para ese mod (o con cada línea
  explicada).
- Traducir con tabla (`traducir.py tabla` → escribir a mano → `aplicar`), con el glosario del mod y la
  traducción oficial abiertos. Nada generado en masa.
- **Glosarios:** un término nuevo va al glosario de la carpeta de su mod en el mismo commit. Si el mod no tiene
  glosario y salen términos propios, se crea `GLOSARIO-<MOD>.md` en su carpeta. Lo general va a `GLOSARIO.md`.
- Al terminar cada mod, se marca acá con ✅ y el hash del commit.

## Paso 0: arreglos de la extracción (antes de traducir)

Cosas que la extracción dejó mal y que no son traducción:

1. **Archivos de `Patches/` con otro nombre** (pasa con la corrida completa, ver la memoria
   «Nombre de Patches cambia»). Si el contenido traducido es el mismo, se vuelve al nombre que tiene en git:
   - DMS II: `ncvt73.xml` → `v12z9b.xml`
   - DMS AncientCorps: `xyble9.xml` → `fiwktu.xml`
   - The Generic Ammo Experience: `ax78pc.xml` contra `h6sjpg.xml` y `vpro8h.xml` (borrados): revisar si se
     juntaron en uno o si se perdió algo.
2. **Listas de reglas corridas en DMS II** (`DMS_CourtMartialLetters`): el mod metió reglas nuevas en el medio y
   las traducciones quedaron en el lugar equivocado (la regla 19 dice en inglés `betrayHeldLetterText` y en
   español `acquitDeviant…`). Se reordenan a mano por el nombre de cada regla y las nuevas quedan en `TODO`.
3. **SimpleBabyCarry: el autor cambió el prefijo de las claves** de `SCB.` a `SBC.`, y las 166 traducciones
   pasaron al `UNUSED.xml`. Se recuperan las que tienen el inglés igual, copiando la traducción vieja tal cual
   (con tabla y `aplicar`, comparando el inglés de antes y de ahora); las que cambiaron se traducen de nuevo.
4. **Otros textos que pasaron al `UNUSED.xml`** (comprobación 5): ver en cada uno si el mod sacó la clave
   (queda así) o si la renombró (se recupera como en el punto 3).
   Better Architect Menu (6), Atmosphere Overhaul (3), Bulk Load For Transporters (3),
   Custom Weapons Expanded (5), Customize Weapon (3), RimPacts (3), Space Services (1).
5. **DMS MobileDragoon**: el mod cambió su parche de Combat Extended y 3 textos («misil», «cohete») volvieron a
   `TODO`. Se reponen.
6. **Atmosphere Overhaul**: 3 textos pasaron de `&quot;` a `"`. Es el mismo texto para el juego; queda así.
7. **Alpha Mechs: Re-Examined** quedó como carpeta sin nada que traducir (solo el yaml). Se borra, para que no
   sume una carpeta vacía a RML (aprobado).

**Paso 0 hecho (17-nov):** Patches de DMS II y AncientCorps con su nombre de git; Generic Ammo juntó sus dos
archivos en `ax78pc.xml` con 244 textos nuevos (queda así); reglas del consejo de guerra en su lugar; SimpleBabyCarry
recuperado; los demás textos que pasaron al UNUSED los sacó el mod (no hay clave nueva con ese inglés), quedan ahí;
Alpha Mechs: Re-Examined borrado (sin commitear: se va con el índice al final).

## Paso 1: inglés que cambió bajo una traducción vieja (comprobación 4)

El extractor deja el español viejo cuando cambia el inglés. Cada caso se compara con el inglés nuevo: si solo
cambió una errata o una mayúscula, queda; si cambió el sentido o se agregó texto, se corrige.

| Mod | Casos |
|---|---|
| Hegemony | 45 |
| Toxin Warcasket | 32 |
| VFE Empire | 28 |
| RimPacts | 14 |
| DMS Expedition | 10 |
| Custom Weapons Expanded | 8 |
| Atmosphere Overhaul | 7 |
| [KCB] Mini Expeditions | 6 |
| DMS II | 4 (sin contar las reglas corridas del paso 0) |
| Customize Weapon | 4 |
| Better Architect Menu, Map Preview | 3 cada uno |
| Impact Weaponry | 2 |
| Vanilla Arsenal, VAE Accessories, Apex Mechanoids, Hyper Roll, IsoRim Waylith, Space Services, Insectoids Lore | 1 cada uno |

Se hace junto con la traducción de cada mod (mismo commit).

## Paso 2: traducir lo nuevo en los mods que ya estaban (~3.200 textos)

De más grande a más chico, con su glosario:

- [ ] RimPacts — 992 (`GLOSARIO-RIMPACTS.md`)
- [x] Custom Weapons Expanded — 445 (`GLOSARIO-CWE.md`) ✅ 10275777
- [x] Hegemony — 404 (`GLOSARIO-HEGEMONY.md`) ✅ e570d7d6
- [x] The Generic Ammo Experience — 248 (glosarios de Combat Extended) ✅ efd8d237
- [x] [KCB] Mini Expeditions — 234 (`GLOSARIO-MINI-EXPEDITIONS.md`) ✅ 3ab6dbf4
- [x] DMS Expedition — 194 (`GLOSARIO-EXPEDITION.md`) ✅ 14dcbd3e
- [x] SimpleBabyCarry — 166, recuperadas del UNUSED ✅ 8b9a693a
- [x] VQE Deadlife — 104 ✅ fdc60a8a
- [x] VRE Archon — 104 ✅ e2f86f0c
- [x] IsoRim Waylith — 92 ✅ cd38552d
- [x] DMS II — 77 (`GLOSARIO-DMS.md`) ✅ d60698fa
- [x] Atmosphere Overhaul — 61 (`GLOSARIO-ATMOSPHERE.md`) ✅ ea97a969
- [x] VQE Ancients — 54 ✅ bbeb4359
- [x] Ascension Megacorp — 51 (`GLOSARIO-USAC.md`) ✅ 9e1b5667
- [x] Manipulator Beam Emitter — 47 ✅ 008a4952
- [x] DMS Taktikmagier — 28 (`GLOSARIO-TAKTIKMAGIER.md`) ✅ cbce2d77
- [x] Fortified Features Framework — 26 (`GLOSARIO-FFF.md`) ✅ f3226302
- [x] Vanilla Arsenal — 14 ✅ 0ce51a2d
- [x] RimIris — 13 (`GLOSARIO-RIMIRIS.md`) ✅ cea947cf
- [x] VFE Empire — 12 ✅ 7c8173a4
- [x] Vanilla Expanded Framework — 11 ✅ d6128146
- [x] Altered Carbon 2 — 10 ✅ 8337f0af
- [x] Map Preview — 10 ✅ 359951b4
- [x] Apex Mechanoids — 9 ✅ 8b787028
- [x] Better Architect Menu — 7 ✅ c4b2d71f
- [x] Search and Rescue — 5 ✅ 5ea160eb
- [x] VQE Cryptoforge — 4 ✅ 9bd6f1bf
- [x] Customize Weapon — 4 (`GLOSARIO-CW.md`) ✅ 701aacc8
- [x] Vanilla Traits Expanded — 3 ✅ 9486ca10
- [x] DMS MobileDragoon — 3 (paso 0) ✅ 1d49a49e
- [x] AncientCorps ✅ e8ec48c0, Jaeger's Utility Framework ✅ 6a60e3d1, Space Services ✅ 8f182b13, Insectoids Lore ✅ 05e8870d — 2 cada uno
- [x] Storage Stats in Description — 1 ✅ b46abcee
- [x] Los que solo cambiaron sin `TODO` nuevo: Toxin Warcasket ✅ 7002f947 (32 reescritos), Impact Weaponry ✅
      972fef75, Hyper Roll ✅ 200aec03, VAE Accessories ✅ 3e1e4c9d, Bulk Load ✅ 6b36ff85, DMS Synthetic ✅ 219847eb.
      Medicines+, VBE, VPE, Puppeteer, PMP2, Noble and Psycaster Furniture, Progression Scenarios, Cinders, Nice
      Inventory Tab, VFE Insectoids 2, VRE Android y VRE Insector: solo finales de línea, nada que commitear.

**Para retomar:** quedan [KCB] Mini Expeditions, The Generic Ammo
Experience, Hegemony, Custom Weapons Expanded y RimPacts, y después los Alpha. Herramientas de esta tarea: una tabla
por mod con `traducir.py tabla <id>` (usar el número del Workshop: el nombre falla con «[qsx]» y otros), `aplicar`, y
`corregir` para el inglés cambiado (una fila por clave). Ojo con las listas de reglas: si el mod mete reglas en medio,
quedan corridas (pasó en DMS II y VFE Empire): reordenarlas por el nombre de cada regla antes de traducir.
El Write de Claude borra los espacios del final de renglón: reponerlos después (`aplicar` avisa).

## Paso 3: los cuatro mods nuevos de Alpha (~8.000 textos, ~85.000 palabras)

Son traducciones enteras desde cero. Cada uno con su glosario nuevo en su carpeta, armado antes de empezar con
los términos del mod cotejados contra la oficial y contra `GLOSARIO-ALPHA-PREFABS.md`:

- [ ] Alpha Implants — 1.041 (`!Sarg Bjornson/`)
- [ ] Alpha Biomes — 1.488
- [ ] Alpha Genes — 2.610
- [ ] Alpha Animals — 2.907 (`!Sarg Bjornson/`)

Van en tandas de ~1.500 palabras, un commit por mod al terminarlo (o por tanda si el mod es muy grande, con el
avance anotado acá). Esto lleva varias sesiones: cada una deja anotado acá dónde quedó.

## Fuera de este plan

Los `TODO` que ya estaban antes de la extracción: Combat Extended (5.089), Buffs 'n Nerfs (364), Cinders (8) y
Ascension (15). Siguen en sus propios planes.

## Al terminar

1. `dotnet run --project Source/LoadFoldersBuilder -c Release -- -build` y las cinco comprobaciones limpias.
2. Preguntarle a Angel antes del push.
3. Borrar este plan en un commit aparte.

## Próxima sesión (17-nov-2026)

**Objetivo:** terminar el paso 2 (los cinco mods grandes que quedan) y después empezar los Alpha (paso 3).

**Estado:** rama `master` de RML, sin push, último commit `ea97a969` (más el de esta nota). 44 mods hechos, un commit por
mod. Sin commitear quedan solo los 5 mods de abajo, los 4 Alpha, el borrado de Alpha Mechs: Re-Examined y los
generados (`About.xml`, `LoadFolders.xml`, `ModList.tsv`, `docs/index.html`), que se rehacen al final con `-build`.

**Al empezar (Claude):**
1. Correr `python -I Herramientas/traducir.py comprobar > <temporal>/comprobar.txt` una vez para tener el inglés cambiado.
2. Los cinco que faltan, de chico a grande (contados el 17-nov):
   - [KCB] Mini Expeditions: 234 `TODO` (2509 palabras) y 6 con el inglés cambiado.
   - The Generic Ammo Experience: 248 `TODO` (2028 palabras), casi todos en `Patches/ax78pc.xml` (parches nuevos para
     otros mods), con los glosarios de Combat Extended. 0 con el inglés cambiado.
   - Custom Weapons Expanded: 445 `TODO` (2005 palabras) y 8 con el inglés cambiado; `GLOSARIO-CWE.md`.
   - Hegemony: 404 `TODO` (4022 palabras) y 45 con el inglés cambiado; `GLOSARIO-HEGEMONY.md`. Mirar primero si alguna
     lista de reglas quedó corrida (si el «EN antes» y el «EN ahora» son reglas distintas, es eso).
   - RimPacts: 992 `TODO` (11.353 palabras) y 14 con el inglés cambiado; `GLOSARIO-RIMPACTS.md`. Solo este ya ocupa
     una sesión entera, en tandas de ~1500 palabras.
   Lo más probable es que entren Mini Expeditions, Generic Ammo, CWE y Hegemony en una sesión, y RimPacts en otra.
3. Paso 3, los Alpha (~8.000 textos, ~85.000 palabras): varias sesiones. Primero un `GLOSARIO-<MOD>.md` en la carpeta
   de cada uno, y una tanda de ~1500 palabras a la vez.
4. Al final: `dotnet run --project Source/LoadFoldersBuilder -c Release -- -build`, las cinco comprobaciones, commit de
   los generados, preguntarle a Angel por el push y borrar este plan (y la carpeta de ayudantes).

**Ayudantes de esta tarea** (fuera del repo, en `Traducciones RimWorld/ayudantes-extraccion-17-nov/`; se borran con el
plan): `dif4.py <comprobar.txt> <mod> [-v]` muestra solo qué palabras cambiaron en el inglés; `corr.py <id> <tsv>` es
`corregir` con varias filas por clave; `realinear.py <xml> <clave de la lista>` reordena una lista de reglas corrida;
`fem.py <carpeta>` lista los títulos femeninos pendientes con su masculino; `aplica.sh <carpeta>` aplica `<id>.tsv` y
corrige `<id>-c.tsv`; `cm.sh <id> <título> [líneas]` commitea solo la carpeta del mod. Se corren desde `RML/`.

**Decisiones de Angel:** ninguna pendiente. Para mirar cuando pruebe en el juego: en Atmosphere Overhaul, «pawn» va
como «peón», como dice su glosario («El viento arrastra a los peones»); en Vanilla Arsenal, la «tommy gun» quedó como
«subfusil Thompson».

**Guías:** `traspaso` al cerrar la próxima sesión si no termina.

**Dónde leer:** este plan; `RML/AGENTS.md` («Editar XML de traducción» y «Antes de commitear»); `git log --oneline` desde
`8b9a693a` para lo hecho.

