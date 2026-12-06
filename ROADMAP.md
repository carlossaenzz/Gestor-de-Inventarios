
# Roadmap — Gestor de Inventarios

## 1. Introducción

El presente documento establece la hoja de ruta estratégica del Gestor de Inventarios, definiendo la dirección, los objetivos, las prioridades y las principales etapas previstas para la evolución del producto.

El proyecto nació como una iniciativa de aprendizaje de desarrollo web y ha evolucionado hacia una aplicación funcional de administración de productos y existencias.

Su propósito a largo plazo es consolidarse progresivamente como una plataforma modular de gestión de inventarios y operaciones empresariales, orientada principalmente a las necesidades de pequeñas y medianas empresas.

Este roadmap contempla la evolución funcional, tecnológica, arquitectónica y empresarial del producto.

Las iniciativas descritas representan una planificación estratégica sujeta a revisión y no constituyen compromisos definitivos de implementación, fechas de lanzamiento o disponibilidad comercial.

---

## 2. Visión del producto

Construir una plataforma web de gestión de inventarios y operaciones empresariales que permita a las organizaciones administrar sus recursos, controlar existencias, gestionar abastecimientos, registrar procesos productivos y consultar información relevante para la toma de decisiones.

El producto deberá evolucionar procurando mantener las siguientes características:

- Facilidad de utilización.
- Organización modular.
- Integridad de la información.
- Seguridad.
- Escalabilidad.
- Mantenibilidad.
- Trazabilidad de las operaciones.
- Adaptabilidad a diferentes necesidades empresariales.
- Capacidad de integración con otros sistemas.
- Accesibilidad desde diferentes dispositivos.

A largo plazo, se contempla la posibilidad de ofrecer el producto mediante un modelo Software as a Service (SaaS), permitiendo que diferentes organizaciones utilicen la plataforma de manera independiente y segura.

---

## 3. Misión del producto

Facilitar el control y la administración de inventarios mediante soluciones tecnológicas que permitan reducir errores operativos, mejorar la disponibilidad de información y contribuir a la organización de los procesos empresariales.

El desarrollo deberá orientarse a resolver necesidades reales, evitando incorporar funcionalidades únicamente por aumentar la cantidad de características del producto.

---

## 4. Objetivos estratégicos

### 4.1. Objetivos funcionales

- Facilitar la administración de productos.
- Mejorar el control de existencias.
- Registrar y consultar movimientos de inventario.
- Gestionar proveedores y abastecimientos.
- Controlar materias primas e insumos.
- Gestionar productos terminados.
- Relacionar los procesos de producción con el inventario.
- Facilitar la trazabilidad de productos y materiales.
- Proporcionar información útil mediante reportes e indicadores.
- Reducir la dependencia de registros manuales dispersos.

### 4.2. Objetivos tecnológicos

- Consolidar una base de código mantenible.
- Evolucionar hacia una arquitectura cliente-servidor.
- Incorporar servicios backend.
- Desarrollar interfaces de comunicación mediante API.
- Implementar persistencia centralizada.
- Incorporar mecanismos adecuados de seguridad.
- Establecer una arquitectura modular.
- Automatizar progresivamente las pruebas.
- Fortalecer los procesos de integración y despliegue.
- Facilitar la escalabilidad tecnológica.

### 4.3. Objetivos empresariales

- Comprender las necesidades de pequeñas y medianas empresas.
- Validar el producto mediante escenarios empresariales reales.
- Evaluar su viabilidad técnica, operativa y económica.
- Identificar oportunidades de mejora mediante retroalimentación.
- Evaluar un modelo de comercialización sostenible.
- Explorar la posibilidad de ofrecer el producto como servicio SaaS.

### 4.4. Objetivos profesionales

El proyecto también constituye un entorno de aprendizaje y desarrollo profesional.

Se busca fortalecer conocimientos y experiencia en:

- Ingeniería de software.
- Desarrollo frontend.
- Desarrollo backend.
- Bases de datos.
- Arquitectura de software.
- Diseño UX/UI.
- Desarrollo de API.
- Seguridad.
- Pruebas de software.
- DevOps.
- Computación en la nube.
- Gestión de productos.
- Gestión de proyectos.
- Trabajo colaborativo.
- Liderazgo técnico.

---

## 5. Principios estratégicos

La evolución del producto deberá considerar los siguientes principios:

### 5.1. Desarrollo incremental

Las funcionalidades deberán incorporarse progresivamente, procurando mantener una base funcional durante cada etapa.

### 5.2. Elaboración progresiva

Las especificaciones deberán aumentar su nivel de detalle conforme se seleccionen nuevos módulos y se comprendan mejor sus necesidades.

No será necesario definir anticipadamente todos los detalles técnicos y visuales del producto.

### 5.3. Orientación a necesidades reales

Las nuevas capacidades deberán responder a problemas, necesidades u oportunidades identificadas.

### 5.4. Modularidad

El sistema deberá evolucionar hacia una organización que permita separar responsabilidades y controlar las dependencias entre componentes.

### 5.5. Calidad y mantenibilidad

El crecimiento funcional no deberá comprometer innecesariamente la legibilidad, estabilidad y capacidad de mantenimiento del software.

### 5.6. Seguridad desde el diseño

Las decisiones funcionales y arquitectónicas deberán considerar la protección de la información desde sus etapas iniciales.

La seguridad no deberá tratarse exclusivamente como una actividad posterior al desarrollo.

### 5.7. Validación continua

Las funcionalidades deberán evaluarse mediante pruebas, revisión técnica y, cuando resulte posible, retroalimentación de usuarios.

### 5.8. Evolución sostenible

Las decisiones deberán considerar los recursos disponibles, la complejidad técnica, los costos de operación y la capacidad de mantenimiento del equipo.

### 5.9. Documentación útil

La documentación deberá acompañar la evolución del producto sin generar duplicaciones o actividades de mantenimiento innecesarias.

---

## 6. Estado actual del producto

### 6.1. Origen del proyecto

El proyecto tuvo sus primeros antecedentes en 2024 como una iniciativa de aprendizaje relacionada con el desarrollo de interfaces web.

Posteriormente evolucionó hacia un sistema CRUD de productos, incorporando funcionalidades de autenticación local, administración de inventarios y persistencia de información.

Durante su evolución se incorporaron prácticas de ingeniería de software, documentación técnica, control de versiones y automatización de procesos.

### 6.2. Versión funcional de referencia

**Versión:** v1.0.0.

**Estado:** funcional, en consolidación y evolución.

### 6.3. Tecnologías actuales

