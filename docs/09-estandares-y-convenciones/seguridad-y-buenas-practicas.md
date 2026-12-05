# Seguridad y buenas prácticas — Gestor de Inventarios

## 1. Introducción

El presente documento establece los principios, criterios y lineamientos de seguridad aplicables al desarrollo, mantenimiento, operación y evolución del Gestor de Inventarios.

Su finalidad es proteger la información, preservar la integridad del sistema, reducir los riesgos asociados al desarrollo de software y establecer una base técnica que permita evolucionar hacia una solución empresarial segura y confiable.

La seguridad deberá considerarse como una responsabilidad transversal durante las diferentes etapas del ciclo de vida del software, desde el análisis de requisitos y diseño arquitectónico hasta la implementación, validación, despliegue y mantenimiento.

Los mecanismos de protección deberán incorporarse progresivamente, considerando la arquitectura vigente, las tecnologías implementadas, la sensibilidad de la información y los riesgos identificados.

## 2. Objetivos

- Proteger la confidencialidad, integridad y disponibilidad de la información.
- Reducir los riesgos asociados a vulnerabilidades de software.
- Establecer criterios de desarrollo seguro.
- Proteger las cuentas, sesiones y mecanismos de acceso.
- Preservar la integridad de las operaciones de inventario.
- Evitar la exposición no autorizada de información técnica y empresarial.
- Establecer criterios para la gestión segura de dependencias y configuraciones.
- Favorecer la identificación y gestión de riesgos técnicos.
- Promover la responsabilidad individual y colectiva sobre la seguridad.
- Preparar el sistema para su evolución hacia entornos empresariales.

## 3. Alcance

Los lineamientos establecidos serán aplicables a los recursos y procesos relacionados con:

- Código fuente frontend y backend.
- Interfaces de programación de aplicaciones.
- Autenticación y autorización.
- Gestión de usuarios, roles y permisos.
- Persistencia y tratamiento de información.
- Bases de datos.
- Repositorios de código fuente.
- Documentación técnica y empresarial.
- Dependencias y servicios externos.
- Infraestructura y entornos de ejecución.
- Integración y despliegue continuo.
- Herramientas de asistencia al desarrollo.
- Pruebas y revisiones de seguridad.
- Gestión de incidencias y recuperación del sistema.

La aplicación de estos lineamientos deberá corresponder al nivel de madurez y a las necesidades reales del proyecto.

## 4. Principios generales de seguridad

### 4.1. Confidencialidad

La información deberá encontrarse disponible únicamente para las personas, componentes y servicios autorizados para acceder a ella.

### 4.2. Integridad

Los datos, configuraciones y componentes del sistema deberán protegerse frente a modificaciones no autorizadas, accidentales o inconsistentes.

En el contexto del Gestor de Inventarios, este principio será especialmente relevante para preservar la exactitud de las existencias, movimientos y registros empresariales.

### 4.3. Disponibilidad

El sistema y sus recursos deberán mantenerse accesibles de acuerdo con las necesidades operativas establecidas.

Se deberán considerar mecanismos de prevención, recuperación y continuidad cuando la arquitectura y los requisitos del proyecto lo requieran.

### 4.4. Principio de mínimo privilegio

Los usuarios, desarrolladores, aplicaciones y servicios deberán disponer únicamente de los permisos necesarios para desempeñar sus responsabilidades.

### 4.5. Seguridad desde el diseño

Los riesgos y necesidades de protección deberán evaluarse desde las etapas iniciales de análisis y diseño.

La seguridad no deberá considerarse exclusivamente como una actividad posterior a la implementación.

### 4.6. Seguridad por defecto

Las configuraciones iniciales deberán procurar condiciones de protección adecuadas.

Los accesos y capacidades que no resulten necesarios deberán permanecer deshabilitados o restringidos.

### 4.7. Defensa en profundidad

Cuando la arquitectura lo permita, deberán establecerse mecanismos complementarios de protección en diferentes componentes del sistema.

La seguridad no deberá depender exclusivamente de un único mecanismo de validación o control.

