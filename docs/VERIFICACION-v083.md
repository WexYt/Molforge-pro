# Verificación · WEX MolForge Pro v0.8.3 beta

Fecha: 1 de diciembre de 2026. Verificación propia, corrida sobre la
carpeta `Molforge-pro-v0.8.3-beta/` servida en :8932 (suite
`e2e-v083/final-v083.mjs`).

## 1. Qué cambió (todo terreno)

### Detección de conexión: un solo módulo
En `assets/app.js` (antes solo existía `online() = navigator.onLine
!== false`, sin respaldo):

- `netDown`: bandera que se prende cuando un fetch de red falla con
  error de red (`TypeError` / «Failed to fetch») y se apaga cuando un
  fetch tiene éxito.
- `online()`: ahora es `navigator.onLine !== false && !netDown` —
  `navigator.onLine` + eventos `online`/`offline` + fallo de fetch
  como respaldo (cubre el caso «el teléfono dice que hay internet
  pero nada carga», p. ej. portal cautivo).
- `setNetDown(v)` / `updateNetUI()`: al cambiar el estado, la
  interfaz se actualiza sola: la comunidad del buzón se atenúa y se
  desactiva, los botones «Publicar en GitHub» se bloquean y la fila
  de PubChem de la biblioteca se re-renderiza con su estado.

### Buzón (Ajustes)
- Sin conexión: el bloque `#sug-comm-block` (nuevo `id` en
  `index.html`) recibe la clase `net-off` (CSS en `app.css`:
  opacidad .55, `pointer-events:none` en botones y enlaces, aviso
  en negrita). Muestra el aviso exacto del brief: «Sin conexión:
  la comunidad necesita internet. Tus sugerencias de este
  dispositivo siguen funcionando.»
- `loadCommunity()` ya no intenta el fetch estando offline (antes
  solo lo evitaba si no había caché; ahora la revisión de `online()`
  va **antes** de la caché, así que una caché fresca ya no muestra
  la comunidad como disponible sin red). En el `catch` distingue:
  error de red → marca `netDown` y pone el aviso; error HTTP (p.
  ej. límite de GitHub) → «No se pudo cargar la comunidad.
  Inténtalo más tarde.»
- El enlace «Ver sugerencias de la comunidad», el botón
  «Actualizar lista» y cada «Publicar en GitHub» local quedan
  desactivados sin conexión (clase CSS + `disabled` + guardas en
  los `onclick` con toast).
- Al volver la conexión: el listener `online` hace `setNetDown(false)`
  + `updateNetUI()` + `loadCommunity(true)` (recarga forzada de
  Issues). Verificado en la suite (§D).
- Lo local no cambió y sigue 100% offline: crear, votar (un voto
  por dispositivo), comentar y compartir como texto, en
  `wex-sugerencias`, viajando con export/import.

### PubChem
- `fromPubChem()`: sin conexión ahora dice exactamente
  «Necesitas conexión para buscar en PubChem» (antes solo «Sin
  conexión»). Si el fetch falla por red, marca `netDown` (la fila
  queda deshabilitada sola) y muestra ese mismo mensaje; si el
  compuesto no existe, el mensaje sigue siendo «No se encontró
  «…»». Al tener éxito, limpia `netDown`.
- `lookup()` (nombre automático al crear una molécula): su `catch`
  ya era silencioso; ahora marca `netDown` si el fallo es de red,
  y limpia `netDown` cuando el fetch tiene éxito. Sin red el nombre
  queda como «Molécula nueva», sin inventar nada.
- La fila `#pc-row` ya se deshabilitaba sin red («Sin conexión:
  solo la biblioteca local»); ahora además se re-renderiza sola al
  cambiar la conexión (vía `updateNetUI`).

### Auditoría offline del resto
- Único otro fetch de red en la app: la API de GitHub (buzón) y
  PubChem (búsqueda + lookup). Todo lo demás es local
  (biblioteca, tabla, retos/XP, perfil con foto, orbitales, PNG,
  temas, Navidad).
