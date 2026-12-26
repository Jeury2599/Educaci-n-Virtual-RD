# Tarea VIII: monitoreo y optimización

**Proyecto:** Educación Virtual RD  
**Actividad:** monitoreo y optimización en producción  
**Alcance de la práctica:** flujo automatizado de validación del repositorio  
**Herramientas:** GitHub Actions, Node.js, PlantUML y Smetana

## 1. Alcance de la medición

En el repositorio actual no hay una aplicación desplegada ni un backend ejecutándose al que se le pueda medir el tiempo de respuesta de una pantalla o una API. Por esa razón, para esta práctica se utilizó el proceso automatizado que sí está funcionando dentro del proyecto: el flujo de GitHub Actions que revisa los archivos Markdown y los diagramas UML.

La medición corresponde al rendimiento del proceso de validación continua, no al rendimiento de una plataforma educativa en producción. Esta diferencia es importante para no presentar como medidos indicadores que todavía no se pueden obtener.

## 2. Funcionalidad o proceso monitoreado

Se monitoreó el flujo **Integración continua - Educación Virtual RD**, ubicado en `.github/workflows/ci.yml`.

El flujo realiza estas comprobaciones:

1. Descarga el repositorio.
2. Prepara Node.js y ejecuta markdownlint sobre los archivos Markdown.
3. Prepara Java y descarga PlantUML.
4. Comprueba la sintaxis de los cuatro diagramas fuente.
5. Genera los cuatro diagramas en formato SVG.
6. Publica los SVG como artefacto de la ejecución.

## 3. Indicadores utilizados

Se tomaron tres indicadores que pueden comprobarse desde el historial y los registros de GitHub Actions:

- **Duración total:** diferencia entre la hora de inicio y la hora de finalización del flujo.
- **Resultado de ejecución:** éxito o fallo de la validación.
- **Resultado generado:** cantidad de diagramas SVG publicados como artefacto.

No se registró consumo de memoria ni tiempo de respuesta de usuarios porque el flujo no es una aplicación web y el repositorio no tiene una instancia de producción.

## 4. Medición inicial

Se tomó como referencia la ejecución **#8**, que terminó correctamente.

| Indicador | Resultado inicial |
|---|---|
| Ejecución | #8 |
| Fecha | 16 de diciembre de 2026 |
| Duración total | 28 segundos |
| Resultado | Success |
| Diagramas generados | 4 SVG |
| Preparación de Node.js | Descargó Node.js 20.20.2 |
| Preparación de Graphviz | Ejecutó `apt-get update` e instaló Graphviz |

En los registros se observa que la descarga y preparación de Node.js comenzó alrededor de las 01:31:39 UTC. También se observa que la instalación de Graphviz comenzó a las 01:31:45 UTC y que la descarga de PlantUML inició alrededor de las 01:31:51 UTC. Esto permite identificar tiempo dedicado a preparar herramientas antes de validar los diagramas.

