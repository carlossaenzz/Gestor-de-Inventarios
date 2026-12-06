
# Matriz de trazabilidad — Gestor de Inventarios

## 1. Introducción

La matriz de trazabilidad establece las relaciones entre los diferentes elementos de ingeniería de software que forman parte del Gestor de Inventarios.

Su propósito es facilitar el seguimiento de los requisitos desde su definición hasta su implementación, verificación, mantenimiento y evolución.

Este documento contempla tanto las funcionalidades de la versión v1.0.0 como las mejoras inmediatas y las capacidades empresariales previstas para futuras versiones.

La matriz constituye una herramienta de consulta, seguimiento y análisis de impacto para el desarrollo individual y colaborativo.

## 2. Objetivos

- Relacionar los requisitos con las reglas de negocio.
- Identificar los casos de uso correspondientes.
- Relacionar las historias de usuario con los requisitos.
- Identificar los casos de prueba asociados.
- Facilitar el seguimiento de las funcionalidades.
- Identificar requisitos sin cobertura de pruebas.
- Evaluar el impacto de los cambios.
- Facilitar la planificación de nuevas versiones.
- Mantener la coherencia entre documentación e implementación.
- Facilitar la incorporación de nuevos colaboradores.
- Conservar el conocimiento técnico y funcional del producto.

---

## 3. Elementos de trazabilidad

| Prefijo | Elemento | Documento de referencia |
|---|---|---|
| RF | Requisito funcional | [Requisitos funcionales](./requisitos-funcionales.md) |
| RNF | Requisito no funcional | [Requisitos no funcionales](./requisitos-no-funcionales.md) |
| RN | Regla de negocio | [Reglas de negocio](./reglas-de-negocio.md) |
| CU | Caso de uso | [Casos de uso](../03-casos-de-uso/casos-de-uso.md) |
| HU | Historia de usuario | [Historias de usuario](../04-historias-de-usuario/historias-de-usuario.md) |
| EP | Épica | Historias de usuario |
| CP | Caso de prueba | [Casos de prueba](../07-pruebas/casos-prueba.md) |
| BUG | Defecto | Registro de defectos o herramienta de gestión |

También podrán incorporarse referencias a tareas, commits, Pull Requests, decisiones arquitectónicas, componentes técnicos y evidencias de ejecución cuando resulte necesario.

Los identificadores deberán conservarse durante la evolución del proyecto.

---

## 4. Tipos de trazabilidad

### 4.1. Trazabilidad hacia adelante

Permite seguir un requisito desde su definición hasta los elementos relacionados con su diseño, implementación y verificación.

Ejemplo:

```text
Requisito funcional
        |
        v
Reglas de negocio
        |
        v
Casos de uso e historias de usuario
        |
        v
Diseño e implementación
        |
        v
Casos de prueba
        |
        v
Resultados y evidencias
```

### 4.2. Trazabilidad hacia atrás

Permite identificar el requisito, necesidad o regla de negocio que justifica una funcionalidad, componente, tarea o caso de prueba.

Ejemplo:

```text
Caso de prueba
      |
      v
Requisito relacionado
      |
      v
Necesidad del usuario
      |
      v
Visión y alcance del producto
```

### 4.3. Trazabilidad bidireccional

Permite consultar las relaciones en ambas direcciones.

Facilita identificar:

- Requisitos sin pruebas asociadas.
- Pruebas sin requisitos relacionados.
- Funcionalidades sin justificación documental.
- Cambios que afectan varios componentes.
- Dependencias entre módulos.
- Elementos que requieren actualización.

Las relaciones no necesariamente siguen una secuencia lineal. Un requisito puede relacionarse con múltiples reglas, historias, casos de uso y pruebas.

---

## 5. Criterios de interpretación

### 5.1. Estado de implementación

| Estado | Descripción |
|---|---|
| Implementado | La funcionalidad se encuentra incorporada al software. |
| En desarrollo | La funcionalidad se encuentra en implementación. |
| Pendiente | La funcionalidad está definida, pero todavía no está implementada. |
| Por verificar | Es necesario comprobar su estado real. |
| No iniciado | Capacidad futura cuyo desarrollo todavía no ha comenzado. |

