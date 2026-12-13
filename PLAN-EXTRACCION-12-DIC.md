# Plan: la extracción completa del 12-dic-2026

Angel corrió una extracción completa de RML la noche del 12-dic-2026 (log en `../ultima-extraccion.log`). Se
actualizaron 287 de 300 mods, sin errores. Quedaron sin commitear cambios en unos 75 mods: textos nuevos en `TODO`,
inglés que cambió bajo traducciones viejas y claves que pasaron al `UNUSED.xml`. Este plan ordena el trabajo para que
lo pueda seguir cualquier sesión. **Se borra cuando todo esté hecho** (queda en git). El de la extracción anterior
es `git show d2120be3:PLAN-EXTRACCION-17-NOV.md` y sirve de modelo.

**Aprobado por Angel el 13-dic-2026** («procede»): las tres decisiones del final tal como están propuestas.
RimPacts se arregla como en el paso 0.1, lo de Expedition se recupera solo donde el inglés es idéntico y se traduce
todo en el orden del paso 2.

## Lo que no hay que tocar

- Los 13 mods que quedaron como estaban: 10 no están instalados, Combat Extended (2890901044) y The Dead Man's Switch
  (3121742525) son las versiones viejas con el mismo packageId, y Move the Patient no tiene nada que extraer.
- Los ~60.850 avisos técnicos del log: mods opcionales no instalados, tipos de parche que el extractor no lee,
  nodos padre de otros mods. Ninguno pide hacer algo.
- **Comprobación 1:** seis textos pasaron de `&quot;` a `"` (o de `&apos;` a `'`). Es el mismo texto para el juego;
  queda así. Son Manipulator Beam Emitter (3), RimIris (1), Map Preview (1) y Alpha Genes (1).
- **Comprobación 3** salió vacía.

## Reglas de este trabajo

- Un commit por mod, con el cuerpo que lista cada arreglo. Nada de push sin preguntar.
- Antes de cada commit: `python -I Herramientas/traducir.py comprobar` limpio para ese mod (o con cada línea
  explicada).
- Traducir con tabla (`traducir.py tabla <id>` → escribir a mano → `aplicar`), con el glosario del mod y la
  traducción oficial abiertos. Usar el número del Workshop, no el nombre. Nada generado en masa.
- Recuperar una traducción vieja solo si el inglés nuevo es **idéntico** al de antes; si cambió algo, se traduce de
  nuevo (como SimpleBabyCarry el 17-nov).
- Un término nuevo va al glosario de la carpeta de su mod en el mismo commit.
- Al terminar cada mod, se marca acá con ✅ y el hash del commit.

## Paso 0: arreglos de la extracción (antes de traducir)

1. **RimPacts cambió de nombre en Steam** a «[WG] RimPacts - Diplomacy Overhaul». El extractor creó la carpeta nueva
   `Data/[WG] RimPacts - Diplomacy Overhaul - 3762723122/` con 21.570 `TODO` y no tocó la vieja, que sigue completa.
   Arreglo (como Graphics Settings el 31-oct): borrar la carpeta nueva, renombrar la vieja con `git mv` al nombre
   nuevo y volver a extraer solo ese mod (`RimworldExtractorLotes -- "[WG] RimPacts"`). Revisar después el diff: lo
   nuevo de RimPacts, si hay, entra al paso 2.
2. **Archivos de `Patches/` con otro nombre** (el mismo caso del 17-nov, memoria «Nombre de Patches cambia»). Si el
   contenido traducido es el mismo, se vuelve al nombre de git:
   - DMS II: `ncvt73.xml` → `v12z9b.xml`
   - DMS AncientCorps: `xyble9.xml` → `fiwktu.xml`
   - DMS Expedition: `tpyvm3.xml` contra `l0qlvm.xml` (borrado): ver si es el mismo con otro nombre o si cambió.
   - Progression Ammunition (`3w3xlo.xml`) y Zoology (`n4jsco`, `un336o`, `uosi9f`, `w6hsvq`): archivos nuevos;
     ver si son del mod o un cambio de nombre.
