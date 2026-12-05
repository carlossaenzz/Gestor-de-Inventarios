# Versionado semántico — Gestor de Inventarios

## 1. Introducción

El presente documento establece los criterios para la identificación, gestión, evolución y publicación de las versiones del Gestor de Inventarios.

Su finalidad es mantener un historial organizado de la evolución del software, facilitar la identificación de modificaciones y establecer mecanismos que permitan comunicar el impacto funcional y técnico de cada versión.

La gestión de versiones constituye una parte fundamental del ciclo de vida del sistema, especialmente durante la incorporación de nuevas funcionalidades, la corrección de errores, la evolución de la arquitectura y la integración de nuevos componentes.

El proyecto adopta el versionado semántico (Semantic Versioning o SemVer) como modelo de referencia para la identificación de sus versiones.

## 2. Objetivos

- Establecer criterios uniformes para la numeración de versiones.
- Identificar el alcance y el impacto de las modificaciones.
- Mantener la trazabilidad de la evolución del software.
- Facilitar la identificación de versiones estables y de desarrollo.
- Gestionar la compatibilidad entre componentes y versiones.
- Facilitar la recuperación de estados anteriores del sistema.
- Comunicar los cambios incorporados en cada publicación.
- Favorecer la coordinación entre los integrantes del equipo de desarrollo.
- Reducir los riesgos asociados a actualizaciones e incompatibilidades.

## 3. Alcance

Los lineamientos establecidos serán aplicables a la gestión de versiones del Gestor de Inventarios y podrán extenderse progresivamente a sus diferentes componentes técnicos.

Su alcance comprende:

- Versiones generales del sistema.
- Aplicaciones frontend y backend.
- Interfaces de programación de aplicaciones.
- Componentes y módulos independientes.
- Contratos de intercambio de información.
- Esquemas y mecanismos de persistencia de datos.
- Integraciones con servicios externos.
- Publicaciones y distribuciones del software.

La aplicación de estos criterios deberá considerar la arquitectura vigente, las dependencias existentes y las necesidades de compatibilidad del sistema.

## 4. Modelo de versionado semántico

El Gestor de Inventarios utilizará una estructura de versionado compuesta por tres valores numéricos:

`MAJOR.MINOR.PATCH`

Ejemplo:

`1.2.3`

Para identificar las etiquetas de versiones dentro del repositorio Git, se utilizará preferentemente el prefijo `v`.

Ejemplo:

`v1.2.3`

El prefijo `v` constituye una convención de identificación de etiquetas y no forma parte del número de versión definido por SemVer.

### 4.1. MAJOR — Versión mayor

Representa modificaciones que introducen incompatibilidades respecto a los contratos públicos de una versión anterior.

En el contexto del Gestor de Inventarios, podrá corresponder a cambios como:

- Eliminación de interfaces públicas utilizadas por otros componentes.
- Modificación incompatible de contratos de datos.
- Eliminación de funcionalidades que formen parte del comportamiento comprometido del sistema.
- Cambios incompatibles en servicios o interfaces de programación.
- Transformaciones que requieran adaptar obligatoriamente integraciones existentes.

Ejemplo:

`v1.5.3 → v2.0.0`

La incorporación de una nueva arquitectura o tecnología no constituirá automáticamente un cambio de versión mayor. Deberá evaluarse su impacto real sobre la compatibilidad.

### 4.2. MINOR — Versión menor

Representa la incorporación de funcionalidades o capacidades que mantienen la compatibilidad con los contratos existentes.

Ejemplos aplicables al proyecto:

- Incorporación de filtros de productos.
- Nuevas opciones de búsqueda.
- Nuevos indicadores en el dashboard.
- Incorporación de funcionalidades de exportación.
- Ampliación compatible de servicios.
- Incorporación de nuevos módulos que no afecten los contratos existentes.

Ejemplo:

`v1.2.4 → v1.3.0`

La declaración formal de obsolescencia de una funcionalidad o interfaz pública también deberá reflejarse mediante una versión menor, mientras se conserve su compatibilidad.

### 4.3. PATCH — Versión de corrección

Representa modificaciones destinadas a corregir errores sin introducir incompatibilidades ni nuevas funcionalidades públicas.

