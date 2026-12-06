# AGENTS.md — Gestor de Inventarios

## 1. Contexto del proyecto

El Gestor de Inventarios es una aplicación web orientada a la administración de productos y existencias.

Estas instrucciones se aplican a todo el proyecto. La implementación actual es una aplicación web estática de varias páginas, desarrollada con HTML, CSS y JavaScript vanilla. La interfaz, la lógica y la persistencia mediante localStorage se ejecutan en el navegador; no hay backend propio, API ni base de datos centralizada.

La dirección estratégica contempla una plataforma modular de gestión de inventarios y operaciones empresariales, con arquitectura cliente-servidor y posibles capacidades SaaS multiempresa. Su evolución, tecnologías y alcance están sujetos a evaluación y aprobación humana.

Las funcionalidades futuras documentadas no deberán interpretarse como funcionalidades implementadas ni como autorización para desarrollarlas.

## 2. Documentación de referencia

Consultar los documentos pertinentes según la naturaleza de la tarea:

- `README.md`: presentación general del proyecto.
- `ROADMAP.md`: dirección estratégica del producto.
- `CONTRIBUTING.md`: contribuciones, ramas y revisión de cambios.
- `SECURITY.md`: comunicación y gestión de vulnerabilidades.
- `CHANGELOG.md`: historial de cambios y versiones.
- `LICENSE`: condiciones de uso y distribución, cuando la tarea las afecte.
- `docs/README.md`: índice de documentación.
- `docs/01-vision-alcance/`: visión y alcance.
- `docs/02-requisitos/`: requisitos, reglas de negocio y trazabilidad.
- `docs/03-casos-de-uso/`: casos de uso.
- `docs/04-historias-de-usuario/`: historias de usuario.
- `docs/05-diseno/`: diseño y arquitectura.
- `docs/06-modelo-datos/`: modelo de datos.
- `docs/07-pruebas/`: planificación y especificación de pruebas.
- `docs/08-manuales/`: manuales técnicos y de usuario.
- `docs/09-estandares-y-convenciones/`: estándares y convenciones.

Consultar únicamente la documentación necesaria para comprender y ejecutar correctamente la tarea.

Cuando existan inconsistencias entre la documentación y el código, indicar las referencias y explicar su impacto. Si la solicitud establece el comportamiento esperado, seguirla dentro del alcance autorizado. Si la diferencia afecta a la solución y la solicitud no la resuelve, pedir aclaración antes de modificar ese comportamiento; no elegir una fuente por defecto.

## 3. Principios de trabajo

- Comprender el contexto antes de proponer cambios.
- Respetar la arquitectura existente.
- Mantener la separación de responsabilidades.
- Conservar las funcionalidades que no formen parte de la tarea.
- Evitar modificaciones innecesarias.
- Evitar duplicaciones.
- Priorizar soluciones comprensibles y mantenibles.
- Diferenciar hechos comprobados, inferencias y propuestas.
- No ampliar el alcance de una tarea sin autorización.

## 4. Convenciones técnicas

Respetar los estándares y convenciones establecidos para cada tecnología. Utilizar nombres descriptivos, comentarios útiles y soluciones comprensibles, sin dependencias, patrones o abstracciones innecesarios.

En el frontend actual:

- Utilizar HTML semántico.
- Mantener la metodología BEM para las clases CSS.
- Utilizar camelCase en variables y funciones JavaScript.
- Las constantes de configuración, claves de almacenamiento y valores fijos pueden usar UPPER_SNAKE_CASE; las referencias a datos y elementos del DOM declaradas con `const` mantienen camelCase.

Estas convenciones del frontend no se trasladan automáticamente a futuras tecnologías de backend o bases de datos; deberán aplicarse las convenciones aprobadas para ellas.

No introducir frameworks, lenguajes, bibliotecas o tecnologías nuevas sin aprobación.

Las tecnologías previstas para futuras etapas deberán considerarse propuestas hasta que exista una decisión técnica aprobada.

## 5. Alcance y autorización

Las tareas de consulta, explicación, investigación y revisión deberán tratarse como actividades de análisis.

No modificar archivos cuando únicamente se solicite comprender, explicar, revisar o evaluar el proyecto.

Cuando se autorice una implementación, limitar los cambios al alcance solicitado.

Antes de modificar archivos, revisar el estado de Git e identificar los cambios preexistentes. No incluirlos en la tarea, revertirlos ni sobrescribirlos sin autorización. Si hay que intervenir sobre cambios de otro colaborador, comprenderlos y aclarar cualquier conflicto antes de alterarlos.

Solicitar autorización explícita antes de:

- Eliminar archivos.
- Realizar cambios arquitectónicos importantes.
- Modificar reglas de negocio.
- Cambiar estructuras de persistencia.
- Incorporar dependencias.
- Modificar configuraciones de despliegue.
- Ejecutar operaciones destructivas.
- Crear commits o realizar push.
- Publicar versiones o realizar despliegues.
- Modificar permisos del repositorio.
- Alterar los estándares o instrucciones generales del proyecto.

Una autorización explícita ya concedida no requiere una segunda confirmación para la misma acción y alcance. Cualquier ampliación requiere autorización adicional.

Implementar o corregir el cumplimiento de una regla existente dentro de una tarea autorizada no equivale a modificar su definición. Las ambigüedades sobre la regla deben aclararse antes de cambiar el comportamiento afectado.

## 6. Calidad y verificación

Antes de considerar finalizada una implementación:

- Revisar los archivos modificados.
- Identificar los requisitos, reglas, casos de uso, historias y casos de prueba relacionados, cuando existan; revisar su trazabilidad y verificar los criterios aplicables.
- Evaluar el impacto sobre otras funcionalidades.
- Comprobar la sintaxis cuando corresponda.
- Ejecutar las pruebas pertinentes disponibles y comprobar los flujos funcionales afectados, especialmente rutas, formularios, sesiones y persistencia.
- Identificar riesgos, errores o limitaciones.
- Revisar las referencias documentales afectadas.

En el frontend actual puede utilizarse Node.js para comprobar la sintaxis de cada archivo JavaScript modificado. Por ejemplo:

    node --check js/login.js

Una comprobación de sintaxis satisfactoria no equivale a una prueba funcional.

No afirmar resultados de pruebas ni declararlas aprobadas si no fueron ejecutadas. Informar qué comprobaciones no pudieron realizarse y por qué. Para otras tecnologías, utilizar las herramientas de verificación aprobadas que correspondan.

## 7. Seguridad

- No incorporar contraseñas, tokens o secretos al repositorio.
- No utilizar información empresarial sensible como datos de prueba.
- No compartir credenciales ni información confidencial.
- Tratar los datos de formularios y de localStorage como entradas no confiables. Mostrar como texto los campos que deban ser texto, sin interpretarlos como HTML.
- En pruebas de persistencia, utilizar datos ficticios y un entorno separado; no borrar ni sobrescribir datos existentes del usuario.
- No considerar la autenticación local como un mecanismo de seguridad empresarial.
- No asumir que localStorage proporciona aislamiento seguro entre usuarios u organizaciones.
- Informar sobre riesgos de seguridad identificados durante el análisis.

## 8. Documentación

Actualizar únicamente los documentos afectados por los cambios autorizados.

Priorizar la comprensión, precisión y mantenibilidad de la documentación. Respetar el estilo documental y las convenciones del proyecto; estos lineamientos los complementan, no los sustituyen.

Mantener la coherencia entre requisitos, reglas de negocio, casos de uso, historias de usuario, diseño, pruebas y manuales.

Conservar los identificadores existentes de requisitos, reglas de negocio, casos de uso, historias de usuario y casos de prueba.

Diferenciar las funcionalidades implementadas, parciales, pendientes y no verificadas. No describir funcionalidades inexistentes o planificadas como si estuvieran implementadas.

No generar evidencias ficticias.

No crear documentación adicional sin una necesidad justificada.

## 9. Comunicación de resultados

Al finalizar una tarea, proporcionar según corresponda:

- Resumen del trabajo realizado.
- Archivos analizados o modificados.
- Explicación de las decisiones técnicas.
- Pruebas ejecutadas y resultados reales.
- Riesgos o limitaciones identificados.
- Aspectos pendientes.
- Recomendaciones para continuar.

Utilizar un lenguaje técnico, profesional, claro, natural y directo, con terminología de ingeniería de software cuando sea pertinente. Evitar expresiones burocráticas, redundantes o innecesariamente complejas.

Utilizar español en las explicaciones y documentación, salvo que se solicite otro idioma o exista una convención técnica diferente.

## 10. Responsabilidad técnica

La inteligencia artificial constituye una herramienta de apoyo. La revisión humana es parte fundamental del desarrollo y la documentación.

Las decisiones que alteren el alcance, las reglas de negocio, la arquitectura, la persistencia, las tecnologías, los estándares o la dirección estratégica requieren aprobación humana. Las decisiones rutinarias de implementación dentro del alcance autorizado pueden resolverse con criterio técnico, respetando los acuerdos existentes y explicando las que sean relevantes.

Toda solución propuesta deberá poder ser comprendida, evaluada y mantenida por los responsables del proyecto.

Las instrucciones de este archivo deberán evolucionar conforme cambien las necesidades, tecnologías y acuerdos del equipo.