El documento de requisitos correspondiente será la fuente principal del estado de implementación.

El estado «Por verificar» también se usa para funcionalidades incompletas o con defectos conocidos. Las notas de los requisitos funcionales explican cada caso sin cambiar sus criterios de aceptación. La clasificación por categoría está implementada como texto libre, pero sigue pendiente de pruebas funcionales. La revisión del código no equivale a ejecutar esas pruebas.

### 5.2. Nivel de especificación

| Estado | Descripción |
|---|---|
| Preliminar | El elemento está identificado, pero todavía requiere refinamiento. |
| Detallado | El elemento dispone de una especificación desarrollada. |
| En revisión | El elemento está siendo evaluado o actualizado. |

### 5.3. Estado de verificación

| Estado | Descripción |
|---|---|
| Por verificar | No existe información suficiente para confirmar el cumplimiento. |
| Verificado | Los criterios de aceptación aplicables han sido comprobados satisfactoriamente. |
| Verificación parcial | Solo se han comprobado determinadas condiciones. |
| No conforme | Se identificaron incumplimientos. |
| No aplicable | La verificación no corresponde al alcance evaluado. |

El estado de verificación de un requisito no deberá confundirse con el resultado de ejecución de un caso de prueba individual.

### 5.4. Interpretación de referencias

- Una relación documental no garantiza el cumplimiento del requisito.
- Un caso de prueba definido no implica que haya sido ejecutado.
- Un escenario preliminar no constituye una especificación completa.
- Una funcionalidad implementada puede requerir verificaciones adicionales.
- Los rangos de identificadores futuros representan asociaciones preliminares por módulo.
- Las referencias deberán refinarse conforme se desarrollen las fichas correspondientes.

---

## 6. Matriz de trazabilidad funcional

### 6.1. Acceso público

| RF | Funcionalidad | CU | HU | CP principales | Implementación |
|---|---|---|---|---|---|
| RF-01 | Visualizar página de inicio | CU-01 | HU-01 | CP-25, CP-26, CP-27 | Implementado |

### 6.2. Autenticación

| RF | Funcionalidad | RN relacionadas | CU | HU | CP principales | Implementación |
|---|---|---|---|---|---|---|
| RF-02 | Registrar cuenta de usuario | RN-16, RN-17, RN-18 | CU-02 | HU-02 | CP-01, CP-02, CP-03, CP-22, CP-23, CP-24, CP-44 | Por verificar |
| RF-03 | Iniciar sesión | — | CU-03 | HU-03 | CP-04, CP-05, CP-29, CP-30, CP-44 | Por verificar |
| RF-04 | Cerrar sesión | — | CU-04 | HU-04 | CP-20 | Implementado |

### 6.3. Dashboard

| RF | Funcionalidad | RN relacionadas | CU | HU | CP principales | Implementación |
|---|---|---|---|---|---|---|
| RF-05 | Visualizar dashboard | — | CU-05 | HU-05 | CP-21, CP-28 | Por verificar |
| RF-06 | Visualizar indicadores | Por refinar | CU-06 | HU-06 | CP-45, CP-46, CP-47, CP-48, CP-49 | Pendiente |
| RF-07 | Mostrar alertas de stock bajo | RN-22 | CU-07 | HU-07 | CP-17, CP-18, CP-38, CP-39, CP-40, CP-41, CP-46 | Por verificar |
| RF-08 | Visualizar usuario activo | — | CU-08 | HU-08 | CP-50 | Pendiente |
| RF-09 | Identificar sección activa | — | CU-09 | HU-09 | CP-51 | Pendiente |

### 6.4. Gestión de inventarios

