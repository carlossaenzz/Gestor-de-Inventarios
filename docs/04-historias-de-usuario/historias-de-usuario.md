# Historias de usuario — Gestor de Inventarios

## 1. Introducción

Las historias de usuario describen las necesidades y funcionalidades del sistema desde la perspectiva de las personas que utilizarán el Gestor de Inventarios.

Su propósito es expresar el valor esperado de cada funcionalidad, facilitando la comprensión de las necesidades del usuario, la planificación del desarrollo y la definición de criterios de aceptación.

Para su especificación se utilizará principalmente la siguiente estructura:

**Como [tipo de usuario], quiero [acción o capacidad], para [beneficio].**

Las historias de usuario podrán relacionarse con requisitos funcionales, requisitos no funcionales, reglas de negocio, casos de uso y casos de prueba.

Este documento contempla las funcionalidades correspondientes a la versión v1.0.0, las mejoras inmediatas y las necesidades preliminares asociadas con la evolución del producto hacia una plataforma de gestión de inventarios y operaciones empresariales, con posibilidad de ofrecerse mediante un modelo SaaS.

Las historias futuras deberán analizarse, priorizarse y especificarse progresivamente antes de su implementación.

## 2. Objetivos

- Comprender las necesidades de los usuarios.
- Identificar el valor esperado de las funcionalidades.
- Facilitar la planificación del producto.
- Orientar el desarrollo incremental del software.
- Establecer criterios de aceptación verificables.
- Facilitar la organización del backlog.
- Identificar dependencias funcionales y técnicas.
- Facilitar la estimación del esfuerzo.
- Mantener la trazabilidad con los requisitos.
- Facilitar el desarrollo individual y colaborativo.
- Favorecer la entrega progresiva de valor.
- Mantener la coherencia entre documentación, implementación y pruebas.

## 3. Estructura de las historias de usuario

Cada historia de usuario detallada podrá documentarse mediante los siguientes elementos:

- Identificador único.
- Nombre de la historia.
- Épica relacionada.
- Módulo funcional.
- Requisitos funcionales relacionados.
- Requisitos no funcionales relacionados.
- Reglas de negocio relacionadas.
- Casos de uso relacionados.
- Actor o tipo de usuario.
- Descripción de la historia.
- Prioridad.
- Estimación del esfuerzo.
- Estado de definición.
- Estado de implementación.
- Versión objetivo.
- Dependencias.
- Criterios de aceptación.
- Referencias y observaciones.

Las historias preliminares podrán documentarse inicialmente mediante tablas y desarrollarse posteriormente conforme sean seleccionadas para su implementación.

### 3.1. Identificación

Las historias de usuario utilizarán el prefijo HU seguido de un identificador numérico único.

Ejemplo: HU-01.

Los identificadores deberán mantenerse estables durante la evolución del proyecto.

Una historia de usuario podrá relacionarse con uno o varios requisitos funcionales y casos de uso.

No será obligatorio que los identificadores de las historias coincidan con los identificadores de los requisitos o casos de uso.

### 3.2. Prioridades

| Prioridad | Descripción |
|---|---|
| Alta | Historia necesaria para satisfacer una necesidad fundamental del producto. |
| Media | Historia que proporciona valor significativo y mejora la experiencia u operación. |
| Baja | Historia complementaria que podrá incorporarse posteriormente. |
| Por evaluar | Historia cuya prioridad todavía no ha sido determinada. |

La prioridad deberá considerar el valor proporcionado, las dependencias, los riesgos y las necesidades del producto.

### 3.3. Estados de definición

| Estado | Descripción |
|---|---|
| Propuesta | Historia identificada preliminarmente. |
| En análisis | Historia que se encuentra en proceso de especificación. |
| Aprobada | Historia validada e incorporada al alcance correspondiente. |
| Diferida | Historia cuya implementación ha sido aplazada. |
| Descartada | Historia excluida justificadamente del alcance. |

### 3.4. Estados de implementación

| Estado | Descripción |
|---|---|
| Pendiente | La funcionalidad todavía no ha sido implementada. |
| En desarrollo | La funcionalidad se encuentra en proceso de implementación. |
| Implementado | La funcionalidad se encuentra incorporada al sistema. |
| Verificado | Los criterios de aceptación han sido comprobados mediante pruebas. |
| Por verificar | Es necesario confirmar el comportamiento o implementación. |

Los estados de definición e implementación deberán gestionarse de manera independiente.

### 3.5. Estimación del esfuerzo

Las historias podrán estimarse mediante puntos de historia (Story Points).

Los puntos de historia representan una estimación relativa que considera:

- Cantidad de trabajo.
- Complejidad técnica.
- Incertidumbre.
- Dependencias.
- Riesgos.
- Esfuerzo de implementación y verificación.

Como referencia inicial podrá utilizarse una escala basada en la secuencia de Fibonacci.

| Puntos | Referencia orientativa |
|---|---|
| 1 | Trabajo sencillo y de baja incertidumbre. |
| 2 | Trabajo pequeño y claramente definido. |
| 3 | Trabajo de complejidad moderada. |
| 5 | Trabajo que requiere varias actividades relacionadas. |
| 8 | Trabajo complejo o con incertidumbre significativa. |
| 13 | Trabajo de alta complejidad que deberá evaluarse para su posible división. |

Los puntos no representan directamente horas o días de trabajo.

Las estimaciones podrán revisarse conforme aumente el conocimiento del producto y la experiencia de desarrollo.

Las estimaciones históricas no deberán interpretarse como mediciones reales del esfuerzo empleado.

---

## 4. Organización mediante épicas

Una épica representa un conjunto amplio de necesidades relacionadas con un objetivo funcional o empresarial.

Las épicas permiten agrupar historias de usuario y facilitar la organización del backlog del producto.

Se utilizará el prefijo EP para identificar las épicas.

### 4.1. Catálogo general de épicas

| ID | Épica | Alcance general |
|---|---|---|
| EP-01 | Acceso público | Presentación del producto y opciones de acceso. |
| EP-02 | Autenticación | Registro, inicio y cierre de sesión. |
| EP-03 | Dashboard | Indicadores, alertas y navegación. |
| EP-04 | Gestión de inventarios | Registro, consulta, actualización y eliminación de productos. |
| EP-05 | Movimientos de inventario | Entradas, salidas, ajustes e historial. |
| EP-06 | Gestión avanzada de productos | Categorías, unidades, SKU y variantes. |
| EP-07 | Proveedores | Administración y seguimiento de proveedores. |
| EP-08 | Compras y abastecimiento | Solicitudes, órdenes de compra y recepciones. |
| EP-09 | Materias primas e insumos | Disponibilidad, consumo y reservas de materiales. |
| EP-10 | Productos terminados | Control de productos obtenidos y disponibles. |
| EP-11 | Producción | Fórmulas, órdenes, consumos y resultados. |
| EP-12 | Almacenes y ubicaciones | Distribución y control de existencias. |
| EP-13 | Lotes y trazabilidad | Identificación, vencimientos y seguimiento de productos. |
| EP-14 | Costos y precios | Historial, valoración y control de valores monetarios. |
| EP-15 | Reportes e indicadores | Consulta y análisis de información empresarial. |
| EP-16 | Usuarios, roles y permisos | Autenticación segura y administración de accesos. |
| EP-17 | Alertas y notificaciones | Avisos relacionados con operaciones empresariales. |
| EP-18 | Auditoría | Registro y seguimiento de operaciones. |
| EP-19 | Integraciones | Comunicación con servicios y sistemas externos. |
| EP-20 | Gestión multiempresa | Administración independiente de organizaciones. |
| EP-21 | Planes y suscripciones | Condiciones comerciales del servicio SaaS. |
| EP-22 | Soporte y administración | Atención a usuarios y operación de la plataforma. |
| EP-23 | Experiencia de usuario | Personalización, preferencias y facilidad de utilización. |

