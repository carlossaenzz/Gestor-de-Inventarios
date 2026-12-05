# Revisión de código — Gestor de Inventarios

## 1. Introducción

El presente documento establece los criterios, responsabilidades y procedimientos para la revisión técnica del código fuente y de las modificaciones incorporadas al Gestor de Inventarios.

Su finalidad es contribuir al aseguramiento de la calidad del software, identificar riesgos técnicos, verificar el cumplimiento de los estándares establecidos y preservar la integridad funcional y arquitectónica del sistema.

La revisión de código constituye una práctica de ingeniería de software orientada a la detección temprana de errores, la reducción de deuda técnica, la transferencia de conocimiento y la mejora continua de las implementaciones.

Este proceso deberá realizarse de manera colaborativa, objetiva y proporcional a la complejidad e impacto de las modificaciones.

## 2. Objetivos

- Verificar la calidad técnica de las implementaciones.
- Identificar errores, inconsistencias y posibles vulnerabilidades.
- Comprobar el cumplimiento de los requisitos y reglas de negocio.
- Verificar la aplicación de los estándares y convenciones del proyecto.
- Preservar la coherencia arquitectónica del sistema.
- Reducir riesgos durante la integración de modificaciones.
- Favorecer la mantenibilidad y evolución del código fuente.
- Promover la transferencia de conocimiento entre desarrolladores.
- Establecer criterios objetivos para la aprobación de contribuciones.
- Fortalecer la responsabilidad técnica individual y colectiva.

## 3. Alcance

Los criterios establecidos serán aplicables a las modificaciones relacionadas con:

- Código fuente frontend.
- Código fuente backend.
- Interfaces de programación de aplicaciones.
- Modelos y mecanismos de persistencia.
- Consultas y migraciones de bases de datos.
- Componentes y módulos funcionales.
- Pruebas automatizadas.
- Archivos de configuración.
- Dependencias externas.
- Infraestructura y automatización.
- Documentación técnica asociada.
- Cambios arquitectónicos.

La aplicación de los criterios específicos dependerá de las tecnologías, componentes y responsabilidades involucradas.

## 4. Principios de revisión

### 4.1. Objetividad

Las observaciones deberán fundamentarse en requisitos, estándares, convenciones, criterios de calidad o riesgos técnicos identificables.

Se deberá evitar rechazar implementaciones únicamente por preferencias personales cuando existan alternativas técnicamente válidas.

### 4.2. Responsabilidad compartida

La calidad del sistema será responsabilidad de todos los integrantes del equipo.

La existencia de un proceso de revisión no sustituye la obligación del autor de comprender, verificar y probar sus modificaciones.

### 4.3. Proporcionalidad

La profundidad de la revisión deberá corresponder al alcance, complejidad y riesgo de la modificación.

Una corrección visual menor no requerirá necesariamente el mismo nivel de revisión que una modificación de autenticación, persistencia o arquitectura.

### 4.4. Comunicación constructiva

Las observaciones deberán expresarse de manera clara, respetuosa y orientada a mejorar la implementación.

La revisión deberá centrarse en el código, las decisiones técnicas y los efectos sobre el sistema, evitando valoraciones personales sobre el desarrollador.

### 4.5. Transferencia de conocimiento

La revisión deberá favorecer la comprensión de las implementaciones por parte de otros integrantes del equipo.

Se procurará reducir la dependencia del conocimiento exclusivo de una persona sobre determinados componentes.

### 4.6. Prevención

La revisión deberá contribuir a identificar problemas antes de que las modificaciones sean incorporadas a la línea principal de desarrollo o desplegadas en entornos operativos.

## 5. Responsabilidades

### 5.1. Autor de la modificación

El desarrollador responsable de una implementación deberá:

- Comprender el código y las decisiones técnicas adoptadas.
- Verificar el cumplimiento del objetivo de la tarea.
- Aplicar los estándares y convenciones correspondientes.
- Ejecutar las pruebas necesarias.
- Revisar sus propias modificaciones.
- Identificar los componentes afectados.
- Comunicar riesgos y limitaciones.
- Documentar las decisiones relevantes.
- Atender las observaciones realizadas durante la revisión.

