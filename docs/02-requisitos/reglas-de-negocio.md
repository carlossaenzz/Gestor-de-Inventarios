# Reglas de negocio — Gestor de Inventarios

## 1. Introducción

Las reglas de negocio establecen las condiciones, políticas, restricciones y principios que deberán respetarse durante la ejecución de los procesos gestionados por el Gestor de Inventarios.

Estas reglas se derivan de las necesidades identificadas, los requisitos del producto y los procesos empresariales que se pretenden gestionar.

Su propósito es establecer un comportamiento consistente del sistema, independientemente de las tecnologías utilizadas para su implementación.

El documento contempla las reglas correspondientes a las funcionalidades actuales y las reglas preliminares asociadas con la evolución del producto hacia una plataforma de gestión de inventarios y operaciones empresariales, con posibilidad de ofrecerse mediante un modelo SaaS.

Las reglas futuras estarán sujetas a análisis, validación y aprobación antes de su incorporación definitiva al producto.

## 2. Objetivos

- Establecer condiciones para la ejecución de operaciones empresariales.
- Mantener la consistencia de los procesos gestionados.
- Proteger la integridad de la información.
- Reducir errores e inconsistencias operativas.
- Facilitar la definición de requisitos funcionales.
- Orientar el diseño de la lógica de negocio.
- Facilitar la implementación de validaciones.
- Establecer condiciones para las pruebas de software.
- Mantener la trazabilidad entre requisitos y procesos empresariales.
- Facilitar la comprensión del dominio por parte de los colaboradores.
- Favorecer la evolución organizada del producto.

## 3. Estructura de las reglas de negocio

Cada regla de negocio detallada podrá documentarse mediante los siguientes elementos:

- Identificador único.
- Nombre de la regla.
- Categoría o módulo.
- Descripción.
- Justificación.
- Alcance de aplicación.
- Estado de definición.
- Tipo de aplicación.
- Requisitos relacionados.
- Excepciones.
- Condiciones de verificación.
- Referencias y observaciones.

Las reglas preliminares podrán registrarse inicialmente mediante tablas que incluyan su identificador, nombre y condición establecida.

### Estados de definición

| Estado | Descripción |
|---|---|
| Propuesta | Regla preliminar identificada durante el análisis del producto. |
| En análisis | Regla que se encuentra en proceso de evaluación y especificación. |
| Aprobada | Regla validada e incorporada al alcance correspondiente. |
| Diferida | Regla cuya incorporación ha sido aplazada. |
| Descartada | Regla excluida justificadamente del alcance. |

### Tipos de aplicación

| Tipo | Descripción |
|---|---|
| Obligatoria | Condición que deberá respetarse en todas las operaciones donde resulte aplicable. |
| Configurable | Condición cuyo comportamiento podrá ajustarse según las políticas autorizadas de una organización. |
| Condicional | Condición aplicable únicamente cuando se cumplan determinados criterios. |

Los tipos de aplicación deberán establecerse durante la especificación detallada de cada regla.

Las configuraciones empresariales no deberán permitir la desactivación de controles esenciales de seguridad, autorización o integridad.

---

## 4. Reglas de negocio transversales

Las siguientes reglas establecen principios generales aplicables a diferentes módulos del sistema.

Se conservan los identificadores definidos inicialmente en la especificación de requisitos funcionales.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-01 | Identificación de productos | Los productos deberán disponer de un identificador interno único. |
| RN-02 | Validez de cantidades y valores | Las cantidades y valores monetarios deberán cumplir las validaciones del dominio correspondiente. |
| RN-03 | Modificación de existencias | Las existencias deberán modificarse mediante operaciones autorizadas. |
| RN-04 | Trazabilidad de movimientos | Los movimientos deberán conservar información sobre su origen y motivo. |
| RN-05 | Disponibilidad de existencias | Las existencias físicas deberán diferenciarse de las existencias reservadas y disponibles. |
| RN-06 | Integridad histórica | Los registros históricos deberán conservar su integridad. |
| RN-07 | Autorización de operaciones | Las operaciones deberán respetar los permisos asignados al usuario. |
| RN-08 | Pertenencia empresarial | Los recursos empresariales deberán permanecer asociados a su organización correspondiente. |
| RN-09 | Historial de costos y precios | Los cambios de costos y precios deberán conservar la información histórica necesaria. |
| RN-10 | Relación de producción | Las operaciones de producción deberán relacionar materiales consumidos y productos obtenidos. |
| RN-11 | Trazabilidad de productos | Los productos sujetos a trazabilidad deberán conservar sus relaciones con lotes y movimientos. |
| RN-12 | Condiciones del servicio | Los límites de utilización deberán respetar las condiciones del plan contratado. |
| RN-13 | Consistencia de operaciones | Las operaciones que afecten existencias deberán evitar actualizaciones parciales o inconsistentes. |
| RN-14 | Coherencia temporal | Las fechas y horas deberán gestionarse de manera coherente con las configuraciones establecidas. |
| RN-15 | Conservación de información | La eliminación de información deberá respetar las dependencias, políticas de conservación y obligaciones aplicables. |

