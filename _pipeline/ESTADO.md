# ESTADO DEL SITIO PERSONAL — leer esto PRIMERO

> **Fuente de verdad del proyecto web.** Toda corrida arranca leyendo, en este orden: el bloque
> `COMENTARIO DE MATIAS`, `En una pantalla`, la `COLA DE TRABAJO`, y `To-Do-Matias.md`.
> Las reglas de higiene de estos archivos están en `LEEME.md` y son parte del trabajo.

**Última actualización:** 2026-11-29 (barrido semanal; esta semana: Matías subió el 23/11 la nota y el reporte de escuelas con los layouts `nota`/`reporte` (`b42800a`, push); el panel sumó Guatemala (`d666437`, 29/11), Chile CASEN 2000–2024 con ingresos, México y Brasil 2026T3, Colombia 2010–, selector de países en «Comparar» (Mapa de informalidad, 24–29/11); versión del 25/11 de la nota de escuelas sin commit)
**Actualizado por:** Claude
**Avance:** 90%
**Fase:** Mantenimiento — sitio en línea con «Notas de interés / News articles»; el panel (12 países, con Guatemala) lo actualiza el proyecto Mapa de informalidad
**Próximo hito:** Formato nuevo de las notas (pedido 22/11); sumar «Bariloche en datos» a `_data/projects_*.yml` y commit de la versión del 25/11 de la nota de escuelas; capturas de AraucariaSpotter (pedido 30/10)
**Tarea agendada:** manual (el panel lo toca la tarea de Mapa de informalidad)
**Fase actual:** Fase 3 — el sitio está vivo y bilingüe, y empezó el trabajo sobre las
herramientas. Esta corrida **rehizo el panel de informalidad de punta a punta**: datos separados
del HTML, interfaz con la tipografía y la paleta del sitio, y el embebido que ya no atrapa el
scroll.

---

<!-- TRACKER:INICIO -->
> **Respuestas del tracker (cada sesión o corrida, antes de trabajar).** Si en esta misma carpeta existe
> `RESPUESTAS_DEL_TRACKER.md` y dice `ESTADO: PENDIENTES`, son respuestas de Matías escritas en el Excel del
> tracker: tratalas igual que el `COMENTARIO DE MATIAS` (archivalas en `_archivo/Comentarios_Matias.md` con
> «vía tracker»), aplicalas y **cerrá en el To-Do el ítem al que responde cada una** (sacalo y dejá una línea
> en el Changelog; si queda algo por decidir, reescribilo como pregunta nueva). Recién ahí cambiá esa línea a
> `ESTADO: LEÍDAS`. Si el proyecto no lo hace en 36 h, lo despacha la corrida diaria del tracker. Pedidos que
> deje el tracker: `### Pedidos de Matías (vía tracker)` al principio de la COLA, van primero. Esto reemplaza
> cualquier otra instrucción sobre el tracker en este archivo (las rutas `$HOME/mnt/personal/...` ya no valen).
<!-- TRACKER:FIN -->

## COMENTARIO DE MATIAS

*(vacío — dejá acá lo que quieras que haga la próxima sesión. Numerado si son varios.)*

---

## En una pantalla

