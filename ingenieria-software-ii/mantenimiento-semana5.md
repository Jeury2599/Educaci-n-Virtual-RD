# Mantenimiento evolutivo del componente de autenticación

**Proyecto:** Educación Virtual RD  
**Asignatura:** Ingeniería de Software II  
**Actividad:** Semana 5 - Mantenimiento y refactorización  
**Fecha:** 30/11/2026

## 1. Componente intervenido

Se continuó trabajando con el módulo de autenticación que se había seleccionado en las unidades anteriores. Este componente valida las credenciales del usuario y permite consultar o cerrar una sesión.

La actividad se concentró en `InMemorySessionManager`, específicamente en el método `user_id_for`. El resto del flujo de inicio de sesión se mantuvo igual.

## 2. Hallazgo de la evaluación anterior

En la primera versión, `user_id_for` realizaba varias tareas dentro de un solo método: comprobaba si el token estaba vacío, calculaba su resumen, buscaba la sesión, revisaba si había vencido y eliminaba el registro cuando ya no era válido.

En la medición de referencia, el módulo de autenticación tenía 93.75 % de cobertura de sentencias y 70 % de cobertura de ramas. La batería inicial contaba con cuatro pruebas unitarias. El método `user_id_for` tenía una complejidad ciclomática estimada de 4 y ocupaba 15 líneas.

El principal punto a mejorar era la concentración de decisiones en ese método y la falta de pruebas para algunos casos límite, como tokens vacíos, sesiones vencidas y duraciones no válidas.

## 3. Estrategia de mantenimiento

Se aplicó mantenimiento perfectivo, porque el objetivo fue ordenar el código y facilitar su mantenimiento sin cambiar la función que recibe el usuario. También se ampliaron las pruebas como medida preventiva para detectar errores en futuras modificaciones.

Esta estrategia fue adecuada porque el problema no era una función nueva que hubiera que agregar, sino la forma en que estaba organizado el control de sesiones.

## 4. Refactorización aplicada

Se utilizó la técnica **Extract Method** (extraer método). La búsqueda y comprobación de la sesión se trasladó a un método privado llamado `_active_user_id`. El método público `user_id_for` quedó encargado solamente de solicitar el resultado.

### Antes

```python
def user_id_for(self, token: str) -> str | None:
    if not token:
        return None

    digest = self._token_digest(token)
    record = self._sessions.get(digest)
    if record is None:
        return None

    user_id, expires_at = record
    if time.monotonic() >= expires_at:
        self._sessions.pop(digest, None)
        return None

    return user_id
```

### Después

```python
def _active_user_id(self, token: str) -> str | None:
    if not token:
        return None

    digest = self._token_digest(token)
    session = self._sessions.get(digest)
    if session is None:
        return None

    user_id, expires_at = session
    if time.monotonic() >= expires_at:
        self._sessions.pop(digest, None)
        return None

    return user_id

def user_id_for(self, token: str) -> str | None:
    return self._active_user_id(token)
```

La lógica de validación no se eliminó; se colocó en un método con una responsabilidad más concreta. De esta forma, el método público tiene menos instrucciones y el proceso de búsqueda y expiración se puede revisar por separado.

## 5. Pruebas después del cambio

Se conservaron las cuatro pruebas iniciales y se agregaron siete casos para revisar situaciones que no estaban cubiertas:

- Token vacío.
- Token que no existe.
- Sesión vencida.
- Duración de sesión igual a cero.
- Intento de guardar una contraseña vacía.
- Inicio de sesión con correo o contraseña vacíos.
- Revocación de un token vacío.

**Resultado:** las once pruebas finalizaron correctamente. No se detectaron fallos en las pruebas ejecutadas.

### Comparación de cobertura del módulo

| Métrica | Antes | Después |
|---|---:|---:|
| Pruebas unitarias | 4 | 11 |
| Cobertura de sentencias | 93.75 % | 100 % |
| Cobertura de ramas | 70 % | 100 % |
| Pruebas aprobadas | 4 de 4 | 11 de 11 |

Los porcentajes corresponden al archivo de código del módulo de autenticación, medido con Coverage.py y seguimiento de ramas. No representan la cobertura de una plataforma web completa.

## 6. Impacto de la mejora

El método `user_id_for` pasó de 15 líneas y complejidad ciclomática 4 a 3 líneas y complejidad 1. La lógica de decisión quedó en `_active_user_id`, que mantiene una complejidad 4. Por tanto, el cambio no elimina las decisiones del proceso ni reduce por sí solo la complejidad total del recorrido; las separa y deja el método público más sencillo.

La cobertura de ramas subió de 70 % a 100 % en el módulo. Esto indica que las alternativas de decisión presentes en ese archivo fueron recorridas por las pruebas ejecutadas. La mejora facilita localizar la lógica de expiración y reduce el riesgo de modificar por accidente el método público cuando se trabaje con sesiones.

No se realizó una prueba de carga ni una medición de tiempo de respuesta de una aplicación desplegada. El proyecto todavía no cuenta con una API conectada a una base de datos real, por lo que no sería correcto presentar resultados de rendimiento de producción.

## 7. Control de versiones

El cambio se registró en GitHub en una rama separada:

`ingenieria-software-ii/mantenimiento-semana5`

Archivos modificados:
- `autenticacion_estrategia.py`: separación de la consulta de sesiones.
- `test_autenticacion_estrategia.py`: siete pruebas adicionales.
- `mantenimiento-semana5.md`: descripción del trabajo y resultados.
- `evidencia-pruebas-semana5.txt`: salida de las pruebas realizadas.
- `diagrama-refactorizacion-sesiones.puml`: representación del flujo actualizado.

Los cambios quedaron asociados a commits de GitHub. La rama permite revisar las modificaciones sin reemplazar directamente la versión anterior del componente.

## 8. Conclusión

La mejora fue pequeña, pero atiende un problema concreto que se había observado en la evaluación anterior. Separar la validación de la sesión permite que el método principal sea más fácil de entender y que los casos de expiración se prueben de forma específica.

Las once pruebas aprobadas muestran que el comportamiento previsto se conserva para los escenarios revisados. Como siguiente paso, conviene sustituir el almacenamiento de sesiones en memoria por uno persistente cuando se integre el módulo al backend de la plataforma.

## Referencias de trabajo

- Repositorio Educación Virtual RD: https://github.com/Jeury2599/Educaci-n-Virtual-RD
- Código del componente: https://github.com/Jeury2599/Educaci-n-Virtual-RD/tree/ingenieria-software-ii/mantenimiento-semana5/ingenieria-software-ii
- Documentación de Coverage.py: https://coverage.readthedocs.io/
