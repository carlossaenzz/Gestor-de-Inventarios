
# Pruebas de software — Gestor de Inventarios

## 1. Introducción

Este directorio contiene la documentación relacionada con la planificación, especificación, ejecución y seguimiento de las pruebas del Gestor de Inventarios.

Su propósito es facilitar la verificación y validación del software, mantener la trazabilidad con los requisitos y establecer una estructura documental que permita incorporar nuevas pruebas conforme evolucione el producto.

La documentación contempla tanto las funcionalidades de la versión actual como las mejoras inmediatas y los módulos empresariales previstos.

Este documento sirve como guía de consulta, organización, mantenimiento y ampliación de la documentación de pruebas durante el desarrollo individual y colaborativo.

## 2. Objetivos

- Facilitar la consulta de los casos de prueba.
- Orientar la incorporación de nuevas pruebas.
- Mantener una organización documental consistente.
- Facilitar el desarrollo progresivo de fichas de prueba.
- Mantener la trazabilidad con los requisitos.
- Diferenciar los escenarios planificados de las pruebas ejecutadas.
- Evitar la duplicación de información.
- Facilitar el mantenimiento de las pruebas por módulos.
- Favorecer la autonomía de los colaboradores.
- Conservar el conocimiento adquirido durante el desarrollo.
- Facilitar la evolución y automatización de las pruebas.

---

## 3. Organización actual

| Documento o directorio | Responsabilidad |
|---|---|
| [README.md](./README.md) | Guía de organización, consulta y evolución documental. |
| [plan-pruebas.md](./plan-pruebas.md) | Estrategia, metodología, alcance y condiciones de ejecución. |
| [casos-prueba.md](./casos-prueba.md) | Catálogo general, fichas detalladas y escenarios preliminares. |
| `evidencias/` | Resultados y evidencias obtenidos durante ejecuciones reales. |

### 3.1. Estructura actual

```text
07-pruebas/
├── README.md
├── plan-pruebas.md
├── casos-prueba.md
└── evidencias/
```

Esta estructura corresponde a la etapa inicial de organización de las pruebas.

Los directorios adicionales deberán incorporarse progresivamente conforme aumente la cantidad y complejidad de las especificaciones.

---

## 4. Responsabilidad de los documentos

### 4.1. Plan de pruebas

El plan de pruebas establece cómo deberán organizarse, prepararse, ejecutarse y evaluarse las pruebas del software.

Deberá consultarse para conocer:

- Alcance de las pruebas.
- Estrategias de verificación.
- Técnicas de diseño de pruebas.
- Herramientas.
- Entornos de ejecución.
- Datos de prueba.
- Criterios de aprobación.
- Gestión de defectos.
- Responsabilidades de calidad.
- Gestión de evidencias.
- Métricas de seguimiento.
- Pruebas de regresión.
- Automatización de pruebas.

El plan de pruebas constituye la referencia metodológica general.

### 4.2. Casos de prueba

El documento `casos-prueba.md` contiene el catálogo general de casos y escenarios de prueba del producto.

Su responsabilidad es:

- Mantener los identificadores de los casos de prueba.
- Identificar los escenarios que deberán verificarse.
- Establecer referencias con los requisitos.
- Conservar las fichas detalladas existentes.
- Registrar los escenarios preliminares.
- Orientar la elaboración de nuevas fichas.
- Facilitar la consulta de las especificaciones distribuidas por módulos.

Conforme se amplíe la documentación, este archivo podrá evolucionar hacia un catálogo central que referencie las fichas mantenidas en documentos especializados.

### 4.3. Evidencias

El directorio `evidencias/` deberá utilizarse para conservar los resultados obtenidos durante ejecuciones reales.

No deberá utilizarse para almacenar especificaciones de casos de prueba ni propuestas de funcionalidades.

---

## 5. Estado del catálogo de pruebas

El catálogo inicial contempla los siguientes grupos:

| Identificadores | Cantidad | Nivel de especificación |
|---|---:|---|
| CP-01 a CP-67 | 67 | Casos de prueba detallados. |
| CP-68 a CP-194 | 127 | Escenarios empresariales preliminares. |
| CP-195 a CP-240 | 46 | Escenarios técnicos preliminares. |
| Total | 240 | Casos y escenarios documentados. |

Los casos detallados corresponden a la versión actual, las mejoras inmediatas y los requisitos de calidad aplicables.

