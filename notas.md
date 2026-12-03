# Notas para editar el libro

Libro hecho con [Quarto](https://quarto.org). La web se genera en `docs/` y se publica con GitHub Pages (rama `main`, carpeta `/docs`).

## Actualizar la web

```bash
quarto render
git add .
git commit -m "Describe el cambio"
git push
```

Para verlo en local mientras editas: `quarto preview`.

## Añadir un tema

1. Crea `tema-XX.qmd` empezando con `# Título del tema {#sec-temaXX}`.
2. Añádelo en `_quarto.yml`, dentro de `chapters:`.
3. Usa `##` para los apartados y `###` para los subapartados.

## Archivos

- `_quarto.yml`: configuración del libro.
- `ucjc.css`: estilo UCJC.
- `pdf-boton.html`: botón de descarga en PDF.
- `_ficha.qmd`: ficha de la asignatura.
- `referencias.bib`: bibliografía.
- `images/`: figuras.