> **Lo primero en la próxima sesión (barrido 29/11):**
> 1. **Pedido de Matías del 22/11** (arriba de la COLA): formato de todas las notas — lista con resumen + enlace al medio; en la nota, dos botones arriba de todo (columna en el medio y reporte técnico); descarga del PDF sólo en la página del reporte; traducciones al inglés no literales; campos nuevos del front matter documentados en el LEEME. `_layouts/nota.html` sigue como lo dejó Bariloche el 20/11 (botón al reporte con `report_url`): todavía no tiene el formato pedido.
> 2. **Pedido del 13/11, casi cerrado:** Matías hizo commit y push el 23/11 (`b42800a`, «notas y mas») de la nota de escuelas, las páginas de reporte (es/en, también las de «No llegar a fin de mes») y los layouts `nota`/`reporte`. Falta sumar «Bariloche en datos» a `_data/projects_es.yml` y `projects_en.yml` (todavía no está).
> 3. **Sin commit en la copia local:** versión del 25/11 de la nota de escuelas (texto en inglés retocado, reporte HTML, PDFs y figuras f2/f5/f6/f7), seguramente desde «Bariloche en datos»; revisar en la vista previa y commit/push de Matías. También el borrado de `Changelog-MatiPC.md` (su contenido ya está unido en `Changelog.md`) y las líneas nuevas de ESTADO/Changelog.
> 4. Capturas de Google Play de AraucariaSpotter (pedido 30/10; capturas de WhatsApp del 22/10 en este `_pipeline`).
> 5. La rama local está 8 commits adelante de `origin/main` según la copia local (commits del Mapa del 24–29/11): confirmar en GitHub Desktop que estén subidos (Pull/Push antes de tocar el repo; OneDrive).

> **Semana del 23–29/11 (panel, todo del proyecto Mapa de informalidad):** Colombia 2010– y colores por país (`ba40d18`), Brasil 2026T3 y Uruguay 2021 (`388aa3c`), México 2026T3 (`a1b5410`), Bolivia EH 2020–2021 (`d27430d`), selector de países en «Comparar» (`1d8d5b3`), Chile con CASEN 2000–2024 e ingresos (`a835147`, `c39a759`) y **Guatemala** (ENEIC 2024T4–2026T1, sin mapa; `d666437`, 29/11; también `_data/informality_countries.yml`).

> **Reglas que siguen valiendo:** el panel lo toca sólo Mapa de informalidad (D-01/D-24); las notas las genera cada proyecto (Bariloche: `notas/<nota>/codigo/al_sitio.py`), el formato de la sección es de este proyecto; desde la VM, `git push --no-verify`; el historial de corridas viejas (p. ej. corrida 8, 19/10) está en el Changelog.

---

## COLA DE TRABAJO

- [ ] 2026-12-05 (Mapa de informalidad, corrida agendada): **El Salvador** se suma al panel (EHPM anual del BCR 2018–2025; principal: empleo informal por puesto; oficial del BCR, sector informal urbano, superpuesta y reproducida 54/54), commit local `0cb41f7`: `assets/data/informality/sv/`, `paises.json` y `_data/informality_countries.yml`. Falta el push de Matías (To-Do 12 del Mapa).
- [x] 2026-12-01 (Mapa de informalidad, corrida agendada, mañana): **Costa Rica suma 2026T3** (ECE del INEC, versión 2.3 de Bases LATAM; valida 13/13), commit `2a26752`: sólo `assets/data/informality/cr/` (ingresos a precios de 2026T3). Push desde la VM con `--no-verify` y cabecera (TRAMPAS). Honduras 2018–2019 (`f4240c4`) lo subió Matías.
- [x] 2026-12-01 (Mapa de informalidad, corrida agendada, madrugada): **Honduras** se suma al panel (EPHPM anual del INE 2021–2025, empleo informal por puesto «sin validación oficial» porque el INE no publica tasa), commit `f2d2227`: `assets/data/informality/hn/` (con `departamentos.geo.json`), `paises.json` y `_data/informality_countries.yml` (que de paso corrige `since` de Guatemala a 2013). 13 países.
- [x] 2026-11-30 (Mapa de informalidad, corrida agendada, noche): Guatemala suma la ENEI 2013–2021 como serie larga anual (quiebre declarado frente a la ENEIC), commit `536a78e`: `assets/data/informality/gt/` y `paises.json`; con el mismo push subió Bolivia EH 2012–2015 (`946ae8a`). Push desde la VM con `--no-verify` y cabecera (TRAMPAS).
- [x] 2026-11-28 (Mapa de informalidad, corrida agendada, tarde): Chile suma ingresos (promedio y mediana) y quintil de la CASEN en la serie anual, commit `c39a759`: `assets/data/informality/cl/` (con `quintil.csv` nuevo) y `paises.json` (`cl.sin_ingresos` false, `ingreso_def.cl`). Sin cambios en el HTML.
- [x] 2026-11-28 (Mapa de informalidad, sesión con Matías): Chile con la serie larga de la CASEN 2000–2024 como medida principal anual (ENE oficial superpuesta), commit `a835147`: `assets/data/informality/cl/`, `paises.json` y el HTML del panel (series ralas con tramos rectos y puntos; `ultimo_anio_v` en el meta).
- [x] 2026-11-27 (Mapa de informalidad, corrida agendada): «Comparar» del panel con selector de países (cinco al azar por defecto, selección en la URL con `paises=`; sesión con Matías del 26/11), commit `1d8d5b3`, sólo el HTML del panel.
- [x] 2026-11-26 (Mapa de informalidad, corrida agendada): México suma 2026T3 (`a1b5410`; ENOE, valida con el INEGI) y Bolivia muestra la EH 2020–2021 como rombos de referencia (`d27430d`; `paises.json` y un bloque nuevo en el HTML del panel).
- [x] 2026-11-24 (Mapa de informalidad, corrida agendada): publicados en el panel Colombia 2010– (`ba40d18`; también `_data/informality_countries.yml`), Brasil 2026T3 y Uruguay 2021 (`388aa3c`); el HTML del panel tiene un color por país, «Ocultar todos los países» y KPI ordenables por nombre y tasa total. Detalle: Changelog del Mapa.

