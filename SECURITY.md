# Política de seguridad — Gestor de Inventarios

## 1. Introducción

El Gestor de Inventarios reconoce la seguridad como un componente fundamental para el desarrollo, mantenimiento y evolución del sistema.

La presente política establece los criterios para la comunicación responsable, evaluación y gestión de vulnerabilidades de seguridad identificadas en el proyecto.

## 2. Alcance

Esta política será aplicable a las vulnerabilidades relacionadas con:

- Código fuente.
- Autenticación y autorización.
- Tratamiento y almacenamiento de información.
- Dependencias y componentes externos.
- Configuraciones del sistema.
- Servicios e interfaces de programación.
- Infraestructura asociada al proyecto.

Su aplicación deberá considerar la arquitectura vigente y las funcionalidades implementadas.

## 3. Versiones compatibles

La gestión de vulnerabilidades se priorizará sobre la versión estable más reciente del Gestor de Inventarios.

El mantenimiento de versiones anteriores se evaluará considerando la gravedad de la vulnerabilidad, su impacto y los recursos disponibles.

## 4. Comunicación de vulnerabilidades

Las vulnerabilidades deberán comunicarse de manera responsable mediante los canales privados habilitados por los responsables del proyecto.

Se deberá evitar la publicación de detalles sensibles mediante Issues públicos, Pull Requests, comentarios u otros mecanismos de acceso público mientras la vulnerabilidad no haya sido evaluada y gestionada.

Cuando se encuentre habilitada, podrá utilizarse la funcionalidad de notificación privada de vulnerabilidades proporcionada por GitHub.

La comunicación deberá incluir, cuando corresponda:

- Descripción de la vulnerabilidad.
- Versión o componente afectado.
- Condiciones necesarias para reproducir el problema.
- Impacto potencial.
- Evidencias relevantes.
- Posibles medidas de mitigación.

No deberán incluirse credenciales reales, información personal innecesaria ni datos empresariales confidenciales.

## 5. Gestión de vulnerabilidades

Las vulnerabilidades comunicadas serán evaluadas considerando su naturaleza, gravedad e impacto sobre el sistema.

El proceso de gestión podrá comprender:

1. Recepción y revisión del reporte.
2. Verificación de la vulnerabilidad.
3. Evaluación del riesgo.
4. Identificación de los componentes afectados.
5. Definición e implementación de medidas correctivas.
6. Validación de las correcciones.
7. Comunicación y documentación de los resultados.

Los tiempos de respuesta y resolución dependerán de la complejidad del problema, su impacto y los recursos disponibles.

## 6. Divulgación responsable

Las actividades de identificación y verificación de vulnerabilidades deberán realizarse exclusivamente sobre recursos y entornos debidamente autorizados.

Se deberá evitar cualquier actividad que pueda comprometer la disponibilidad del sistema, alterar información, acceder a datos sin autorización o afectar a terceros.

La divulgación pública de vulnerabilidades deberá realizarse de manera responsable y coordinada, considerando los riesgos asociados y la disponibilidad de medidas correctivas.

## 7. Estado actual del sistema

La implementación actual del Gestor de Inventarios corresponde a una aplicación frontend con persistencia local mediante localStorage.

Los mecanismos actuales de autenticación y gestión de sesiones tienen un propósito demostrativo y no constituyen una solución de seguridad adecuada para entornos empresariales de producción.

Por lo tanto, no se recomienda utilizar la versión actual para almacenar credenciales reales, información confidencial o datos empresariales críticos.

## 8. Documentación de referencia

Los lineamientos técnicos relacionados con el desarrollo seguro se encuentran establecidos en:

- [Seguridad y buenas prácticas](docs/09-estandares-y-convenciones/seguridad-y-buenas-practicas.md).
- [Guía de contribución](CONTRIBUTING.md).

## 9. Mantenimiento de la política

La presente política podrá actualizarse conforme evolucionen la arquitectura, las funcionalidades, la infraestructura y las necesidades de seguridad del Gestor de Inventarios.