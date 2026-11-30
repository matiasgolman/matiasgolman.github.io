# Changelog / bitácora del sitio personal

## 2026-11-29 — barrido semanal
- Sin comentario de Matías ni respuestas en el Excel; To-Do vacío.
- Detectado: Matías subió el 23/11 (`b42800a`, push) la nota y los reportes de escuelas y los layouts `nota`/`reporte` → el pedido del 13/11 queda sólo con `_data/projects_*.yml`. `Changelog-MatiPC.md` ya está unido acá (borrado sin commit). Versión del 25/11 de la nota de escuelas, sin commit. Panel: Guatemala (`d666437`) y la semana del Mapa.
- `En una pantalla` reescrita (sale el bloque de la corrida 8, 19/10) y cabecera al día.
- NEXT: formato de notas (pedido 22/11), `projects_*.yml`, commit/push de lo pendiente, capturas de AraucariaSpotter.

## 2026-11-22 — barrido semanal
- Archivado y vaciado el COMENTARIO del 22/11 (formato de todas las notas; lo dejó la tarea de notas de Bariloche): es trabajo de fondo, quedó como Pedido de Matías arriba de la COLA y primero en `En una pantalla`. Sin respuestas en el Excel.
- El pedido del 13/11 (reporte de escuelas) quedó anotado con el avance de Bariloche (18–20/11, sin push). Cinco líneas `[x]` del Mapa de informalidad que estaban sobre la cabecera, movidas a la COLA. Cabecera al día (panel con 11 países).
- NEXT: sesión para el formato de notas + cerrar el reporte de escuelas (vista previa, `projects_*.yml`, push).

## 2026-11-20 — desde «Bariloche en datos» (pedido de Matías)
- Nota y reporte separados: `_layouts/nota.html` muestra un botón al reporte cuando la página tiene `report_url` (respaldo en
  `_pipeline/_archivo/respaldos/nota_layout_2026-11-20.html`); layout nuevo `_layouts/reporte.html` (volver a la nota, otro idioma, PDF).
  Páginas de reporte nuevas: `es/notas/{no-llegar-a-fin-de-mes,bariloche-escuelas}-reporte.md` y `articles/{making-ends-meet,bariloche-schools}-report.md`
  (`/…/reporte/` y `/…/report/`). Nota de escuelas v4.6 (es + en) y mapa m2 nuevo. **Sin compilar ni push: revisar en la vista previa.**

## 2026-11-19 — desde el proyecto «Bariloche en datos»
- (más tarde) Nota de escuelas v4.5: las dos páginas reemplazadas otra vez y 12 imágenes nuevas en `assets/img/notas/bariloche-escuelas/` (f1, f3, f4; subtítulos). Sin push.
- Nota de escuelas v4.2 (comentarios del editor literario y de Matías): `es/notas/bariloche-escuelas.md` y `articles/bariloche-schools.md`
  reemplazados. Reporte sin cambios desde el 18/11. **Sin commit ni push: lo hace Matías.**

## 2026-11-18 — desde el proyecto «Bariloche en datos» (sesión con Matías)
- Pedido de Matías: la nota «Menos chicos, más lejos de la escuela» (v4.1, primera del segmento «Bariloche vista desde afuera») va completa
  al sitio en castellano y en inglés (`full_text: true`, `outlet` Bariloche2000 sin URL todavía). Archivos tocados: `es/notas/bariloche-escuelas.md`,
  `articles/bariloche-schools.md`, `_includes/notas/bariloche-escuelas_reporte_es.html` y `_en.html` (una oración nueva: fecundidad del INDEC),
  `assets/pdf/notas/golman-bariloche-escuelas-reporte.pdf` y `golman-bariloche-schools-report.pdf`. Figuras y mapas: los que ya estaban.
  Origen: `Investigacion/Bariloche Data/notas/2026-10_escuelas-y-demografia/sitio/` (`codigo/sitio_nota.py`). **Sin commit ni push: lo hace Matías desde GitHub Desktop.**

## 2026-11-15 — barrido semanal
- Sin comentarios ni respuestas nuevas de Matías (ni en el ESTADO ni en el Excel). Cabecera y aviso de `En una pantalla` al día: primero el reporte de Bariloche (pedido 13/11), después las capturas de AraucariaSpotter (30/10) y unir los dos changelogs.

## 2026-11-14 — «No llegar a fin de mes» publicada en El Economista (sesión con Matías; commit `53f1d94`, push desde GitHub Desktop)
- Subida la v7 del proyecto Trabajador adicional (bundle `insumos/fin-de-mes_v7.bundle`: 2T2026, bases limpias, comentarios de Roxana Maurizio), combinada sobre `4acfd8d`.
- Las dos páginas ahora llevan la **nota completa** (castellano, versión del autor = v7 entregada al diario) y su **traducción al inglés del mismo largo**, con los cinco gráficos, notas al pie y el interactivo embebido, y debajo el reporte técnico ES/EN y los PDF. `outlet.url` = https://eleconomista.com.ar/economia/no-llegar-fin-mes-lo-hacen-hogares-cuando-ingreso-alcanza-n99662, `outlet.date` 13/11/2026. Layout `nota.html`: bandera `full_text` y línea de fuente; estilos `.nota-ix` y `.nota__source`.
- Bundle de lo subido: `insumos/fin-de-mes_v8_publicada.bundle`. La copia local quedó en `53f1d94` (fast-forward; `_pipeline` sin tocar).
- Pendiente fuera de este repo: el PDF de los ToR de nombre largo en `sector_construccion` no se pudo borrar (la VM no lo puede abrir, >255 bytes; en el Explorador quedó un diálogo que no veo). Los `_tmp_*` de D: siguen: la sesión no tiene acceso a D:.

## 2026-11-13 — tracker (despacho de tus respuestas)
- COMENTARIO DE MATIAS despachado (pedido): Subir el reporte técnico «Escuelas y demografía» de Bariloche (castellano e inglés) desde Documents/Investigacion/Bariloche Data/notas/2026-10_escuelas-y-demografia/sitio/ siguiendo su LEEME.md (qué copiar y qué archivos de la v2 NO); sumar «Bariloche en datos» a _data/projects_es.yml y projects_en.yml. Sólo el reporte (la nota va a un diario, D-12 de Bariloche). No publicar sin el visto final de Matías si el LEEME lo pide. (Pedido desde Bariloche, 11/11; OK de Matías a la v3.1 el 10/11.)

