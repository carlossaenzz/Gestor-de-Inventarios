# Requisitos no funcionales — Gestor de Inventarios

## 1. Introducción

Los requisitos no funcionales establecen las características de calidad, restricciones y condiciones bajo las cuales deberá funcionar el Gestor de Inventarios.

A diferencia de los requisitos funcionales, que describen los servicios y comportamientos que deberá proporcionar el sistema, los requisitos no funcionales establecen las condiciones de calidad que deberán cumplir dichos servicios.

Este documento contempla los requisitos correspondientes a la versión v1.0.0 y los requisitos preliminares asociados con la evolución del producto hacia una plataforma de gestión de inventarios y operaciones empresariales, con posibilidad de ofrecerse mediante un modelo de software como servicio (SaaS).

Los requisitos no funcionales deberán considerarse durante el análisis, diseño, implementación, pruebas, despliegue, operación y mantenimiento del software.

Su cumplimiento deberá evaluarse progresivamente conforme evolucione la arquitectura del sistema.

## 2. Estructura de los requisitos

Cada requisito no funcional detallado podrá documentarse mediante los siguientes elementos:

- Identificador único.
- Nombre del requisito.
- Categoría de calidad.
- Descripción.
- Propósito.
- Alcance de aplicación.
- Prioridad.
- Estado de definición.
- Estado de cumplimiento.
- Versión objetivo, cuando corresponda.
- Métricas y condiciones de evaluación.
- Criterios de aceptación.
- Método de verificación.
- Restricciones y observaciones.

Los requisitos preliminares podrán documentarse inicialmente mediante tablas que incluyan su identificador, nombre y condición esperada.

Su especificación detallada se desarrollará conforme se incorporen a las etapas de análisis, diseño y desarrollo del producto.

### Clasificación de prioridades

| Prioridad | Descripción |
|---|---|
| Alta | Condición fundamental para la calidad, seguridad u operación del sistema. |
| Media | Condición que contribuye significativamente a la calidad del producto. |
| Baja | Condición complementaria que puede incorporarse posteriormente. |
| Por evaluar | Condición cuya prioridad todavía no ha sido determinada. |

### Estados de definición

| Estado | Descripción |
|---|---|
| Propuesto | Requisito preliminar identificado durante la planificación. |
| En análisis | Requisito que se encuentra en evaluación y especificación. |
| Aprobado | Requisito validado e incorporado al alcance correspondiente. |
| Diferido | Requisito cuya incorporación ha sido aplazada. |
| Descartado | Requisito excluido justificadamente del alcance. |

### Estados de cumplimiento

| Estado | Descripción |
|---|---|
| Pendiente | El requisito todavía no ha sido atendido. |
| En desarrollo | Se están incorporando mecanismos para satisfacer el requisito. |
| Parcialmente cumplido | El sistema satisface únicamente parte de las condiciones establecidas. |
| Cumplido | El requisito se considera satisfecho según la implementación disponible. |
| Verificado | Su cumplimiento ha sido comprobado mediante pruebas o evidencias. |
| Por verificar | Es necesario evaluar el cumplimiento de las condiciones establecidas. |

El estado de definición será independiente del estado de cumplimiento.

Los requisitos no funcionales podrán aplicarse de manera transversal a toda la aplicación o específicamente a determinados módulos.

---

## 3. Requisitos no funcionales actuales

### RNF-01 — Usabilidad

**Categoría:** Experiencia de usuario.

**Descripción:**

La interfaz del sistema deberá ser sencilla, clara y comprensible para usuarios con conocimientos básicos de navegación web.

**Propósito:**

Facilitar el aprendizaje y utilización de las funcionalidades del inventario.

**Prioridad:** Alta.

**Estado de cumplimiento:** Por verificar.

**Criterios de aceptación:**

- Las principales funcionalidades deberán ser fáciles de identificar.
- Los formularios deberán indicar claramente la información requerida.
- Los botones deberán comunicar la acción que realizan.
- Los mensajes de confirmación y error deberán ser comprensibles.
- La navegación entre secciones deberá mantener un comportamiento consistente.
- Las interfaces deberán conservar una jerarquía visual clara.
- Las acciones destructivas deberán solicitar confirmación cuando corresponda.
- El usuario deberá recibir retroalimentación sobre el resultado de sus operaciones.

**Método de verificación:**

Pruebas manuales de navegación, revisión de interfaces y evaluación de tareas de usuario.

---

### RNF-02 — Rendimiento

**Categoría:** Eficiencia de desempeño.

**Descripción:**

El sistema deberá responder en tiempos adecuados durante las operaciones habituales de gestión del inventario.

