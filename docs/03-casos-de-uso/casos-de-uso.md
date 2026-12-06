# Casos de uso — Gestor de Inventarios

## 1. Introducción

Los casos de uso describen las interacciones entre los actores y el Gestor de Inventarios para alcanzar objetivos específicos.

Su propósito es representar el comportamiento esperado del sistema desde una perspectiva funcional, identificando las acciones realizadas por los usuarios, las respuestas del sistema y las condiciones que deberán respetarse durante cada operación.

Los casos de uso se relacionan con los requisitos funcionales, requisitos no funcionales y reglas de negocio definidos para el proyecto.

Este documento contempla las funcionalidades correspondientes a la versión v1.0.0, las mejoras previstas para próximas actualizaciones y los casos de uso preliminares asociados con la evolución del producto hacia una plataforma de gestión de inventarios y operaciones empresariales.

Las especificaciones futuras serán desarrolladas progresivamente conforme se incorporen nuevos módulos al producto.

## 2. Objetivos

- Comprender las interacciones entre los actores y el sistema.
- Representar los comportamientos esperados de las funcionalidades.
- Identificar los escenarios principales y alternativos.
- Establecer las condiciones necesarias para ejecutar las operaciones.
- Facilitar el diseño de interfaces y procesos.
- Orientar la implementación de funcionalidades.
- Facilitar la definición de casos de prueba.
- Mantener la trazabilidad con los requisitos y reglas de negocio.
- Facilitar la comprensión del sistema por parte de los colaboradores.
- Favorecer el desarrollo organizado y progresivo del producto.

## 3. Estructura de los casos de uso

Cada caso de uso detallado podrá documentarse mediante los siguientes elementos:

- Identificador único.
- Nombre del caso de uso.
- Módulo funcional.
- Requisitos funcionales relacionados.
- Requisitos no funcionales relacionados.
- Reglas de negocio relacionadas.
- Actor principal.
- Actores secundarios, cuando corresponda.
- Objetivo.
- Estado de definición.
- Estado de implementación.
- Precondiciones.
- Evento desencadenante, cuando corresponda.
- Flujo principal.
- Flujos alternativos.
- Flujos de excepción.
- Postcondiciones.
- Referencias y observaciones.

### 3.1. Identificación

Los casos de uso utilizarán el prefijo CU seguido de un identificador numérico único.

Ejemplo: CU-01.

Los identificadores deberán conservarse durante la evolución del proyecto.

Un caso de uso podrá relacionarse con uno o varios requisitos funcionales.

### 3.2. Estados de definición

| Estado | Descripción |
|---|---|
| Propuesto | Caso de uso identificado preliminarmente. |
| En análisis | Caso de uso en proceso de especificación. |
| Aprobado | Caso de uso validado e incorporado al alcance correspondiente. |
| Diferido | Caso de uso cuya incorporación ha sido aplazada. |
| Descartado | Caso de uso excluido justificadamente del alcance. |

### 3.3. Estados de implementación

| Estado | Descripción |
|---|---|
| Pendiente | La funcionalidad todavía no ha sido implementada. |
| En desarrollo | La funcionalidad se encuentra en proceso de implementación. |
| Implementado | La funcionalidad se encuentra incorporada al sistema. |
| Verificado | El comportamiento ha sido comprobado mediante pruebas. |
| Por verificar | Es necesario confirmar su comportamiento o implementación. |

Los estados deberán mantenerse coherentes con los requisitos relacionados.

## 4. Actores del sistema

Un actor representa un rol, persona o sistema externo que interactúa con la aplicación para alcanzar un objetivo.

Un mismo usuario podrá desempeñar diferentes roles según sus responsabilidades y permisos.

### 4.1. Actores actuales

| Actor | Descripción |
|---|---|
| Visitante | Persona que accede a la página pública del producto. |
| Nuevo usuario | Persona que desea registrar una cuenta. |
| Usuario registrado | Persona que dispone de credenciales de acceso. |
| Usuario autenticado | Persona que ha iniciado sesión y puede utilizar las funcionalidades del inventario. |

Actualmente estos actores representan diferentes estados de interacción con la aplicación.

La versión v1.0.0 no implementa un sistema efectivo de roles y permisos empresariales.

### 4.2. Actores previstos para futuras etapas

| Actor | Responsabilidad prevista |
|---|---|
| Administrador de plataforma | Administrar la operación general del servicio SaaS. |
| Administrador de empresa | Gestionar la configuración y los usuarios de una organización. |
| Supervisor de inventarios | Supervisar las existencias y operaciones del inventario. |
| Operario de almacén | Registrar movimientos, recepciones, conteos y despachos. |
| Responsable de compras | Gestionar proveedores, solicitudes y órdenes de compra. |
| Responsable de producción | Gestionar órdenes, materiales y resultados de producción. |
| Usuario de consulta | Consultar información según sus permisos. |
| Sistema externo | Intercambiar información mediante mecanismos de integración autorizados. |
| Proveedor de servicios de pago | Procesar operaciones relacionadas con las suscripciones. |

Los actores futuros y sus responsabilidades deberán validarse durante la especificación de los módulos correspondientes.

---

## 5. Casos de uso actuales y mejoras inmediatas

### 5.1. Módulo de acceso público

#### CU-01 — Visualizar página de inicio

**Requisito funcional relacionado:** RF-01.

**Requisitos no funcionales relacionados:** RNF-01, RNF-04, RNF-08.

**Actor principal:** Visitante.

**Estado de implementación:** Implementado.

**Objetivo:**

Conocer el producto y acceder a las opciones de registro o inicio de sesión.

**Precondiciones:**

La página de inicio deberá encontrarse disponible.

**Flujo principal:**

1. El visitante accede a la dirección web del producto.
2. El sistema muestra la página de inicio.
3. El visitante consulta la información general.
4. El sistema presenta los beneficios y características del producto.
5. El visitante selecciona la opción de registro o inicio de sesión.
6. El sistema dirige al visitante a la interfaz correspondiente.