Las épicas representan agrupaciones preliminares de trabajo.

Su orden de identificación no determina el orden de implementación.

La planificación deberá establecerse mediante el roadmap y el backlog del producto.

---

## 5. Historias de usuario actuales y mejoras inmediatas

Las historias de esta sección corresponden a las funcionalidades de la versión v1.0.0 y a las mejoras previstas para próximas actualizaciones.

Las estimaciones conservadas del documento original constituyen referencias iniciales y no mediciones del esfuerzo real.

### 5.1. Acceso público

#### HU-01 — Visualizar página de inicio

**Épica:** EP-01.

**Requisito funcional relacionado:** RF-01.

**Caso de uso relacionado:** CU-01.

**Requisitos no funcionales relacionados:** RNF-01, RNF-04, RNF-08.

**Prioridad:** Alta.

**Puntos estimados:** Por estimar.

**Estado de implementación:** Implementado.

**Historia:**

Como visitante, quiero conocer las características y beneficios del Gestor de Inventarios para determinar si la aplicación puede satisfacer mis necesidades.

**Criterios de aceptación:**

- La página de inicio deberá encontrarse disponible públicamente.
- Deberá mostrar información general sobre el producto.
- Deberá presentar sus principales beneficios.
- Deberá proporcionar acceso al formulario de registro.
- Deberá proporcionar acceso al inicio de sesión.
- La consulta de información pública no deberá requerir una cuenta.

---

### 5.2. Autenticación

#### HU-02 — Registrar cuenta

**Épica:** EP-02.

**Requisito funcional relacionado:** RF-02.

**Caso de uso relacionado:** CU-02.

**Reglas de negocio relacionadas:** RN-16, RN-17, RN-18.

**Requisitos no funcionales relacionados:** RNF-03, RNF-06, RNF-07.

**Prioridad:** Alta.

**Puntos estimados:** 5.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/registro.js` guarda la cuenta y limpia el formulario, pero solo muestra los resultados en consola y no redirige al login. El flujo completo sigue pendiente de verificación funcional.

**Historia:**

Como nuevo usuario, quiero crear una cuenta para poder acceder al sistema de gestión de inventarios.

**Criterios de aceptación:**

- El usuario puede acceder al formulario de registro.
- Se solicitan nombre, correo electrónico, nombre de usuario, contraseña y confirmación de contraseña.
- Los campos obligatorios son validados.
- El correo electrónico debe tener un formato válido.
- El correo electrónico no puede estar registrado previamente.
- El nombre de usuario no puede estar registrado previamente.
- La contraseña y su confirmación deben coincidir.
- La cuenta se almacena cuando los datos son válidos.
- El sistema informa el resultado del registro.
- Después del registro exitoso, el usuario puede iniciar sesión.
- Los registros inválidos no deberán generar nuevas cuentas.

**Observaciones:**

La versión actual utiliza almacenamiento local con fines demostrativos.

La gestión segura de cuentas deberá implementarse posteriormente mediante una arquitectura cliente-servidor.

---

#### HU-03 — Iniciar sesión

**Épica:** EP-02.

**Requisito funcional relacionado:** RF-03.

**Caso de uso relacionado:** CU-03.

**Requisitos no funcionales relacionados:** RNF-06, RNF-07.

**Prioridad:** Alta.

**Puntos estimados:** 5.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/login.js` compara las credenciales y crea la sesión, pero solo muestra los errores en consola. El login aplica `trim()` a la contraseña y el registro la guarda sin recortar. Esta diferencia provoca un defecto con los espacios al principio o al final de la contraseña, pendiente de corrección y prueba funcional.

**Historia:**

Como usuario registrado, quiero iniciar sesión con mis credenciales para acceder a las funcionalidades de gestión de inventarios.

**Criterios de aceptación:**

- El usuario puede ingresar su nombre de usuario y contraseña.
- Los campos obligatorios son validados.
- Las credenciales correctas permiten establecer una sesión local.
- Las credenciales incorrectas generan un mensaje de error.
- Las credenciales inválidas no permiten crear una sesión.
- Después de iniciar sesión correctamente, el usuario es dirigido al dashboard.

**Observaciones:**

El mecanismo de autenticación actual no constituye una solución de seguridad adecuada para entornos de producción.

---

#### HU-04 — Cerrar sesión

**Épica:** EP-02.

**Requisito funcional relacionado:** RF-04.

**Caso de uso relacionado:** CU-04.

**Requisitos no funcionales relacionados:** RNF-03, RNF-06.

**Prioridad:** Alta.

**Puntos estimados:** 2.

**Estado de implementación:** Implementado.

**Historia:**

Como usuario autenticado, quiero cerrar mi sesión para finalizar de manera controlada mi acceso al sistema.

**Criterios de aceptación:**

- Existe una opción visible para cerrar sesión.
- Al seleccionar la opción se elimina la sesión activa.
- El usuario es dirigido a la pantalla de inicio de sesión.
- El acceso ordinario posterior al dashboard requiere una nueva sesión.
- El cierre de sesión no elimina las cuentas ni los productos almacenados.

---

### 5.3. Dashboard

#### HU-05 — Visualizar dashboard

**Épica:** EP-03.

**Requisito funcional relacionado:** RF-05.

**Caso de uso relacionado:** CU-05.

**Requisitos no funcionales relacionados:** RNF-01, RNF-02, RNF-06, RNF-08.

**Prioridad:** Alta.

**Puntos estimados:** 3.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. El dashboard comprueba la sesión al cargar. Si no existe, `js/dashboard.js` intenta redirigir a `../login.html` desde `pages/dashboard.html`, pero ese archivo no existe. Además, el listado de alertas no se actualiza. El flujo completo sigue pendiente de verificación funcional.

**Historia:**

Como usuario autenticado, quiero visualizar un panel principal para acceder fácilmente a las funcionalidades del inventario.

**Criterios de aceptación:**

- El dashboard se muestra después de iniciar sesión correctamente.
- El sistema comprueba la existencia de una sesión activa.
- Si no existe una sesión activa, el usuario es dirigido al inicio de sesión.
- Se muestran las opciones de navegación disponibles.
- El usuario puede acceder a la sección de productos.
- El usuario puede consultar las alertas de inventario.
- Existe una opción para cerrar sesión.

---

#### HU-06 — Consultar indicadores del inventario

**Épica:** EP-03.

**Requisito funcional relacionado:** RF-06.

**Caso de uso relacionado:** CU-06.

**Reglas de negocio relacionadas:** RN-100, RN-101.

**Requisitos no funcionales relacionados:** RNF-01, RNF-02.

**Prioridad:** Alta.

**Puntos estimados:** Por estimar.

**Estado de implementación:** Pendiente.

**Historia:**

Como usuario autenticado, quiero consultar indicadores generales del inventario para conocer rápidamente su estado y facilitar la toma de decisiones.

**Criterios de aceptación:**

- El dashboard deberá mostrar el número total de productos registrados.
- Deberá mostrar las cantidades de existencias según las unidades aplicables.
- Deberá mostrar el número de productos con stock bajo.
- Podrá mostrar el valor estimado del inventario según el criterio de cálculo aprobado.
- Los indicadores deberán calcularse utilizando los datos almacenados.
- Los indicadores deberán actualizarse después de las operaciones que afecten sus resultados.
- Si no existen productos, deberán mostrarse valores iniciales coherentes.
- Los valores mostrados deberán corresponder con los datos del inventario.