3. **DMS Expedition: el autor reorganizó el mod.** En 1.7 todo vive ahora en `1.7/`, y la parte de misiles pasó a
   Fortified Features Framework (las clases `DMSE.MissilePartDef` y `DMSE.MissileBodyDef` son ahora
   `Fortified.MissilePartDef` y `Fortified.MissileBodyDef`). Quedaron 1.044 traducciones en su `UNUSED.xml`: 858 de
   `Keyed`, 66 de partes de misil y el resto de conceptos, reglas, trabajos y otros. De las partes de misil, 91 se
   recuperaron solas y 45 quedaron en `TODO`. Arreglo:
   - Sacar el inglés viejo de cada clave de `Keyed` del comentario `EN:` en git
     (`git show HEAD:"…/Keyed/szghcp.xml"`) y buscar ese mismo inglés en los `TODO` de Expedition y de Fortified
     Features Framework (al menos 73 de FFF coinciden con algo del UNUSED de Expedition).
   - Copiar la traducción vieja donde el inglés es idéntico. Lo demás se traduce en el paso 2.
   - Las claves que el mod sacó de verdad quedan en el `UNUSED.xml`.
4. **Otros textos que pasaron al `UNUSED.xml`** (comprobación 5): ver en cada uno si el mod sacó la clave (queda así)
   o si la renombró (se recupera como en el punto 3).

   | Mod | Al UNUSED | Qué parece |
   |---|---|---|
   | RimIris | 64 | opciones de prueba («temp.», «diagnóstico») que el autor sacó: probablemente quedan así |
   | Zoology | 38 | ataques («garra», «puño») y pieles: ver si se renombraron |
   | Pharmacist Represcribed | 34 | el mod rehízo su menú de ajustes (37 `TODO` nuevos): recuperar los de igual inglés |
   | Fortified Features Framework | 17 | revisar |
   | Customize Weapon | 12 | revisar |
   | Custom Weapons Expanded | 8 | revisar |
   | Hussar Weapon Aptitude Remake | 6 | su menú de ajustes (`spimaf.xml` se borró) |
   | Asteroid Grounds | 4 | `skgv54.xml` se borró: revisar |
   | SimpleBabyCarry | 3 | revisar |
   | Atmosphere Overhaul, Common Sense, Progression Ammunition | 1 cada uno | revisar |

**Paso 0 hecho (13-dic):**
- RimPacts en su carpeta con el nombre nuevo y reextraído ✅ 83eba6b3: 5.520 conservadas, 3 que el mod sacó al
  UNUSED, 171 con el inglés cambiado (paso 1) y **16.050 `TODO` nuevos, 131.213 palabras de inglés**, casi todo
  diálogos de diplomacia por raza en `Keyed` (ver «RimPacts» abajo). Ojo: la comprobación 4 no lo ve, porque los
  archivos cambiaron de nombre con la carpeta; se compara clave por clave contra `83eba6b3^` (carpeta vieja).
- Patches de DMS II, AncientCorps y Expedition con su nombre de git (sin commitear, van con cada mod). En DMS II, los
  ataques del hombre rana con Combat Extended estaban corridos por posición («cabeza» en el puño izquierdo): arreglado.
  Los nuevos de Zoology y Progression Ammunition son archivos nuevos del mod.
- Recuperadas copiando la traducción donde el inglés es idéntico (script de una vez, sobre `aplicar`): 960 en
  Fortified Features Framework y 12 en Expedition (desde Expedition), 1.270 en Zoology (ataques y perfiles nuevos
  con el mismo inglés), 34 en Pharmacist, 5 en Atmosphere Overhaul y 2 en Custom Weapons Expanded. Sin recuperar, por
  tener dos traducciones viejas: `FFF.EW.Tab.NotDeployed`, las patas izquierda/derecha de Zoology y
  `AO_WaterPlantsMech.verb`.
- Pharmacist Represcribed terminado ✅ a023f4dc.
- Lo demás que pasó al UNUSED no tiene clave nueva con el mismo inglés: el mod lo sacó y queda así (RimIris, Customize
  Weapon, Hussar, Asteroid Grounds, SimpleBabyCarry, Common Sense, Progression Ammunition).

## RimPacts: 131.213 palabras

Es más de ocho veces todo el resto junto (~15.000 palabras) y no cabe en una tarea normal: a ~1.500 palabras por
tanda son unas 90 tandas. Queda fuera del paso 2 hasta que Angel decida cómo seguir (ver «Decisiones para Angel»).

## Paso 1: inglés que cambió bajo una traducción vieja (comprobación 4)

El extractor deja el español viejo cuando cambia el inglés. Cada caso se compara con el inglés nuevo: si solo cambió
una errata o una mayúscula, queda; si cambió el sentido o un marcador (`{0}` → `{1}`, como en DMS II), se corrige.

