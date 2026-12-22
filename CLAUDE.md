# CLAUDE.md

## Qué es
Mesa de Cotejo: demo de una mesa de operación para atender reclamos por suplantación de identidad con los plazos de la Ley Estatutaria 2573 de 2026 (Colombia). Datos ficticios. Página estática, sin compilación ni dependencias.

El README explica qué hace cada archivo y en qué orden se cargan.

## Cómo se corre
Sirve la carpeta (por ejemplo `python -m http.server`) y abre `abrir_local.html`. Con `#en` o `#pt` al final abre en inglés o en portugués.

## Cómo se prueba
- `node pruebas.js` y `node casos_reales.js`. GitHub Actions corre los dos.
- Un texto nuevo en pantalla va también en `idioma-en.js` y en `idioma-pt.js`.

## Cómo se publica
- `index.html` es la versión que se abre dentro de Claude (sin `<!doctype>`). `abrir_local.html` es la misma página con el documento completo. Si cambia una, cambia la otra: una prueba lo exige.
- La demo pública sale de la rama `gh-pages`: los `.js` y `estilos.css` de `main`, y `abrir_local.html` guardado como `index.html`. Un cambio en `main` no llega a la web hasta actualizar esa rama.

## Qué no tocar
- Las fechas legales las calcula el código del calendario, nunca una IA.
- No existe el botón «rechazar» (art. 10 de la ley).
- El asistente con IA solo funciona dentro de Claude: en la web no se ofrece.
- Teléfonos, cédulas y direcciones de los datos de ejemplo van enmascarados también en el código.
- El estilo de la página (azul marino, Libre Franklin y Source Sans).