**Observaciones:**

Los indicadores y sus fórmulas definitivas deberán validarse antes de iniciar la implementación.

El valor estimado no deberá presentarse como una valoración contable si no existe un modelo de costos definido.

---

#### HU-07 — Consultar alertas de stock bajo

**Épica:** EP-03.

**Requisito funcional relacionado:** RF-07.

**Caso de uso relacionado:** CU-07.

**Reglas de negocio relacionadas:** RN-21, RN-22.

**Requisitos no funcionales relacionados:** RNF-01, RNF-02.

**Prioridad:** Media.

**Puntos estimados:** 3.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` muestra «Stock bajo» en la tabla cuando `cantidad <= stockMinimo`. La sección `lowStockList` y los contadores de `pages/dashboard.html` todavía muestran contenido fijo. Su actualización está pendiente y el comportamiento no se ha verificado con pruebas funcionales.

**Historia:**

Como usuario autenticado, quiero identificar los productos con stock bajo para conocer cuáles requieren atención o reposición.

**Criterios de aceptación:**

- Los productos evaluados deberán disponer de un stock mínimo.
- El sistema compara la cantidad disponible con el stock mínimo.
- Los productos cuya cantidad sea igual o inferior al mínimo deberán identificarse visualmente.
- Los productos cuya cantidad supere el mínimo no deberán aparecer como alertas de stock bajo.
- Las alertas deberán actualizarse cuando se modifiquen las cantidades o los niveles mínimos.
- El usuario deberá poder consultar la información relevante de los productos detectados.
- Cuando no existan productos con stock bajo, deberá mostrarse un estado apropiado.

---

#### HU-08 — Visualizar información del usuario activo

**Épica:** EP-03.

**Requisito funcional relacionado:** RF-08.

**Caso de uso relacionado:** CU-08.

**Requisitos no funcionales relacionados:** RNF-01, RNF-06.

**Prioridad:** Media.

**Puntos estimados:** Por estimar.

**Estado de implementación:** Pendiente.

**Historia:**

Como usuario autenticado, quiero visualizar mi nombre o nombre de usuario dentro del dashboard para identificar la cuenta con la que estoy utilizando el sistema.

**Criterios de aceptación:**

- El sistema deberá recuperar la información de la sesión activa.
- Deberá identificar al usuario correspondiente.
- Deberá mostrar su nombre o nombre de usuario en la interfaz.
- La información deberá corresponder con la cuenta activa.
- No deberán mostrarse contraseñas ni credenciales sensibles.
- Una sesión inconsistente deberá gestionarse sin mostrar información de otra cuenta.

---

#### HU-09 — Identificar la sección activa del dashboard

**Épica:** EP-03.

**Requisito funcional relacionado:** RF-09.

**Caso de uso relacionado:** CU-09.

**Requisitos no funcionales relacionados:** RNF-01, RNF-12.

**Prioridad:** Media.

**Puntos estimados:** Por estimar.

**Estado de implementación:** Pendiente.

**Historia:**

Como usuario autenticado, quiero identificar visualmente la sección activa del dashboard para orientarme fácilmente durante la navegación.

**Criterios de aceptación:**

- La navegación deberá identificar visualmente la sección activa.
- El indicador deberá actualizarse cuando el usuario seleccione otra sección.
- No deberán mostrarse varias opciones como activas simultáneamente cuando representen secciones excluyentes.
- El comportamiento deberá mantener coherencia con el diseño del dashboard.
- El usuario deberá poder identificar la sección seleccionada.

---

### 5.4. Gestión de inventarios

#### HU-10 — Registrar producto

**Épica:** EP-04.

**Requisito funcional relacionado:** RF-10.

**Caso de uso relacionado:** CU-10.

**Reglas de negocio relacionadas:** RN-02, RN-19, RN-20, RN-21.

**Requisitos no funcionales relacionados:** RNF-03, RNF-07.

**Prioridad:** Alta.

**Puntos estimados:** 5.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` registra y guarda productos, pero no comprueba si el código ya existe. El formulario usa restricciones HTML para los campos obligatorios y numéricos; el guardado no repite estas validaciones ni muestra un mensaje de éxito. Falta completar estos comportamientos y verificar el flujo con pruebas funcionales.

**Historia:**

Como usuario autenticado, quiero registrar nuevos productos para mantener actualizado el inventario.

**Criterios de aceptación:**

- El sistema muestra un formulario para registrar productos.
- Se puede ingresar código, nombre, categoría, precio, cantidad y stock mínimo.
- Los campos obligatorios son validados.
- El código del producto debe ser único.
- El precio, la cantidad y el stock mínimo deben contener valores válidos.
- El producto se almacena cuando la información es válida.
- El nuevo producto aparece en el listado.
- El sistema informa el resultado de la operación.
- Los datos inválidos no deberán generar registros.

---

#### HU-11 — Consultar productos

**Épica:** EP-04.

**Requisito funcional relacionado:** RF-11.

**Caso de uso relacionado:** CU-11.

**Requisitos no funcionales relacionados:** RNF-01, RNF-02, RNF-03.

**Prioridad:** Alta.

**Puntos estimados:** 3.

**Estado de implementación:** Implementado.

**Historia:**

Como usuario autenticado, quiero visualizar los productos registrados para consultar el estado actual del inventario.

**Criterios de aceptación:**

- El sistema muestra un listado de productos.
- Se visualiza la información principal de cada producto.
- Los datos mostrados coinciden con los datos almacenados.
- El listado se actualiza después de registrar, editar o eliminar productos.
- Los productos permanecen disponibles después de recargar la página.
- Si no existen productos, se informa que el inventario está vacío.

---

#### HU-12 — Actualizar producto

**Épica:** EP-04.

**Requisito funcional relacionado:** RF-12.

**Caso de uso relacionado:** CU-12.

**Reglas de negocio relacionadas:** RN-02, RN-19, RN-20, RN-21.

**Requisitos no funcionales relacionados:** RNF-03, RNF-07.

**Prioridad:** Alta.