| RF | Funcionalidad | RN relacionadas | CU | HU | CP principales | Implementación |
|---|---|---|---|---|---|---|
| RF-10 | Registrar productos | RN-01, RN-02, RN-19, RN-20, RN-21 | CU-10 | HU-10 | CP-06, CP-07, CP-19, CP-31, CP-32, CP-33, CP-34, CP-35, CP-49 | Por verificar |
| RF-11 | Consultar productos | — | CU-11 | HU-11 | CP-08, CP-19, CP-37 | Implementado |
| RF-12 | Actualizar productos | RN-19, RN-20, RN-21 | CU-12 | HU-12 | CP-09, CP-36, CP-42, CP-49 | Por verificar |
| RF-13 | Eliminar productos | RN-23 | CU-13 | HU-13 | CP-10, CP-11, CP-43, CP-49 | Implementado |
| RF-14 | Buscar productos | — | CU-14 | HU-14 | CP-12, CP-13, CP-14, CP-54 | Pendiente |
| RF-15 | Clasificar productos por categoría | Por refinar | CU-15 | HU-15 | CP-15 | Implementado |
| RF-16 | Filtrar productos por categoría | — | CU-16 | HU-16 | CP-52, CP-53 | Pendiente |
| RF-17 | Controlar existencias | RN-02, RN-20, RN-21, RN-22 | CU-17 | HU-17 | CP-16, CP-33, CP-34, CP-39, CP-40, CP-41, CP-47 | Por verificar |

### 6.5. Experiencia de usuario — Mejora inmediata

| RF | Funcionalidad | CU | HU | CP | Implementación |
|---|---|---|---|---|---|
| RF-176 | Visualizar fecha y hora | CU-150 | HU-121 | CP-55 | No iniciado |

La incorporación de RF-176 dentro de las mejoras inmediatas deberá confirmarse mediante el roadmap.

El símbolo `—` indica que no se ha establecido una regla de negocio específica en esta matriz. No significa necesariamente que no existan restricciones aplicables.

Las asociaciones con reglas de negocio deberán revisarse durante la consolidación de los documentos definitivos.

---

## 7. Trazabilidad de reglas de negocio actuales

| RN | Regla de negocio | RF relacionados | CP principales |
|---|---|---|---|
| RN-16 | Unicidad del correo electrónico | RF-02 | CP-23 |
| RN-17 | Unicidad del nombre de usuario | RF-02 | CP-22 |
| RN-18 | Coincidencia de contraseña y confirmación | RF-02 | CP-01, CP-03 |
| RN-19 | Unicidad del código del producto | RF-10, RF-12 | CP-07, CP-36 |
| RN-20 | Cantidades no negativas | RF-10, RF-12, RF-17 | CP-16, CP-33, CP-39 |
| RN-21 | Stock mínimo no negativo | RF-10, RF-12, RF-17 | CP-34 |
| RN-22 | Identificación de stock bajo | RF-07, RF-17 | CP-17, CP-18, CP-38, CP-39, CP-40, CP-41 |
| RN-23 | Confirmación de eliminación | RF-13 | CP-10, CP-11 |

Esta matriz facilita la consulta directa de las reglas relacionadas con la versión actual.

Las referencias representan cobertura documental inicial y no necesariamente todos los escenarios necesarios para verificar cada regla.

---

## 8. Trazabilidad de requisitos no funcionales

### 8.1. Alcance actual y mejoras inmediatas

| RNF | Aspecto de calidad | CP principales | Verificación |
|---|---|---|---|
| RNF-01 | Usabilidad | CP-56 | Por verificar |
| RNF-02 | Rendimiento básico | CP-57 | Por verificar |
| RNF-03 | Persistencia de datos | CP-19, CP-30, CP-42, CP-43, CP-44, CP-67 | Por verificar |
| RNF-04 | Compatibilidad | CP-58 | Por verificar |
| RNF-05 | Mantenibilidad | CP-59 | Por verificar |
| RNF-06 | Control de acceso demostrativo | CP-05, CP-20, CP-21 | Por verificar |
| RNF-07 | Validación e integridad | CP-02, CP-24, CP-29, CP-31, CP-32, CP-35, CP-60 | Por verificar |
| RNF-08 | Diseño adaptable | CP-61 | Por verificar |
| RNF-09 | Independencia de backend propio | CP-62 | Por verificar |
| RNF-10 | Control de versiones | CP-63 | Por verificar |
| RNF-11 | Accesibilidad | CP-64 | Por verificar |
| RNF-12 | Consistencia visual | CP-65 | Por verificar |
| RNF-13 | Funcionamiento multiplataforma | CP-66 | Por verificar |