### 4.8. Responsabilidad compartida

Todos los integrantes del equipo deberán contribuir a la identificación, prevención y comunicación de riesgos de seguridad relacionados con sus responsabilidades.

## 5. Estado actual y limitaciones de seguridad

La implementación actual del Gestor de Inventarios corresponde a una aplicación frontend desarrollada mediante HTML, CSS y JavaScript, con persistencia local mediante `localStorage`.

Los mecanismos actuales de registro, inicio de sesión, protección de interfaces y gestión de información representan una implementación demostrativa orientada al aprendizaje y validación funcional.

Deberán reconocerse las siguientes limitaciones:

- La información almacenada en el navegador puede ser consultada y modificada desde el entorno del cliente.
- Las validaciones ejecutadas exclusivamente mediante JavaScript pueden ser omitidas o alteradas.
- La protección de interfaces mediante sesiones locales no constituye un mecanismo de autorización seguro.
- El almacenamiento local no garantiza la confidencialidad ni la integridad de información empresarial.
- No existe actualmente un servidor responsable de verificar las operaciones y aplicar controles de acceso.
- No existen mecanismos centralizados de respaldo, auditoría o recuperación de información.

La implementación actual no deberá considerarse adecuada para gestionar credenciales reales, información empresarial confidencial o datos críticos de producción.

Durante esta etapa deberán utilizarse datos ficticios o demostrativos.

La incorporación de una arquitectura cliente-servidor deberá contemplar mecanismos de seguridad acordes con los requisitos del sistema.

## 6. Gestión de identidades y autenticación

Cuando el proyecto incorpore mecanismos de autenticación gestionados mediante servicios backend, deberán establecerse controles que permitan verificar adecuadamente la identidad de los usuarios.

Se deberán considerar aspectos como:

- Registro seguro de cuentas.
- Verificación de credenciales.
- Gestión de sesiones.
- Recuperación de acceso.
- Expiración de sesiones.
- Invalidación de sesiones.
- Prevención de intentos automatizados de autenticación.
- Autenticación multifactor cuando resulte necesaria.
- Protección frente a accesos no autorizados.

Las contraseñas no deberán almacenarse en texto plano.

Su almacenamiento deberá realizarse mediante mecanismos criptográficos específicamente diseñados para la protección de contraseñas, utilizando implementaciones reconocidas y adecuadas para la tecnología seleccionada.

No deberán desarrollarse mecanismos criptográficos propios sin una necesidad técnica fundamentada y conocimientos especializados suficientes.

Las estrategias de autenticación deberán definirse durante el diseño de la arquitectura y documentarse cuando su impacto resulte significativo.

## 7. Autorización, roles y permisos

La autenticación permitirá verificar la identidad del usuario, mientras que la autorización determinará las operaciones y recursos a los que podrá acceder.

La evolución del sistema deberá contemplar mecanismos de autorización que permitan controlar las capacidades asignadas a cada usuario.

Podrán definirse permisos relacionados con:

- Consulta de productos.
- Registro y modificación de inventarios.
- Eliminación o desactivación de registros.
- Registro de movimientos.
- Gestión de usuarios.
- Administración de configuraciones.
- Consulta de reportes.
- Gestión de proveedores.
- Gestión de compras.
- Gestión de órdenes de producción.
- Acceso a información empresarial.

Los roles y permisos deberán responder a los requisitos funcionales y reglas de negocio establecidos.

La ocultación de botones, opciones o interfaces en el frontend no constituirá por sí sola un mecanismo de autorización.

Cuando exista un backend, las operaciones protegidas deberán verificar los permisos correspondientes en el servidor.

## 8. Validación y tratamiento de datos

La información recibida por el sistema deberá considerarse potencialmente inválida hasta que haya sido evaluada mediante los mecanismos correspondientes.

Las validaciones deberán considerar:

- Campos obligatorios.
- Tipos de datos.
- Longitud de valores.
- Rangos permitidos.
- Formatos.
- Identificadores.
- Duplicidad de información.
- Restricciones de integridad.
- Reglas de negocio.
- Permisos asociados a las operaciones.