La publicación de una rama o Pull Request no implica que una implementación se encuentre aprobada.

### 5.2. Revisor

El desarrollador encargado de revisar una modificación deberá:

- Comprender el propósito y alcance del cambio.
- Evaluar los criterios técnicos aplicables.
- Identificar errores, riesgos e inconsistencias.
- Verificar la coherencia con los estándares del proyecto.
- Formular observaciones justificadas.
- Distinguir problemas relevantes de sugerencias opcionales.
- Solicitar aclaraciones cuando no disponga de información suficiente.
- Evitar aprobar modificaciones cuyo impacto no haya podido evaluar adecuadamente.

### 5.3. Coordinación técnica

La coordinación técnica deberá procurar que las modificaciones mantengan coherencia con los objetivos, arquitectura y necesidades del Gestor de Inventarios.

Entre sus responsabilidades podrán encontrarse:

- Coordinar los procesos de revisión.
- Determinar la participación de revisores especializados.
- Supervisar cambios de impacto arquitectónico.
- Facilitar la resolución de desacuerdos técnicos.
- Verificar el cumplimiento de los mecanismos de integración.
- Coordinar decisiones que afecten diferentes componentes.
- Promover la mejora de los procedimientos de revisión.

La coordinación técnica no implica que una sola persona deba poseer conocimiento especializado sobre todos los lenguajes, herramientas o tecnologías utilizados.

## 6. Preparación de una revisión

Antes de solicitar la revisión de una modificación, el autor deberá realizar una verificación inicial de su implementación.

Deberá comprobar, según corresponda:

- Que los cambios se encuentran dentro del alcance de la tarea.
- Que el código mantiene una estructura comprensible.
- Que se han ejecutado las verificaciones correspondientes.
- Que no existen archivos o modificaciones incorporados accidentalmente.
- Que no se han incluido credenciales o información sensible.
- Que se han identificado los riesgos conocidos.
- Que la documentación relacionada se encuentra actualizada.
- Que el propósito de la modificación se encuentra claramente descrito.

Las implementaciones incompletas podrán presentarse para recibir retroalimentación anticipada, siempre que su estado se encuentre claramente identificado.

## 7. Flujo de revisión

### 7.1. Presentación de la modificación

El autor deberá presentar los cambios mediante el mecanismo de colaboración establecido, preferentemente mediante un Pull Request durante el desarrollo colaborativo.

La solicitud deberá proporcionar información suficiente para comprender el contexto, propósito y alcance de la implementación.

### 7.2. Evaluación inicial

El revisor deberá identificar:

- La tarea o necesidad que origina el cambio.
- Los archivos y componentes modificados.
- El comportamiento esperado.
- Las dependencias afectadas.
- Los posibles riesgos.
- Los criterios de revisión aplicables.

### 7.3. Revisión técnica

Se deberán evaluar las modificaciones considerando los requisitos, estándares, convenciones y características del componente correspondiente.

La revisión podrá incluir la inspección del código, ejecución local del sistema, evaluación de pruebas y análisis de las decisiones técnicas.

### 7.4. Registro de observaciones

Las observaciones deberán registrarse mediante los mecanismos de revisión disponibles.

Cuando corresponda, deberán identificar el problema, su impacto y el criterio técnico que justifica la observación.

### 7.5. Atención de observaciones

El autor deberá evaluar las observaciones y realizar las modificaciones necesarias.

Cuando considere que una observación no corresponde al contexto de la implementación, podrá presentar una justificación técnica.

### 7.6. Verificación posterior

Las correcciones realizadas deberán verificarse cuando su relevancia o impacto lo requieran.

Se deberá comprobar que las modificaciones adicionales no introduzcan problemas diferentes a los inicialmente identificados.