**Propósito:**

Proporcionar una experiencia de uso fluida y evitar demoras innecesarias.

**Prioridad:** Alta.

**Estado de cumplimiento:** Por verificar.

**Criterios de aceptación:**

- Las operaciones habituales deberán completarse en menos de tres segundos bajo las condiciones de prueba establecidas.
- La consulta y actualización del listado no deberán producir bloqueos perceptibles.
- La interfaz deberá reflejar el resultado de las operaciones CRUD sin requerir una recarga manual.
- La búsqueda y los filtros deberán responder adecuadamente una vez implementados.
- Deberán evitarse operaciones innecesarias que afecten el rendimiento del navegador.

**Método de verificación:**

Medición de tiempos de respuesta mediante herramientas de desarrollo del navegador.

**Observaciones:**

El objetivo inicial de tres segundos deberá validarse mediante escenarios que definan el dispositivo, navegador, volumen de datos y operación evaluada.

Los objetivos de rendimiento deberán revisarse al incorporar servicios backend y bases de datos.

---

### RNF-03 — Persistencia local de datos

**Categoría:** Persistencia e integridad de información.

**Descripción:**

La información que requiera persistencia en la versión v1.0.0 deberá almacenarse mediante `localStorage`.

**Propósito:**

Conservar la información registrada entre diferentes sesiones de utilización del navegador.

**Prioridad:** Alta.

**Estado de cumplimiento:** Por verificar.

**Criterios de aceptación:**

- Los usuarios registrados deberán permanecer disponibles después de recargar la aplicación.
- Los productos registrados deberán permanecer disponibles después de recargar la página.
- Las modificaciones deberán conservarse correctamente.
- Los productos eliminados no deberán reaparecer después de recargar.
- La información deberá recuperarse utilizando las claves de almacenamiento correspondientes.
- El cierre de sesión no deberá eliminar los productos ni las cuentas registradas.

**Método de verificación:**

Pruebas de persistencia mediante registro, modificación, eliminación y recarga de la aplicación.

**Limitación actual:**

La información depende del almacenamiento del navegador y podrá perderse si el usuario elimina los datos del sitio.

No existe sincronización entre dispositivos ni almacenamiento centralizado.

El uso de `localStorage` constituye una restricción tecnológica de la versión actual y podrá sustituirse durante la evolución arquitectónica.

---

### RNF-04 — Compatibilidad

**Categoría:** Compatibilidad tecnológica.

**Descripción:**

La aplicación deberá funcionar correctamente en navegadores web modernos.

**Propósito:**

Facilitar el acceso al sistema desde diferentes entornos de navegación.

**Prioridad:** Alta.

**Estado de cumplimiento:** Por verificar.

**Criterios de aceptación:**

- La aplicación deberá utilizar tecnologías web estándar.
- La interfaz deberá visualizarse correctamente en los navegadores definidos para las pruebas de compatibilidad.
- Las funcionalidades JavaScript deberán ejecutarse sin errores que impidan las operaciones principales.
- Los recursos, estilos y scripts deberán cargarse correctamente.
- Las diferencias entre navegadores no deberán impedir el uso de las funcionalidades principales.

**Navegadores de referencia:**

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.

**Método de verificación:**

Pruebas manuales en los navegadores y versiones seleccionados.

Las versiones evaluadas deberán registrarse en las evidencias de prueba.

---

### RNF-05 — Mantenibilidad

**Categoría:** Calidad interna del software.

**Descripción:**

El código fuente deberá organizarse de manera que facilite su comprensión, modificación, corrección y ampliación.

**Propósito:**

Reducir la complejidad del mantenimiento y facilitar la evolución del producto.

**Prioridad:** Alta.

**Estado de cumplimiento:** Por verificar.

**Criterios de aceptación:**

- HTML, CSS y JavaScript deberán mantenerse separados según sus responsabilidades.
- Las clases CSS deberán seguir la metodología BEM mientras esta convención permanezca vigente.
- Los nombres de variables y funciones deberán utilizar camelCase.
- Los identificadores deberán expresar claramente su propósito.
- La lógica deberá organizarse según sus responsabilidades funcionales.
- Deberá evitarse la duplicación innecesaria de código.
- La estructura de directorios deberá mantenerse organizada.
- Los comentarios deberán aportar contexto sobre la intención o responsabilidad del código.
- Las modificaciones deberán respetar las convenciones técnicas establecidas.
- La documentación técnica deberá actualizarse cuando existan cambios relevantes.

**Método de verificación:**

Revisión manual del código, revisión de estructura y validaciones automatizadas cuando estén disponibles.