Las validaciones realizadas en el frontend deberán contribuir a mejorar la experiencia de usuario y prevenir errores de interacción.

Sin embargo, no deberán sustituir las validaciones del backend cuando este sea incorporado.

Los datos deberán procesarse y presentarse mediante mecanismos adecuados al contexto en el que serán utilizados.

## 9. Seguridad del frontend

La implementación de interfaces deberá considerar los riesgos asociados al procesamiento y presentación de información dentro del navegador.

Se deberán aplicar criterios relacionados con:

- Manipulación segura del DOM.
- Tratamiento de entradas proporcionadas por usuarios.
- Presentación segura de contenido dinámico.
- Protección de información sensible.
- Gestión adecuada de estados y sesiones.
- Validación de referencias y recursos externos.
- Comunicación segura con servicios backend.

Se deberá evitar insertar contenido no confiable mediante mecanismos que permitan su interpretación directa como código ejecutable.

Cuando resulte suficiente para presentar contenido textual, deberán priorizarse mecanismos como `textContent` frente a la utilización directa de `innerHTML`.

No deberán almacenarse secretos, credenciales de servicios ni configuraciones privadas dentro de archivos JavaScript distribuidos al navegador.

La información incorporada al frontend deberá considerarse accesible para las personas que puedan ejecutar o inspeccionar la aplicación.

## 10. Seguridad del backend

La incorporación de servicios backend deberá contemplar mecanismos que permitan centralizar y proteger las operaciones críticas del sistema.

Se deberán considerar aspectos como:

- Validación de solicitudes.
- Autenticación.
- Autorización.
- Aplicación de reglas de negocio.
- Gestión segura de sesiones.
- Control de acceso a recursos.
- Tratamiento de errores.
- Protección de configuraciones.
- Gestión de dependencias.
- Registro de eventos relevantes.
- Prevención de operaciones no autorizadas.
- Limitación de solicitudes abusivas.
- Comunicación segura entre componentes.

Las decisiones específicas deberán respetar las características y prácticas de seguridad del lenguaje, framework y arquitectura seleccionados.

Los mecanismos de protección deberán apoyarse preferentemente en componentes mantenidos y reconocidos, evitando implementaciones innecesariamente personalizadas de funcionalidades críticas.

## 11. Seguridad de interfaces de programación

Cuando se incorporen interfaces de programación de aplicaciones, deberán establecerse controles adecuados para proteger los recursos y operaciones expuestos.

Las API deberán considerar:

- Validación de solicitudes y parámetros.
- Autenticación y autorización.
- Control de acceso a registros individuales.
- Protección de información sensible.
- Limitación de operaciones y solicitudes.
- Gestión segura de errores.
- Restricciones de tamaño y formato.
- Compatibilidad de contratos.
- Protección de las comunicaciones.

La identificación de un recurso mediante un ID no deberá considerarse evidencia suficiente de autorización para acceder a él.

Las respuestas deberán limitarse a la información necesaria para la operación correspondiente.

La configuración de mecanismos como CORS deberá responder a las necesidades reales de comunicación entre aplicaciones y servicios.

CORS no deberá utilizarse como sustituto de la autenticación o autorización.

Los mecanismos de protección deberán considerar los riesgos propios de las interfaces públicas y privadas del sistema.

## 12. Seguridad de bases de datos

La incorporación de bases de datos deberá contemplar mecanismos destinados a preservar la confidencialidad, integridad y disponibilidad de la información.

Se deberán considerar aspectos como:

- Configuración segura de conexiones.
- Control de acceso.
- Asignación de permisos.
- Protección de credenciales.
- Validación de operaciones.
- Restricciones de integridad.
- Consultas parametrizadas o mecanismos seguros equivalentes.
- Gestión de transacciones.
- Control de concurrencia.
- Respaldo y recuperación.
- Protección de información sensible.
- Registro de modificaciones relevantes.

Las aplicaciones deberán utilizar cuentas de acceso a bases de datos con permisos adecuados a sus responsabilidades.

