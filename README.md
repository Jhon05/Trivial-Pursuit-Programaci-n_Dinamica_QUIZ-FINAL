# Trivial Pursuit · Economía Matemática · v27

Proyecto listo para GitHub Pages.

Correcciones v25:

- Todas las preguntas, opciones, pistas y retroalimentaciones conservan delimitadores LaTeX para ser renderizadas con MathJax.
- Se corrigieron los escapes de LaTeX en el banco de preguntas de programación dinámica.
- Las tarjetas de pregunta usan estilo tipo libro: fondo claro, fórmulas grandes y MathJax SVG de alta calidad.
- Mantiene tablero circular, fichas solapadas, botones de finalizar partida, menú principal y ventana docente.

Para publicar: subir todos los archivos a un repositorio y activar GitHub Pages desde la rama principal.

## v26
- Se ajustaron los colores de las pistas para alta legibilidad: fondo claro, texto azul oscuro, títulos contrastados y fórmulas LaTeX visibles.


## v27
- El informe final visible para el estudiante ahora se presenta como documento pedagógico de alta calidad.
- Las fórmulas del informe se renderizan con MathJax/LaTeX antes de descargar el PDF.
- El PDF se genera capturando el informe ya maquetado y lo divide en páginas para evitar solapamientos.
- Se agregan secciones claras: resumen, gráficas, teoremas, plan de mejora, seguridad y detalle por pregunta.

## Actualización v28
- Registra intentos de salir de pantalla completa, usar Escape, cambiar de ventana, ocultar pestaña, imprimir, guardar o usar PrintScreen.
- Al tercer intento no permitido durante la partida, el quiz se anula automáticamente.
- El informe PDF se genera automáticamente con estado **QUIZ ANULADO** y nota final **0/50** en rojo.
