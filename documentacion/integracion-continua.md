# Integración continua del proyecto

## Propósito

Se incorporó un flujo básico de integración continua con GitHub Actions para el repositorio Educación Virtual RD. Como el proyecto se encuentra en fase de análisis y documentación, el flujo valida los recursos que realmente existen: archivos Markdown y diagramas escritos en PlantUML. No intenta ejecutar pruebas de una aplicación que todavía no ha sido implementada.

## Herramienta seleccionada

Se seleccionó GitHub Actions porque está integrada con el repositorio, permite ejecutar tareas al recibir cambios y deja visibles los resultados en la pestaña Actions. De esta manera, no es necesario instalar ni administrar un servidor de integración continua independiente para esta etapa.

## Cambio utilizado para validar el flujo

La actualización consiste en incorporar el archivo de configuración `.github/workflows/ci.yml`, la configuración de reglas de Markdown y esta guía de integración continua. El cambio queda registrado en el historial de Git y activa el flujo al publicarse en la rama principal. También se ejecuta cuando se abre o actualiza un Pull Request dirigido a `main`, siempre que afecte los archivos contemplados.

## Etapas automatizadas

1. **Preparación:** GitHub Actions descarga el contenido del repositorio y prepara Node.js y Java.
2. **Validación documental:** markdownlint-cli2 comprueba reglas básicas de estructura y formato en los archivos Markdown.
3. **Validación de UML:** PlantUML comprueba la sintaxis de los diagramas fuente ubicados en `diagramas-uml/`.
4. **Generación de resultados:** PlantUML exporta los cuatro diagramas a SVG.
5. **Conservación del resultado:** GitHub Actions publica los archivos SVG como un artefacto descargable de la ejecución.

El flujo se activa con cambios relevantes en la rama `main`, con Pull Requests hacia esa rama y manualmente mediante `workflow_dispatch`.

## Archivo de configuración

El flujo se encuentra en `.github/workflows/ci.yml`. La configuración de markdownlint está en `.markdownlint-cli2.jsonc`. El permiso del flujo se limita a lectura del repositorio (`contents: read`), ya que la validación no necesita modificar el código ni los documentos.

## Criterios de aprobación

La ejecución se considera satisfactoria cuando se cumplen las siguientes condiciones:

- Todos los archivos Markdown incluidos en el repositorio pasan las reglas configuradas.
- PlantUML no informa errores de sintaxis en los diagramas.
- Se generan exactamente cuatro archivos SVG.
- El artefacto `diagramas-uml-svg` se publica correctamente.

Si una validación falla, el trabajo termina con error y el detalle queda disponible en los registros de la ejecución. El cambio debe corregirse antes de considerarlo validado.

Durante la primera ejecución real, la revisión de Markdown terminó correctamente, pero PlantUML detectó un error en el diagrama de casos de uso. Se corrigió el texto multilínea de la etiqueta del caso de uso para utilizar el salto de línea escapado que admite PlantUML. También se ajustó el flujo para revisar cada archivo `.puml` por separado, de modo que los registros identifiquen el diagrama que se está comprobando. La segunda ejecución permite verificar la corrección.

## Resultados de ejecución

Este apartado se completará con el estado, la fecha y el enlace de la ejecución real generada por GitHub Actions. No se considera válida una captura recreada ni una ejecución que no aparezca en el historial del repositorio.

## Aporte al proceso de desarrollo

La automatización evita depender únicamente de una revisión manual para detectar errores de formato o diagramas con sintaxis incorrecta. También establece una comprobación repetible para cada modificación, conserva los resultados de los diagramas y permite revisar el estado del cambio antes de incorporarlo a la rama principal.

Este flujo es una primera práctica de integración continua y gestión de configuración. Cuando se implementen el frontend, el backend y la base de datos, deberá ampliarse con compilación, pruebas unitarias, pruebas de integración, análisis de dependencias y controles de seguridad apropiados para las tecnologías que se seleccionen.