Estas reglas deberán aplicarse progresivamente según las funcionalidades disponibles y la arquitectura del producto.

---

## 5. Reglas de negocio correspondientes a la versión v1.0.0

Las siguientes reglas describen condiciones asociadas con las funcionalidades actuales del Gestor de Inventarios.

Su cumplimiento deberá comprobarse mediante los casos de prueba correspondientes.

**Implementación identificada:** `js/registro.js` comprueba que el correo y el nombre de usuario no estén repetidos y que las contraseñas coincidan. `js/productos.js` calcula el estado de stock bajo en la tabla y pide confirmación antes de eliminar, pero no comprueba códigos duplicados. Las restricciones numéricas dependen del HTML. Por tanto, las reglas siguientes solo se cumplen parcialmente y todavía requieren pruebas funcionales.

### RN-16 — Unicidad del correo electrónico

**Descripción:**

El sistema no deberá permitir registrar más de una cuenta con la misma dirección de correo electrónico dentro del almacenamiento utilizado por la versión actual.

**Justificación:**

Evitar registros duplicados y facilitar la identificación de cuentas.

**Tipo de aplicación:** Obligatoria.

**Requisitos relacionados:**

- RF-02 — Registrar cuenta de usuario.

**Condiciones de verificación:**

- Intentar registrar una cuenta con un correo electrónico existente.
- Comprobar que el registro duplicado sea rechazado.

---

### RN-17 — Unicidad del nombre de usuario

**Descripción:**

Cada cuenta deberá disponer de un nombre de usuario único dentro del almacenamiento correspondiente.

**Justificación:**

Evitar conflictos durante la identificación de usuarios.

**Tipo de aplicación:** Obligatoria.

**Requisitos relacionados:**

- RF-02 — Registrar cuenta de usuario.

**Condiciones de verificación:**

- Intentar registrar un nombre de usuario existente.
- Comprobar que el registro sea rechazado.

---

### RN-18 — Confirmación de credenciales durante el registro

**Descripción:**

La contraseña y su confirmación deberán coincidir antes de permitir el registro de una cuenta.

**Justificación:**

Reducir errores durante la creación de credenciales.

**Tipo de aplicación:** Obligatoria.

**Requisitos relacionados:**

- RF-02 — Registrar cuenta de usuario.

---

### RN-19 — Unicidad del código de producto

**Descripción:**

No deberán existir productos con códigos duplicados dentro del inventario correspondiente.

**Justificación:**

Facilitar la identificación y consulta de productos.

**Tipo de aplicación:** Obligatoria.

**Requisitos relacionados:**

- RF-10 — Registrar productos.
- RF-12 — Actualizar productos.

**Observaciones:**

En una futura arquitectura multiempresa, la unicidad del código deberá evaluarse dentro del contexto de cada organización.

El código comercial del producto podrá diferenciarse de su identificador interno.

---

### RN-20 — Validez de existencias

**Descripción:**

La cantidad registrada de un producto deberá ser numérica, válida y no negativa.

**Justificación:**

Evitar inconsistencias en la información del inventario.

**Tipo de aplicación:** Obligatoria.

**Requisitos relacionados:**

- RF-10 — Registrar productos.
- RF-12 — Actualizar productos.
- RF-17 — Controlar existencias.

---

### RN-21 — Validez del stock mínimo

**Descripción:**

El stock mínimo de un producto deberá contener un valor numérico válido y no negativo.

**Justificación:**

Permitir la evaluación correcta de los niveles de existencias.

**Tipo de aplicación:** Obligatoria.

**Requisitos relacionados:**

- RF-07 — Mostrar alertas de stock bajo.
- RF-10 — Registrar productos.
- RF-12 — Actualizar productos.

---

### RN-22 — Identificación de stock bajo

**Descripción:**

Un producto deberá identificarse como producto con stock bajo cuando su cantidad disponible sea igual o inferior al stock mínimo establecido.

**Justificación:**

Facilitar la identificación de productos que requieren atención o reposición.

**Tipo de aplicación:** Obligatoria.

**Expresión de la regla:**

cantidadDisponible <= stockMinimo

**Requisitos relacionados:**

- RF-07 — Mostrar alertas de stock bajo.
- RF-17 — Controlar existencias.

**Ejemplos:**

