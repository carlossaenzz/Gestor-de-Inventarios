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

El archivo `diagrama-navegacion-v1.0.png` se conserva como antecedente del diseño. DN-01 constituye una representación actualizada según la especificación documental. Los diagramas no certifican la implementación ni sustituyen las pruebas.

## 3. Nomenclatura y formatos

- DN: diagrama de navegación.
- DA: diagrama de arquitectura.
- Identificador numérico estable y nombre descriptivo en kebab-case.
- SVG para visualizar en GitHub y Draw.io para mantener el original editable.

Ejemplo: `DA-01-arquitectura-actual.svg` y `DA-01-arquitectura-actual.drawio`.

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