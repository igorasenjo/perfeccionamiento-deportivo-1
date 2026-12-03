# Perfeccionamiento Deportivo I (Fútbol) — Apuntes

Libro de apuntes en Quarto, publicado con GitHub Pages.

## Antes del primer render

Copia en esta carpeta:

- `images/` → todas las imágenes de los temas (`.png` y `.svg`).
- `_ficha.qmd` → la ficha de la asignatura (se muestra en la portada).
- `referencias.bib` → la bibliografía.

## Generar el libro

```bash
quarto render
```

El libro se genera en `docs/`. Para verlo en local con recarga automática: `quarto preview`.

## Publicar en GitHub Pages

1. Sube el repositorio a GitHub, incluida la carpeta `docs/`.
2. En **Settings → Pages**, en *Source* elige **Deploy from a branch**, rama `main` y carpeta `/docs`.
3. Cada vez que cambies algo: `quarto render`, y después commit y push.

## Añadir un tema nuevo

1. Crea `tema-04.qmd` empezando con `# Título del tema {#sec-tema4}`.
2. Añádelo en `_quarto.yml`, dentro de `chapters:`.
3. Dentro del tema usa `##` para los apartados y `###` para los subapartados.