Se deberá evitar utilizar cuentas administrativas para operaciones ordinarias cuando no resulte necesario.

Los cambios sobre estructuras de persistencia deberán gestionarse mediante mecanismos trazables y controlados.

Las operaciones sobre entornos productivos deberán considerar los riesgos de pérdida, corrupción o modificación irreversible de información.

## 13. Integridad de las operaciones de inventario

Las funcionalidades relacionadas con existencias y movimientos deberán contemplar mecanismos que permitan preservar la consistencia de la información.

Se deberán evaluar aspectos como:

- Validación de cantidades.
- Identificación de productos.
- Prevención de registros duplicados.
- Control de entradas y salidas.
- Aplicación de restricciones sobre existencias.
- Registro de ajustes.
- Identificación de operaciones concurrentes.
- Prevención de movimientos inconsistentes.
- Trazabilidad de modificaciones.
- Recuperación ante operaciones incompletas.

Las reglas relacionadas con existencias negativas, ajustes, eliminación de productos y corrección de movimientos deberán definirse mediante los requisitos y reglas de negocio correspondientes.

Cuando existan operaciones que afecten simultáneamente diferentes registros, deberán evaluarse mecanismos transaccionales u otras estrategias adecuadas para preservar la consistencia de los datos.

La implementación deberá considerar que una operación aparentemente correcta de manera individual puede producir inconsistencias cuando se ejecuta simultáneamente con otras operaciones.

## 14. Aislamiento de información empresarial

Si el Gestor de Inventarios evoluciona hacia una arquitectura multiempresa, deberán establecerse mecanismos que permitan separar adecuadamente la información correspondiente a cada organización.

Se deberá considerar el aislamiento de:

- Usuarios.
- Productos.
- Almacenes.
- Existencias.
- Movimientos.
- Proveedores.
- Órdenes de producción.
- Reportes.
- Configuraciones.
- Recursos documentales.

Los mecanismos de identificación de empresas deberán verificarse mediante controles de autorización gestionados por el servidor.

No deberá confiarse exclusivamente en identificadores de empresa proporcionados por el cliente para determinar el acceso a información.

Las consultas, operaciones, exportaciones y mecanismos de almacenamiento deberán respetar los límites de acceso correspondientes a cada organización.

La estrategia de aislamiento deberá definirse durante el diseño de la arquitectura multiempresa y someterse a pruebas específicas.

Su inclusión en este documento no implica que la arquitectura multiempresa se encuentre implementada o aprobada actualmente.

## 15. Gestión de credenciales y secretos

Las credenciales y secretos utilizados por el sistema deberán mantenerse protegidos mediante mecanismos adecuados a la arquitectura.

Se consideran recursos sensibles:

- Contraseñas.
- Tokens de acceso.
- Claves privadas.
- Credenciales de bases de datos.
- Claves de servicios externos.
- Secretos de automatización.
- Credenciales de infraestructura.
- Configuraciones de seguridad.

Estos recursos no deberán incorporarse al código fuente, documentación ordinaria ni historial de repositorios.

Cuando corresponda, deberán utilizarse variables de entorno, gestores de secretos u otros mecanismos de configuración protegida.

Los archivos de ejemplo deberán contener únicamente valores ficticios o referencias descriptivas.

En caso de exposición accidental, las credenciales afectadas deberán invalidarse o sustituirse y deberá evaluarse el alcance del incidente.

Eliminar una credencial de la versión actual del código no garantiza su desaparición del historial del repositorio.

## 16. Comunicación y protección de la información

Las comunicaciones que transporten credenciales, información personal o datos empresariales deberán protegerse mediante mecanismos adecuados.

En entornos operativos se deberá utilizar HTTPS para las comunicaciones web.

Cuando la sensibilidad de la información lo requiera, deberán evaluarse mecanismos adicionales relacionados con:

- Protección de datos almacenados.
- Cifrado.
- Gestión de claves.
- Seguridad de conexiones internas.
- Protección de respaldos.
- Control de acceso a recursos.