**Evidencia:** [Ejecución inicial #8 en GitHub Actions](https://github.com/Jeury2599/Educaci-n-Virtual-RD/actions/runs/49693499427).

## 5. Optimización aplicada

A partir de los registros se hicieron dos ajustes en el flujo.

### 5.1. Uso de Node.js 24 desde la caché del runner

El flujo utilizaba Node.js 20 y lo descargaba durante la ejecución. Se cambió a Node.js 24. En la ejecución posterior, GitHub Actions encontró la versión 24.24.0 en la caché del entorno y no tuvo que descargarla.

### 5.2. Sustitución de Graphviz por Smetana

Antes se ejecutaban `apt-get update` y la instalación de Graphviz en cada corrida. Se cambió la generación de los diagramas para utilizar Smetana mediante `-Playout=smetana`.

Smetana es un motor de distribución integrado en PlantUML. Permite generar los tipos de diagramas compatibles sin instalar Graphviz por separado. Se aplicó el parámetro tanto en la comprobación como en la generación de SVG.

La documentación de PlantUML explica esta opción en [Layout Engines](https://plantuml.com/layout-engines) y en [Graphviz and Smetana](https://plantuml.com/en/graphviz-dot).

## 6. Comparación antes y después

| Indicador | Antes: ejecución #8 | Después: ejecución #10 |
|---|---:|---:|
| Duración total | 28 s | 31 s |
| Resultado | Success | Success |
| Node.js | 20.20.2 descargado | 24.24.0 encontrado en caché |
| Instalación de Graphviz | Sí | No |
| Diagramas SVG generados | 4 | 4 |
| Artefacto publicado | Sí | Sí |

La ejecución #9 se utilizó como prueba intermedia: ya usaba Node.js 24 desde la caché, pero todavía instalaba Graphviz. Su duración total fue de 33 segundos y terminó correctamente. En la ejecución #10 se aplicó también Smetana y se eliminó la instalación de Graphviz.

### Lectura de los resultados

La duración total pasó de 28 a 31 segundos en la comparación entre las ejecuciones #8 y #10. Por lo tanto, **esta muestra no demuestra una reducción del tiempo total del flujo**. El tiempo total puede variar por la disponibilidad del runner, las descargas externas y la carga del servicio.

La mejora sí eliminó el paso de actualización e instalación de Graphviz, que ocupaba aproximadamente 6,3 segundos en la ejecución inicial según las marcas de tiempo del registro. También se evitó descargar Node.js 20 al utilizar la versión 24 disponible en caché. El flujo conservó las mismas comprobaciones y produjo los cuatro SVG.

La conclusión técnica es que se redujeron operaciones de preparación y dependencias externas, pero hacen falta más ejecuciones comparables para confirmar una disminución estable del tiempo total.

## 7. Verificación posterior

La ejecución **#10** terminó con conclusión `success`. Los pasos de validación Markdown, preparación de Java y Node.js, comprobación de los cuatro diagramas, generación SVG y publicación del artefacto finalizaron correctamente.

- [Ejecución optimizada #10](https://github.com/Jeury2599/Educaci-n-Virtual-RD/actions/runs/51873419027)
- [Artefacto diagramas-uml-svg](https://github.com/Jeury2599/Educaci-n-Virtual-RD/actions/runs/51873419027/artifacts/17881329880)
- [Verificación del repositorio después de publicar esta documentación: ejecución #12](https://github.com/Jeury2599/Educaci-n-Virtual-RD/actions/runs/51873595966)
- [Verificación final del informe actualizado: ejecución #13](https://github.com/Jeury2599/Educaci-n-Virtual-RD/actions/runs/51873754208)
- [Configuración actual del flujo](../.github/workflows/ci.yml)

## 8. Limitaciones y próximo paso

Esta práctica permitió monitorear y optimizar el proceso de validación del repositorio. No sustituye una prueba de rendimiento de la plataforma educativa. Para medir una funcionalidad de usuario en producción será necesario implementar y desplegar al menos un módulo.

Como siguiente paso, se recomienda implementar el catálogo de cursos (RF03) y medir su API con datos de prueba. Se podrán registrar el tiempo de respuesta promedio y percentil 95, la cantidad de solicitudes por segundo y la tasa de errores. Si los resultados muestran consultas lentas, una posible optimización sería paginar el catálogo y agregar índices a los campos usados para buscar o filtrar cursos.

## 9. Conclusión

El monitoreo permitió localizar dos tareas de preparación que se repetían en cada ejecución: descargar Node.js y actualizar el sistema para instalar Graphviz. Se ajustó el flujo para aprovechar Node.js desde la caché y utilizar Smetana, que viene integrado en PlantUML.

La validación posterior terminó correctamente y generó los cuatro diagramas SVG. Aunque el tiempo total de la ejecución de prueba no fue menor, se redujeron pasos de instalación y se mantuvieron los resultados esperados. La experiencia confirma que una optimización debe evaluarse con mediciones posteriores y no darse por exitosa solo porque se haya cambiado la configuración.

## Referencias

GitHub. (s. f.). *GitHub-hosted runners*. https://docs.github.com/en/actions/concepts/runners/github-hosted-runners

PlantUML. (s. f.). *Layout engines and options*. https://plantuml.com/layout-engines

PlantUML. (s. f.). *Test your GraphViz installation*. https://plantuml.com/en/graphviz-dot