**Flujo alternativo A1 — Consulta informativa:**

El visitante consulta la información disponible y abandona la página sin registrarse ni iniciar sesión.

**Postcondiciones:**

- El visitante conoce la información general del producto.
- Puede acceder a las opciones públicas disponibles.
- No se modifica la información del inventario.

---

### 5.2. Módulo de autenticación

#### CU-02 — Registrar cuenta

**Requisito funcional relacionado:** RF-02.

**Requisitos no funcionales relacionados:** RNF-03, RNF-06, RNF-07.

**Reglas de negocio relacionadas:** RN-16, RN-17, RN-18.

**Actor principal:** Nuevo usuario.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/registro.js` guarda la cuenta y limpia el formulario, pero solo muestra los resultados en consola y no redirige al login. El flujo completo sigue pendiente de verificación funcional.

**Objetivo:**

Crear una cuenta que permita acceder posteriormente al sistema.

**Precondiciones:**

El usuario deberá tener acceso al formulario de registro.

**Flujo principal:**

1. El usuario selecciona la opción Registrarse.
2. El sistema muestra el formulario.
3. El usuario ingresa su nombre.
4. El usuario ingresa su correo electrónico.
5. El usuario define un nombre de usuario.
6. El usuario ingresa una contraseña.
7. El usuario confirma la contraseña.
8. El usuario envía el formulario.
9. El sistema valida la información ingresada.
10. El sistema comprueba que el correo electrónico y el nombre de usuario no estén registrados.
11. El sistema almacena la nueva cuenta.
12. El sistema informa que el registro se realizó correctamente.
13. El usuario es dirigido a la pantalla de inicio de sesión.

**Flujos alternativos:**

**A1 — Campos incompletos**

El sistema informa que existen campos obligatorios pendientes y no registra la cuenta.

**A2 — Contraseñas diferentes**

El sistema informa que las contraseñas no coinciden y solicita su corrección.

**A3 — Nombre de usuario existente**

El sistema rechaza el registro y solicita utilizar otro nombre de usuario.

**A4 — Correo electrónico inválido**

El sistema informa que el correo no cumple el formato requerido.

**A5 — Correo electrónico existente**

El sistema rechaza el registro duplicado e informa al usuario.

**Postcondiciones:**

- La cuenta queda almacenada.
- El usuario puede iniciar sesión utilizando sus credenciales.
- Si el registro es rechazado, no se crea ninguna cuenta.

**Limitación actual:**

El registro y almacenamiento de cuentas se realizan del lado del cliente con fines demostrativos.

---

#### CU-03 — Iniciar sesión

**Requisito funcional relacionado:** RF-03.

**Requisitos no funcionales relacionados:** RNF-06, RNF-07.

**Actor principal:** Usuario registrado.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/login.js` compara las credenciales y crea la sesión, pero solo muestra los errores en consola. El login aplica `trim()` a la contraseña y el registro la guarda sin recortar. Esta diferencia provoca un defecto con los espacios al principio o al final de la contraseña, pendiente de corrección y prueba funcional.

**Objetivo:**

Acceder al sistema mediante credenciales válidas.

**Precondiciones:**

El usuario deberá disponer de una cuenta registrada.

**Flujo principal:**

1. El usuario accede a la pantalla de inicio de sesión.
2. El sistema muestra el formulario.
3. El usuario introduce sus credenciales.
4. El usuario selecciona la opción Iniciar sesión.
5. El sistema valida los datos ingresados.
6. El sistema comprueba las credenciales almacenadas.
7. El sistema crea una sesión local cuando las credenciales son válidas.
8. El sistema dirige al usuario al dashboard.

**Flujos alternativos:**

**A1 — Campos incompletos**

El sistema solicita completar los campos obligatorios.

**A2 — Credenciales incorrectas**

El sistema informa que las credenciales no son válidas y no crea una sesión.

**Postcondiciones:**

- Existe una sesión activa si las credenciales son válidas.
- El usuario puede acceder al dashboard.
- Si las credenciales son incorrectas, no se concede el acceso.

**Limitación actual:**

La autenticación tiene un propósito demostrativo y no representa un mecanismo de seguridad empresarial.

---

#### CU-04 — Cerrar sesión

**Requisito funcional relacionado:** RF-04.

**Requisitos no funcionales relacionados:** RNF-03, RNF-06.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Implementado.

**Objetivo:**

Finalizar la sesión activa y regresar a la pantalla de acceso.

**Precondiciones:**

Deberá existir una sesión activa.

**Flujo principal:**

1. El usuario selecciona la opción Cerrar sesión.
2. El sistema elimina la información correspondiente a la sesión.
3. El sistema dirige al usuario a la pantalla de inicio de sesión.
4. El acceso posterior al dashboard requiere una nueva sesión activa.

**Postcondiciones:**

- La sesión deja de estar activa.
- Los usuarios y productos registrados permanecen almacenados.
- El usuario deberá autenticarse nuevamente para acceder al dashboard.

---

### 5.3. Módulo de dashboard

#### CU-05 — Visualizar dashboard

**Requisito funcional relacionado:** RF-05.

**Requisitos no funcionales relacionados:** RNF-01, RNF-02, RNF-06, RNF-08.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. El dashboard comprueba la sesión al cargar. Si no existe, `js/dashboard.js` intenta redirigir a `../login.html` desde `pages/dashboard.html`, pero ese archivo no existe. Además, el listado de alertas no se actualiza. El flujo completo sigue pendiente de verificación funcional.

**Objetivo:**

Acceder al panel principal y a las herramientas de gestión del inventario.

**Precondiciones:**

Deberá existir una sesión activa.

**Flujo principal:**