### Nota de la reorganización del 2026-11-09 (sesión de Matías con Claude)
- Desde hoy el panel de informalidad lo mantiene el proyecto **Mapa de informalidad** (`Investigacion/mercado_trabajo_latam/proyectos/mapa_informalidad/_pipeline/`, id `mapa_inf`), no «Encuestas LATAM» (que pasó a ser Bases LATAM y ya no toca el sitio). Sigue valiendo D-01: ese proyecto sólo toca `assets/data/informality/**` y el HTML del panel.
- Unir `Changelog.md` y `Changelog-MatiPC.md`: hecho (el contenido está en `Changelog.md`; la copia está borrada en la copia local, falta el commit; barrido 29/11).

### Pedidos de Matías (vía tracker) — van primero
- [ ] **Pedido de Matías (2026-11-22, vía tracker de Bariloche en datos) — formato de TODAS las notas («News articles» / «Notas»)**: (1) la lista muestra cada nota con un resumen breve y el enlace al medio; (2) al tocar el título se abre la nota en el sitio y **arriba de todo** van dos botones: «Read the column in [medio]» / «Leer la columna en [medio]» y «Read the technical report behind the article» / «Leer el reporte técnico detrás de la nota»; (3) el botón para descargar el reporte aparece recién en la página del reporte, arriba de todo; (4) antes de publicar en inglés, revisar que la traducción no sea literal (que traslade los modismos argentinos y se lea como escrita en inglés). Aplica a «No llegar a fin de mes» y «Escuelas y demografía». Para Bariloche, el proyecto de notas deja todo listo con `notas/<nota>/codigo/al_sitio.py`; el formato de la sección es de este proyecto. Si los layouts `nota`/`reporte` necesitan campos nuevos en el front matter (p. ej. nombre y URL del medio), anotarlos en el LEEME del sitio para que Matías pueda actualizar las notas a mano y los scripts los completen. Texto literal en `_archivo/Comentarios_Matias.md` (22/11).
- [x] (Mapa de informalidad, 2026-11-10) Panel: KPI comparable (commit `aab1735`) e ingresos de Brasil y México a precios de 2026T2 (commit `82bbc1a`). Sólo `assets/data/informality/**` y el HTML del panel.
- [x] (Mapa de informalidad, 2026-11-12) Panel: ingresos de Argentina y Costa Rica a precios de 2026T2 (commit `4acfd8d`). Sólo `assets/data/informality/ar|cr/**`.
- [x] (Mapa de informalidad, 2026-11-17) Panel: suma Perú (ENAHO anual, commit `1f562df`); el HTML muestra años en los países anuales (`q` = 0). Sólo `assets/data/informality/pe/**`, `paises.json` y el HTML del panel.
- [x] (Mapa de informalidad, 2026-11-20) Panel: suma Colombia (GEIH del DANE, 2022T1–2026T3; commits `8a01bc5` y `46217bd`). Sólo `assets/data/informality/co/**`, `paises.json` y `_data/informality_countries.yml`.
- [x] (Mapa de informalidad, 2026-11-21) Panel: nota de qué incluye el ingreso de cada país (especie y autoconsumo o sólo monetario; commit `b61800d`). Sólo `paises.json` y el HTML del panel.
- [ ] *(29/11: nota, reportes y layouts subidos por Matías el 23/11, commit `b42800a` con push; **falta sólo** sumar «Bariloche en datos» a `_data/projects_*.yml`.)* *(Avance 18–20/11, desde «Bariloche en datos»: nota v4.6 y páginas de reporte `es/notas/bariloche-escuelas-reporte.md` y `articles/bariloche-schools-report.md` ya están en el repo, sin commit ni push; falta revisar en la vista previa, sumar «Bariloche en datos» a `_data/projects_*.yml` y que Matías haga el push.)* Pedido de Matías (2026-11-13, comentario del ESTADO): Subir el reporte técnico «Escuelas y demografía» de Bariloche (castellano e inglés) desde Documents/Investigacion/Bariloche Data/notas/2026-10_escuelas-y-demografia/sitio/ siguiendo su LEEME.md (qué copiar y qué archivos de la v2 NO); sumar «Bariloche en datos» a _data/projects_es.yml y projects_en.yml. Sólo el reporte (la nota va a un diario, D-12 de Bariloche). No publicar sin el visto final de Matías si el LEEME lo pide. (Pedido desde Bariloche, 11/11; OK de Matías a la v3.1 el 10/11.)
- [x] 2026-11-19 (Mapa de informalidad): Uruguay con el criterio del puesto como medida principal y el no registro superpuesto (commit `4aa7370`; sólo `assets/data/informality/uy/` y `paises.json`).
- [x] 2026-11-19 (Mapa de informalidad): el panel suma **Uruguay** (ECH anual del INE, 2006–2020 y 2022–2025; no registro a la seguridad social, 51/51 contrastes clave). Commit `ca022db` (`assets/data/informality/uy/`, `paises.json`, `_data/informality_countries.yml`); probado con Playwright en el sitio publicado, sin errores.
- [x] 2026-11-18 (Mapa de informalidad): el panel suma **Bolivia** (ECE trimestral del INE, 2015T4–2026T1; 102/102 contrastes clave). Commit `5ade429` (`assets/data/informality/bo/`, `paises.json`, `_data/informality_countries.yml`). Nada que hacer en el sitio; la miniatura del panel (M2 del Mapa) sigue pendiente.
- [x] 2026-11-14 (sesión con Matías): «No llegar a fin de mes» subida (v7 + nota completa ES/EN + enlace a El Economista), commit `53f1d94`. Detalle en el Changelog.
- [x] 2026-11-06 (tarea Encuestas LATAM): el panel de informalidad suma el 2T2026 de Argentina (EPH; 45,0 % = INDEC). Commit `41c81ea`. Nada que hacer en el sitio.
- [x] 2026-11-04 (tarea Encuestas LATAM): versión en castellano del panel revisada con Playwright: mismas funciones que la inglesa (tabla y Observaciones incluidas). Commit `191fd2a`: el panel embebido ya no pide `null/…` al cargar.
- [ ] Pedido de Matías (2026-10-30, comentario del ESTADO): (1) Fotos de Google Play (AraucariaSpotter): las actuales son de versiones viejas sin las funciones nuevas. Reemplazarlas por capturas nuevas (hay capturas de WhatsApp del 22/10 en este _pipeline), recortando la barra superior con la hora del teléfono. (2) Dashboard de informalidad: agregar salarios en base 100 = 2016 para comparar el crecimiento entre países (las monedas son distintas) y sacar la categoría «Trabajador sin remuneración», que siempre es informal y sólo ocupa espacio. La parte (2) también quedó como pedido en el ESTADO de Encuestas LATAM, que actualiza el dashboard.

