# Nota técnica de versión 1.0.1

**Proyecto:** Educación Virtual RD  
**Tipo de versión:** actualización documental y de gestión de configuración  
**Fecha:** 15 de diciembre de 2026  
**Rama de trabajo:** `feature/semana-7-gestion-configuracion`

## Alcance

La versión 1.0.1 reúne una mejora de organización del repositorio. Se incorporan reglas de contribución para ramas, mensajes de commits y Pull Requests, junto con una guía de gestión de configuración. No representa una versión funcional ni un despliegue de la plataforma educativa.

## Cambios incluidos

- Se documentó la estrategia de ramas para separar la línea principal de los trabajos en curso.
- Se establecieron prefijos recomendados para mensajes de commits.
- Se definió el flujo de revisión mediante Pull Requests antes de integrar cambios a `main`.
- Se agregó el archivo `VERSION` para identificar el estado documental del repositorio.
- Se actualizó el README para enlazar las nuevas guías.

## Compatibilidad y limitaciones

Los cambios son compatibles con la documentación existente y no modifican funcionalidades de software, debido a que el frontend, backend y base de datos aún no están implementados. La integración continua disponible valida archivos Markdown y diagramas PlantUML.

## Verificación

La incorporación se realizará mediante Pull Request. La solicitud deberá revisarse antes del merge y la ejecución de GitHub Actions deberá finalizar correctamente. El commit de integración será el punto de referencia de esta actualización.

## Identificación

**Versión documental: 1.0.1**

El archivo `VERSION` es la referencia textual vigente de la versión. La etiqueta Git correspondiente deberá crearse cuando la herramienta de publicación de versiones esté disponible para este flujo.
