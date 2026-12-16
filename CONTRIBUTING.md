# Guía de contribución

## Ramas

- `main`: contiene la versión estable y revisada del proyecto.
- `feature/<descripcion>`: se utiliza para desarrollar una mejora o documentación nueva sin modificar directamente `main`.
- `fix/<descripcion>`: se utiliza para corregir errores que todavía no requieren una atención urgente.
- `hotfix/<descripcion>`: se reserva para correcciones urgentes de una versión publicada.

Los nombres de las ramas deben ser breves, descriptivos y utilizar minúsculas separadas por guiones. Cada tarea debe trabajarse en su propia rama.

## Commits

Se recomienda utilizar mensajes con un prefijo que identifique el tipo de cambio:

- `feat:` nueva funcionalidad.
- `fix:` corrección de un defecto.
- `docs:` documentación.
- `ci:` integración continua.
- `test:` pruebas.
- `refactor:` reorganización interna sin cambiar el comportamiento esperado.

El mensaje debe indicar qué se modificó, no limitarse a expresiones como "cambios" o "actualización".

## Pull Requests

1. Actualizar la rama de trabajo con respecto a `main` cuando sea necesario.
2. Abrir un Pull Request hacia `main` con descripción del objetivo y alcance.
3. Revisar los archivos modificados y comprobar que no se incluyan cambios ajenos a la tarea.
4. Verificar que los controles automáticos disponibles hayan finalizado correctamente.
5. Solicitar una revisión y resolver las observaciones antes de integrar.
6. Incorporar el cambio mediante el mecanismo de merge aprobado.
7. Eliminar la rama de trabajo después de confirmar la integración.

## Versiones

La versión del repositorio se registra en el archivo `VERSION` y se acompaña de una nota técnica dentro de `documentacion/`. Se utiliza el formato `MAJOR.MINOR.PATCH`:

- MAJOR: cambio incompatible de alcance o estructura.
- MINOR: incorporación de una capacidad o conjunto relevante de mejoras compatibles.
- PATCH: correcciones y ajustes compatibles, incluidas mejoras documentales o de configuración.

La versión debe actualizarse junto con su nota técnica y el registro de cambios. Una versión documental no debe presentarse como una versión desplegada de una plataforma funcional.