### 7.7. Aprobación e integración

Una vez atendidas las observaciones que impidan la integración y completadas las verificaciones requeridas, la modificación podrá ser aprobada.

La integración deberá realizarse mediante los mecanismos establecidos en las convenciones de Git y GitHub.

## 8. Criterios generales de revisión

### 8.1. Cumplimiento funcional

Se deberá verificar que la implementación:

- Responde al objetivo de la tarea.
- Cumple los requisitos aplicables.
- Respeta las reglas de negocio.
- Contempla los criterios de aceptación.
- Mantiene el comportamiento esperado del sistema.

### 8.2. Calidad del código

Se deberá evaluar:

- Claridad y legibilidad.
- Complejidad.
- Duplicación de lógica.
- Separación de responsabilidades.
- Cohesión.
- Acoplamiento.
- Organización de funciones y componentes.
- Gestión de errores.
- Facilidad de mantenimiento.

### 8.3. Estándares y convenciones

Se deberá comprobar la aplicación de los lineamientos correspondientes a:

- Estándares de código.
- Convenciones de nomenclatura.
- Organización del proyecto.
- Convenciones de Git.
- Documentación técnica.
- Seguridad y buenas prácticas.

### 8.4. Compatibilidad

Se deberá evaluar el impacto de la modificación sobre:

- Funcionalidades existentes.
- Componentes dependientes.
- Contratos de datos.
- Servicios e integraciones.
- Configuraciones.
- Versiones anteriores, cuando corresponda.

### 8.5. Rendimiento

Cuando la naturaleza del cambio lo requiera, deberán considerarse posibles problemas relacionados con:

- Procesamientos innecesarios.
- Consultas repetitivas.
- Consumo excesivo de recursos.
- Operaciones redundantes.
- Tiempos de respuesta.
- Carga de información.
- Escalabilidad de la implementación.

No deberán solicitarse optimizaciones prematuras sin identificar una necesidad o riesgo técnico justificable.

## 9. Revisión del frontend

Las modificaciones relacionadas con las interfaces de usuario deberán considerar, según corresponda:

### 9.1. HTML

- Estructura semántica.
- Organización de elementos.
- Jerarquía de encabezados.
- Formularios y etiquetas.
- Identificadores.
- Accesibilidad.
- Referencias a recursos externos.

### 9.2. CSS

- Aplicación de la metodología BEM.
- Consistencia visual.
- Organización de estilos.
- Especificidad de selectores.
- Reutilización.
- Diseño adaptable.
- Estados de interacción.
- Ausencia de reglas innecesarias o contradictorias.

### 9.3. JavaScript

- Organización de funciones.
- Manipulación del DOM.
- Gestión de eventos.
- Validaciones.
- Separación de responsabilidades.
- Gestión de errores.
- Tratamiento de información.
- Gestión de estados.
- Seguridad en la manipulación de contenido.
- Persistencia local, cuando corresponda.

### 9.4. Experiencia de usuario

Se deberá evaluar que las modificaciones mantengan coherencia con los objetivos de usabilidad y accesibilidad del sistema.

Cuando corresponda, deberán considerarse:

- Claridad de las interfaces.
- Navegación.
- Retroalimentación de las operaciones.
- Mensajes de error.
- Estados de carga.
- Prevención de errores de interacción.
- Comportamiento en los dispositivos definidos por el proyecto.

## 10. Revisión del backend

Cuando el Gestor de Inventarios incorpore un backend, las revisiones deberán considerar las responsabilidades y características de la arquitectura adoptada.

Podrán evaluarse aspectos relacionados con:

- Organización de componentes.
- Separación entre lógica de aplicación y lógica de negocio.
- Procesamiento de solicitudes.
- Validación de entradas.
- Autenticación y autorización.
- Gestión de errores.
- Manejo de dependencias.
- Acceso a datos.
- Contratos de integración.
- Concurrencia.
- Registro de eventos.
- Rendimiento.
- Seguridad.
- Pruebas.