- [x] (2026-11-01, Encuestas LATAM) Paraguay en el panel: resuelto por `b1bd473` (3/11), las páginas y la miniatura toman la lista de `_data/informality_countries.yml`. Cerrado en el barrido del 08/11.

*(Abiertos arriba. Un ítem que se cierra se reduce a una línea y el detalle se archiva.)*

- **03/11 (bases LATAM, con Matías): textos del panel y miniatura sin lista de países a mano** (commit `b1bd473`): `dashboard.md`, `es/panel.md`, `projects.md`, `es/proyectos.md`, `_data/projects*.yml` y `assets/img/shot-dashboard.jpg`, pedido explícito de Matías aunque está fuera de D-01. La lista de países y fuentes sale de `_data/informality_countries.yml` (generado desde `paises.json`: no editar a mano).

- **03/11 (tarea de bases LATAM): Paraguay, series anuales del panel desde 2008** (EPH anual 2008–2016 + EPHC; quiebre 2016|2017 explicado en el texto; commit `6314685`, sólo `assets/data/informality/**`). Si la página del dashboard dice que Paraguay empieza en 2017, actualizarla.
- **02/11 (tarea de bases LATAM, pedido de Matías): el filtro «Región» del panel muestra regiones geopolíticas** en vez de urbano/rural (Brasil, México, Costa Rica, Ecuador, Paraguay; commit `a034dab`, sólo `assets/data/informality/**`). Si la página del dashboard describe el filtro como urbano/rural, actualizarla.

