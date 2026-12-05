# Convenciones de Git y GitHub — Gestor de Inventarios

## 1. Introducción

El presente documento establece las convenciones y lineamientos para la gestión del código fuente, el control de versiones y los procesos de colaboración del Gestor de Inventarios mediante Git y GitHub.

Su finalidad es preservar la integridad del repositorio, mantener la trazabilidad de las modificaciones, facilitar el desarrollo simultáneo de funcionalidades y establecer mecanismos controlados para la integración de cambios.

La gestión del repositorio constituye una parte fundamental del ciclo de vida del software y deberá realizarse de manera organizada, procurando mantener la estabilidad del sistema y la coherencia entre el código fuente, la documentación y las decisiones técnicas del proyecto.

## 2. Objetivos

- Establecer criterios comunes para la utilización de Git y GitHub.
- Preservar la integridad y estabilidad de la rama principal.
- Mantener un historial de cambios comprensible y trazable.
- Facilitar el desarrollo simultáneo de funcionalidades.
- Reducir conflictos durante la integración de cambios.
- Establecer mecanismos de revisión y aprobación de contribuciones.
- Facilitar la identificación y recuperación de implementaciones anteriores.
- Promover la responsabilidad individual y colectiva sobre el código fuente.
- Favorecer la incorporación progresiva de mecanismos de integración continua.

## 3. Alcance

Las convenciones establecidas serán aplicables a las actividades relacionadas con:

- Gestión de repositorios.
- Administración de ramas.
- Registro de modificaciones mediante commits.
- Integración de cambios.
- Pull Requests.
- Gestión de conflictos.
- Seguimiento de tareas e incidencias.
- Administración de permisos.
- Integración continua.
- Publicación de versiones.
- Protección del código fuente y de la información del proyecto.

Los lineamientos podrán ampliarse conforme evolucionen la arquitectura, las herramientas y la organización del equipo de desarrollo.

## 4. Principios de control de versiones

### 4.1. Trazabilidad

Las modificaciones deberán quedar registradas mediante commits que permitan identificar su propósito, autoría y contexto.

Cuando corresponda, los cambios deberán relacionarse con requisitos, incidencias, tareas, historias de usuario o decisiones técnicas.

### 4.2. Integridad del repositorio

Las operaciones realizadas sobre el repositorio deberán preservar la integridad del código fuente, la documentación y el historial de desarrollo.

Se deberán evitar modificaciones que comprometan innecesariamente la recuperación o identificación de versiones anteriores.

### 4.3. Desarrollo independiente

Las funcionalidades, correcciones y modificaciones relevantes deberán desarrollarse preferentemente en ramas independientes.

Esta práctica permitirá aislar los cambios, facilitar su revisión y reducir el impacto sobre las implementaciones existentes.

### 4.4. Integración controlada

La incorporación de cambios a la rama principal deberá realizarse mediante mecanismos de integración que permitan verificar su compatibilidad, funcionamiento y cumplimiento de los estándares establecidos.

### 4.5. Responsabilidad sobre los cambios

Cada desarrollador será responsable de comprender las modificaciones que registre, verificar su funcionamiento y comunicar los posibles efectos sobre otros componentes del sistema.

## 5. Estrategia de ramas

### 5.1. Rama principal

La rama `main` representará la línea principal de desarrollo del Gestor de Inventarios.

Deberá contener implementaciones integradas y verificadas que mantengan un estado funcional del sistema.

Durante el desarrollo colaborativo, las modificaciones relevantes deberán incorporarse mediante Pull Requests y los mecanismos de revisión establecidos.

Se evitará utilizar la rama principal como espacio de experimentación o desarrollo de funcionalidades incompletas.

### 5.2. Ramas de funcionalidades

Las nuevas funcionalidades deberán desarrollarse en ramas destinadas a implementar una necesidad funcional o técnica identificada.

Se utilizará el prefijo `feature/`.

Ejemplos:

```text
feature/filtros-inventario
feature/historial-movimientos
feature/gestion-proveedores
feature/registro-materias-primas
```

Las funcionalidades mencionadas representan ejemplos de nomenclatura y no implican su incorporación inmediata al alcance del proyecto.

### 5.3. Ramas de correcciones

Las correcciones de errores deberán desarrollarse utilizando el prefijo `fix/`.

Ejemplos:

```text
fix/validacion-stock
fix/error-inicio-sesion
fix/formato-precios
fix/actualizacion-productos
```

### 5.4. Ramas de refactorización

Las modificaciones destinadas a mejorar la estructura interna del código sin alterar su comportamiento funcional previsto podrán utilizar el prefijo `refactor/`.

Ejemplos:

```text
refactor/gestion-localstorage
refactor/validacion-formularios
refactor/estructura-dashboard
```

### 5.5. Ramas de documentación

Las modificaciones documentales podrán desarrollarse utilizando el prefijo `docs/`.

Ejemplos:

```text
docs/estandares-y-convenciones
docs/manual-tecnico
docs/requisitos-funcionales
```

### 5.6. Ramas de pruebas

Las actividades relacionadas con la incorporación o modificación de pruebas podrán utilizar el prefijo `test/`.

Ejemplos:

```text
test/registro-productos
test/autenticacion
test/validaciones-inventario
```

### 5.7. Ramas de mantenimiento técnico

Las modificaciones relacionadas con herramientas, configuraciones, dependencias o actividades de mantenimiento podrán utilizar el prefijo `chore/`.

Ejemplos:

```text
chore/configuracion-ci
chore/actualizar-dependencias
chore/configuracion-entorno
```

### 5.8. Ramas de correcciones urgentes

Cuando sea necesario corregir un problema crítico en una versión operativa del sistema, podrán utilizarse ramas con el prefijo `hotfix/`.

Ejemplos:

```text
hotfix/error-autenticacion
hotfix/perdida-existencias
```

Su utilización deberá responder a situaciones que requieran una atención prioritaria debido al impacto del problema.

### 5.9. Nomenclatura de ramas

Los nombres de ramas deberán:

- Identificar el propósito de la modificación.
- Utilizar un prefijo correspondiente al tipo de trabajo.
- Mantener una descripción breve y comprensible.
- Utilizar letras minúsculas y guiones medios.
- Evitar nombres personales, ambiguos o genéricos.
- Mantener relación con la tarea correspondiente cuando exista.

Estructura general:

```text
tipo/descripcion-del-cambio
```

Cuando el mecanismo de seguimiento de tareas disponga de identificadores, estos podrán incorporarse al nombre de la rama.

Ejemplo:

```text
feature/hu-07-filtros-inventario
```

### 5.10. Ciclo de vida de las ramas

Las ramas de trabajo deberán mantenerse durante el desarrollo, revisión e integración de las modificaciones correspondientes.

Una vez integrados los cambios, podrán eliminarse cuando no exista una necesidad técnica para conservarlas.

Se deberá evitar la acumulación de ramas abandonadas, duplicadas o innecesarias.

### 5.11. Evolución de la estrategia

La incorporación de ramas permanentes de desarrollo, preparación de versiones, entornos de integración u otras estrategias deberá evaluarse conforme aumenten las necesidades del proyecto.

No se establece inicialmente la utilización obligatoria de ramas `develop`, `release` u otros modelos avanzados de gestión de ramas.

## 6. Convenciones de commits

### 6.1. Propósito

Los commits deberán representar modificaciones identificables dentro del historial del repositorio.

Cada commit deberá proporcionar información suficiente para comprender el propósito principal del cambio realizado.

### 6.2. Alcance de los commits

Se procurará que cada commit agrupe modificaciones relacionadas con una misma responsabilidad técnica o funcional.

Se deberán evitar commits que mezclen cambios independientes cuando puedan registrarse de manera separada.