Ejemplos aplicables al proyecto:

- Corrección de errores de navegación.
- Corrección de validaciones incorrectas.
- Corrección de problemas de visualización.
- Solución de errores en cálculos de existencias.
- Corrección de problemas de autenticación.
- Corrección de vulnerabilidades que puedan resolverse de manera compatible.

Ejemplo:

`v1.2.3 → v1.2.4`

Las mejoras internas que no alteren los contratos públicos podrán incorporarse en publicaciones de mantenimiento, de acuerdo con el impacto de los cambios.

No toda modificación interna o documental requerirá necesariamente la publicación de una nueva versión.

## 5. Reglas de numeración

La numeración deberá mantener una progresión coherente.

### 5.1. Incremento de versión mayor

Cuando se incremente MAJOR, los componentes MINOR y PATCH deberán reiniciarse a cero.

Ejemplo:

`v1.8.5 → v2.0.0`

### 5.2. Incremento de versión menor

Cuando se incremente MINOR, el componente PATCH deberá reiniciarse a cero.

Ejemplo:

`v1.8.5 → v1.9.0`

### 5.3. Incremento de versión de corrección

Cuando se incremente PATCH, los componentes MAJOR y MINOR deberán mantenerse.

Ejemplo:

`v1.8.5 → v1.8.6`

### 5.4. Progresión numérica

Los componentes de una versión deberán interpretarse como números enteros independientes y no como valores decimales.

Por lo tanto, la siguiente versión menor después de `v1.9.0` podrá ser `v1.10.0`.

No existe una limitación de nueve incrementos para cada componente de la versión.

### 5.5. Clasificación de modificaciones combinadas

Cuando una publicación incluya modificaciones correspondientes a diferentes categorías, la numeración deberá determinarse según el cambio de mayor impacto.

Orden de prioridad:

`MAJOR > MINOR > PATCH`

Por ejemplo, una publicación que incorpore nuevas funcionalidades compatibles y correcciones de errores deberá clasificarse como una versión MINOR.

## 6. Compatibilidad entre versiones

La compatibilidad deberá evaluarse considerando los compromisos funcionales y técnicos establecidos por el proyecto.

Para aplicar SemVer de manera rigurosa, deberán identificarse y documentarse las interfaces públicas o contratos que el sistema se compromete a mantener.

En el Gestor de Inventarios, estos contratos podrán comprender:

- Interfaces de programación de aplicaciones.
- Formatos de intercambio de datos.
- Estructuras de información utilizadas por integraciones externas.
- Comportamientos funcionales documentados.
- Interfaces destinadas a la comunicación entre componentes.

### 6.1. Compatibilidad funcional

Se procurará que las funcionalidades existentes continúen operando conforme al comportamiento documentado cuando se publiquen versiones compatibles.

### 6.2. Compatibilidad técnica

Las modificaciones deberán considerar su impacto sobre los componentes, servicios y dependencias que utilicen las interfaces existentes.

Los cambios internos que no afecten los contratos establecidos no deberán clasificarse automáticamente como incompatibles.

### 6.3. Compatibilidad de datos

Las modificaciones relacionadas con estructuras de información y mecanismos de persistencia deberán considerar la conservación, transformación y recuperación de los datos existentes.

Cuando se requieran migraciones, deberán establecerse mecanismos que permitan realizar la transición de manera controlada.

La necesidad de una migración no constituirá por sí sola un cambio de versión mayor. Su clasificación dependerá del impacto sobre los contratos y la compatibilidad del sistema.

### 6.4. Compatibilidad de integraciones

Cuando el sistema incorpore servicios externos o interfaces públicas, las modificaciones deberán considerar los posibles efectos sobre las aplicaciones o componentes que dependan de ellas.

Los cambios incompatibles deberán comunicarse y documentarse antes de su publicación, cuando las circunstancias lo permitan.

## 7. Versiones preliminares

El Gestor de Inventarios podrá utilizar identificadores de prelanzamiento para distinguir implementaciones que todavía no se encuentren preparadas para una publicación estable.

Su utilización será opcional y dependerá de las necesidades del desarrollo.

### 7.1. Alpha

Podrá utilizarse para identificar versiones tempranas destinadas al desarrollo interno, experimentación y validación inicial.