| Cantidad disponible | Stock mínimo | Resultado |
|---|---|---|
| 20 | 10 | Stock normal |
| 10 | 10 | Stock bajo |
| 5 | 10 | Stock bajo |
| 0 | 10 | Stock bajo |

**Observaciones:**

En futuras versiones podrán incorporarse estados diferenciados para stock agotado, stock bajo y exceso de existencias.

---

### RN-23 — Confirmación de eliminación

**Descripción:**

La eliminación de un producto deberá requerir la confirmación del usuario.

**Justificación:**

Reducir eliminaciones accidentales.

**Tipo de aplicación:** Obligatoria.

**Requisitos relacionados:**

- RF-13 — Eliminar productos.

**Observaciones:**

Esta regla corresponde al comportamiento de la versión actual.

En futuras versiones, los productos relacionados con movimientos históricos deberán gestionarse mediante políticas de desactivación o eliminación controlada.

---

## 6. Reglas de negocio para futuras etapas

Las reglas de esta sección representan condiciones preliminares relacionadas con los procesos empresariales previstos para la evolución del producto.

### Consideraciones generales

- Estado de definición inicial: Propuesta.
- Versión objetivo: Por definir.
- Horizonte: Corto, mediano y largo plazo.
- Tipo de aplicación: Por determinar según la regla.

Las reglas podrán ampliarse, modificarse o descartarse como resultado del análisis de procesos empresariales, la validación con usuarios y las decisiones del producto.

---

### 6.1. Gestión avanzada de productos

**Objetivo:**

Mantener la identificación, clasificación y organización consistente del catálogo de productos.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-24 | Unicidad de SKU | Los códigos SKU deberán ser únicos dentro del contexto empresarial definido. |
| RN-25 | Clasificación de productos | Cada producto deberá pertenecer a un tipo o clasificación válida cuando el proceso lo requiera. |
| RN-26 | Unidades de medida | Cada producto deberá utilizar unidades compatibles con su naturaleza y operaciones. |
| RN-27 | Productos inactivos | Los productos desactivados deberán conservar su información histórica y no estar disponibles para nuevas operaciones ordinarias. |
| RN-28 | Eliminación de productos relacionados | No deberán eliminarse físicamente productos cuya eliminación comprometa la integridad de registros históricos. |
| RN-29 | Importación de productos | Los registros importados deberán validarse antes de confirmar su incorporación. |
| RN-30 | Niveles de existencias | Los niveles mínimos, máximos y puntos de reposición deberán mantener una configuración coherente. |

**Requisitos relacionados:**

RF-26 a RF-37.

---

### 6.2. Movimientos y existencias

**Objetivo:**

Garantizar que las variaciones del inventario correspondan con operaciones válidas y trazables.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-31 | Cantidad de movimiento | Las cantidades de los movimientos deberán ser mayores que cero. |
| RN-32 | Disponibilidad para salidas | Las salidas ordinarias no deberán superar las existencias disponibles, salvo una política autorizada de stock negativo. |
| RN-33 | Confirmación de entradas | Las entradas confirmadas deberán incrementar las existencias correspondientes. |
| RN-34 | Confirmación de salidas | Las salidas confirmadas deberán disminuir las existencias correspondientes. |
| RN-35 | Identificación del movimiento | Cada movimiento deberá identificar su tipo, producto, cantidad, fecha y responsable. |
| RN-36 | Justificación de ajustes | Los ajustes de inventario deberán conservar el motivo de la modificación. |
| RN-37 | Reversión de movimientos | Las anulaciones deberán conservar la operación original y registrar la corrección correspondiente. |
| RN-38 | Movimientos pendientes | Los movimientos sin confirmar no deberán modificar las existencias físicas. |
| RN-39 | Registro de pérdidas | Las pérdidas deberán disminuir las existencias cuando corresponda y conservar su motivo. |
| RN-40 | Devoluciones | Las devoluciones deberán identificar su origen y generar los movimientos correspondientes. |
| RN-41 | Prevención de duplicados | Una misma operación confirmada no deberá afectar las existencias más de una vez. |

**Requisitos relacionados:**

RF-18 a RF-25.

---

### 6.3. Proveedores y compras

**Objetivo:**

Mantener la consistencia de las operaciones de adquisición y abastecimiento.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-42 | Proveedor válido | Las órdenes de compra deberán relacionarse con un proveedor válido. |
| RN-43 | Proveedores inactivos | Los proveedores desactivados deberán conservar su historial comercial. |
| RN-44 | Cantidades de compra | Las cantidades solicitadas deberán ser mayores que cero. |
| RN-45 | Órdenes de compra | La creación o aprobación de una orden de compra no deberá incrementar por sí sola las existencias físicas. |
| RN-46 | Recepción de mercancía | Las existencias deberán incrementarse al confirmar la recepción correspondiente. |
| RN-47 | Recepciones parciales | Las recepciones parciales deberán conservar las cantidades pendientes. |
| RN-48 | Exceso de recepción | Las cantidades recibidas por encima de las solicitadas deberán evaluarse según una política autorizada. |
| RN-49 | Cancelación de compras | La cancelación de una orden no deberá eliminar el historial de recepciones previamente confirmadas. |
| RN-50 | Devolución a proveedores | Las devoluciones deberán relacionarse con las operaciones correspondientes y actualizar el inventario. |
| RN-51 | Conservación de precios de compra | Los cambios de precios de proveedores no deberán alterar las condiciones históricas de compras confirmadas. |