- **30/10 tarde (tarea de bases LATAM): dashboard de informalidad, commit `a95ff56`** (sólo `assets/dashboards/argentina_informality_dashboard.html`): «Trabajador/familiar sin remuneración» queda sólo para horas trabajadas (fuera de la tasa y del ingreso, en el filtro y en el desglose, en país y en comparación); horas formal e informal de una sola serie, en dos colores. Lo del pedido (2) que falta (salarios base 100 = 2016) sigue en la cola de Encuestas LATAM.

- **01/11 (tarea de bases LATAM, pedido de Matías): Ecuador con 2020** (diciembre 2020, con aviso en «Disponibilidad»: pandemia y factores recalculados por el INEC; sector informal 0,5 pp debajo de lo publicado). `assets/data/informality/ec/` y `paises.json`.
- **01/11 (tarea de bases LATAM, pedido de Matías): Ecuador muestra empleo informal en indicadores, ranking por sector, mapa y comparación** (no el sector informal del INEC, que queda como superposición con su aclaración). Cambio en el dashboard: `measOf(x)` lee `meas_main` de `paises.json` (por defecto 1). Commit en el Changelog del proyecto de bases.
- **31/10 (tarea de bases LATAM): Ecuador ahora con serie larga 2007–** (commit `77a7a84`: `assets/data/informality/ec/` y `paises.json`; 2007–2019 = ronda de diciembre, 2021– = bases anuales, 2020 sin dato).
- **30/10 (tarea de bases LATAM): Ecuador entró al panel de informalidad** (commit `0286e31`: `assets/data/informality/ec/` y `paises.json`, quinto país; mapa por provincia). La miniatura y los textos del sitio que dicen «cuatro países» quedaron viejos: rehacerlos.

- **CERRADO 28/10: textos y miniatura del panel con los cuatro países** (Brasil y México entraron
  el 20 y el 27/10). Ver Changelog.

### Bloqueado por Matías

- **B3 — RESUELTO 28/10: el informe de Costa Rica está en revisión editorial de la OIT**; figura como «forthcoming», sin PDF hasta que salga. Antes: (to-do 2). Hoy está descrito sin PDF. Ojo: el
  PDF estaba versionado en el repo, que es público; el 19/10 salió del repo (sigue en el
  historial de git).