La verificación formal requerirá condiciones de evaluación y resultados documentados.

### 8.2. Requisitos no funcionales futuros

| Área | RNF de referencia | Escenarios de prueba candidatos |
|---|---|---|
| Rendimiento y capacidad | RNF-14 a RNF-17 | CP-227 a CP-231 |
| Seguridad | RNF-18 a RNF-26 | CP-203, CP-204, CP-217 a CP-225 |
| Integridad de datos | RNF-27 a RNF-30 | CP-207 a CP-213 |
| Disponibilidad y recuperación | RNF-31 a RNF-34 | CP-206, CP-215, CP-216, CP-232, CP-233 |
| Escalabilidad y evolución arquitectónica | RNF-35 a RNF-37 | Por especificar |
| Aislamiento y privacidad | RNF-38 a RNF-39 | CP-178, CP-179, CP-180, CP-224, CP-226 |
| Interoperabilidad y portabilidad | RNF-40 a RNF-41 | CP-172 a CP-174, CP-202, CP-214 |
| Observabilidad y trazabilidad técnica | RNF-42 a RNF-43 | Por especificar |
| Capacidad de prueba e integración continua | RNF-44 a RNF-45 | CP-238 y escenarios adicionales por definir |

Las asociaciones anteriores son preliminares y deberán desarrollarse cuando se definan los criterios técnicos y métricas correspondientes.

---

## 9. Trazabilidad de escenarios transversales

Determinados casos de prueba permiten verificar varias funcionalidades durante una misma ejecución.

| CP | Escenario | Referencias principales |
|---|---|---|
| CP-19 | Persistencia después de recargar | RF-10, RF-11, RNF-03 |
| CP-40 | Actualizar alerta al disminuir existencias | RF-07, RF-17, RN-22 |
| CP-41 | Retirar alerta al recuperar existencias | RF-07, RF-17, RN-22 |
| CP-42 | Conservar modificaciones | RF-12, RNF-03 |
| CP-43 | Conservar eliminaciones | RF-13, RNF-03 |
| CP-44 | Conservar usuarios registrados | RF-02, RF-03, RNF-03 |
| CP-49 | Actualizar indicadores | RF-06, RF-10, RF-12, RF-13 |
| CP-60 | Evaluar integridad y validaciones | RNF-07 |
| CP-67 | Ejecutar flujo completo del inventario | RF-02, RF-03, RF-04, RF-05, RF-07, RF-10, RF-11, RF-12, RF-13, RF-17, RNF-03 |

Estos escenarios complementan las pruebas individuales y no sustituyen la verificación de sus criterios de aceptación específicos.

---

## 10. Matriz preliminar de trazabilidad empresarial

La siguiente matriz establece una correspondencia inicial entre los módulos funcionales previstos para la evolución del producto.

Los rangos representan agrupaciones documentales y no relaciones individuales definitivas entre todos los elementos.