La selección de estos mecanismos deberá considerar los riesgos identificados, requisitos del sistema y características de la infraestructura.

## 17. Seguridad de dependencias y recursos externos

La incorporación de librerías, frameworks, paquetes, herramientas y servicios externos deberá realizarse de manera consciente.

Se deberán evaluar aspectos relacionados con:

- Necesidad de la dependencia.
- Procedencia.
- Compatibilidad.
- Mantenimiento.
- Vulnerabilidades conocidas.
- Permisos requeridos.
- Condiciones de licenciamiento.
- Impacto sobre el sistema.

Las dependencias deberán mantenerse identificables y actualizarse mediante procedimientos controlados.

Las actualizaciones relacionadas con vulnerabilidades deberán evaluarse de acuerdo con su gravedad, exposición e impacto sobre el proyecto.

La incorporación de nuevas dependencias no deberá realizarse exclusivamente por recomendaciones automatizadas sin una verificación técnica adecuada.

## 18. Seguridad del repositorio

Los repositorios del Gestor de Inventarios deberán administrarse mediante mecanismos que permitan proteger el código fuente, historial de modificaciones y recursos asociados.

Se deberán considerar medidas como:

- Asignación controlada de permisos.
- Autenticación multifactor en cuentas con acceso al repositorio.
- Protección de ramas relevantes.
- Revisión de contribuciones.
- Control de modificaciones e integraciones.
- Revisión periódica de colaboradores.
- Revocación de accesos innecesarios.
- Protección de secretos utilizados por mecanismos de automatización.
- Clasificación adecuada de los recursos publicados.

Las configuraciones deberán corresponder a las capacidades de la plataforma, composición del equipo y necesidades del proyecto.

Los colaboradores deberán comunicar cualquier situación que pueda comprometer la integridad o confidencialidad del repositorio.

## 19. Confidencialidad y transferencia de información

La información del Gestor de Inventarios deberá gestionarse de acuerdo con los criterios establecidos en el documento de documentación técnica.

El acceso autorizado a recursos del proyecto no implica autorización para compartirlos con terceros o transferirlos a servicios externos.

La información interna o confidencial no deberá divulgarse sin la autorización correspondiente.

Estas disposiciones serán aplicables a:

- Repositorios externos.
- Plataformas de almacenamiento.
- Servicios de colaboración.
- Herramientas de inteligencia artificial.
- Asistentes de programación.
- Agentes automatizados.
- Servicios de análisis de código.
- Plataformas de documentación.

La utilización de servicios externos deberá considerar sus condiciones de privacidad, tratamiento de datos, permisos y seguridad.

Los lineamientos específicos relacionados con asistentes y herramientas automatizadas se establecen en el documento `herramientas-de-asistencia.md`.

## 20. Seguridad de entornos e infraestructura

Cuando el proyecto incorpore infraestructura destinada a ejecutar servicios, aplicaciones y bases de datos, deberán establecerse controles acordes con las necesidades operativas.

Se deberán considerar:

- Separación de entornos.
- Configuración segura.
- Gestión de accesos.
- Protección de servicios.
- Actualización de componentes.
- Control de conexiones.
- Gestión de secretos.
- Monitoreo.
- Respaldo y recuperación.
- Protección de procesos de despliegue.

Los entornos de desarrollo, pruebas y producción deberán mantenerse diferenciados cuando la arquitectura lo requiera.

Los datos reales de producción no deberán utilizarse en entornos de desarrollo o pruebas sin autorización y mecanismos adecuados de protección.

Las herramientas de infraestructura deberán seleccionarse conforme a las necesidades técnicas y operativas del sistema.

## 21. Registros y auditoría

La evolución hacia un sistema empresarial deberá considerar mecanismos que permitan identificar operaciones relevantes para la seguridad, integridad y trazabilidad de la información.

Podrán registrarse eventos relacionados con:

- Inicio y cierre de sesiones.
- Intentos de acceso.
- Cambios de permisos.
- Modificaciones de configuraciones.
- Creación y actualización de registros.
- Movimientos de inventario.
- Ajustes de existencias.
- Exportación de información.
- Operaciones administrativas.
- Errores relevantes del sistema.

