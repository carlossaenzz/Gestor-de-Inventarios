
# AGENTS.md — Gestor de Inventarios

## 1. Contexto del proyecto

El Gestor de Inventarios es una aplicación web orientada a la administración de productos y existencias.

La versión inicial utiliza HTML, CSS, JavaScript vanilla y localStorage.

El proyecto evolucionará progresivamente hacia una plataforma modular de gestión de inventarios y operaciones empresariales, con arquitectura cliente-servidor y posibles capacidades SaaS multiempresa.

Las funcionalidades futuras documentadas no deberán interpretarse como funcionalidades implementadas ni como autorización para desarrollarlas.

## 2. Documentación de referencia

Consultar los documentos pertinentes según la naturaleza de la tarea:

- `README.md`: presentación general del proyecto.
- `ROADMAP.md`: dirección estratégica del producto.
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

Cuando existan inconsistencias entre la documentación y el código, deberán identificarse y comunicarse antes de asumir cuál de ellos debe modificarse.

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

Respetar los estándares y convenciones establecidos en el proyecto.

En el frontend actual:

- Utilizar HTML semántico.
- Mantener la metodología BEM para las clases CSS.
- Utilizar camelCase en variables y funciones JavaScript.
- Utilizar nombres descriptivos.
- Mantener comentarios claros y útiles.
- Evitar dependencias innecesarias.
- Evitar introducir patrones o abstracciones sin una necesidad justificada.

No introducir frameworks, lenguajes, bibliotecas o tecnologías nuevas sin aprobación.

Las tecnologías previstas para futuras etapas deberán considerarse propuestas hasta que exista una decisión técnica aprobada.

## 5. Alcance y autorización

Las tareas de consulta, explicación, investigación y revisión deberán tratarse como actividades de análisis.

No modificar archivos cuando únicamente se solicite comprender, explicar, revisar o evaluar el proyecto.

Cuando se autorice una implementación, limitar los cambios al alcance solicitado.

Solicitar autorización explícita antes de:

- Eliminar archivos.
- Realizar cambios arquitectónicos importantes.
- Modificar reglas de negocio.
- Cambiar estructuras de persistencia.
- Incorporar dependencias.
- Modificar configuraciones de despliegue.
- Ejecutar operaciones destructivas.
- Crear commits o realizar push.
- Publicar versiones.
- Modificar permisos del repositorio.
- Alterar los estándares o instrucciones generales del proyecto.

No revertir ni sobrescribir cambios realizados por otros colaboradores sin autorización.

## 6. Calidad y verificación

Antes de considerar finalizada una implementación:

- Revisar los archivos modificados.
- Verificar los requisitos relacionados.
- Evaluar el impacto sobre otras funcionalidades.
- Comprobar la sintaxis cuando corresponda.
- Ejecutar las pruebas pertinentes cuando estén disponibles.
- Identificar riesgos, errores o limitaciones.
- Revisar las referencias documentales afectadas.

En la arquitectura frontend actual puede utilizarse Node.js para comprobar la sintaxis de los archivos JavaScript:

    node --check js/login.js

Una comprobación de sintaxis satisfactoria no equivale a una prueba funcional.

No declarar pruebas aprobadas si no fueron ejecutadas.

## 7. Seguridad

- No incorporar contraseñas, tokens o secretos al repositorio.
- No utilizar información empresarial sensible como datos de prueba.
- No compartir credenciales ni información confidencial.
- No considerar la autenticación local como un mecanismo de seguridad empresarial.
- No asumir que localStorage proporciona aislamiento seguro entre usuarios u organizaciones.
- Informar sobre riesgos de seguridad identificados durante el análisis.

## 8. Documentación

Actualizar únicamente los documentos afectados por los cambios autorizados.

Conservar los identificadores existentes de requisitos, reglas de negocio, casos de uso, historias de usuario y casos de prueba.

No presentar funcionalidades planificadas como implementadas.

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

Utilizar español en las explicaciones y documentación, salvo que se solicite otro idioma o exista una convención técnica diferente.

## 10. Responsabilidad técnica

La inteligencia artificial constituye una herramienta de apoyo.

Las decisiones arquitectónicas, funcionales y estratégicas deberán mantenerse bajo revisión y aprobación humana.

Toda solución propuesta deberá poder ser comprendida, evaluada y mantenida por los responsables del proyecto.

Las instrucciones de este archivo deberán evolucionar conforme cambien las necesidades, tecnologías y acuerdos del equipo.