- HTML.
- CSS.
- JavaScript vanilla.
- DOM.
- Web Storage API.
- localStorage.
- JSON.
- Boxicons.
- Git.
- GitHub.
- GitHub Actions.
- GitHub Pages.

### 6.4. Capacidades disponibles

- Página de inicio pública.
- Registro local de usuarios.
- Inicio de sesión.
- Gestión de sesión local.
- Dashboard.
- Registro de productos.
- Consulta de productos.
- Actualización de productos.
- Eliminación de productos.
- Control básico de existencias.
- Stock mínimo.
- Identificación de stock bajo en la tabla; panel y contadores de alertas pendientes.
- Persistencia local.
- Cierre de sesión.

### 6.5. Limitaciones actuales

- Ausencia de backend.
- Ausencia de API propia.
- Ausencia de base de datos centralizada.
- Autenticación de carácter demostrativo.
- Persistencia limitada al navegador.
- Ausencia de sincronización entre dispositivos.
- Ausencia de autorización empresarial efectiva.
- Ausencia de historial avanzado de movimientos.
- Ausencia de aislamiento multiempresa.
- Ausencia de mecanismos centralizados de respaldo.

La versión actual constituye una base de aprendizaje y validación funcional.

No se considera todavía adecuada para operar con información empresarial crítica o sensible.

---

## 7. Horizontes estratégicos

La planificación utilizará inicialmente un modelo de horizontes inspirado en Now, Next y Later.

| Horizonte | Descripción |
|---|---|
| Now | Iniciativas prioritarias y actividades de consolidación inmediata. |
| Next | Iniciativas previstas para las siguientes etapas de evolución. |
| Later | Capacidades estratégicas de mediano y largo plazo. |
| Continuous | Actividades permanentes de mantenimiento, aprendizaje y mejora. |

Los horizontes no representan periodos de tiempo fijos.

Su contenido podrá modificarse según las necesidades del producto, las dependencias técnicas, la disponibilidad de recursos y los resultados obtenidos durante el desarrollo.

---

## 8. Resumen general de la hoja de ruta

| Etapa | Iniciativa estratégica | Horizonte | Estado inicial |
|---|---|---|---|
| E01 | Fundamentos del producto | Actual | Implementación funcional establecida |
| E02 | Consolidación del frontend | Now | Pendiente de refinamiento y ejecución |
| E03 | Transformación arquitectónica | Next | Planificada |
| E04 | Seguridad y gestión de usuarios | Next | Planificada |
| E05 | Gestión avanzada de inventarios | Next | Planificada |
| E06 | Compras y abastecimiento | Later | Propuesta |
| E07 | Gestión de operaciones productivas | Later | Propuesta |
| E08 | Control empresarial avanzado | Later | Propuesta |
| E09 | Consolidación multiempresa | Later | Propuesta |
| E10 | Consolidación como plataforma SaaS | Later | Propuesta |
| E11 | Crecimiento y evolución continua | Continuous | Permanente |

Las etapas representan agrupaciones estratégicas de trabajo.

No constituyen una secuencia rígida ni implican que todas las actividades de una etapa deban finalizar antes de iniciar otra.

La seguridad, el aislamiento de datos, la calidad y las decisiones arquitectónicas deberán considerarse anticipadamente cuando existan dependencias con etapas futuras.

---

## 9. E01 — Fundamentos del producto

**Horizonte:** actual.

**Versión de referencia:** v1.0.0.

### Objetivo

Establecer una primera aplicación funcional que permita comprender y aplicar los fundamentos del desarrollo web y la gestión básica de inventarios.

### Capacidades principales

- Landing page.
- Registro de usuarios.
- Inicio de sesión.
- Gestión de sesión.
- Dashboard.
- CRUD de productos.
- Control básico de existencias.
- Stock mínimo.
- Alertas de stock bajo.
- Persistencia mediante localStorage.

### Iniciativas técnicas

- Organización inicial del repositorio.
- Separación de HTML, CSS y JavaScript.
- Aplicación de convenciones de desarrollo.
- Control de versiones con Git.
- Publicación mediante GitHub Pages.
- Integración continua.
- Documentación funcional y técnica.

### Hito esperado

Disponer de una primera versión funcional, publicada y documentada, que sirva como base para futuras mejoras.

### Criterios de consolidación

- Operaciones CRUD disponibles.
- Flujo principal de autenticación demostrativa disponible.
- Persistencia local funcional.
- Alertas de stock implementadas.
- Documentación técnica y funcional disponible.
- Pruebas principales ejecutadas y registradas.
- Defectos críticos del alcance evaluado resueltos.

### Estado

La base funcional se encuentra establecida.

La verificación formal, recopilación de evidencias y consolidación de mejoras pendientes deberán mantenerse como actividades de seguimiento.

---

## 10. E02 — Consolidación del frontend

**Horizonte:** Now.

### Objetivo

Mejorar la experiencia de usuario, completar las funcionalidades pendientes y fortalecer la organización del frontend antes de incrementar la complejidad arquitectónica.

### Iniciativas funcionales

- Indicadores dinámicos del inventario.
- Búsqueda de productos.
- Filtrado por categorías.
- Revisión de la clasificación de productos.
- Visualización del usuario activo.
- Identificación dinámica de la sección activa.
- Visualización de fecha y hora.
- Mejora de formularios.
- Mejora de mensajes y validaciones.
- Mejora de estados vacíos.
- Mejora de confirmaciones y notificaciones visuales.

### Iniciativas UX/UI

- Consolidación de la identidad visual.
- Coherencia entre las interfaces.
- Mejora del dashboard.
- Diseño adaptable.
- Accesibilidad.
- Diseño de navegación.
- Arquitectura de información.
- Estados de interacción.
- Reutilización de componentes.
- Elaboración y revisión de prototipos.

### Iniciativas técnicas

- Refactorización de funciones.
- Revisión de responsabilidades de los archivos.
- Reducción de código duplicado.
- Manejo adecuado de errores.
- Revisión de la persistencia local.
- Organización progresiva de componentes.
- Verificación de rutas y dependencias.
- Incorporación progresiva de pruebas automatizadas cuando resulte conveniente.

### Referencias iniciales

- RF-06.
- RF-08.
- RF-09.
- RF-14.
- RF-15.
- RF-16.
- RF-176.
- Requisitos no funcionales relacionados.

### Hito esperado

Disponer de un frontend consistente, funcional y mantenible, preparado para una futura integración con servicios backend.

### Criterios de avance

- Funcionalidades prioritarias implementadas.
- Flujos principales verificados.
- Navegación consistente.
- Componentes principales revisados.
- Errores relevantes identificados y tratados.
- Documentación afectada actualizada.

---

## 11. E03 — Transformación arquitectónica