| Módulo | RF | CU | HU | CP |
|---|---|---|---|---|
| Movimientos de inventario | RF-18 a RF-25 | CU-18 a CU-24 | HU-18 a HU-23 | CP-68 a CP-75 |
| Productos avanzados | RF-26 a RF-37 | CU-25 a CU-33 | HU-24 a HU-31 | CP-76 a CP-83 |
| Proveedores | RF-38 a RF-44 | CU-34 a CU-40 | HU-32 a HU-35 | CP-84 a CP-87 |
| Compras y abastecimiento | RF-45 a RF-52 | CU-41 a CU-47 | HU-36 a HU-41 | CP-88 a CP-94 |
| Materias primas | RF-53 a RF-59 | CU-48 a CU-54 | HU-42 a HU-46 | CP-95 a CP-101 |
| Productos terminados | RF-60 a RF-65 | CU-55 a CU-60 | HU-47 a HU-50 | CP-102 a CP-107 |
| Producción | RF-66 a RF-77 | CU-61 a CU-71 | HU-51 a HU-59 | CP-108 a CP-119 |
| Almacenes | RF-78 a RF-85 | CU-72 a CU-78 | HU-60 a HU-65 | CP-120 a CP-127 |
| Lotes y trazabilidad | RF-86 a RF-94 | CU-79 a CU-84 | HU-66 a HU-71 | CP-128 a CP-135 |
| Costos y precios | RF-95 a RF-101 | CU-85 a CU-90 | HU-72 a HU-75 | CP-136 a CP-142 |
| Reportes | RF-102 a RF-113 | CU-91 a CU-100 | HU-76 a HU-81 | CP-143 a CP-154 |
| Usuarios y permisos | RF-114 a RF-125 | CU-101 a CU-109 | HU-82 a HU-87 | CP-155 a CP-166 |
| Notificaciones | RF-126 a RF-133 | CU-110 a CU-114 | HU-88 a HU-92 | CP-167 a CP-168 |
| Auditoría | RF-134 a RF-139 | CU-115 a CU-119 | HU-93 a HU-96 | CP-169 a CP-171 |
| Integraciones | RF-140 a RF-146 | CU-120 a CU-125 | HU-97 a HU-101 | CP-172 a CP-174 |
| Multiempresa | RF-147 a RF-156 | CU-126 a CU-133 | HU-102 a HU-107 | CP-175 a CP-180 |
| Suscripciones | RF-157 a RF-167 | CU-134 a CU-142 | HU-108 a HU-115 | CP-181 a CP-185 |
| Soporte | RF-168 a RF-175 | CU-143 a CU-149 | HU-116 a HU-120 | CP-186 a CP-188 |
| Experiencia de usuario | RF-176 a RF-182 | CU-150 a CU-156 | HU-121 a HU-127 | CP-55, CP-189 a CP-194 |

### 10.1. Estado general

Los módulos anteriores se encuentran en una etapa de planificación y especificación preliminar.

Sus relaciones deberán desarrollarse individualmente conforme se elaboren las fichas detalladas de requisitos, reglas de negocio, casos de uso, historias de usuario y casos de prueba.

La incorporación de cada módulo estará condicionada por la planificación del producto y las decisiones técnicas y funcionales correspondientes.

---

## 11. Trazabilidad preliminar de reglas empresariales

| Área | Reglas de negocio | RF de referencia |
|---|---|---|
| Reglas transversales | RN-01 a RN-15 | Según operación y módulo |
| Gestión avanzada de productos | RN-24 a RN-30 | RF-26 a RF-37 |
| Movimientos de inventario | RN-31 a RN-41 | RF-18 a RF-25 |
| Compras y proveedores | RN-42 a RN-51 | RF-38 a RF-52 |
| Materias primas | RN-52 a RN-58 | RF-53 a RF-59 |
| Producción y productos terminados | RN-59 a RN-70 | RF-60 a RF-77 |
| Almacenes | RN-71 a RN-80 | RF-78 a RF-85 |
| Lotes y trazabilidad | RN-81 a RN-88 | RF-86 a RF-94 |
| Costos y precios | RN-89 a RN-96 | RF-95 a RF-101 |
| Reportes | RN-97 a RN-102 | RF-102 a RF-113 |
| Usuarios y permisos | RN-103 a RN-109 | RF-114 a RF-125 |
| Notificaciones | RN-110 a RN-115 | RF-126 a RF-133 |
| Auditoría e integraciones | RN-116 a RN-121 | RF-134 a RF-146 |
| Multiempresa | RN-122 a RN-129 | RF-147 a RF-156 |
| Suscripciones | RN-130 a RN-138 | RF-157 a RF-167 |

Estas asociaciones representan relaciones iniciales por familias funcionales.

Una regla de negocio podrá afectar funcionalidades pertenecientes a diferentes módulos.

Las reglas transversales deberán evaluarse según su aplicabilidad a cada operación.

---

## 12. Trazabilidad técnica futura