Los escenarios preliminares corresponden a la evolución empresarial y tecnológica prevista para el producto.

La existencia de un identificador no implica que la funcionalidad correspondiente se encuentre implementada ni que la prueba haya sido ejecutada.

Estos valores corresponden al catálogo inicial y deberán actualizarse conforme se incorporen nuevas especificaciones.

---

## 6. Niveles de especificación

Los casos de prueba podrán encontrarse en diferentes niveles de elaboración documental.

| Nivel | Descripción |
|---|---|
| Preliminar | El escenario está identificado, pero todavía no dispone de una ficha completa. |
| Detallado | El caso dispone de condiciones, datos, procedimiento y resultados esperados. |
| En revisión | La especificación está siendo evaluada o actualizada. |
| Obsoleto | El caso ha dejado de ser aplicable debido a cambios en el producto. |

El nivel de especificación documental deberá mantenerse independiente del estado de implementación de la funcionalidad y del resultado de ejecución de la prueba.

Un caso de prueba detallado puede corresponder a una funcionalidad que todavía no ha sido desarrollada.

---

## 7. Evolución de la estructura documental

Conforme aumenten las funcionalidades del producto, la documentación podrá distribuirse mediante directorios especializados.

### 7.1. Estructura prevista

```text
07-pruebas/
├── README.md
├── plan-pruebas.md
├── casos-prueba.md
│
├── modulos/
│   └── ...
│
├── calidad/
│   └── ...
│
├── tecnicas/
│   └── ...
│
├── evidencias/
│   └── ...
│
└── informes/
    └── ...
```

### 7.2. Responsabilidades

| Directorio | Propósito |
|---|---|
| `modulos/` | Fichas detalladas de pruebas funcionales por módulo. |
| `calidad/` | Especificaciones de pruebas relacionadas con requisitos no funcionales. |
| `tecnicas/` | Pruebas especializadas de arquitectura, servicios, datos e infraestructura. |
| `evidencias/` | Resultados y archivos obtenidos durante las ejecuciones. |
| `informes/` | Consolidación de resultados, métricas y evaluaciones de calidad. |

Los directorios y archivos se crearán únicamente cuando exista una necesidad real de organización.

No será necesario crear anticipadamente todos los documentos previstos.

---

## 8. Organización de pruebas por módulos

El directorio `modulos/` deberá mantener una organización coherente con los módulos establecidos en la documentación de requisitos funcionales.

### 8.1. Estructura de referencia