1. El usuario accede al dashboard.
2. El sistema comprueba la sesión activa.
3. El sistema recupera la información disponible del inventario.
4. El sistema muestra las secciones y funcionalidades disponibles.
5. El usuario selecciona la sección que desea consultar.

**Flujo alternativo A1 — Sesión inexistente:**

El sistema dirige al usuario a la pantalla de inicio de sesión.

**Postcondiciones:**

El usuario puede acceder a las funcionalidades disponibles del inventario.

---

#### CU-06 — Consultar indicadores del inventario

**Requisito funcional relacionado:** RF-06.

**Requisitos no funcionales relacionados:** RNF-01, RNF-02.

**Reglas de negocio relacionadas:** RN-100, RN-101.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Pendiente.

**Objetivo:**

Conocer el estado general del inventario mediante indicadores de resumen.

**Precondiciones:**

El usuario deberá encontrarse en el dashboard.

**Flujo principal:**

1. El usuario accede a la sección de resumen.
2. El sistema recupera los productos almacenados.
3. El sistema calcula los indicadores definidos.
4. El sistema presenta los resultados mediante tarjetas de resumen.
5. El usuario consulta la información.
6. El sistema actualiza los indicadores cuando se modifican los productos.

**Flujo alternativo A1 — Inventario vacío:**

El sistema muestra los valores correspondientes a un inventario sin productos registrados.

**Postcondiciones:**

El usuario obtiene una visión general del inventario sin modificar sus datos.

**Observaciones:**

Los indicadores definitivos y sus fórmulas deberán establecerse antes de implementar la funcionalidad.

---

#### CU-07 — Consultar alertas de stock bajo

**Requisito funcional relacionado:** RF-07.

**Reglas de negocio relacionadas:** RN-21, RN-22.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` muestra «Stock bajo» en la tabla cuando `cantidad <= stockMinimo`. La sección `lowStockList` y los contadores de `pages/dashboard.html` todavía muestran contenido fijo. Su actualización está pendiente y el comportamiento no se ha verificado con pruebas funcionales.

**Objetivo:**

Identificar productos que requieren atención o reposición.

**Precondiciones:**

- El usuario deberá tener una sesión activa.
- Los productos evaluados deberán disponer de cantidad y stock mínimo.

**Flujo principal:**

1. El usuario consulta la sección de alertas.
2. El sistema recupera los productos almacenados.
3. El sistema compara la cantidad disponible con el stock mínimo.
4. El sistema identifica los productos cuya cantidad es igual o inferior al mínimo.
5. El sistema muestra los productos detectados.
6. El usuario consulta la información de las alertas.

**Flujos alternativos:**

**A1 — Stock suficiente**

Los productos cuya cantidad supere el stock mínimo no se incorporan a las alertas.

**A2 — Sin productos con stock bajo**

El sistema presenta un estado sin alertas activas.

**Postcondiciones:**

El usuario puede identificar los productos que requieren atención.

La consulta no modifica las existencias.

---

#### CU-08 — Visualizar información del usuario activo

**Requisito funcional relacionado:** RF-08.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Pendiente.

**Objetivo:**

Identificar la cuenta que está utilizando el sistema.

**Precondiciones:**

Deberá existir una sesión activa.

**Flujo principal:**

1. El usuario accede al dashboard.
2. El sistema obtiene la información de la sesión.
3. El sistema identifica al usuario asociado.
4. El sistema muestra su nombre o nombre de usuario.
5. El usuario consulta la información de su cuenta activa.

**Flujo de excepción E1 — Sesión inconsistente:**

El sistema no deberá mostrar información de otra cuenta y deberá gestionar la sesión inválida según el mecanismo de acceso establecido.

**Postcondiciones:**

La información mostrada corresponde al usuario autenticado.

---

#### CU-09 — Navegar entre secciones del dashboard

**Requisito funcional relacionado:** RF-09.

**Requisitos no funcionales relacionados:** RNF-01, RNF-12.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Pendiente.

**Objetivo:**

Facilitar la orientación del usuario mediante una navegación consistente.

**Precondiciones:**

El dashboard deberá encontrarse disponible.

**Flujo principal:**

1. El usuario consulta las opciones de navegación.
2. El usuario selecciona una sección.
3. El sistema dirige al usuario a la sección correspondiente.
4. El sistema actualiza el indicador de navegación activa.
5. El usuario identifica visualmente la sección seleccionada.

**Postcondiciones:**

La navegación refleja la sección activa.

---

### 5.4. Módulo de gestión de inventarios

#### CU-10 — Registrar producto

**Requisito funcional relacionado:** RF-10.

**Requisitos no funcionales relacionados:** RNF-03, RNF-07.

**Reglas de negocio relacionadas:** RN-02, RN-19, RN-20, RN-21.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` registra y guarda productos, pero no comprueba si el código ya existe. El formulario usa restricciones HTML para los campos obligatorios y numéricos; el guardado no repite estas validaciones ni muestra un mensaje de éxito. Falta completar estos comportamientos y verificar el flujo con pruebas funcionales.

**Objetivo:**

Agregar un nuevo producto al inventario.

**Precondiciones:**

El usuario deberá tener una sesión activa.

**Flujo principal:**

1. El usuario accede a la sección de productos.
2. El usuario selecciona la opción de registrar producto.
3. El sistema muestra el formulario.
4. El usuario ingresa el código, nombre, categoría, precio, cantidad y stock mínimo.
5. El usuario selecciona la opción Guardar.
6. El sistema valida los datos ingresados.
7. El sistema comprueba que el código no esté duplicado.
8. El sistema registra el producto.
9. El sistema almacena la información.
10. El sistema actualiza el listado.
11. El sistema informa el resultado de la operación.

**Flujos alternativos:**

**A1 — Campos obligatorios vacíos**

El sistema solicita completar la información requerida.

**A2 — Código duplicado**

El sistema rechaza el registro e informa que el código ya está siendo utilizado.