| Mod | Casos |
|---|---|
| RimPacts | 171 ✅ 46858772 («estado cliente» pasó a «estado títere», Angel 13-dic) |
| Zoology | 138 |
| DMS Expedition | 67 |
| SimpleBabyCarry | 50 |
| Customize Weapon | 8 |
| DMS II | 6 (tres de ellos cambian `{0}` por `{1}`: se ven mal en el juego si no se corrigen) |
| ReGrowth Boiling | 4 |
| Vanilla Expanded Framework, Atmosphere Overhaul | 3 cada uno |
| VGE Chapter 1, DMS Taktikmagier, Noble and Psycaster Furniture, Custom Weapons Expanded | 2 cada uno |
| FSF Tweaks, WVC Work Modes, VPE, VFE Empire, Common Sense, Cinders | 1 cada uno |

Se hace junto con la traducción de cada mod (mismo commit).

## Paso 2: traducir lo nuevo (~2.100 textos y ~15.000 palabras, sin RimPacts)

De más grande a más chico, con su glosario (números después del paso 0):

- [ ] Fortified Features Framework — 512 (3.797 palabras; `GLOSARIO-FFF.md`)
- [ ] Zoology Realistic Animal Overhaul — 445 (1.939 palabras)
- [ ] Custom Weapons Expanded — 440 (4.418 palabras; `GLOSARIO-CWE.md`)
- [x] DMS Expedition — 207 y 68 del paso 1 ✅ 10d1aa30 (glosario al día)
- [x] Vanilla Expanded Framework — 177 y 3 del paso 1 ✅ 66bf84a2
- [x] Atmosphere Overhaul — 80 y 3 del paso 1 ✅ 7c6430de (glosario al día)
- [x] SimpleBabyCarry — 47 y 46 del paso 1 ✅ 7aaa7f04 (falta la decisión 5)
- [x] Pharmacist Represcribed ✅ a023f4dc
- [x] DMS Taktikmagier — 35 y 1 del paso 1 ✅ 800ad693
- [x] RimIris — 30 ✅ f0336fa0
- [x] Insectoids Lore Realized — 24 ✅ 771774a7 (glosario al día)
- [x] [KCB] Mini Expeditions — 11 ✅ aeee1de6
- [x] Hull Style NANAME Walls — 10 ✅ a29dc274
- [x] Progression Ammunition — 9 ✅ e635500f
- [x] VFE Empire — 7 y 1 del paso 1 ✅ 7d208d27
- [x] Customize Weapon — 6 y 8 del paso 1 ✅ 5808ceab; Better Architect Menu — 6 ✅ cf612915
- [x] IsoRim Waylith — 9 ✅ a5c17f90 (5 son nombres de shaders: van iguales al inglés); VGE Chapter 2 — 4 ✅ 5c7becfb
      (los nodos `discoveryMethod` van iguales al inglés); DMS MobileDragoon — 3: la tabla repuso lo mismo que ya
      estaba subido, sin commit
- [x] Los de 1 o 2: Persona Weapons Unbound ✅ 7abc64b1, Noble and Psycaster Furniture ✅ 9bf3abdb, Exosuit Framework
      ✅ 07b612dc, Achtung! ✅ 278d4b36, FSF Tweaks ✅ 55efdc52, VRE Android ✅ 60c9f739, VPE ✅ 1ce99cf4, VFE Security
      ✅ 333aaa95, DMS II ✅ 8a830460 (con el hombre rana de CE), Apex Mechanoids ✅ 73e9ebe6, Cinders (solo el paso 1;
      sus 8 `TODO` son descripciones que en inglés dicen literalmente «TODO») ✅ 0eaea77c
- [x] Los del paso 1 sin `TODO` nuevo: ReGrowth Boiling ✅ 527fa685, VGE Chapter 1 ✅ 722c57bf, Common Sense ✅
      8d18da50, WVC Work Modes ✅ 5f14adb3; los que solo trajo la extracción: VRE Genie ✅ 96b22ff7, VRE Sanguophage ✅
      a94d1582, VRE Saurid ✅ 3ab744b2, Asteroid Grounds ✅ 3fce859e, Hussar ✅ 942b9332, solo comillas ✅ c813bcfe

Todo lo marcado está subido (13-dic). Quedan, de más chico a más grande: CWE, Zoology y FFF.
Ascension (15), AncientCorps (22), Buffs 'n Nerfs (364) y Combat Extended (5.086) ya tenían esos `TODO` antes de esta
extracción y no son parte de este plan.

## Paso 3: cerrar