Las convenciones específicas se mantendrán en el manual técnico y las normas de contribución del proyecto.

---

### RNF-06 — Control de acceso demostrativo

**Categoría:** Seguridad.

**Descripción:**

La versión v1.0.0 deberá implementar un mecanismo básico de acceso mediante sesiones gestionadas del lado del cliente.

**Propósito:**

Representar el flujo de autenticación y acceso restringido con fines de aprendizaje.

**Prioridad:** Alta.

**Estado de cumplimiento:** Por verificar.

**Criterios de aceptación:**

- La sesión deberá crearse únicamente después de validar las credenciales.
- El dashboard deberá comprobar la existencia de una sesión activa.
- El usuario sin sesión deberá ser dirigido a la pantalla de inicio de sesión.
- El cierre de sesión deberá eliminar la información de la sesión activa.
- El acceso ordinario posterior al dashboard deberá requerir nuevamente iniciar sesión.

**Método de verificación:**

Pruebas manuales de registro, inicio de sesión, acceso al dashboard y cierre de sesión.

**Limitación conocida:**

La autenticación implementada únicamente mediante JavaScript y almacenamiento del navegador no constituye un mecanismo de seguridad adecuado para entornos empresariales de producción.

El control de acceso puede ser manipulado desde el navegador.

La aplicación no deberá utilizarse para almacenar información sensible ni credenciales reales de producción.

La autenticación segura y la autorización efectiva deberán implementarse mediante una arquitectura cliente-servidor.

---

### RNF-07 — Validación e integridad de datos

**Categoría:** Integridad de información.

**Descripción:**

El sistema deberá validar la información ingresada antes de incorporarla al almacenamiento.

**Propósito:**

Reducir errores, inconsistencias y registros inválidos.

**Prioridad:** Alta.

**Estado de cumplimiento:** Por verificar.

**Criterios de aceptación:**

- Los campos obligatorios no deberán aceptar valores vacíos.
- Los campos numéricos deberán aceptar únicamente valores compatibles con las reglas definidas.
- No deberán almacenarse productos con códigos duplicados.
- No deberán registrarse usuarios con correos electrónicos duplicados.
- No deberán registrarse usuarios con nombres de usuario duplicados.
- Las contraseñas y sus confirmaciones deberán coincidir durante el registro.
- Los errores deberán comunicarse claramente al usuario.
- Las operaciones inválidas no deberán modificar la información almacenada.

**Método de verificación:**

Pruebas de validación mediante datos válidos, inválidos, duplicados y valores límite.

Las validaciones específicas deberán corresponder con los requisitos funcionales y las reglas de negocio aplicables.

---

### RNF-08 — Diseño adaptable

**Categoría:** Experiencia de usuario y compatibilidad.

**Descripción:**

La interfaz deberá conservar una presentación legible y funcional en los tamaños de pantalla definidos para el producto.

**Propósito:**

Facilitar la utilización del sistema desde diferentes dispositivos.

**Prioridad:** Media.

**Estado de cumplimiento:** Por verificar.

**Criterios de aceptación:**

- La aplicación deberá visualizarse correctamente en computadores de escritorio.
- Los elementos principales deberán adaptarse a diferentes dimensiones de ventana.
- Los componentes no deberán superponerse de manera que impidan su utilización.
- La información deberá conservar su legibilidad.
- Los formularios deberán mantener sus controles accesibles.
- Las tablas deberán disponer de mecanismos adecuados para consultar su contenido cuando el espacio sea limitado.

**Método de verificación:**

Pruebas de visualización mediante diferentes resoluciones y herramientas de simulación de dispositivos.

**Observaciones:**

La versión actual está orientada principalmente a navegadores de escritorio.

La adaptación completa a dispositivos móviles deberá evaluarse progresivamente.

---

### RNF-09 — Independencia operativa del backend

**Categoría:** Restricciones arquitectónicas.

**Descripción:**

Las operaciones principales de la versión v1.0.0 deberán ejecutarse del lado del cliente sin depender de un servidor backend.

**Propósito:**

Permitir el funcionamiento de la aplicación mediante una arquitectura web estática.

**Prioridad:** Alta.

**Estado de cumplimiento:** Por verificar.

**Criterios de aceptación:**

- Las operaciones CRUD deberán ejecutarse mediante JavaScript en el navegador.
- La persistencia deberá realizarse mediante almacenamiento local.
- Las funcionalidades principales no deberán depender de una API remota.
- La aplicación deberá poder ejecutarse mediante un servidor web estático local.
- Los recursos propios necesarios deberán estar disponibles durante la ejecución.

**Método de verificación:**