Un commit deberá representar una unidad de cambio coherente, sin que esto implique establecer límites arbitrarios sobre la cantidad de archivos o líneas modificadas.

### 6.3. Estructura de los mensajes

Los mensajes de commit deberán redactarse preferentemente en español, utilizando verbos en infinitivo y descripciones claras del cambio realizado.

Ejemplos:

```text
Agregar validación de stock mínimo
Corregir navegación del dashboard
Actualizar requisitos funcionales
Refactorizar gestión de almacenamiento
Mejorar accesibilidad del formulario de registro
```

Se deberá evitar la utilización de mensajes ambiguos que no permitan identificar la modificación.

Ejemplos no recomendados:

```text
Cambios
Actualización
Arreglos
Prueba
Cosas nuevas
Listo
```

### 6.4. Descripción complementaria

Cuando una modificación requiera mayor contexto, el mensaje de commit podrá incluir una descripción adicional.

Esta descripción podrá explicar:

- El motivo de la modificación.
- El problema identificado.
- La decisión técnica adoptada.
- Los componentes afectados.
- Las consideraciones relevantes para futuras implementaciones.

### 6.5. Referencias a tareas e incidencias

Cuando corresponda, los commits podrán relacionarse con identificadores de requisitos, historias de usuario, tareas o incidencias.

Ejemplo:

```text
Agregar búsqueda de productos por nombre (HU-07)
```

La utilización de referencias deberá facilitar la trazabilidad sin dificultar innecesariamente la lectura del historial.

### 6.6. Verificación previa

Antes de registrar un commit, el desarrollador deberá revisar las modificaciones que serán incorporadas.

Se recomienda utilizar los mecanismos de inspección proporcionados por Git, entre ellos:

```bash
git status
git diff
git diff --staged
```

La revisión deberá permitir identificar archivos modificados, eliminaciones involuntarias, cambios incompletos e información que no deba incorporarse al repositorio.

### 6.7. Evolución de las convenciones

La incorporación de estructuras adicionales para los mensajes de commit, como Conventional Commits, podrá evaluarse cuando exista una necesidad relacionada con automatización, generación de notas de versiones o gestión avanzada de publicaciones.

Su adopción deberá establecerse de manera coordinada y no constituirá inicialmente un requisito obligatorio.

## 7. Flujo de trabajo colaborativo

El desarrollo colaborativo deberá realizarse mediante un proceso que permita organizar, implementar, verificar e integrar modificaciones de manera controlada.

### 7.1. Identificación del trabajo

Antes de iniciar una modificación relevante, deberá identificarse la necesidad funcional o técnica correspondiente.

El trabajo podrá originarse a partir de:

- Requisitos.
- Historias de usuario.
- Incidencias.
- Errores identificados.
- Mejoras técnicas.
- Necesidades de mantenimiento.
- Actividades documentales.

### 7.2. Sincronización del entorno de trabajo

El desarrollador deberá verificar el estado de su repositorio local y obtener las modificaciones correspondientes de la línea de desarrollo utilizada como base.

Se deberá evitar iniciar cambios sobre versiones desactualizadas cuando exista riesgo de incompatibilidad con modificaciones recientes.

### 7.3. Creación de la rama

Las modificaciones deberán desarrollarse en una rama apropiada para el tipo de trabajo.

La rama deberá crearse a partir de una referencia válida y actualizada del repositorio.

### 7.4. Implementación

Durante la implementación deberán aplicarse los estándares de código, convenciones de nomenclatura, requisitos y reglas de negocio correspondientes.

Los cambios deberán mantenerse dentro del alcance de la tarea, evitando modificaciones ajenas a su propósito sin una justificación técnica.

### 7.5. Verificación local

Antes de solicitar la integración de los cambios, el desarrollador deberá verificar su funcionamiento y revisar los posibles efectos sobre los componentes existentes.

Las verificaciones deberán realizarse de acuerdo con la naturaleza y alcance de la implementación.