**Requisitos relacionados:**

RF-38 a RF-52.

---

### 6.4. Materias primas e insumos

**Objetivo:**

Controlar las cantidades, disponibilidad y utilización de materiales en operaciones productivas.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-52 | Identificación de materiales | Los materiales deberán identificarse según su tipo y unidad de medida. |
| RN-53 | Consumo de materiales | El consumo confirmado deberá disminuir las existencias correspondientes. |
| RN-54 | Registro de consumo | Los consumos deberán conservar su relación con la operación que los originó. |
| RN-55 | Reserva de materiales | Las reservas deberán afectar la disponibilidad sin disminuir las existencias físicas. |
| RN-56 | Disponibilidad para reservas | Las reservas no deberán superar las existencias disponibles, salvo una política expresamente definida. |
| RN-57 | Conversión de unidades | Las conversiones deberán realizarse mediante factores válidos entre unidades compatibles. |
| RN-58 | Liberación de reservas | Las reservas canceladas o liberadas deberán restituir la disponibilidad correspondiente. |

**Requisitos relacionados:**

RF-53 a RF-59.

---

### 6.5. Productos terminados y producción

**Objetivo:**

Mantener la trazabilidad y consistencia de los procesos de transformación de materiales.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-59 | Fórmula de producción | Las fórmulas deberán identificar los materiales y cantidades requeridos. |
| RN-60 | Cantidad de producción | Las cantidades previstas de producción deberán ser mayores que cero. |
| RN-61 | Disponibilidad de materiales | El inicio de una orden deberá considerar la disponibilidad de los materiales requeridos. |
| RN-62 | Versionado de fórmulas | Los cambios de fórmulas no deberán alterar el historial de órdenes previamente ejecutadas. |
| RN-63 | Consumo real | Los consumos reales deberán diferenciarse de los consumos previstos. |
| RN-64 | Registro de producción | Las cantidades producidas y confirmadas deberán generar los movimientos de entrada correspondientes. |
| RN-65 | Prevención de doble contabilización | Los consumos y resultados registrados no deberán modificar las existencias más de una vez. |
| RN-66 | Desperdicios | Los desperdicios deberán registrarse indicando cantidades, materiales y motivos cuando corresponda. |
| RN-67 | Rendimiento de producción | El rendimiento deberá calcularse mediante una relación definida entre cantidades previstas y obtenidas. |
| RN-68 | Cancelación de órdenes | Las órdenes canceladas deberán gestionar las reservas y consumos existentes según su estado. |
| RN-69 | Estado de calidad | Los productos retenidos o rechazados no deberán estar disponibles para despachos ordinarios. |
| RN-70 | Origen de producción | Los productos terminados deberán conservar su relación con la orden de producción correspondiente. |

**Requisitos relacionados:**

RF-60 a RF-77.

**Observaciones:**

Las fórmulas, rendimientos, costos y reglas de transformación deberán adaptarse a los procesos productivos que gestione el sistema.

---

### 6.6. Almacenes, ubicaciones y reservas

**Objetivo:**

Mantener el control de existencias distribuidas en diferentes ubicaciones.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-71 | Pertenencia de almacenes | Cada almacén deberá pertenecer a una organización autorizada. |
| RN-72 | Identificación de ubicaciones | Las ubicaciones deberán relacionarse con el almacén correspondiente. |
| RN-73 | Existencias por ubicación | Las cantidades deberán conservarse de manera diferenciada según su ubicación. |
| RN-74 | Traslados válidos | Los traslados deberán identificar ubicaciones de origen y destino diferentes. |
| RN-75 | Conservación de existencias | Los traslados internos no deberán incrementar las existencias totales de la organización. |
| RN-76 | Existencias en tránsito | Las cantidades en tránsito no deberán contabilizarse simultáneamente como disponibles en origen y destino. |
| RN-77 | Disponibilidad de existencias | Las existencias disponibles deberán calcularse considerando reservas y demás restricciones aplicables. |
| RN-78 | Conteos físicos | Los conteos deberán conservar las cantidades verificadas, fecha y responsable. |
| RN-79 | Conciliación de inventario | Las diferencias entre existencias físicas y registradas deberán resolverse mediante operaciones autorizadas y trazables. |
| RN-80 | Desactivación de almacenes | Los almacenes con existencias u operaciones pendientes no deberán desactivarse sin gestionar previamente dichas dependencias. |

