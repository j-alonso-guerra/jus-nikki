# Ju's Nikki (日記)

Página principal de la familia Ju's: el diario, el índice de proyectos y, más adelante, la
vista pública de [Kage](https://github.com/j-alonso-guerra/jus-kage). Es un sitio estático
hecho con [Hugo](https://gohugo.io/), con plantillas propias y CSS escrito a mano: sin tema,
sin frameworks y sin JavaScript. La especificación completa está en [PLAN.md](PLAN.md).

Publicado en <https://j-alonso-guerra.github.io/jus-nikki/>.

**Estado: fase 1 terminada** (sitio base: portada, estilos, cabecera, pie y publicación
automática). El diario completo, la página de proyectos y la vista de Kage son las fases 2
a 4 y todavía no existen: hoy esas páginas solo muestran un marcador.

## Uso

```bash
hugo server                  # http://localhost:1313/jus-nikki/, recarga al guardar
hugo build --gc --minify     # deja el sitio en public/
```

## Instalación

Solo hace falta Hugo 0.170.1 o posterior, edición estándar. La edición extended dejó de
existir en la 0.170.0. No hay Node, npm ni empaquetador.

```bash
V=0.170.1
curl -fsSLO "https://github.com/gohugoio/hugo/releases/download/v${V}/hugo_${V}_linux-amd64.tar.gz"
tar -xzf "hugo_${V}_linux-amd64.tar.gz" hugo
install -m755 hugo ~/.local/bin/hugo
```

## Publicar una entrada

Una entrada es un archivo Markdown en `content/diario/`. Al hacer `push` a `main`, el sitio
se construye y se publica solo.

```yaml
---
title: "Título de la entrada"
date: 2026-12-01
miniatura: "img/x.jpg"   # opcional; ruta dentro de static/
proyecto: jus-kage       # opcional; enlaza la entrada con un proyecto
---
```

Todas las entradas son bitácoras de código. Sin `miniatura`, la tarjeta muestra un recuadro
índigo con el nombre del proyecto. El arquetipo para `hugo new` llega en la fase 2.

## Estructura

```
jus-nikki/
├─ hugo.toml                 configuración, menú y datos del pie
├─ content/
│  ├─ _index.md              portada (título y frase de presentación)
│  ├─ diario/                una entrada = un archivo Markdown
│  ├─ proyectos/_index.md    marcador hasta la fase 3
│  ├─ kage/_index.md         marcador hasta la fase 4
│  └─ sobre-mi.md
├─ data/proyectos.yaml       la familia Ju's y sus estados
├─ layouts/
│  ├─ baseof.html            esqueleto de todas las páginas
│  ├─ home.html              portada
│  ├─ list.html              listas (diario y secciones)
│  ├─ single.html            entrada y páginas sueltas
│  ├─ _partials/             cabecera, pie, tarjeta de entrada, tarjeta de proyecto
│  └─ _shortcodes/correo.html
├─ assets/css/main.css       toda la hoja de estilos
├─ static/favicon.svg
└─ .github/workflows/deploy.yml
```

## Proyectos

La cuadrícula de la portada sale de `data/proyectos.yaml`. Cada proyecto lleva `repo`,
`kanji`, `lectura`, `significado`, `descripcion`, `estado` y, si ya tiene repo, `url`.
Los estados son `construccion`, `siguiente`, `idea` y `listo`; cualquier otro se muestra
como «Idea» y Hugo avisa al construir.

## Correo de contacto

La dirección solo aparece en «Sobre mí», con el shortcode `{{< correo >}}`. Está partida
en `correoUsuario` y `correoDominio` en `hugo.toml`, y en el HTML lleva tramos falsos
ocultos con CSS. Una persona la ve y la copia bien; un recolector automático no la
encuentra seguida ni en el repo ni en la página. No lleva enlace `mailto` a propósito.

## Publicación

GitHub Pages con GitHub Actions. `.github/workflows/deploy.yml` construye con Hugo y
publica en cada `push` a `main`; también se puede lanzar a mano desde la pestaña Actions.
El workflow sustituye `baseURL` por la dirección real de Pages, así que el día que haya
dominio propio basta con configurarlo en GitHub y cambiar `baseURL` en `hugo.toml`.

## Diferencias con el plan

- **Sin edición extended.** El plan la pide, pero ya no existe; se usa la estándar.
- **Estructura de plantillas.** Se usa la que documenta Hugo hoy (`layouts/home.html`,
  `_partials/`, `_shortcodes/`) en lugar de `_default/`, `index.html` y `partials/`.
- **Enlaces de la portada.** Los botones llevan a `/diario/` y `/proyectos/`, no a anclas.
- **Sin video por ahora.** El plan describe un diario en video y en código, pero todavía no
  hay canal. No existen el tipo `video`, el campo `video` ni el enlace al canal en el pie, y
  la portada habla solo de código. Cuando haya canal, se retoma lo que dice el plan.
- **Pie.** El correo no va en el pie: hay un enlace «Contacto» que lleva a «Sobre mí».