**Horizonte:** Next.

### Objetivo

Evolucionar desde una aplicación completamente del lado del cliente hacia una arquitectura cliente-servidor con persistencia centralizada.

### Iniciativas principales

- Evaluación y selección de tecnologías backend.
- Evaluación y selección de una base de datos.
- Diseño de la arquitectura cliente-servidor.
- Definición de contratos de comunicación.
- Desarrollo de servicios backend.
- Desarrollo de una API REST.
- Integración frontend-backend.
- Integración backend-base de datos.
- Gestión de configuración.
- Manejo centralizado de errores.
- Validación de datos del lado del servidor.
- Estrategia de migración desde localStorage.

### Iniciativas de arquitectura

- Separación de responsabilidades.
- Organización de módulos.
- Definición de servicios.
- Diseño de operaciones de persistencia.
- Gestión de dependencias.
- Registro de decisiones arquitectónicas.
- Evaluación de los requisitos de aislamiento multiempresa.

### Tecnologías candidatas

| Área | Alternativas por evaluar |
|---|---|
| Backend | Node.js con Express, ASP.NET Core u otras alternativas justificadas. |
| Base de datos | PostgreSQL, MongoDB u otras tecnologías adecuadas. |
| API | REST y OpenAPI. |
| Pruebas de API | Postman, curl y herramientas automatizadas. |
| Infraestructura | Servicios cloud y entornos locales de desarrollo. |

La selección tecnológica deberá realizarse mediante evaluación técnica.

Las alternativas anteriores no representan decisiones definitivas.

### Documentación asociada

- Arquitectura backend.
- Contratos de API.
- Modelo de datos.
- Especificaciones de endpoints.
- Configuración de entornos.
- Decisiones arquitectónicas.
- Pruebas de integración.

### Hito esperado

Disponer de una aplicación capaz de realizar operaciones mediante servicios backend y conservar información en una base de datos centralizada.

### Criterios de avance

- Comunicación frontend-backend funcional.
- Operaciones de persistencia verificadas.
- Validaciones del servidor disponibles.
- Contratos de API documentados.
- Manejo básico de errores.
- Estrategia inicial de seguridad definida.
- Pruebas de integración ejecutadas.

---

## 12. E04 — Seguridad y gestión de usuarios

**Horizonte:** Next.

### Objetivo

Establecer mecanismos de autenticación, autorización y protección de información adecuados para una futura utilización empresarial.

### Iniciativas funcionales

- Registro de usuarios mediante servicios backend.
- Autenticación del lado del servidor.
- Gestión segura de sesiones.
- Recuperación de contraseña.
- Cambio de contraseña.
- Gestión de perfiles.
- Administración de usuarios.
- Roles y permisos.
- Control de acceso a funcionalidades.
- Activación y desactivación de usuarios.

### Iniciativas técnicas

- Hash seguro de contraseñas.
- Validación de solicitudes.
- Autorización del lado del servidor.
- Protección de secretos.
- Comunicación segura.
- Control de vigencia de sesiones.
- Prevención de accesos no autorizados.
- Gestión de dependencias y vulnerabilidades.
- Registro de eventos relevantes de seguridad.

### Consideraciones

La seguridad deberá incorporarse desde el diseño de la arquitectura cliente-servidor.

Esta etapa representa la consolidación de capacidades de seguridad, no el momento exclusivo en el que deberán comenzar a implementarse.

### Referencias iniciales

- RF-114 a RF-125.
- Requisitos no funcionales de seguridad.
- Reglas de negocio de usuarios y permisos.

### Hito esperado

Disponer de mecanismos de acceso y autorización adecuados para el alcance empresarial definido.

### Criterios de avance

- Autenticación del servidor verificada.
- Contraseñas protegidas adecuadamente.
- Operaciones restringidas según permisos.
- Sesiones gestionadas de forma segura.
- Pruebas de acceso autorizado y no autorizado ejecutadas.
- Riesgos de seguridad relevantes evaluados.

---

## 13. E05 — Gestión avanzada de inventarios

**Horizonte:** Next.

### Objetivo

Transformar el CRUD inicial en un sistema de control de inventarios capaz de registrar operaciones y conservar información histórica.

### Iniciativas funcionales

#### Movimientos de inventario

- Entradas.
- Salidas.
- Ajustes.
- Devoluciones.
- Pérdidas.
- Reversiones.
- Historial de movimientos.

#### Gestión avanzada de productos

- Categorías.
- Subcategorías.
- Unidades de medida.
- SKU.
- Códigos de barras.
- Imágenes.
- Estados de productos.
- Archivado.
- Variantes.
- Tipos de productos.
- Importación y exportación de información.

#### Almacenes y ubicaciones

- Gestión de almacenes.
- Ubicaciones internas.
- Existencias por ubicación.
- Transferencias.
- Reservas.
- Conteos de inventario.
- Conciliación de existencias.

### Iniciativas técnicas

- Integridad de operaciones.
- Control de concurrencia.
- Consistencia de existencias.
- Registro de responsables.
- Conservación del historial.
- Prevención de movimientos duplicados.
- Validación de cantidades.
- Gestión de dependencias entre registros.

### Referencias iniciales

- RF-18 a RF-37.
- RF-78 a RF-85.

### Hito esperado

Disponer de un sistema capaz de explicar el origen y las variaciones de las existencias registradas.

### Criterios de avance

- Movimientos correctamente registrados.
- Existencias actualizadas de manera consistente.
- Historial consultable.
- Restricciones de inventario verificadas.
- Operaciones inválidas controladas.
- Pruebas de integridad ejecutadas.

---

## 14. E06 — Compras y abastecimiento

**Horizonte:** Later.

### Objetivo

Incorporar capacidades que permitan gestionar las relaciones con proveedores y los procesos de adquisición de productos y materiales.

### Iniciativas funcionales

#### Proveedores

- Registro de proveedores.
- Consulta de proveedores.
- Actualización de información.
- Gestión de estados.
- Asociación con productos y materiales.
- Consulta de históricos.
- Gestión de precios de referencia.

#### Compras

- Solicitudes de compra.
- Órdenes de compra.
- Seguimiento de órdenes.
- Recepción de productos.
- Recepciones parciales.
- Devoluciones a proveedores.
- Historial de adquisiciones.
- Reposición de inventario.

### Iniciativas de integración

- Relación entre proveedores y productos.
- Relación entre compras y movimientos.
- Actualización de existencias mediante recepciones confirmadas.
- Relación con costos y precios.
- Relación con necesidades de abastecimiento.

### Referencias iniciales

- RF-38 a RF-52.

### Hito esperado

