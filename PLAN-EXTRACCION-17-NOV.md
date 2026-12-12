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

- [x] RimPacts — 992 (`GLOSARIO-RIMPACTS.md`) ✅ 247a2183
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

- [x] Alpha Implants — 1.041 (`!Sarg Bjornson/`, `GLOSARIO-ALPHA-IMPLANTS.md`) ✅ a450f7b7
- [x] Alpha Biomes — 1.486 (`GLOSARIO-ALPHA-BIOMES.md`) ✅ 7e99194f
- [ ] Alpha Genes — 2.610 (`GLOSARIO-ALPHA-GENES.md`): primera mitad ✅ 10a2c09e (1.320 textos); quedan 1.290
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

## Próxima sesión (12-dic-2026, al cerrar la primera mitad de Alpha Genes)

**Objetivo:** terminar Alpha Genes, después Alpha Animals, y el cierre.

**Estado:** rama `master` de RML, sin push desde `5e9211b2`. Alpha Genes a la mitad: `10a2c09e` trae el glosario y
1.320 textos (habilidades, facciones, categorías y los genes hasta «velocidad por calor»). Quedan 1.290 `TODO` (12.742
palabras): el resto de `GeneDef` (410), `HediffDef` (314), `ThingDef` (229), `XenotypeDef` (51), `Keyed` (71) y los
archivos chicos. Sin commitear siguen Alpha Animals, el borrado de Alpha Mechs: Re-Examined y los generados.

**Al empezar (Claude):**
1. Alpha Genes (`2891845502`): `tabla 2891845502` de nuevo (solo saca lo que sigue en `TODO`) → `partir.py … 110 t` →
   unas 12 tandas. Antes, leer `GLOSARIO-ALPHA-GENES.md`: ahí están los xenotipos, «Desolados» (*forsaken*, como Alpha
   Biomes), «genes de línea germinal» (*endogenes*, of.), «putrefacción pulmonar» y «hedor a putrefacción» (of.), «celda»
   para *tile* y los animales de Alpha Animals ya usados (nocturnino, rodapúas, ratón de fisión, radyak, yak camaleón,
   oveja diablo, sabueso de rayos). Los `symbolPack` (sílabas para armar nombres de xenotipo) se traducen cortos, como
   la oficial («piro», «ácido», «escupidor»).
2. Ojo: un texto cuyo inglés trae `-&gt;` sin ser regla (`AG_InsectJellyProduction.customEffectDescriptions.1`) hace
   que `aplicar` lo frene como regla de gramática: se reescribe sin la flecha y, si igual frena, `--forzar`.
   `AG_Skin_TrueBlack.labelShortAdj` dice «golden» en el inglés por error del autor: se puso «negro».
3. Al terminar Alpha Genes, Alpha Animals (`1541721856`, 2.907 `TODO`), confirmando los nombres de criaturas que ya
   usan Alpha Biomes y Alpha Genes (secciones de criaturas de sus glosarios).
4. Al final: `-build`, las cinco comprobaciones, commit de los generados (con el borrado de Alpha Mechs: Re-Examined),
   preguntarle a Angel por el push y borrar este plan y la carpeta de ayudantes.

**Cómo se hace (igual que Alpha Biomes):** `tabla <id>` → `partir.py <tabla> 110 t` → leer cada `t-N.txt`, escribir
`v-N.txt` (un valor por renglón, con Write) → `zip.py t-N.tsv v-N.txt out/<id>-NN.tsv` → `aplicar <id> <out>` de a uno.
Un espacio final que pide `[ESPACIO]` se escribe como `␣` y se repone con `sed -i 's/␣$/ /'`. Para cambiar valores ya
aplicados, `fijar.py` con solo las claves que no se repiten en el mod. Antes de cada trozo, mirar las sugerencias `||`
(vienen de otros mods de RML, a veces contra la oficial: gana la oficial).

**Ayudantes** (en `Traducciones RimWorld/ayudantes-extraccion-17-nov/`, se corren desde `RML/`): `partir.py`, `zip.py`,
`aplica.sh`, `cm.sh <id> <título> [líneas]` (commit solo de esa carpeta), `fijar.py <carpeta> <tsv>`, `encambio.py`,
`realinear.py`, `corr.py`, `dif4.py`, `fem.py`. Los archivos con barras invertidas se escriben con Write.

**Decisiones de Angel:** ninguna pendiente. Para mirar en el juego: «abejadrón» y «seta» (Alpha Biomes); «peón» en
Atmosphere Overhaul; «subfusil Thompson» en Vanilla Arsenal; en Alpha Genes, los nombres de xenotipo nuevos
(aeroflotino, helixano, colmenino, devoramentes, efrit, nereida, micomorfo, tocado por Rox).

**Dónde leer:** este plan; `git log --oneline fb45e847..` para lo hecho.