- **B8 — La carpeta vieja de `Documents\GitHub\...`.** Pedí permiso para borrarla y me lo denegó el
  clasificador de la sesión. Son 30 segundos a mano (to-do 4).

### Abiertos

- **S1 — CERRADO: Google indexó el sitio.** La inspección de URL del 14/10 a la noche devuelve «La
  URL está en Google» y «La página está indexada», con rastreo y canónica correctos. Google lo
  descubrió desde el **repositorio de Nottingham** y desde el **CV del IIEP**, no desde el sitemap.
  Queda sólo pedir la reindexación, porque el último rastreo (15:23) es anterior al castellano, a
  «Some pictures» y a la intro nueva. El sitemap da «Error temporal de procesamiento», que es
  pasajero: el archivo está sano, comprobado desde fuera.
  **Lección para no repetir:** durante la corrida 4 concluí que el sitio no estaba indexado a
  partir de la herramienta de búsqueda de la sesión, que no es Google. La conclusión fue
  equivocada. Search Console es la única fuente válida para esto.
- **S5 — Links entrantes.** Estado al 14/10 de noche: **enlazan** el repositorio de Nottingham
  (lo reveló la inspección de URL), el CV del IIEP y su página, ORCID, y el «Homepage» de Scholar.
  **uu.nl quedó hecho el 15/10**: perfil completado en neerlandés e inglés desde el editor de
  Solis, con el enlace al sitio como `<a href>` real, verificado en las dos versiones públicas. LinkedIn no cuenta, sus
  enlaces son `nofollow`.

- **S11 — CERRADO.** Matías revisó las descartadas y sumó 13 al sitio (quedaron 259). Las carpetas
  de `personal/_revisar_fotos/` se borraron y el zip de Instagram también.
- **S8 — ¿«Things I've built» es el nombre bueno?** Es la decisión que tomé esta corrida sobre la
  duda del punto 6. Descarté «Data projects» porque Araucaria no es un proyecto de datos en el
  sentido en que lo es el dashboard, y porque suena a categoría de portfolio. Si no le cierra, el
  cambio es una línea en `_includes/header.html` y otra en `projects.md`.
- **S12 — El About en castellano es una traducción, no un original.** Matías escribió el personal
  statement en inglés y lo va a reescribir él. Cuando lo haga, hay que volver a traducir
  `es/sobre-mi.md`, que hoy sigue al inglés párrafo por párrafo.
- **S10 — El About le habla a un empleador.** Es la versión original, tal como la pidió, y la va a
  trabajar él. Mientras tanto el sitio tiene un texto que dice «If I were on the hiring side of the
  equation», lo que choca con D-03 (la búsqueda es implícita). No tocarlo sin que él avise.
- **S9 — Roles de docencia.** Matías dijo que da clase y tutoriales «en muchos» pero no cuál en
  cuál. La página hoy lo dice en general, en el standfirst. Si quiere el rol por módulo, hay que
  preguntárselo.
- **S13 — Sumar países al panel → pasa al proyecto del panel.** Costa Rica está al día
  (2026T2). Lo que queda (correr Stata, México y los demás, la ECH de 2027) vive desde el 19/10
  en el `ESTADO.md` de `mercado_trabajo_latam\_pipeline\ (mudado el 2026-10-19)`. Acá sólo queda **la
  miniatura** cuando entre el tercer país, y cualquier texto de página que ese proyecto pida.
- **S4 — CERRADO 04/11: la sección existe como «Notas / Commentary»** (notas en diarios + reporte técnico; ver D-26). Lo de abajo queda como idea: **Primera nota para `/notes/`.** Las conclusiones del meta-análisis en castellano llano,
  600-900 palabras. Faltan otras dos para encender la sección.

### Cerrados

- **S2 — El panel de informalidad.** Cerrado 15/10, corrida 5: datos separados del HTML en ocho
  archivos columnares, interfaz con el sistema del sitio, embebido que no atrapa el scroll, y los
  tres errores de datos corregidos. Lo que quedaba de «sumar países» pasó a S13.