Ejemplos:

- `v2.0.0-alpha.1`
- `v2.0.0-alpha.2`

Estas versiones podrán contener funcionalidades incompletas, errores conocidos o cambios sujetos a modificación.

### 7.2. Beta

Podrá utilizarse para identificar versiones destinadas a procesos de evaluación funcional y pruebas más amplias.

Ejemplos:

- `v2.0.0-beta.1`
- `v2.0.0-beta.2`

Estas versiones podrán incorporar las funcionalidades principales previstas para una publicación, aunque todavía requieran validaciones y correcciones.

### 7.3. Release Candidate

Podrá utilizarse para identificar versiones candidatas a convertirse en una publicación estable.

Ejemplos:

- `v2.0.0-rc.1`
- `v2.0.0-rc.2`

Su finalidad será permitir la validación final del sistema antes de su publicación definitiva.

### 7.4. Versión estable

Una vez completadas las verificaciones correspondientes, podrá publicarse la versión estable.

Ejemplo:

`v2.0.0`

La utilización de versiones preliminares no implica que todas las publicaciones deban atravesar obligatoriamente las etapas Alpha, Beta y Release Candidate.

## 8. Metadatos de construcción

Cuando existan procesos automatizados de construcción o despliegue, podrán incorporarse metadatos adicionales para identificar compilaciones, ejecuciones o artefactos específicos.

Ejemplos:

- `1.2.0+build.15`
- `1.2.0+ci.128`
- `2.0.0-beta.1+build.20`

Estos identificadores tendrán una finalidad técnica y no modificarán la precedencia de las versiones establecida por SemVer.

Su incorporación dependerá de las herramientas de automatización, integración y despliegue utilizadas por el proyecto.

## 9. Criterios de publicación

La publicación de una nueva versión deberá responder a un conjunto identificable de modificaciones que hayan sido evaluadas y verificadas.

Antes de publicar una versión estable, se deberá considerar:

- El cumplimiento de los objetivos establecidos.
- La finalización de las funcionalidades incluidas.
- La corrección de errores críticos conocidos que afecten su alcance.
- La ejecución de las verificaciones y pruebas correspondientes.
- La compatibilidad con los componentes existentes.
- El cumplimiento de los estándares aplicables.
- La actualización de la documentación afectada.
- La identificación de riesgos y limitaciones conocidas.
- La disponibilidad de mecanismos de recuperación cuando corresponda.

Los criterios de publicación deberán adaptarse a la naturaleza y complejidad de cada versión.

Una versión estable no implica necesariamente la ausencia absoluta de errores, sino el cumplimiento de las condiciones de calidad y funcionamiento establecidas para su publicación.

## 10. Gestión de versiones mediante Git y GitHub

### 10.1. Etiquetas de Git

Las versiones publicadas deberán identificarse mediante etiquetas que permitan relacionar el número de versión con un estado específico del repositorio.

Ejemplos:

- `v1.0.0`
- `v1.0.1`
- `v1.1.0`
- `v2.0.0`

Se recomienda utilizar etiquetas anotadas para las publicaciones formales del sistema.

### 10.2. Publicaciones de GitHub

Las publicaciones mediante GitHub Releases podrán utilizarse para comunicar la disponibilidad de una versión determinada.

Cada publicación podrá incluir:

- Número de versión.
- Fecha de publicación.
- Descripción general.
- Funcionalidades incorporadas.
- Correcciones realizadas.
- Cambios incompatibles.
- Limitaciones conocidas.
- Consideraciones de actualización.
- Recursos o artefactos asociados.

Su contenido deberá mantener coherencia con el historial de cambios del proyecto.

### 10.3. Integridad de las versiones publicadas

Una versión publicada deberá conservar la correspondencia con el estado del código fuente y los artefactos asociados en el momento de su publicación.

Si posteriormente se identifican errores o modificaciones necesarias, deberá generarse una nueva versión en lugar de sustituir silenciosamente el contenido de la anterior.

Las etiquetas correspondientes a versiones publicadas no deberán reasignarse arbitrariamente a otros commits.

## 11. Registro de cambios

El Gestor de Inventarios podrá mantener un archivo `CHANGELOG.md` destinado a documentar las modificaciones relevantes incorporadas en cada versión.