Los registros deberán proporcionar información suficiente para comprender los eventos sin exponer innecesariamente datos sensibles.

Cuando corresponda, deberán permitir identificar el usuario, operación, momento, recurso afectado y resultado.

Los mecanismos de auditoría deberán protegerse frente a modificaciones o eliminaciones no autorizadas.

Los registros técnicos y los movimientos de negocio podrán gestionarse mediante mecanismos diferenciados, según las necesidades del sistema.

## 22. Respaldo y recuperación

Cuando el sistema gestione información persistente de relevancia empresarial, deberán establecerse mecanismos que permitan recuperar los datos y servicios ante situaciones de pérdida, corrupción o interrupción.

La estrategia deberá considerar:

- Periodicidad de los respaldos.
- Información que deberá protegerse.
- Ubicación y seguridad de las copias.
- Periodos de conservación.
- Procedimientos de restauración.
- Verificación de integridad.
- Pruebas de recuperación.
- Responsabilidades operativas.

Los respaldos deberán protegerse mediante controles de acceso adecuados.

La existencia de copias de seguridad no garantizará por sí sola la capacidad de recuperación.

Los procedimientos de restauración deberán verificarse cuando las necesidades operativas del sistema lo requieran.

## 23. Gestión de errores

Los mecanismos de gestión de errores deberán contribuir al diagnóstico y recuperación del sistema sin exponer información innecesaria.

Los mensajes presentados a los usuarios deberán ser comprensibles y adecuados al contexto de la operación.

Se deberá evitar exponer públicamente:

- Credenciales.
- Configuraciones internas.
- Consultas de bases de datos.
- Trazas completas de ejecución.
- Rutas internas del sistema.
- Información de infraestructura.
- Datos personales o empresariales.

La información técnica necesaria para el diagnóstico deberá gestionarse mediante mecanismos de registro y acceso apropiados.

Los errores no deberán ocultarse de manera que impidan identificar problemas relevantes de funcionamiento o seguridad.

## 24. Pruebas y verificaciones de seguridad

La seguridad deberá evaluarse mediante verificaciones proporcionales al alcance y riesgo de las implementaciones.

Podrán incorporarse pruebas relacionadas con:

- Validación de entradas.
- Autenticación.
- Autorización.
- Control de acceso a recursos.
- Protección de información sensible.
- Integridad de operaciones.
- Concurrencia.
- Manejo de errores.
- Aislamiento de información empresarial.
- Recuperación de datos.
- Configuración de servicios.
- Vulnerabilidades de dependencias.

Las herramientas automatizadas podrán complementar las actividades de revisión y validación.

Los resultados deberán evaluarse mediante criterio técnico y no deberán interpretarse como garantía absoluta de seguridad.

Las pruebas de seguridad deberán realizarse únicamente sobre recursos y entornos para los cuales exista autorización.

## 25. Gestión de vulnerabilidades e incidencias

Los problemas de seguridad identificados deberán comunicarse mediante mecanismos adecuados a su naturaleza e impacto.

La gestión de vulnerabilidades podrá comprender:

- Identificación del problema.
- Evaluación del riesgo.
- Determinación de componentes afectados.
- Priorización.
- Definición de medidas de protección.
- Implementación de correcciones.
- Verificación de resultados.
- Documentación.
- Seguimiento.

Cuando se produzca una exposición de información o una operación no autorizada, deberán evaluarse medidas de contención y recuperación.

Los detalles de vulnerabilidades no corregidas deberán mantenerse bajo condiciones de acceso apropiadas.

Las incidencias deberán utilizarse como fuente de aprendizaje y mejora de los mecanismos de protección.

## 26. Protección de datos y cumplimiento

Cuando el Gestor de Inventarios gestione información personal o empresarial real, deberán identificarse los requisitos legales, contractuales y operativos aplicables.

Se deberán considerar aspectos como:

