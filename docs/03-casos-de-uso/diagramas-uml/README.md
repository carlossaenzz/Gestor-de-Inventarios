# Diagramas UML — Casos de uso

## 1. Introducción

Este directorio contiene los diagramas UML de casos de uso del Gestor de Inventarios.

Su propósito es representar gráficamente las interacciones entre los actores y las funcionalidades del sistema, complementando la especificación textual de los casos de uso.

## 2. Diagramas disponibles

| Identificador | Diagrama | Casos de uso relacionados |
|---|---|---|
| DCU-01 | [Diagrama general](./DCU-01-general.svg) | CU-01 a CU-17 |
| DCU-02 | [Acceso público y autenticación](./DCU-02-autenticacion.svg) | CU-01 a CU-04 |
| DCU-03 | [Dashboard](./DCU-03-dashboard.svg) | CU-05 a CU-09 |
| DCU-04 | [Gestión de inventarios](./DCU-04-inventarios.svg) | CU-10 a CU-17 |

Los diagramas representan las funcionalidades actuales y las mejoras inmediatas previstas para el producto.

## 3. Convenciones de nomenclatura

Los diagramas deberán utilizar la siguiente estructura:

`DCU-XX-nombre-del-diagrama.svg`

Donde:

- `DCU`: Diagrama de casos de uso.
- `XX`: Identificador numérico único.
- `nombre-del-diagrama`: Nombre descriptivo en kebab-case.
- `.svg`: Formato de imagen vectorial.

Los identificadores deberán conservarse durante la evolución del proyecto.

## 4. Herramientas y formatos

Los diagramas podrán elaborarse mediante herramientas compatibles con UML, como Draw.io y PlantUML.

Formatos recomendados:

- SVG: visualización dentro de la documentación.
- Draw.io: conservación del archivo original editable.
- PlantUML: representación mediante código fuente, cuando corresponda.

## 5. Diagramas para futuras etapas

Los diagramas correspondientes a nuevos módulos se elaborarán progresivamente conforme se incorporen al alcance de desarrollo.

No será necesario elaborar anticipadamente todos los diagramas de las funcionalidades futuras.

Cada nuevo diagrama deberá incorporarse al índice de este documento y relacionarse con los casos de uso correspondientes.

## 6. Normas de mantenimiento

- Mantener la coherencia con los casos de uso documentados.
- Conservar los identificadores existentes.
- Utilizar nombres descriptivos.
- Conservar los archivos originales editables.
- Actualizar las imágenes SVG cuando se modifiquen los diagramas.
- Diferenciar las funcionalidades implementadas de las propuestas.
- Evitar diagramas excesivamente complejos.
- Organizar los diagramas por módulos funcionales.
- Mantener los archivos bajo control de versiones.

## 7. Documentos relacionados

- [Especificación de casos de uso](../casos-de-uso.md)
- [Requisitos funcionales](../../02-requisitos/requisitos-funcionales.md)
- [Reglas de negocio](../../02-requisitos/reglas-de-negocio.md)
- [Índice general de documentación](../../README.md)

---

**Gestor de Inventarios — Diagramas UML de casos de uso**