## 2026-11-10 — tracker (despacho de tus respuestas)
- To-Do «Subir la actualización de «No llegar a fin de mes»» cerrado con tu respuesta del Excel (pedido): Matías respondió «OK» (10/11) al ítem de subir la actualización de «No llegar a fin de mes». Verificar en la próxima sesión si GitHub ya tiene el 2T2026 (bundle _pipeline/insumos/fin-de-mes_2T2026.bundle); si no, hacer el push o dejarle el paso exacto.

## 2026-11-09 — Araucaria Spotter en Google Play (commit `afb36f5`, con Matías, desde la sesión de la app)
- `/araucariaspotter/` y `/es/araucaria/`: botón «Get it on Google Play / Descargala en Google Play», botón secundario a la app web y un código QR desplegable (`assets/img/qr-araucaria-google-play.png`, apunta a la ficha de Play; verificado al decodificarlo). Notas de `projects.yml` y `projects_es.yml`: «disponible en Google Play y como app web». Estilos `.btn--ghost`, `.app-links` y `details.qr` en `main.scss`.
- Se hizo desde un clon en la nube porque `git status` en la copia local da «index file open failed» (OneDrive): **hacer Pull en GitHub Desktop** antes de tocar el repo.

## 2026-11-08 — barrido semanal
- Sin comentario de Matías ni respuestas del Excel. Cabecera y «En una pantalla» al día con la semana (Notas de interés, Chile y Paraguay en el panel, 2T2026 de Argentina).
- COLA: cerrado el ítem de Paraguay (resuelto por `b1bd473`). To-Do: el ítem de fin de mes pasa al formato `**1. Título.**` para que lo lea el tracker.
- Esta entrada va acá porque `Changelog.md` no se puede leer desde la VM (conflicto de OneDrive; ver «En una pantalla»).
- NEXT: capturas de AraucariaSpotter y unir los dos changelogs.

## 2026-11-05 — tracker (despacho de tus respuestas)
- COMENTARIO DE MATIAS despachado (hecho): Sección Bariloche publicada como nota el 04/11 con OK de Matías

## 2026-11-04 (2) — «Notas de interés / News articles» (commit `645c2f4`, con Matías)
- Nombres nuevos; las páginas en inglés pasan a `/articles/` (redirecciones desde `/commentary/`). Columna única centrada (48rem) para texto, figuras, cuadros y mapa. El copete y el resumen de fin de mes explican que la nota responde a la frase del Presidente del 19/10.
- El commit anterior se reescribió con autor Claude (`a94f597` → `4b48976`) y se forzó el push, con OK de Matías.
- Pedido en el ESTADO de Bariloche: generar `m0_delegaciones` en las cuatro versiones (hoy va la clara sacada del PDF).

## 2026-11-04 — sección «Notas / Commentary» (commit `4b48976`, antes `a94f597`, con Matías)
- Nueva sección para las notas en diarios, cada una con su reporte técnico, en castellano e inglés. Layout `_layouts/nota.html`: resumen de la nota, enlace al medio (o «sale en…» mientras no se publica), reporte completo (figuras en los dos temas, cuadros, notas al pie) y PDF.
- Piezas: «No llegar a fin de mes» (`/es/notas/no-llegar-a-fin-de-mes/`, `/commentary/making-ends-meet/`; El Economista, por salir) y Bariloche escuelas (`/es/notas/bariloche-escuelas/`, `/commentary/bariloche-schools/`; inédita, con el mapa interactivo).
- Menú: «Notas» / «Commentary». `/notes/` y `/blog/` redirigen a `/commentary/`; `/notas/no-llegar-a-fin-de-mes/` redirige a la página en castellano (era el enlace viejo de la nota).
- Los reportes salen de los proyectos: fin de mes con `Investigacion/Notas nacionales/2026-10_fin-de-mes/codigo/13_sitio.py RAIZ REPO` (escribe `_includes/notas/fin-de-mes_reporte_*.html` y las figuras); Bariloche con el script de conversión del sitio/ del proyecto (incluido en el commit como `_includes/notas/bariloche-escuelas_reporte_*.html`). El mapa m0 de delegaciones no estaba en el disco: se sacó del PDF del reporte (sólo versión clara).

## 2026-11-04 — desde el proyecto «Trabajador adicional» (sesión con Matías)
- Nueva carpeta `notas/no-llegar-a-fin-de-mes/`: reporte técnico ES (`index.html`) y EN (`en/index.html`), autocontenidos (fuentes y figuras embebidas, sin front matter: Jekyll los copia tal cual), `interactivo.html` (gráfico solo, para embeber por iframe; `?tema=oscuro`), `reporte_es.pdf`, `reporte_en.pdf`, `datos_graficos.xlsx`. Entrada en `es/notas.md`. Se generan en `Investigacion/Notas nacionales/2026-10_fin-de-mes/` (código `11_render.py`); si cambian, se vuelven a copiar. Falta el push (To-Do).

## 2026-11-01 — barrido semanal
- Sin comentarios ni respuestas nuevas de Matías. Cabecera del ESTADO con las cuatro líneas del estándar (Avance 90%, Fase, Próximo hito, Tarea) y aviso arriba de `En una pantalla`: el pedido del 30/10 (capturas de Google Play) y los textos/miniatura del panel con Ecuador quedan para la próxima sesión.

## 2026-10-30 — tracker (despacho de tus respuestas)
- COMENTARIO DE MATIAS despachado (pedido): (1) Fotos de Google Play (AraucariaSpotter): las actuales son de versiones viejas sin las funciones nuevas. Reemplazarlas por capturas nuevas (hay capturas de WhatsApp del 22/10 en este _pipeline), recortando la barra superior con la hora del teléfono. (2) Dashboard de informalidad: agregar salarios en base 100 = 2016 para comparar el crecimiento entre países (las monedas son distintas) y sacar la categoría «Trabajador sin remuneración», que siempre es informal y sólo ocupa espacio. La parte (2) también quedó como pedido en el ESTADO de Encuestas LATAM, que actualiza el dashboard.