Ejecución local y comprobación de las operaciones principales sin servicios backend.

**Limitación actual:**

La aplicación publicada mediante GitHub Pages requiere acceso al alojamiento para su carga inicial.

Los recursos externos, como bibliotecas de iconos, podrán depender de una conexión a Internet.

Este requisito no implica que exista una capacidad completa de funcionamiento sin conexión.

---

### RNF-10 — Control de versiones y trazabilidad de cambios

**Categoría:** Restricciones y calidad del proceso de desarrollo.

**Descripción:**

El código fuente y la documentación deberán mantenerse bajo control de versiones.

**Propósito:**

Facilitar el seguimiento de cambios, recuperación de versiones y desarrollo colaborativo.

**Prioridad:** Alta.

**Estado de cumplimiento:** Por verificar.

**Criterios de aceptación:**

- El código fuente deberá mantenerse versionado mediante Git.
- Los cambios relevantes deberán registrarse mediante commits.
- Los mensajes de commit deberán describir claramente los cambios realizados.
- Los mensajes deberán escribirse en español y en modo imperativo.
- Los commits deberán representar unidades de trabajo coherentes.
- La documentación deberá versionarse junto con el código fuente.
- El repositorio remoto deberá mantenerse actualizado.
- Las publicaciones del software deberán utilizar versionado semántico cuando corresponda.

**Método de verificación:**

Revisión del historial del repositorio, ramas, commits y versiones publicadas.

**Observaciones:**

Este requisito establece condiciones del proceso de desarrollo y no un comportamiento funcional de la aplicación.

Las normas específicas de colaboración se establecerán en el manual técnico y en el documento de contribución.

---

## 4. Requisitos no funcionales para futuras etapas

Esta sección establece las características de calidad previstas para la evolución del Gestor de Inventarios hacia una aplicación empresarial y una posible plataforma SaaS.

### Consideraciones generales

- Estado de definición inicial: Propuesto.
- Estado de cumplimiento inicial: Pendiente.
- Prioridad: Por evaluar.
- Versión objetivo: Por definir.
- Horizonte: Corto, mediano y largo plazo.

Los requisitos deberán especificarse detalladamente antes de incorporar las capacidades correspondientes a una etapa de desarrollo.

Las métricas de rendimiento, disponibilidad, capacidad y recuperación deberán establecerse mediante escenarios verificables y considerando los recursos disponibles.

---

### 4.1. Experiencia de usuario y accesibilidad

**Objetivo:**

Garantizar que la aplicación proporcione una experiencia comprensible, consistente y accesible.

| ID | Requisito | Condición esperada |
|---|---|---|
| RNF-11 | Accesibilidad web | La interfaz deberá incorporar criterios de accesibilidad que faciliten su utilización por personas con diferentes capacidades. |
| RNF-12 | Consistencia visual | Los componentes, colores, tipografías y patrones de interacción deberán mantener una identidad coherente. |
| RNF-13 | Adaptabilidad multiplataforma | La aplicación deberá adaptarse progresivamente a computadores, tabletas y dispositivos móviles compatibles. |

**Consideraciones futuras:**

- Navegación mediante teclado.
- Indicadores visibles de foco.
- Contraste adecuado de colores.
- Etiquetas accesibles en formularios.
- HTML semántico.
- Compatibilidad con tecnologías de asistencia.
- Uso adecuado de atributos ARIA.
- Evaluación de conformidad con WCAG 2.2 nivel AA como objetivo de accesibilidad.

---

### 4.2. Rendimiento y capacidad

**Objetivo:**

Mantener tiempos de respuesta adecuados conforme aumenten los datos, usuarios y operaciones del sistema.

| ID | Requisito | Condición esperada |
|---|---|---|
| RNF-14 | Rendimiento de la API | Los servicios backend deberán responder dentro de los tiempos definidos para cada tipo de operación. |
| RNF-15 | Capacidad de procesamiento | El sistema deberá soportar los volúmenes de información y operaciones establecidos durante las pruebas de capacidad. |
| RNF-16 | Concurrencia | El sistema deberá gestionar operaciones simultáneas sin generar inconsistencias ni pérdidas de información. |
| RNF-17 | Eficiencia de recursos | La aplicación deberá utilizar de manera razonable los recursos de procesamiento, memoria, almacenamiento y red. |

**Aspectos por evaluar:**

- Tiempos de respuesta de la API.
- Latencia de red.
- Rendimiento de consultas.
- Cantidad de registros procesados.
- Usuarios concurrentes.
- Paginación y carga de información.
- Optimización de recursos.
- Pruebas de carga y estrés.

Los valores objetivo deberán definirse según escenarios de utilización representativos.