- Finalidad del tratamiento de información.
- Datos estrictamente necesarios.
- Condiciones de acceso.
- Conservación de información.
- Eliminación de datos.
- Derechos de los titulares.
- Responsabilidades sobre el tratamiento.
- Transferencia de información.
- Protección frente a divulgaciones no autorizadas.

Los requisitos específicos deberán evaluarse conforme al contexto de utilización del sistema, las jurisdicciones aplicables y la naturaleza de los datos tratados.

La implementación de mecanismos técnicos de seguridad no sustituye la evaluación de las obligaciones legales correspondientes.

## 27. Responsabilidades del equipo

Los integrantes del equipo deberán contribuir a la seguridad del Gestor de Inventarios desde sus respectivas responsabilidades.

Entre sus obligaciones se encuentran:

- Aplicar los estándares de desarrollo seguro.
- Proteger las credenciales y recursos asignados.
- Verificar las implementaciones realizadas.
- Comunicar riesgos y vulnerabilidades.
- Respetar los mecanismos de autorización.
- Cumplir las condiciones de confidencialidad.
- Evaluar el impacto de las modificaciones.
- Participar en los procesos de revisión.
- Mantener actualizada la documentación relacionada.
- Proponer mejoras de seguridad cuando se identifiquen necesidades.

Las decisiones que afecten significativamente la seguridad o arquitectura deberán evaluarse de manera coordinada.

Cuando corresponda, deberán documentarse mediante registros de decisiones arquitectónicas (ADR).

## 28. Lista de verificación general

Antes de integrar modificaciones relevantes, deberán evaluarse los siguientes criterios, según corresponda:

- [ ] Las entradas y datos recibidos se validan adecuadamente.
- [ ] Las operaciones respetan las reglas de negocio.
- [ ] Los accesos y permisos se verifican correctamente.
- [ ] No se han incorporado credenciales ni secretos.
- [ ] La información sensible se encuentra protegida.
- [ ] Los errores se gestionan adecuadamente.
- [ ] Las dependencias incorporadas han sido evaluadas.
- [ ] Se han considerado los riesgos sobre la integridad de los datos.
- [ ] Las modificaciones respetan los límites de acceso.
- [ ] Se han realizado las pruebas correspondientes.
- [ ] La documentación afectada se encuentra actualizada.
- [ ] Las observaciones relevantes de seguridad han sido atendidas.

La utilización de esta lista deberá adaptarse al alcance y características de cada modificación.

## 29. Referencias técnicas

El Gestor de Inventarios podrá utilizar las siguientes referencias como recursos de consulta para orientar la incorporación de prácticas de seguridad:

- OWASP Foundation: https://owasp.org/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP Application Security Verification Standard (ASVS): https://owasp.org/www-project-application-security-verification-standard/
- OWASP API Security: https://owasp.org/www-project-api-security/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- NIST Secure Software Development Framework (SSDF): https://csrc.nist.gov/Projects/ssdf
- Documentación oficial de seguridad de las tecnologías implementadas.

La utilización de estas referencias deberá adaptarse a las características y necesidades del proyecto.

Su incorporación no implica una certificación de seguridad ni una declaración de cumplimiento integral de dichos estándares.

## 30. Mantenimiento y evolución

Los lineamientos de seguridad deberán mantenerse alineados con la arquitectura, tecnologías, requisitos, riesgos y necesidades empresariales del Gestor de Inventarios.

Podrán actualizarse como consecuencia de:

- La incorporación de nuevos componentes.
- La adopción de mecanismos de autenticación.
- La implementación de bases de datos.
- La incorporación de servicios e integraciones.
- La evolución hacia una arquitectura multiempresa.
- La identificación de vulnerabilidades.
- La incorporación de infraestructura.
- La gestión de información empresarial.
- Cambios en los requisitos legales y operativos.
- La experiencia adquirida durante el desarrollo.

La finalidad de estos lineamientos es contribuir a la construcción de un sistema seguro, confiable y mantenible, estableciendo mecanismos de protección proporcionales a los riesgos y necesidades reales del proyecto.