
# Manuales — Gestor de Inventarios

## 1. Introducción

Este directorio contiene la documentación destinada a explicar la utilización, funcionamiento técnico, configuración, ejecución y mantenimiento del Gestor de Inventarios.

Los manuales están dirigidos tanto a los usuarios de la aplicación como a los desarrolladores y futuros colaboradores del proyecto.

Su contenido deberá evolucionar conforme se incorporen nuevas funcionalidades, módulos, tecnologías y componentes.

---

## 2. Objetivos

- Facilitar la utilización de la aplicación.
- Facilitar la comprensión técnica del sistema.
- Orientar la incorporación de nuevos colaboradores.
- Documentar los procedimientos de configuración y ejecución.
- Facilitar el mantenimiento del producto.
- Establecer una organización documental que permita incorporar guías especializadas.
- Conservar el conocimiento funcional y técnico del proyecto.

---

## 3. Documentos disponibles

| Documento | Público objetivo | Propósito |
|---|---|---|
| [Manual de usuario](./manual-usuario.md) | Usuarios finales | Explicar cómo utilizar las funcionalidades disponibles. |
| [Manual técnico](./manual-tecnico.md) | Desarrolladores y personal técnico | Explicar cómo está construido, configurado, ejecutado y mantenido el sistema. |

### 3.1. Manual de usuario

Contiene las instrucciones necesarias para utilizar la aplicación.

Comprende principalmente:

- Acceso y registro.
- Inicio y cierre de sesión.
- Navegación.
- Utilización del dashboard.
- Administración de productos.
- Control de existencias.
- Alertas de stock bajo.
- Ejemplos prácticos.
- Solución de problemas frecuentes.
- Recomendaciones de seguridad y utilización.

### 3.2. Manual técnico

Contiene información relacionada con la construcción, funcionamiento interno y mantenimiento del software.

Comprende principalmente:

- Tecnologías y herramientas.
- Arquitectura técnica.
- Estructura del proyecto.
- Responsabilidades de los componentes.
- Persistencia de datos.
- Autenticación.
- Configuración del entorno.
- Ejecución local.
- Control de versiones.
- Integración y despliegue continuo.
- Depuración.
- Seguridad.
- Mantenimiento.
- Evolución tecnológica.

---

## 4. Organización actual

```text
08-manuales/
├── README.md
├── manual-tecnico.md
└── manual-usuario.md
```

Esta estructura corresponde a la documentación general de la versión v1.0.0.

Los manuales constituyen el punto de partida para comprender y utilizar el sistema.

---

## 5. Evolución de la organización documental

Conforme aumente la cantidad de funcionalidades y componentes técnicos, podrán incorporarse documentos especializados.

### 5.1. Estructura futura de referencia

```text
08-manuales/
├── README.md
├── manual-tecnico.md
├── manual-usuario.md
│
├── usuario/
│   └── ...
│
├── tecnico/
│   └── ...
│
└── recursos/
    └── capturas/
        └── ...
```

### 5.2. Responsabilidades de los directorios

| Directorio | Responsabilidad |
|---|---|
| `usuario/` | Guías de utilización especializadas por módulo funcional. |
| `tecnico/` | Guías técnicas especializadas de configuración, mantenimiento y operación. |
| `recursos/` | Recursos complementarios utilizados por los manuales. |
| `recursos/capturas/` | Capturas reales de las interfaces de la aplicación. |

Los directorios deberán crearse progresivamente cuando exista una necesidad real de organización.

No será necesario crear anticipadamente todos los archivos previstos.

---

## 6. Organización de guías de usuario por módulos

Cuando se incorporen nuevos módulos empresariales, podrán desarrollarse guías independientes.

Estructura de referencia:

```text
usuario/
├── 01-acceso-publico.md
├── 02-autenticacion.md
├── 03-dashboard.md
├── 04-inventarios.md
├── 05-movimientos.md
├── 06-productos-avanzados.md
├── 07-proveedores.md
├── 08-compras.md
├── 09-materias-primas.md
├── 10-productos-terminados.md
├── 11-produccion.md
├── 12-almacenes.md
├── 13-lotes-trazabilidad.md
├── 14-costos-precios.md
├── 15-reportes.md
├── 16-usuarios-permisos.md
├── 17-notificaciones.md
├── 18-auditoria.md
├── 19-integraciones.md
├── 20-multiempresa.md
├── 21-suscripciones.md
├── 22-soporte.md
└── 23-experiencia-usuario.md
```

Esta organización mantiene correspondencia con los módulos establecidos en la documentación de requisitos funcionales.

