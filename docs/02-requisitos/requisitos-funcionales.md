# Requisitos funcionales — Gestor de Inventarios

## 1. Introducción

Los requisitos funcionales describen las acciones, comportamientos y servicios que debe proporcionar el Gestor de Inventarios.

Estos requisitos se derivan de las necesidades identificadas durante el proceso de elicitación y de la visión y alcance definidos para el proyecto.

Cada requisito cuenta con un identificador único que permite establecer su trazabilidad con las historias de usuario, los casos de uso, la implementación y las pruebas de software.

El documento contempla los requisitos correspondientes a la versión v1.0.0, las mejoras funcionales previstas para próximas actualizaciones y los requisitos preliminares asociados con la evolución del producto hacia una plataforma de gestión de inventarios y operaciones empresariales.

Los requisitos se encuentran organizados por módulos funcionales y horizontes de desarrollo, facilitando su consulta, implementación, mantenimiento y evolución.

Esta especificación constituye una base de referencia para el análisis, la planificación, el diseño, la implementación, las pruebas y el desarrollo colaborativo del proyecto.

Los requisitos futuros estarán sujetos a procesos de análisis, validación, priorización y evaluación de viabilidad antes de su incorporación definitiva al producto.

## 2. Estructura de los requisitos

Cada requisito funcional detallado podrá documentarse mediante los siguientes elementos:

- Identificador único.
- Nombre del requisito.
- Módulo funcional.
- Descripción.
- Usuario o actor.
- Propósito.
- Prioridad.
- Estado de definición.
- Estado de implementación.
- Versión objetivo, cuando corresponda.
- Dependencias, cuando corresponda.
- Datos requeridos, cuando corresponda.
- Reglas de negocio relacionadas.
- Criterios de aceptación.
- Referencias a documentos relacionados.

Los requisitos preliminares podrán documentarse inicialmente mediante tablas que incluyan su identificador, nombre y comportamiento esperado.

Su especificación detallada se desarrollará progresivamente conforme se incorporen a las etapas de análisis y desarrollo del producto.

### Clasificación de prioridades

| Prioridad | Descripción |
|---|---|
| Alta | Funcionalidad esencial o de especial importancia para el sistema. |
| Media | Funcionalidad que mejora las capacidades o la experiencia de usuario. |
| Baja | Funcionalidad complementaria que puede implementarse posteriormente. |
| Por evaluar | Funcionalidad cuya prioridad todavía no ha sido determinada. |

### Estados de definición del requisito

| Estado | Descripción |
|---|---|
| Propuesto | Requisito preliminar identificado como parte de la evolución del producto. |
| En análisis | Requisito que se encuentra en proceso de evaluación y especificación. |
| Aprobado | Requisito validado e incorporado al alcance de desarrollo. |
| Diferido | Requisito cuya incorporación ha sido aplazada. |
| Descartado | Requisito excluido justificadamente del alcance del producto. |

### Estados de implementación

| Estado | Descripción |
|---|---|
| Pendiente | La implementación de la funcionalidad todavía no ha comenzado. |
| En desarrollo | La funcionalidad se encuentra en proceso de implementación. |
| Implementado | La funcionalidad se encuentra incorporada al sistema. |
| Verificado | El cumplimiento de los criterios de aceptación ha sido comprobado mediante pruebas. |
| Por verificar | Es necesario revisar la implementación o confirmar su estado actual. |

### Relación entre los estados

El estado de definición de un requisito es independiente de su estado de implementación.

Un requisito puede encontrarse aprobado sin haber comenzado su implementación, o permanecer propuesto sin contar con una prioridad o versión objetivo establecida.

Los estados deberán actualizarse conforme avance el ciclo de vida de cada requisito.

> En la versión v1.0.0, el usuario autenticado representa el actor principal del sistema. Actualmente no existe una diferenciación efectiva de roles y permisos.

### Clasificación de prioridades

| Prioridad | Descripción |
|---|---|
| Alta | Funcionalidad esencial o de especial importancia para el sistema. |
| Media | Funcionalidad que mejora las capacidades o la experiencia de usuario. |
| Baja | Funcionalidad complementaria que puede implementarse posteriormente. |

### Estados de implementación

| Estado | Descripción |
|---|---|
| Pendiente | El requisito está definido, pero su implementación no ha comenzado. |
| En desarrollo | La funcionalidad se encuentra en proceso de implementación. |
| Implementado | La funcionalidad se encuentra incorporada al sistema. |
| Verificado | El cumplimiento de los criterios de aceptación ha sido comprobado mediante pruebas. |
| Por verificar | Es necesario revisar su implementación o confirmar su estado actual. |

> En la versión v1.0.0, el usuario autenticado representa el actor principal del sistema. Actualmente no existe una diferenciación efectiva de roles y permisos.

---

## 3. Especificación de requisitos funcionales

### 3.1. Módulo de acceso público

Este módulo comprende las funcionalidades disponibles para los visitantes que todavía no han iniciado sesión en el sistema.

#### RF-01 — Visualizar página de inicio

**Descripción:**

El sistema deberá proporcionar una página de inicio pública para presentar el Gestor de Inventarios.

**Usuario:**

Visitante.

**Propósito:**

Dar a conocer el producto y proporcionar acceso a las funcionalidades de autenticación.

**Prioridad:** Alta.

**Estado de implementación:** Implementado.

**Criterios de aceptación:**

- La página deberá ser accesible sin iniciar sesión.
- Deberá presentar información general del producto.
- Deberá mostrar sus principales beneficios.
- Deberá proporcionar acceso al inicio de sesión.
- Deberá proporcionar acceso al registro de usuarios.
- Los enlaces deberán dirigir a las interfaces correspondientes.

---

### 3.2. Módulo de autenticación

Este módulo comprende las funcionalidades relacionadas con el registro de usuarios, el acceso al sistema y la gestión de sesiones.

#### RF-02 — Registrar cuenta de usuario

**Descripción:**

El sistema deberá permitir que un nuevo usuario cree una cuenta para acceder al Gestor de Inventarios.

**Usuario:**

Nuevo usuario.

**Propósito:**

Permitir que una persona registre las credenciales necesarias para acceder posteriormente al sistema.

**Prioridad:** Alta.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/registro.js` guarda la cuenta y limpia el formulario, pero solo muestra los resultados en consola y no redirige al login. El flujo completo sigue pendiente de verificación funcional.

**Datos iniciales de la cuenta:**

- Nombre.
- Correo electrónico.
- Nombre de usuario.
- Contraseña.
- Confirmación de contraseña.

**Criterios de aceptación:**

- El formulario deberá validar los campos obligatorios.
- El correo electrónico deberá contener un formato válido.
- El correo electrónico no deberá estar registrado previamente.
- El nombre de usuario no deberá estar registrado previamente.
- La contraseña y su confirmación deberán coincidir.
- El sistema no deberá permitir registrar cuentas con campos obligatorios vacíos.
- Después de completar correctamente el formulario, la cuenta deberá almacenarse.
- El sistema deberá informar que el registro se realizó correctamente.
- El usuario deberá poder iniciar sesión posteriormente con sus credenciales.

**Limitación actual:**

Las cuentas se almacenan mediante `localStorage`. Esta implementación tiene un propósito demostrativo y no constituye un mecanismo de autenticación seguro para entornos empresariales de producción.

---

#### RF-03 — Iniciar sesión

**Descripción:**

El sistema deberá permitir que un usuario registrado acceda mediante sus credenciales.

**Usuario:**

Usuario registrado.

**Propósito:**

Controlar el acceso al sistema antes de permitir la gestión del inventario.

**Prioridad:** Alta.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/login.js` compara las credenciales y crea la sesión, pero solo muestra los errores en consola. El login aplica `trim()` a la contraseña y el registro la guarda sin recortar. Esta diferencia provoca un defecto con los espacios al principio o al final de la contraseña, pendiente de corrección y prueba funcional.