**A3 — Valores numéricos inválidos**

El sistema solicita corregir los valores que incumplan las reglas de validación.

**Postcondiciones:**

- El producto queda registrado y disponible en el listado.
- La información queda almacenada.
- Si la operación es rechazada, no se crea el producto.

---

#### CU-11 — Consultar productos

**Requisito funcional relacionado:** RF-11.

**Requisitos no funcionales relacionados:** RNF-01, RNF-02, RNF-03.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Implementado.

**Objetivo:**

Consultar los productos y sus existencias.

**Precondiciones:**

El usuario deberá disponer de una sesión activa.

**Flujo principal:**

1. El usuario accede a la sección de productos.
2. El sistema recupera los registros almacenados.
3. El sistema muestra el listado de productos.
4. El usuario consulta la información disponible.

**Flujo alternativo A1 — Inventario vacío:**

El sistema informa que no existen productos registrados.

**Postcondiciones:**

El usuario obtiene la información disponible sin modificar los registros.

---

#### CU-12 — Actualizar producto

**Requisito funcional relacionado:** RF-12.

**Requisitos no funcionales relacionados:** RNF-03, RNF-07.

**Reglas de negocio relacionadas:** RN-19, RN-20, RN-21.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` permite editar y guardar productos, pero no comprueba códigos duplicados ni muestra un mensaje de éxito. Cancelar o cerrar el diálogo no restablece `productoEditandoId`, por lo que «Nuevo producto» conserva el estado de la edición anterior. El flujo completo sigue pendiente de verificación funcional.

**Objetivo:**

Modificar la información de un producto existente.

**Precondiciones:**

- El usuario deberá tener una sesión activa.
- El producto deberá existir.

**Flujo principal:**

1. El usuario localiza el producto.
2. El usuario selecciona la opción Editar.
3. El sistema muestra la información actual.
4. El usuario modifica los campos permitidos.
5. El usuario guarda los cambios.
6. El sistema valida los nuevos datos.
7. El sistema comprueba que el código no pertenezca a otro producto.
8. El sistema actualiza el registro.
9. El sistema almacena la información modificada.
10. El sistema actualiza el listado.
11. El sistema informa el resultado de la operación.

**Flujos alternativos:**

**A1 — Información inválida**

El sistema informa los errores y conserva los datos anteriores.

**A2 — Código duplicado**

El sistema rechaza la actualización cuando el código pertenece a otro producto.

**Postcondiciones:**

La información modificada queda almacenada cuando la operación es válida.

---

#### CU-13 — Eliminar producto

**Requisito funcional relacionado:** RF-13.

**Requisitos no funcionales relacionados:** RNF-03, RNF-07.

**Regla de negocio relacionada:** RN-23.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Implementado.

**Objetivo:**

Retirar un producto del inventario.

**Precondiciones:**

- El usuario deberá tener una sesión activa.
- El producto deberá existir.

**Flujo principal:**

1. El usuario localiza el producto.
2. El usuario selecciona la opción Eliminar.
3. El sistema solicita confirmación.
4. El usuario confirma la operación.
5. El sistema elimina el producto.
6. El sistema actualiza el almacenamiento.
7. El sistema actualiza el listado.
8. El sistema informa el resultado de la operación.

**Flujo alternativo A1 — Cancelación:**

Si el usuario cancela la eliminación, el sistema conserva el producto sin modificaciones.

**Postcondiciones:**

El producto deja de formar parte del inventario si la eliminación es confirmada.

**Observaciones:**

En futuras versiones deberán evaluarse mecanismos de desactivación y conservación de registros históricos.

---

#### CU-14 — Buscar productos

**Requisito funcional relacionado:** RF-14.

**Requisitos no funcionales relacionados:** RNF-01, RNF-02.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Pendiente.

**Objetivo:**

Localizar productos mediante su nombre o código.

**Precondiciones:**

El usuario deberá encontrarse en la sección de productos.

**Flujo principal:**

1. El usuario accede al campo de búsqueda.
2. El usuario introduce un nombre o código.
3. El sistema compara el texto con los productos registrados.
4. El sistema muestra los registros coincidentes.
5. El usuario consulta los resultados.

**Flujos alternativos:**

**A1 — Sin coincidencias**

El sistema informa que no existen resultados.

**A2 — Búsqueda vacía**

El sistema vuelve a mostrar el listado completo.

**Postcondiciones:**

El usuario obtiene los resultados de la búsqueda sin modificar los datos almacenados.

---

#### CU-15 — Clasificar producto por categoría

**Requisito funcional relacionado:** RF-15.

**Requisito no funcional relacionado:** RNF-07.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Implementado.

**Implementación identificada:** `js/productos.js` permite registrar, mostrar y editar la categoría como texto libre. No hay un catálogo independiente de categorías ni un filtro funcional. Este comportamiento sigue pendiente de verificación funcional.

**Objetivo:**

Organizar los productos mediante categorías.

**Precondiciones:**

El usuario deberá encontrarse registrando o editando un producto.

**Flujo principal:**

1. El usuario indica la categoría correspondiente.
2. El sistema valida la información según las condiciones establecidas.
3. El sistema asocia la categoría con el producto.
4. El usuario guarda el registro.
5. El sistema almacena y muestra la categoría asignada.

**Postcondiciones:**

El producto queda asociado a la categoría correspondiente.

**Observaciones:**

Este comportamiento puede formar parte de los casos de uso de registro y actualización de productos.

En futuras versiones podrán incorporarse catálogos independientes de categorías y subcategorías.

---

#### CU-16 — Filtrar productos por categoría

**Requisito funcional relacionado:** RF-16.

**Requisitos no funcionales relacionados:** RNF-01, RNF-02.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Pendiente.

**Objetivo:**

Consultar productos pertenecientes a una categoría determinada.

**Precondiciones:**

El usuario deberá encontrarse en la sección de productos.

**Flujo principal:**

1. El usuario consulta las opciones de filtrado.
2. El usuario selecciona una categoría.
3. El sistema identifica los productos asociados.
4. El sistema muestra los registros coincidentes.
5. El usuario consulta los resultados.

**Flujos alternativos:**

**A1 — Categoría sin productos**

El sistema informa que no existen registros coincidentes.

**A2 — Restablecer filtro**

El sistema vuelve a mostrar todos los productos.

**Postcondiciones:**

El listado refleja el filtro seleccionado sin modificar los datos almacenados.

---

#### CU-17 — Controlar existencias

**Requisito funcional relacionado:** RF-17.

**Requisitos no funcionales relacionados:** RNF-03, RNF-07.

**Reglas de negocio relacionadas:** RN-02, RN-20.

**Actor principal:** Usuario autenticado.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` permite editar y mostrar la cantidad. El formulario impide valores negativos mediante restricciones HTML, pero el guardado no repite esa validación. Las validaciones y la persistencia siguen pendientes de verificación funcional.