El registro de cambios deberá permitir identificar la evolución funcional y técnica del sistema sin necesidad de consultar individualmente todos los commits.

Podrá organizarse mediante categorías como:

| Categoría | Propósito |
|---|---|
| Añadido | Nuevas funcionalidades o capacidades. |
| Modificado | Cambios en funcionalidades existentes. |
| Obsoleto | Funcionalidades previstas para una futura eliminación. |
| Eliminado | Funcionalidades o componentes retirados. |
| Corregido | Solución de errores identificados. |
| Seguridad | Modificaciones relacionadas con la protección del sistema. |

La utilización de estas categorías constituye una convención documental del proyecto y no un requisito del versionado semántico.

Los cambios deberán redactarse de forma clara, comprensible y proporcional a su relevancia.

El registro de cambios no deberá convertirse en una reproducción completa del historial de commits.

## 12. Diferencia entre commits, versiones y despliegues

Los commits, las versiones y los despliegues representan conceptos diferentes dentro del ciclo de vida del software.

### 12.1. Commits

Representan modificaciones registradas en el historial del repositorio.

Un commit podrá contener una funcionalidad, corrección, refactorización o actualización documental sin constituir necesariamente una versión publicada.

### 12.2. Versiones

Representan estados identificables del software que agrupan uno o varios cambios bajo un número de versión determinado.

Su publicación deberá responder a los criterios establecidos en este documento.

### 12.3. Despliegues

Representan la instalación, actualización o disponibilidad de una implementación en un entorno determinado.

Una misma versión podrá desplegarse en diferentes entornos.

Los procesos de despliegue deberán mantener una relación identificable con el código fuente y, cuando corresponda, con la versión publicada.

No será obligatorio generar una nueva versión por cada commit, modificación o despliegue.

## 13. Versionado de componentes independientes

La evolución de la arquitectura podrá requerir que determinados componentes del Gestor de Inventarios dispongan de ciclos de desarrollo y publicación independientes.

Entre estos componentes podrán encontrarse:

- Aplicación frontend.
- Aplicación backend.
- Interfaces de programación de aplicaciones.
- Librerías internas.
- Servicios independientes.
- Módulos reutilizables.
- Integraciones externas.

La adopción de versiones independientes deberá considerar:

- Las dependencias entre componentes.
- Los contratos de comunicación.
- Las necesidades de compatibilidad.
- Los procesos de integración y despliegue.
- La identificación de las combinaciones compatibles.
- La autonomía de desarrollo de cada componente.

Inicialmente se mantendrá un criterio de versionado general del sistema.

El versionado independiente podrá incorporarse cuando la arquitectura y las necesidades operativas del proyecto lo justifiquen.

## 14. Versionado de interfaces de programación

Cuando se incorporen interfaces de programación de aplicaciones, deberán establecerse mecanismos que permitan gestionar la evolución de sus contratos.

Podrán evaluarse estrategias como:

- Versionado mediante rutas.
- Versionado mediante encabezados HTTP.
- Versionado de contratos y especificaciones.
- Versionado independiente de servicios.

Ejemplos ilustrativos de rutas versionadas:

- `/api/v1/productos`
- `/api/v2/productos`

La versión de una API no deberá considerarse necesariamente equivalente a la versión general del sistema.

La estrategia correspondiente deberá definirse durante el diseño de los servicios y las integraciones, considerando las necesidades de compatibilidad y mantenimiento.

## 15. Versionado y migración de datos

La incorporación de bases de datos requerirá mecanismos que permitan identificar y gestionar los cambios realizados sobre las estructuras de información.

Las modificaciones podrán incluir:

- Creación de nuevas entidades o tablas.
- Incorporación de campos.
- Modificación de relaciones.
- Creación de índices.
- Transformación de registros existentes.
- Incorporación de restricciones de integridad.
- Modificación de estructuras de persistencia.

Las migraciones deberán gestionarse de manera organizada y trazable, considerando los riesgos asociados a la pérdida, alteración o incompatibilidad de los datos.

Cuando corresponda, deberán establecerse mecanismos de respaldo, validación y recuperación antes de ejecutar modificaciones sobre entornos operativos.

Los identificadores de migraciones podrán gestionarse independientemente de la numeración general del software.