**Dependencias:**

RF-02 — Registrar cuenta de usuario.

**Criterios de aceptación:**

- El formulario deberá solicitar las credenciales del usuario.
- Los campos obligatorios deberán validarse.
- El sistema deberá comprobar las credenciales ingresadas.
- Las credenciales válidas deberán permitir el acceso al sistema.
- Las credenciales incorrectas deberán mostrar un mensaje de error.
- La sesión deberá crearse únicamente cuando las credenciales sean válidas.
- La sesión deberá permitir identificar al usuario autenticado.
- Después de iniciar sesión correctamente, el usuario deberá ser dirigido al dashboard.

**Limitación actual:**

La autenticación y la gestión de sesiones se realizan del lado del cliente.

---

#### RF-04 — Cerrar sesión

**Descripción:**

El sistema deberá permitir que el usuario finalice su sesión.

**Usuario:**

Usuario autenticado.

**Propósito:**

Finalizar el acceso al sistema y regresar a la pantalla de inicio de sesión.

**Prioridad:** Alta.

**Estado de implementación:** Implementado.

**Criterios de aceptación:**

- El sistema deberá disponer de una opción para cerrar sesión.
- Al cerrar sesión deberá eliminarse la información correspondiente a la sesión activa.
- El usuario deberá regresar a la pantalla de inicio de sesión.
- El acceso posterior al dashboard deberá requerir nuevamente una sesión activa.
- El cierre de sesión no deberá eliminar los usuarios ni los productos almacenados.

---

### 3.3. Módulo de dashboard

Este módulo centraliza la información, los indicadores, las alertas y las herramientas de navegación necesarias para la gestión del inventario.

#### RF-05 — Visualizar dashboard

**Descripción:**

El sistema deberá proporcionar un panel principal desde el cual el usuario pueda acceder a las funcionalidades del inventario.

**Usuario:**

Usuario autenticado.

**Propósito:**

Centralizar la información y las herramientas necesarias para la administración del inventario.

**Prioridad:** Alta.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. El dashboard comprueba la sesión al cargar. Si no existe, `js/dashboard.js` intenta redirigir a `../login.html` desde `pages/dashboard.html`, pero ese archivo no existe. Además, el listado de alertas no se actualiza. El flujo completo sigue pendiente de verificación funcional.

**Dependencias:**

RF-03 — Iniciar sesión.

**Criterios de aceptación:**

- El acceso al dashboard deberá requerir una sesión activa.
- Si no existe una sesión activa, el usuario deberá ser dirigido a la pantalla de inicio de sesión.
- El dashboard deberá mostrarse después de iniciar sesión correctamente.
- Deberá permitir acceder a las secciones del inventario.
- Deberá permitir consultar y administrar los productos.
- Deberá mostrar las alertas de stock bajo.
- Deberá proporcionar una opción para cerrar sesión.

---

#### RF-06 — Visualizar indicadores del inventario

**Descripción:**

El sistema deberá mostrar indicadores que proporcionen una visión general del estado del inventario.

**Usuario:**

Usuario autenticado.

**Propósito:**

Facilitar la consulta rápida de información relevante para el control de existencias y la toma de decisiones.

**Prioridad:** Alta.

**Estado de implementación:** Pendiente.

**Decisión pendiente:** el dashboard reserva una tarjeta visual para categorías, mientras esta especificación propone valor estimado. El conjunto definitivo y sus fórmulas requieren revisión humana; se conservan las propuestas siguientes sin seleccionar una alternativa.

**Indicadores propuestos:**

- Total de productos registrados.
- Total de unidades disponibles.
- Cantidad de productos con stock bajo.
- Valor total estimado del inventario.

**Criterios de aceptación:**

- Los indicadores deberán calcularse utilizando los productos almacenados.
- El dashboard deberá mostrar los resultados mediante tarjetas de resumen.
- Los indicadores deberán actualizarse después de registrar, modificar o eliminar productos.
- Los resultados deberán coincidir con la información disponible en el inventario.
- Cuando no existan productos registrados, los indicadores deberán mostrar valores correspondientes a un inventario vacío.

---

#### RF-07 — Mostrar alertas de stock bajo

**Descripción:**

El sistema deberá identificar los productos cuya cantidad disponible sea igual o inferior al stock mínimo establecido.

**Usuario:**

Usuario autenticado.

**Propósito:**

Facilitar la identificación de productos que requieren atención o reposición.

**Prioridad:** Media.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` muestra «Stock bajo» en la tabla cuando `cantidad <= stockMinimo`. La sección `lowStockList` y los contadores de `pages/dashboard.html` todavía muestran contenido fijo. Su actualización está pendiente y el comportamiento no se ha verificado con pruebas funcionales.

**Criterios de aceptación:**

- Cada producto deberá contar con un valor de stock mínimo.
- El sistema deberá comparar la cantidad disponible con el stock mínimo.
- Cuando la cantidad sea igual o inferior al stock mínimo, el producto deberá identificarse visualmente como producto con stock bajo.
- El sistema deberá mostrar los productos detectados en la sección de alertas del dashboard.
- Las alertas deberán actualizarse cuando cambien las cantidades o el stock mínimo de los productos.
- Los productos cuya cantidad supere el stock mínimo no deberán aparecer en las alertas.

---

#### RF-08 — Visualizar información del usuario activo

**Descripción:**

El sistema deberá mostrar información que permita identificar al usuario que ha iniciado sesión.

**Usuario:**

Usuario autenticado.

**Propósito:**

Facilitar la identificación de la cuenta activa y mejorar la experiencia de usuario.

**Prioridad:** Media.

**Estado de implementación:** Pendiente.

**Dependencias:**

RF-03 — Iniciar sesión.

**Criterios de aceptación:**

- El sistema deberá recuperar la información del usuario asociado a la sesión activa.
- Deberá mostrar su nombre o nombre de usuario en el dashboard.
- La información mostrada deberá corresponder al usuario autenticado.
- No deberán mostrarse contraseñas ni otros datos innecesarios.
- Al iniciar sesión con otra cuenta, deberá mostrarse la información correspondiente al nuevo usuario.

---

#### RF-09 — Identificar la sección activa del dashboard

**Descripción:**

El sistema deberá identificar visualmente la sección del dashboard en la cual se encuentra el usuario.

**Usuario:**

Usuario autenticado.

**Propósito:**

Mejorar la orientación y la experiencia de navegación dentro de la aplicación.

**Prioridad:** Media.

**Estado de implementación:** Pendiente.

**Criterios de aceptación:**

- La navegación deberá identificar visualmente la sección activa.
- Al navegar hacia otra sección, deberá actualizarse el indicador correspondiente.
- No deberán permanecer activas simultáneamente varias opciones de navegación.
- El comportamiento deberá mantener la coherencia visual de la interfaz.

---

### 3.4. Módulo de gestión de inventarios

Este módulo comprende las operaciones relacionadas con la administración de productos, la consulta de información, la clasificación y el control de existencias.

#### RF-10 — Registrar productos

**Descripción:**

El sistema deberá permitir registrar nuevos productos dentro del inventario mediante un formulario.

**Usuario:**

Usuario autenticado.

**Propósito:**

Mantener actualizado el inventario con la información de los productos disponibles.

**Prioridad:** Alta.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` registra y guarda productos, pero no comprueba si el código ya existe. El formulario usa restricciones HTML para los campos obligatorios y numéricos; el guardado no repite estas validaciones ni muestra un mensaje de éxito. Falta completar estos comportamientos y verificar el flujo con pruebas funcionales.

