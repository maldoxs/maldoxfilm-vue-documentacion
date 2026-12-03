# Flujo de reproducción, de punta a punta

> Qué pasa desde que se aprieta Reproducir hasta que la película se ve, con los
> motivos de cada decisión. Actualizado el 2026-12-03.
>
> El detalle de cada arreglo está en `sessions/`; acá va el cuadro completo.
> Antes de tocar selección, audio o subtítulos: leer esto, correr el banco de casos
> (`tests/casosReales.test.ts`) y ver la sección 10.

## El cuadro completo

```mermaid
flowchart TD
    A[Usuario aprieta Reproducir] --> B[TMDB: títulos, año, idioma original]
    B --> C[TMDB external_ids: tt0113540]
    C --> D[Torrentio busca en los rastreadores<br/>y pregunta a Real-Debrid qué está cacheado]
    D --> E[20-40 copias]

    E --> F0{¿Es esta película?<br/>título y año de TMDB}
    F0 -->|otra obra| X0[fuera]
    F0 --> F{Descartes}
    F -->|sample, trailer, idioma incompatible| X1[fuera]
    F --> G[Puntaje: cacheada +400, H264 +100,<br/>AAC +50, latino +200, cine -500]
    G --> H[Orden por CLASE primero:<br/>A directa · B conversión · C no cacheada]

    H --> I{¿El archivo está<br/>en la cuenta de RD?}
    I -->|sí| J[id de RD]
    I -->|no| K[Lo resuelve el servidor<br/>y se busca su id en las descargas]

    J --> L{validarCopia:<br/>pistas reales de RD}
    K --> L
    L -->|sirve| O[REPRODUCCIÓN DIRECTA]
    L -->|no abre o no sirve| M{Hasta 6 copias cacheadas<br/>verificadas en paralelo}
    M -->|una sirve y abre| O
    M -->|ninguna, en TV| V[Siguiente reproductor]
    M -->|ninguna, otros equipos| N[Conversión en RD<br/>con la pista correcta]

    O --> P[Pista de audio: regla del latino]
    P --> Q[Subtítulos: huella del archivo,<br/>español latino ea y de España es]
    Q --> R[Reproduciendo]
    N --> R

    R --> S[En pausa: el enlace se mantiene vivo]
    R --> T[Si se corta: reconecta y retoma]
    R --> U[Progreso por capítulo y al terminar controles a la vista]

    V -->|no responde| W[Cartel: Película no encontrada]
```

## 1. De dónde sale la película

```
TMDB      → el catálogo: título, póster, sinopsis, año, IDIOMA ORIGINAL, y todos los
            títulos con que se conoce la obra (original, México, cada país)
   │
   │  se le pide el identificador de IMDB  (external_ids → tt0113540)
   │  sin ese identificador la búsqueda se corta: Torrentio no busca por título
   ↓
Torrentio → con ese "tt..." busca en los rastreadores
            (ThePirateBay, 1337x, RARBG, Rutracker, YTS, MagnetDL, Comando…)
            y le pregunta a Real-Debrid cuáles ya están cacheados
            Se le pide excluir basura: `qualityfilter=other,scr,cam`
   ↓
            devuelve 20-40 copias con nombre, tamaño, calidad, idiomas
            y la marca [RD+] (cacheada) o [RD download] (no cacheada)
```

**Torrentio mezcla otras películas en la lista.** Por eso lo primero es comprobar
que cada copia sea de la obra pedida (sección 2). Casos: *Oddity* recibió *Dìdi*
(2024, otra película) y la puso primera por ser latina; *1922* recibió *Dr. Mabuse*
(1922) y un episodio de Star Trek.

**El idioma original de TMDB no es un dato de adorno.** Se usa para no descartar
las copias en el idioma de la película y para preferirlas después del latino. Caso
*Kraken* (noruega): ninguna copia declaraba idioma y se descartaban todas.

