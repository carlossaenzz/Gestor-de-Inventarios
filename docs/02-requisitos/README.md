# Ingeniería de requisitos — Gestor de Inventarios

## 1. Introducción

Este directorio contiene la documentación relacionada con la ingeniería de requisitos del Gestor de Inventarios.

Su propósito es establecer una base organizada para la identificación, análisis, especificación, validación, gestión y evolución de los requisitos del software durante todo el ciclo de vida del producto.

La documentación contempla tanto las funcionalidades actuales como las capacidades previstas para su evolución hacia una plataforma de gestión de inventarios y operaciones empresariales, con posibilidad de ofrecerse mediante un modelo SaaS.

Esta sección constituye una referencia para el desarrollo individual y colaborativo del proyecto.

## 2. Objetivos

- Identificar y documentar las necesidades del producto.
- Definir los comportamientos esperados del sistema.
- Establecer características de calidad y restricciones.
- Documentar las reglas de negocio.
- Facilitar la planificación del desarrollo.
- Mantener la trazabilidad de los requisitos.
- Facilitar la toma de decisiones técnicas.
- Controlar la evolución del alcance.
- Establecer criterios para la verificación y validación del software.
- Facilitar la incorporación de nuevos colaboradores.
- Mantener la coherencia entre documentación, implementación y pruebas.

## 3. Organización de la documentación

| Documento o directorio | Responsabilidad |
|---|---|
| [Requisitos funcionales](./requisitos-funcionales.md) | Catálogo de funcionalidades actuales y futuras del sistema. |
| [Requisitos no funcionales](./requisitos-no-funcionales.md) | Características de calidad, condiciones y restricciones. |
| [Reglas de negocio](./reglas-de-negocio.md) | Condiciones y políticas aplicables a los procesos empresariales. |
| Matriz de trazabilidad | Relaciones entre requisitos y elementos del ciclo de vida del software. |
| `modulos/` | Especificaciones funcionales detalladas por módulo. |
| `calidad/` | Especificaciones detalladas por categoría de calidad. |

Los documentos y directorios adicionales se incorporarán progresivamente conforme aumenten las necesidades de especificación del producto.

## 4. Estructura documental prevista

La organización de los requisitos podrá evolucionar hacia la siguiente estructura:

```text
02-requisitos/
├── README.md
├── requisitos-funcionales.md
├── requisitos-no-funcionales.md
├── reglas-de-negocio.md
├── matriz-trazabilidad.md
│
├── modulos/
│   ├── 01-acceso-publico.md
│   ├── 02-autenticacion.md
│   ├── 03-dashboard.md
│   ├── 04-inventarios.md
│   ├── 05-movimientos.md
│   ├── 06-productos-avanzados.md
│   ├── 07-proveedores.md
│   ├── 08-compras.md
│   ├── 09-materias-primas.md
│   ├── 10-productos-terminados.md
│   ├── 11-produccion.md
│   ├── 12-almacenes.md
│   ├── 13-lotes-trazabilidad.md
│   ├── 14-costos-precios.md
│   ├── 15-reportes.md
│   ├── 16-usuarios-permisos.md
│   ├── 17-notificaciones.md
│   ├── 18-auditoria.md
│   ├── 19-integraciones.md
│   ├── 20-multiempresa.md
│   ├── 21-suscripciones.md
│   ├── 22-soporte.md
│   └── 23-experiencia-usuario.md
│
└── calidad/
    ├── seguridad.md
    ├── rendimiento.md
    ├── accesibilidad.md
    ├── disponibilidad.md
    ├── integridad-datos.md
    ├── escalabilidad.md
    ├── privacidad.md
    ├── observabilidad.md
    └── calidad-desarrollo.md
```

Esta estructura representa una propuesta de evolución documental. No implica que todos los archivos o módulos deban desarrollarse simultáneamente.

## 5. Clasificación e identificación

Los elementos de ingeniería de requisitos deberán utilizar identificadores únicos.

