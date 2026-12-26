# Cosas Joan

Blog personal hecho con [Jekyll](https://jekyllrb.com/) y publicado con GitHub Pages en <https://cefaloide.github.io/blog/>.

## Escribir una entrada

Crea `_posts/AAAA-MM-DD-titulo-de-la-entrada.md`:

```markdown
---
title: "Título de la entrada"
date: 2027-01-15 10:00:00 +0100
categories: ["Arduino"]
tags: ["arduino", "mp3"]
---
Introducción que sale en la portada.

<!--more-->

Resto del texto.
```

Al hacer push a `main`, GitHub Pages lo publica solo.

- **Fecha:** incluye la zona horaria (`+0100` en invierno, `+0200` en verano). Sin ella, Jekyll lee la hora como UTC, y las entradas con fecha futura no se publican.
- **Imágenes:** guárdalas en `assets/uploads/AAAA/MM/` y enlázalas con `![Descripción]({{ '/assets/uploads/AAAA/MM/foto.png' | relative_url }})`.
- **YouTube:** `{% include youtube.html id="ID_DEL_VIDEO" title="Título" %}`.
- **Categoría nueva:** añádela a `_data/categories.yml` y copia uno de los archivos de `category/`.
- **Código con `{{` o `{%`:** enciérralo entre `{% raw %}` y `{% endraw %}`.

## Verlo en local

```sh
bundle install
bundle exec jekyll serve
```

Se abre en <http://localhost:4000/blog/>.

## Redirecciones desde el blog antiguo

`docs/redirecciones.htaccess` contiene las reglas para enviar las URLs de WordPress a este sitio.