- **S6 — Alt text de las fotos.** Cerrado 15/10 por decisión de Matías: las quiere como están.
- **B10 — El perfil de uu.nl.** Cerrado 15/10: Matías apretó «Profieltekst EN naar puur».
- **B11 — Costa Rica.** Fuera de la lista por pedido de Matías el 15/10: avisa él cuando la OIT
  conteste.

- **B7 — El zip de Instagram.** Cerrado 14/10: Matías lo bajó y se procesaron las 379 fotos.
- **S3 — Limpieza del repo.** Cerrado 14/10: 1,4 GB → 375 MB, borrando la caché muerta de Git LFS.
- **S7 — Líneas CRLF.** Cerrado 14/10: `.gitattributes` nuevo y restos de al-folio eliminados.
- **B4 — Versiones finales de los papers.** Cerrado 14/10: Matías confirmó que las tres son finales.
- **B9 — Los siete manuales de curso.** Cerrado 14/10: contestó cuáles dicta y en qué período.
- **B1/B2 — Pushear y el token.** Cerrado 14/10. Desde la VM del puente hay que usar
  `git push --no-verify`.
- **B5 — El paper del GEP.** Cerrado 14/10: GEP Research Paper 2026/06, con María García-Vega.
- **B6 — ORCID.** Cerrado 14/10: perfil completo, sección por sección.
- **La mudanza de la carpeta.** Cerrada 14/10: el repo vive en OneDrive, verificado con `git fsck`.
- **R1 — Reconocimiento** y **R2 — Pipeline creado.** Cerrados 13/10.
- **R3 — Backup de la versión vieja.** Cerrado 13/10: tag `v1-academic-jmp-2025`, rama
  `backup/v1-academic-jmp-2025` y `_archivo/snapshot_contenido_v1_20261013.tar.gz`.

---

## DECISIONES TOMADAS

*(Se anotan acá para no rediscutirlas. Cada una con fecha y de quién salió.)*

**2026-11-04, con Matías (reemplaza D-15):**

- **D-26 · Notas.** La sección se llama «Notas de interés» en castellano y «News articles» en inglés (elección de Matías, 4/11; URLs `/es/notas/` y `/articles/`, con `/commentary/` y `/notes/` redirigidas). Una sola columna centrada de 48rem: texto, figuras, cuadros y mapa del mismo ancho y va en el menú desde ya, con dos piezas. Cada pieza: resumen de la nota + enlace al diario + reporte técnico completo + PDF, en los dos idiomas. El texto completo de la nota en el sitio (y su traducción al inglés) sólo después de que salga en el diario y si el medio lo acepta. Salió en El Economista el 13/11 (`outlet.url` completado el 14/11; el sitio lleva la nota completa y su traducción por pedido de Matías).

**2026-10-13, respondidas por Matías en el chat (preguntas 1, 16, 3 y 19 del cuestionario):**

- **D-01 · Público.** Los dos primeros son **organismos internacionales** (OIT, BM, OCDE, BID,
  CEPAL) **e institutos holandeses de política** (CPB, SCP, SEO, Ecorys, DNB, TNO). Lo académico
  queda presente pero **no manda**. Consecuencia directa: la home no abre con papers, abre con
  posicionamiento y con productos; los dos proyectos (dashboard y Araucaria) suben; el JMP deja de
  llamarse JMP.
- **D-02 · Registro visual.** **Editorial + cálido**: serif de lectura, columna angosta, mucho
  aire, un verde profundo sacado de sus propias fotos de montaña, proyectos como tarjetas con
  imagen. Nada de azul institucional, nada de modo oscuro automático, tipografías autoalojadas.
- **D-03 · Búsqueda de trabajo: implícita.** El sitio **no** dice que está buscando. CV al día,
  perfil orientado a política, y la señal de disponibilidad va por el ajuste privado de LinkedIn.
  Nada de «open to opportunities» en la web.
