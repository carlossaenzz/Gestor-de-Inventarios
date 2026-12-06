# Visión y alcance — Gestor de Inventarios

## 1. Nombre del proyecto

**Gestor de Inventarios — Sistema Web de Gestión y Control de Inventarios**

## 2. Descripción del proyecto

El Gestor de Inventarios es una aplicación web orientada a la gestión y el control de productos y existencias en pequeñas y medianas empresas.

El sistema permite registrar, consultar, actualizar y eliminar productos mediante operaciones CRUD, facilitando la organización de la información y la identificación de productos con niveles bajos de stock.

La primera versión funcional está desarrollada con HTML, CSS y JavaScript Vanilla, utilizando `localStorage` como mecanismo de persistencia de datos del lado del cliente.

El proyecto contempla una evolución progresiva hacia una solución de gestión empresarial, incorporando nuevas funcionalidades, servicios backend, bases de datos y tecnologías cloud conforme evolucionen las necesidades del producto.

## 3. Problema identificado

Muchos pequeños negocios realizan el control de sus productos mediante cuadernos, registros manuales, hojas de cálculo o herramientas poco integradas.

Este tipo de gestión puede generar problemas como:

- Errores en el registro de productos.
- Dificultad para encontrar información rápidamente.
- Información duplicada.
- Desconocimiento de las cantidades disponibles.
- Falta de control sobre productos con bajo stock.
- Pérdida o desorganización de información.
- Procesos lentos de actualización del inventario.
- Dificultad para realizar seguimiento de los movimientos.
- Limitaciones para obtener información que facilite la toma de decisiones.

El proyecto busca proporcionar una solución digital accesible que contribuya a mejorar la organización, consulta y control de la información del inventario.

## 4. Justificación

La implementación de un sistema web de inventarios permite organizar la información de los productos y reducir algunos de los problemas asociados con los registros manuales.

El Gestor de Inventarios busca establecer una base tecnológica que facilite la gestión de existencias y pueda adaptarse progresivamente a diferentes necesidades empresariales.

Además de su propósito funcional, el proyecto constituye una iniciativa de aprendizaje y desarrollo profesional orientada a la aplicación práctica de conocimientos de programación, ingeniería de software, arquitectura, bases de datos, seguridad y tecnologías cloud.

Su desarrollo se realizará de manera progresiva, priorizando la calidad, el mantenimiento y la incorporación de funcionalidades que aporten valor al producto.

## 5. Objetivo general

Desarrollar y evolucionar una aplicación web que facilite la gestión y el control de inventarios en pequeñas y medianas empresas, permitiendo organizar productos, consultar existencias y mejorar el control de sus operaciones mediante soluciones tecnológicas accesibles.

### Visión del producto

Evolucionar hacia una plataforma web modular, segura y escalable, especializada en la gestión de inventarios y operaciones empresariales de pequeñas y medianas empresas comerciales y productivas.

La plataforma contempla la incorporación progresiva de capacidades relacionadas con:

- Gestión avanzada de productos e inventarios.
- Movimientos de entrada, salida y ajustes de existencias.
- Proveedores, compras y abastecimiento.
- Materias primas e insumos.
- Productos terminados.
- Procesos y órdenes de producción.
- Almacenes, bodegas y ubicaciones.
- Lotes, vencimientos y trazabilidad.
- Costos, valoración e historial de precios.
- Reportes, estadísticas e indicadores empresariales.
- Gestión de usuarios, roles y permisos.
- Alertas, notificaciones y auditoría.
- Integraciones con servicios y sistemas externos.
- Gestión de múltiples organizaciones.

A largo plazo, se contempla la posibilidad de ofrecer el producto mediante un modelo de software como servicio (SaaS), con infraestructura cloud, arquitectura multiempresa, planes gratuitos, suscripciones y funcionalidades comerciales.

La evolución del producto estará condicionada por las necesidades empresariales identificadas, la viabilidad técnica y económica, los recursos disponibles y la validación con usuarios reales.

Las capacidades funcionales actuales y futuras se encuentran documentadas en la [especificación de requisitos funcionales](../02-requisitos/requisitos-funcionales.md).

## 6. Objetivos específicos

### Objetivos funcionales

- Facilitar el registro y acceso de usuarios al sistema.
- Proporcionar un panel de administración del inventario.
- Permitir el registro, consulta, actualización y eliminación de productos.
- Facilitar la búsqueda y clasificación de productos.
- Controlar las cantidades disponibles.
- Identificar productos con niveles bajos de stock.
- Proporcionar información relevante para el seguimiento del inventario.
- Mantener una interfaz sencilla, accesible y fácil de utilizar.
- Incorporar progresivamente funcionalidades que respondan a necesidades empresariales.

### Objetivos técnicos