**Objetivo:**

Consultar y mantener actualizadas las cantidades disponibles.

**Precondiciones:**

- El usuario deberá tener una sesión activa.
- El producto deberá existir.

**Flujo principal:**

1. El usuario consulta la cantidad registrada del producto.
2. El usuario selecciona la opción de edición.
3. El usuario modifica la cantidad disponible.
4. El sistema valida el nuevo valor.
5. El sistema almacena la cantidad actualizada.
6. El sistema actualiza el listado y las alertas correspondientes.

**Flujo alternativo A1 — Cantidad inválida:**

El sistema rechaza el cambio y conserva la cantidad anterior.

**Postcondiciones:**

Las existencias quedan actualizadas cuando la operación es válida.

**Limitación actual:**

La modificación de existencias se realiza mediante la edición directa del producto.

En futuras etapas se incorporará un sistema de movimientos de inventario con entradas, salidas, ajustes e historial de operaciones.

---

## 6. Casos de uso preliminares para futuras etapas

Esta sección contiene los principales casos de uso previstos para la evolución empresarial del Gestor de Inventarios.

Los casos de uso preliminares se organizan por módulos y podrán desarrollarse mediante especificaciones detalladas antes de iniciar su implementación.

### Consideraciones generales

- Estado de definición inicial: Propuesto.
- Estado de implementación inicial: Pendiente.
- Actores definitivos: Por validar.
- Versión objetivo: Por definir.
- Prioridad: Según planificación del producto.

Los requisitos indicados representan referencias funcionales iniciales y deberán revisarse durante la especificación detallada.

Un caso de uso podrá agrupar varios requisitos relacionados con un mismo objetivo.

### 6.1. Movimientos de inventario

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-18 | Registrar entrada de inventario | RF-18, RF-25 |
| CU-19 | Registrar salida de inventario | RF-19, RF-25 |
| CU-20 | Consultar historial de movimientos | RF-20 |
| CU-21 | Ajustar existencias | RF-21 |
| CU-22 | Registrar devolución | RF-22 |
| CU-23 | Registrar pérdidas | RF-23 |
| CU-24 | Anular movimiento | RF-24 |

### 6.2. Gestión avanzada de productos

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-25 | Administrar categorías y subcategorías | RF-26, RF-27 |
| CU-26 | Administrar unidades de medida | RF-28 |
| CU-27 | Configurar identificación de productos | RF-29, RF-30 |
| CU-28 | Gestionar imágenes y variantes | RF-31, RF-36 |
| CU-29 | Activar o desactivar productos | RF-32 |
| CU-30 | Configurar niveles de existencias | RF-33 |
| CU-31 | Importar catálogo de productos | RF-34 |
| CU-32 | Exportar catálogo de productos | RF-35 |
| CU-33 | Clasificar productos por tipo | RF-37 |

### 6.3. Proveedores

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-34 | Registrar proveedor | RF-38 |
| CU-35 | Consultar proveedores | RF-39 |
| CU-36 | Actualizar proveedor | RF-40 |
| CU-37 | Desactivar proveedor | RF-41 |
| CU-38 | Asociar productos a proveedores | RF-42 |
| CU-39 | Consultar historial comercial | RF-43 |
| CU-40 | Comparar precios de proveedores | RF-44 |

### 6.4. Compras y abastecimiento

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-41 | Registrar solicitud de compra | RF-45 |
| CU-42 | Crear orden de compra | RF-46 |
| CU-43 | Administrar orden de compra | RF-47 |
| CU-44 | Recibir mercancía | RF-48, RF-49 |
| CU-45 | Consultar historial de compras | RF-50 |
| CU-46 | Devolver mercancía a proveedor | RF-51 |
| CU-47 | Consultar necesidades de reposición | RF-52 |

### 6.5. Materias primas e insumos

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-48 | Registrar materias primas | RF-53 |
| CU-49 | Consultar disponibilidad de materiales | RF-54 |
| CU-50 | Registrar consumo de materiales | RF-55 |
| CU-51 | Administrar insumos | RF-56 |
| CU-52 | Configurar conversiones de unidades | RF-57 |
| CU-53 | Reservar materiales | RF-58 |
| CU-54 | Consultar historial de consumo | RF-59 |

### 6.6. Productos terminados

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-55 | Registrar producto terminado | RF-60 |
| CU-56 | Registrar cantidades producidas | RF-61 |
| CU-57 | Consultar productos terminados | RF-62 |
| CU-58 | Consultar origen de producción | RF-63 |
| CU-59 | Registrar despacho | RF-64 |
| CU-60 | Gestionar estado de calidad | RF-65 |