Disponer de un flujo de abastecimiento que permita relacionar las adquisiciones con la disponibilidad de inventario.

### Criterios de avance

- Proveedores administrables.
- Órdenes de compra consultables.
- Recepciones registradas.
- Existencias actualizadas mediante operaciones confirmadas.
- Historial de compras disponible.
- Pruebas de integración entre compras e inventarios ejecutadas.

---

## 15. E07 — Gestión de operaciones productivas

**Horizonte:** Later.

### Objetivo

Relacionar el control de inventarios con los procesos de transformación de materias primas y obtención de productos terminados.

### Iniciativas funcionales

#### Materias primas

- Registro de materiales e insumos.
- Consulta de disponibilidad.
- Registro de consumos.
- Gestión de suministros.
- Conversiones de unidades.
- Reservas de materiales.
- Historial de utilización.

#### Productos terminados

- Registro de productos terminados.
- Registro de cantidades producidas.
- Consulta de disponibilidad.
- Identificación del origen productivo.
- Gestión de despachos.
- Registro de controles de calidad.

#### Producción

- Gestión de fórmulas.
- Listas de materiales o BOM.
- Órdenes de producción.
- Evaluación de disponibilidad de materiales.
- Estados de producción.
- Registro de consumos reales.
- Registro de cantidades obtenidas.
- Registro de desperdicios.
- Cálculo de rendimientos.
- Costos de producción.
- Historial de producción.
- Evaluación de planificación de requerimientos de materiales.

### Iniciativas de integración

- Materias primas con inventarios.
- Producción con movimientos.
- Consumos con órdenes de producción.
- Productos terminados con almacenes.
- Producción con costos.
- Producción con trazabilidad.
- Producción con reportes.

### Referencias iniciales

- RF-53 a RF-77.

### Consideraciones de diseño

La organización de las pantallas, menús, submenús y componentes deberá definirse durante el refinamiento de cada módulo.

Por ejemplo, el módulo de materias primas podrá contemplar vistas relacionadas con insumos, consumos y disponibilidad.

La estructura de navegación deberá responder a las necesidades del usuario y no limitarse a reproducir la organización interna de la arquitectura.

### Hito esperado

Disponer de un sistema capaz de relacionar los materiales utilizados con los productos obtenidos durante un proceso productivo.

### Criterios de avance

- Materias primas identificables.
- Órdenes de producción administrables.
- Consumos registrados.
- Productos terminados relacionados con su origen.
- Existencias actualizadas de manera consistente.
- Rendimientos y desperdicios consultables cuando corresponda.
- Pruebas de integración de procesos productivos ejecutadas.

---

## 16. E08 — Control empresarial avanzado

**Horizonte:** Later.

### Objetivo

Ampliar las capacidades de control, seguimiento, análisis y trazabilidad de las operaciones empresariales.

### Iniciativas funcionales

#### Lotes y trazabilidad

- Identificación de lotes.
- Fechas de fabricación.
- Fechas de vencimiento.
- Seguimiento del origen.
- Relación entre lotes consumidos y producidos.
- Alertas de vencimiento.
- Bloqueo de lotes.
- Estrategias FIFO y FEFO.
- Números de serie cuando corresponda.

#### Costos y precios

- Costos de adquisición.
- Precios de referencia.
- Historial de precios.
- Historial de costos.
- Valoración de inventarios.
- Métodos de valoración.
- Análisis de variaciones.

#### Reportes e indicadores

- Reportes de existencias.
- Reportes de movimientos.
- Reportes de compras.
- Reportes de producción.
- Reportes de pérdidas.
- Rotación de inventario.
- Productos sin movimiento.
- Indicadores empresariales.
- Filtros y comparaciones.
- Exportación de información.

#### Notificaciones

- Alertas relacionadas con existencias.
- Notificaciones de eventos.
- Comunicaciones relevantes para el usuario.
- Configuración de preferencias.

#### Auditoría

- Registro de operaciones relevantes.
- Identificación de responsables.
- Seguimiento de cambios.
- Consulta de eventos históricos.

#### Integraciones

- Comunicación con sistemas externos.
- Intercambio de información.
- Evaluación de integraciones empresariales.
- Automatización de operaciones cuando resulte viable.

### Referencias iniciales

- RF-86 a RF-113.
- RF-126 a RF-146.

### Hito esperado

Disponer de información histórica y operativa suficiente para facilitar el seguimiento de procesos y la toma de decisiones.

### Criterios de avance

- Históricos consultables.
- Reportes consistentes con los registros de origen.
- Operaciones relevantes trazables.
- Indicadores definidos y verificables.
- Controles de acceso aplicados.
- Pruebas de integridad y consistencia ejecutadas.

---

## 17. E09 — Consolidación multiempresa

**Horizonte:** Later.

### Objetivo

Permitir que diferentes organizaciones utilicen la plataforma manteniendo la independencia de sus usuarios, operaciones e información.

### Iniciativas funcionales

- Registro de organizaciones.
- Configuración empresarial.
- Administración de miembros.
- Asociación de usuarios con organizaciones.
- Gestión de permisos por organización.
- Selección de contexto empresarial.
- Preferencias independientes.
- Administración de recursos empresariales.

### Iniciativas técnicas

- Evaluación de estrategias multi-tenant.
- Identificación del contexto de organización.
- Aislamiento de información.
- Autorización por organización.
- Separación lógica de recursos.
- Gestión de configuraciones independientes.
- Prevención de accesos cruzados.
- Auditoría por organización.
- Evaluación de capacidad y escalabilidad.

### Consideraciones arquitectónicas

La arquitectura multiempresa deberá considerarse desde las primeras decisiones relacionadas con el backend y la base de datos cuando resulte viable.

No deberá aplazarse el análisis de aislamiento hasta que todos los módulos empresariales se encuentren implementados.

La estrategia definitiva deberá seleccionarse considerando seguridad, integridad, costos y mantenibilidad.

### Referencias iniciales

- RF-147 a RF-156.
- Requisitos no funcionales de aislamiento y privacidad.
- Reglas de negocio multiempresa.

### Hito esperado

Disponer de una arquitectura que permita operar con diferentes organizaciones sin comprometer la independencia de su información.

### Criterios de avance

- Contexto empresarial identificado.
- Recursos asociados correctamente.
- Autorización aplicada por organización.
- Pruebas de aislamiento ejecutadas.
- Accesos cruzados no autorizados rechazados.
- Estrategia de mantenimiento y escalabilidad evaluada.

---

## 18. E10 — Consolidación como plataforma SaaS

**Horizonte:** Later.

### Objetivo

Evaluar y desarrollar las capacidades necesarias para ofrecer el producto como un servicio de software empresarial accesible mediante internet.