**Puntos estimados:** 5.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` permite editar y guardar productos, pero no comprueba códigos duplicados ni muestra un mensaje de éxito. Cancelar o cerrar el diálogo no restablece `productoEditandoId`, por lo que «Nuevo producto» conserva el estado de la edición anterior. El flujo completo sigue pendiente de verificación funcional.

**Historia:**

Como usuario autenticado, quiero modificar la información de un producto para mantener actualizados los datos del inventario.

**Criterios de aceptación:**

- Se puede seleccionar un producto existente.
- El sistema muestra los datos actuales.
- El usuario puede modificar la información permitida.
- Los nuevos datos son validados.
- No se permite utilizar un código perteneciente a otro producto.
- Los cambios válidos se almacenan correctamente.
- El listado refleja la nueva información.
- El sistema informa el resultado de la actualización.
- Si la actualización es rechazada, se conservan los datos anteriores.

---

#### HU-13 — Eliminar producto

**Épica:** EP-04.

**Requisito funcional relacionado:** RF-13.

**Caso de uso relacionado:** CU-13.

**Regla de negocio relacionada:** RN-23.

**Requisitos no funcionales relacionados:** RNF-03, RNF-07.

**Prioridad:** Alta.

**Puntos estimados:** 3.

**Estado de implementación:** Implementado.

**Historia:**

Como usuario autenticado, quiero eliminar productos que ya no necesito para mantener organizado el inventario.

**Criterios de aceptación:**

- El usuario puede seleccionar la opción de eliminar.
- El sistema solicita confirmación antes de realizar la operación.
- Si el usuario cancela, el producto permanece almacenado.
- Si el usuario confirma, el producto es eliminado.
- El producto desaparece del listado.
- La eliminación permanece después de recargar la aplicación.

**Observaciones:**

En futuras versiones deberán evaluarse políticas de desactivación y conservación de información histórica.

---

#### HU-14 — Buscar productos

**Épica:** EP-04.

**Requisito funcional relacionado:** RF-14.

**Caso de uso relacionado:** CU-14.

**Requisitos no funcionales relacionados:** RNF-01, RNF-02.

**Prioridad:** Alta.

**Puntos estimados:** 3.

**Estado de implementación:** Pendiente.

**Historia:**

Como usuario autenticado, quiero buscar productos por nombre o código para encontrarlos rápidamente dentro del inventario.

**Criterios de aceptación:**

- Existe un campo de búsqueda.
- Se puede buscar por nombre.
- Se puede buscar por código.
- Los resultados coincidentes se muestran al usuario.
- Los productos que no coincidan con la búsqueda no deberán mostrarse en los resultados.
- Si no existen coincidencias, el sistema informa al usuario.
- Al limpiar la búsqueda, se muestra nuevamente el listado completo.
- La búsqueda no modifica los datos almacenados.

---

#### HU-15 — Clasificar productos por categoría

**Épica:** EP-04.

**Requisito funcional relacionado:** RF-15.

**Caso de uso relacionado:** CU-15.

**Requisito no funcional relacionado:** RNF-07.

**Prioridad:** Media.

**Puntos estimados:** 3.

**Estado de implementación:** Implementado.

**Implementación identificada:** `js/productos.js` permite registrar, mostrar y editar la categoría como texto libre. No hay un catálogo independiente de categorías ni un filtro funcional. Este comportamiento sigue pendiente de verificación funcional.

**Historia:**

Como usuario autenticado, quiero asignar categorías a los productos para organizar mejor el inventario.

**Criterios de aceptación:**

- Se puede indicar una categoría al registrar un producto.
- La categoría queda asociada al producto.
- La categoría se almacena junto con los demás datos.
- La categoría aparece en el listado de productos.
- La categoría puede modificarse cuando se edita el producto.
- La asociación se conserva después de recargar la aplicación.

---

#### HU-16 — Filtrar productos por categoría

**Épica:** EP-04.

**Requisito funcional relacionado:** RF-16.

**Caso de uso relacionado:** CU-16.

**Requisitos no funcionales relacionados:** RNF-01, RNF-02.

**Prioridad:** Media.

**Puntos estimados:** Por estimar.

**Estado de implementación:** Pendiente.

**Dependencias:** RF-15, HU-15.

**Historia:**

Como usuario autenticado, quiero filtrar los productos por categoría para consultar únicamente aquellos que pertenecen a una clasificación determinada.

**Criterios de aceptación:**

- El sistema deberá proporcionar una opción de filtrado por categoría.
- El usuario podrá seleccionar una categoría disponible.
- El listado deberá mostrar los productos asociados a la categoría seleccionada.
- Si no existen productos coincidentes, el sistema deberá informar al usuario.
- El usuario podrá restablecer el filtro.
- Al restablecer el filtro deberá mostrarse el listado completo, siempre que no existan otros filtros activos.
- El filtrado no deberá modificar los datos almacenados.

---

#### HU-17 — Controlar existencias

**Épica:** EP-04.

**Requisito funcional relacionado:** RF-17.

**Caso de uso relacionado:** CU-17.

**Reglas de negocio relacionadas:** RN-02, RN-20.

**Requisitos no funcionales relacionados:** RNF-03, RNF-07.

**Prioridad:** Alta.

**Puntos estimados:** 3.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` permite editar y mostrar la cantidad. El formulario impide valores negativos mediante restricciones HTML, pero el guardado no repite esa validación. Las validaciones y la persistencia siguen pendientes de verificación funcional.

**Historia:**

Como usuario autenticado, quiero consultar y actualizar la cantidad disponible de cada producto para mantener el control de las existencias del inventario.

**Criterios de aceptación:**

- Cada producto almacena una cantidad.
- La cantidad aparece en el listado.
- La cantidad puede modificarse mediante la edición del producto.
- No se aceptan cantidades inválidas o negativas.
- La nueva cantidad se almacena correctamente.
- La información se conserva después de recargar la aplicación.
- Las alertas correspondientes deberán reflejar los cambios de existencias.

**Limitación actual:**

El control de existencias se realiza mediante la modificación directa de los productos.

En futuras versiones se incorporarán movimientos de inventario e historial de operaciones.

---

## 6. Historias de usuario preliminares para futuras etapas

Las historias de esta sección representan necesidades identificadas durante la planificación de la evolución empresarial del producto.

Su especificación detallada deberá realizarse progresivamente.

### Consideraciones generales

- Estado de definición: Propuesta.
- Estado de implementación: Pendiente.
- Prioridad: Por evaluar.
- Puntos estimados: Por estimar.
- Versión objetivo: Por definir.
- Actores definitivos: Por validar.

Las referencias a requisitos y casos de uso constituyen relaciones preliminares.

Algunas historias agrupan necesidades relacionadas y deberán dividirse en historias más pequeñas cuando sean seleccionadas para el desarrollo.

---

### 6.1. EP-05 — Movimientos de inventario

**Actor de referencia:** Operario o responsable de inventarios.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-18 | Quiero registrar entradas para mantener actualizadas las existencias recibidas. | RF-18, RF-25 | CU-18 |
| HU-19 | Quiero registrar salidas para controlar las cantidades retiradas. | RF-19, RF-25 | CU-19 |
| HU-20 | Quiero consultar el historial de movimientos para conocer las variaciones del inventario. | RF-20 | CU-20 |
| HU-21 | Quiero registrar ajustes para corregir diferencias de existencias. | RF-21 | CU-21 |
| HU-22 | Quiero registrar devoluciones y pérdidas para conservar información sobre las variaciones. | RF-22, RF-23 | CU-22, CU-23 |
| HU-23 | Quiero revertir movimientos incorrectos para corregir operaciones conservando su historial. | RF-24 | CU-24 |

### 6.2. EP-06 — Gestión avanzada de productos

**Actor de referencia:** Responsable de inventarios.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-24 | Quiero administrar categorías y subcategorías para organizar el catálogo. | RF-26, RF-27 | CU-25 |
| HU-25 | Quiero configurar unidades de medida para controlar cantidades correctamente. | RF-28 | CU-26 |
| HU-26 | Quiero utilizar SKU y códigos de barras para identificar productos. | RF-29, RF-30 | CU-27 |
| HU-27 | Quiero gestionar imágenes y variantes para diferenciar productos. | RF-31, RF-36 | CU-28 |
| HU-28 | Quiero desactivar productos para conservar su historial sin mantenerlos disponibles. | RF-32 | CU-29 |
| HU-29 | Quiero configurar niveles de existencias para mejorar el abastecimiento. | RF-33 | CU-30 |
| HU-30 | Quiero importar y exportar productos para gestionar grandes cantidades de información. | RF-34, RF-35 | CU-31, CU-32 |
| HU-31 | Quiero clasificar los productos por tipo para diferenciarlos según su utilización. | RF-37 | CU-33 |

### 6.3. EP-07 — Proveedores

**Actor de referencia:** Responsable de compras.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-32 | Quiero registrar y consultar proveedores para conocer mis fuentes de abastecimiento. | RF-38, RF-39 | CU-34, CU-35 |
| HU-33 | Quiero actualizar o desactivar proveedores para mantener vigente su información. | RF-40, RF-41 | CU-36, CU-37 |
| HU-34 | Quiero asociar productos a proveedores para identificar alternativas de suministro. | RF-42 | CU-38 |
| HU-35 | Quiero consultar el historial comercial y comparar precios para tomar decisiones de compra. | RF-43, RF-44 | CU-39, CU-40 |