**Datos iniciales del producto:**

- Código.
- Nombre.
- Categoría.
- Precio.
- Cantidad.
- Stock mínimo.

**Criterios de aceptación:**

- Los campos obligatorios deberán validarse.
- El código del producto deberá ser único.
- El precio deberá contener un valor numérico válido.
- La cantidad deberá contener un valor numérico válido y no negativo.
- El stock mínimo deberá contener un valor numérico válido y no negativo.
- El producto deberá almacenarse correctamente.
- El sistema deberá informar que el registro se realizó correctamente.
- El nuevo producto deberá aparecer en el listado de productos.

---

#### RF-11 — Consultar productos

**Descripción:**

El sistema deberá permitir visualizar los productos registrados en el inventario.

**Usuario:**

Usuario autenticado.

**Propósito:**

Facilitar la consulta y el control de la información almacenada.

**Prioridad:** Alta.

**Estado de implementación:** Implementado.

**Criterios de aceptación:**

- El sistema deberá mostrar un listado de productos.
- Cada producto deberá mostrar su información principal.
- La información mostrada deberá coincidir con los datos almacenados.
- El listado deberá actualizarse después de registrar, modificar o eliminar un producto.
- Los productos deberán continuar disponibles después de recargar la página, mientras permanezcan almacenados en `localStorage`.

---

#### RF-12 — Actualizar productos

**Descripción:**

El sistema deberá permitir modificar la información de un producto existente.

**Usuario:**

Usuario autenticado.

**Propósito:**

Mantener actualizada y corregir la información del inventario.