La revisión deberá respetar las convenciones propias del lenguaje, framework y arquitectura seleccionados.

Los cambios que requieran conocimientos especializados deberán contar, cuando sea necesario, con la participación de personas que dispongan de la experiencia técnica correspondiente.

## 11. Revisión de interfaces de programación

Cuando existan interfaces de programación de aplicaciones, deberán evaluarse aspectos relacionados con:

- Coherencia de las rutas y operaciones.
- Validación de solicitudes.
- Estructura de respuestas.
- Códigos de estado.
- Gestión de errores.
- Autenticación y autorización.
- Compatibilidad de contratos.
- Exposición de información.
- Documentación.
- Versionado.
- Comportamiento ante solicitudes inválidas.

Las modificaciones incompatibles deberán identificarse y comunicarse antes de su integración.

## 12. Revisión de bases de datos

Las modificaciones relacionadas con mecanismos de persistencia deberán considerar, según corresponda:

- Coherencia del modelo de datos.
- Definición de entidades y relaciones.
- Tipos de datos.
- Restricciones de integridad.
- Validaciones.
- Consultas.
- Índices.
- Transacciones.
- Control de concurrencia.
- Migraciones.
- Compatibilidad de datos.
- Rendimiento.
- Seguridad.
- Respaldo y recuperación.

Los cambios que puedan producir pérdida, corrupción o modificación irreversible de información deberán recibir una evaluación proporcional a su riesgo.

La revisión de estructuras de datos deberá considerar las reglas de negocio del Gestor de Inventarios y las necesidades de consistencia de las operaciones relacionadas con existencias.

## 13. Revisión arquitectónica

Las modificaciones que afecten significativamente la arquitectura deberán evaluarse considerando sus consecuencias sobre el sistema.

Podrán requerir revisión arquitectónica los cambios relacionados con:

- Incorporación de nuevos lenguajes o frameworks.
- Incorporación o sustitución de bases de datos.
- Modificación de la comunicación entre componentes.
- Creación de nuevos servicios.
- Cambios en mecanismos de autenticación.
- Reorganización de módulos.
- Incorporación de infraestructura.
- Modificación de contratos públicos.
- Cambios en la estructura de repositorios.
- Incorporación de dependencias de impacto significativo.

Cuando corresponda, las decisiones deberán documentarse mediante registros de decisiones arquitectónicas (ADR).

La revisión del código no deberá utilizarse como sustituto de la evaluación y coordinación previa de decisiones arquitectónicas relevantes.

## 14. Revisión de seguridad

Las modificaciones deberán evaluarse considerando los riesgos de seguridad asociados a su alcance.

Se deberá prestar atención a:

- Exposición de credenciales.
- Tratamiento de información sensible.
- Validación de entradas.
- Autenticación.
- Autorización.
- Manipulación de información.
- Dependencias vulnerables.
- Configuraciones inseguras.
- Manejo de errores.
- Control de accesos.
- Exposición de información interna.

Las revisiones deberán considerar las limitaciones de seguridad propias de la arquitectura vigente.

Los criterios específicos se establecerán en el documento de seguridad y buenas prácticas.

## 15. Revisión de pruebas

Las pruebas incorporadas o modificadas deberán evaluarse considerando:

- Su relación con los requisitos y criterios de aceptación.
- La claridad de los escenarios evaluados.
- La cobertura de comportamientos relevantes.
- La inclusión de casos válidos e inválidos.
- La capacidad de detectar regresiones.
- La utilización adecuada de datos de prueba.
- La independencia y reproducibilidad, cuando corresponda.

La ausencia de errores durante una prueba manual o automatizada no garantiza por sí sola la calidad completa de una implementación.

## 16. Revisión de documentación

Las modificaciones deberán considerar la actualización de los documentos afectados.

Se deberá verificar, cuando corresponda:

- Correspondencia entre el código y los requisitos.
- Actualización de reglas de negocio.
- Coherencia de diagramas y modelos.
- Actualización de contratos de integración.
- Actualización de manuales.
- Registro de decisiones técnicas.
- Identificación de limitaciones.
- Clasificación de la información.

Las modificaciones documentales deberán respetar los criterios establecidos en el documento de documentación técnica.

## 17. Clasificación de observaciones

Las observaciones realizadas durante una revisión podrán clasificarse de acuerdo con su impacto y necesidad de resolución.

| Clasificación | Descripción |
|---|---|
| Bloqueante | Problema que impide la integración debido a un riesgo crítico, incumplimiento relevante o comportamiento incorrecto. |
| Requerida | Corrección necesaria para cumplir los criterios funcionales, técnicos o de calidad establecidos. |
| Sugerencia | Propuesta de mejora que no impide necesariamente la integración. |
| Consulta | Solicitud de información o aclaración sobre una implementación o decisión técnica. |
| Reconocimiento | Identificación de una práctica, solución o implementación técnicamente adecuada. |

Las observaciones bloqueantes y requeridas deberán resolverse antes de la aprobación, salvo que exista una excepción técnicamente justificada, autorizada y compatible con los requisitos aplicables.

Las sugerencias podrán evaluarse de acuerdo con las prioridades y necesidades del proyecto.

## 18. Comunicación de observaciones

Las observaciones deberán formularse de manera comprensible y proporcionar contexto suficiente para facilitar su evaluación.

Cuando corresponda, deberán incluir:

- Descripción del problema.
- Ubicación de la implementación.
- Impacto funcional o técnico.
- Criterio relacionado.
- Alternativa o recomendación.

Ejemplo no recomendado:

> Esta función está mal.

Ejemplo recomendado:

> La función concentra la validación de datos, la persistencia y la actualización de la interfaz. Se recomienda evaluar la separación de estas responsabilidades para facilitar su mantenimiento y verificación.

Las observaciones no deberán imponer una implementación específica cuando existan diferentes alternativas que permitan satisfacer adecuadamente los criterios del proyecto.

## 19. Resultados de la revisión

Una revisión podrá concluir mediante los siguientes resultados.

### 19.1. Aprobación

La modificación cumple los criterios aplicables y no presenta observaciones pendientes que impidan su integración.

### 19.2. Solicitud de cambios

Se han identificado problemas que deberán resolverse antes de aprobar la modificación.

### 19.3. Solicitud de aclaraciones

La información disponible no resulta suficiente para evaluar adecuadamente determinados aspectos de la implementación.

### 19.4. Revisión especializada

La modificación requiere conocimientos técnicos adicionales o la participación de otros responsables del sistema.

### 19.5. Rechazo o cierre

La modificación no resulta adecuada para los objetivos, requisitos, arquitectura o condiciones establecidas por el proyecto.

Esta decisión deberá encontrarse técnicamente justificada.

Los resultados podrán gestionarse mediante los mecanismos disponibles en las herramientas de colaboración utilizadas.

## 20. Verificaciones automatizadas

La revisión de código podrá complementarse mediante herramientas automatizadas destinadas a comprobar aspectos técnicos de las modificaciones.

Podrán incorporarse mecanismos relacionados con:

- Validación de sintaxis.
- Análisis estático.
- Formateo.
- Cumplimiento de convenciones.
- Pruebas automatizadas.
- Verificación de dependencias.
- Detección de vulnerabilidades.
- Detección de secretos.
- Procesos de construcción.

Las herramientas deberán seleccionarse conforme a las tecnologías y necesidades del sistema.

Una verificación automatizada exitosa no sustituye la evaluación de las reglas de negocio, las decisiones arquitectónicas ni los criterios que requieren interpretación humana.

## 21. Responsabilidad sobre herramientas de asistencia

La utilización de herramientas automatizadas, asistentes de programación o sistemas de inteligencia artificial no exime al desarrollador de comprender, verificar y validar las implementaciones realizadas.