El proyecto también tiene como objetivo aplicar y fortalecer conocimientos relacionados con:

- Desarrollo web con HTML, CSS y JavaScript.
- HTML semántico y diseño responsive.
- Metodología BEM para CSS.
- Manipulación del DOM.
- Persistencia de datos con `localStorage`.
- Operaciones CRUD.
- Validación de datos y gestión de sesiones.
- Organización del código y separación de responsabilidades.
- Git y GitHub.
- Versionado semántico (SemVer).
- Integración y despliegue continuo (CI/CD).
- Documentación técnica y fundamentos de ingeniería de software.

### Objetivos técnicos a futuro

- Diseño e implementación de servicios backend.
- Desarrollo y consumo de API REST.
- Modelado y gestión de bases de datos.
- Autenticación y autorización del lado del servidor.
- Pruebas automatizadas de software.
- Arquitecturas de aplicaciones web.
- Seguridad y protección de datos.
- Integración de servicios y sistemas.
- Despliegue y mantenimiento de aplicaciones cloud.
- Desarrollo colaborativo y revisión de código.
- Diseño de arquitecturas multiempresa.

### Objetivos de desarrollo profesional

- Aplicar buenas prácticas de ingeniería de software durante todo el ciclo de vida del producto.
- Adquirir experiencia en el desarrollo y mantenimiento de aplicaciones empresariales.
- Fortalecer conocimientos de desarrollo frontend, backend, bases de datos y tecnologías cloud.
- Aplicar metodologías de planificación y gestión de proyectos de software.
- Promover el desarrollo colaborativo y la transferencia de conocimiento.
- Establecer estándares técnicos y convenciones de desarrollo.
- Fortalecer competencias de liderazgo, coordinación y comunicación técnica.
- Desarrollar un producto que contribuya al portafolio profesional de sus participantes.
- Evaluar oportunidades de innovación y comercialización del software.

## 7. Usuarios del sistema

### Usuario administrador del inventario

Representa al usuario encargado de gestionar los productos y consultar la información del inventario.

Las funcionalidades contempladas para este perfil incluyen:

- Registro de cuenta.
- Inicio y cierre de sesión.
- Registro de productos.
- Consulta de productos.
- Edición de productos.
- Eliminación de productos.
- Consulta de cantidades disponibles.
- Visualización de alertas de stock bajo.
- Búsqueda y clasificación de productos.

### Empleado

Perfil previsto para futuras versiones del sistema.

Podrá consultar información y realizar determinadas operaciones según los roles y permisos que se establezcan.

> Actualmente el sistema no implementa una diferenciación efectiva de roles y permisos. El perfil administrador representa el flujo funcional principal de la aplicación.

## 8. Alcance de la versión v1.0.0

La primera versión funcional del sistema contempla:

### Página de inicio

- Presentación del producto.
- Descripción de sus beneficios.
- Acceso al inicio de sesión.
- Acceso al registro de usuarios.

### Autenticación

- Registro de usuarios.
- Inicio y cierre de sesión.
- Detección de correos electrónicos y nombres de usuario duplicados.
- Validación de credenciales.
- Gestión de sesiones del lado del cliente.
- Control de acceso al dashboard del lado del cliente.

### Gestión de inventarios

- Dashboard o panel de administración.
- Registro de productos.
- Listado y consulta de productos.
- Edición de productos.
- Eliminación de productos.
- Control de cantidades disponibles.
- Definición de stock mínimo.
- Alertas de stock bajo.
- Validaciones básicas de formularios.

### Características técnicas

- Persistencia de información mediante `localStorage`.
- Organización del código por responsabilidades.
- Control de versiones mediante Git y GitHub.
- Integración continua mediante GitHub Actions.
- Publicación mediante GitHub Pages.

### Funcionalidades pendientes de consolidación

El alcance anterior describe las funcionalidades previstas. Actualmente, la tabla identifica el stock bajo, pero el listado y los contadores de alertas muestran contenido fijo. El registro y la edición no comprueban códigos duplicados, y la redirección sin sesión apunta a un archivo inexistente. Estas limitaciones están pendientes de corrección; no cambian el alcance definido.

- Indicadores del dashboard.
- Buscador de productos.
- Filtros por categorías.
- Visualización del nombre del usuario activo.
- Visualización de fecha y hora.
- Navegación activa dinámica.

## 9. Fuera del alcance de la versión v1.0.0

Las siguientes funcionalidades no forman parte del alcance actual:

- Backend y API REST.
- Base de datos centralizada.
- Autenticación del lado del servidor.
- Gestión avanzada de usuarios, roles y permisos.
- Sincronización entre dispositivos.
- Gestión de movimientos de inventario.
- Historial de operaciones y auditoría.
- Gestión de proveedores y compras.
- Gestión de materias primas.
- Gestión de producción.
- Gestión de múltiples almacenes.
- Reportes avanzados.
- Soporte multiempresa.
- Suscripciones y servicios de pago.
- Facturación.
- Gestión de ventas y clientes.
- Aplicación móvil nativa.