```text
modulos/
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

La estructura representa una propuesta de organización futura.

### 8.2. Correspondencia inicial de módulos empresariales

| Módulo | Casos de prueba de referencia |
|---|---|
| Movimientos de inventario | CP-68 a CP-75 |
| Productos avanzados | CP-76 a CP-83 |
| Proveedores | CP-84 a CP-87 |
| Compras | CP-88 a CP-94 |
| Materias primas | CP-95 a CP-101 |
| Productos terminados | CP-102 a CP-107 |
| Producción | CP-108 a CP-119 |
| Almacenes | CP-120 a CP-127 |
| Lotes y trazabilidad | CP-128 a CP-135 |
| Costos y precios | CP-136 a CP-142 |
| Reportes | CP-143 a CP-154 |
| Usuarios y permisos | CP-155 a CP-166 |
| Notificaciones | CP-167 a CP-168 |
| Auditoría | CP-169 a CP-171 |
| Integraciones | CP-172 a CP-174 |
| Multiempresa | CP-175 a CP-180 |
| Suscripciones | CP-181 a CP-185 |
| Soporte | CP-186 a CP-188 |
| Experiencia de usuario | CP-189 a CP-194 |

Los casos adicionales podrán incorporarse mediante nuevos identificadores sin modificar los identificadores existentes.

Los rangos anteriores representan la distribución inicial y no limitan la cantidad futura de pruebas de cada módulo.

---

## 9. Organización de pruebas de calidad

El directorio `calidad/` permitirá mantener especificaciones relacionadas con los requisitos no funcionales.

Estructura de referencia:

```text
calidad/
├── usabilidad.md
├── accesibilidad.md
├── compatibilidad.md
├── rendimiento.md
├── mantenibilidad.md
├── seguridad.md
├── integridad-datos.md
└── disponibilidad.md
```

Los documentos deberán relacionarse con los requisitos no funcionales correspondientes.

Cuando una prueba ya se encuentre especificada en otro documento, deberá utilizarse una referencia hacia su ficha principal en lugar de duplicar su contenido.

---

## 10. Organización de pruebas técnicas

El directorio `tecnicas/` permitirá organizar las pruebas asociadas con la arquitectura y los componentes tecnológicos del producto.

Estructura de referencia:

```text
tecnicas/
├── backend-api.md
├── base-datos.md
├── seguridad.md
├── rendimiento-disponibilidad.md
└── integracion-despliegue.md
```

Correspondencia inicial:

| Documento | Casos de referencia |
|---|---|
| `backend-api.md` | CP-195 a CP-206 |
| `base-datos.md` | CP-207 a CP-216 |
| `seguridad.md` | CP-217 a CP-226 |
| `rendimiento-disponibilidad.md` | CP-227 a CP-233 |
| `integracion-despliegue.md` | CP-234 a CP-240 |

Estos escenarios deberán desarrollarse conforme se definan las especificaciones técnicas y se seleccionen las tecnologías correspondientes.

Las pruebas de backend, API REST y base de datos deberán mantener correspondencia con sus respectivos contratos, modelos, requisitos y reglas de negocio.

---

## 11. Procedimiento para desarrollar nuevas fichas

Cuando se seleccione una funcionalidad o módulo para su desarrollo, deberán realizarse las siguientes actividades:

1. Identificar el módulo correspondiente.
2. Consultar sus requisitos funcionales y no funcionales.
3. Revisar las reglas de negocio aplicables.
4. Consultar los casos de uso.
5. Revisar las historias de usuario y criterios de aceptación.
6. Consultar el catálogo general de casos de prueba.
7. Identificar los escenarios preliminares relacionados.
8. Crear el documento especializado si todavía no existe.
9. Desarrollar las fichas de prueba correspondientes.
10. Incorporar escenarios positivos, negativos, alternativos y valores límite.
11. Asignar nuevos identificadores cuando se requieran casos adicionales.
12. Actualizar las referencias del catálogo general.
13. Actualizar la matriz de trazabilidad.
14. Revisar las especificaciones antes de su utilización.
15. Ejecutar las pruebas cuando existan las condiciones necesarias.
16. Registrar los resultados y evidencias correspondientes.

Las fichas podrán elaborarse antes de implementar las funcionalidades.

No deberá esperarse necesariamente hasta finalizar el desarrollo para definir cómo se comprobará el comportamiento esperado.

---

## 12. Plantilla de ficha de prueba

Las nuevas fichas deberán mantener una estructura consistente.

### CP-XX — Nombre del caso de prueba

**Objetivo:**  
Descripción del comportamiento que se desea verificar.

**Referencias:**  
RF-XX, RNF-XX, RN-XX, CU-XX y HU-XX, según corresponda.

**Tipo:**  
Funcional, negativa, integración, persistencia, rendimiento u otra categoría aplicable.

**Prioridad:**  
Alta, media o baja.

**Precondiciones:**  
Condiciones necesarias para ejecutar el escenario.

**Datos de prueba:**  
Información requerida para reproducir el escenario.

**Pasos:**

1. Primera acción.
2. Segunda acción.
3. Tercera acción.

**Resultado esperado:**  
Comportamiento que deberá producir el sistema.

**Postcondiciones:**  
Estado esperado después de la ejecución, cuando corresponda.

Los resultados obtenidos y estados de ejecución deberán registrarse independientemente de la especificación reutilizable del caso de prueba.

---

## 13. Ejemplo de ampliación documental

Cuando se seleccione el módulo de movimientos de inventario, deberá consultarse el catálogo general.

Los escenarios iniciales relacionados con este módulo son CP-68 a CP-75.

Se podrá crear el archivo:

`modulos/05-movimientos.md`

En este documento deberán desarrollarse las fichas detalladas correspondientes.

Por ejemplo, el escenario preliminar CP-69, relacionado con el registro de salidas de inventario, podrá ampliarse mediante:

- Precondiciones de existencias disponibles.
- Datos del producto.
- Cantidad de salida.
- Validaciones aplicables.
- Procedimiento de ejecución.
- Resultado esperado.
- Comprobación de existencias posteriores.

Si durante el análisis se identifica la necesidad de comprobar una salida superior a las existencias disponibles, podrá incorporarse un nuevo caso de prueba con un identificador disponible.

La nueva ficha deberá relacionarse con RF-19 y las reglas de negocio aplicables.

No deberán reutilizarse identificadores pertenecientes a otros escenarios.

Una vez desarrollado el documento especializado, el catálogo general deberá conservar la referencia hacia su ubicación.

---

## 14. Gestión de identificadores

Los casos de prueba utilizarán la nomenclatura:

`CP-XX`

Los identificadores deberán:

- Ser únicos.
- Mantenerse durante la evolución del producto.
- Conservarse cuando una ficha cambie de ubicación.
- Relacionarse con los requisitos correspondientes.
- Evitar duplicaciones.
- No reutilizarse para escenarios diferentes.

El catálogo inicial comprende los identificadores CP-01 a CP-240.

Los nuevos casos podrán continuar inicialmente desde CP-241.

La numeración deberá comprobarse antes de incorporar nuevos casos, especialmente durante el desarrollo colaborativo.

No será necesario que los casos de un mismo módulo tengan identificadores consecutivos.

La pertenencia a un módulo estará determinada por su funcionalidad y ubicación documental.

---

## 15. Migración de fichas hacia documentos especializados

Cuando la cantidad de casos de prueba justifique una organización modular, las fichas existentes podrán trasladarse desde `casos-prueba.md` hacia los documentos correspondientes.

El traslado deberá considerar:

1. Identificar las fichas que serán trasladadas.
2. Crear el documento especializado.
3. Conservar los identificadores originales.
4. Conservar los datos y referencias de cada ficha.
5. Actualizar los enlaces del catálogo general.
6. Actualizar las referencias documentales afectadas.
7. Verificar la matriz de trazabilidad.
8. Eliminar las especificaciones duplicadas.
9. Revisar que no existan enlaces incorrectos.

Cada caso de prueba deberá mantener una única ficha principal.

El traslado documental no implica que sea necesario modificar el código fuente ni ejecutar nuevamente las pruebas, salvo que también se hayan modificado sus especificaciones o las funcionalidades evaluadas.

---

## 16. Registro de ejecución

La definición de un caso de prueba deberá mantenerse independiente de los resultados obtenidos durante su ejecución.

Un mismo caso podrá ejecutarse sobre diferentes versiones del producto.

Los estados de ejecución establecidos son:

- No ejecutado.
- Aprobado.
- Fallido.
- Bloqueado.
- No aplicable.

La definición de estos estados y las condiciones generales de ejecución se encuentran en el plan de pruebas.

Los registros deberán realizarse utilizando la plantilla disponible en `casos-prueba.md`.

Los resultados podrán organizarse por versión, fecha o ciclo de ejecución.

Los resultados históricos deberán conservarse cuando aporten valor al seguimiento del producto.

No deberán modificarse resultados de versiones anteriores para representar ejecuciones posteriores.

---

## 17. Organización de evidencias e informes

Las evidencias deberán almacenarse conforme se ejecuten pruebas reales.

Estructura de referencia:

```text
evidencias/
├── v1.0.0/
│   └── ...
├── v1.0.1/
│   └── ...
└── ...
```

Los archivos deberán utilizar nombres descriptivos relacionados con los identificadores de los casos de prueba.

Ejemplo:

`CP-38-stock-igual-minimo.png`

Cuando el volumen de resultados lo justifique, podrán crearse informes consolidados dentro del directorio `informes/`.

Los informes podrán contener:

- Versión evaluada.
- Alcance de la ejecución.
- Casos ejecutados.
- Casos aprobados.
- Casos fallidos.
- Casos bloqueados.
- Casos no ejecutados.
- Defectos identificados.
- Evidencias relacionadas.
- Riesgos pendientes.
- Conclusiones.

No deberán crearse evidencias o resultados ficticios.

---

## 18. Desarrollo colaborativo

Cada colaborador deberá consultar la documentación correspondiente antes de desarrollar o modificar una funcionalidad.

Las responsabilidades deberán mantenerse relacionadas con el área de trabajo.

| Área | Documentación de pruebas de referencia |
|---|---|
| Frontend | Pruebas funcionales, interfaz, navegación y accesibilidad. |
| Backend | Pruebas de servicios, API REST, reglas de negocio y autorización. |
| Base de datos | Pruebas de integridad, restricciones, transacciones y persistencia. |
| DevOps | Pruebas de integración, automatización, infraestructura y despliegue. |
| QA | Planificación, ejecución, documentación y seguimiento de pruebas. |

Cada participante deberá:

- Revisar las fichas relacionadas con su tarea.
- Completar las especificaciones necesarias.
- Mantener la trazabilidad.
- Ejecutar las pruebas correspondientes.
- Registrar los resultados reales.
- Documentar los defectos encontrados.
- Revisar el impacto de los cambios sobre otros módulos.
- Ejecutar las pruebas de integración y regresión necesarias.

La organización modular busca reducir conflictos de edición documental y facilitar la distribución del trabajo.

No sustituye la coordinación técnica entre los colaboradores ni garantiza el aislamiento funcional de los módulos.

Durante el desarrollo individual estas responsabilidades podrán ser asumidas por un mismo desarrollador.

---

## 19. Relación con la gestión de tareas

Las tareas registradas en Trello o en la herramienta de gestión seleccionada deberán incluir las referencias necesarias para localizar los casos de prueba correspondientes.

Una tarea podrá contener:

- Identificador de la historia de usuario.
- Requisitos relacionados.
- Reglas de negocio aplicables.
- Casos de prueba correspondientes.
- Enlaces a los documentos especializados.
- Criterios de aceptación.
- Checklist de verificación.

No deberá duplicarse innecesariamente el contenido completo de las especificaciones dentro de las tarjetas de trabajo.

La documentación deberá mantenerse como fuente principal de consulta.

Las tareas deberán utilizarse para gestionar la ejecución, asignación, prioridad y seguimiento del trabajo.

---

## 20. Automatización futura

Cuando se incorporen pruebas automatizadas, su código ejecutable deberá mantenerse dentro de la estructura técnica de la aplicación.

La documentación deberá conservar:

- Identificador del caso de prueba.
- Objetivo.
- Referencias.
- Condiciones de ejecución.
- Resultado esperado.
- Referencia al archivo de prueba automatizada, cuando corresponda.

La organización de los scripts dependerá de la arquitectura y herramientas seleccionadas.

La automatización deberá incorporarse progresivamente y no sustituirá todas las actividades de evaluación manual.

---

## 21. Criterios de mantenimiento

- Mantener una única ficha principal por caso de prueba.
- Conservar los identificadores existentes.
- Actualizar las referencias afectadas por los cambios.
- Diferenciar escenarios preliminares de casos detallados.
- Diferenciar implementación, especificación y ejecución.
- Desarrollar las fichas conforme avance la planificación.
- Evitar crear documentos vacíos innecesariamente.
- Mantener la organización por módulos.
- Registrar únicamente resultados reales.
- Conservar las evidencias relevantes.
- Revisar las dependencias entre módulos.
- Actualizar la matriz de trazabilidad.
- Evitar la duplicación de información.
- Proteger las credenciales y datos confidenciales.
- Revisar las modificaciones antes de su integración.
- Mantener la documentación bajo control de versiones.

---

## 22. Estado actual

**Versión funcional de referencia:** v1.0.0.

**Estrategia principal:** Pruebas funcionales manuales.

**Catálogo inicial:** CP-01 a CP-240.

**Casos detallados:** CP-01 a CP-67.

**Escenarios preliminares:** CP-68 a CP-240.

**Organización modular:** Prevista para futuras etapas.

**Estado de ejecución:** Pendiente de consolidar un nuevo ciclo de pruebas.

**Evidencias:** Pendientes de recopilación.

La documentación deberá evolucionar conforme se incorporen nuevos requisitos, funcionalidades, componentes y necesidades de calidad.

Los escenarios preliminares deberán convertirse progresivamente en fichas detalladas antes de su ejecución.

---

## 23. Documentos relacionados

- [Plan de pruebas](./plan-pruebas.md)
- [Catálogo de casos de prueba](./casos-prueba.md)
- [Ingeniería de requisitos](../02-requisitos/README.md)
- [Requisitos funcionales](../02-requisitos/requisitos-funcionales.md)
- [Requisitos no funcionales](../02-requisitos/requisitos-no-funcionales.md)
- [Reglas de negocio](../02-requisitos/reglas-de-negocio.md)
- [Casos de uso](../03-casos-de-uso/casos-de-uso.md)
- [Historias de usuario](../04-historias-de-usuario/historias-de-usuario.md)
- [Diseño y arquitectura](../05-diseno/diseno.md)
- [Modelo de datos](../06-modelo-datos/modelo-datos.md)
- [Índice general de documentación](../README.md)

---

**Gestor de Inventarios — Organización y evolución de las pruebas de software**
