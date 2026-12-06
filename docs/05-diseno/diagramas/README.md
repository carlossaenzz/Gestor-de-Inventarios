# Diagramas de diseño y arquitectura

Este directorio reúne las representaciones gráficas de la navegación, la arquitectura actual y las propuestas de evolución del Gestor de Inventarios. Complementa la especificación [Diseño y arquitectura](../diseno.md).

## 1. Catálogo

| ID | Diagrama | Alcance | Estado |
|---|---|---|---|
| DN-01 | [Navegación general](./DN-01-navegacion.svg) | Pantallas y secciones de la versión v1.0.0 y mejoras inmediatas | Referencia actual y propuesta |
| DA-01 | [Arquitectura lógica actual](./DA-01-arquitectura-actual.svg) | Presentación, lógica JavaScript y persistencia local | Referencia v1.0.0 |
| DA-02 | [Arquitectura cliente-servidor](./DA-02-cliente-servidor.svg) | Frontend, API, backend y persistencia centralizada | Propuesta |
| DA-03 | [Arquitectura modular empresarial](./DA-03-arquitectura-modular.svg) | Módulos operativos y capacidades transversales | Propuesta |

## 2. Antecedentes

El diagrama `diagrama-navegacion-v1.0.png` fue reemplazado por el diagrama DN-01. La versión anterior puede consultarse en el historial de Git.

Los diagramas permiten comprender la estructura y navegación del sistema, pero no sustituyen las pruebas de software ni garantizan que las funcionalidades estén implementadas.

## 3. Nomenclatura y formatos

Para facilitar la identificación y el mantenimiento de los diagramas, se establecen las siguientes convenciones:

- **DN:** diagrama de navegación.
- **DA:** diagrama de arquitectura.
- Identificador numérico único y estable.
- Nombre descriptivo en `kebab-case`.
- Formato SVG para su visualización en GitHub.
- Formato Draw.io para conservar una versión editable.

**Ejemplo de nomenclatura:**

- `DA-01-arquitectura-actual.svg`
- `DA-01-arquitectura-actual.drawio`

Actualmente, el directorio contiene únicamente los diagramas en formato SVG.

## 4. Mantenimiento

- Diferenciar las arquitecturas actuales de las propuestas.
- Actualizar los diagramas cuando cambie la navegación o la arquitectura.
- Conservar los originales editables y sincronizar las exportaciones SVG.
- Registrar decisiones arquitectónicas significativas mediante ADR cuando corresponda.
- Elaborar diagramas de secuencia, actividades, componentes, despliegue o procesos únicamente cuando aporten valor a la etapa correspondiente.
- Versionar los cambios mediante Git.

Los diagramas conceptuales futuros no representan decisiones tecnológicas definitivas ni servicios implementados.

## 5. Documentos relacionados

- [Diseño y arquitectura](../diseno.md)
- [Casos de uso](../../03-casos-de-uso/casos-de-uso.md)
- [Diagramas UML de casos de uso](../../03-casos-de-uso/diagramas-uml/README.md)
- [Modelo de datos](../../06-modelo-datos/modelo-datos.md)
- [Índice general](../../README.md)