### Iniciativas de producto

- Gestión de organizaciones.
- Configuración de planes.
- Límites funcionales.
- Suscripciones.
- Administración de servicios.
- Incorporación de nuevos clientes.
- Centro de ayuda.
- Gestión de solicitudes de soporte.
- Comunicación de actualizaciones.
- Administración operativa de la plataforma.

### Iniciativas tecnológicas

- Infraestructura cloud.
- Gestión de dominios.
- Configuración de entornos.
- Automatización de despliegues.
- Gestión de secretos.
- Monitoreo.
- Observabilidad.
- Registro de incidencias.
- Respaldos.
- Recuperación de información.
- Gestión de disponibilidad.
- Evaluación de capacidad.

### Iniciativas comerciales

- Identificación del mercado objetivo.
- Validación de necesidades empresariales.
- Evaluación de costos de operación.
- Definición de propuesta de valor.
- Evaluación de planes gratuitos y de pago.
- Definición de precios.
- Validación de disposición de pago.
- Evaluación de sostenibilidad financiera.
- Definición de condiciones del servicio.

### Modelo comercial preliminar

Podrá evaluarse un modelo freemium que contemple:

- Capacidades básicas disponibles mediante un plan gratuito.
- Capacidades avanzadas mediante planes de suscripción.
- Límites de utilización según las condiciones del servicio.
- Servicios adicionales según la viabilidad del producto.

La definición de planes, precios y condiciones comerciales requerirá validación de mercado, análisis financiero y evaluación de costos.

### Consideraciones legales y operativas

Antes de una comercialización deberán evaluarse:

- Protección de datos.
- Privacidad.
- Condiciones de utilización.
- Licenciamiento.
- Derechos sobre las contribuciones.
- Obligaciones comerciales.
- Facturación.
- Responsabilidades frente a los clientes.
- Condiciones de soporte.
- Políticas de conservación y eliminación de información.

### Referencias iniciales

- RF-157 a RF-175.
- Requisitos no funcionales de disponibilidad, seguridad y escalabilidad.

### Hito esperado

Disponer de una plataforma empresarial técnicamente preparada y comercialmente evaluada para ofrecerse como servicio.

### Criterios de avance

- Seguridad evaluada.
- Aislamiento empresarial verificado.
- Infraestructura operativa.
- Respaldos y recuperación comprobados.
- Monitoreo disponible.
- Modelo comercial evaluado.
- Condiciones de utilización definidas.
- Procesos de soporte establecidos.
- Validación con usuarios o empresas realizada.

La comercialización estará condicionada al cumplimiento de los requisitos técnicos, empresariales y legales correspondientes.

---

## 19. E11 — Crecimiento y evolución continua

**Horizonte:** Continuous.

### Objetivo

Mantener la calidad, utilidad y sostenibilidad del producto durante todo su ciclo de vida.

### Iniciativas permanentes

- Corrección de defectos.
- Mantenimiento preventivo.
- Mantenimiento adaptativo.
- Refactorización.
- Gestión de deuda técnica.
- Actualización de dependencias.
- Optimización del rendimiento.
- Mejora de accesibilidad.
- Mejora de usabilidad.
- Fortalecimiento de seguridad.
- Automatización de pruebas.
- Mejora de documentación.
- Evaluación de retroalimentación.
- Análisis de nuevas necesidades.
- Evaluación de integraciones.
- Investigación tecnológica.
- Mejora de procesos de desarrollo.

### Resultado esperado

Mantener un producto capaz de adaptarse a nuevas necesidades y condiciones tecnológicas sin comprometer innecesariamente su estabilidad y mantenibilidad.

La evolución continua no constituye una etapa de finalización.

El producto deberá mantenerse y mejorarse mientras permanezca activo.

---

## 20. Mapa de capacidades del producto

La siguiente tabla relaciona los módulos previstos con las etapas estratégicas en las que podrán adquirir mayor relevancia.

| Módulo | Etapa principal de evolución |
|---|---|
| 01. Acceso público | E01 — Fundamentos |
| 02. Autenticación | E01 y E04 |
| 03. Dashboard | E01, E02 y E08 |
| 04. Inventarios | E01 y E05 |
| 05. Movimientos | E05 |
| 06. Productos avanzados | E05 |
| 07. Proveedores | E06 |
| 08. Compras | E06 |
| 09. Materias primas | E07 |
| 10. Productos terminados | E07 |
| 11. Producción | E07 |
| 12. Almacenes | E05 |
| 13. Lotes y trazabilidad | E08 |
| 14. Costos y precios | E08 |
| 15. Reportes | E08 |
| 16. Usuarios y permisos | E04 |
| 17. Notificaciones | E08 |
| 18. Auditoría | E08 |
| 19. Integraciones | E08 y E11 |
| 20. Multiempresa | E09 |
| 21. Suscripciones | E10 |
| 22. Soporte | E10 y E11 |
| 23. Experiencia de usuario | E02 y E11 |

La asignación representa una orientación estratégica.

Las capacidades podrán comenzar a desarrollarse en etapas anteriores cuando existan dependencias funcionales o técnicas.

Por ejemplo, la trazabilidad de lotes podrá requerirse durante el diseño de producción y los costos podrán requerirse durante el desarrollo de compras.

---

## 21. Evolución de la arquitectura

### 21.1. Arquitectura actual

```text
Usuario
   |
   v
Aplicación web
HTML + CSS + JavaScript
   |
   v
localStorage
```

### 21.2. Arquitectura cliente-servidor prevista

```text
Usuario
   |
   v
Frontend
   |
   v
API
   |
   v
Backend
   |
   v
Base de datos
```

### 21.3. Arquitectura empresarial modular

```text
Aplicación empresarial
│
├── Acceso y autenticación
├── Dashboard
├── Inventarios
├── Movimientos
├── Productos
├── Proveedores
├── Compras
├── Materias primas
├── Productos terminados
├── Producción
├── Almacenes
├── Lotes y trazabilidad
├── Costos y precios
├── Reportes
├── Usuarios y permisos
├── Notificaciones
├── Auditoría
└── Integraciones
```

### 21.4. Arquitectura SaaS multiempresa

```text
                     Plataforma SaaS
                            |
                  Autenticación y acceso
                            |
                   Contexto empresarial
                            |
            +---------------+---------------+
            |               |               |
        Empresa A       Empresa B       Empresa C
            |               |               |
       Usuarios y      Usuarios y      Usuarios y
        recursos        recursos        recursos
            |               |               |
            +---------------+---------------+
                            |
                  Servicios de aplicación
                            |
                Persistencia con aislamiento
                            |
                   Infraestructura cloud
```