Los escenarios técnicos podrán relacionarse con múltiples requisitos funcionales y no funcionales.

| Área técnica | Casos de referencia | Documentación necesaria |
|---|---|---|
| Backend y API REST | CP-195 a CP-206 | Arquitectura, requisitos, reglas de negocio y contratos de API. |
| Base de datos | CP-207 a CP-216 | Modelo de datos, restricciones, esquemas y migraciones. |
| Seguridad | CP-217 a CP-226 | Requisitos de seguridad, autenticación y autorización. |
| Rendimiento y disponibilidad | CP-227 a CP-233 | Requisitos de calidad, capacidad y disponibilidad. |
| Integración y despliegue | CP-234 a CP-240 | Arquitectura, infraestructura, entornos y CI/CD. |

Las relaciones individuales deberán establecerse conforme se seleccionen las tecnologías y se definan las especificaciones técnicas.

No se deberán declarar controles técnicos implementados o verificados únicamente por aparecer en esta matriz.

---

## 13. Relación con la implementación

La trazabilidad podrá ampliarse mediante referencias a los componentes técnicos responsables de implementar los requisitos.

### 13.1. Componentes actuales de referencia

| Área | RF relacionados | Componentes de referencia |
|---|---|---|
| Acceso público | RF-01 | `index.html`, `css/landing.css` |
| Registro | RF-02 | `pages/registro.html`, `css/registro.css`, `js/registro.js` |
| Inicio de sesión | RF-03 | `pages/login.html`, `css/login.css`, `js/login.js` |
| Sesión y acceso | RF-03, RF-04, RF-05 | `js/storage.js`, `js/login.js`, `js/dashboard.js` |
| Dashboard | RF-05 a RF-09 | `pages/dashboard.html`, `css/dashboard.css`, `js/dashboard.js` |
| Inventarios | RF-10 a RF-17 | `pages/dashboard.html`, `js/productos.js`, `js/dashboard.js`, `js/storage.js` |

Las referencias indican componentes existentes o áreas de responsabilidad técnica.

No implican que todos los requisitos asociados estén implementados dentro de dichos archivos.

La correspondencia exacta con funciones, estructuras de datos y operaciones deberá comprobarse mediante revisión del código fuente.

### 13.2. Evolución futura

Cuando se incorpore una arquitectura cliente-servidor, podrán agregarse referencias a:

- Componentes frontend.
- Endpoints de API.
- Rutas.
- Controladores.
- Servicios.
- Funciones de dominio.
- Repositorios de datos.
- Entidades y modelos.
- Tablas o colecciones.
- Migraciones.
- Scripts de pruebas automatizadas.
- Configuraciones de infraestructura.

La trazabilidad técnica deberá mantenerse de acuerdo con la arquitectura aprobada.

---

## 14. Relación con la gestión del trabajo

Las tareas de desarrollo deberán conservar referencias hacia los elementos documentales correspondientes.

Una tarea podrá relacionarse con:

- Épica.
- Historia de usuario.
- Requisitos funcionales.
- Requisitos no funcionales.
- Reglas de negocio.
- Casos de uso.
- Casos de prueba.
- Componentes técnicos.
- Defectos.
- Versión objetivo.

### Ejemplo de referencia

| Elemento | Identificador |
|---|---|
| Funcionalidad | Registro de salidas de inventario |
| Requisito funcional | RF-19 |
| Caso de uso | CU-19 |
| Historia de usuario | HU-19 |
| Caso de prueba preliminar | CP-69 |
| Reglas de negocio | RN del módulo de movimientos aplicables |
| Tarea | Por asignar |
| Versión objetivo | Por definir |

Las tarjetas de Trello deberán facilitar el acceso a las especificaciones sin reproducir innecesariamente su contenido.

La documentación constituirá la fuente de referencia funcional y técnica.

Trello se utilizará para gestionar el trabajo, responsables, prioridades y estados de las tareas.

---

## 15. Análisis de impacto de cambios

Antes de modificar un requisito o regla de negocio deberán identificarse los elementos que puedan resultar afectados.