Los cambios deberán evaluarse utilizando los mismos criterios técnicos independientemente de los recursos empleados durante su elaboración.

Los lineamientos específicos sobre el uso de inteligencia artificial se establecerán en el documento correspondiente.

## 22. Resolución de desacuerdos técnicos

Los desacuerdos surgidos durante una revisión deberán resolverse considerando:

- Los requisitos del sistema.
- Las reglas de negocio.
- Los estándares vigentes.
- Las características de la arquitectura.
- La evidencia técnica disponible.
- Los riesgos identificados.
- Las alternativas de implementación.
- Los costos de mantenimiento.
- Las consecuencias sobre otros componentes.

Cuando el desacuerdo afecte decisiones relevantes, podrá requerirse la participación de la coordinación técnica o de los responsables especializados.

Las decisiones arquitectónicas de impacto significativo podrán registrarse mediante ADR.

Se deberá evitar resolver desacuerdos únicamente mediante preferencias individuales o jerarquías sin una justificación técnica.

## 23. Gestión de observaciones pendientes

Las mejoras que no impidan la integración de una modificación podrán registrarse como actividades posteriores en el mecanismo de seguimiento de trabajo.

Estas actividades deberán mantener una relación identificable con el problema o componente correspondiente.

No deberán aplazarse problemas que comprometan la seguridad, integridad de la información o cumplimiento de requisitos obligatorios sin una evaluación formal de sus riesgos.

El registro de observaciones pendientes deberá contribuir a la gestión de deuda técnica y evitar que las necesidades de mejora queden olvidadas.

## 24. Lista de verificación general

Antes de aprobar una modificación, se deberán considerar los siguientes criterios, según corresponda:

- [ ] La modificación responde a una tarea o necesidad identificada.
- [ ] El código cumple los requisitos y reglas de negocio aplicables.
- [ ] Se respetan los estándares y convenciones vigentes.
- [ ] Las responsabilidades de los componentes son comprensibles.
- [ ] Se han evaluado las dependencias y posibles incompatibilidades.
- [ ] Se han ejecutado las pruebas correspondientes.
- [ ] Se han considerado los riesgos de seguridad.
- [ ] No se ha incorporado información sensible.
- [ ] La documentación afectada se encuentra actualizada.
- [ ] Las decisiones técnicas relevantes se encuentran justificadas.
- [ ] Las verificaciones automatizadas requeridas han sido superadas.
- [ ] Las observaciones que impidan la integración han sido resueltas.
- [ ] La modificación cuenta con la aprobación correspondiente.

La utilización de esta lista deberá adaptarse al alcance y naturaleza de cada modificación.

## 25. Mejora continua del proceso de revisión

El proceso de revisión deberá evolucionar conforme aumenten las necesidades técnicas y organizativas del Gestor de Inventarios.

Podrán evaluarse aspectos como:

- Problemas detectados recurrentemente.
- Incidencias posteriores a la integración.
- Efectividad de las pruebas.
- Claridad de las observaciones.
- Tiempo y complejidad de las revisiones.
- Cumplimiento de los estándares.
- Necesidades de formación del equipo.
- Oportunidades de automatización.
- Acumulación de deuda técnica.

La evaluación deberá orientarse a mejorar los procesos y la calidad del sistema, evitando utilizar métricas aisladas como mecanismos de valoración individual de los desarrolladores.

## 26. Mantenimiento y evolución

Los criterios de revisión deberán mantenerse alineados con la arquitectura, tecnologías, organización del equipo y necesidades del Gestor de Inventarios.

Podrán ampliarse conforme se incorporen nuevos lenguajes, frameworks, bases de datos, servicios, herramientas de automatización y mecanismos de despliegue.

Las modificaciones deberán responder a necesidades técnicas justificadas.

La finalidad del proceso de revisión es contribuir a la construcción colaborativa de software mantenible, seguro y confiable, favoreciendo el aprendizaje, la responsabilidad técnica y la mejora continua sin introducir procedimientos innecesariamente complejos.