| Prefijo | Elemento | Ejemplo |
|---|---|---|
| RF | Requisito funcional | RF-01 |
| RNF | Requisito no funcional | RNF-01 |
| RN | Regla de negocio | RN-01 |
| HU | Historia de usuario | HU-01 |
| CU | Caso de uso | CU-01 |
| CP | Caso de prueba | CP-01 |

Los identificadores deberán conservarse durante la evolución del producto para mantener la trazabilidad documental.

Los requisitos nuevos deberán recibir identificadores únicos y no deberán reutilizarse identificadores correspondientes a requisitos descartados.

Las convenciones de los documentos relacionados deberán mantenerse coherentes con esta clasificación.

## 6. Ciclo de vida de los requisitos

La gestión de requisitos se realizará mediante las siguientes actividades:

1. Identificación de necesidades.
2. Registro preliminar.
3. Análisis del requisito.
4. Evaluación de viabilidad.
5. Definición de prioridades y dependencias.
6. Especificación detallada.
7. Validación y aprobación.
8. Planificación del desarrollo.
9. Diseño de la solución.
10. Implementación.
11. Verificación mediante pruebas.
12. Integración y publicación.
13. Seguimiento y mantenimiento.

Estas actividades podrán realizarse de manera iterativa según las necesidades del proyecto.

### 6.1. Identificación

Las necesidades podrán identificarse mediante:

- Observación de procesos empresariales.
- Investigación de soluciones existentes.
- Entrevistas con usuarios.
- Retroalimentación de usuarios.
- Análisis de problemas operativos.
- Propuestas de colaboradores.
- Evaluaciones técnicas.
- Oportunidades de mejora.

### 6.2. Análisis y especificación

Los requisitos deberán analizarse considerando:

- Problema que pretenden resolver.
- Usuarios y procesos involucrados.
- Valor funcional y empresarial.
- Dependencias.
- Reglas de negocio.
- Restricciones técnicas.
- Riesgos.
- Criterios de aceptación.
- Viabilidad técnica y económica.

### 6.3. Planificación

Los requisitos seleccionados deberán relacionarse con las etapas de desarrollo establecidas en el roadmap del producto.

Las tareas necesarias para su implementación podrán gestionarse mediante herramientas como Trello, GitHub Issues o GitHub Projects.

### 6.4. Verificación y validación

Los requisitos deberán evaluarse mediante pruebas, revisiones y evidencias apropiadas.

La implementación de una funcionalidad no garantiza por sí sola el cumplimiento de todos sus criterios de aceptación.

## 7. Estrategia de documentación modular

La documentación se organizará progresivamente mediante especificaciones independientes por módulos funcionales y categorías de calidad.

Los documentos generales mantendrán el catálogo de requisitos, mientras que las especificaciones detalladas podrán trasladarse a archivos independientes cuando su volumen o complejidad lo justifique.

### 7.1. Especificaciones funcionales

El directorio `modulos/` podrá contener:

- Objetivos y alcance del módulo.
- Actores involucrados.
- Requisitos funcionales detallados.
- Dependencias funcionales.
- Datos requeridos.
- Reglas de negocio.
- Criterios de aceptación.
- Referencias a requisitos no funcionales.
- Referencias a historias de usuario y casos de uso.
- Referencias a casos de prueba.

### 7.2. Especificaciones de calidad

El directorio `calidad/` podrá contener:

- Objetivos de calidad.
- Requisitos no funcionales detallados.
- Alcance de aplicación.
- Métricas e indicadores.
- Condiciones de evaluación.
- Restricciones.
- Criterios de aceptación.
- Métodos de verificación.
- Referencias a decisiones arquitectónicas.

### 7.3. Criterios de mantenimiento

- Evitar la duplicación innecesaria de información.
- Mantener una fuente de referencia para cada especificación.
- Conservar los identificadores existentes.
- Utilizar enlaces relativos entre documentos.
- Mantener actualizado el catálogo general.
- Crear especificaciones detalladas antes de implementar los requisitos seleccionados.
- Actualizar las referencias cuando se reorganice la documentación.

## 8. Gestión de reglas de negocio

Las reglas de negocio establecen condiciones, políticas y restricciones relacionadas con el funcionamiento de los procesos empresariales.