### 7.6. Publicación de la rama

Una vez registradas las modificaciones correspondientes, la rama podrá publicarse en el repositorio remoto para facilitar la revisión, colaboración o integración.

### 7.7. Solicitud de integración

Los cambios deberán presentarse mediante un Pull Request cuando corresponda al flujo de trabajo establecido.

La solicitud deberá proporcionar información suficiente para comprender las modificaciones y realizar su evaluación técnica.

### 7.8. Revisión e integración

Las modificaciones deberán ser revisadas y verificadas antes de incorporarse a la rama principal.

Cuando se identifiquen problemas, inconsistencias o incumplimientos relevantes, deberán realizarse las correcciones correspondientes antes de aprobar su integración.

Los procedimientos específicos se establecerán en el documento de revisión de código.

## 8. Pull Requests

### 8.1. Finalidad

Los Pull Requests constituyen un mecanismo para comunicar, evaluar y solicitar la integración de modificaciones entre ramas del repositorio.

Su utilización deberá facilitar la revisión técnica, la discusión de implementaciones y la identificación de posibles problemas antes de incorporar los cambios a la línea principal de desarrollo.

### 8.2. Contenido de las solicitudes

Cada Pull Request deberá proporcionar información proporcional a la complejidad de la modificación.

Cuando corresponda, deberá incluir:

- Título descriptivo.
- Propósito de la modificación.
- Descripción de los cambios realizados.
- Tareas o incidencias relacionadas.
- Componentes afectados.
- Verificaciones y pruebas realizadas.
- Consideraciones técnicas relevantes.
- Cambios en la documentación.
- Limitaciones o riesgos identificados.

Las modificaciones visuales podrán acompañarse de capturas de pantalla cuando faciliten su revisión.

### 8.3. Alcance

Se procurará que cada Pull Request esté relacionado con una tarea, funcionalidad, corrección o conjunto coherente de modificaciones.

Las solicitudes excesivamente amplias deberán evitarse cuando dificulten la comprensión, revisión o validación de los cambios.

### 8.4. Correcciones durante la revisión

Las observaciones realizadas durante la revisión deberán evaluarse y atenderse de acuerdo con su relevancia técnica.

Las discusiones deberán centrarse en la implementación, los requisitos, los estándares y las necesidades del sistema.

Los desacuerdos técnicos deberán resolverse mediante argumentos fundamentados y mecanismos de coordinación establecidos por el equipo.

### 8.5. Aprobación

La integración de modificaciones relevantes deberá contar con la revisión y aprobación correspondiente.

El autor de una modificación no deberá considerar su implementación aprobada únicamente por haber completado el desarrollo o publicado una rama.

Los mecanismos de aprobación podrán adaptarse a la disponibilidad, responsabilidades y composición del equipo.

## 9. Integración de cambios

### 9.1. Criterios de integración

Antes de integrar una modificación deberá verificarse, según corresponda, que:

- Cumple el objetivo de la tarea.
- Mantiene la compatibilidad con los componentes existentes.
- Respeta los estándares aplicables.
- No presenta conflictos pendientes.
- Ha superado las verificaciones requeridas.
- No contiene información sensible.
- Cuenta con la aprobación correspondiente.
- Incluye las actualizaciones documentales necesarias.

### 9.2. Métodos de integración

Git permite utilizar diferentes mecanismos para integrar modificaciones, entre ellos:

- Merge.
- Squash and merge.
- Rebase and merge.

La selección del mecanismo deberá considerar la estructura del historial, la trazabilidad de los cambios y las necesidades del equipo.

Se procurará mantener una estrategia consistente dentro del repositorio.

### 9.3. Reescritura del historial

Se deberá evitar la reescritura del historial de ramas compartidas cuando pueda afectar el trabajo de otros desarrolladores.

Operaciones como el uso de `git reset`, `git rebase` o publicaciones forzadas deberán realizarse con conocimiento de sus consecuencias.

