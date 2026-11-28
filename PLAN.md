# Plan de construcción: Ju's Nikki

Este documento es la especificación para construir `jus-nikki`. Léelo completo antes de escribir código.

## Qué es

`jus-nikki` (日記, «diario») es la página principal de la familia de proyectos Ju's. Tiene tres trabajos:

1. Publicar el diario: entradas en video y bitácoras de código, en tono casual.
2. Ser el índice de la familia Ju's, con el estado de cada proyecto.
3. Mostrar la vista pública de Kage: qué hace el agente, cuánto consume y si está activo.

Es un sitio estático hecho con Hugo. No tiene servidor, base de datos ni inicio de sesión.

## Cómo trabajar

- Construye **solo la fase 1** y detente. No avances de fase sin que el usuario lo pida.
- Usa la versión estable actual de Hugo (edición extended) y **lee su documentación** antes de escribir plantillas. No uses un tema de terceros: las plantillas son propias.
- CSS escrito a mano en un solo archivo, sin frameworks. JavaScript solo donde este plan lo pide, sin dependencias ni empaquetador.
- El sitio está en español (`lang="es"`).
- No inventes contenido. Donde falte un dato del usuario, deja un marcador entre corchetes, como `[TU CANAL DE VIDEO]`.
- Los videos no se guardan en el repo. Cada entrada incrusta el video desde la plataforma donde esté publicado.

## Estructura

```
jus-nikki/
├─ hugo.toml
├─ content/
│  ├─ _index.md               # portada
│  ├─ diario/                 # una entrada = un archivo Markdown
│  │  └─ _index.md
│  ├─ proyectos/_index.md
│  ├─ kage/_index.md          # vista pública de Kage
│  └─ sobre-mi.md
├─ data/
│  └─ proyectos.yaml          # la familia Ju's y sus estados
├─ layouts/
│  ├─ _default/               # baseof, list, single
│  ├─ partials/               # cabecera, pie, tarjeta de entrada, tarjeta de proyecto
│  ├─ index.html              # portada
│  └─ kage/list.html
├─ assets/
│  ├─ css/main.css
│  └─ js/kage.js              # solo se carga en la vista de Kage
├─ static/                    # imágenes, favicon
└─ .github/workflows/deploy.yml
```

## Diseño

Existe un diseño de referencia con tres pantallas: portada, perfil de GitHub y vista de Kage. Sus decisiones están resumidas aquí; síguelas.

**Colores**

| Nombre | Valor | Uso |
|---|---|---|
| Papel | `#F2F3F0` | Fondo general |
| Tinta | `#15181C` | Texto; fondo de la vista de Kage |
| Índigo | `#1F3A5F` | Botones, enlaces, kanji de las tarjetas, franjas |
| Bermellón | `#B5321C` | Acento: kanji del logo y de la portada |
| Bermellón claro | `#F0745C` | El mismo acento sobre fondo oscuro |
| Gris texto | `#555C66` | Texto secundario sobre papel |
| Gris claro | `#A9B0B8` | Texto secundario sobre tinta |
| Línea | `#D5D8D2` | Bordes de tarjetas y tablas |
| Verde | `#1F5F3A` | Estado «En construcción» y «Activo» |

Define estos valores como variables CSS en `:root`. Todo texto debe tener contraste de al menos 4.5:1 con su fondo.

**Tipografía**

- Texto y títulos: Zen Kaku Gothic New (pesos 400, 500, 700, 900), con `system-ui, sans-serif` de respaldo.
- Nombres de repos, fechas y comandos: JetBrains Mono (400, 500).
- Títulos en peso 900 y con interletraje ligeramente negativo. El título de la portada es muy grande: `clamp(56px, 9vw, 120px)`.

**Motivos**

- Cada proyecto se identifica con su kanji en grande.
- Franja de olas seigaiha en índigo, hecha solo con CSS (gradientes radiales repetidos), como separador bajo la portada y como fondo del pie.
- Tarjetas blancas, borde de 1 px, radio de 6 px, sin sombras ni degradados.
- Ancho máximo del contenido: 1120 px, con margen lateral de 24 px.