**El filtro de Torrentio no alcanza.** Pide excluir CAM y screeners, pero las
grabaciones de sala modernas vienen nombradas con la marca de una casa de
apuestas (`street.fighter.2026.1xbet.rip.mp4`) y pasan igual. Por eso hay un
castigo propio.

## 2. Cómo se elige la copia

### Es esta película (`soloDeEstaPelicula`, desde el 2026-11-21)

Solo películas (en series el nombre del episodio ya lo identifica):

- la copia comparte una palabra de 4+ letras con algún título de TMDB, o contiene
  un título entero sin espacios ("catseye"); títulos de 2-3 letras (*It*, *Us*)
  cuentan como palabra exacta;
- si el nombre declara años, alguno está a ±1 del estreno; si el título principal
  es un número (*1922*), el año es obligatorio. Un título alternativo numérico no
  cuenta (TMDB registra "2020" para *Blade Runner*);
- sin títulos de TMDB no se filtra; si no queda ninguna, no se reproduce otra
  película: siguiente reproductor.

Se exige poco a propósito: el título exacto descartaba copias buenas ("Sueños de
fuga" contra "Sueño de fuga" de TMDB, "Apocalypse Z", "Shawsank").

### Descartes duros

- Basura: samples, trailers, archivos de menos de 50 MB.
- Idioma incompatible sin inglés ni español, **salvo** que sea el idioma
  original de la película.

### Castigos y premios (ordenan las copias por nombre)

```
Disponibilidad   [RD+] cacheada +400 · [RD download] -200
Códec video      H264 +100 · HEVC/H265 -60 · AV1 -80
Códec audio      AAC +50 · AC3 +20 · EAC3/DDP +10 · DTS -20 · TrueHD/Atmos -30
Tamaño           2-8 GB +40 · menos de 2 GB +20 · 12-20 GB -40 · más de 20 GB -100
Resolución       1080p +20 · 720p +10 · 4K -40
Idioma           latino +200, y +60 más si el español va primero
Contenedor       MP4 +8 · MKV -5
                 .avi .wmv .flv .mpg .vob .divx .rm .m2ts .ogm  -400
Grabación de cine  -500   (CAM, TELESYNC, 1xbet, 4rabet, melbet y compañía)
Dirección rota     -300   (Torrentio puso `undefined` donde va el nº de archivo)
```

### El idioma (regla del usuario)

```
1. latino           la pista dice latino, o la pista dice "Spanish" y el NOMBRE de
                    la copia dice latino ("Latino", "Dual-Lat", cinecalidad, 🇲🇽 🇦🇷 🇨🇴)
2. película española: su pista en español (es el audio original)
3. idioma ORIGINAL de la película
4. inglés
nunca: castellano de España (salvo película española)
```

**Español sin aclarar (decisión del usuario, 2026-12-03):** Real-Debrid marca toda
pista en español como "Spanish", sin decir si es latino o castellano. Una pista así
solo se usa si el nombre de la copia dice latino; si no, suena el idioma original o
el inglés con subtítulos en español. Motivo: el español sin aclarar suele ser
castellano (sitios españoles, Blu-ray europeo) y la regla más firme es nunca
castellano. Costo aceptado: una copia latina mal etiquetada suena en inglés con
subtítulos.

Puntaje por nombre:

```
latino                                              +200
latino listado PRIMERO                               +60
copia en el IDIOMA ORIGINAL de la película           +80
inglés u otra copia aceptable                        +10
doblada a un idioma que no es ES, ni EN, ni original -120
idioma incompatible sin ES/EN/original            descarte
```

Marcas de doblaje ajeno reconocidas: francés, italiano, coreano, ruso, japonés,
alemán, portugués, chino, polaco, turco, ucraniano y, desde el 2026-11-16, checo,
húngaro, sueco, hindi y árabe (*Dreamcatcher*: `English-CZ` traía el checo primero).

Los contenedores de la segunda línea **no los abre un navegador, con el códec que
traigan**. Se castigan fuerte y además salen de la clase A. Caso *Cat's Eye* (1985):
se elegía `Cats Eye.avi`, por dentro mpeg4/mp3.

El +400 de cacheada **no se baja**: con +200 empataba con el bonus de latino, y
el desempate caía distinto en cada consulta.

### Clases de reproducción (mandan por sobre el puntaje)

```
Clase A (2)  cacheada + se reproduce sin conversión + no es baja resolución
             + no es gigante + no es un contenedor que el navegador no abre
             + no está doblada a un idioma ajeno
                                        ← gana siempre, aunque puntúe menos
Clase B (1)  cacheada pero necesita conversión
Clase C (0)  no cacheada
```

**La clase se decide por descarte, y el nombre miente por omisión**: el release
que oculta lo que trae le gana al que lo declara (`Cats Eye.avi`,
`granica720p.mkv`). Por eso el nombre solo ORDENA; la que suena se decide con las
pistas reales (sección 4).

## 3. Encontrar el archivo en la cuenta de Real-Debrid

Cinco formas, en cascada: dirección resuelta exacta, dirección original exacta,
nombre de archivo exacto, nombre sin extensión, y nombre normalizado (caso *Kids*,
9 de 34 copias con `filename: null`).

**Si no está en la cuenta, la resuelve el servidor** (`rd-stream`). Cuando el
servidor entrega solo el enlace directo de la misma copia elegida, se busca su id
en las descargas de RD (hasta tres intentos, porque RD tarda un momento en
listarla) y la copia sigue el camino normal. Sin ese id se reproducía tal cual,
sin revisar las pistas: así sonó en francés *El Instituto* T1E4 (`MULTi ...
LUCKY.mkv`, francés primero). El id que devuelve `unrestrict` no sirve para
`mediaInfos`; el de la lista de descargas sí.

## 4. Validación única con las pistas reales (`validarCopia`)

Real-Debrid informa qué trae el archivo de verdad (`mediaInfos`). Desde el
2026-12-03 una sola función (`src/services/validacionCopia.ts`) lo revisa para
**toda** copia: la elegida, los respaldos y la que resuelve el servidor.

```
video que el navegador no muestra (mpeg4 de .avi, wmv, vc-1...)  → no sirve
HEVC en un equipo sin soporte                                     → no sirve
la pista que corresponde escuchar no se decodifica en el equipo   → no sirve
   (se mira ESA pista, no "alguna": DTOne trae DTS primero y AAC en otros idiomas)
ninguna pista en un idioma que sirva                              → no sirve
la pista que corresponde no es la primera                         → hay que cambiarla
```

Esta es la regla de la ADR-010: **el códec real decide sobre el nombre**. La TV
decodifica AC3 directo (`canPlayType` del propio equipo, medido).

### Si la elegida no abre o no sirve

- Se prueban **hasta 6 copias cacheadas**, sin doblaje ajeno, sin .avi y de hasta
  20 GB, primero las de otro contenedor. Se verifican **en paralelo** con
  `validarCopia` y se reproduce la primera que pasa y abre. Antes era un solo
  respaldo elegido por el nombre (en *Dreamcatcher* fue checo y después DTS mudo).
- En iPhone y iPad no se intentan MKV: el equipo responde que no los abre.
- **Si ninguna sirve: en la TV, siguiente reproductor** (decisión del usuario: la
  conversión se corta). En los demás equipos, conversión con la pista correcta.
- Los torrents que agrega la verificación se borran al cerrar (ADR-006).

## 5. Reproducción directa

El archivo se entrega tal cual, por HTTP. Adelantar es instantáneo y no hay pausas.

- En la TV, si RD confirmó audio y video, se espera hasta 25 s el primer dato
  (10 s sin confirmación).
- La pista se elige con la regla del idioma. Si el navegador muestra el nombre de
  las pistas, por nombre; si no (TV), por la posición que informa RD.
- Si la TV no deja cambiar la pista correcta, se prueban otras copias y, si no,
  siguiente reproductor.

## 6. Subtítulos

```
huella del archivo (tamaño + primeros y últimos 64 KB)
   │
   ├─ ¿hay subtítulo en español para ESTA copia exacta?
   │     sí → ese, sincronizado por definición (+40 puntos)
   │
   └─ no → la huella igual revela el NOMBRE REAL del release
           → buscar en español por ese nombre y por IMDB → puntuar → descargar
   ↓
ajuste de sincronía guardado POR ARCHIVO y compartido entre dispositivos
   ↓
si entra corrido → botón "ajustar al audio"
```

**Español en OpenSubtitles:** `ea` es español de Latinoamérica y `es` el de España.
Las búsquedas piden `ea,es` (desde el 2026-12-03; *El Instituto* T2E1 solo tenía
`ea` y la app pedía `es`).

**Ajustar al audio:** mide 16 tramos de un minuto con dos métodos (cuándo empieza a
hablar alguien contra cuándo empieza cada línea, y cuánto subtítulo cae sobre voz)
y **solo aplica si los dos coinciden** dentro de 2 s; si no, avisa y ofrece "buscar
más a fondo" (32 tramos). Necesita el id de RD de la copia.

## 7. Durante la reproducción

- **En pausa**, el enlace se toca cada dos minutos para que RD no lo cierre.
- **Si el enlace se corta**, reconecta sola y retoma.
- **Progreso por capítulo** (desde el 2026-11-28): cada capítulo guarda su minuto y
  si se vio; la lista muestra una barra (en la TV, línea a lo ancho debajo del
  texto). Cada capítulo retoma en su minuto; uno visto empieza de cero.
- **Conversión en iPhone:** la barra nativa de pantalla completa salta directo;
  la app intercepta el salto y pide a RD esa posición.
- **Al terminar**, los controles quedan a la vista.

## 8. Si Real-Debrid no la tiene

```
TV:          RD → UnlimPlay → cartel "Película no encontrada"
Escritorio:  RD → UnlimPlay → vidlink → vidsrc → cartel
```

Cada fuente se intenta **una sola vez** y la cadena nunca vuelve atrás. vidlink y
vidsrc no se ofrecen en la TV (pantalla en blanco y página congelada).

## 9. Cómo se diagnostica

Todos los equipos (desde el 2026-11-28) espejan el log del reproductor a una
function. La sesión dice el equipo: `tv-`, `iphone-`, `ipad-`, `android-`, `pc-`.
Al arrancar se registra la línea `[RD] Capacidades` (lo que el equipo dice que
reproduce: HEVC, AC3, MKV, MediaSource).

```bash
netlify logs --source functions --function tv-log --since 30m
```

`netlify logs` corta las respuestas largas: para leer un rato completo, consultar
por tramos de 5 a 15 minutos con `--since` y `--until`. Las horas del log están en
UTC; Chile es UTC−3 en verano.

## 10. Banco de casos reales y estructura nueva

`tests/casosReales.test.ts` con `tests/fixtures/casos/`: cada caso que falló en uso,
con la lista real de Torrentio (sin el token), los títulos de TMDB, las pistas
reales de RD y lo esperado. **Ningún cambio en selección, audio o subtítulos se
publica si el banco falla.** Para agregar un caso: `tests/fixtures/casos/README.md`.

Casos: *Oddity*, *Dreamcatcher*, *Frontier(s)*, *Cat's Eye*, *1922*, *El Instituto*
T1E4 y T2E1.

Plan acordado el 2026-12-03:

| Paso | Estado |
|---|---|
| 1. Banco de casos reales | hecho (`a83ae2e`) |
| 2. Validación única y regla del latino | hecho (`d06a9a0`), falta prueba en la TV |
| 3. Verificar antes de elegir (pistas de las 6 mejores) y 4K en la TV | pendiente |
| 4. Una línea de resumen por reproducción | pendiente |
| 5. Subtítulos con la misma estructura | pendiente |

**Límites conocidos:** RD no distingue latino de castellano (sale del nombre); en
iPhone el HEVC sale como no soportado porque `MediaSource` no existe ahí (falta
medir con *Frontier(s)*); Torrentio, RD y OpenSubtitles pueden fallar por su cuenta.