Las representaciones son conceptuales.

No establecen una topología de despliegue definitiva ni una estrategia específica de almacenamiento.

La evolución arquitectónica deberá mantenerse alineada con los requisitos funcionales y no funcionales del producto.

---

## 22. Dependencias estratégicas

La planificación deberá considerar las relaciones entre iniciativas.

| Capacidad | Dependencias principales |
|---|---|
| API REST | Arquitectura backend y contratos de comunicación. |
| Persistencia centralizada | Modelo de datos y tecnología de almacenamiento. |
| Autenticación empresarial | Backend, persistencia y controles de seguridad. |
| Roles y permisos | Gestión de usuarios y autorización del servidor. |
| Movimientos | Productos, existencias e integridad de operaciones. |
| Compras | Proveedores, productos, movimientos y recepción. |
| Almacenes | Productos, existencias y ubicaciones. |
| Materias primas | Inventarios, unidades y movimientos. |
| Producción | Materiales, fórmulas, consumos y existencias. |
| Productos terminados | Inventarios y operaciones productivas. |
| Trazabilidad | Identificación de registros, movimientos y lotes. |
| Costos | Compras, movimientos y operaciones productivas. |
| Reportes | Información consistente de los módulos correspondientes. |
| Multiempresa | Arquitectura, autenticación, autorización y aislamiento de datos. |
| Suscripciones | Organizaciones, planes, límites y modelo comercial. |
| Operación SaaS | Seguridad, infraestructura, disponibilidad y soporte. |

Las dependencias deberán revisarse antes de priorizar nuevas iniciativas.

La identificación temprana de dependencias permitirá reducir cambios arquitectónicos innecesarios y riesgos de implementación.

---

## 23. Priorización de iniciativas

Las iniciativas deberán evaluarse considerando diferentes criterios.

| Criterio | Descripción |
|---|---|
| Valor para el usuario | Beneficio que proporciona la funcionalidad. |
| Impacto empresarial | Problema operativo que permite resolver. |
| Urgencia | Necesidad de incorporar la capacidad. |
| Dependencias | Funcionalidades necesarias para habilitar otras iniciativas. |
| Complejidad | Esfuerzo técnico y funcional requerido. |
| Riesgo | Posibilidad de errores, retrasos o consecuencias negativas. |
| Costo | Recursos necesarios para desarrollar y mantener la solución. |
| Aprendizaje | Conocimiento técnico o empresarial que aporta al proyecto. |
| Mantenibilidad | Impacto sobre la evolución futura del software. |

Podrán utilizarse técnicas de priorización como:

- MoSCoW.
- RICE.
- Impacto frente a esfuerzo.
- Análisis de dependencias.
- Evaluación de riesgos.

La selección de una técnica deberá adaptarse al tamaño del proyecto y a las necesidades del equipo.

No será obligatorio utilizar simultáneamente todos los métodos.

---

## 24. Refinamiento de módulos

Cuando un módulo sea seleccionado para su desarrollo, deberá aumentarse progresivamente el nivel de detalle de sus especificaciones.

El refinamiento podrá considerar:

1. Comprender la necesidad empresarial.
2. Consultar los requisitos existentes.
3. Identificar las reglas de negocio aplicables.
4. Desarrollar las fichas preliminares.
5. Refinar casos de uso e historias de usuario.
6. Definir criterios de aceptación.
7. Identificar dependencias.
8. Diseñar la arquitectura de información.
9. Definir menús, submenús y pantallas.
10. Diseñar flujos de usuario.
11. Elaborar wireframes y prototipos.
12. Definir el modelo de datos.
13. Diseñar los componentes técnicos.
14. Definir los casos de prueba.
15. Incorporar las tareas al backlog.
16. Planificar la implementación.
17. Verificar los resultados.
18. Actualizar la documentación afectada.

El proceso deberá adaptarse a la naturaleza y complejidad del módulo.

Las actividades podrán realizarse de manera iterativa.

---

## 25. Hitos estratégicos del producto

| Identificador | Hito | Resultado esperado |
|---|---|---|
| H01 | Primera base funcional | Aplicación CRUD disponible. |
| H02 | Consolidación del frontend | Interfaz consistente y funcionalidades prioritarias completas. |
| H03 | Arquitectura cliente-servidor | Comunicación mediante API y persistencia centralizada. |
| H04 | Acceso empresarial | Autenticación y autorización verificadas. |
| H05 | Inventario con movimientos | Existencias e históricos consistentes. |
| H06 | Abastecimiento integrado | Compras y proveedores relacionados con inventarios. |
| H07 | Producción integrada | Materiales, consumos y productos terminados relacionados. |
| H08 | Control empresarial avanzado | Trazabilidad, costos, reportes e indicadores. |
| H09 | Validación empresarial | Evaluación del producto mediante un entorno piloto controlado. |
| H10 | Operación multiempresa | Aislamiento y gestión de organizaciones verificados. |
| H11 | Preparación SaaS | Infraestructura, seguridad, soporte y modelo comercial evaluados. |
| H12 | Lanzamiento comercial | Disponibilidad para clientes bajo condiciones definidas y aprobadas. |

Los hitos deberán considerarse alcanzados únicamente cuando existan resultados comprobables.

La existencia de una funcionalidad implementada no implica automáticamente el cumplimiento de todos los criterios de un hito.

---

## 26. Validación del producto y etapas de madurez

El producto podrá atravesar diferentes niveles de madurez.

### 26.1. Prototipo

Permite explorar ideas, interfaces, tecnologías y posibles soluciones.

### 26.2. Primera versión funcional

Permite utilizar un conjunto inicial de funcionalidades y comprobar su comportamiento.

La versión v1.0.0 representa la base funcional actual.

### 26.3. Producto mínimo viable — MVP

Conjunto de capacidades suficientes para validar una propuesta de valor con usuarios reales dentro de un alcance definido.

La selección de las funcionalidades que conformarán el MVP empresarial deberá realizarse mediante análisis de necesidades.

No todos los módulos previstos serán necesariamente parte del MVP.

### 26.4. Producto piloto

Versión destinada a evaluar el funcionamiento del sistema en un entorno empresarial controlado.

El piloto deberá contar con:

- Alcance definido.
- Usuarios participantes.
- Datos apropiados.
- Controles de seguridad.
- Procedimientos de soporte.
- Criterios de evaluación.
- Mecanismos de retroalimentación.
- Condiciones de finalización.

### 26.5. Producto empresarial

Versión que dispone de capacidades funcionales y técnicas adecuadas para el alcance operativo aprobado.

### 26.6. Servicio SaaS