### 6.7. Producción

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-61 | Administrar fórmulas y listas de materiales | RF-66, RF-67 |
| CU-62 | Crear orden de producción | RF-68 |
| CU-63 | Verificar disponibilidad de materiales | RF-69 |
| CU-64 | Gestionar estado de orden de producción | RF-70 |
| CU-65 | Registrar consumo real de producción | RF-71 |
| CU-66 | Registrar resultados de producción | RF-72 |
| CU-67 | Registrar desperdicios | RF-73 |
| CU-68 | Consultar rendimiento de producción | RF-74 |
| CU-69 | Calcular costos de producción | RF-75 |
| CU-70 | Consultar historial de producción | RF-76 |
| CU-71 | Planificar necesidades de materiales | RF-77 |

### 6.8. Almacenes y ubicaciones

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-72 | Administrar almacenes | RF-78 |
| CU-73 | Administrar ubicaciones | RF-79 |
| CU-74 | Consultar existencias por ubicación | RF-80 |
| CU-75 | Trasladar existencias | RF-81, RF-82 |
| CU-76 | Gestionar reservas | RF-83 |
| CU-77 | Realizar conteo físico | RF-84 |
| CU-78 | Conciliar inventario | RF-85 |

### 6.9. Lotes y trazabilidad

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-79 | Registrar lotes y fechas | RF-86, RF-87, RF-88 |
| CU-80 | Consultar trazabilidad de lotes | RF-89, RF-90 |
| CU-81 | Consultar productos próximos a vencer | RF-91 |
| CU-82 | Bloquear lote | RF-92 |
| CU-83 | Configurar criterios de rotación | RF-93 |
| CU-84 | Gestionar números de serie | RF-94 |

### 6.10. Costos y precios

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-85 | Registrar costos de adquisición | RF-95 |
| CU-86 | Actualizar precios de referencia | RF-96 |
| CU-87 | Consultar historial de precios y costos | RF-97, RF-98 |
| CU-88 | Consultar valoración del inventario | RF-99 |
| CU-89 | Configurar método de valoración | RF-100 |
| CU-90 | Consultar variaciones de costos | RF-101 |

### 6.11. Reportes e indicadores

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-91 | Generar reporte de existencias | RF-102 |
| CU-92 | Generar reporte de movimientos | RF-103 |
| CU-93 | Generar reporte de valoración | RF-104 |
| CU-94 | Generar reporte de compras | RF-105 |
| CU-95 | Generar reporte de producción | RF-106 |
| CU-96 | Generar reporte de pérdidas | RF-107 |
| CU-97 | Analizar rotación y productos sin movimiento | RF-108, RF-109 |
| CU-98 | Consultar indicadores empresariales | RF-110, RF-113 |
| CU-99 | Filtrar reportes | RF-111 |
| CU-100 | Exportar reportes | RF-112 |

### 6.12. Autenticación y gestión de usuarios

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-101 | Autenticarse mediante servidor | RF-114, RF-115, RF-124 |
| CU-102 | Recuperar contraseña | RF-116 |
| CU-103 | Cambiar contraseña | RF-117 |
| CU-104 | Actualizar perfil | RF-118 |
| CU-105 | Verificar correo electrónico | RF-119 |
| CU-106 | Invitar usuario | RF-120 |
| CU-107 | Administrar estado de usuario | RF-121 |
| CU-108 | Administrar roles y permisos | RF-122, RF-123 |
| CU-109 | Configurar autenticación adicional | RF-125 |

### 6.13. Alertas y notificaciones

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-110 | Configurar alertas | RF-126 |
| CU-111 | Consultar alertas de existencias | RF-127, RF-128 |
| CU-112 | Consultar alertas de vencimiento | RF-129 |
| CU-113 | Consultar alertas operativas | RF-130, RF-131 |
| CU-114 | Administrar notificaciones | RF-132, RF-133 |

### 6.14. Auditoría

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-115 | Consultar actividad de usuarios | RF-134, RF-135 |
| CU-116 | Consultar historial de cambios | RF-136 |
| CU-117 | Consultar eventos de autenticación | RF-137 |
| CU-118 | Filtrar registros de auditoría | RF-138 |
| CU-119 | Exportar registros de auditoría | RF-139 |

### 6.15. Integraciones y servicios

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-120 | Consumir servicios de inventario | RF-140 |
| CU-121 | Administrar credenciales de integración | RF-141 |
| CU-122 | Utilizar lectores de códigos | RF-142 |
| CU-123 | Intercambiar información con sistemas externos | RF-143, RF-144 |
| CU-124 | Consultar actividad de integraciones | RF-145 |
| CU-125 | Migrar información | RF-146 |

### 6.16. Gestión multiempresa

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-126 | Registrar organización | RF-147 |
| CU-127 | Administrar información empresarial | RF-148, RF-153 |
| CU-128 | Asociar usuarios a organizaciones | RF-149, RF-150 |
| CU-129 | Seleccionar organización activa | RF-151 |
| CU-130 | Administrar sucursales | RF-152 |
| CU-131 | Administrar estado de organización | RF-154 |
| CU-132 | Exportar información empresarial | RF-155 |
| CU-133 | Solicitar cierre de organización | RF-156 |

### 6.17. Planes y suscripciones

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-134 | Administrar planes de servicio | RF-157 |
| CU-135 | Consultar planes disponibles | RF-158 |
| CU-136 | Activar plan gratuito | RF-159 |
| CU-137 | Contratar suscripción | RF-160, RF-163 |
| CU-138 | Cambiar plan | RF-161 |
| CU-139 | Cancelar suscripción | RF-162 |
| CU-140 | Consultar historial de pagos | RF-164 |
| CU-141 | Utilizar funcionalidades según el plan | RF-165, RF-166 |
| CU-142 | Consultar notificaciones de suscripción | RF-167 |