1. Regenerar el índice (`LoadFoldersBuilder -build`) y commitear `LoadFolders.xml`, `ModList.tsv` y `docs/`.
2. Subir (Angel, 13-dic: «sube lo que ya está listo»).
3. Angel prueba en el juego lo más grande: Zoology, Expedition con Fortified Features Framework, y RimPacts con su
   nombre nuevo.
4. Borrar este plan.

## Decisiones para Angel

1. ~~¿Se arregla RimPacts como en el paso 0.1?~~ Sí (13-dic), hecho.
2. ~~¿Se recupera lo de Expedition copiando la traducción vieja solo donde el inglés es idéntico?~~ Sí (13-dic), hecho.
3. ~~¿Se traduce todo, en el orden del paso 2?~~ Sí (13-dic).
4. **RimPacts (131.213 palabras nuevas):** ¿se traduce entero, como un trabajo aparte de muchas sesiones (con su
   propio plan, por raza), se traduce solo una parte (lo general primero y las razas que usa Angel), o se deja para
   más adelante? Mientras tanto, esos textos se ven en inglés en el juego; lo ya traducido sigue funcionando.
5. **SimpleBabyCarry, «cloth baby sling» pasó a «baby sling».** Tu regla es que todo es «portabebés» y que lo distingue
   el material. Pero el de tela y el «baby carrier» se hacen los dos de tela o cuero, así que con «portabebés» a secas
   saldrían con el mismo nombre en el juego («portabebés de algodón»). ¿Se deja «portabebés de tela» o se cambia?
   Por ahora quedó como estaba.

## Próxima sesión (13-dic-2026, después de VEF y Expedition)

**Objetivo:** terminar el paso 2 con los tres mods grandes que faltan, cada uno con sus textos nuevos **y** los del
paso 1 (inglés cambiado bajo español viejo) en el mismo commit.

**Estado:** `master` de RML al día con GitHub. VEF (66bf84a2) y Expedition (10d1aa30) hechos y subidos. En la carpeta
quedan sin commitear solo CWE, Zoology y FFF.

**Al empezar (Claude):**

| Mod | `TODO` | Palabras | Paso 1 |
|---|---|---|---|
| Custom Weapons Expanded (3560528949) | 440 | 4.418 | 2 (RedDot: «Mejora la precisión, sobre todo a corta distancia.») |
| Zoology (3679396881) | 445 | 1.939 | 138 |
| Fortified Features Framework (3498575851) | 512 | 3.797 | 0 (ojo: «readiness» en FFF.UI.TransferReady, aviso del glosario) |

Uno o dos por sesión: CWE sola o con Zoology; FFF en otra. FFF recibió de Expedition la parte de misiles: usar los
términos de `GLOSARIO-EXPEDITION.md` además del suyo.

Cómo, por mod: `traducir.py tabla <id>` → escribir las traducciones a mano en un `.py` de la carpeta temporal
(diccionario clave → texto) y copiarlas a la tabla → `aplicar`. Una clave que está en dos archivos (`label` de un
`SitePartDef` y de un `MapGeneratorDef`) se llena en la primera pasada en uno solo: volver a `aplicar` con esas.
Los del paso 1 salen de `traducir.py comprobar` (sección 4): se reescribe el texto entero contra el inglés nuevo y se
aplica con `traducir.py corregir`, con el valor **entero tal como está en el archivo** como texto viejo. Un commit por
mod, `git pull` y push (Angel autorizó subir lo terminado).

Trampas vistas en esta tanda:
- Nombres internos que el extractor ofrece como texto (`sceneGrab.name` de shaders, nodos `discoveryMethod` de
  misiones): van **iguales al inglés**; en `TODO` el juego usaría «TODO» como nombre.
- En las tablas, las reglas de gramática van con `-&gt;`, no `->`.
- `comprobar` (5) avisa como «desaparecidos» textos de varias líneas que no cambiaron, y también los valores viejos
  que uno reescribió con `corregir`: mirar el diff antes de creerle.
- `traducir.py revisar` marca «GRAVE cambió el número de renglones» cuando la extracción sumó textos: es esperado.

**Decisiones de Angel:** la 4 (RimPacts, 131.213 palabras) y la 5 (portabebés de tela), en «Decisiones para Angel».
Recomendación para la 4: un plan propio por partes, primero lo general (diplomacia y cartas) y después las razas que
juegas. Para la 5: dejar «portabebés de tela» para que no se confunda con el otro.

**Después:** paso 3 (índice, prueba en el juego, borrar este plan).

**Guías:** `traspaso` al cerrar. **Dónde leer:** este plan; `RML/AGENTS.md` («Antes de commitear: mirar el diff»); los
glosarios de cada mod.