**Requisitos relacionados:**

RF-78 a RF-85.

---

### 6.7. Lotes, vencimientos y trazabilidad

**Objetivo:**

Garantizar el seguimiento de productos y materiales sujetos a control de lotes, vencimientos o identificación individual.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-81 | Identificación de lotes | Los lotes deberán identificarse de manera inequívoca dentro del contexto definido. |
| RN-82 | Coherencia de fechas | La fecha de vencimiento no deberá ser anterior a la fecha de fabricación cuando ambas se encuentren disponibles. |
| RN-83 | Movimientos por lote | Los movimientos de productos sujetos a control por lotes deberán identificar el lote correspondiente. |
| RN-84 | Productos vencidos | Los productos vencidos deberán bloquearse para operaciones ordinarias cuando la política del producto así lo establezca. |
| RN-85 | Lotes bloqueados | Los lotes bloqueados por motivos de calidad no deberán estar disponibles para consumo o despacho ordinario. |
| RN-86 | Trazabilidad de fabricación | Los lotes de materias primas utilizadas deberán poder relacionarse con los lotes de productos terminados correspondientes. |
| RN-87 | Rotación de existencias | La selección de lotes deberá respetar el criterio de rotación configurado. |
| RN-88 | Unicidad de números de serie | Los productos sujetos a identificación individual deberán utilizar números de serie únicos dentro del contexto definido. |

**Requisitos relacionados:**

RF-86 a RF-94.

---

### 6.8. Costos, precios y valoración

**Objetivo:**

Mantener la consistencia de los valores económicos relacionados con productos y operaciones.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-89 | Diferenciación de valores | El costo de adquisición deberá distinguirse del precio comercial o de venta. |
| RN-90 | Validez monetaria | Los costos y precios deberán respetar las condiciones numéricas definidas para cada operación. |
| RN-91 | Historial de precios | Las modificaciones relevantes de precios deberán conservar el valor anterior, nuevo valor y fecha. |
| RN-92 | Integridad de costos históricos | Las modificaciones de costos actuales no deberán alterar injustificadamente los valores históricos de operaciones confirmadas. |
| RN-93 | Moneda de operación | Los valores monetarios deberán identificar la moneda correspondiente cuando resulte aplicable. |
| RN-94 | Método de valoración | El inventario deberá valorarse mediante un método previamente definido y autorizado. |
| RN-95 | Costos de producción | Los costos de producción deberán calcularse utilizando los componentes y criterios establecidos. |
| RN-96 | Precisión y redondeo | Las operaciones monetarias deberán aplicar criterios de precisión y redondeo consistentes. |

**Requisitos relacionados:**

RF-95 a RF-101.

**Observaciones:**

Las reglas de valoración deberán validarse antes de utilizar los resultados con propósitos contables o financieros.

---

### 6.9. Reportes e indicadores

**Objetivo:**

Garantizar que los reportes representen de manera consistente la información empresarial.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-97 | Origen de información | Los reportes deberán generarse a partir de datos autorizados y fuentes definidas. |
| RN-98 | Períodos de consulta | Los intervalos de fechas deberán mantener una relación cronológica válida. |
| RN-99 | Operaciones confirmadas | Los indicadores operativos deberán diferenciar operaciones confirmadas, pendientes y canceladas. |
| RN-100 | Unidades compatibles | Las cantidades expresadas en unidades incompatibles no deberán agregarse directamente como una misma magnitud. |
| RN-101 | Consistencia de indicadores | Cada indicador deberá utilizar criterios de cálculo definidos y reproducibles. |
| RN-102 | Alcance empresarial | Los reportes deberán incluir únicamente información perteneciente al contexto autorizado. |

**Requisitos relacionados:**

RF-102 a RF-113.

---

### 6.10. Usuarios, roles y permisos

**Objetivo:**

Establecer condiciones para la administración de usuarios y las responsabilidades dentro del sistema.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-103 | Usuarios activos | Únicamente los usuarios autorizados y habilitados deberán acceder al sistema. |
| RN-104 | Asignación de roles | Los roles deberán asignarse mediante operaciones administrativas autorizadas. |
| RN-105 | Alcance de permisos | Cada usuario deberá operar únicamente dentro de los permisos establecidos. |
| RN-106 | Revocación de acceso | Los usuarios suspendidos o desactivados deberán perder el acceso correspondiente. |
| RN-107 | Responsabilidad de operaciones | Las operaciones relevantes deberán identificar al usuario responsable. |
| RN-108 | Invitaciones empresariales | Las invitaciones deberán asociarse con una organización y condiciones de acceso definidas. |
| RN-109 | Administración empresarial | Las operaciones de administración de usuarios deberán respetar el ámbito de la organización correspondiente. |