---

### 4.3. Seguridad de la información

**Objetivo:**

Proteger las cuentas, recursos, comunicaciones e información empresarial frente a accesos y operaciones no autorizadas.

| ID | Requisito | Condición esperada |
|---|---|---|
| RNF-18 | Protección de credenciales | Las contraseñas deberán protegerse mediante algoritmos de hash adecuados y no almacenarse en texto plano. |
| RNF-19 | Autenticación segura | La identidad de los usuarios deberá comprobarse mediante mecanismos seguros del lado del servidor. |
| RNF-20 | Autorización | El acceso a recursos y operaciones deberá verificarse mediante los permisos correspondientes. |
| RNF-21 | Protección de comunicaciones | Las comunicaciones en producción deberán realizarse mediante canales cifrados. |
| RNF-22 | Gestión segura de sesiones | Las sesiones deberán protegerse mediante mecanismos de creación, expiración, renovación e invalidación adecuados. |
| RNF-23 | Validación del lado del servidor | Los datos recibidos por los servicios deberán validarse independientemente de las validaciones del frontend. |
| RNF-24 | Protección frente a vulnerabilidades | El sistema deberá incorporar controles frente a riesgos de seguridad web relevantes. |
| RNF-25 | Gestión de secretos | Las credenciales de infraestructura, claves privadas y secretos no deberán exponerse en el código fuente ni en repositorios públicos. |
| RNF-26 | Protección contra abuso | Los servicios deberán incorporar mecanismos adecuados para limitar intentos abusivos y solicitudes excesivas. |

**Consideraciones futuras:**

- HTTPS.
- Protección de contraseñas.
- Políticas de sesiones.
- Control de acceso basado en roles (RBAC).
- Principio de mínimo privilegio.
- Protección frente a inyecciones.
- Prevención de XSS y CSRF cuando corresponda.
- Validación de entradas.
- Configuración adecuada de CORS.
- Gestión de dependencias y vulnerabilidades.
- Rate limiting.
- Referencias de seguridad como OWASP ASVS y OWASP Top 10.

Los mecanismos específicos deberán seleccionarse durante el diseño de seguridad.

---

### 4.4. Integridad y consistencia de la información

**Objetivo:**

Garantizar que los datos empresariales permanezcan correctos, consistentes y relacionados adecuadamente.

| ID | Requisito | Condición esperada |
|---|---|---|
| RNF-27 | Integridad transaccional | Las operaciones relacionadas deberán completarse de manera consistente o revertirse cuando ocurra un error. |
| RNF-28 | Integridad referencial | Las relaciones entre entidades deberán mantenerse válidas según las reglas de negocio. |
| RNF-29 | Precisión de datos | Las cantidades, unidades de medida, costos y valores monetarios deberán utilizar una precisión adecuada. |
| RNF-30 | Prevención de operaciones duplicadas | Las operaciones críticas deberán incorporar mecanismos que eviten duplicaciones involuntarias. |

**Consideraciones futuras:**

- Transacciones de base de datos.
- Restricciones de unicidad.
- Integridad referencial.
- Manejo de concurrencia.
- Idempotencia en operaciones críticas.
- Validación de reglas de negocio.
- Precisión decimal para valores monetarios.
- Control de consistencia de existencias.

---

### 4.5. Disponibilidad, confiabilidad y recuperación

**Objetivo:**

Mantener la continuidad operativa del servicio y reducir el impacto de errores o pérdidas de información.

| ID | Requisito | Condición esperada |
|---|---|---|
| RNF-31 | Disponibilidad del servicio | La plataforma deberá cumplir los objetivos de disponibilidad definidos para su operación. |
| RNF-32 | Manejo de errores | Los fallos deberán gestionarse de manera controlada sin exponer información sensible ni generar inconsistencias. |
| RNF-33 | Copias de seguridad | La información empresarial deberá respaldarse mediante procedimientos periódicos y protegidos. |
| RNF-34 | Recuperación ante fallos | El sistema deberá disponer de mecanismos documentados y comprobados para restaurar servicios e información. |

**Consideraciones futuras:**

- Políticas de respaldo.
- Pruebas de restauración.
- Monitoreo de disponibilidad.
- Manejo centralizado de errores.
- Recuperación ante interrupciones.
- Procedimientos de contingencia.
- Objetivos de tiempo de recuperación (RTO).
- Objetivos de punto de recuperación (RPO).

Los niveles de disponibilidad y recuperación deberán definirse según las necesidades empresariales y los costos de infraestructura.

---

### 4.6. Escalabilidad y arquitectura

**Objetivo:**