Estas funcionalidades podrán evaluarse y priorizarse durante la evolución del producto.

## 10. Tecnologías actuales

| Tecnología | Propósito |
|---|---|
| HTML5 | Estructura semántica de las interfaces |
| CSS3 | Diseño y presentación visual |
| JavaScript Vanilla | Lógica de aplicación |
| localStorage | Persistencia local de datos |
| Boxicons | Iconografía |
| Git | Control de versiones |
| GitHub | Gestión del repositorio |
| GitHub Actions | Integración y despliegue continuo |
| GitHub Pages | Publicación de la aplicación |

Las convenciones de desarrollo, herramientas y estándares de código se documentan en el manual técnico del proyecto.

### Tecnologías por evaluar

Para futuras etapas se contempla evaluar tecnologías relacionadas con:

- Node.js y Express.
- PostgreSQL o MongoDB.
- Postman.
- OpenAPI.
- Docker.
- Herramientas de pruebas automatizadas.
- Plataformas de infraestructura cloud.

La selección definitiva dependerá de los requisitos y las necesidades arquitectónicas del sistema.

## 11. Restricciones actuales

La versión v1.0.0 presenta las siguientes restricciones:

- Los datos se almacenan en el navegador mediante `localStorage`.
- La información no se sincroniza entre dispositivos.
- El sistema no dispone de un servidor backend.
- No existe una base de datos centralizada.
- La autenticación tiene un propósito demostrativo.
- No existen mecanismos de autorización del lado del servidor.
- No dispone de mecanismos automatizados de respaldo y recuperación.
- No está preparado para almacenar información sensible ni operar en entornos empresariales de producción.

Estas restricciones serán evaluadas conforme evolucione la arquitectura del sistema.

## 12. Evolución futura

El Gestor de Inventarios evolucionará de manera progresiva mediante diferentes etapas de desarrollo.

### Etapa 1 — Consolidación funcional

Mejoras del frontend, indicadores, búsqueda, filtros, validaciones y experiencia de usuario.

### Etapa 2 — Arquitectura cliente-servidor

Incorporación de backend, API REST, base de datos centralizada, autenticación segura y despliegue cloud.

### Etapa 3 — Gestión avanzada de inventarios

Incorporación de movimientos, historial de operaciones, proveedores, compras, roles, permisos y reportes.

### Etapa 4 — Validación empresarial

Evaluación del sistema mediante pruebas piloto, retroalimentación de usuarios y validación de necesidades reales.

### Etapa 5 — Ampliación de capacidades empresariales

Evaluación de módulos de materias primas, productos terminados, producción, almacenes y trazabilidad.

### Etapa 6 — Evolución hacia SaaS

Evaluación de una arquitectura multiempresa, servicios cloud, gestión de suscripciones y funcionalidades comerciales.

La evolución del producto estará determinada por los requisitos, las necesidades identificadas, la viabilidad técnica y los resultados obtenidos durante su desarrollo.

Las versiones del software se gestionarán mediante versionado semántico (SemVer).

### Criterios de evolución del producto

La evolución del Gestor de Inventarios se realizará mediante un proceso incremental e iterativo, priorizando la estabilidad, calidad y utilidad de las funcionalidades desarrolladas.

La incorporación de nuevos módulos deberá considerar:

- Necesidades reales de los usuarios.
- Valor funcional y empresarial.
- Dependencias entre módulos.
- Viabilidad técnica y económica.
- Seguridad e integridad de la información.
- Mantenibilidad y escalabilidad de la arquitectura.
- Recursos y capacidades disponibles.
- Propuestas de mejora de los colaboradores.

Los requisitos preliminares serán especificados detalladamente antes de su implementación.

La planificación estratégica del producto, las etapas de desarrollo, las prioridades y los objetivos de evolución se establecerán en el roadmap del proyecto.

La visión del producto podrá actualizarse conforme se adquieran nuevos conocimientos, se identifiquen oportunidades de mejora y se validen nuevas necesidades empresariales.

---

## Estado actual

**Versión:** v1.0.0

**Estado:** Funcional — En desarrollo activo.

El proyecto cuenta con una primera versión funcional basada en una arquitectura del lado del cliente, operaciones CRUD, autenticación demostrativa, persistencia local y publicación mediante GitHub Pages.

Actualmente se encuentra en una etapa de consolidación funcional, actualización de la documentación y planificación de futuras mejoras.

Las siguientes etapas estarán orientadas a fortalecer las funcionalidades existentes y establecer las bases para una futura arquitectura cliente-servidor.