### 6.4. EP-08 — Compras y abastecimiento

**Actor de referencia:** Responsable de compras o almacén.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-36 | Quiero registrar solicitudes de compra para comunicar necesidades de abastecimiento. | RF-45 | CU-41 |
| HU-37 | Quiero crear y administrar órdenes de compra para controlar las adquisiciones. | RF-46, RF-47 | CU-42, CU-43 |
| HU-38 | Quiero registrar recepciones completas o parciales para actualizar las existencias. | RF-48, RF-49 | CU-44 |
| HU-39 | Quiero consultar el historial de compras para realizar seguimiento a las adquisiciones. | RF-50 | CU-45 |
| HU-40 | Quiero registrar devoluciones a proveedores para controlar mercancías devueltas. | RF-51 | CU-46 |
| HU-41 | Quiero identificar necesidades de reposición para evitar faltantes de productos. | RF-52 | CU-47 |

### 6.5. EP-09 — Materias primas e insumos

**Actor de referencia:** Responsable de almacén o producción.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-42 | Quiero registrar materias primas e insumos para controlar los materiales utilizados. | RF-53, RF-56 | CU-48, CU-51 |
| HU-43 | Quiero consultar la disponibilidad de materiales para planificar operaciones. | RF-54 | CU-49 |
| HU-44 | Quiero registrar consumos y consultar su historial para conocer la utilización de materiales. | RF-55, RF-59 | CU-50, CU-54 |
| HU-45 | Quiero realizar conversiones de unidades para registrar cantidades correctamente. | RF-57 | CU-52 |
| HU-46 | Quiero reservar materiales para garantizar su disponibilidad en operaciones planificadas. | RF-58 | CU-53 |

### 6.6. EP-10 — Productos terminados

**Actor de referencia:** Responsable de producción o almacén.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-47 | Quiero registrar productos terminados y cantidades producidas para controlar sus existencias. | RF-60, RF-61 | CU-55, CU-56 |
| HU-48 | Quiero consultar la disponibilidad y origen de los productos terminados para realizar seguimiento. | RF-62, RF-63 | CU-57, CU-58 |
| HU-49 | Quiero registrar despachos para controlar las cantidades entregadas. | RF-64 | CU-59 |
| HU-50 | Quiero gestionar los estados de calidad para identificar productos aptos para su utilización. | RF-65 | CU-60 |

### 6.7. EP-11 — Producción

**Actor de referencia:** Responsable de producción.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-51 | Quiero configurar fórmulas y listas de materiales para definir los recursos necesarios. | RF-66, RF-67 | CU-61 |
| HU-52 | Quiero crear órdenes de producción para planificar las cantidades que se fabricarán. | RF-68 | CU-62 |
| HU-53 | Quiero verificar la disponibilidad de materiales para identificar faltantes antes de producir. | RF-69 | CU-63 |
| HU-54 | Quiero gestionar los estados de las órdenes para realizar seguimiento a la producción. | RF-70 | CU-64 |
| HU-55 | Quiero registrar los consumos reales y resultados para controlar la transformación de materiales. | RF-71, RF-72 | CU-65, CU-66 |
| HU-56 | Quiero registrar desperdicios para identificar pérdidas durante la producción. | RF-73 | CU-67 |
| HU-57 | Quiero consultar el rendimiento y costo de producción para evaluar su eficiencia. | RF-74, RF-75 | CU-68, CU-69 |
| HU-58 | Quiero consultar el historial de producción para analizar operaciones anteriores. | RF-76 | CU-70 |
| HU-59 | Quiero planificar las necesidades de materiales para anticipar requerimientos de producción. | RF-77 | CU-71 |

### 6.8. EP-12 — Almacenes y ubicaciones

**Actor de referencia:** Supervisor u operario de almacén.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-60 | Quiero administrar almacenes y ubicaciones para organizar físicamente el inventario. | RF-78, RF-79 | CU-72, CU-73 |
| HU-61 | Quiero consultar existencias por ubicación para conocer dónde se encuentran los productos. | RF-80 | CU-74 |
| HU-62 | Quiero trasladar productos entre almacenes para controlar su distribución. | RF-81, RF-82 | CU-75 |
| HU-63 | Quiero gestionar reservas para evitar comprometer las mismas existencias varias veces. | RF-83 | CU-76 |
| HU-64 | Quiero realizar conteos físicos para conocer las cantidades reales. | RF-84 | CU-77 |
| HU-65 | Quiero conciliar diferencias para mantener la consistencia del inventario. | RF-85 | CU-78 |

### 6.9. EP-13 — Lotes y trazabilidad

**Actor de referencia:** Responsable de inventarios, producción o calidad.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-66 | Quiero registrar lotes y fechas para identificar grupos de productos. | RF-86, RF-87, RF-88 | CU-79 |
| HU-67 | Quiero consultar la trazabilidad de los lotes para conocer su origen y movimientos. | RF-89, RF-90 | CU-80 |
| HU-68 | Quiero identificar productos próximos a vencer para reducir pérdidas. | RF-91 | CU-81 |
| HU-69 | Quiero bloquear lotes para evitar el uso de productos no autorizados. | RF-92 | CU-82 |
| HU-70 | Quiero configurar criterios de rotación para seleccionar adecuadamente las existencias. | RF-93 | CU-83 |
| HU-71 | Quiero gestionar números de serie para identificar unidades individuales. | RF-94 | CU-84 |

### 6.10. EP-14 — Costos y precios

**Actor de referencia:** Responsable de inventarios o administración.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-72 | Quiero registrar costos y precios de referencia para conocer los valores de los productos. | RF-95, RF-96 | CU-85, CU-86 |
| HU-73 | Quiero consultar el historial de costos y precios para analizar sus variaciones. | RF-97, RF-98 | CU-87 |
| HU-74 | Quiero consultar la valoración del inventario para conocer su valor según el método definido. | RF-99, RF-100 | CU-88, CU-89 |
| HU-75 | Quiero analizar las variaciones de costos para identificar cambios relevantes. | RF-101 | CU-90 |

### 6.11. EP-15 — Reportes e indicadores

**Actor de referencia:** Supervisor o responsable de administración.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-76 | Quiero generar reportes de existencias y movimientos para conocer el comportamiento del inventario. | RF-102, RF-103 | CU-91, CU-92 |
| HU-77 | Quiero generar reportes de valoración y compras para analizar los recursos económicos. | RF-104, RF-105 | CU-93, CU-94 |
| HU-78 | Quiero generar reportes de producción y pérdidas para evaluar los resultados operativos. | RF-106, RF-107 | CU-95, CU-96 |
| HU-79 | Quiero analizar la rotación y los productos sin movimiento para mejorar la gestión del inventario. | RF-108, RF-109 | CU-97 |
| HU-80 | Quiero consultar indicadores y comparar períodos para evaluar el desempeño empresarial. | RF-110, RF-113 | CU-98 |
| HU-81 | Quiero filtrar y exportar reportes para utilizar la información en otros procesos. | RF-111, RF-112 | CU-99, CU-100 |

### 6.12. EP-16 — Usuarios, roles y permisos

