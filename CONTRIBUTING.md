# Guía de contribución

## Flujo recomendado

1. Actualizar la rama principal: `git switch main` y `git pull origin main`.
2. Crear una rama para la actividad: `git switch -c feature/<modulo>-<descripcion>`.
3. Realizar cambios pequeños y enfocados.
4. Ejecutar las pruebas disponibles antes de enviar cambios.
5. Revisar el diff con `git diff` y confirmar que no se incluyan secretos o archivos temporales.
6. Crear commits descriptivos y subir la rama.
7. Abrir un Pull Request hacia `main`, describiendo el objetivo, archivos afectados y pruebas ejecutadas.
8. Integrar únicamente después de la revisión del grupo.

## Convención de commits

Usar prefijos sencillos:

- `feat:` nueva funcionalidad.
- `fix:` corrección de errores.
- `docs:` documentación.
- `test:` pruebas.
- `refactor:` reorganización interna sin cambiar el comportamiento.
- `chore:` configuración y mantenimiento.

Ejemplo: `docs: documentar distribución y arquitectura por capas`.

## Dependencias entre capas

`controllers` puede invocar `services`; `services` puede invocar `repositories` y utilizar `models`; `repositories` utiliza los modelos necesarios para almacenar y recuperar datos. Evitar dependencias inversas: los modelos y repositorios no deben importar controladores.