Facilitar el crecimiento del sistema sin comprometer innecesariamente su estabilidad y mantenibilidad.

| ID | Requisito | Condición esperada |
|---|---|---|
| RNF-35 | Escalabilidad | La arquitectura deberá permitir aumentar progresivamente la capacidad según las necesidades del producto. |
| RNF-36 | Modularidad | Los componentes funcionales deberán mantener responsabilidades y dependencias claramente definidas. |
| RNF-37 | Extensibilidad | La incorporación de nuevas funcionalidades deberá reducir el impacto innecesario sobre los módulos existentes. |

**Consideraciones futuras:**

- Separación de responsabilidades.
- Arquitectura cliente-servidor.
- Organización modular del backend.
- Interfaces y contratos entre componentes.
- Optimización y escalado de recursos.
- Migraciones de bases de datos.
- Evolución progresiva de la arquitectura.

La arquitectura deberá responder a las necesidades reales del producto, evitando introducir complejidad prematuramente.

---

### 4.7. Privacidad y aislamiento multiempresa

**Objetivo:**

Proteger la información personal y empresarial durante la evolución hacia una plataforma utilizada por múltiples organizaciones.

| ID | Requisito | Condición esperada |
|---|---|---|
| RNF-38 | Aislamiento multiempresa | Los datos, consultas, archivos y operaciones de cada organización deberán mantenerse aislados de accesos no autorizados de otras organizaciones. |
| RNF-39 | Privacidad de la información | Los datos personales y empresariales deberán tratarse conforme a las políticas de privacidad y obligaciones aplicables. |

**Consideraciones futuras:**

- Identificación del contexto empresarial.
- Aislamiento de datos entre organizaciones.
- Autorización del lado del servidor.
- Minimización de datos personales.
- Políticas de conservación de información.
- Exportación y eliminación controlada de datos.
- Protección de archivos y respaldos.
- Pruebas de aislamiento entre organizaciones.

Los requisitos de privacidad y protección de datos deberán evaluarse antes de utilizar información real de empresas o usuarios.

---

### 4.8. Interoperabilidad y compatibilidad tecnológica

**Objetivo:**

Facilitar la comunicación con otros sistemas y reducir dependencias tecnológicas innecesarias.

| ID | Requisito | Condición esperada |
|---|---|---|
| RNF-40 | Interoperabilidad | Los servicios deberán utilizar interfaces y formatos documentados que permitan integraciones compatibles. |
| RNF-41 | Portabilidad | La aplicación deberá facilitar su ejecución y migración entre los entornos definidos mediante configuraciones y procedimientos documentados. |

**Consideraciones futuras:**

- API REST.
- Contratos de integración.
- Formatos JSON y CSV.
- Documentación OpenAPI.
- Configuración mediante variables de entorno.
- Contenedores cuando resulten necesarios.
- Entornos de desarrollo, pruebas y producción.
- Compatibilidad entre versiones de servicios.

---

### 4.9. Observabilidad y auditoría técnica

**Objetivo:**

Facilitar la supervisión del funcionamiento del sistema y la identificación de problemas técnicos.

| ID | Requisito | Condición esperada |
|---|---|---|
| RNF-42 | Observabilidad | Los componentes relevantes deberán proporcionar información suficiente para supervisar su funcionamiento y diagnosticar errores. |
| RNF-43 | Trazabilidad técnica | Las operaciones y eventos relevantes deberán poder relacionarse con sus registros técnicos y de auditoría correspondientes. |

**Consideraciones futuras:**

- Registros estructurados de aplicación.
- Monitoreo de servicios.
- Métricas de rendimiento.
- Identificación de solicitudes.
- Seguimiento de errores.
- Alertas operativas.
- Protección de registros sensibles.

Los registros técnicos no deberán exponer contraseñas, secretos ni datos personales innecesarios.

---

### 4.10. Verificabilidad y calidad del desarrollo

**Objetivo:**

Facilitar la detección temprana de errores y asegurar la evolución controlada del software.

| ID | Requisito | Condición esperada |
|---|---|---|
| RNF-44 | Verificabilidad y pruebas | Los componentes deberán diseñarse de manera que permitan comprobar su comportamiento mediante pruebas reproducibles. |
| RNF-45 | Integración y despliegue continuo | Los cambios deberán incorporarse mediante procesos controlados de validación, integración y publicación. |

**Consideraciones futuras:**

- Pruebas unitarias.
- Pruebas de integración.
- Pruebas de API.
- Pruebas de extremo a extremo (E2E).
- Pruebas de regresión.
- Pruebas de seguridad.
- Análisis estático de código.
- Revisión de código.
- Automatización mediante CI/CD.
- Validaciones previas a la publicación.
- Procedimientos de reversión de despliegues.