La modificación del historial compartido requerirá una justificación técnica y coordinación previa con las personas afectadas.

## 10. Gestión de conflictos

Los conflictos derivados de modificaciones simultáneas deberán resolverse mediante una revisión consciente de las implementaciones involucradas.

Durante su resolución se deberá:

- Identificar los archivos y componentes afectados.
- Comprender el propósito de las modificaciones en conflicto.
- Evaluar las alternativas de integración.
- Evitar eliminar implementaciones sin comprender su función.
- Coordinar la resolución con los desarrolladores correspondientes cuando sea necesario.
- Verificar el funcionamiento del sistema después de resolver el conflicto.

La resolución de conflictos no deberá limitarse a seleccionar automáticamente una versión del código sin evaluar sus consecuencias.

## 11. Gestión de tareas e incidencias

Las modificaciones relevantes deberán mantener una relación identificable con el mecanismo de seguimiento de trabajo adoptado por el proyecto.

Actualmente, la planificación y organización de actividades podrá gestionarse mediante herramientas como Trello y los mecanismos disponibles en GitHub.

El equipo deberá establecer criterios para:

- Identificar tareas.
- Registrar incidencias.
- Asignar responsabilidades.
- Establecer prioridades.
- Comunicar avances.
- Registrar bloqueos.
- Relacionar modificaciones con actividades planificadas.
- Verificar el cumplimiento de los objetivos.

Se deberá evitar la duplicación innecesaria de información entre diferentes herramientas de seguimiento.

## 12. Administración del repositorio y permisos

### 12.1. Administración

La administración del repositorio corresponderá a las personas autorizadas para gestionar su configuración, accesos y mecanismos de colaboración.

Las decisiones que afecten la disponibilidad, visibilidad, seguridad o integridad del repositorio deberán realizarse de manera controlada.

### 12.2. Asignación de accesos

Los permisos deberán asignarse de acuerdo con las responsabilidades y necesidades de cada integrante del equipo.

Se aplicará el principio de mínimo privilegio, procurando que cada colaborador disponga únicamente de los accesos necesarios para desarrollar sus actividades.

### 12.3. Protección de la rama principal

Durante el desarrollo colaborativo se deberán evaluar e implementar, según las capacidades disponibles en la plataforma, mecanismos de protección que permitan:

- Restringir modificaciones directas no autorizadas.
- Requerir Pull Requests.
- Establecer revisiones obligatorias cuando corresponda.
- Requerir verificaciones de integración continua.
- Prevenir eliminaciones accidentales de ramas protegidas.
- Restringir modificaciones forzadas del historial.

La configuración específica deberá adaptarse al tamaño del equipo y a las características del repositorio.

### 12.4. Gestión de colaboradores

La incorporación, modificación o revocación de accesos deberá responder a las responsabilidades y condiciones de colaboración establecidas.

Cuando un integrante finalice su participación, deberán revisarse sus permisos y accesos asociados.

### 12.5. Responsabilidades técnicas

La administración del repositorio no sustituye las responsabilidades individuales relacionadas con el desarrollo, revisión y validación de modificaciones.

Los integrantes deberán colaborar en la preservación de la integridad del proyecto y comunicar cualquier situación que pueda comprometer su funcionamiento o seguridad.

## 13. Integración continua

La integración continua permitirá ejecutar verificaciones automatizadas relacionadas con las modificaciones realizadas en el repositorio.

El Gestor de Inventarios podrá ampliar progresivamente los mecanismos existentes para incorporar:

- Verificación de sintaxis.
- Análisis estático de código.
- Validación de convenciones.
- Ejecución de pruebas automatizadas.
- Verificación de dependencias.
- Comprobaciones de seguridad.
- Validación de procesos de construcción.
- Verificación de compatibilidad entre componentes.

Las comprobaciones obligatorias deberán definirse de acuerdo con la arquitectura, las tecnologías y las necesidades reales del proyecto.