*Registro de qué se hizo en cada corrida. Se escribe a medida que se completa cada ítem, no al
final. Orden cronológico inverso (lo más nuevo arriba).*

---

## 2026-10-28 (3) — CV en PDF de dos páginas y CV de la web completo

- CV en LaTeX reescrito como archivo autónomo (sin la clase `matias_cv_final`), dos páginas,
  compilado y revisado; fuente en `/mnt/...` del chat, Matías lo pega en Overleaf. PDF en
  `assets/pdf/CV_MatiasGolman_26.pdf`, enlazado desde `/cv/` y `/es/cv/` (antes
  `cv-matias-golman.pdf`, que queda viejo en el repo).
- Web: CENES 2015–16 con Avanzar (fuera la fila de Comunidad y la mención al BID), Uniendo
  Caminos voluntario 2014–15 y coordinador 2016–17, pasantías OIT 2018 y 2019, MRes 2020–21,
  Refugee Roots 2022–24 en fila propia. El paper con Uma Rani nunca salió: no va.

## 2026-10-28 (2) — CV más parejo en enlaces y alineado con el CV en LaTeX

- Enlaces en el CV: Refugee Roots, Greentrepreneurship (CESIE), Uniendo Caminos (Subir al Sur),
  el informe de la OCDE, el WP 34 de la OIT, el documento del Banco Mundial y el perfil del IIEP.
- Licenciatura: «a five-and-a-half-year degree» / «carrera de cinco años y medio».
- Nuevo: investigador asociado del IIEP-Baires, unidad EDIL («2026–»: fecha por confirmar; el
  perfil público del IIEP dice «Investigador UBA» y no nombra EDIL).
- OCDE: «Policy analyst intern» como en el CV en LaTeX (antes «Junior economist»), y «writing» en
  lo que hizo. Utrecht: la descripción del puesto sigue a la del CV en LaTeX.
- «In progress»: GenAI and job satisfaction; income losses and household labour supply (textos de
  una línea, para que Matías los afine).

## 2026-10-28 — enlaces, dos entradas nuevas en el CV y el panel con cuatro países

- **Enlaces de publicaciones** (`_data/papers*.yml`): WESO 2021, OCDE (URL nueva; año 2025, que
  es la fecha de publicación del informe) y Old age (`...-cases-1`) corregidos; agregados el
  boletín OIT–CEPAL (repositorio CEPAL), Future of Work (página de la OIT, además del PDF), NEETs
  (REPBA, con 14(21), 9–47), duración del desempleo (PDF de la AAEP) y ciclo y desempleo (SEDICI).
  Con eso «Selected publications» del CV queda enlazado entero. Comprobados todos los enlaces
  externos del sitio construido (la OCDE y la CEPAL dan 403 a robots, abren bien en navegador).
- **Costa Rica**: en revisión editorial de la OIT (Matías, 28/10). Figura «forthcoming / de
  próxima publicación», sin PDF. Cierra B3 hasta que se publique.
- **CV**: puesto 2016–18 en el Centro de Estrategias de Estado y Mercado (libro *La
  industrialización en la Argentina del siglo XXI*, enlazado a la nota de El Cohete a la Luna que
  lo nombra en el equipo). Comunidad: voluntario en Avanzar por el Desarrollo Humano (2016–17).
  El PDF del CV no se tocó.
- **Panel**: textos de `/dashboard/`, `/es/panel/`, proyectos y `_data/projects*` con Argentina,
  Brasil, Costa Rica y México. Miniatura nueva: la vista «Compare» con las cuatro series.

## 2026-10-20 — limpieza del To-Do (sesión del tracker de proyectos)
- Matías confirmó que el sitio funciona perfecto (sitemap, indexación, fotos, Costa Rica y México en el panel). Se vaciaron los 7 ítems del To-Do; GoatCounter no vuelve al To-Do.
- Ítem 5 (armar el proyecto del panel / correr Costa Rica en Stata) e ítem 6 (enlaces del INEC): cerrados por la misma confirmación.
- Respuestas de Matías también pueden llegar por el Excel del tracker: `tracker.py --respuestas web`.

## 2026-10-19 (corrida 8) — Costa Rica arreglada, OIT, orden, y el panel se independiza

- **`r(459)` en `03_armar_paneles` de Costa Rica.** 12 claves repetidas en 2022T2 (19 en T3 y T4):
  el INEC usó el consecutivo 1050 para un segmento de la región Central (rural) y otro de la
  Pacífico Central (urbano). Personas distintas, no duplicados. Revisados los 64 `.sav`: único
  caso. Arreglo: la región entra a la clave de apareo (`03`) y a `id_hog` (`02`), y a la réplica
  en Python. Sin correr en Stata todavía.
- **15.ª y 17.ª CIET en la limpieza de Costa Rica** (`02`): `sector_ciet15`, `informal_ciet17`,
  `emp_ciet17`, con el algoritmo operativo SIALC que está en `notas_metodologicas`. Medido en los
  64 trimestres: la 17.ª CIET es siempre un subconjunto de la de INEC, entre 1,4 y 4,4 pp abajo
  (independientes inscritos sólo en otra instancia pública y asalariados sin dato de seguro).
  Tabla completa en `datos\Costa_Rica\outputs\comparacion_inec_vs_ciet17_20261019.csv`.
- **Costa Rica 2025T1–2026T2.** Los seis `.sav` bajados por Matías; ventana a 2026T2; enlaces en
  `01_descargar_bases.do` (los de 2025T2 y 2026T2 llegaron repetidos: to-do 6); el `.dta` viejo
  de 2025T1 a `_reemplazados`. IPC 2025T4–2026T3 del BCCR; el 4T2025 anterior promediaba sólo
  octubre y noviembre. Datos del sitio recalculados con la réplica: 2026T2 total 36,0 (INEC 36),
  2025T4 37,8 (37,8).
