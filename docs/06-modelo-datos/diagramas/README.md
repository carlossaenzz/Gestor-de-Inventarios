# Diagramas del modelo de datos — Gestor de Inventarios

## Catálogo

| ID | Diagrama | Estado |
|---|---|---|
| DM-01 | [Modelo local](./DM-01-modelo-local.svg) | Documentado; atributos por verificar |
| DM-02 | [Persistencia local](./DM-02-flujo-persistencia.svg) | Modelo de funcionamiento |
| DM-03 | [Modelo empresarial](./DM-03-modelo-empresarial.svg) | Propuesta conceptual |
| DM-04 | [Modelo multiempresa](./DM-04-modelo-multiempresa.svg) | Propuesta conceptual |

## Mantenimiento

- DM identifica diagramas del modelo de datos; conservar identificadores y nombres descriptivos.
- Los SVG se visualizan en GitHub; los archivos DOT son fuentes editables de Graphviz.
- Para regenerar una imagen: `dot -Tsvg archivo.dot -o archivo.svg`.
- Actualizar el diagrama y sus referencias cuando cambie el modelo.
- Las relaciones futuras no representan restricciones implementadas.
- No incluir credenciales ni datos empresariales reales.
- Conservar el diagrama anterior únicamente si aporta valor; actualizar enlaces si se elimina.

Consultar [Modelo de datos](../modelo-datos.md).