### 6.18. Soporte y administración de plataforma

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-143 | Solicitar soporte | RF-168 |
| CU-144 | Consultar centro de ayuda | RF-169 |
| CU-145 | Reportar error | RF-170 |
| CU-146 | Enviar sugerencia | RF-171 |
| CU-147 | Consultar estado del servicio | RF-172 |
| CU-148 | Administrar plataforma | RF-173, RF-174 |
| CU-149 | Consultar actualizaciones | RF-175 |

### 6.19. Experiencia de usuario y personalización

| ID | Caso de uso | Requisitos relacionados |
|---|---|---|
| CU-150 | Consultar fecha y hora | RF-176 |
| CU-151 | Personalizar apariencia | RF-177 |
| CU-152 | Personalizar dashboard | RF-178 |
| CU-153 | Configurar preferencias regionales | RF-179 |
| CU-154 | Realizar búsqueda global | RF-180 |
| CU-155 | Consultar guía de incorporación | RF-181 |
| CU-156 | Administrar vistas y filtros | RF-182 |

---

## 7. Diagramas de casos de uso

Los diagramas de casos de uso permitirán representar gráficamente las relaciones entre los actores y las funcionalidades del sistema.

Se utilizará UML (Unified Modeling Language) como referencia para su elaboración.

Los diagramas podrán organizarse mediante diferentes niveles de detalle:

- Diagrama general del sistema.
- Diagramas por módulo funcional.
- Diagramas correspondientes a funcionalidades específicas.
- Diagramas de integración con actores externos.
  
### Diagrama general del sistema

El siguiente diagrama representa las principales
interacciones entre los actores y el Gestor de
Inventarios.

![Diagrama general de casos de uso](./diagramas-uml/DCU-01-general.svg)

[Consultar archivo editable](./diagramas-uml/DCU-01-general.drawio)

### 7.1. Relaciones UML

Cuando resulte necesario, podrán utilizarse las siguientes relaciones:

| Relación | Descripción |
|---|---|
| Asociación | Representa la interacción entre un actor y un caso de uso. |
| Include | Representa un comportamiento incorporado obligatoriamente dentro de otro caso de uso. |
| Extend | Representa un comportamiento adicional que se ejecuta bajo determinadas condiciones. |
| Generalización | Representa una especialización entre actores o casos de uso. |

Las relaciones deberán utilizarse según su significado dentro de UML y no únicamente para representar el orden de ejecución de las funcionalidades.

### 7.2. Organización de diagramas

Los diagramas podrán almacenarse dentro del directorio `diagramas-uml/`, ubicado en esta sección de documentación.

Los archivos deberán utilizar nombres descriptivos y conservar referencias a los casos de uso correspondientes.

Los diagramas podrán elaborarse mediante herramientas como Draw.io, PlantUML u otras compatibles con UML.

### 7.3. Diagramas del alcance actual y mejoras inmediatas

Los siguientes diagramas representan las interacciones
entre los actores y las funcionalidades correspondientes
al alcance actual del Gestor de Inventarios y sus
mejoras inmediatas.

#### DCU-01 — Diagrama general

![Diagrama general](./diagramas-uml/DCU-01-general.svg)

[Archivo editable](./diagramas-uml/DCU-01-general.drawio)

#### DCU-02 — Acceso público y autenticación

![Autenticación](./diagramas-uml/DCU-02-autenticacion.svg)

[Archivo editable](./diagramas-uml/DCU-02-autenticacion.drawio)

#### DCU-03 — Dashboard

![Dashboard](./diagramas-uml/DCU-03-dashboard.svg)

[Archivo editable](./diagramas-uml/DCU-03-dashboard.drawio)

#### DCU-04 — Gestión de inventarios

![Inventarios](./diagramas-uml/DCU-04-inventarios.svg)

[Archivo editable](./diagramas-uml/DCU-04-inventarios.drawio)

### 7.4. Mantenimiento de los diagramas

Los diagramas deberán mantenerse actualizados conforme
evolucionen los casos de uso y las funcionalidades.

Cada diagrama deberá conservar su archivo editable y
su correspondiente representación en formato SVG.

Los diagramas de futuros módulos se elaborarán
progresivamente antes de su implementación.

Consultar el [índice de diagramas](./diagramas-uml/README.md).

---

## 8. Relación con requisitos y reglas de negocio

Los casos de uso deberán respetar los requisitos funcionales, las condiciones de calidad y las reglas de negocio aplicables.

| Caso de uso | Requisito funcional | Regla de negocio |
|---|---|---|
| CU-02 — Registrar cuenta | RF-02 | RN-16, RN-17, RN-18 |
| CU-07 — Consultar alertas | RF-07 | RN-21, RN-22 |
| CU-10 — Registrar producto | RF-10 | RN-19, RN-20, RN-21 |
| CU-13 — Eliminar producto | RF-13 | RN-23 |
| CU-18 — Registrar entrada | RF-18 | RN-31, RN-33, RN-35 |
| CU-19 — Registrar salida | RF-19 | RN-31, RN-32, RN-34 |
| CU-44 — Recibir mercancía | RF-48, RF-49 | RN-46, RN-47 |
| CU-53 — Reservar materiales | RF-58 | RN-55, RN-56 |
| CU-75 — Trasladar existencias | RF-81, RF-82 | RN-74, RN-75, RN-76 |
| CU-129 — Seleccionar organización | RF-151 | RN-122, RN-124, RN-125 |
| CU-141 — Utilizar funcionalidades según el plan | RF-165, RF-166 | RN-130, RN-131 |

Estas relaciones constituyen una referencia inicial para la futura matriz de trazabilidad.

---

## 9. Gestión y evolución de los casos de uso

Los casos de uso deberán mantenerse actualizados conforme evolucionen los requisitos y las funcionalidades del producto.

Su gestión deberá contemplar:

1. Identificación del objetivo del actor.
2. Identificación de requisitos relacionados.
3. Definición de actores.
4. Definición de precondiciones.
5. Especificación del flujo principal.
6. Identificación de escenarios alternativos.
7. Identificación de posibles excepciones.
8. Definición de postcondiciones.
9. Validación de reglas de negocio.
10. Evaluación de requisitos no funcionales.
11. Validación de la especificación.
12. Relación con el diseño y los casos de prueba.
13. Actualización durante la evolución del producto.

Los casos de uso deberán centrarse principalmente en el comportamiento observable del sistema.

Los detalles específicos de tecnologías, estructuras de código y mecanismos internos deberán documentarse en las especificaciones técnicas correspondientes.

---

## 10. Estrategia de documentación modular

Conforme aumente la complejidad de las funcionalidades, los casos de uso podrán organizarse mediante especificaciones independientes por módulos.

El documento general conservará el catálogo, los identificadores y las referencias hacia las especificaciones detalladas.

Los casos de uso preliminares serán desarrollados progresivamente antes de implementar los módulos correspondientes.

La estructura documental podrá evolucionar hacia la siguiente organización:

```text
03-casos-de-uso/
├── README.md
├── casos-de-uso.md
│
├── diagramas-uml/
│   ├── diagrama-general.drawio
│   ├── autenticacion.drawio
│   ├── inventarios.drawio
│   ├── movimientos.drawio
│   └── ...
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

Los archivos se crearán progresivamente conforme sean necesarios.

La reorganización documental no deberá modificar los identificadores existentes ni generar duplicaciones innecesarias.

---

## 11. Plantilla de especificación de casos de uso

Los nuevos casos de uso detallados podrán utilizar la siguiente estructura.

### CU-XXX — Nombre del caso de uso

**Módulo:**

Módulo funcional correspondiente.

**Requisitos funcionales relacionados:**

- RF-XXX.

**Requisitos no funcionales relacionados:**

- RNF-XXX.

**Reglas de negocio relacionadas:**

- RN-XXX.

**Actor principal:**

Actor que inicia o utiliza la funcionalidad para alcanzar un objetivo.

**Actores secundarios:**

Otros actores o sistemas que participan en la interacción.

**Objetivo:**

Resultado que el actor pretende alcanzar.

**Estado de definición:** Propuesto.

**Estado de implementación:** Pendiente.

**Versión objetivo:** Por definir.

**Precondiciones:**

- Condiciones necesarias antes de iniciar la interacción.

**Evento desencadenante:**

Acción o evento que inicia el caso de uso.

**Flujo principal:**

1. Acción inicial del actor.
2. Respuesta del sistema.
3. Interacciones y validaciones correspondientes.
4. Finalización satisfactoria de la operación.

**Flujos alternativos:**

**A1 — Nombre del escenario alternativo**

- Condición que origina el escenario.
- Comportamiento esperado.
- Resultado de la interacción.

**Flujos de excepción:**

**E1 — Nombre de la excepción**

- Condición que origina el error.
- Respuesta esperada del sistema.
- Estado final de la operación.

**Postcondiciones:**

- Estado del sistema después de finalizar el caso de uso.

**Referencias:**

- Historias de usuario.
- Reglas de negocio.
- Diagramas.
- Casos de prueba.
- Tareas de desarrollo.

**Observaciones:**

Restricciones, excepciones o decisiones pendientes.

---

## 12. Resumen general de casos de uso

| Módulo | Identificadores | Horizonte |
|---|---|---|
| Acceso público | CU-01 | Actual |
| Autenticación | CU-02 a CU-04 | Actual |
| Dashboard | CU-05 a CU-09 | Actual y corto plazo |
| Gestión de inventarios | CU-10 a CU-17 | Actual y corto plazo |
| Movimientos de inventario | CU-18 a CU-24 | Futuro |
| Gestión avanzada de productos | CU-25 a CU-33 | Futuro |
| Proveedores | CU-34 a CU-40 | Futuro |
| Compras y abastecimiento | CU-41 a CU-47 | Futuro |
| Materias primas e insumos | CU-48 a CU-54 | Futuro |
| Productos terminados | CU-55 a CU-60 | Futuro |
| Producción | CU-61 a CU-71 | Futuro |
| Almacenes y ubicaciones | CU-72 a CU-78 | Futuro |
| Lotes y trazabilidad | CU-79 a CU-84 | Futuro |
| Costos y precios | CU-85 a CU-90 | Futuro |
| Reportes e indicadores | CU-91 a CU-100 | Futuro |
| Autenticación y usuarios | CU-101 a CU-109 | Futuro |
| Alertas y notificaciones | CU-110 a CU-114 | Futuro |
| Auditoría | CU-115 a CU-119 | Futuro |
| Integraciones | CU-120 a CU-125 | Futuro |
| Gestión multiempresa | CU-126 a CU-133 | Futuro |
| Planes y suscripciones | CU-134 a CU-142 | Futuro |
| Soporte y administración | CU-143 a CU-149 | Futuro |
| Experiencia de usuario | CU-150 a CU-156 | Futuro |

El orden de los identificadores no determina el orden de implementación.

Los casos de uso futuros deberán evaluarse, priorizarse y especificarse conforme a las necesidades del producto.

---

## 13. Documentos relacionados

- [Visión y alcance](../01-vision-alcance/vision-y-alcance.md)
- [Ingeniería de requisitos](../02-requisitos/README.md)
- [Requisitos funcionales](../02-requisitos/requisitos-funcionales.md)
- [Requisitos no funcionales](../02-requisitos/requisitos-no-funcionales.md)
- [Reglas de negocio](../02-requisitos/reglas-de-negocio.md)
- [Historias de usuario](../04-historias-de-usuario/historias-de-usuario.md)
- [Diseño del sistema](../05-diseno/diseno.md)
- [Modelo de datos](../06-modelo-datos/modelo-datos.md)
- [Plan de pruebas](../07-pruebas/plan-pruebas.md)
- [Índice general de documentación](../README.md)

---

**Gestor de Inventarios — Especificación de casos de uso**