**Adaptación a celular**

Las filas de tarjetas usan `flex-wrap` con una base de unos 300 px, así pasan solas a una columna. La navegación se envuelve. Nada debe desbordar a lo ancho a 390 px.

**Accesibilidad**

Enlaces y botones reales, con estado de foco visible. Los kanji decorativos llevan `aria-hidden="true"`. El estado de un proyecto se indica con texto, no solo con color. Zonas de toque de al menos 44 px.

## Páginas

**Portada (`/`)**

1. Cabecera: logo «Ju's 日記» y navegación (Diario, Proyectos, Kage, Sobre mí).
2. Presentación: etiqueta «nikki (日記) · diario», título «Ju's Nikki», una frase de descripción, dos botones (Ver el diario, Ver los proyectos) y el kanji 日記 en vertical y en bermellón.
3. Franja seigaiha.
4. Últimas entradas: las tres más recientes, con miniatura 16:9, fecha, tipo y título.
5. La familia Ju's: una tarjeta por proyecto, leída de `data/proyectos.yaml`.
6. Pie sobre seigaiha: nombre, una línea de presentación y enlaces.

**Diario (`/diario/`)**: lista de todas las entradas, de la más reciente a la más antigua, con filtro por tipo.

**Entrada (`/diario/<slug>/`)**: título, fecha, tipo, video incrustado si lo hay, y el texto.

**Proyectos (`/proyectos/`)**: la misma cuadrícula de la portada, con más detalle por proyecto y enlace a cada repo.

**Kage (`/kage/`)**: ver la sección «Vista pública de Kage».

**Sobre mí (`/sobre-mi/`)**: texto que escribe el usuario.

## Contenido

**Entrada del diario** (frontmatter):

```yaml
title: "[TÍTULO]"
date: 2026-12-01
tipo: video            # video | codigo
video: "[URL DEL VIDEO]"   # opcional
miniatura: "[RUTA]"        # opcional
proyecto: jus-kage         # opcional; enlaza la entrada con un proyecto
```

**`data/proyectos.yaml`**: una lista con estos campos por proyecto.

```yaml
- repo: jus-kage
  kanji: 影
  lectura: Kage
  significado: sombra
  descripcion: "Mi agente personal: un núcleo propio y un perfil por empresa."
  estado: construccion     # construccion | siguiente | idea | listo
  url: https://github.com/j-alonso-guerra/jus-kage
```

Proyectos iniciales: `jus-kage` (影, sombra, en construcción), `jus-nikki` (日記, diario, siguiente), `jus-kiri` (切り, corte, idea), `jus-hashi` (橋, puente, idea), `jus-michi` (道, camino, idea). Las descripciones de los tres últimos las confirma el usuario.

## Vista pública de Kage

La página `/kage/` muestra la actividad del agente sin que el sitio deje de ser estático. Kage publica cada pocos minutos un archivo `kage.json` en una URL pública, y `assets/js/kage.js` lo descarga al abrir la página y rellena la vista.

**Aspecto**: esta página usa fondo tinta y texto papel, con el kanji 影 en grande. Es la única página oscura del sitio.

**Qué muestra**

1. Estado: «Activo ahora» con punto verde si el último latido tiene menos de 5 minutos; si no, «En reposo · visto por última vez hace N». Junto al estado, el tipo de tarea en curso.
2. Cuatro cifras: tokens hoy, tokens esta semana, trabajos completados y días encendido sin caídas.
3. Mapa de actividad: una cuadrícula de las últimas 26 semanas, un cuadro por día, con cuatro niveles de intensidad.
4. Proyectos en los que ha trabajado: repos públicos de la familia Ju's, con su último cambio y fecha.
5. Modelos usados, como porcentaje del total.
6. Una línea fija: «Solo se muestran datos del perfil personal de Kage».