Estas reglas deberán mantenerse independientes de las tecnologías utilizadas para su implementación, cuando corresponda.

Una regla de negocio podrá aplicarse a diferentes requisitos funcionales y módulos del sistema.

Su documentación deberá permitir identificar:

- Identificador.
- Nombre.
- Descripción.
- Justificación.
- Módulos afectados.
- Requisitos relacionados.
- Excepciones.
- Estado de definición.

Las reglas deberán validarse antes de incorporarse a los procesos empresariales correspondientes.

## 9. Trazabilidad de requisitos

La trazabilidad permite establecer relaciones entre los requisitos y los demás elementos del ciclo de vida del software.

Podrán establecerse relaciones entre:

- Necesidades empresariales.
- Requisitos funcionales.
- Requisitos no funcionales.
- Reglas de negocio.
- Historias de usuario.
- Casos de uso.
- Componentes de software.
- Casos de prueba.
- Tareas de desarrollo.
- Pull requests.
- Versiones del producto.

La matriz de trazabilidad deberá mantenerse actualizada conforme se incorporen o modifiquen funcionalidades.

Su propósito será facilitar el análisis de impacto, la verificación del cumplimiento y el seguimiento de las necesidades del producto.

## 10. Gestión de cambios

Los requisitos podrán modificarse como resultado de:

- Nuevas necesidades empresariales.
- Retroalimentación de usuarios.
- Propuestas de colaboradores.
- Restricciones técnicas.
- Cambios arquitectónicos.
- Resultados de pruebas.
- Evaluaciones de seguridad.
- Cambios en la planificación del producto.

Antes de aprobar un cambio relevante deberán evaluarse:

- Justificación del cambio.
- Impacto funcional.
- Impacto técnico.
- Impacto sobre otros requisitos.
- Impacto sobre el modelo de datos.
- Impacto sobre las pruebas.
- Prioridad.
- Recursos necesarios.
- Riesgos asociados.

Los cambios aprobados deberán registrarse mediante el sistema de control de versiones y actualizarse en los documentos correspondientes.

## 11. Desarrollo colaborativo

Los participantes del proyecto deberán utilizar la documentación de requisitos como referencia para comprender el comportamiento esperado del software.

Las propuestas de nuevas funcionalidades deberán analizarse antes de incorporarse al alcance de desarrollo.

Cada colaborador deberá mantener actualizada la documentación relacionada con las funcionalidades en las que participe.

Las modificaciones relevantes deberán revisarse siguiendo el flujo de trabajo establecido para el proyecto.

Las responsabilidades, permisos y procedimientos específicos de contribución se definirán en las normas de colaboración.

## 12. Principios de gestión de requisitos

- Priorizar las necesidades reales del producto.
- Mantener requisitos claros y comprensibles.
- Evitar ambigüedades.
- Establecer criterios verificables.
- Diferenciar funcionalidades actuales y propuestas.
- Mantener un alcance controlado.
- Evitar complejidad innecesaria.
- Conservar la trazabilidad.
- Mantener la documentación actualizada.
- Favorecer la mejora continua.
- Evaluar las propuestas antes de comprometer su implementación.

La documentación deberá evolucionar junto con el software y adaptarse a las necesidades del proyecto.

## 13. Documentos relacionados

- [Visión y alcance](../01-vision-alcance/vision-y-alcance.md)
- [Requisitos funcionales](./requisitos-funcionales.md)
- [Requisitos no funcionales](./requisitos-no-funcionales.md)
- [Casos de uso](../03-casos-de-uso/casos-de-uso.md)
- [Historias de usuario](../04-historias-de-usuario/historias-de-usuario.md)
- [Diseño del sistema](../05-diseno/diseno.md)
- [Modelo de datos](../06-modelo-datos/modelo-datos.md)
- [Plan de pruebas](../07-pruebas/plan-pruebas.md)
- [Manual técnico](../08-manuales/manual-tecnico.md)
- [Índice general de documentación](../README.md)

---

**Gestor de Inventarios — Gestión e ingeniería de requisitos**