Una verificación automatizada exitosa no sustituye necesariamente la revisión técnica humana ni garantiza por sí sola la ausencia de errores.

## 14. Seguridad y confidencialidad

No deberá incorporarse al repositorio información cuya exposición pueda comprometer la seguridad, privacidad o propiedad intelectual del proyecto.

Se deberá evitar registrar:

- Contraseñas.
- Tokens de acceso.
- Claves privadas.
- Credenciales de bases de datos.
- Secretos de servicios externos.
- Archivos de configuración con información sensible.
- Datos personales o empresariales sin autorización.
- Documentación cuya clasificación requiera acceso restringido.

Los archivos excluidos del control de versiones deberán gestionarse mediante mecanismos apropiados, incluyendo `.gitignore` cuando corresponda.

La eliminación de información sensible mediante un commit posterior no garantiza su desaparición del historial del repositorio.

En caso de exposición accidental de credenciales, deberán adoptarse las medidas necesarias para invalidarlas, sustituirlas y gestionar el incidente.

## 15. Gestión de repositorios y visibilidad

La organización del Gestor de Inventarios podrá evolucionar hacia diferentes repositorios o líneas de desarrollo conforme aumenten sus necesidades técnicas, empresariales y de colaboración.

La visibilidad de cada repositorio deberá definirse considerando:

- Su finalidad.
- El alcance del código fuente.
- La clasificación de la documentación.
- Las condiciones de licenciamiento.
- Los derechos de propiedad intelectual.
- Las necesidades de colaboración.
- Los riesgos asociados a la exposición de información.

Cuando existan repositorios públicos y privados, la transferencia de modificaciones entre ellos deberá realizarse mediante procesos controlados.

No deberá publicarse código fuente, documentación o información procedente de entornos privados sin la autorización correspondiente.

La separación de repositorios deberá responder a necesidades reales y no constituirá una obligación para la arquitectura actual.

## 16. Versiones y publicaciones

Las versiones del Gestor de Inventarios deberán identificarse mediante mecanismos que permitan establecer referencias a estados determinados del sistema.

Podrán utilizarse etiquetas de Git y publicaciones de GitHub para facilitar la identificación, consulta y distribución de versiones.

Las versiones deberán conservar una relación comprensible con las modificaciones, funcionalidades y correcciones incorporadas.

Los criterios específicos de numeración, compatibilidad y publicación se establecerán en el documento de versionado semántico.

## 17. Recuperación y reversión de cambios

Cuando una modificación introduzca problemas que comprometan el funcionamiento del sistema, deberán evaluarse mecanismos de recuperación adecuados.

Se procurará conservar la trazabilidad de las modificaciones y evitar operaciones que alteren innecesariamente el historial compartido.

En ramas compartidas se priorizarán mecanismos de reversión que permitan registrar explícitamente la corrección o anulación de cambios anteriores cuando resulte adecuado.

Las operaciones de recuperación deberán considerar el impacto sobre los componentes, desarrolladores y versiones afectados.

## 18. Mantenimiento de las convenciones

Las convenciones de Git y GitHub deberán mantenerse alineadas con la evolución del Gestor de Inventarios, la estructura del equipo y las necesidades del proceso de desarrollo.

Podrán ampliarse como consecuencia de:

- La incorporación de nuevos desarrolladores.
- La evolución de la arquitectura.
- La administración de múltiples repositorios.
- La incorporación de pruebas automatizadas.
- La definición de nuevos entornos.
- La automatización de publicaciones.
- La identificación de riesgos o problemas recurrentes.
- La adopción de nuevas estrategias de colaboración.

Las modificaciones deberán responder a necesidades justificadas y favorecer un proceso de desarrollo organizado, seguro y sostenible.

La finalidad de estas convenciones es preservar la integridad del proyecto, facilitar la colaboración y mantener un historial de desarrollo comprensible, evitando procesos innecesariamente complejos.