El análisis podrá considerar:

1. Requisito o regla modificada.
2. Módulos afectados.
3. Casos de uso relacionados.
4. Historias de usuario relacionadas.
5. Casos de prueba asociados.
6. Componentes de implementación.
7. Estructuras de datos.
8. Contratos de API, cuando existan.
9. Documentación relacionada.
10. Pruebas de integración y regresión necesarias.

### Ejemplo

Si se modifica RN-22, correspondiente a la identificación de stock bajo, deberán revisarse:

- RF-07.
- RF-17.
- CU-07.
- HU-07.
- CP-17.
- CP-18.
- CP-38.
- CP-39.
- CP-40.
- CP-41.
- CP-46.
- Lógica de alertas.
- Indicadores relacionados.
- Documentación afectada.

También deberán evaluarse otros elementos dependientes que se hayan incorporado en versiones posteriores.

---

## 16. Procedimiento de actualización

La matriz deberá actualizarse cuando se produzcan cambios relevantes en la documentación o implementación.

### 16.1. Incorporación de requisitos

Cuando se incorpore un nuevo requisito deberá:

1. Asignarse un identificador único.
2. Identificarse el módulo correspondiente.
3. Establecerse su relación con las reglas de negocio.
4. Identificarse los casos de uso e historias de usuario aplicables.
5. Definirse los casos de prueba necesarios.
6. Incorporarse o actualizarse la relación correspondiente.
7. Revisarse la consistencia de las referencias.

### 16.2. Refinamiento de escenarios futuros

Cuando se seleccione un módulo empresarial para su desarrollo deberá:

1. Consultarse su agrupación preliminar.
2. Desarrollarse las fichas detalladas correspondientes.
3. Identificarse las relaciones individuales.
4. Actualizarse la matriz de trazabilidad.
5. Incorporarse referencias a los componentes técnicos cuando estén definidos.
6. Asociarse las tareas de desarrollo.
7. Verificarse la cobertura de los criterios de aceptación.

Los identificadores originales deberán conservarse.

### 16.3. Modificación de requisitos existentes

Cuando se modifique un requisito deberá realizarse un análisis de impacto y actualizar únicamente las relaciones que resulten afectadas.

No será necesario modificar elementos documentales que conserven su validez.

### 16.4. Verificación de requisitos

Los resultados de verificación deberán establecerse a partir de ejecuciones reales de pruebas.

La aprobación deberá considerar los criterios de aceptación y resultados de todos los escenarios obligatorios aplicables.

Los resultados detallados deberán conservarse en los registros de pruebas correspondientes.

---

## 17. Control de cobertura

La cobertura documental permitirá identificar qué requisitos disponen de relaciones con casos de prueba.

### 17.1. Cobertura de requisitos funcionales

Cobertura documental =

(Requisitos funcionales aplicables con casos detallados asociados / Total de requisitos funcionales aplicables) × 100

### 17.2. Cobertura de requisitos no funcionales

Cobertura documental =

(Requisitos no funcionales aplicables con pruebas o evaluaciones definidas / Total de requisitos no funcionales aplicables) × 100

### 17.3. Cobertura de verificación

Cobertura de verificación =

(Requisitos verificados satisfactoriamente / Total de requisitos aplicables al ciclo evaluado) × 100

### 17.4. Consideraciones

- Los indicadores deberán calcularse sobre un alcance claramente definido.
- Los escenarios preliminares deberán contabilizarse independientemente de las fichas detalladas.
- Las funcionalidades fuera del alcance deberán identificarse.
- La cobertura documental no equivale a cobertura de ejecución.
- La cobertura de ejecución no garantiza la ausencia de defectos.
- Cuando el denominador sea cero, el indicador deberá registrarse como no aplicable.

---

## 18. Estrategia de evolución de la matriz

Inicialmente se mantendrá una única matriz general dentro de la sección de ingeniería de requisitos.

La matriz conservará las relaciones detalladas correspondientes al alcance actual y las asociaciones preliminares de los módulos futuros.

Cuando aumente la cantidad de relaciones, podrá organizarse mediante tablas especializadas por módulo o área técnica.