Las herramientas, estrategias y procedimientos específicos deberán establecerse en la documentación técnica y de pruebas.

---

## 5. Resumen general de requisitos no funcionales

| Categoría | Identificadores | Horizonte |
|---|---|---|
| Usabilidad | RNF-01 | Actual |
| Rendimiento inicial | RNF-02 | Actual |
| Persistencia local | RNF-03 | Actual |
| Compatibilidad | RNF-04 | Actual |
| Mantenibilidad | RNF-05 | Actual |
| Control de acceso demostrativo | RNF-06 | Actual |
| Validación e integridad inicial | RNF-07 | Actual |
| Diseño adaptable | RNF-08 | Actual |
| Independencia del backend | RNF-09 | Actual |
| Control de versiones | RNF-10 | Actual |
| Experiencia de usuario y accesibilidad | RNF-11 a RNF-13 | Futuro |
| Rendimiento y capacidad | RNF-14 a RNF-17 | Futuro |
| Seguridad de la información | RNF-18 a RNF-26 | Futuro |
| Integridad y consistencia | RNF-27 a RNF-30 | Futuro |
| Disponibilidad y recuperación | RNF-31 a RNF-34 | Futuro |
| Escalabilidad y arquitectura | RNF-35 a RNF-37 | Futuro |
| Privacidad y aislamiento multiempresa | RNF-38 a RNF-39 | Futuro |
| Interoperabilidad y portabilidad | RNF-40 a RNF-41 | Futuro |
| Observabilidad y auditoría técnica | RNF-42 a RNF-43 | Futuro |
| Verificabilidad y calidad | RNF-44 a RNF-45 | Futuro |

El horizonte futuro no determina una prioridad específica ni implica que el requisito deba implementarse en una etapa avanzada.

Los requisitos de seguridad, integridad y aislamiento de información deberán incorporarse desde las primeras etapas arquitectónicas en las que resulten aplicables.

---

## 6. Métricas e indicadores de calidad

Los requisitos no funcionales deberán establecer condiciones medibles y verificables cuando corresponda.

| Indicador | Propósito | Unidad o criterio |
|---|---|---|
| Tiempo de respuesta | Evaluar la rapidez de una operación. | Milisegundos o segundos |
| Latencia de la API | Evaluar el tiempo de respuesta de los servicios. | Milisegundos |
| Disponibilidad | Evaluar el tiempo operativo del servicio. | Porcentaje |
| Concurrencia | Evaluar la capacidad de atención simultánea. | Usuarios o solicitudes |
| Capacidad de procesamiento | Evaluar el volumen de operaciones soportado. | Operaciones por unidad de tiempo |
| Tasa de errores | Evaluar la proporción de operaciones fallidas. | Porcentaje |
| Cobertura de pruebas | Evaluar el código ejecutado por las pruebas. | Porcentaje |
| Recuperación de servicios | Evaluar el tiempo necesario para restaurar el sistema. | RTO |
| Pérdida de datos tolerable | Evaluar el intervalo máximo de información que podría perderse. | RPO |
| Accesibilidad | Evaluar el cumplimiento de criterios de accesibilidad. | Criterios y nivel de conformidad |
| Seguridad | Evaluar la efectividad de los controles establecidos. | Resultados de pruebas y revisiones |
| Aislamiento empresarial | Evaluar la separación de datos entre organizaciones. | Resultados de pruebas de autorización |

Los valores objetivo deberán establecerse mediante el análisis de necesidades, condiciones de utilización y recursos disponibles.

No deberán declararse niveles de calidad o disponibilidad que no hayan sido comprobados mediante evidencias.

---

## 7. Relación con los requisitos funcionales

Los requisitos no funcionales podrán relacionarse con uno o varios requisitos funcionales.

Por ejemplo, el registro de movimientos de inventario deberá considerar condiciones de seguridad, autorización, integridad transaccional, rendimiento y trazabilidad.

La relación entre ambos tipos de requisitos permitirá establecer criterios de diseño, implementación y verificación.

Estas relaciones podrán documentarse mediante referencias en las especificaciones funcionales y matrices de trazabilidad.

**Documentos relacionados:**

- [Requisitos funcionales](./requisitos-funcionales.md).
- [Visión y alcance](../01-vision-alcance/vision-y-alcance.md).
- [Diseño del sistema](../05-diseno/diseno.md).
- [Modelo de datos](../06-modelo-datos/modelo-datos.md).
- [Plan de pruebas](../07-pruebas/plan-pruebas.md).
- [Manual técnico](../08-manuales/manual-tecnico.md).