**Requisitos relacionados:**

RF-114 a RF-125.

---

### 6.11. Alertas y notificaciones

**Objetivo:**

Establecer las condiciones bajo las cuales el sistema deberá generar avisos relacionados con las operaciones empresariales.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-110 | Stock agotado | Un producto deberá identificarse como agotado cuando sus existencias físicas sean iguales a cero. |
| RN-111 | Exceso de existencias | Deberá generarse una condición de exceso cuando se supere el stock máximo configurado. |
| RN-112 | Proximidad de vencimiento | Los lotes deberán generar alertas según el período de anticipación configurado. |
| RN-113 | Abastecimiento pendiente | Las alertas de compras deberán considerar las órdenes y cantidades pendientes de recepción. |
| RN-114 | Materiales insuficientes | Las órdenes de producción deberán identificar necesidades de materiales no cubiertas. |
| RN-115 | Destinatarios autorizados | Las notificaciones empresariales deberán dirigirse únicamente a usuarios autorizados. |

**Requisitos relacionados:**

RF-126 a RF-133.

---

### 6.12. Auditoría e integraciones

**Objetivo:**

Conservar información relevante sobre las operaciones y los intercambios realizados con otros sistemas.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-116 | Registro de actividad | Las operaciones relevantes deberán conservar información sobre su ejecución. |
| RN-117 | Integridad de auditoría | Los usuarios ordinarios no deberán modificar ni eliminar registros de auditoría. |
| RN-118 | Protección de información registrada | Los registros no deberán incluir credenciales ni información sensible innecesaria. |
| RN-119 | Integraciones autorizadas | Los sistemas externos deberán acceder únicamente a recursos expresamente autorizados. |
| RN-120 | Validación de datos externos | La información recibida mediante integraciones deberá respetar las reglas de negocio aplicables. |
| RN-121 | Prevención de operaciones repetidas | Las solicitudes repetidas no deberán generar efectos empresariales duplicados cuando corresponda. |

**Requisitos relacionados:**

RF-134 a RF-146.

---

### 6.13. Gestión multiempresa

**Objetivo:**

Establecer condiciones para la operación independiente de múltiples organizaciones dentro de una misma plataforma.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-122 | Contexto empresarial | Cada operación sobre recursos empresariales deberá ejecutarse dentro de una organización autorizada. |
| RN-123 | Independencia de inventarios | Las existencias de una empresa deberán mantenerse diferenciadas de las demás organizaciones. |
| RN-124 | Pertenencia de usuarios | Los usuarios deberán contar con una asociación autorizada para acceder a una organización. |
| RN-125 | Roles por organización | Los permisos de un usuario deberán evaluarse según la organización en la que opere. |
| RN-126 | Configuración empresarial | Las preferencias operativas deberán aplicarse dentro del contexto correspondiente. |
| RN-127 | Exportación empresarial | Las organizaciones deberán poder acceder únicamente a las exportaciones de información autorizadas. |
| RN-128 | Cierre de organizaciones | El cierre de una organización deberá respetar las políticas de conservación, recuperación y eliminación de información. |
| RN-129 | Independencia de identificadores | Los identificadores comerciales podrán repetirse entre organizaciones cuando su unicidad esté definida por empresa. |

**Requisitos relacionados:**

RF-147 a RF-156.

---

### 6.14. Planes y suscripciones

**Objetivo:**

Establecer las condiciones comerciales relacionadas con la prestación del software como servicio.

| ID | Regla | Condición establecida |
|---|---|---|
| RN-130 | Derechos del plan | Las funcionalidades disponibles deberán corresponder con las condiciones del plan contratado. |
| RN-131 | Límites de utilización | Los límites deberán aplicarse según las condiciones comerciales vigentes. |
| RN-132 | Activación de planes | Los planes comerciales deberán activarse mediante procedimientos autorizados y estados válidos de contratación. |
| RN-133 | Cambio de plan | Los cambios deberán aplicar las condiciones comerciales previamente establecidas. |
| RN-134 | Cancelación del servicio | La cancelación no deberá provocar la eliminación inmediata e injustificada de los datos empresariales. |
| RN-135 | Estados de suscripción | El acceso comercial deberá considerar el estado de la suscripción y las políticas aplicables. |
| RN-136 | Historial comercial | Los cambios de plan y operaciones de pago deberán conservar la información histórica necesaria. |
| RN-137 | Prevención de pagos duplicados | Una misma operación de pago confirmada no deberá registrarse como múltiples pagos independientes. |
| RN-138 | Protección de datos de pago | La gestión de pagos deberá evitar el almacenamiento directo e innecesario de información financiera sensible. |