Las herramientas y procedimientos específicos se definirán cuando se establezcan las tecnologías de persistencia correspondientes.

## 16. Gestión de funcionalidades obsoletas

Cuando una funcionalidad, interfaz o componente deba sustituirse o eliminarse, se procurará realizar una transición controlada.

El proceso podrá comprender:

- Identificación del elemento que quedará obsoleto.
- Documentación de los motivos del cambio.
- Comunicación de las alternativas disponibles.
- Definición de un periodo de transición cuando resulte necesario.
- Adaptación de los componentes dependientes.
- Eliminación controlada en una versión posterior.

Las eliminaciones que introduzcan incompatibilidades respecto a contratos públicos deberán reflejarse mediante el incremento correspondiente de la versión mayor.

## 17. Recuperación de versiones

Cuando una versión publicada introduzca problemas que afecten el funcionamiento del sistema, deberán evaluarse mecanismos de recuperación proporcionales a su impacto.

Podrán considerarse:

- Publicación de una versión correctiva.
- Reversión de modificaciones mediante Git.
- Restauración de una versión anteriormente desplegada.
- Recuperación mediante respaldos.
- Aplicación de procedimientos de corrección de datos.
- Desactivación controlada de funcionalidades afectadas.

La recuperación de una versión deberá considerar tanto el código fuente como el estado de los datos, las dependencias y las integraciones existentes.

La disponibilidad de una versión anterior en el repositorio no garantiza por sí sola que pueda restaurarse de forma segura en un entorno operativo.

## 18. Gestión de múltiples líneas de desarrollo

El Gestor de Inventarios podrá mantener diferentes repositorios, ediciones o líneas de desarrollo conforme evolucionen sus objetivos técnicos y empresariales.

Cuando existan diferentes líneas, deberán establecerse criterios relacionados con:

- Su identificación.
- Su propósito.
- Su historial de versiones.
- Las funcionalidades compartidas.
- Los mecanismos de transferencia de modificaciones.
- Las condiciones de compatibilidad.
- La clasificación y visibilidad de la información.

Cada línea podrá disponer de un ciclo de publicación independiente cuando sus objetivos y arquitectura así lo requieran.

La coincidencia de números de versión entre diferentes líneas no implicará necesariamente equivalencia funcional o técnica.

No deberá incorporarse información de una línea de desarrollo privada a una pública sin la autorización correspondiente.

## 19. Responsabilidades en la gestión de versiones

Los integrantes del equipo deberán contribuir a la correcta identificación y gestión de las modificaciones incorporadas al sistema.

Entre sus responsabilidades se encuentran:

- Comunicar el alcance de los cambios realizados.
- Identificar posibles incompatibilidades.
- Documentar las modificaciones relevantes.
- Ejecutar las verificaciones correspondientes.
- Informar sobre riesgos y limitaciones.
- Mantener la trazabilidad de las implementaciones.
- Participar en la preparación y validación de las publicaciones.

La determinación y publicación de nuevas versiones deberá realizarse de manera coordinada por las personas autorizadas para gestionar las publicaciones del proyecto.

No deberán generarse versiones oficiales de forma independiente sin considerar el estado general del sistema y las modificaciones realizadas por otros integrantes.

## 20. Mantenimiento del modelo de versionado

Los criterios de versionado deberán mantenerse alineados con la arquitectura, las tecnologías, la organización del equipo y las necesidades operativas del Gestor de Inventarios.

Podrán ampliarse conforme se incorporen:

- Nuevos componentes tecnológicos.
- Servicios e integraciones externas.
- Bases de datos.
- Entornos de ejecución.
- Procesos automatizados de publicación.
- Nuevas líneas de desarrollo.
- Mecanismos de distribución y despliegue.

Las modificaciones deberán responder a necesidades técnicas justificadas y mantener la coherencia con los principios del versionado semántico.

## 21. Referencias técnicas

- Semantic Versioning 2.0.0: https://semver.org/
- Documentación oficial de Git: https://git-scm.com/doc
- Documentación oficial de GitHub: https://docs.github.com/

Estas referencias constituyen recursos de consulta para la interpretación y evolución de los mecanismos de control y gestión de versiones adoptados por el proyecto.