---

## 8. Verificación y validación

El cumplimiento de los requisitos no funcionales deberá evaluarse mediante métodos adecuados a la naturaleza de cada requisito.

Los mecanismos de evaluación podrán incluir:

- Pruebas manuales.
- Pruebas automatizadas.
- Pruebas de rendimiento.
- Pruebas de carga y concurrencia.
- Pruebas de seguridad.
- Pruebas de compatibilidad.
- Evaluaciones de accesibilidad.
- Revisión de código.
- Revisión de arquitectura.
- Pruebas de respaldo y restauración.
- Pruebas de aislamiento multiempresa.
- Monitoreo de servicios.
- Evaluación con usuarios.

Los resultados deberán documentarse mediante evidencias que permitan determinar el cumplimiento de las condiciones establecidas.

La existencia de un mecanismo técnico no garantiza por sí sola el cumplimiento del requisito.

---

## 9. Gestión y evolución de los requisitos no funcionales

Los requisitos no funcionales deberán mantenerse actualizados conforme evolucionen las necesidades del producto y su arquitectura.

Su gestión deberá contemplar:

- Identificación de necesidades de calidad.
- Definición de condiciones y restricciones.
- Asignación de identificadores únicos.
- Evaluación de prioridades.
- Determinación del alcance de aplicación.
- Definición de métricas verificables.
- Evaluación de riesgos.
- Diseño de mecanismos de cumplimiento.
- Verificación mediante pruebas y evidencias.
- Actualización de la documentación relacionada.

Los identificadores existentes deberán conservarse para mantener la trazabilidad documental.

Los requisitos asociados exclusivamente con una arquitectura anterior podrán actualizarse, sustituirse o declararse no aplicables a una nueva versión, conservando su historial.

### 9.1. Estrategia de documentación modular

Conforme aumente la complejidad de los requisitos no funcionales, podrán desarrollarse especificaciones independientes por categoría de calidad.

El documento general mantendrá el catálogo de requisitos, sus identificadores y las referencias correspondientes.

Las especificaciones detalladas podrán almacenarse dentro del directorio `calidad/` de la sección de requisitos.

Las categorías podrán incluir:

- Seguridad.
- Rendimiento.
- Accesibilidad.
- Disponibilidad.
- Integridad de datos.
- Escalabilidad.
- Privacidad.
- Observabilidad.
- Calidad del desarrollo.

Esta organización busca facilitar la consulta, mantenimiento, trazabilidad y desarrollo colaborativo de los requisitos.

### 9.2. Plantilla de especificación no funcional

Los nuevos requisitos no funcionales detallados podrán utilizar la siguiente estructura.

#### RNF-XXX — Nombre del requisito

**Categoría:**

Característica de calidad correspondiente.

**Descripción:**

Condición que deberá satisfacer el sistema.

**Propósito:**

Necesidad de calidad que pretende resolver.

**Alcance de aplicación:**

Módulos, servicios o componentes afectados.

**Prioridad:** Por evaluar.

**Estado de definición:** Propuesto.

**Estado de cumplimiento:** Pendiente.

**Versión objetivo:** Por definir.

**Métricas y condiciones de evaluación:**

- Indicadores.
- Valores objetivo.
- Escenarios de prueba.
- Condiciones del entorno.

**Criterios de aceptación:**

- Condiciones verificables que deberá satisfacer el sistema.

**Método de verificación:**

Procedimiento utilizado para evaluar el cumplimiento.

**Referencias:**

- Requisitos funcionales relacionados.
- Reglas de negocio.
- Decisiones arquitectónicas.
- Casos de prueba.
- Tareas de desarrollo.

**Observaciones:**

Restricciones, consideraciones adicionales o decisiones pendientes.

---

## 10. Referencias técnicas

Durante la evolución del producto podrán considerarse modelos, estándares y buenas prácticas relacionados con:

- ISO/IEC 25010: modelos de calidad de productos de software.
- ISO/IEC/IEEE 29148: ingeniería de requisitos.
- WCAG: pautas de accesibilidad para el contenido web.
- OWASP ASVS: verificación de seguridad de aplicaciones.
- OWASP Top 10: riesgos relevantes de seguridad en aplicaciones web.
- Documentación técnica oficial de las tecnologías seleccionadas.

Estas referencias servirán como orientación para el análisis, diseño, implementación y evaluación de la calidad del producto.

Su inclusión no implica que el sistema disponga actualmente de certificaciones ni que cumpla integralmente dichos estándares.

---

**Gestor de Inventarios — Especificación de requisitos no funcionales**