No todos los módulos necesitarán necesariamente una guía independiente.

La separación deberá realizarse según la cantidad de información, complejidad y necesidades de consulta.

---

## 7. Organización de guías técnicas

Cuando la arquitectura del producto evolucione, podrán incorporarse guías técnicas especializadas.

Estructura de referencia:

```text
tecnico/
├── configuracion-entorno.md
├── frontend.md
├── backend.md
├── base-datos.md
├── integracion-api.md
├── seguridad.md
├── infraestructura.md
├── despliegue.md
├── monitoreo.md
└── respaldo-recuperacion.md
```

Estas guías estarán orientadas principalmente a procedimientos técnicos de configuración, ejecución, operación y mantenimiento.

Las especificaciones de arquitectura, contratos de API y modelos de datos deberán conservarse en sus respectivos directorios especializados.

No deberán duplicarse especificaciones completas dentro de los manuales.

---

## 8. Procedimiento para documentar nuevos módulos

Cuando se desarrolle un nuevo módulo, deberán realizarse las siguientes actividades según corresponda:

1. Identificar las funcionalidades implementadas.
2. Revisar las pantallas y componentes desarrollados.
3. Identificar las opciones de navegación y submenús disponibles.
4. Documentar los procedimientos de utilización.
5. Incorporar ejemplos prácticos.
6. Documentar las validaciones y mensajes relevantes.
7. Incorporar capturas reales cuando aporten valor.
8. Documentar las instrucciones técnicas de configuración y mantenimiento.
9. Comprobar que las instrucciones correspondan al funcionamiento real.
10. Actualizar los manuales generales o crear guías especializadas cuando resulte necesario.

Las instrucciones podrán prepararse durante el desarrollo, pero deberán revisarse antes de presentarse como procedimientos disponibles para el usuario.

---

## 9. Estructura de las guías especializadas

### 9.1. Guías de usuario

Podrán incluir:

- Introducción y propósito del módulo.
- Condiciones de acceso.
- Pantallas disponibles.
- Menús y submenús.
- Procedimientos de utilización.
- Campos y formularios.
- Validaciones y mensajes.
- Ejemplos prácticos.
- Capturas de pantalla.
- Solución de problemas.
- Recomendaciones de uso.

### 9.2. Guías técnicas

Podrán incluir:

- Propósito y alcance.
- Requisitos previos.
- Tecnologías y dependencias.
- Configuración.
- Componentes relacionados.
- Procedimientos de ejecución.
- Comprobaciones técnicas.
- Solución de problemas.
- Consideraciones de seguridad.
- Mantenimiento.

La estructura deberá adaptarse a las necesidades de cada guía.

---

## 10. Gestión de recursos visuales

Las imágenes utilizadas en los manuales deberán facilitar la comprensión de los procedimientos.

Se recomienda:

- Utilizar capturas reales de la aplicación.
- Utilizar datos ficticios.
- Evitar mostrar información confidencial.
- Mantener nombres descriptivos.
- Organizar las capturas por módulo cuando aumente su cantidad.
- Actualizar las imágenes cuando dejen de representar la interfaz correspondiente.

Los prototipos, wireframes y mockups deberán mantenerse en la documentación de diseño.

No deberán presentarse como capturas de funcionalidades implementadas.

---

## 11. Criterios de mantenimiento

- Mantener los manuales actualizados.
- Diferenciar las funcionalidades disponibles de las planificadas.
- Utilizar lenguaje adecuado para cada público.
- Evitar duplicar información existente.
- Incorporar documentos especializados cuando resulte necesario.
- Verificar las instrucciones contra el funcionamiento real.
- Mantener una nomenclatura consistente.
- Actualizar únicamente los documentos afectados por los cambios.
- Mantener la documentación bajo control de versiones.
- Evitar incluir credenciales o información confidencial.

Los manuales deberán facilitar tanto la utilización del producto como su mantenimiento individual y colaborativo.

---

## 12. Estado actual

**Versión funcional de referencia:** v1.0.0.

| Elemento | Estado |
|---|---|
| Manual de usuario | Documentado, pendiente de validación contra la interfaz. |
| Manual técnico | Documentado, pendiente de revisión técnica del código. |
| Capturas de pantalla | Pendientes de incorporación. |
| Guías de usuario por módulos | Previstas para futuras etapas. |
| Guías técnicas especializadas | Previstas para futuras etapas. |

Las instrucciones deberán ampliarse conforme se desarrollen y verifiquen nuevas funcionalidades.

---

[Volver al índice general de documentación](../README.md)

---

**Gestor de Inventarios — Manuales**