Producto ofrecido mediante una infraestructura operativa, con mecanismos de seguridad, administración, soporte y un modelo de servicio definido.

Los niveles anteriores representan referencias de madurez y deberán adaptarse a la evolución real del producto.

---

## 27. Validación empresarial y producto piloto

Antes de ampliar considerablemente las capacidades comerciales del producto, se contempla la posibilidad de realizar una validación con una pequeña o mediana empresa.

La selección de la organización participante deberá depender de su disponibilidad, autorización y compatibilidad con el alcance funcional del sistema.

### Objetivos de la validación

- Comprender procesos reales de inventario.
- Identificar necesidades no consideradas.
- Evaluar facilidad de utilización.
- Comprobar la utilidad de los módulos desarrollados.
- Identificar errores y oportunidades de mejora.
- Evaluar la calidad de los registros.
- Comprender las necesidades de soporte.
- Validar la propuesta de valor.

### Condiciones previas

No deberá utilizarse información empresarial real sin disponer de autorización y mecanismos adecuados de protección.

La realización de un piloto deberá estar condicionada a la seguridad, estabilidad y capacidad de recuperación del sistema.

Los resultados obtenidos podrán modificar las prioridades y objetivos del roadmap.

---

## 28. Indicadores de éxito

La evaluación del producto deberá considerar resultados funcionales, técnicos y empresariales.

### 28.1. Indicadores funcionales

- Funcionalidades prioritarias disponibles.
- Cumplimiento de criterios de aceptación.
- Capacidad de completar procesos.
- Consistencia de existencias.
- Trazabilidad de operaciones.
- Reducción de errores de registro.

### 28.2. Indicadores técnicos

- Cobertura documental de requisitos.
- Resultados de pruebas.
- Defectos identificados.
- Defectos críticos pendientes.
- Rendimiento.
- Disponibilidad.
- Frecuencia de fallos.
- Tiempo de recuperación.
- Seguridad.
- Mantenibilidad.

### 28.3. Indicadores de experiencia de usuario

- Facilidad para completar tareas.
- Tiempo necesario para realizar operaciones.
- Errores durante la utilización.
- Satisfacción de usuarios.
- Necesidades de asistencia.
- Accesibilidad.

### 28.4. Indicadores empresariales futuros

- Organizaciones activas.
- Usuarios activos.
- Utilización de funcionalidades.
- Retención de clientes.
- Conversión a planes de pago.
- Ingresos recurrentes.
- Costos de operación.
- Solicitudes de soporte.
- Sostenibilidad financiera.

Los indicadores deberán seleccionarse según la etapa de madurez del producto.

Las metas cuantitativas deberán definirse cuando existan condiciones y datos suficientes para establecer mediciones útiles.

---

## 29. Gestión de riesgos

| Riesgo | Impacto potencial | Estrategia de tratamiento |
|---|---|---|
| Crecimiento excesivo del alcance | Retrasos y pérdida de enfoque. | Priorizar capacidades y desarrollar incrementalmente. |
| Decisiones tecnológicas prematuras | Refactorizaciones costosas. | Evaluar alternativas antes de adoptar tecnologías. |
| Acoplamiento entre módulos | Dificultad de mantenimiento. | Definir responsabilidades, contratos y dependencias. |
| Inconsistencia de existencias | Información empresarial incorrecta. | Incorporar validaciones, transacciones y pruebas. |
| Pérdida de información | Interrupción de operaciones. | Diseñar respaldos y recuperación. |
| Vulnerabilidades de seguridad | Exposición de información. | Incorporar seguridad desde el diseño. |
| Aislamiento empresarial insuficiente | Acceso no autorizado a datos. | Diseñar y verificar controles multiempresa. |
| Deuda técnica acumulada | Reducción de mantenibilidad. | Planificar refactorización y revisión técnica. |
| Falta de validación empresarial | Producto poco útil para usuarios reales. | Incorporar investigación y retroalimentación. |
| Recursos limitados | Dificultad para completar iniciativas. | Ajustar alcance y prioridades. |
| Falta de coordinación del equipo | Conflictos y retrasos. | Establecer responsabilidades y flujos de trabajo. |
| Costos operativos elevados | Dificultad de sostenibilidad. | Evaluar infraestructura y modelo financiero. |
| Documentación desactualizada | Pérdida de conocimiento. | Actualizar los documentos afectados por los cambios. |

Los riesgos deberán revisarse conforme evolucione el proyecto.

---

## 30. Planificación de versiones

El producto utilizará versionado semántico como referencia para identificar sus entregas.

```text
MAJOR.MINOR.PATCH
```

| Componente | Propósito |
|---|---|
| MAJOR | Cambios incompatibles con el contrato público definido. |
| MINOR | Nuevas funcionalidades compatibles. |
| PATCH | Correcciones compatibles. |

### Referencias iniciales

| Versión | Propósito orientativo |
|---|---|
| v1.0.0 | Primera base funcional establecida. |
| v1.0.x | Correcciones compatibles del alcance actual. |
| v1.x.0 | Nuevas funcionalidades compatibles. |
| Versiones posteriores | Evolución determinada por el alcance y compatibilidad de los cambios. |

La asignación definitiva de versiones deberá realizarse durante la planificación de cada lanzamiento.

No se asignará automáticamente una versión MAJOR a cada módulo o etapa del roadmap.

La incorporación de backend, nuevos módulos o cambios arquitectónicos deberá evaluarse según su impacto sobre los contratos y comportamientos públicos del producto.

---

## 31. Planificación de lanzamientos

Cada lanzamiento deberá considerar:

- Objetivo de la versión.
- Alcance funcional.
- Requisitos seleccionados.
- Historias de usuario.
- Dependencias.
- Cambios técnicos.
- Riesgos.
- Casos de prueba.
- Documentación afectada.
- Criterios de aceptación.
- Condiciones de publicación.

Antes de publicar una versión deberán revisarse las condiciones de calidad aplicables.

Los cambios realmente incorporados deberán registrarse en el historial de cambios del proyecto.

La planificación de lanzamientos podrá modificarse según los resultados del desarrollo y las pruebas.

---

## 32. Relación con el backlog

El roadmap establece la dirección estratégica del producto.

El Product Backlog representa el conjunto organizado y priorizado del trabajo pendiente.

Las iniciativas del roadmap podrán convertirse progresivamente en:

```text
Iniciativa estratégica
        |
        v
Épica
        |
        v
Historia de usuario
        |
        v
Tarea de desarrollo
        |
        v
Implementación y pruebas
        |
        v
Entrega
```

No será necesario trasladar anticipadamente todas las funcionalidades futuras al tablero de trabajo.