- **D-04 · Stack: Jekyll propio y mínimo**, en el mismo repo y en GitHub Pages. Se borra la demo de
  al-folio entera, se escriben ~5 layouts a medida, sin plugins salvo `jekyll-sitemap` y
  `jekyll-feed`. Esto además es la mitad del arreglo de Google (ítem S1).

**2026-10-14, del cuestionario contestado (preguntas 2 y 4-22):**

- **D-05 · El objetivo del sitio, en una sola frase:** que un ex colega lo encuentre y lo invite a
  una consultoría. Es el criterio con el que se resuelve cualquier duda de jerarquía.
- **D-06 · Matiz sobre el público:** en los organismos internacionales el primer contacto no es
  RRHH, es alguien que ya lo conoce. El sitio no tiene que convencer a un desconocido desde cero:
  tiene que **recordarle a alguien que ya lo conoce qué sabe hacer**, y ser fácil de reenviar.
- **D-07 · Dominio:** se queda en `matiasgolman.github.io` por ahora. Revisar cuando el sitio tenga
  contenido propio acumulado y notas publicadas.
- **D-08 · Idiomas:** inglés + una página `/es/`. No bilingüe completo.
- **D-09 · Posicionamiento:** economista laboral con **amplitud explícita** — el sitio dice que el
  método viaja a desigualdad, pobreza, migración, salario mínimo, educación, política industrial.
- **D-10 · Papers:** fuera la etiqueta «job market paper». Los tres son working papers.
- **D-11 · PDFs:** una sola versión estable de cada uno, con nombre que no cambia nunca más
  (`golman-ai-personality-traits.pdf`, etc.). Las 15 versiones viejas, borradas.
- **D-12 · Dashboard:** se queda como está (es la versión final, 73 MB). Mejorarlo —interfaz, datos,
  más países— es un proyecto aparte, **no en esta conversación**. Anotado como ítem S2.
- **D-13 · Araucaria:** URL buena `https://araucaria-spotter.vercel.app/`. *(La página vieja
  apuntaba a `araucaria-spotter-eyna.vercel.app`, que quedó obsoleta.)*
- **D-14 · Fotos:** sección propia, pero **apagada** hasta que haya fotos. No «fotógrafo»: viaje y
  naturaleza. Instagram público queda linkeado en el pie.
- **D-15 · Notas:** se llama «Notes», existe, y **no se linkea hasta que haya tres textos**.
  Primer texto acordado: las conclusiones del meta-análisis en castellano llano.
- **D-16 · Nada que ocultar**, pero el CV público pasa a ser el nuevo (sin teléfono, dirección
  Utrecht).
- **D-17 · «Personal statement» → «About»**, conservando casi todo el texto y sacando el marco de
  postulación. Se agregó la línea de apertura a proyectos.
- **D-18 · Docencia:** Utrecht arriba, Nottingham condensado, premios conservados.
- **D-19 · CV:** página HTML + botón de descarga del PDF.
- **D-20 · Foto:** la actual, chica, al costado del titular.
- **D-21 · Modo oscuro: SÍ** (sigue al sistema + botón). Matías tenía razón; la objeción original
  era de costo de mantenimiento y con tokens de color ese costo no existe.
- **D-22 · Analítica:** GoatCounter, sólo si es gratis. Pendiente de que Matías cree la cuenta.
- **D-23 · Ritmo:** aprobar antes de publicar durante el rediseño, con preview. Después, autónomo.

**2026-10-19, del comentario de Matías (corrida 8):**

- **D-24 · El panel de informalidad es un proyecto aparte.** Datos, limpieza, países y la tarea
  agendada van al proyecto «Panel de informalidad LATAM», que sólo toca
  `assets/data/informality/` y el HTML del panel. Las páginas siguen acá.
- **D-25 · El panel no dice «para la OIT».** Nació de una consultoría para la oficina de la OIT
  en Argentina, que autorizó a Matías a mostrar su versión; no se sabe si la OIT hará la suya.
  Se presenta como proyecto independiente, con la consultoría mencionada sin nombre.