**Requisitos relacionados:**

RF-157 a RF-167.

**Observaciones:**

Las reglas comerciales definitivas deberán establecerse después de validar el modelo de negocio, los costos operativos y las condiciones aplicables al servicio.

---

## 7. Fórmulas y criterios de cálculo preliminares

Las siguientes expresiones representan modelos iniciales para comprender determinados procesos del inventario.

Su implementación definitiva deberá considerar unidades de medida, precisión, estados operativos y políticas empresariales.

### 7.1. Existencias después de una entrada

Stock resultante = stock anterior + cantidad recibida

### 7.2. Existencias después de una salida

Stock resultante = stock anterior - cantidad retirada

La operación deberá respetar las condiciones de disponibilidad aplicables.

### 7.3. Existencias disponibles

Stock disponible = stock físico - stock reservado - otras cantidades no disponibles

Las cantidades descontadas deberán corresponder a estados mutuamente excluyentes o evitar contabilizaciones duplicadas.

### 7.4. Cantidad pendiente de recepción

Cantidad pendiente = cantidad solicitada - cantidad recibida

Esta expresión representa el escenario simplificado de una orden sin modificaciones, devoluciones ni cancelaciones.

### 7.5. Identificación de stock bajo

Stock bajo = cantidad disponible <= stock mínimo

### 7.6. Valor estimado del inventario

Valor estimado = suma de las cantidades valoradas multiplicadas por sus costos unitarios correspondientes

El cálculo definitivo dependerá del método de valoración utilizado.

El precio de venta no deberá confundirse con el costo de adquisición.

### 7.7. Rendimiento respecto a la producción prevista

Rendimiento (%) = (cantidad obtenida / cantidad prevista) × 100

La cantidad prevista deberá ser mayor que cero y ambas cantidades deberán expresarse en unidades compatibles.

Este indicador no deberá confundirse con el rendimiento de transformación de materias primas.

### 7.8. Porcentaje de desperdicio

Desperdicio (%) = (cantidad desperdiciada / cantidad base definida) × 100

La cantidad base deberá establecerse según el proceso evaluado.

---

## 8. Relación con los requisitos

Las reglas de negocio podrán relacionarse con uno o varios requisitos funcionales y no funcionales.

| Regla | Requisitos relacionados |
|---|---|
| RN-19 — Unicidad del código de producto | RF-10, RF-12, RNF-07 |
| RN-22 — Identificación de stock bajo | RF-07, RF-17 |
| RN-32 — Disponibilidad para salidas | RF-19, RNF-27 |
| RN-46 — Recepción de mercancía | RF-48, RNF-27 |
| RN-55 — Reserva de materiales | RF-58 |
| RN-62 — Versionado de fórmulas | RF-66, RF-67 |
| RN-75 — Conservación de existencias | RF-81, RNF-27 |
| RN-86 — Trazabilidad de fabricación | RF-90 |
| RN-94 — Método de valoración | RF-99, RF-100, RNF-29 |
| RN-122 — Contexto empresarial | RF-147 a RF-156, RNF-38 |
| RN-130 — Derechos del plan | RF-166 |

Las relaciones aquí establecidas constituyen una base inicial para la futura matriz de trazabilidad.

Deberán revisarse conforme se detallen los requisitos y procesos correspondientes.

---

## 9. Implementación de las reglas de negocio

Las reglas de negocio deberán implementarse en los componentes responsables de garantizar el comportamiento del sistema.

En la versión actual, las validaciones se ejecutan principalmente mediante JavaScript del lado del cliente.

Durante la evolución hacia una arquitectura cliente-servidor, las reglas deberán aplicarse considerando las responsabilidades de cada componente.

### Frontend

- Validaciones iniciales de formularios.
- Presentación de mensajes.
- Retroalimentación inmediata.
- Representación del estado de las operaciones.
- Prevención de errores de interacción.

### Backend

- Validación definitiva de operaciones.
- Ejecución de la lógica de negocio.
- Verificación de permisos.
- Control de estados.
- Aplicación de políticas empresariales.
- Coordinación de operaciones transaccionales.

### Base de datos

- Restricciones de integridad.
- Restricciones de unicidad.
- Relaciones entre entidades.
- Consistencia transaccional.
- Conservación de información.

Las validaciones del frontend no deberán considerarse suficientes para garantizar el cumplimiento de las reglas de negocio en una aplicación empresarial.

Los mecanismos de seguridad e integridad deberán verificarse del lado del servidor y mediante los controles de persistencia aplicables.

---

## 10. Verificación de las reglas de negocio

El cumplimiento de las reglas deberá evaluarse mediante pruebas relacionadas con las operaciones que las utilizan.