**Contrato de `kage.json`**

```json
{
  "version": 1,
  "generado": "2026-12-01T15:04:05Z",
  "ultimo_latido": "2026-12-01T15:03:50Z",
  "tarea_actual": "revisando un PR",
  "tokens": { "hoy": 0, "semana": 0, "total": 0 },
  "trabajos": { "completados": 0, "prs_revisados": 0, "entradas_publicadas": 0 },
  "dias_encendido": 0,
  "actividad": [ { "fecha": "2026-12-01", "trabajos": 0 } ],
  "proyectos": [ { "repo": "jus-kage", "ultimo_cambio": "[DESCRIPCIÓN]", "fecha": "2026-12-01" } ],
  "modelos": [ { "nombre": "sonnet", "porcentaje": 0 } ]
}
```

`tarea_actual` es una de una lista corta y fija de tipos («revisando un PR», «escribiendo código», «publicando en el diario», «en reposo»). Nunca lleva texto libre.

**Reglas de `kage.js`**

- La URL del archivo se configura en `hugo.toml` (`params.kageStatsUrl`).
- La página debe verse completa sin datos: si la descarga falla o tarda, muestra «Sin datos por ahora» en cada bloque, nunca un bloque vacío ni un error técnico.
- Trata el contenido del archivo como texto: insértalo con `textContent`, nunca con `innerHTML`.
- Ignora campos que no conozca y no falla si falta alguno.
- Opción `params.kageMostrarCifras`: si es `false`, los tokens se muestran como barras relativas, sin números.

**Privacidad (obligatorio)**

Esta página es pública. `kage.json` solo puede contener datos del perfil `personal/` de Kage y de repos públicos. Nada de un perfil de empresa: ni nombres de repos, ni títulos de PRs o tareas, ni conteos, ni consumo. El sitio no debe pedir ni mostrar ningún dato fuera del contrato de arriba. Generar el archivo es trabajo de `jus-kage`, no de este repo.

## Publicación

GitHub Pages con GitHub Actions: cada `push` a `main` construye el sitio con Hugo y lo publica. El dominio propio se configura después, cuando el usuario lo elija.

## Fases

**Fase 1: sitio base.** Estructura, estilos, cabecera y pie, portada completa, `data/proyectos.yaml` con los cinco proyectos, una entrada de ejemplo marcada como tal, y publicación automática.
Lista cuando: el sitio se publica solo al hacer `push`, la portada coincide con el diseño y se ve bien a 390 px y a 1360 px.

**Fase 2: diario.** Lista con filtro por tipo, página de entrada con video incrustado, y un arquetipo de Hugo para crear entradas con `hugo new`.
Lista cuando: publicar una entrada es crear un archivo y hacer `push`.

**Fase 3: proyectos y sobre mí.** Página de proyectos con detalle y enlaces entre proyectos y entradas del diario.
Lista cuando: desde cada proyecto se llega a sus entradas, y desde cada entrada a su proyecto.

**Fase 4: vista de Kage.** Página `/kage/` y `kage.js` contra un `kage.json` de prueba guardado en `static/`.
Lista cuando: la página se ve bien con datos, sin datos y con un archivo incompleto.

**Fase 5: conexión real.** Apuntar `kageStatsUrl` al archivo que publica Kage. Depende de que `jus-kage` ya lo genere.

## Lo que debe aportar el usuario

- La frase de presentación de la portada y el texto de «Sobre mí».
- El enlace a su canal de video y su correo de contacto.
- Las primeras entradas del diario.
- La confirmación de las descripciones de `jus-kiri`, `jus-hashi` y `jus-michi`.
- El dominio, cuando lo decida.
- Si quiere mostrar las cifras de tokens o solo barras relativas.

## Fuera de alcance

Comentarios, buscador, inicio de sesión, analítica, versión en otros idiomas, y cualquier parte del panel privado de Kage.