- Service worker: caché `wex-molforge-v10` → `v11`; el app shell
  (index, CSS, todos los JS, biblioteca.json, iconos, manifest)
  ya se cacheaba y sigue igual.
- `init()`: si la biblioteca no carga por fallo de red, marca
  `netDown` y muestra el mensaje de siempre («No se pudo cargar la
  biblioteca. Abre la app con internet una vez.»), nunca una
  pantalla vacía.

## 2. Subida de versión a 0.8.3

| Archivo | Cambio |
|---|---|
| `VERSION` | `0.8.2 beta` → `0.8.3 beta` |
| `CHANGELOG.md` | Entrada nueva «v0.8.3 beta — 2026-12-01» (4 puntos) |
| `README.md` | Título v0.8.3 + línea nueva «Todo terreno (sin conexión)» |
| `index.html` | Pill «v0.8.3 beta» + párrafo «Nuevo en 0.8.3» en Acerca de + `id="sug-comm-block"` |
| `assets/app.js` | Cabecera v0.8.3 + módulo de conexión + buzón/PubChem offline + `sugIssueUrl` dice «v0.8.3» |
| `assets/app.css` | Estilos `.net-off` y botón deshabilitado del buzón |
| `assets/biblioteca.json` | Regenerado con `tools/build_biblioteca.py` (valida 242, 0 errores): solo cambia `v` → «0.8.3 beta»; `cats` y `mols` **idénticos** a la v0.8.2 |
| `sw.js` | Caché `wex-molforge-v11` |

Búsqueda final de «0.8.2» en el código y la interfaz: solo quedan
menciones de historial correctas (comentarios «(punto 2 v0.8.2)» y
«(v0.8.2)» en `app.js`, la entrada v0.8.2 del CHANGELOG, el párrafo
«Nuevo en 0.8.2» de Acerca de y los informes históricos en `docs/`).
La copia del txt en `docs/` se actualizó a la v0.8.3, como en la
v0.8.2.

Líneas de código (mismo método que la v0.8.2): **2 238** (era 2 208;
index.html 232, app.css 270, elementos.js 3, chem.js 426, view.js 172,
liquid-glass.js 233, app.js 718, orbitals.js 89, navidad.js 65, sw.js
14, servidor.py 16). El txt de presentación dice ahora «2 238
líneas».

## 3. Pruebas

`node --check` en los 7 JS (`app.js`, `chem.js`, `elementos.js`,
`liquid-glass.js`, `navidad.js`, `orbitals.js`, `view.js`): **todos OK**.

### Nota de entorno (importante)
El Chromium headless de esta VM **no tiene salida a internet**:
`fetch` a `api.github.com` y a PubChem falla con `TypeError: Failed
to fetch` aunque `navigator.onLine` sea `true` (verificado con
`e2e-v083/probe-net.mjs`). Es justo el caso «red fingida» que el
respaldo de detección debe cubrir — y lo cubre (§C). La API real se
verificó con `curl`: `api.github.com/repos/WexYt/Molforge-pro/issues`
devuelve `[]` (0 Issues abiertos, como en la v0.8.1). Los caminos
online se verificaron con la API simulada (`page.route` fulfill),
que prueba el renderizado y la lógica de punta a punta; el único
salto que no se pudo hacer desde el navegador es el de la red real.

### E2E final (`e2e-v083/final-v083.mjs`): 51/51 checks OK, cero errores de página
- **A. Online a 390 px (API GitHub simulada, 1 Issue): 12/12** —
  pill v0.8.3, biblioteca 226 + 16, 5 pestañas, comunidad carga con
  nota de solo lectura e Issue renderizado (título, autor, 3
  reacciones, 2 comentarios), comunidad no atenuada, crear/votar/
  comentar/compartir local, botón «Publicar en GitHub» habilitado.