**Actores de referencia:** Usuario y administrador autorizado.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-82 | Como usuario, quiero autenticarme mediante un mecanismo seguro para proteger el acceso a mi cuenta. | RF-114, RF-115, RF-124 | CU-101 |
| HU-83 | Como usuario, quiero recuperar o cambiar mi contraseña para mantener el acceso a mi cuenta. | RF-116, RF-117 | CU-102, CU-103 |
| HU-84 | Como usuario, quiero actualizar mi perfil y verificar mi correo para mantener vigente mi información. | RF-118, RF-119 | CU-104, CU-105 |
| HU-85 | Como administrador, quiero invitar y administrar usuarios para gestionar el acceso de los colaboradores. | RF-120, RF-121 | CU-106, CU-107 |
| HU-86 | Como administrador, quiero gestionar roles y permisos para establecer responsabilidades de acceso. | RF-122, RF-123 | CU-108 |
| HU-87 | Como usuario, quiero disponer de mecanismos adicionales de autenticación para proteger mi cuenta. | RF-125 | CU-109 |

### 6.13. EP-17 — Alertas y notificaciones

**Actor de referencia:** Usuario autorizado.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-88 | Quiero configurar alertas para recibir información relevante sobre las operaciones. | RF-126 | CU-110 |
| HU-89 | Quiero recibir alertas de agotamiento y exceso de existencias para gestionar oportunamente el inventario. | RF-127, RF-128 | CU-111 |
| HU-90 | Quiero recibir alertas de vencimiento para reducir pérdidas de productos. | RF-129 | CU-112 |
| HU-91 | Quiero recibir alertas de compras y producción para identificar operaciones pendientes o necesidades de materiales. | RF-130, RF-131 | CU-113 |
| HU-92 | Quiero administrar mis notificaciones para consultar y configurar los avisos recibidos. | RF-132, RF-133 | CU-114 |

### 6.14. EP-18 — Auditoría

**Actor de referencia:** Administrador o supervisor autorizado.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-93 | Quiero consultar las actividades de los usuarios para conocer las operaciones realizadas. | RF-134, RF-135 | CU-115 |
| HU-94 | Quiero consultar el historial de modificaciones para identificar cambios en la información. | RF-136 | CU-116 |
| HU-95 | Quiero consultar los eventos de autenticación para identificar situaciones relevantes de acceso. | RF-137 | CU-117 |
| HU-96 | Quiero filtrar y exportar registros de auditoría para facilitar las revisiones. | RF-138, RF-139 | CU-118, CU-119 |

### 6.15. EP-19 — Integraciones

**Actores de referencia:** Administrador técnico y sistemas externos autorizados.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-97 | Quiero acceder a servicios documentados de integración para conectar otras aplicaciones con el inventario. | RF-140, RF-141 | CU-120, CU-121 |
| HU-98 | Quiero utilizar lectores de códigos para agilizar la identificación de productos. | RF-142 | CU-122 |
| HU-99 | Quiero intercambiar información con sistemas externos para reducir registros manuales repetitivos. | RF-143, RF-144 | CU-123 |
| HU-100 | Quiero consultar la actividad de las integraciones para identificar errores de intercambio. | RF-145 | CU-124 |
| HU-101 | Quiero migrar información existente para facilitar la incorporación de nuevos inventarios. | RF-146 | CU-125 |

### 6.16. EP-20 — Gestión multiempresa

**Actores de referencia:** Administrador de empresa, administrador de plataforma y usuario autorizado.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-102 | Como administrador, quiero registrar y configurar una organización para gestionar sus operaciones. | RF-147, RF-148, RF-153 | CU-126, CU-127 |
| HU-103 | Como administrador, quiero asociar usuarios y permisos a una organización para controlar sus accesos. | RF-149, RF-150 | CU-128 |
| HU-104 | Como usuario, quiero seleccionar una organización autorizada para operar en el contexto correspondiente. | RF-151 | CU-129 |
| HU-105 | Como administrador de empresa, quiero gestionar sucursales para organizar las operaciones empresariales. | RF-152 | CU-130 |
| HU-106 | Como administrador de plataforma, quiero gestionar el estado de las organizaciones para controlar su disponibilidad. | RF-154 | CU-131 |
| HU-107 | Como administrador de empresa, quiero exportar mi información y solicitar el cierre de la organización para mantener el control de sus datos. | RF-155, RF-156 | CU-132, CU-133 |

### 6.17. EP-21 — Planes y suscripciones

**Actores de referencia:** Administrador de plataforma y responsable de contratación del servicio.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-108 | Como administrador de plataforma, quiero gestionar los planes para establecer las condiciones comerciales del servicio. | RF-157 | CU-134 |
| HU-109 | Como responsable de una empresa, quiero consultar los planes disponibles para seleccionar el más adecuado. | RF-158 | CU-135 |
| HU-110 | Como responsable de una empresa, quiero activar un plan gratuito para comenzar a utilizar el servicio. | RF-159 | CU-136 |
| HU-111 | Como responsable de una empresa, quiero contratar una suscripción para acceder a capacidades adicionales. | RF-160, RF-163 | CU-137 |
| HU-112 | Como responsable de una empresa, quiero cambiar o cancelar mi plan para ajustar el servicio a mis necesidades. | RF-161, RF-162 | CU-138, CU-139 |
| HU-113 | Como responsable de una empresa, quiero consultar mi historial de pagos para controlar los gastos del servicio. | RF-164 | CU-140 |
| HU-114 | Como responsable de una empresa, quiero conocer las funcionalidades y límites de mi plan para gestionar su utilización. | RF-165, RF-166 | CU-141 |
| HU-115 | Como responsable de una empresa, quiero recibir notificaciones de suscripción para conocer cambios relevantes del servicio. | RF-167 | CU-142 |

### 6.18. EP-22 — Soporte y administración de plataforma

**Actores de referencia:** Usuario y administrador de plataforma.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-116 | Como usuario, quiero solicitar soporte y consultar documentación de ayuda para resolver dificultades. | RF-168, RF-169 | CU-143, CU-144 |
| HU-117 | Como usuario, quiero reportar errores y enviar sugerencias para contribuir a la mejora del producto. | RF-170, RF-171 | CU-145, CU-146 |
| HU-118 | Como usuario, quiero consultar el estado del servicio para conocer posibles interrupciones. | RF-172 | CU-147 |
| HU-119 | Como administrador de plataforma, quiero supervisar organizaciones, planes y actividad para gestionar la operación del servicio. | RF-173, RF-174 | CU-148 |
| HU-120 | Como usuario, quiero conocer las actualizaciones del producto para aprovechar nuevas funcionalidades. | RF-175 | CU-149 |

### 6.19. EP-23 — Experiencia de usuario

**Actor de referencia:** Usuario autenticado.

| ID | Historia de usuario | Requisitos | Casos de uso |
|---|---|---|---|
| HU-121 | Quiero visualizar la fecha y hora para disponer de una referencia temporal dentro del sistema. | RF-176 | CU-150 |
| HU-122 | Quiero personalizar la apariencia para adaptar la interfaz a mis preferencias. | RF-177 | CU-151 |
| HU-123 | Quiero personalizar el dashboard para consultar los indicadores más relevantes. | RF-178 | CU-152 |
| HU-124 | Quiero configurar preferencias regionales para visualizar fechas, números y valores adecuadamente. | RF-179 | CU-153 |
| HU-125 | Quiero realizar búsquedas globales para localizar información entre diferentes módulos. | RF-180 | CU-154 |
| HU-126 | Quiero disponer de una guía inicial para aprender a utilizar el sistema. | RF-181 | CU-155 |
| HU-127 | Quiero guardar vistas y filtros para agilizar consultas frecuentes. | RF-182 | CU-156 |

---

## 7. Gestión del backlog del producto

El backlog del producto constituye una lista ordenada y evolutiva de necesidades, funcionalidades, mejoras, correcciones y actividades relacionadas con el producto.

Las historias documentadas servirán como referencia para la construcción y mantenimiento del backlog.

El backlog podrá gestionarse mediante herramientas como:

- Trello.
- GitHub Issues.
- GitHub Projects.
- Otras herramientas de gestión de proyectos.

La herramienta utilizada deberá facilitar la identificación, priorización, asignación, seguimiento y revisión del trabajo.

### 7.1. Tipos de elementos del backlog

| Tipo | Responsabilidad |
|---|---|
| Epic | Agrupar necesidades amplias relacionadas con un objetivo. |
| User Story | Representar una necesidad concreta del usuario. |
| Task | Representar una actividad funcional o técnica. |
| Subtask | Dividir una actividad en unidades de trabajo menores. |
| Bug | Registrar un defecto del software. |
| Spike | Investigar una incertidumbre técnica o funcional. |
| Improvement | Registrar una oportunidad de mejora. |
| Technical Debt | Registrar trabajo necesario para reducir deuda técnica. |

Los elementos técnicos no deberán convertirse obligatoriamente en historias de usuario cuando no exista una necesidad directa expresada desde la perspectiva de un usuario.

### 7.2. Refinamiento del backlog

El refinamiento consiste en revisar y preparar los elementos del backlog para facilitar su futura implementación.

Podrá incluir:

- Aclarar necesidades.
- Revisar requisitos relacionados.
- Validar reglas de negocio.
- Identificar dependencias.
- Definir criterios de aceptación.
- Revisar estimaciones.
- Dividir historias demasiado amplias.
- Evaluar riesgos.
- Establecer prioridades.
- Identificar tareas técnicas.
- Actualizar la documentación correspondiente.

El refinamiento deberá realizarse progresivamente, priorizando las funcionalidades próximas a desarrollarse.

No será necesario refinar anticipadamente todo el catálogo.

### 7.3. Priorización del trabajo

La priorización deberá considerar:

- Valor proporcionado al usuario.
- Necesidades empresariales.
- Dependencias funcionales y técnicas.
- Riesgos.
- Seguridad e integridad de información.
- Complejidad de implementación.
- Recursos disponibles.
- Objetivos de aprendizaje.
- Objetivos de cada versión.
- Planificación establecida en el roadmap.

Las prioridades podrán modificarse conforme evolucionen las necesidades del producto.

---

## 8. Criterios de calidad de las historias de usuario

Las historias podrán evaluarse mediante el modelo INVEST.

| Principio | Significado | Condición esperada |
|---|---|---|
| Independent | Independiente | Reducir dependencias innecesarias entre historias. |
| Negotiable | Negociable | Permitir revisar la solución durante el análisis. |
| Valuable | Valiosa | Proporcionar valor a un usuario o participante interesado. |
| Estimable | Estimable | Disponer de información suficiente para estimar el esfuerzo. |
| Small | Pequeña | Mantener un alcance manejable para su implementación. |
| Testable | Verificable | Disponer de criterios que permitan comprobar su cumplimiento. |

Estos principios servirán como orientación para el refinamiento.

Las dependencias inevitables deberán documentarse y gestionarse durante la planificación.

Las historias demasiado amplias podrán dividirse en historias menores que proporcionen valor verificable.

---

## 9. Criterios de preparación y finalización

### 9.1. Definition of Ready (DoR)

La definición de preparación establece las condiciones orientativas que deberá satisfacer una historia antes de iniciar su desarrollo.

Una historia podrá considerarse preparada cuando:

- Su objetivo se encuentre claramente definido.
- El beneficio esperado sea comprensible.
- Los requisitos relacionados estén identificados.
- Las reglas de negocio aplicables hayan sido revisadas.
- Los criterios de aceptación sean verificables.
- Las dependencias principales estén identificadas.
- Los riesgos relevantes hayan sido considerados.
- Su alcance sea manejable.
- Exista información técnica suficiente.
- Se encuentre priorizada dentro del backlog.

La estimación deberá incorporarse cuando resulte útil para la planificación.

Las condiciones podrán ajustarse según la naturaleza de la historia.

### 9.2. Definition of Done (DoD)

La definición de finalización establece las condiciones generales que deberán satisfacer los elementos de trabajo antes de considerarse terminados.

Una historia podrá considerarse finalizada cuando:

- La funcionalidad haya sido implementada.
- Los criterios de aceptación hayan sido satisfechos.
- Las reglas de negocio aplicables hayan sido respetadas.
- Los requisitos no funcionales correspondientes hayan sido considerados y verificados según su alcance.
- Las pruebas necesarias hayan sido ejecutadas satisfactoriamente.
- No existan defectos bloqueantes conocidos.
- El código respete los estándares del proyecto.
- Se haya realizado la revisión correspondiente.
- La documentación relacionada se encuentre actualizada.
- Las validaciones automatizadas disponibles hayan finalizado correctamente.
- Los cambios se encuentren integrados según el flujo de trabajo establecido.

La publicación en producción deberá gestionarse conforme a la planificación de versiones.

La finalización de una historia no implica necesariamente su publicación inmediata.

Estas definiciones deberán ajustarse conforme evolucionen la metodología, el equipo y la infraestructura del proyecto.

---

## 10. Criterios de aceptación

Los criterios de aceptación establecen condiciones específicas que deberá satisfacer una historia de usuario.

Deberán ser:

- Claros.
- Comprensibles.
- Relevantes.
- Verificables.
- Consistentes con los requisitos.
- Independientes de detalles técnicos innecesarios.

Podrán expresarse mediante listas de condiciones o escenarios estructurados.

### 10.1. Formato Dado, Cuando, Entonces

Cuando resulte conveniente, podrán utilizarse escenarios basados en la estructura Given, When, Then.

- Dado: establece el contexto inicial.
- Cuando: describe la acción o evento.
- Entonces: establece el comportamiento esperado.

Ejemplo correspondiente a HU-07 y RN-22:

**Escenario 1 — Producto con stock bajo**

- Dado que existe un producto con una cantidad de 5 unidades y un stock mínimo de 10 unidades.
- Cuando el usuario consulta las alertas del inventario.
- Entonces el producto deberá aparecer en la sección de stock bajo.

**Escenario 2 — Cantidad igual al stock mínimo**

- Dado que existe un producto con una cantidad de 10 unidades y un stock mínimo de 10 unidades.
- Cuando el usuario consulta las alertas del inventario.
- Entonces el producto deberá aparecer en la sección de stock bajo.

**Escenario 3 — Producto con stock suficiente**

- Dado que existe un producto con una cantidad de 20 unidades y un stock mínimo de 10 unidades.
- Cuando el usuario consulta las alertas del inventario.
- Entonces el producto no deberá aparecer en la sección de stock bajo.

Este formato podrá utilizarse posteriormente como referencia para pruebas de aceptación y prácticas relacionadas con BDD (Behavior-Driven Development).

Su utilización no implica que exista actualmente una infraestructura de automatización BDD.

---

## 11. División de historias en tareas técnicas

Las historias seleccionadas para el desarrollo podrán dividirse en actividades técnicas según las necesidades de implementación.

Ejemplo de planificación correspondiente a HU-18 — Registrar entrada de inventario:

**Análisis:**

- Revisar el requisito RF-18.
- Consultar el caso de uso CU-18.
- Identificar las reglas RN-31, RN-33 y RN-35.
- Definir los criterios de aceptación.
- Evaluar las dependencias.

**Diseño:**

- Diseñar la interfaz de registro de entradas.
- Definir el modelo de datos del movimiento.
- Establecer el comportamiento esperado de la operación.

**Frontend:**

- Implementar el formulario.
- Implementar las validaciones de interfaz.
- Mostrar mensajes y resultados de la operación.

**Backend, cuando corresponda:**