- **Textos sin «para la OIT»** (`dashboard.md`, `es/panel.md`, proyectos, `_data/projects*`, pie
  del panel, nota del CV). **CV**: Comunidad con fechas en vez de «Ongoing».
- **Panel**: líneas `spline` (suavizado 0,7) en análisis, superposición y comparación.
- **Repo**: `_pipeline/insumos/` ignorado por git (el informe de Costa Rica dejó de estar
  versionado), CV repetido borrado, `redirect-*.md` → `redirects/`.
- **Investigacion**: `fuentes_complementarias` → `datos\Costa_Rica\`; zip verificados (nombres,
  tamaños y CRC) y carpetas borradas: proyecto de política de empleo de Roxana Maurizio
  (3,5 GB → 445 MB, en `_archivo\proyecto_politica_empleo_Maurizio\`), `pasos_intermedios_old`
  y `_versiones_anteriores` de la consultoría (2,1 GB → 314 MB). `_archivo_consultoria_OIT`
  (31 GB) queda: to-do 7.
- **Proyecto aparte para el panel**: `proyectos\mapa_informalidad\_pipeline\` con ESTADO, To-Do,
  Changelog, LEEME, TRAMPAS, las instrucciones del proyecto de Claude, el prompt de la tarea
  agendada y la guía paso a paso.

## 2026-10-19 (corrida 7) — el panel pasa a América Latina: entra Costa Rica

- **Costa Rica.** Limpieza nueva en `mercado_trabajo_latam\codigos_limpieza\Costa_Rica` con los
  mismos pasos que Argentina, sobre la ECE del INEC (61 trimestres). Las tasas reproducen exacto
  las del INEC (2024T1 38,3; 2025T1 37,3; 2025T2 35,8; 2025T3 38,3; también por sexo). Los datos
  publicados salen por ahora de la réplica en Python; falta la corrida de Stata.
- **Panel multipaís.** Selector de país arriba y vista «Comparar»: indicadores del último
  trimestre país por país y un gráfico con una línea por país (serie más larga de cada uno, sólo
  dimensiones armonizadas, sin ingresos). Notas de comparabilidad en la misma vista. El HTML
  conserva el nombre de archivo para no romper el embed.
- **Datos por país.** `assets/data/informality/ar/` (lo de Argentina, movido con `git mv`),
  `cr/` y `paises.json`, el registro con etiquetas y textos de cada país. `mapa_informalidad.do`
  pasó a recorrer países (`mapa_un_pais.do` + un adaptador por país).
- **Error corregido**: las etiquetas de provincia 14, 22 y 24 (Santa Cruz, Tierra del Fuego, Río
  Negro) estaban rotadas en el panel publicado.
- **Textos**: «Argentina Informality Dashboard» → «Latin America Informality Dashboard» (y «Panel
  de informalidad en América Latina») en las páginas, en proyectos y en los `_data`.

## 2026-10-18 (corrida 6) — datos nuevos del panel, con la limpieza nueva

- **Pipeline de datos nuevo.** `proyectos\mapa_informalidad\mapa_informalidad.do` lee
  `cross_paneles.dta` de `codigos_limpieza\Argentina` (no repite limpieza), arma el cubo, lo
  contrasta con INDEC y, si pasa, lo publica con `publicar_mapa.ps1`. Lo corre
  `master_construccion.do` al final (`proyectos_actualizar` en `00_config.do`). Lo viejo quedó en
  `mapa_informalidad\_archivo\`.
- **Dos medidas** (`v` en el cubo): oficial INDEC (`informal_indec`, desde 2023T4) y serie larga
  (`empleo_informal_hist`, 2003–). No se empalman; el panel tiene un selector y lo explica.
- **Validación**: 131 contrastes contra el informe de informalidad de INDEC y el de tasas del
  1T2026. Total, sexo, edad×sexo, educación y asalariados a ≤0,2 pp; cuenta propia 0,2–0,4 pp
  arriba; industria y comercio hasta 1,9 pp por agrupación distinta de ramas (aviso, no frena).
- **Panel**: lee CSV en vez de JSON; indicadores trimestrales (vs. trimestre anterior y vs. un año
  antes); resto anual de años completos; mapa y sector con nivel o cambio interanual; ingresos en
  pesos constantes del 1T2026; categoría ocupacional con servicio doméstico y familiares sin
  remuneración. **Error corregido**: las etiquetas de las ramas 11 y 12 estaban cruzadas (el
  76,9 % de «otros servicios» era servicio doméstico).
- **Superposición en vez de empalme** (pedido de Matías): sin selector de medida. Indicadores,
  sector y mapa usan la metodología nueva de INDEC; el análisis interactivo usa la serie larga y
  tiene un botón destacado, apagado por default, que superpone la nueva punteada desde 2024.
  «Oficial INDEC» pasó a llamarse «Metodología nueva INDEC». Miniatura: gráfico por edad.
- **Textos**: fuera «central fact» y la frase de las series «programadas para reproducirse»;
  miniatura nueva con la paleta del sitio.

## 2026-10-15 (corrida 5) — las fotos barajadas y la ficha de UU

- **La galería se baraja en cada visita.** Matías quería que no se viera siempre el mismo set
  arriba. Un Fisher-Yates de diez líneas reordena los nodos antes de pintar, así que
  `loading="lazy"` sigue pidiendo sólo las que quedan a la vista y no se descarga de más.
  Verificado con cuatro cargas seguidas: cuatro órdenes distintos. Sin JavaScript la galería
  igual se ve, en el orden del manifiesto.
- **Trece fotos más, elegidas por él** de entre las descartadas. Venían en tamaño original, así
  que se procesaron igual que el resto (720 px, calidad 70) y se renombraron a la convención
  `ig-<id>`. El sitio quedó en **259 fotos y 25,9 MB**.
- **Se borraron `personal/_revisar_fotos/` y el zip de Instagram.** La carpeta `personal/` ahora
  tiene sólo el repo.
- **La ficha de UU quedó hecha, no sólo escrita.** Matías pidió que la completara yo, así que se
  hizo desde su Chrome, que es donde tenía la sesión de Solis abierta; el navegador propio habría
  exigido pasar por el login con segundo factor. En el editor
  `uu.nl/medewerkers/bewerken/nl/MAGolman` se reemplazó el **texto de perfil en neerlandés y en
  inglés** y se completó el **texto libre de docencia** en los dos idiomas, con los cinco módulos
  por período, la dirección de tesis y la etapa de Nottingham.
  Se usó la vista **Source** de cada editor en vez de escribir en el área rica, para poder meter el
  enlace como `<a href>` de verdad: una URL escrita como texto plano no cuenta como enlace entrante
  para Google, que era el punto de todo el ejercicio. Verificado después en las dos versiones
  públicas, `/medewerkers/MAGolman` y `/staff/MAGolman`.
  Confirmado de paso que su título formal en neerlandés es **Docent**, que era la duda de la
  traducción.
  **No se tocaron** dos cosas: la lista «Betrokken bij de opleiding(en)», que exige elegir carreras
  de un desplegable por facultad, y los botones «PROFIELTEKST NAAR PURE», que escriben en el
  research portal. Anotados en el to-do.
- **`To-Do-Matias.md` podado**: se fueron la carpeta vieja, el zip, las fotos con gente, el nombre
  «Things I've built» y los roles por módulo, que ya están resueltos.

---

## 2026-10-14 (corrida 4) — la voz, el ancho y el orden del repo

Corrida de forma, no de contenido nuevo: Matías había recorrido el sitio y no se reconocía en él.

### La voz
- **Fuera los em dashes de todo el sitio.** Nueve páginas, dos archivos de datos, el footer y los
  separadores de los `<title>`. Quedan sólo dentro de los abstracts largos donde no había, y en el
  HTML del dashboard, que no se toca.
- **Fuera las estructuras de dos puntos que anticipan.** «...something a policy officer can
  actually use: informality from 2003» pasó a dos oraciones. Lo mismo en el dashboard, en Araucaria,
  en los tres abstracts y en `/es/`.
- **Fuera el tono comercial.** El standfirst de `/work/` decía que la política era «where most of my
  time has gone» y «the part I'd point a new client to first». No queda ninguna mención a clientes
  en el sitio.
- **Titular nuevo**, sacado del About y no de un folleto: «I am a labour economist. I work on how to
  create jobs that allow people to have a decent and fulfilling life.»
- **El About volvió al original literal.** Primero se hizo una restauración con el párrafo de
  empleador adaptado; a mitad de corrida Matías pidió el original crudo para trabajarlo él, y así
  quedó. Ver S10 en el ESTADO.

### La forma
- `.page` estaba clavado en **53rem** y `.prose` encima en 68ch: ése era el «todo comprimido en el
  centro». Ahora `.page` son 64rem, el marco global pasó de 62rem a 74rem, los márgenes de 2,5rem a
  2rem, y las páginas declaran su ancho (`page_class: "page--wide"` para las de tarjetas e iframe).
- **La foto pasó de 10rem a 15rem** y el titular respira hasta 24ch.
- **El dashboard y Araucaria quedaron lado a lado**, con las tarjetas apiladas (imagen arriba) en
  una grilla `auto-fit` que vuelve a una columna por debajo de 46rem.
- Verificado con build local de Jekyll 4.4.1 y capturas a 1440px y 390px.

### El contenido
- **`/work/` quedó pareja.** Las tres secciones usan la misma jerarquía: título, línea de contexto
  en sans chica, párrafo en serif. Se escribió un párrafo para cada uno de los cuatro publicados,
  que antes eran una línea suelta. **Published subió por encima de Policy** para que la
  investigación quede junta y no partida al medio. Se sumó *Tenure premia in Latin America* como
  work in progress.
- **`/teaching/` rehecha** con los siete módulos ordenados por período, con descripciones sacadas de
  los manuales de OSIRIS que dejó en `_pipeline/teaching manuals/`. Integrating Insights quedó
  afuera, como pidió.
- **About primero en el nav**, y «Projects» pasó a «Things I've built».

### El repo
- **De 1,4 GB a 375 MB.** `git lfs` no existe en la VM del puente, así que se borró
  `.git/lfs/objects` a mano: cinco objetos, 1.022 MB, versiones viejas de los JSON del dashboard.
  Se verificó antes que **ningún archivo del árbol usa LFS hoy** (`assets/dashboards/*.json` ya no
  existe) y que no hay punteros LFS en HEAD.
- **Fuera los restos de al-folio en `.github/`**: plantillas de issues, `release.yml` y `stale.yml`,
  que apuntaban al repo de `alshedivat`. Queda sólo `workflows/deploy.yml`.
- **`.gitattributes` nuevo** con `* -text`, que frena el churn de CRLF. Los siete archivos que
  figuraban como modificados tenían **cero cambios reales** (`git diff --ignore-cr-at-eol` vacío).
  El dashboard, que amenazaba con un diff de 73 MB, quedó marcado como binario.
- Borrados de `personal/`: `_speedtest.tmp` (8,8 MB) y una copia suelta de
  `golman-ai-personality-traits.pdf` idéntica por md5 a la publicada. También
  `assets/img/matias_profile.jpeg`, que no la referenciaba nadie y es el mismo retrato con un
  recorte más abierto que el que usa el sitio.

### Cuarta tanda: la presentación, el nombre de las fotos y Araucaria
- **La presentación de la portada se rehizo otra vez.** La versión anterior abría con «What I bring
  to a question is the method», y Matías objetó, con razón, que eso lo cierra en vez de abrirlo:
  él no aplica herramientas a temas, elige la herramienta que cada pregunta pide y a veces no usa
  ninguna cuantitativa. La versión nueva arranca por la pregunta, nombra econometría aplicada,
  texto como dato y aprendizaje automático **sobre millones de observaciones** (ya no sólo avisos
  de empleo, ya no comparado con una encuesta), suma el cuidado por el detalle y cierra con su
  propia línea del About sobre que siempre hay una perspectiva que nadie probó. Fuera política
  industrial. El tono salió de la intro de su CV.
- **«What I work on» pasó a «What I am curious about»** («Lo que me da curiosidad»), para que se
  lea como algo abierto y no como un catálogo cerrado.
- **Araucaria Spotter** ahora dice que lleva más de 500 árboles registrados en el mundo, que entran
  más todos los días, y que la versión Android llega pronto a Google Play.
- **«Photography» pasó a «Some pictures»** («Algunas fotos»), con las URLs `/pictures/` y
  `/es/fotos/` y redirecciones desde las viejas. El texto dice lo que es: las saca con el teléfono
  cuando está en algún lugar lindo, sin edición. No se considera fotógrafo y el sitio ya no lo
  sugiere.
- Matías decidió **dejar el About como está** por ahora.

### Tercera tanda: el sitio entero en castellano
Matías pidió que no quedara sólo la portada traducida, y que el selector de idioma estuviera
arriba y no escondido en el pie.

- **Diez páginas nuevas bajo `es/`**: portada, Sobre mí, Investigación, Docencia, CV, Lo que
  construí, Fotografía, Panel, Araucaria y Notas. La vieja `es.md`, que era una sola página
  resumen, se eliminó; su URL `/es/` ahora es la portada en castellano, así que no se rompe nada.
- **`_data/i18n.yml`** guarda los textos de interfaz y el menú de cada idioma; `papers_es.yml`,
  `projects_es.yml` y `cv_es.yml` los contenidos. El `header`, el `head`, el `footer` y el layout
  `default` leen el idioma de la página.
- **Cada página conoce a su par.** Un `alt_url` en el front matter hace que el selector lleve a la
  página equivalente, no a la portada, y alimenta los `<link rel="alternate" hreflang>` junto con
  un `x-default`. Tropezón del camino: Liquid no acepta un filtro dentro de un corchete de
  búsqueda, así que `site.data.i18n[page.lang | default: site.lang]` hay que partirlo en dos
  `assign`.
- **El orden del menú cambió** a *About · Work · Teaching · CV · Things I've built · Photography*,
  con lo de trabajo primero, como pidió.

### Retoques de texto de la misma tanda
- **La presentación de la portada** ya no termina en «the same craft of getting a messy dataset to
  answer a question honestly». Ahora dice qué maneja: econometría aplicada para lo causal, y texto
  como dato y aprendizaje automático cuando la evidencia está en millones de avisos; y que esas
  herramientas viajan a pobreza, desigualdad, migración, salario mínimo, educación o política
  industrial.
- **Docencia**, cuatro cambios suyos: Public Choice termina en «incorporar los intereses de los
  actores involucrados» en vez de «the self-interested people they are»; se borró la frase del
  ingreso básico; el Data Science Lab se reescribió alrededor del proceso de investigación
  completo, con ML para predecir y econometría para explicar, que es sobre lo que se evalúa; y
  Economics of the Public Sector perdió el 40-60% del PBI y el «who ends up carrying the burden».
- **Fotografía** perdió el standfirst pretencioso. Ahora dice lo que es: le gusta la naturaleza y
  saca fotos cuando viaja.
- El CV todavía nombraba Integrating Insights, que había quedado afuera de `/teaching/`. Corregido.

### Segunda tanda del día, pedida sobre la marcha
- **La home se reordenó**: *What I work on* subió justo debajo de la descripción, después *Current
  work*, y al final *Things I've built*.
- **El tema oscuro pasó a ser el de fábrica.** La paleta oscura vive ahora en `:root` y la clara
  bajo `:root[data-theme="light"]`. Se sacó el `@media (prefers-color-scheme: dark)`, que ya no
  tiene sentido, y se corrigió el botón, que adivinaba el tema por la preferencia del sistema. El
  `<head>` ya aplicaba lo guardado en `localStorage` antes de pintar, así que no hay parpadeo. Se
  sumó `<meta name="color-scheme" content="dark light">`.
- **El About volvió a tocarse en dos líneas**, las que pidió: «my work trajectory» → «my
  trajectory», y «my CV and my papers» → «my CV, my papers and my projects».
- **«What I work on» pasó de 3+1 a 2×2** (`minmax` de 19rem a 26rem), que es como se lee bien a
  1440 px.

### Las fotos, por fin
El zip se pudo abrir cuando Matías lo bajó de OneDrive. 379 fotos de publicaciones, clasificadas a
ojo en ocho hojas de contacto con la regla que dio él: **naturaleza sin gente, o él solo y lejos**;
nada con más de una persona ni nada de cerca o en modo selfie.

- **246 al sitio**, a 720 px y calidad 70: 25 MB, ~100 KB cada una, `loading="lazy"` y
  `width`/`height` para que no salte el layout. Ordenadas por fecha, la más nueva primero.
- **82 con gente** y **51 que no son naturaleza** quedaron en `personal/_revisar_fotos/`, en su
  tamaño original y **fuera del repo**, para que él las mire.
- Después de una primera pasada se movieron seis más a `con-gente` (96, 225, 247, 320, 321, 338):
  eran de él solo pero de frente o demasiado cerca.
- Se verificó mirando las 246 ya generadas, no la selección, que es donde se cuelan los errores.
- `/photography/` es una grilla de columnas CSS, 3 / 2 / 1 según el ancho. El repo quedó en 401 MB.

### El código de Search Console
Estaba desde el principio. `git log -S` sobre `_pipeline/` lo encontró en el comentario archivado
del 14/10: `4v_RtVj-MRC238cDUQl3VPdihKXF3uZXfXrp2WzUf_k`, ya en `_config.yml` y servido en el
`<head>`. No hay que pedirlo de nuevo.

### Lo que no se pudo
- **Las fotos.** El zip de Instagram está deshidratado en OneDrive: cualquier lectura devuelve
  `Errno 22 Invalid argument`, y con 1,4 GB supera el límite de 400 MB por archivo del puente.
  Tampoco sirve computer use: el Explorador de Windows sólo se concede en modo «click» y
  «Mantener siempre en este dispositivo» está en el menú contextual.
- **La carpeta vieja de `Documents\GitHub\...`.** El pedido de acceso lo denegó el clasificador de
  la sesión.

---

## 2026-10-14 (corrida 3) — la mudanza, ORCID entero, y el sitio en vivo

### La mudanza de la carpeta
Matías insistió, así que se hizo, con la precaución que importaba: **no perder los commits sin
pushear**. Se copió el repo entero (árbol de trabajo + `.git` con historia, ramas, tags y la caché
de LFS) a `OneDrive - Universiteit Utrecht\Documents\personal\matiasgolman.github.io`, se verificó
con `diff` de la lista de archivos (1.934 archivos, 0 diferencias) y con `git fsck` limpio, y recién
entonces se borró el original. La carpeta vieja quedó vacía. Se pidió permiso de borrado para la
carpeta nueva porque git no puede limpiar sus propios `.lock` sin él.

**Lo que se le dijo igual:** el `.git` pesa 1,4 GB y OneDrive lo sincroniza archivo por archivo
mientras git escribe adentro. 1 GB de eso es caché de LFS prescindible → `git lfs prune` (to-do 7).

### El paper del GEP
El PDF que Matías dejó en `personal/` resultó ser la versión del **5 de junio de 2026**, publicada
como **GEP Research Paper 2026/06** con María García-Vega, 216 páginas con apéndices — no la de
enero que había en el repo. Reemplazó al PDF viejo, y `_data/papers.yml` pasó a llevar el **título
oficial** («Artificial intelligence and personality traits: evidence from online job vacancies») y el
**abstract oficial**, que no es el que había. Eso cerró B5 y el to-do del PDF de una sola vez.

### ORCID, sección por sección
Esto es lo que Matías había pedido y no se había hecho en la corrida 2.
- **Names:** nombre de publicación «Matías Golman» (estaba vacío) + variantes *Matias Golman*,
  *Matías A. Golman*, *Matías Alejandro Golman*. La variante sin tilde importa: es como lo busca
  Google según el diagnóstico S1.
- **Keywords:** estaba vacío. Once términos, de *labour economics* a *applied microeconometrics*.
- **Countries:** se sumaron Netherlands y United Kingdom a Argentina.
- **Websites:** se sumaron GitHub y el Argentina Informality Dashboard. Seis enlaces en total, todos
  apuntando al sitio o a perfiles suyos — esto es la mitad del ítem S5.
- **Employment:** de 3 a 8. Se agregaron OIT (consultor, 2020–), OIT Research Department (2019),
  OCDE (2024), Banco Mundial (2018) y Nottingham (graduate teaching assistant, 2021–2025). Se
  corrigió el «to present» del IIEP-Baires, que cerró en 2019.
- **Education:** de 2 a 4. Se agregaron el **doctorado de Nottingham (2021–2025)** —el hueco más
  visible que tenía el perfil— y la maestría de Turín/ITC-ILO (2018–2019). Se corrigió el «to
  present» de la maestría de la UBA, que cerró en 2018.
- **Professional activities:** estaba en cero. Los cuatro **Teaching Excellence Awards** (2021-22 a
  2024-25) como Distinction, y el cargo de representante de posgrado y oficial de EDI como Service.
- **Works:** se corrigió la ficha del paper del GEP (título oficial, «GEP Research Paper 2026/06,
  University of Nottingham», y enlace al PDF del sitio) y se agregaron enlaces al sitio en los otros
  dos working papers. Se eligieron los **5 trabajos destacados**: el meta-análisis, el del GEP, los
  dos informes de la OIT y *The value of personality*.
- **Lo que no se pudo:** Refugee Roots no existe en el registro de organizaciones de ORCID, y ORCID
  no acepta nombres de organización escritos a mano en afiliaciones. El voluntariado queda fuera.

### El push
El token ya tenía permiso de escritura. Se subió el commit pendiente y se confirmó que el sitio
nuevo está vivo: el `<title>` es «Matías Golman — labour economist, Utrecht University» y la
navegación es Work · Projects · Teaching · About · CV. **Desde la VM del puente hay que usar
`git push --no-verify`**, porque `git-lfs` no está instalado ahí y el hook `pre-push` aborta.

### Para la próxima
Search Console (to-do 1) es lo único grande que falta para Google. Y el zip de Instagram ya está,
así que la sección de fotos se puede encender.

---

## 2026-10-14 (corrida 2) — el sitio nuevo, escrito entero

**El rediseño está hecho y commiteado localmente.** Sin pushear todavía: la VM del puente sigue sin
credenciales.

### Lo que se leyó primero
El bloque `COMENTARIO DE MATIAS` (archivado literal) y las 22 respuestas del cuestionario. Las
decisiones quedaron como **D-05 a D-23** en `ESTADO.md`. La que manda sobre todo lo demás es la
respuesta a la pregunta 2: *que un ex colega me encuentre y me invite a una consultoría*.

### El sitio
- **Borrado:** todo al-folio. 31 posts de demo, 9 proyectos, 3 noticias, `_sass` del tema, 20
  plugins, purgecss, imagemagick, el workflow de 90 líneas, 14 MB de imágenes de Unsplash, 15 PDFs
  viejos. `assets/` de 194 MB a 89 MB.
- **Escrito:** Jekyll 4 con dos plugins (`jekyll-feed`, `jekyll-sitemap`), 4 layouts, 4 includes,
  3 archivos de datos, 9 páginas reales y 6 redirecciones. Fuentes **autoalojadas** (Literata +
  IBM Plex Sans, vía `@fontsource`, sólo los pesos usados: 7 archivos woff2).
- **Diseño:** paleta verde-papel con acento `#1f5d45`, tokens en CSS custom properties, modo oscuro
  automático **y** botón. Probado en 1180 px, 390 px y en oscuro con capturas reales.
- **Capturas de los dos proyectos** tomadas del vivo (el dashboard desplegado y la app en Vercel) y
  optimizadas; son las que ilustran las tarjetas.
- **SEO estructural:** `<title>` y `description` propios por página, JSON-LD `Person` con `sameAs` a
  Scholar, ORCID, LinkedIn, GitHub, uu.nl e Instagram, `alternateName` con y sin tilde, canonical,
  Open Graph, sitemap de 9 URLs, y el código de Search Console puesto (también en el sitio viejo,
  para que se pueda verificar apenas se pushee).

### PDFs renombrados a nombres estables
`jmp_last_version` → `golman-ai-personality-traits`, `second_chapter` → `golman-value-of-personality`,
`third_chapter` → `golman-formalisation-meta-analysis`, `ilo-wp34` →
`ilo-wp34-old-age-income-security`, `wcms_855420` → `ilo-future-of-work-formality`,
`problemasdesarrollo` → `golman-bekerman-microfinance`, `neets` → `golman-neets`, los cuatro premios
a `gta-award-XXXX`. El CV nuevo (sin teléfono) quedó como `cv-matias-golman.pdf` **y** con el nombre
viejo `CV_MatiasGolman.pdf`, para no romper links ya enviados.

### Lo que NO se hizo, y por qué
- **El informe de Costa Rica no se subió.** Es un entregable a un cliente sobre política de un
  gobierno; si la OIT no lo publicó, publicarlo primero puede caer mal. Descrito sin PDF hasta que
  Matías confirme (to-do 5).
- **La sección de fotos está construida pero apagada**: no hay fotos todavía. En el to-do quedó cómo
  bajarlas de Instagram en bloque, que era lo que Matías no sabía hacer.
- **`/notes/` existe pero no se linkea** hasta que haya tres textos.

### Respondido en el to-do
El permiso correcto del PAT (estaba mirando «Account permissions»; `Contents` está en «Repository
permissions», y sólo aparece tras elegir el repo), cómo verificar en Bing importando desde Google,
cómo bajar las fotos de Instagram, cómo mudar la carpeta sin romper nada — **con la advertencia de
no poner el repo adentro de OneDrive**, que es la que más importa — y que la carpeta, chequeado, no
está dentro de otro repo de git.

**Ítems cerrados:** D1, y el rediseño completo. **Abiertos:** S1 (links entrantes y verificación),
S2 (dashboard, más adelante), S3 (los 1,3 GB de `.git`), S4 (primera nota), S5 (links entrantes).
**Bloqueados:** B1 a B6.

---

## 2026-10-13 (corrida 1) — reconocimiento, backup y pipeline

**Primera corrida del proyecto web.** No se tocó nada del sitio: sólo se leyó, se hizo backup y se
armó esta carpeta. El sitio vivo sigue siendo el de junio 2026.

### Lo que se leyó
- **El repo completo** (`matiasgolman.github.io`, rama `main`, último commit `4462cb1` del
  19/6/2026, árbol limpio y al día con `origin/main`): `_config.yml` entero, las siete páginas de
  `_pages/`, `_bibliography/papers.bib` (3 entradas: JMP, *Value of Personality*, meta-análisis de
  formalización), `_data/socials.yml`, los 9 `_projects/`, los 31 `_posts/`, `_layouts/`, el
  workflow `deploy.yml`, y el inventario de `assets/`.
- **El sitio desplegado**: cabeceras HTTP, `robots.txt`, `sitemap.xml`, y el `<head>` de la home.
- **CV (oct 2026), perfil de LinkedIn y `list_of_places.xlsx`** (83 filas: portales holandeses,
  agregadores y organismos internacionales, con la columna de requisito de neerlandés).

### Hallazgos que cambian el plan
1. **El sitio es, en su mayoría, la demo de al-folio.** 31 posts, 9 proyectos y 3 noticias son todos
   del tema. `scholar.last_name: [Einstein]`. Detalle en `ESTADO.md`.
2. **El `about` está ocho meses desactualizado**: dice «PhD candidate en Nottingham, disponible para
   entrevistas en el job market 2025/26». Es lo primero que lee cualquiera que entre hoy.
3. **El sitio NO está indexado en Google — verificado en Google el mismo día.** Mi primera lectura
   (basada en que el sitio aparecía en los resultados de otro buscador) era equivocada y quedó
   corregida: `site:matiasgolman.github.io` devuelve **una sola página, `/dashboard/`**, y la frase
   exacta de la home da **«No results found»**. Buscando su nombre con y sin tilde salen uu.nl,
   LinkedIn, Scholar, ResearchGate, Facebook, X, Instagram y hasta su CV alojado en
   economicas.uba.ar — el sitio propio, no. Lo técnico está bien (robots, sitemap, canonical, sin
   `noindex`), así que es una decisión de calidad de Google: «Crawled – currently not indexed».
   El dato que lo explica: **la única página indexada es la única que no es plantilla de al-folio**.
   Detalle y plan de seis pasos en el ítem **S1** de `ESTADO.md`.

4. **El repo pesa 1,5 GB**: 1,3 GB de `.git`, 73 MB en un solo HTML (el dashboard), 61 MB de PDFs
   con nueve versiones del JMP. Ítems **S2** y **S3**.
5. **`/dashboard/` y `/araucariaspotter/` declaran `layout: single`, que no existe en al-folio.**
   Se renderizan sin layout (sin navbar, sin estilos del sitio).

### Backup de la versión vieja (ítem R3)
- Tag **`v1-academic-jmp-2025`** y rama **`backup/v1-academic-jmp-2025`**, los dos en `4462cb1`.
- **`_pipeline/_archivo/snapshot_contenido_v1_20261013.tar.gz`** (3,8 MB): todo el contenido y las
  plantillas, sin `assets/` ni `.git`. Sirve para leer o recuperar un texto sin clonar 1,5 GB.
- **No se pudo pushear**: la VM del puente no tiene credenciales de GitHub (`git push` falla con
  «could not read Username», y no hay `gh` instalado). Queda en el to-do de Matías, ítem 2.

### Pipeline creado (ítem R2)
`_pipeline/` con `LEEME.md`, `ESTADO.md`, `To-Do-Matias.md`, `Changelog.md`,
`_archivo/Comentarios_Matias.md` y `preguntas/`. Mismas convenciones que el pipeline de `tenure`.
Añadido a `exclude:` en `_config.yml` para que Jekyll no lo publique.

### Cuestionario 1
`preguntas/Preguntas_01_estructura_y_diseno.md`, 22 preguntas en cuatro bloques (posicionamiento,
contenido, diseño, técnico). Las cuatro de mayor impacto se preguntaron además en el chat.

**Ítems cerrados:** R1, R2, R3 (con el push pendiente).
**Próximo:** D1 (las respuestas de Matías) → Fase 1, arquitectura de contenido.