- **B. Offline a 390 px (SW + `setOffline`): 13/13** — SW activo
  con caché `v11` (index, biblioteca.json, app.js, app.css),
  biblioteca carga desde caché, `navigator.onLine` false, las 5
  pestañas funcionan, comunidad atenuada con el aviso exacto, lista
  vacía, botones sin interacción, crear/votar/comentar local,
  «Publicar en GitHub» deshabilitado, fila PubChem deshabilitada
  con «Sin conexión: solo la biblioteca local». Capturas
  `shots-v083/offline-buzon-390.png` y `offline-pubchem-390.png`
  (revisada a ojo la del buzón: la sugerencia offline creada con su
  voto y su comentario, y el botón de GitHub gris).
- **C1. Fallo de fetch GitHub con red «prendida»: 2/2** — ruta
  abortada → comunidad desactivada con el aviso, cero errores.
- **C2. Fallo de fetch PubChem con red «prendida»: 5/5** — fila
  habilitada antes del fallo, clic sin romper nada, toast exacto
  «Necesitas conexión para buscar en PubChem», fila deshabilitada
  después, cero errores.
- **D. Reconexión offline → online (API simulada): 4/4** —
  comunidad desactivada offline, reactivada al volver la conexión
  e Issues recargados (0 abiertos), cero errores.
- **E. Escritorio 1280 px: 5/5** — pill v0.8.3, sin desbordamiento
  horizontal, comunidad online carga. Captura
  `shots-v083/desktop-1280.png`.
- **F. Regresión: 3/3** — Cu p px con forma visible (lit 13 639),
  barra inferior completa a 360 px (derechos 73/144/214/285/356).
- **G. PubChem online (API simulada) + lookup con fetch abortado:
  7/7** — búsqueda «agua» abre la molécula «Agua» e historial
  marcado `pub` · CID 962; ozono (no está en la biblioteca) con el
  fetch de lookup abortado marca sin conexión y el nombre queda
  como «Molécula nueva» sin inventar nada, cero errores.

Primera pasada: 50/51 — el único fallo era de mi propia aserción
(comparaba el texto del toast, que el aviso del reto «Explorador de
PubChem» ya había reemplazado tras abrir el agua); corregida la
aserción a revisar el historial (`pub` · CID 962), 51/51.

## 4. Zip

`Molforge-pro-v0.8.3-beta.zip`: contenido de la carpeta v0.8.3, sin
`._*`, `.DS_Store`, `__pycache__` ni `.pyc`. Dentro, en `docs/`, van
el txt de presentación actualizado y este informe (como en la v0.8.2).
Verificado extrayendo en `/tmp` y comparando archivo por archivo con
la carpeta: **idéntico**.

## 5. Contenido del zip (verificación de extracción)

- Archivos en el zip: 46 (53 entradas contando directorios; incluye
  `.nojekyll` y dotfiles de `.github/`).
- Comparación `diff -r` entre la extracción y la carpeta: sin diferencias.
- Tamaño del zip: ~204 KB.
- `VERSION` dentro del zip: `0.8.3 beta`.

## 6. Pendientes / caveats

- La lista real de la comunidad (GitHub Issues) no se pudo volver a
  probar desde el navegador de esta VM porque no tiene salida a
  internet (ver §3); con `curl` la API devuelve 0 Issues abiertos,
  y el camino online se verificó con la API simulada (renderizado
  de Issue con reacciones y comentarios). En el teléfono de Wex, con
  internet real, la comunidad carga como en la v0.8.1.
- La Navidad se quita en enero borrando `assets/navidad.js`, su
  `<script>` en `index.html`, las clases `.xmas-tree` / `.xmas-greet`
  y el bloque «NAVIDAD» de `app.css` (así lo documenta el propio
  `navidad.js`).
- Lo que sigue (del pptx, sin hacer): estereoquímica, ChEMBL, logP más
  preciso.