**Prioridad:** Alta.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` permite editar y guardar productos, pero no comprueba códigos duplicados ni muestra un mensaje de éxito. Cancelar o cerrar el diálogo no restablece `productoEditandoId`, por lo que «Nuevo producto» conserva el estado de la edición anterior. El flujo completo sigue pendiente de verificación funcional.

**Criterios de aceptación:**

- El usuario deberá poder seleccionar un producto existente.
- El sistema deberá mostrar la información actual del producto.
- El usuario deberá poder modificar los campos permitidos.
- Los nuevos valores deberán ser validados.
- Los cambios no deberán generar códigos de producto duplicados.
- Los cambios deberán almacenarse correctamente.
- El listado deberá reflejar la información actualizada.
- El sistema deberá informar que la actualización se realizó correctamente.

---

#### RF-13 — Eliminar productos

**Descripción:**

El sistema deberá permitir eliminar productos registrados en el inventario.

**Usuario:**

Usuario autenticado.

**Propósito:**

Retirar registros incorrectos o productos que ya no deban permanecer en el inventario.

**Prioridad:** Alta.

**Estado de implementación:** Implementado.

**Criterios de aceptación:**

- El usuario deberá poder seleccionar la opción de eliminar un producto.
- El sistema deberá solicitar confirmación antes de realizar la eliminación.
- Si el usuario cancela la operación, el producto deberá conservarse.
- Si el usuario confirma la operación, el producto deberá eliminarse del almacenamiento local.
- El producto eliminado deberá desaparecer del listado.

---

#### RF-14 — Buscar productos

**Descripción:**

El sistema deberá permitir localizar productos mediante un campo de búsqueda.

**Usuario:**

Usuario autenticado.

**Propósito:**

Facilitar el acceso rápido a la información cuando existan múltiples productos registrados.

**Prioridad:** Alta.

**Estado de implementación:** Pendiente.

**Criterios de aceptación:**

- El sistema deberá disponer de un campo de búsqueda.
- Se deberá permitir buscar productos por nombre.
- Se deberá permitir buscar productos por código.
- El sistema deberá mostrar únicamente los productos que coincidan con la búsqueda.
- Cuando no existan coincidencias, deberá informarse al usuario.
- Al limpiar la búsqueda deberá mostrarse nuevamente el listado completo.

---

#### RF-15 — Clasificar productos por categoría

**Descripción:**

El sistema deberá permitir asociar una categoría a cada producto.

**Usuario:**

Usuario autenticado.

**Propósito:**

Mejorar la organización de los productos registrados en el inventario.

**Prioridad:** Media.

**Estado de implementación:** Implementado.

**Implementación identificada:** `js/productos.js` permite registrar, mostrar y editar la categoría como texto libre. No hay un catálogo independiente de categorías ni un filtro funcional. Este comportamiento sigue pendiente de verificación funcional.

**Criterios de aceptación:**

- Cada producto deberá poder tener una categoría.
- La categoría deberá almacenarse junto con la información del producto.
- La categoría deberá mostrarse en la consulta del producto.
- La información de categoría deberá conservarse al editar otros campos del producto.
- El usuario deberá poder actualizar la categoría asignada.

---

#### RF-16 — Filtrar productos por categoría

**Descripción:**

El sistema deberá permitir filtrar los productos registrados según su categoría.

**Usuario:**

Usuario autenticado.

**Propósito:**

Facilitar la consulta de grupos específicos de productos dentro del inventario.

**Prioridad:** Media.

**Estado de implementación:** Pendiente.

**Dependencias:**

RF-15 — Clasificar productos por categoría.

**Criterios de aceptación:**

- El sistema deberá disponer de un mecanismo de selección de categorías.
- Al seleccionar una categoría, deberán mostrarse únicamente los productos asociados.
- El sistema deberá informar cuando no existan productos que coincidan con el filtro.
- Deberá existir una opción para visualizar nuevamente todos los productos.

---

#### RF-17 — Controlar existencias

**Descripción:**

El sistema deberá registrar y mostrar la cantidad disponible de cada producto.

**Usuario:**

Usuario autenticado.

**Propósito:**

Permitir conocer las existencias disponibles dentro del inventario.

**Prioridad:** Alta.

**Estado de implementación:** Por verificar.

**Implementación identificada:** Parcial. `js/productos.js` permite editar y mostrar la cantidad. El formulario impide valores negativos mediante restricciones HTML, pero el guardado no repite esa validación. Las validaciones y la persistencia siguen pendientes de verificación funcional.

**Criterios de aceptación:**

- Cada producto deberá almacenar una cantidad disponible.
- La cantidad deberá visualizarse en el listado de productos.
- La cantidad deberá poder modificarse mediante la edición del producto.
- El sistema no deberá aceptar cantidades negativas o valores inválidos.
- La cantidad actualizada deberá conservarse en `localStorage`.

**Alcance actual:**

El control de existencias se realiza mediante la modificación directa de las cantidades. No incluye todavía un sistema de movimientos de entrada y salida ni un historial de operaciones.

---

## 4. Resumen de requisitos funcionales

| Identificador | Módulo | Requisito | Prioridad | Estado |
|---|---|---|---|---|
| RF-01 | Acceso público | Visualizar página de inicio | Alta | Implementado |
| RF-02 | Autenticación | Registrar cuenta de usuario | Alta | Por verificar |
| RF-03 | Autenticación | Iniciar sesión | Alta | Por verificar |
| RF-04 | Autenticación | Cerrar sesión | Alta | Implementado |
| RF-05 | Dashboard | Visualizar dashboard | Alta | Por verificar |
| RF-06 | Dashboard | Visualizar indicadores del inventario | Alta | Pendiente |
| RF-07 | Dashboard | Mostrar alertas de stock bajo | Media | Por verificar |
| RF-08 | Dashboard | Visualizar información del usuario activo | Media | Pendiente |
| RF-09 | Dashboard | Identificar la sección activa del dashboard | Media | Pendiente |
| RF-10 | Inventarios | Registrar productos | Alta | Por verificar |
| RF-11 | Inventarios | Consultar productos | Alta | Implementado |
| RF-12 | Inventarios | Actualizar productos | Alta | Por verificar |
| RF-13 | Inventarios | Eliminar productos | Alta | Implementado |
| RF-14 | Inventarios | Buscar productos | Alta | Pendiente |
| RF-15 | Inventarios | Clasificar productos por categoría | Media | Implementado |
| RF-16 | Inventarios | Filtrar productos por categoría | Media | Pendiente |
| RF-17 | Inventarios | Controlar existencias | Alta | Por verificar |

---

## 5. Gestión y evolución de los requisitos

Los requisitos funcionales deberán mantenerse actualizados conforme evolucione el Gestor de Inventarios.

La incorporación de nuevas funcionalidades deberá contemplar:

- Identificación de la necesidad.
- Definición del requisito funcional.
- Asignación de un identificador único.
- Clasificación dentro del módulo correspondiente.
- Definición de criterios de aceptación.
- Evaluación de prioridades y dependencias.
- Actualización de los documentos relacionados.
- Implementación de la funcionalidad.
- Verificación mediante pruebas.

Los identificadores establecidos deberán conservarse para mantener la trazabilidad entre los requisitos, las historias de usuario, los casos de uso, la implementación y las pruebas de software.

Los nuevos requisitos deberán incorporarse mediante identificadores consecutivos, independientemente del módulo funcional al que pertenezcan.

Las funcionalidades futuras serán evaluadas y priorizadas de acuerdo con la planificación y evolución del producto.

La planificación estratégica de nuevos módulos y capacidades empresariales se establecerá en el roadmap del proyecto.

### 5.1. Estrategia de documentación modular

Conforme aumente la cantidad y complejidad de los requisitos funcionales, la documentación podrá organizarse mediante especificaciones independientes por módulos.

El documento general de requisitos funcionales mantendrá el catálogo de funcionalidades actuales y futuras del producto, sus identificadores y las referencias a sus especificaciones detalladas.

Los requisitos preliminares serán desarrollados progresivamente mediante fichas individuales cuando se incorporen a una etapa de análisis y desarrollo.

Las especificaciones detalladas podrán almacenarse en el directorio `modulos/`, dentro de la sección de requisitos del proyecto.

Cada especificación modular podrá incluir:

- Objetivos y alcance del módulo.
- Requisitos funcionales detallados.
- Actores involucrados.
- Dependencias.
- Datos requeridos.
- Reglas de negocio.
- Criterios de aceptación.
- Referencias a requisitos no funcionales.
- Referencias a casos de uso e historias de usuario.
- Referencias a casos de prueba.

Los identificadores de los requisitos deberán conservarse durante su traslado o ampliación documental.

Esta estrategia busca facilitar la escalabilidad, mantenibilidad, trazabilidad y consulta de la documentación, además de favorecer el desarrollo colaborativo del software.


### 5.2. Plantilla de especificación funcional

Para mantener una estructura uniforme, los nuevos requisitos funcionales detallados utilizarán la siguiente plantilla.

#### RF-XXX — Nombre del requisito

**Módulo:**

Nombre del módulo funcional.

**Descripción:**

Comportamiento que deberá proporcionar el sistema.

**Usuario o actor:**

Usuario, rol o sistema que interviene en la funcionalidad.

**Propósito:**

Necesidad o problema que pretende resolver.

**Prioridad:** Por evaluar.

**Estado de definición:** Propuesto.

**Estado de implementación:** Pendiente.

**Versión objetivo:** Por definir.

**Dependencias:**

- Requisitos o funcionalidades relacionadas.

**Datos requeridos:**

- Información necesaria para ejecutar la funcionalidad.

**Reglas de negocio:**

- Condiciones que deberán respetarse durante la operación.

**Criterios de aceptación:**

- Condiciones verificables que deberá cumplir la funcionalidad.

**Referencias:**

- Historias de usuario.
- Casos de uso.
- Requisitos no funcionales.
- Casos de prueba.
- Tareas de desarrollo.

**Observaciones:**

Consideraciones adicionales, restricciones o decisiones pendientes.

---

## 6. Requisitos funcionales para futuras etapas

Esta sección establece el catálogo preliminar de funcionalidades previstas para la evolución del Gestor de Inventarios hacia una plataforma de gestión de inventarios y operaciones empresariales.

Los requisitos aquí definidos representan capacidades potenciales del producto y constituyen una base para el análisis, la planificación, el diseño y la evaluación de nuevas funcionalidades.

### Consideraciones generales

- Estado de definición inicial: Propuesto.
- Estado de implementación inicial: Pendiente.
- Prioridad: Por evaluar.
- Versión objetivo: Por definir.
- Horizonte: Mediano y largo plazo.

La incorporación de estos requisitos estará condicionada por las necesidades de los usuarios, la viabilidad técnica, los recursos disponibles y la planificación establecida en el roadmap del producto.

Cada requisito será especificado detalladamente antes de iniciar su implementación, siguiendo la estrategia de documentación modular definida en este documento.

Los requisitos podrán modificarse, ampliarse, diferirse o descartarse como resultado del análisis funcional, las decisiones técnicas y las propuestas de los colaboradores.

---

### 6.1. Módulo de movimientos de inventario

**Objetivo:**

Controlar las variaciones de existencias mediante el registro de operaciones que permitan conocer el origen, motivo y responsable de cada movimiento.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-18 | Registrar entradas | Permitir registrar ingresos de productos y aumentar las existencias correspondientes. |
| RF-19 | Registrar salidas | Permitir registrar retiros de productos y disminuir las existencias disponibles. |
| RF-20 | Consultar movimientos | Mostrar el historial de entradas, salidas y demás operaciones realizadas. |
| RF-21 | Registrar ajustes | Permitir corregir diferencias de inventario indicando el motivo del ajuste. |
| RF-22 | Registrar devoluciones | Gestionar devoluciones que afecten las existencias. |
| RF-23 | Registrar pérdidas | Permitir registrar productos dañados, vencidos, extraviados o desperdiciados. |
| RF-24 | Anular movimientos | Permitir revertir operaciones autorizadas sin eliminar su historial. |
| RF-25 | Clasificar movimientos | Identificar los movimientos según su tipo, origen y motivo. |

**Reglas de negocio preliminares:**

- Cada movimiento deberá identificar el producto, cantidad, fecha, tipo y usuario responsable.
- Las cantidades de los movimientos deberán ser mayores que cero.
- Las salidas no deberán generar existencias negativas, salvo que exista una política empresarial expresamente definida.
- Las correcciones deberán conservar la trazabilidad de la operación original.
- Los movimientos confirmados deberán actualizar las existencias correspondientes.

---

### 6.2. Módulo de gestión avanzada de productos

**Objetivo:**

Ampliar la información y clasificación de los productos para responder a diferentes necesidades empresariales.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-26 | Gestionar categorías | Permitir crear, consultar, actualizar y desactivar categorías. |
| RF-27 | Gestionar subcategorías | Permitir organizar productos mediante clasificaciones jerárquicas. |
| RF-28 | Gestionar unidades de medida | Permitir registrar unidades como kilogramos, gramos, litros, cajas y unidades. |
| RF-29 | Gestionar códigos SKU | Permitir asignar y consultar identificadores internos de productos. |
| RF-30 | Gestionar códigos de barras | Permitir asociar códigos de barras a los productos. |
| RF-31 | Gestionar imágenes | Permitir incorporar y consultar imágenes de productos. |
| RF-32 | Gestionar estados de productos | Permitir activar, desactivar o archivar productos. |
| RF-33 | Configurar niveles de stock | Permitir establecer existencias mínimas, máximas y puntos de reposición. |
| RF-34 | Importar productos | Permitir registrar o actualizar productos mediante archivos compatibles. |
| RF-35 | Exportar productos | Permitir descargar información del catálogo en formatos compatibles. |
| RF-36 | Gestionar variantes | Permitir administrar variaciones de un producto, cuando corresponda. |
| RF-37 | Gestionar tipos de producto | Permitir clasificar registros como mercancías, materias primas, insumos o productos terminados. |

**Reglas de negocio preliminares:**

- Cada producto deberá contar con un identificador interno único.
- Los códigos SKU deberán ser únicos dentro del ámbito de la empresa correspondiente.
- Los productos desactivados deberán conservar su historial.
- Los productos asociados con movimientos históricos no deberán eliminarse físicamente sin evaluar las consecuencias sobre la integridad de la información.
- Las importaciones deberán validar los datos antes de confirmar su incorporación.

---

### 6.3. Módulo de proveedores

**Objetivo:**

Centralizar la información de los proveedores y facilitar el seguimiento de sus relaciones con los productos adquiridos.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-38 | Registrar proveedores | Permitir almacenar información comercial y de contacto. |
| RF-39 | Consultar proveedores | Permitir visualizar y buscar proveedores registrados. |
| RF-40 | Actualizar proveedores | Permitir modificar la información de los proveedores. |
| RF-41 | Desactivar proveedores | Permitir retirar proveedores activos sin perder su historial. |
| RF-42 | Asociar productos a proveedores | Permitir identificar los productos suministrados por cada proveedor. |
| RF-43 | Consultar historial comercial | Mostrar las operaciones de compra asociadas a un proveedor. |
| RF-44 | Comparar precios de proveedores | Permitir consultar y comparar precios históricos o vigentes de adquisición. |

---

### 6.4. Módulo de compras y abastecimiento

**Objetivo:**

Gestionar el proceso de adquisición y recepción de mercancías, insumos y materias primas.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-45 | Registrar solicitudes de compra | Permitir identificar productos que requieren adquisición. |
| RF-46 | Crear órdenes de compra | Permitir generar órdenes asociadas a proveedores y productos. |
| RF-47 | Gestionar órdenes de compra | Permitir consultar, actualizar, aprobar o cancelar órdenes según su estado. |
| RF-48 | Registrar recepción de mercancía | Permitir confirmar cantidades recibidas y actualizar las existencias. |
| RF-49 | Gestionar recepciones parciales | Permitir registrar entregas incompletas y cantidades pendientes. |
| RF-50 | Consultar historial de compras | Mostrar las operaciones de abastecimiento realizadas. |
| RF-51 | Registrar devoluciones a proveedores | Permitir gestionar devoluciones y actualizar las existencias correspondientes. |
| RF-52 | Generar sugerencias de reposición | Identificar necesidades de abastecimiento según los niveles de stock y las políticas definidas. |

**Reglas de negocio preliminares:**

- Una orden de compra no deberá incrementar automáticamente las existencias físicas.
- El incremento deberá producirse al confirmar la recepción de mercancía.
- Las recepciones parciales deberán conservar las cantidades pendientes.
- Las operaciones deberán relacionarse con los proveedores y movimientos correspondientes.

---

### 6.5. Módulo de materias primas e insumos

**Objetivo:**

Facilitar el control de los materiales utilizados en procesos de transformación, fabricación o producción.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-53 | Registrar materias primas | Permitir identificar los materiales utilizados en producción. |
| RF-54 | Consultar disponibilidad de materiales | Mostrar cantidades disponibles, reservadas y pendientes de reposición. |
| RF-55 | Registrar consumo de materiales | Permitir descontar las cantidades utilizadas en procesos productivos. |
| RF-56 | Gestionar insumos | Permitir controlar materiales auxiliares, empaques y suministros. |
| RF-57 | Gestionar conversiones de unidades | Permitir realizar conversiones válidas entre unidades compatibles. |
| RF-58 | Reservar materiales | Permitir asignar cantidades disponibles a órdenes de producción. |
| RF-59 | Consultar historial de consumo | Mostrar los materiales utilizados durante un período determinado. |

**Reglas de negocio preliminares:**

- Las materias primas deberán utilizar unidades de medida apropiadas.
- El consumo deberá quedar registrado como movimiento de inventario.
- Las reservas deberán diferenciarse de las existencias físicas.
- Las conversiones deberán aplicar factores previamente definidos y validados.

---

### 6.6. Módulo de productos terminados

**Objetivo:**

Controlar los productos obtenidos mediante procesos de fabricación o transformación.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-60 | Registrar productos terminados | Permitir identificar los productos resultantes de los procesos productivos. |
| RF-61 | Registrar cantidades producidas | Permitir incorporar al inventario los productos obtenidos mediante producción. |
| RF-62 | Consultar disponibilidad | Mostrar las existencias de productos terminados. |
| RF-63 | Consultar origen de producción | Permitir relacionar un producto terminado con su orden de producción. |
| RF-64 | Registrar despachos | Permitir registrar salidas de productos destinados a distribución o entrega. |
| RF-65 | Gestionar estados de calidad | Permitir identificar productos disponibles, retenidos, rechazados o pendientes de revisión. |

---

### 6.7. Módulo de producción

**Objetivo:**

Gestionar procesos de transformación de materias primas en productos terminados mediante órdenes y registros de producción.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-66 | Gestionar fórmulas de producción | Permitir definir las materias primas y cantidades necesarias para elaborar un producto. |
| RF-67 | Gestionar listas de materiales | Permitir administrar estructuras de materiales o BOM (Bill of Materials). |
| RF-68 | Crear órdenes de producción | Permitir establecer productos, cantidades y fechas previstas de fabricación. |
| RF-69 | Verificar disponibilidad de materiales | Comprobar si existen materiales suficientes para ejecutar una orden. |
| RF-70 | Gestionar estados de producción | Permitir controlar órdenes pendientes, en proceso, finalizadas o canceladas. |
| RF-71 | Registrar consumo real | Permitir registrar las cantidades efectivamente utilizadas durante la producción. |
| RF-72 | Registrar resultados de producción | Permitir registrar las cantidades obtenidas al finalizar una orden. |
| RF-73 | Registrar desperdicios de producción | Permitir identificar pérdidas y materiales desperdiciados durante el proceso. |
| RF-74 | Calcular rendimiento | Permitir comparar cantidades previstas con cantidades realmente obtenidas. |
| RF-75 | Calcular costos de producción | Permitir estimar costos a partir de los materiales y demás componentes definidos. |
| RF-76 | Consultar historial de producción | Mostrar las órdenes ejecutadas y sus resultados. |
| RF-77 | Planificar necesidades de materiales | Permitir calcular los materiales requeridos para órdenes de producción previstas. |

**Reglas de negocio preliminares:**

- Las órdenes deberán identificar los materiales requeridos y los productos esperados.
- Los consumos reales deberán conservarse independientemente de los consumos estimados.
- La confirmación de resultados deberá generar los movimientos de inventario correspondientes.
- Las modificaciones de fórmulas no deberán alterar el historial de órdenes previamente ejecutadas.
- La cancelación de órdenes deberá gestionar las reservas y consumos realizados según su estado.

Este módulo podrá incorporar progresivamente conceptos de planificación de requerimientos de materiales (MRP).

---

### 6.8. Módulo de almacenes y ubicaciones

**Objetivo:**

Administrar las existencias distribuidas en diferentes almacenes, bodegas y ubicaciones físicas.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-78 | Gestionar almacenes | Permitir crear, consultar, actualizar y desactivar almacenes. |
| RF-79 | Gestionar ubicaciones | Permitir definir zonas, estanterías y posiciones de almacenamiento. |
| RF-80 | Consultar stock por ubicación | Mostrar las cantidades disponibles en cada almacén o ubicación. |
| RF-81 | Registrar traslados | Permitir transferir existencias entre almacenes o ubicaciones. |
| RF-82 | Gestionar stock en tránsito | Permitir identificar productos enviados que todavía no han sido recibidos. |
| RF-83 | Gestionar reservas | Permitir reservar existencias para operaciones específicas. |
| RF-84 | Realizar conteos físicos | Permitir registrar cantidades verificadas físicamente. |
| RF-85 | Conciliar inventarios | Permitir comparar existencias físicas y registradas y gestionar las diferencias. |

**Reglas de negocio preliminares:**

- Cada traslado deberá identificar su ubicación de origen y destino.
- Los traslados no deberán incrementar las existencias totales de la empresa.
- Las reservas deberán afectar la disponibilidad sin modificar las existencias físicas.
- Las diferencias encontradas durante los conteos deberán documentarse.

Este módulo podrá incorporar progresivamente capacidades relacionadas con sistemas de gestión de almacenes (WMS).

---

### 6.9. Módulo de lotes y trazabilidad

**Objetivo:**

Permitir identificar el origen, ubicación, estado y recorrido de productos y materiales durante su ciclo operativo.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-86 | Registrar lotes | Permitir asociar cantidades de productos a identificadores de lote. |
| RF-87 | Gestionar fechas de fabricación | Permitir registrar y consultar fechas de elaboración. |
| RF-88 | Gestionar fechas de vencimiento | Permitir controlar la caducidad de productos y materiales. |
| RF-89 | Consultar trazabilidad de lotes | Mostrar el historial de operaciones asociadas a un lote. |
| RF-90 | Relacionar lotes de producción | Permitir identificar los lotes de materias primas utilizados en productos terminados. |
| RF-91 | Identificar productos próximos a vencer | Detectar productos cuyo vencimiento se encuentre dentro de un período configurado. |
| RF-92 | Bloquear lotes | Permitir restringir el uso o despacho de lotes por motivos de calidad. |
| RF-93 | Gestionar criterios de rotación | Permitir aplicar criterios de selección como FIFO y FEFO según corresponda. |
| RF-94 | Gestionar números de serie | Permitir identificar individualmente productos que requieran seguimiento específico. |

**Reglas de negocio preliminares:**

- Los movimientos de productos sujetos a control por lotes deberán identificar el lote correspondiente.
- Los lotes bloqueados no deberán estar disponibles para operaciones ordinarias.
- La trazabilidad deberá permitir consultar relaciones entre recepción, almacenamiento, producción y despacho.
- Los vencimientos deberán evaluarse según las políticas configuradas por la empresa.

---

### 6.10. Módulo de costos y precios

**Objetivo:**

Proporcionar información sobre los costos de adquisición, producción y valoración del inventario.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-95 | Registrar costos de adquisición | Permitir almacenar los costos asociados a la compra de productos. |
| RF-96 | Gestionar precios de referencia | Permitir registrar y actualizar precios comerciales de productos. |
| RF-97 | Consultar historial de precios | Conservar y mostrar las modificaciones de precios realizadas. |
| RF-98 | Consultar historial de costos | Permitir analizar las variaciones del costo de adquisición o producción. |
| RF-99 | Calcular valoración del inventario | Permitir determinar el valor de las existencias utilizando un método definido. |
| RF-100 | Gestionar métodos de valoración | Permitir configurar métodos de valoración compatibles con las políticas establecidas. |
| RF-101 | Consultar variaciones de costos | Mostrar diferencias de costos entre períodos u operaciones. |

**Reglas de negocio preliminares:**

- El costo de adquisición deberá diferenciarse del precio de venta o referencia.
- Los cambios de precio no deberán modificar los registros históricos de operaciones anteriores.
- Los métodos de valoración deberán definirse antes de calcular valores contables.
- Los valores monetarios deberán utilizar una precisión y moneda previamente establecidas.

El módulo tendrá inicialmente un propósito de control operativo y no sustituirá un sistema contable especializado.

---

### 6.11. Módulo de reportes e indicadores

**Objetivo:**

Transformar la información del inventario en datos útiles para el seguimiento de las operaciones y la toma de decisiones.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-102 | Generar reportes de existencias | Mostrar información consolidada de las cantidades disponibles. |
| RF-103 | Generar reportes de movimientos | Permitir consultar entradas, salidas y ajustes por períodos. |
| RF-104 | Generar reportes de valoración | Mostrar el valor del inventario según el método definido. |
| RF-105 | Generar reportes de compras | Mostrar cantidades, costos y operaciones por proveedor. |
| RF-106 | Generar reportes de producción | Mostrar órdenes, consumos, resultados y rendimientos. |
| RF-107 | Generar reportes de pérdidas | Mostrar desperdicios, daños, vencimientos y ajustes asociados. |
| RF-108 | Analizar rotación de inventario | Permitir evaluar el movimiento y permanencia de los productos. |
| RF-109 | Identificar productos sin movimiento | Detectar productos sin operaciones durante un período definido. |
| RF-110 | Visualizar indicadores empresariales | Mostrar KPI relacionados con inventarios y operaciones. |
| RF-111 | Filtrar reportes | Permitir seleccionar períodos, productos, categorías, almacenes y otros criterios. |
| RF-112 | Exportar reportes | Permitir descargar información en formatos como CSV, Excel o PDF. |
| RF-113 | Comparar períodos | Permitir comparar indicadores y resultados entre diferentes intervalos de tiempo. |

---

### 6.12. Módulo de autenticación y gestión de usuarios

**Objetivo:**

Evolucionar la autenticación demostrativa hacia un sistema centralizado de identidad y control de acceso.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-114 | Autenticar usuarios mediante servidor | Permitir validar las credenciales mediante servicios backend. |
| RF-115 | Gestionar sesiones | Permitir crear, validar, renovar y finalizar sesiones según la política definida. |
| RF-116 | Recuperar contraseñas | Permitir recuperar el acceso mediante un procedimiento seguro. |
| RF-117 | Cambiar contraseñas | Permitir actualizar credenciales mediante un proceso autorizado. |
| RF-118 | Gestionar perfiles | Permitir consultar y actualizar información personal autorizada. |
| RF-119 | Verificar correo electrónico | Permitir comprobar la propiedad de las direcciones de correo registradas. |
| RF-120 | Invitar usuarios | Permitir incorporar nuevos usuarios a una organización mediante invitaciones. |
| RF-121 | Gestionar estados de usuarios | Permitir activar, suspender o desactivar cuentas. |
| RF-122 | Gestionar roles | Permitir definir perfiles de acceso según responsabilidades. |
| RF-123 | Gestionar permisos | Permitir asignar acciones autorizadas a usuarios o roles. |
| RF-124 | Aplicar autorización | Restringir el acceso a recursos y operaciones según los permisos asignados. |
| RF-125 | Configurar autenticación adicional | Permitir incorporar mecanismos adicionales de verificación de identidad. |

**Roles preliminares del sistema:**

- Administrador de plataforma.
- Administrador de empresa.
- Supervisor de inventarios.
- Operario de almacén.
- Responsable de compras.
- Responsable de producción.
- Usuario de consulta.

Los roles definitivos deberán establecerse durante el análisis de seguridad y necesidades empresariales.

---

### 6.13. Módulo de alertas y notificaciones

**Objetivo:**

Informar oportunamente sobre condiciones del inventario que requieren atención.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-126 | Configurar alertas de inventario | Permitir establecer condiciones que generen alertas. |
| RF-127 | Notificar stock agotado | Informar cuando un producto no disponga de existencias. |
| RF-128 | Notificar exceso de stock | Informar cuando las existencias superen los límites configurados. |
| RF-129 | Notificar vencimientos | Informar sobre lotes próximos a vencer o vencidos. |
| RF-130 | Notificar compras pendientes | Informar sobre órdenes pendientes de recepción. |
| RF-131 | Notificar necesidades de producción | Informar sobre materiales insuficientes y órdenes que requieren atención. |
| RF-132 | Gestionar centro de notificaciones | Permitir consultar y marcar notificaciones como leídas. |
| RF-133 | Configurar preferencias | Permitir seleccionar los tipos y canales de notificación disponibles. |

---

### 6.14. Módulo de auditoría

**Objetivo:**

Proporcionar trazabilidad sobre las acciones relevantes realizadas dentro del sistema.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-134 | Registrar acciones de usuarios | Conservar información sobre operaciones relevantes. |
| RF-135 | Consultar historial de actividad | Permitir revisar las acciones realizadas por usuarios autorizados. |
| RF-136 | Registrar cambios de información | Identificar modificaciones relevantes y los valores afectados. |
| RF-137 | Registrar eventos de autenticación | Conservar información sobre accesos y eventos de seguridad. |
| RF-138 | Filtrar registros de auditoría | Permitir consultar eventos por fecha, usuario, módulo o tipo de acción. |
| RF-139 | Exportar registros de auditoría | Permitir descargar información autorizada para procesos de revisión. |

**Reglas de negocio preliminares:**

- Los registros deberán identificar la acción, fecha y responsable cuando sea posible.
- Los usuarios ordinarios no deberán modificar ni eliminar registros de auditoría.
- Los registros no deberán exponer contraseñas, credenciales ni información sensible innecesaria.
- La retención y eliminación controlada de registros deberá responder a políticas definidas.

---

### 6.15. Módulo de integraciones y servicios

**Objetivo:**

Facilitar la comunicación del Gestor de Inventarios con otros sistemas, herramientas y servicios tecnológicos.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-140 | Exponer servicios de inventario | Permitir acceder a operaciones autorizadas mediante una API. |
| RF-141 | Gestionar credenciales de integración | Permitir administrar accesos autorizados para sistemas externos. |
| RF-142 | Integrar lectores de códigos | Permitir localizar o registrar productos mediante dispositivos compatibles. |
| RF-143 | Integrar sistemas externos | Permitir intercambiar información con sistemas comerciales, contables o empresariales compatibles. |
| RF-144 | Emitir eventos de integración | Permitir notificar a sistemas externos sobre eventos relevantes mediante mecanismos definidos. |
| RF-145 | Consultar actividad de integraciones | Permitir identificar operaciones exitosas y errores de intercambio de información. |
| RF-146 | Migrar información | Permitir incorporar datos procedentes de otras herramientas o versiones anteriores. |

Las tecnologías, protocolos y contratos de integración deberán establecerse en la documentación de arquitectura y diseño.

---

### 6.16. Módulo de gestión multiempresa

**Objetivo:**

Permitir que diferentes empresas utilicen la plataforma de manera independiente, manteniendo la separación de su información y configuración.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-147 | Registrar organizaciones | Permitir crear cuentas empresariales dentro de la plataforma. |
| RF-148 | Gestionar información empresarial | Permitir administrar los datos generales de una organización. |
| RF-149 | Asociar usuarios a empresas | Permitir establecer la pertenencia de usuarios a organizaciones. |
| RF-150 | Gestionar permisos por empresa | Permitir definir los accesos de cada usuario dentro de una organización. |
| RF-151 | Seleccionar organización activa | Permitir cambiar entre organizaciones cuando el usuario disponga de acceso autorizado. |
| RF-152 | Gestionar sucursales | Permitir organizar las operaciones de diferentes sedes empresariales. |
| RF-153 | Configurar preferencias empresariales | Permitir definir moneda, zona horaria, unidades y configuraciones operativas. |
| RF-154 | Administrar organizaciones | Permitir activar, suspender o gestionar cuentas empresariales según políticas autorizadas. |
| RF-155 | Exportar información empresarial | Permitir que una organización obtenga sus propios datos mediante mecanismos autorizados. |
| RF-156 | Gestionar solicitudes de eliminación | Permitir solicitar el cierre de una cuenta empresarial y gestionar sus datos según políticas aplicables. |

**Reglas de negocio preliminares:**

- Cada organización deberá disponer de un ámbito de información independiente.
- Los usuarios únicamente deberán acceder a las organizaciones para las que tengan autorización.
- Los productos, almacenes, movimientos y demás recursos deberán asociarse al contexto empresarial correspondiente.
- La autorización deberá verificarse del lado del servidor.
- Las operaciones administrativas deberán quedar registradas cuando corresponda.

Este módulo constituirá una base funcional para la futura arquitectura multi-tenant de la plataforma.

---

### 6.17. Módulo de planes y suscripciones

**Objetivo:**

Evaluar e implementar mecanismos que permitan ofrecer el software como servicio mediante diferentes modalidades de acceso.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-157 | Gestionar planes de servicio | Permitir definir planes con capacidades y condiciones diferenciadas. |
| RF-158 | Consultar planes disponibles | Permitir visualizar las características y condiciones de cada plan. |
| RF-159 | Activar plan gratuito | Permitir utilizar las funcionalidades incluidas en la modalidad gratuita. |
| RF-160 | Contratar suscripciones | Permitir adquirir planes comerciales mediante un procedimiento autorizado. |
| RF-161 | Cambiar de plan | Permitir modificar el plan contratado según las condiciones establecidas. |
| RF-162 | Cancelar suscripciones | Permitir solicitar la cancelación de servicios contratados. |
| RF-163 | Gestionar pagos | Permitir procesar pagos mediante proveedores de servicios compatibles. |
| RF-164 | Consultar historial de pagos | Permitir consultar operaciones y estados de pago. |
| RF-165 | Gestionar límites de utilización | Permitir aplicar las condiciones y capacidades asociadas al plan contratado. |
| RF-166 | Gestionar acceso a funcionalidades | Permitir habilitar capacidades según los derechos asociados al plan. |
| RF-167 | Notificar eventos de suscripción | Informar sobre renovaciones, vencimientos y cambios de estado. |

**Reglas de negocio preliminares:**

- Las condiciones de cada plan deberán estar disponibles para los usuarios.
- Los cambios de plan deberán aplicar las políticas previamente definidas.
- La cancelación de una suscripción no deberá provocar la eliminación inmediata e injustificada de la información empresarial.
- El acceso a funcionalidades deberá verificarse del lado del servidor.
- Los datos de tarjetas de pago deberán ser gestionados mediante proveedores adecuados, evitando su almacenamiento directo en la plataforma.

El modelo comercial definitivo estará sujeto a estudios de viabilidad, costos de operación y validación del mercado.

---

### 6.18. Módulo de soporte y administración de plataforma

**Objetivo:**

Facilitar la operación, mantenimiento y atención de las necesidades de los usuarios de la plataforma.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-168 | Gestionar solicitudes de soporte | Permitir registrar y consultar solicitudes de asistencia. |
| RF-169 | Consultar centro de ayuda | Proporcionar documentación y recursos de utilización del sistema. |
| RF-170 | Reportar errores | Permitir comunicar problemas encontrados durante la utilización de la plataforma. |
| RF-171 | Enviar sugerencias | Permitir que los usuarios propongan mejoras funcionales. |
| RF-172 | Consultar estado del servicio | Permitir informar sobre incidencias y mantenimientos relevantes. |
| RF-173 | Administrar planes y organizaciones | Proporcionar herramientas autorizadas para la gestión operativa de la plataforma. |
| RF-174 | Consultar actividad de la plataforma | Permitir visualizar métricas operativas autorizadas para su administración. |
| RF-175 | Comunicar actualizaciones | Permitir informar sobre nuevas funcionalidades y cambios del servicio. |

---

### 6.19. Módulo de experiencia de usuario y personalización

**Objetivo:**

Adaptar progresivamente la interfaz y las herramientas del sistema a diferentes necesidades de los usuarios.

| ID | Requisito | Comportamiento esperado |
|---|---|---|
| RF-176 | Visualizar fecha y hora | Mostrar información temporal de acuerdo con la zona horaria configurada. |
| RF-177 | Gestionar preferencias visuales | Permitir configurar las opciones de apariencia disponibles. |
| RF-178 | Personalizar dashboard | Permitir seleccionar u organizar indicadores según las opciones habilitadas. |
| RF-179 | Gestionar preferencias regionales | Permitir configurar formatos de fecha, números e idioma cuando estén disponibles. |
| RF-180 | Realizar búsqueda global | Permitir localizar información autorizada en diferentes módulos. |
| RF-181 | Consultar guía de incorporación | Proporcionar orientación inicial a los usuarios nuevos. |
| RF-182 | Gestionar vistas y filtros | Permitir conservar preferencias de consulta cuando corresponda. |

---

## 7. Reglas de negocio

Las condiciones, políticas y restricciones relacionadas con los procesos empresariales se encuentran documentadas en la especificación de reglas de negocio del proyecto.

Los requisitos funcionales deberán respetar las reglas de negocio aplicables durante su diseño, implementación y verificación.

Las reglas preliminares incluidas en cada módulo deberán relacionarse con los identificadores correspondientes conforme se desarrollen las especificaciones detalladas.

Consultar: [Reglas de negocio](./reglas-de-negocio.md).

---

## 8. Resumen general de capacidades funcionales

| Módulo | Identificadores | Horizonte |
|---|---|---|
| Acceso público | RF-01 | Actual |
| Autenticación inicial | RF-02 a RF-04 | Actual |
| Dashboard | RF-05 a RF-09 | Actual y corto plazo |
| Gestión de inventarios | RF-10 a RF-17 | Actual y corto plazo |
| Movimientos de inventario | RF-18 a RF-25 | Futuro |
| Gestión avanzada de productos | RF-26 a RF-37 | Futuro |
| Proveedores | RF-38 a RF-44 | Futuro |
| Compras y abastecimiento | RF-45 a RF-52 | Futuro |
| Materias primas e insumos | RF-53 a RF-59 | Futuro |
| Productos terminados | RF-60 a RF-65 | Futuro |
| Producción | RF-66 a RF-77 | Futuro |
| Almacenes y ubicaciones | RF-78 a RF-85 | Futuro |
| Lotes y trazabilidad | RF-86 a RF-94 | Futuro |
| Costos y precios | RF-95 a RF-101 | Futuro |
| Reportes e indicadores | RF-102 a RF-113 | Futuro |
| Autenticación y usuarios | RF-114 a RF-125 | Futuro |
| Alertas y notificaciones | RF-126 a RF-133 | Futuro |
| Auditoría | RF-134 a RF-139 | Futuro |
| Integraciones y servicios | RF-140 a RF-146 | Futuro |
| Gestión multiempresa | RF-147 a RF-156 | Futuro |
| Planes y suscripciones | RF-157 a RF-167 | Futuro |
| Soporte y administración de plataforma | RF-168 a RF-175 | Futuro |
| Experiencia de usuario | RF-176 a RF-182 | Futuro |

El orden de los identificadores no determina necesariamente el orden de implementación.

Las prioridades, dependencias, etapas y objetivos de publicación deberán establecerse mediante la planificación del producto.

---

## 9. Funcionalidades sujetas a evaluación

Las siguientes capacidades podrán considerarse durante la evolución del producto, pero no forman parte de su alcance funcional comprometido:

- Gestión comercial de clientes.
- Gestión integral de ventas.
- Facturación electrónica.
- Contabilidad empresarial.
- Integración con sistemas POS.
- Integración con plataformas de comercio electrónico.
- Aplicaciones móviles nativas.
- Funcionamiento sin conexión.
- Pronósticos de demanda.
- Automatización avanzada de abastecimiento.
- Inteligencia artificial aplicada al inventario.
- Planificación avanzada de recursos empresariales.

La incorporación de estas capacidades deberá responder a necesidades empresariales verificadas y evitar una ampliación injustificada del alcance del producto.

---

## 10. Validación y aprobación de nuevos requisitos

Antes de incorporar un requisito futuro a una etapa de desarrollo, deberán evaluarse los siguientes aspectos:

- Problema empresarial que pretende resolver.
- Usuarios y procesos involucrados.
- Valor esperado para el producto.
- Descripción funcional detallada.
- Reglas de negocio aplicables.
- Criterios de aceptación.
- Dependencias funcionales y técnicas.
- Requisitos no funcionales relacionados.
- Viabilidad técnica y económica.
- Impacto sobre la arquitectura.
- Impacto sobre el modelo de datos.
- Prioridad y alcance.
- Estrategia de implementación y pruebas.

Una vez aprobado, el requisito deberá incorporarse a la planificación correspondiente y relacionarse con las tareas de desarrollo.

Las propuestas de colaboradores deberán evaluarse mediante el mismo proceso.

---

**Gestor de Inventarios — Especificación de requisitos funcionales**