Las pruebas deberán considerar:

- Operaciones válidas.
- Operaciones inválidas.
- Valores límite.
- Registros duplicados.
- Cantidades insuficientes.
- Cambios de estado.
- Excepciones autorizadas.
- Operaciones simultáneas.
- Consistencia de datos.
- Restricciones de acceso.
- Separación de información empresarial.

Los resultados deberán relacionarse con los casos de prueba y evidencias correspondientes.

---

## 11. Gestión y evolución de las reglas

Las reglas de negocio deberán mantenerse actualizadas durante todo el ciclo de vida del producto.

Su gestión deberá contemplar:

1. Identificación de la necesidad empresarial.
2. Registro preliminar de la regla.
3. Asignación de un identificador único.
4. Análisis de condiciones y restricciones.
5. Identificación de requisitos relacionados.
6. Definición de excepciones.
7. Validación con los participantes correspondientes.
8. Evaluación del impacto técnico y funcional.
9. Aprobación de la regla.
10. Implementación.
11. Verificación mediante pruebas.
12. Seguimiento y mantenimiento.

Los identificadores deberán conservarse durante la evolución de la documentación.

Las reglas descartadas no deberán reutilizarse con un significado diferente.

### 11.1. Documentación modular

Conforme aumente la complejidad de los procesos empresariales, las reglas podrán organizarse mediante especificaciones independientes por módulo o dominio.

El documento general conservará el catálogo de reglas y sus referencias.

Las reglas detalladas podrán almacenarse en un directorio `reglas/` cuando el volumen documental justifique esta separación.

Se deberá evitar mantener especificaciones duplicadas en diferentes documentos.

---

### 11.2. Plantilla de especificación de una regla de negocio

Las nuevas reglas detalladas podrán utilizar la siguiente estructura.

#### RN-XXX — Nombre de la regla

**Categoría o módulo:**

Proceso empresarial correspondiente.

**Descripción:**

Condición, política o restricción que deberá respetarse.

**Justificación:**

Motivo por el cual existe la regla.

**Alcance de aplicación:**

Operaciones, usuarios o módulos afectados.

**Estado de definición:** Propuesta.

**Tipo de aplicación:** Por determinar.

**Requisitos relacionados:**

- Identificadores de los requisitos correspondientes.

**Excepciones:**

- Condiciones autorizadas bajo las cuales podrá aplicarse un comportamiento diferente.

**Condiciones de verificación:**

- Escenarios utilizados para comprobar el cumplimiento de la regla.

**Referencias:**

- Casos de uso.
- Historias de usuario.
- Casos de prueba.
- Documentación relacionada.

**Observaciones:**

Consideraciones adicionales o decisiones pendientes.

---

## 12. Resumen general

| Categoría | Identificadores |
|---|---|
| Reglas transversales | RN-01 a RN-15 |
| Reglas de la versión actual | RN-16 a RN-23 |
| Gestión avanzada de productos | RN-24 a RN-30 |
| Movimientos y existencias | RN-31 a RN-41 |
| Proveedores y compras | RN-42 a RN-51 |
| Materias primas e insumos | RN-52 a RN-58 |
| Productos terminados y producción | RN-59 a RN-70 |
| Almacenes, ubicaciones y reservas | RN-71 a RN-80 |
| Lotes, vencimientos y trazabilidad | RN-81 a RN-88 |
| Costos, precios y valoración | RN-89 a RN-96 |
| Reportes e indicadores | RN-97 a RN-102 |
| Usuarios, roles y permisos | RN-103 a RN-109 |
| Alertas y notificaciones | RN-110 a RN-115 |
| Auditoría e integraciones | RN-116 a RN-121 |
| Gestión multiempresa | RN-122 a RN-129 |
| Planes y suscripciones | RN-130 a RN-138 |

El catálogo constituye una base preliminar para la evolución del dominio empresarial del Gestor de Inventarios.

La existencia de una regla documentada no implica que se encuentre implementada o validada.

---

## 13. Documentos relacionados

- [Ingeniería de requisitos](./README.md)
- [Requisitos funcionales](./requisitos-funcionales.md)
- [Requisitos no funcionales](./requisitos-no-funcionales.md)
- [Visión y alcance](../01-vision-alcance/vision-y-alcance.md)
- [Casos de uso](../03-casos-de-uso/casos-de-uso.md)
- [Historias de usuario](../04-historias-de-usuario/historias-de-usuario.md)
- [Diseño del sistema](../05-diseno/diseno.md)
- [Modelo de datos](../06-modelo-datos/modelo-datos.md)
- [Plan de pruebas](../07-pruebas/plan-pruebas.md)

---

**Gestor de Inventarios — Especificación de reglas de negocio**
