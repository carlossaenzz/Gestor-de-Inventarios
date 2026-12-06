# Historial de cambios — Gestor de Inventarios

En este documento se registran los cambios relevantes realizados durante el desarrollo, mantenimiento y evolución del Gestor de Inventarios.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto adopta los principios del [Versionado Semántico](https://semver.org/lang/es/).

Los cambios se organizan cronológicamente, presentando primero las versiones más recientes.

## [Sin publicar]

### Añadido

- Documentación de estándares y convenciones del proyecto.
- Guía de contribución para el desarrollo colaborativo.
- Historial de cambios del proyecto.

### Cambiado

- Reorganización y ampliación de la documentación funcional y técnica.
- Corrección de enlaces, referencias y descripciones del funcionamiento, la persistencia y los procesos de CI/CD para reflejar el código actual, sin cambios funcionales.

## [1.0.0]

Primera versión funcional del Gestor de Inventarios.

### Añadido

- Página de inicio y presentación del sistema.
- Registro de usuarios.
- Inicio y cierre de sesión.
- Gestión local de sesiones.
- Comprobación demostrativa de sesión local al cargar el dashboard; la redirección sin sesión contiene una ruta incorrecta pendiente de corrección.
- Dashboard de gestión de inventarios.
- Registro de productos.
- Consulta de productos.
- Actualización de productos.
- Eliminación de productos.
- Campo visual de búsqueda de productos; la búsqueda funcional permanece pendiente.
- Tarjetas de resumen del inventario; el cálculo y la actualización de indicadores permanecen pendientes.
- Identificación textual de productos con existencias bajas en la tabla; el panel y contador de alertas permanecen pendientes.
- Persistencia de información mediante localStorage.
- Interfaz desarrollada con HTML, CSS y JavaScript.
