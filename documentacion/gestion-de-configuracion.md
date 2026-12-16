# Gestión de configuración del proyecto

## Objetivo

Establecer una forma de trabajo que permita controlar la evolución de Educación Virtual RD mediante ramas, commits descriptivos, solicitudes de incorporación y versiones identificables. La estrategia se adapta al estado actual del proyecto, que conserva requisitos, arquitectura, diagramas UML y documentación, pero todavía no contiene una implementación funcional de frontend, backend y base de datos.

## Estrategia de ramas

Se utilizará una estrategia sencilla basada en una rama principal protegida por revisión de cambios:

| Rama | Uso |
|---|---|
| `main` | Línea principal con cambios revisados e integrados. |
| `feature/<descripcion>` | Nuevas mejoras, documentación o funcionalidades. |
| `fix/<descripcion>` | Correcciones no urgentes. |
| `hotfix/<descripcion>` | Correcciones urgentes sobre una versión publicada. |

Cada trabajo comienza desde `main` en una rama independiente. Los cambios no deben incorporarse directamente a la rama principal mientras estén en desarrollo.

## Convención de commits

Los commits serán pequeños y estarán relacionados con una modificación concreta. Se propone utilizar los prefijos `feat:`, `fix:`, `docs:`, `ci:`, `test:` y `refactor:`. Por ejemplo:

- `docs: define strategy for branches and pull requests`
- `fix: correct validation rule in course requirements`
- `ci: update automated validation workflow`

Esta convención facilita reconocer el propósito de cada cambio al consultar el historial.

## Revisión e integración

La incorporación se realizará mediante Pull Request dirigido a `main`. La solicitud debe describir el problema o necesidad, resumir los archivos modificados y señalar las comprobaciones realizadas. Antes del merge se revisará el diff, se comprobarán los resultados de GitHub Actions y se atenderán las observaciones. Después de integrar, se verificará el commit resultante y se podrá eliminar la rama de trabajo.

Para trabajos individuales, la revisión puede realizarse como una comprobación formal del propio autor cuando no exista otro integrante disponible; en un equipo profesional conviene que la revisión la realice otra persona para aportar una verificación independiente.

## Identificación de versiones

El archivo `VERSION` identifica la versión documental del repositorio. Cada cambio de versión debe tener una nota técnica con su alcance y un registro de cambios. Se sigue el esquema MAJOR.MINOR.PATCH, sin afirmar que existe un despliegue o producto operativo mientras la plataforma permanezca en fase de diseño.

## Aplicación en la semana 7

Para esta actividad se trabaja en una rama separada denominada `feature/semana-7-gestion-configuracion`. En ella se incorporan esta guía y las reglas de contribución, y luego se agregan el identificador de versión y su nota técnica. Los commits, el Pull Request, la revisión y el resultado del merge se registran en el historial de GitHub para mantener evidencia verificable.

## Relación con la integración continua

El flujo de GitHub Actions añadido en la semana 6 continúa validando la documentación Markdown y los cuatro diagramas PlantUML. Al abrir o actualizar un Pull Request hacia `main`, estas comprobaciones permiten detectar errores antes de integrar. Como todavía no existe código funcional de la aplicación, no se presentan pruebas de compilación ni pruebas funcionales del sistema.

## Beneficios

La estrategia ofrece trazabilidad porque cada cambio queda asociado a una rama, un commit y una solicitud de incorporación. Reduce el riesgo de modificar directamente la versión estable, permite revisar el alcance antes de integrar y mantiene un historial que facilita identificar cuándo y por qué se realizaron las modificaciones.