- Implementar el servicio de registro de entradas.
- Validar los datos recibidos.
- Aplicar las reglas de negocio.
- Garantizar la consistencia de las operaciones.

**Persistencia:**

- Definir la estructura de almacenamiento.
- Registrar el movimiento.
- Actualizar las existencias de manera consistente.

**Pruebas:**

- Comprobar entradas válidas.
- Comprobar cantidades inválidas.
- Verificar la actualización de existencias.
- Verificar la conservación del historial.
- Evaluar operaciones duplicadas y simultáneas cuando corresponda.

**Documentación:**

- Actualizar las especificaciones correspondientes.
- Registrar los resultados de las pruebas.
- Actualizar la trazabilidad.

Esta división constituye un ejemplo preliminar.

Las tareas definitivas deberán establecerse según la arquitectura y el alcance aprobado para la funcionalidad.

---

## 12. Estrategia de documentación modular

Conforme aumente la cantidad y complejidad de las historias de usuario, podrán desarrollarse especificaciones independientes por módulos.

El documento general conservará:

- Catálogo de épicas.
- Catálogo de historias.
- Identificadores.
- Referencias principales.
- Principios generales de gestión.

Las historias detalladas podrán trasladarse progresivamente a archivos independientes dentro del directorio `modulos/`.

La estructura prevista será:

```text
04-historias-de-usuario/
├── historias-de-usuario.md
│
└── modulos/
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

Los archivos se crearán progresivamente cuando su volumen o complejidad lo justifique.

La reorganización documental no deberá generar duplicaciones ni modificar los identificadores existentes.

---

## 13. Plantilla de especificación de historias de usuario

Las nuevas historias detalladas podrán utilizar la siguiente estructura.

### HU-XXX — Nombre de la historia

**Épica:** EP-XXX.

**Módulo:**

Módulo funcional correspondiente.

**Requisitos funcionales relacionados:**

- RF-XXX.

**Requisitos no funcionales relacionados:**

- RNF-XXX.

**Reglas de negocio relacionadas:**

- RN-XXX.

**Casos de uso relacionados:**

- CU-XXX.

**Prioridad:** Por evaluar.

**Puntos estimados:** Por estimar.

**Estado de definición:** Propuesta.

**Estado de implementación:** Pendiente.

**Versión objetivo:** Por definir.

**Historia:**

Como [tipo de usuario], quiero [acción o capacidad], para [beneficio].

**Dependencias:**

- Requisitos.
- Historias.
- Componentes.
- Decisiones pendientes.

**Criterios de aceptación:**

- Condiciones verificables que deberá satisfacer la funcionalidad.

**Escenarios de aceptación:**

Escenarios principales, alternativos o de excepción cuando corresponda.

**Referencias:**

- Casos de prueba.
- Diagramas.
- Tareas de desarrollo.
- Issues o tarjetas del backlog.
- Decisiones técnicas.

**Observaciones:**

Restricciones, excepciones o consideraciones adicionales.

---

## 14. Trazabilidad

Las historias de usuario deberán mantener relaciones con los elementos correspondientes del ciclo de vida del software.

Estas relaciones podrán incluir:

- Épicas.
- Requisitos funcionales.
- Requisitos no funcionales.
- Reglas de negocio.
- Casos de uso.
- Casos de prueba.
- Componentes de software.
- Tareas de desarrollo.
- Pull requests.
- Versiones del producto.

La matriz de trazabilidad general se mantendrá como un documento independiente dentro de la sección de ingeniería de requisitos.

Ubicación prevista:

`docs/02-requisitos/matriz-trazabilidad.md`

La matriz deberá elaborarse y mantenerse actualizada conforme se consoliden los documentos y las relaciones correspondientes.

---

## 15. Resumen general

| Épica | Historias de usuario | Horizonte |
|---|---|---|
| EP-01 — Acceso público | HU-01 | Actual |
| EP-02 — Autenticación | HU-02 a HU-04 | Actual |
| EP-03 — Dashboard | HU-05 a HU-09 | Actual y corto plazo |
| EP-04 — Gestión de inventarios | HU-10 a HU-17 | Actual y corto plazo |
| EP-05 — Movimientos | HU-18 a HU-23 | Futuro |
| EP-06 — Productos avanzados | HU-24 a HU-31 | Futuro |
| EP-07 — Proveedores | HU-32 a HU-35 | Futuro |
| EP-08 — Compras | HU-36 a HU-41 | Futuro |
| EP-09 — Materias primas | HU-42 a HU-46 | Futuro |
| EP-10 — Productos terminados | HU-47 a HU-50 | Futuro |
| EP-11 — Producción | HU-51 a HU-59 | Futuro |
| EP-12 — Almacenes | HU-60 a HU-65 | Futuro |
| EP-13 — Lotes y trazabilidad | HU-66 a HU-71 | Futuro |
| EP-14 — Costos y precios | HU-72 a HU-75 | Futuro |
| EP-15 — Reportes | HU-76 a HU-81 | Futuro |
| EP-16 — Usuarios y permisos | HU-82 a HU-87 | Futuro |
| EP-17 — Notificaciones | HU-88 a HU-92 | Futuro |
| EP-18 — Auditoría | HU-93 a HU-96 | Futuro |
| EP-19 — Integraciones | HU-97 a HU-101 | Futuro |
| EP-20 — Multiempresa | HU-102 a HU-107 | Futuro |
| EP-21 — Suscripciones | HU-108 a HU-115 | Futuro |
| EP-22 — Soporte y administración | HU-116 a HU-120 | Futuro |
| EP-23 — Experiencia de usuario | HU-121 a HU-127 | Futuro |

El catálogo constituye una referencia para la evolución del producto.

La existencia de una historia documentada no implica que se encuentre aprobada, planificada o implementada.

La incorporación de nuevas historias deberá realizarse de manera controlada y considerando las necesidades reales del producto.

---

## 16. Mantenimiento y evolución

Las historias de usuario deberán mantenerse actualizadas conforme evolucionen las necesidades, requisitos y funcionalidades del producto.

Durante su gestión deberán respetarse los siguientes principios:

- Mantener el enfoque en las necesidades del usuario.
- Conservar los identificadores existentes.
- Evitar duplicaciones.
- Diferenciar historias actuales y propuestas.
- Establecer criterios verificables.
- Revisar prioridades y dependencias.
- Actualizar las estimaciones cuando corresponda.
- Dividir historias demasiado amplias.
- Mantener la coherencia con los requisitos y reglas de negocio.
- Relacionar las historias con las pruebas correspondientes.
- Mantener actualizado el backlog.
- Versionar la documentación mediante Git.
- Favorecer la entrega incremental de valor.
- Evitar comprometer funcionalidades sin evaluar su viabilidad.

La documentación y la metodología deberán ajustarse a las necesidades del desarrollo individual y colaborativo.

---

## 17. Documentos relacionados

- [Visión y alcance](../01-vision-alcance/vision-y-alcance.md)
- [Ingeniería de requisitos](../02-requisitos/README.md)
- [Requisitos funcionales](../02-requisitos/requisitos-funcionales.md)
- [Requisitos no funcionales](../02-requisitos/requisitos-no-funcionales.md)
- [Reglas de negocio](../02-requisitos/reglas-de-negocio.md)
- [Casos de uso](../03-casos-de-uso/casos-de-uso.md)
- [Diagramas UML](../03-casos-de-uso/diagramas-uml/README.md)
- [Diseño del sistema](../05-diseno/diseno.md)
- [Modelo de datos](../06-modelo-datos/modelo-datos.md)
- [Plan de pruebas](../07-pruebas/plan-pruebas.md)
- [Índice general de documentación](../README.md)

---

**Gestor de Inventarios — Especificación de historias de usuario**