La incorporación de archivos adicionales deberá justificarse mediante necesidades reales de mantenimiento, consulta o colaboración.

Cada relación deberá mantenerse en una ubicación identificable, evitando duplicaciones innecesarias.

El traslado de fichas hacia documentos especializados no deberá alterar sus identificadores.

Los enlaces y referencias deberán actualizarse únicamente cuando resulte necesario.

---

## 19. Responsabilidades de mantenimiento

La actualización de la matriz constituye una responsabilidad compartida entre los participantes del proyecto.

Cada colaborador deberá:

- Consultar las relaciones correspondientes a sus tareas.
- Identificar los requisitos aplicables.
- Revisar las dependencias funcionales y técnicas.
- Actualizar las referencias afectadas por sus cambios.
- Comunicar inconsistencias documentales.
- Mantener la correspondencia entre requisitos e implementación.
- Registrar las nuevas relaciones necesarias.
- Evitar modificaciones innecesarias en módulos no afectados.

La coordinación del proyecto deberá facilitar la revisión de cambios y resolver inconsistencias entre los documentos.

Durante el desarrollo individual estas responsabilidades podrán ser asumidas por un único desarrollador.

---

## 20. Estado actual de la trazabilidad

**Versión funcional de referencia:** v1.0.0.

**Alcance documental:** producto actual, mejoras inmediatas y visión empresarial futura.

**Estado de las relaciones actuales:** definidas inicialmente y sujetas a revisión.

**Estado de las relaciones empresariales:** preliminares.

**Estado de las relaciones técnicas futuras:** pendientes de refinamiento.

**Estado de verificación:** pendiente de consolidar los resultados de ejecución.

### 20.1. Catálogos de referencia

| Elemento | Identificadores | Cantidad |
|---|---|---:|
| Requisitos funcionales | RF-01 a RF-182 | 182 |
| Requisitos no funcionales | RNF-01 a RNF-45 | 45 |
| Reglas de negocio | RN-01 a RN-138 | 138 |
| Casos de uso | CU-01 a CU-156 | 156 |
| Historias de usuario | HU-01 a HU-127 | 127 |
| Épicas | EP-01 a EP-23 | 23 |
| Casos y escenarios de prueba | CP-01 a CP-240 | 240 |

Los valores corresponden al catálogo documental inicial consolidado.

No representan la cantidad de funcionalidades implementadas ni la cantidad de pruebas ejecutadas.

La matriz deberá evolucionar conforme se desarrollen los elementos preliminares y se incorporen nuevas necesidades del producto.

---

## 21. Criterios de mantenimiento

- Conservar los identificadores existentes.
- Mantener relaciones coherentes con los documentos originales.
- Diferenciar especificación, implementación y verificación.
- Identificar las referencias preliminares.
- Actualizar únicamente los elementos afectados.
- Evitar relaciones duplicadas o injustificadas.
- Incorporar nuevas referencias conforme avance el desarrollo.
- Mantener la correspondencia con los casos de prueba.
- Registrar los cambios relevantes.
- Facilitar la consulta por módulos.
- Mantener la documentación bajo control de versiones.

---

## 22. Documentos relacionados

- [Visión y alcance](../01-vision-alcance/vision-y-alcance.md)
- [Ingeniería de requisitos](./README.md)
- [Requisitos funcionales](./requisitos-funcionales.md)
- [Requisitos no funcionales](./requisitos-no-funcionales.md)
- [Reglas de negocio](./reglas-de-negocio.md)
- [Casos de uso](../03-casos-de-uso/casos-de-uso.md)
- [Historias de usuario](../04-historias-de-usuario/historias-de-usuario.md)
- [Diseño y arquitectura](../05-diseno/diseno.md)
- [Modelo de datos](../06-modelo-datos/modelo-datos.md)
- [Plan de pruebas](../07-pruebas/plan-pruebas.md)
- [Casos de prueba](../07-pruebas/casos-prueba.md)

---

**Gestor de Inventarios — Matriz de trazabilidad de ingeniería de software**