El backlog deberá refinarse conforme se seleccionen iniciativas para su desarrollo.

Las tareas deberán mantener referencias hacia los requisitos y especificaciones correspondientes.

---

## 33. Relación con la gestión del proyecto

Las herramientas y documentos deberán mantener responsabilidades diferenciadas.

| Elemento | Responsabilidad |
|---|---|
| Visión y alcance | Definir el propósito y alcance del producto. |
| Roadmap | Establecer la dirección y evolución estratégica. |
| Requisitos | Especificar las necesidades y comportamientos. |
| Épicas e historias de usuario | Organizar capacidades y necesidades del usuario. |
| Matriz de trazabilidad | Relacionar los elementos de ingeniería. |
| Product Backlog | Organizar y priorizar el trabajo pendiente. |
| Trello | Gestionar tareas, responsables y seguimiento. |
| Figma | Diseñar y validar propuestas de interfaz. |
| Git | Mantener el historial del código. |
| GitHub | Gestionar el repositorio y la colaboración. |
| Plan de pruebas | Definir la estrategia de verificación. |
| CHANGELOG | Registrar los cambios incorporados. |

La información deberá conservarse en su ubicación correspondiente, evitando duplicaciones innecesarias.

---

## 34. Organización del desarrollo

La evolución del producto podrá realizarse inicialmente de manera individual y posteriormente mediante colaboración.

Las áreas de responsabilidad podrán comprender:

- Gestión del producto.
- Coordinación técnica.
- Desarrollo frontend.
- Desarrollo backend.
- Bases de datos.
- Diseño UX/UI.
- Pruebas de software.
- DevOps.
- Documentación.
- Soporte.

La asignación de responsabilidades deberá adaptarse a los participantes y recursos disponibles.

Las decisiones relevantes relacionadas con arquitectura, funcionalidades, seguridad y evolución del producto deberán evaluarse antes de su incorporación.

Los acuerdos de colaboración, propiedad intelectual, permisos y condiciones de participación deberán establecerse separadamente del roadmap.

---

## 35. Seguimiento de iniciativas

Las iniciativas podrán utilizar los siguientes estados:

| Estado | Descripción |
|---|---|
| Propuesta | Capacidad identificada para evaluación futura. |
| Planificada | Iniciativa incorporada a la hoja de ruta. |
| En refinamiento | Especificaciones y dependencias en definición. |
| En desarrollo | Implementación iniciada. |
| En validación | Resultados en proceso de verificación. |
| Completada | Criterios establecidos satisfechos. |
| Bloqueada | Existen impedimentos que dificultan su avance. |
| Pospuesta | Su ejecución ha sido trasladada a otro horizonte. |
| Descartada | Se ha decidido no continuar con la iniciativa. |

El estado estratégico de una iniciativa deberá diferenciarse del estado individual de sus requisitos y tareas.

Los estados operativos detallados deberán mantenerse en las herramientas de gestión correspondientes.

---

## 36. Revisión y actualización del roadmap

El roadmap constituye un documento vivo.

Deberá revisarse cuando se produzcan acontecimientos relevantes como:

- Finalización de una versión.
- Cumplimiento de un hito.
- Incorporación de nuevas necesidades.
- Cambios arquitectónicos importantes.
- Resultados de pruebas.
- Retroalimentación de usuarios.
- Cambios en las prioridades.
- Incorporación de colaboradores.
- Identificación de riesgos.
- Cambios en la disponibilidad de recursos.
- Validaciones empresariales.
- Cambios en la estrategia comercial.

### Criterios de actualización

- Mantener la coherencia con la visión del producto.
- Revisar prioridades y dependencias.
- Evitar compromisos de fechas sin fundamentos suficientes.
- Diferenciar propuestas de funcionalidades implementadas.
- Registrar cambios estratégicos relevantes.
- Evitar aumentar innecesariamente el alcance.
- Actualizar únicamente las relaciones y documentos afectados.
- Mantener el historial de cambios mediante control de versiones.

No será necesario modificar el roadmap por cada tarea, corrección menor o cambio interno que no afecte la dirección estratégica del producto.

---

## 37. Fuera del alcance estratégico inicial

Las siguientes capacidades no constituyen objetivos obligatorios del producto en sus etapas iniciales:

- Contabilidad empresarial completa.
- Gestión integral de nómina.
- CRM comercial completo.
- Comercio electrónico.
- Gestión integral de recursos humanos.
- Sistemas de transporte y distribución avanzados.
- Aplicaciones móviles nativas.
- Automatización industrial directa.
- Inteligencia artificial aplicada a decisiones empresariales.
- Integraciones complejas sin necesidades previamente identificadas.

Estas capacidades podrán evaluarse en el futuro si existe una justificación funcional, técnica y empresarial.

El crecimiento del producto deberá conservar su enfoque principal en la gestión de inventarios y operaciones relacionadas.

---

## 38. Documentación relacionada

- [README principal](./README.md)
- [Documentación del proyecto](./docs/README.md)
- [Visión y alcance](./docs/01-vision-alcance/vision-y-alcance.md)
- [Requisitos funcionales](./docs/02-requisitos/requisitos-funcionales.md)
- [Requisitos no funcionales](./docs/02-requisitos/requisitos-no-funcionales.md)
- [Reglas de negocio](./docs/02-requisitos/reglas-de-negocio.md)
- [Matriz de trazabilidad](./docs/02-requisitos/matriz-trazabilidad.md)
- [Casos de uso](./docs/03-casos-de-uso/casos-de-uso.md)
- [Historias de usuario](./docs/04-historias-de-usuario/historias-de-usuario.md)
- [Diseño y arquitectura](./docs/05-diseno/diseno.md)
- [Modelo de datos](./docs/06-modelo-datos/modelo-datos.md)
- [Pruebas de software](./docs/07-pruebas/README.md)
- [Manuales](./docs/08-manuales/README.md)

---

## 39. Declaración final

El Gestor de Inventarios se concibe como un producto de evolución progresiva, orientado inicialmente al aprendizaje y posteriormente a la resolución de necesidades empresariales reales.

Su crecimiento deberá fundamentarse en decisiones técnicas justificadas, validación continua, calidad del software, conocimiento del dominio y comprensión de las necesidades de los usuarios.

El objetivo no consiste únicamente en incorporar nuevas funcionalidades, sino en construir una solución útil, confiable, mantenible y capaz de evolucionar de manera sostenible.

La hoja de ruta establece una dirección estratégica, pero deberá conservar la flexibilidad necesaria para adaptarse al aprendizaje, los recursos disponibles y las oportunidades identificadas durante el desarrollo.

---

**Gestor de Inventarios — Hoja de ruta estratégica del producto**
