
# Casos de prueba — Gestor de Inventarios

## 1. Introducción

Este documento contiene los casos de prueba definidos para verificar el funcionamiento del Gestor de Inventarios y comprobar el cumplimiento de los requisitos funcionales, requisitos no funcionales, reglas de negocio y criterios de aceptación.

Los casos de prueba establecen las condiciones, datos, acciones y resultados esperados que deberán evaluarse durante el desarrollo, mantenimiento y evolución del software.

El documento contempla:

- Casos de prueba correspondientes a la versión v1.0.0.
- Casos de prueba para las mejoras inmediatas.
- Casos de prueba relacionados con los requisitos no funcionales.
- Escenarios preliminares para los módulos empresariales futuros.
- Resultados históricos de pruebas.
- Criterios de registro de nuevas ejecuciones.

La estrategia general de ejecución se encuentra definida en el [Plan de pruebas](./plan-pruebas.md).

## 2. Objetivos

- Verificar el comportamiento de las funcionalidades.
- Comprobar los criterios de aceptación.
- Validar las reglas de negocio.
- Evaluar escenarios válidos e inválidos.
- Comprobar valores límite.
- Detectar defectos.
- Verificar la persistencia e integridad de los datos.
- Facilitar las pruebas de regresión.
- Permitir la reproducción de los escenarios.
- Mantener la trazabilidad con los requisitos.
- Facilitar la futura automatización de pruebas.
- Proporcionar una referencia para el desarrollo individual y colaborativo.

---

## 3. Identificación y clasificación

### 3.1. Identificadores

Los casos de prueba utilizarán la siguiente estructura:

`CP-XX`

Donde:

- `CP`: Caso de prueba.
- `XX`: Identificador numérico único.

La numeración podrá ampliarse progresivamente sin modificar los identificadores previamente asignados.

Los identificadores no deberán reutilizarse para representar casos de prueba diferentes.

### 3.2. Referencias documentales

| Prefijo | Elemento |
|---|---|
| CP | Caso de prueba |
| RF | Requisito funcional |
| RNF | Requisito no funcional |
| RN | Regla de negocio |
| CU | Caso de uso |
| HU | Historia de usuario |
| EP | Épica |
| BUG | Defecto |

Un caso de prueba podrá relacionarse con varios elementos documentales.

Un requisito podrá necesitar múltiples casos de prueba.

### 3.3. Prioridad

| Prioridad | Descripción |
|---|---|
| Alta | Verifica operaciones esenciales, integridad o condiciones de riesgo significativo. |
| Media | Verifica funcionalidades relevantes con impacto moderado. |
| Baja | Verifica condiciones secundarias o de impacto limitado. |

La prioridad deberá revisarse conforme evolucione el producto.

---

## 4. Estructura de un caso de prueba

Cada caso de prueba podrá contener los siguientes elementos:

| Campo | Descripción |
|---|---|
| Identificador | Código único del caso. |
| Título | Nombre descriptivo del escenario. |
| Objetivo | Comportamiento que se desea verificar. |
| Referencias | Requisitos, reglas, historias y casos de uso relacionados. |
| Tipo | Clasificación de la prueba. |
| Prioridad | Importancia de su ejecución. |
| Precondiciones | Condiciones necesarias antes de ejecutar la prueba. |
| Datos de prueba | Información utilizada durante la ejecución. |
| Pasos | Acciones que deberán realizarse. |
| Resultado esperado | Comportamiento correcto del sistema. |
| Postcondiciones | Estado esperado después de la ejecución, cuando corresponda. |

Los resultados obtenidos deberán registrarse por ejecución, evitando sustituir la definición del caso de prueba por los resultados de una única versión.

---

## 5. Estados de ejecución

| Estado | Descripción |
|---|---|
| No ejecutado | El caso está definido, pero no ha sido ejecutado en el ciclo evaluado. |
| Aprobado | El resultado obtenido coincide con el esperado. |
| Fallido | El resultado obtenido no cumple las condiciones esperadas. |
| Bloqueado | Existe una condición que impide completar la prueba. |
| No aplicable | El escenario no corresponde con el alcance evaluado. |

El estado de implementación de una funcionalidad es independiente del estado de ejecución de sus pruebas.

Los casos correspondientes a funcionalidades pendientes podrán diseñarse anticipadamente y ejecutarse cuando dichas funcionalidades estén disponibles.

---

## 6. Condiciones generales de ejecución

Salvo que un caso indique condiciones diferentes, deberán considerarse las siguientes:

- Utilizar una versión identificable del software.
- Ejecutar la aplicación en un entorno controlado.
- Utilizar datos ficticios.
- Preparar las precondiciones de cada escenario.
- Evitar afectar información que deba conservarse.
- Revisar los errores relevantes en la consola del navegador.
- Registrar los resultados reales.
- Conservar las evidencias cuando sean necesarias.
- Restaurar o preparar nuevamente los datos antes de ejecutar escenarios dependientes.

La versión actual utiliza autenticación y persistencia local con fines educativos.

Las pruebas de acceso al dashboard no constituyen una validación de seguridad equivalente a la autenticación y autorización del lado del servidor.

---

## 7. Datos de prueba de referencia

### 7.1. Usuarios

| Campo | Usuario A | Usuario B |
|---|---|---|
| Nombre | Usuario de prueba A | Usuario de prueba B |
| Correo | usuarioa@example.com | usuariob@example.com |
| Username | usuarioa | usuariob |

Las contraseñas deberán ser ficticias y cumplir las condiciones de registro aplicables.

### 7.2. Productos

| Código | Nombre | Categoría | Precio | Cantidad | Stock mínimo |
|---|---|---|---:|---:|---:|
| P001 | Arroz 1 kg | Alimentos | 4500 | 20 | 5 |
| P002 | Leche 1 L | Bebidas | 3800 | 3 | 5 |
| P003 | Azúcar 1 kg | Alimentos | 4200 | 10 | 10 |
| P004 | Aceite 1 L | Alimentos | 9500 | 0 | 5 |
| P005 | Jabón | Aseo | 2500 | 30 | 10 |

Estos datos constituyen referencias ilustrativas.

Cada escenario podrá utilizar registros independientes para evitar interferencias entre las pruebas.

---

## 8. Catálogo general de casos de prueba

| ID | Caso de prueba | Referencia principal | Prioridad |
|---|---|---|---|
| CP-01 | Registrar usuario correctamente | RF-02 | Alta |
| CP-02 | Registrar usuario con campos vacíos | RF-02 | Alta |
| CP-03 | Contraseñas de registro diferentes | RF-02 | Alta |
| CP-04 | Iniciar sesión correctamente | RF-03 | Alta |
| CP-05 | Iniciar sesión con credenciales incorrectas | RF-03 | Alta |
| CP-06 | Registrar producto correctamente | RF-10 | Alta |
| CP-07 | Registrar código duplicado | RF-10 | Alta |
| CP-08 | Consultar productos | RF-11 | Alta |
| CP-09 | Actualizar producto | RF-12 | Alta |
| CP-10 | Eliminar producto | RF-13 | Alta |
| CP-11 | Cancelar eliminación | RF-13 | Alta |
| CP-12 | Buscar producto por nombre | RF-14 | Alta |
| CP-13 | Buscar producto por código | RF-14 | Alta |
| CP-14 | Búsqueda sin resultados | RF-14 | Media |
| CP-15 | Asignar categoría | RF-15 | Media |
| CP-16 | Actualizar cantidad | RF-17 | Alta |
| CP-17 | Detectar stock bajo | RF-07 | Alta |
| CP-18 | Detectar stock suficiente | RF-07 | Alta |
| CP-19 | Persistencia después de recargar | RNF-03 | Alta |
| CP-20 | Cerrar sesión | RF-04 | Alta |
| CP-21 | Acceder sin sesión | RF-05 / RNF-06 | Alta |
| CP-22 | Registrar username duplicado | RF-02 | Alta |
| CP-23 | Registrar correo duplicado | RF-02 | Alta |
| CP-24 | Registrar correo inválido | RF-02 | Alta |
| CP-25 | Visualizar página de inicio | RF-01 | Alta |
| CP-26 | Navegar al registro | RF-01 | Media |
| CP-27 | Navegar al inicio de sesión | RF-01 | Media |
| CP-28 | Visualizar dashboard | RF-05 | Alta |
| CP-29 | Iniciar sesión con campos vacíos | RF-03 | Alta |
| CP-30 | Conservar sesión después de recargar | RF-03 | Alta |
| CP-31 | Registrar producto con campos vacíos | RF-10 | Alta |
| CP-32 | Registrar producto con precio negativo | RF-10 | Alta |
| CP-33 | Registrar producto con cantidad negativa | RF-10 / RF-17 | Alta |
| CP-34 | Registrar stock mínimo negativo | RF-10 / RF-17 | Alta |
| CP-35 | Registrar producto con valores no numéricos | RF-10 | Alta |
| CP-36 | Actualizar producto con código duplicado | RF-12 | Alta |
| CP-37 | Consultar inventario vacío | RF-11 | Media |
| CP-38 | Detectar stock igual al mínimo | RF-07 | Alta |
| CP-39 | Detectar producto sin existencias | RF-07 | Alta |
| CP-40 | Actualizar alerta al disminuir existencias | RF-07 / RF-17 | Alta |
| CP-41 | Retirar alerta al recuperar existencias | RF-07 / RF-17 | Alta |
| CP-42 | Conservar modificaciones | RNF-03 | Alta |
| CP-43 | Conservar eliminaciones | RNF-03 | Alta |
| CP-44 | Conservar usuarios registrados | RNF-03 | Alta |
| CP-45 | Visualizar cantidad de productos | RF-06 | Media |
| CP-46 | Visualizar indicador de stock bajo | RF-06 | Media |
| CP-47 | Visualizar unidades disponibles | RF-06 | Media |
| CP-48 | Visualizar valor estimado del inventario | RF-06 | Media |
| CP-49 | Actualizar indicadores | RF-06 | Alta |
| CP-50 | Visualizar usuario activo | RF-08 | Media |
| CP-51 | Identificar sección activa | RF-09 | Media |
| CP-52 | Filtrar productos por categoría | RF-16 | Media |
| CP-53 | Restablecer filtro de categoría | RF-16 | Media |
| CP-54 | Restablecer búsqueda | RF-14 | Media |
| CP-55 | Visualizar fecha y hora | RF-176 | Media |
| CP-56 | Evaluar usabilidad | RNF-01 | Media |
| CP-57 | Evaluar rendimiento básico | RNF-02 | Media |
| CP-58 | Evaluar compatibilidad | RNF-04 | Media |
| CP-59 | Evaluar mantenibilidad | RNF-05 | Media |
| CP-60 | Evaluar integridad y validaciones | RNF-07 | Alta |
| CP-61 | Evaluar diseño adaptable | RNF-08 | Media |
| CP-62 | Verificar independencia de backend | RNF-09 | Media |
| CP-63 | Verificar control de versiones | RNF-10 | Media |
| CP-64 | Evaluar accesibilidad | RNF-11 | Media |
| CP-65 | Evaluar consistencia visual | RNF-12 | Media |
| CP-66 | Evaluar funcionamiento multiplataforma | RNF-13 | Media |
| CP-67 | Ejecutar flujo completo del inventario | RF-02 a RF-17, según alcance | Alta |

Las prioridades constituyen una referencia inicial.

---

## 9. Casos de prueba detallados

### CP-01 — Registrar usuario correctamente

**Referencias:** RF-02, HU-02, CU-02.

**Tipo:** Funcional positiva.

**Prioridad:** Alta.

**Precondiciones:** El correo y el nombre de usuario no deben encontrarse registrados.

**Datos:** Usuario A y contraseña ficticia válida.

**Pasos:**

1. Abrir la pantalla de registro.
2. Completar los campos obligatorios.
3. Introducir contraseña y confirmación iguales.
4. Seleccionar Registrarse.
5. Comprobar el resultado.

**Resultado esperado:** El usuario queda registrado, recibe una confirmación y su información permanece almacenada.

### CP-02 — Intentar registrar usuario con campos vacíos

**Referencias:** RF-02, HU-02, CU-02, RNF-07.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Precondiciones:** Formulario de registro disponible.

**Pasos:**

1. Abrir el formulario.
2. Dejar vacío un campo obligatorio.
3. Completar los demás campos.
4. Intentar registrarse.
5. Repetir para los demás campos obligatorios.

**Resultado esperado:** El sistema impide el registro e informa que deben completarse los campos requeridos.

### CP-03 — Contraseñas de registro diferentes

**Referencias:** RF-02, HU-02, CU-02, RN-18.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Precondiciones:** Correo y username disponibles.

**Pasos:**

1. Completar el formulario.
2. Introducir una contraseña válida.
3. Introducir una confirmación diferente.
4. Intentar registrarse.

**Resultado esperado:** El sistema informa que las contraseñas no coinciden e impide crear la cuenta.

### CP-04 — Iniciar sesión correctamente

**Referencias:** RF-03, HU-03, CU-03.

**Tipo:** Funcional positiva.

**Prioridad:** Alta.

**Precondiciones:** Usuario registrado y ausencia de sesión activa.

**Pasos:**

1. Abrir el login.
2. Introducir credenciales válidas.
3. Seleccionar Iniciar sesión.
4. Comprobar la navegación.

**Resultado esperado:** Se establece una sesión local y el usuario accede al dashboard.

### CP-05 — Iniciar sesión con credenciales incorrectas

**Referencias:** RF-03, HU-03, CU-03, RNF-06.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Precondiciones:** Ausencia de sesión activa.

**Pasos:**

1. Abrir el login.
2. Introducir un identificador de usuario registrado.
3. Introducir una contraseña incorrecta.
4. Intentar iniciar sesión.
5. Repetir con un usuario inexistente.

**Resultado esperado:** El sistema rechaza las credenciales, muestra una indicación de error y no crea una sesión válida.

### CP-06 — Registrar producto correctamente

**Referencias:** RF-10, HU-10, CU-10.

**Tipo:** Funcional positiva.

**Prioridad:** Alta.

**Precondiciones:** Sesión activa y código de producto disponible.

**Datos:** Producto P001.

**Pasos:**

1. Acceder al catálogo.
2. Abrir el formulario de registro de productos.
3. Completar los campos correspondientes.
4. Guardar el producto.
5. Consultar el listado.

**Resultado esperado:** El producto queda almacenado y aparece en el listado con los datos ingresados.

### CP-07 — Intentar registrar código duplicado

**Referencias:** RF-10, HU-10, CU-10, RN-19.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Precondiciones:** Existe un producto con código P001.

**Pasos:**

1. Abrir el formulario de registro.
2. Introducir el código P001.
3. Completar los demás campos con datos válidos.
4. Guardar.

**Resultado esperado:** El sistema impide el registro duplicado, informa el motivo y conserva el producto original.

### CP-08 — Consultar productos

**Referencias:** RF-11, HU-11, CU-11.

**Tipo:** Funcional positiva.

**Prioridad:** Alta.

**Precondiciones:** Existen productos almacenados.

**Pasos:**

1. Iniciar sesión.
2. Acceder al catálogo.
3. Comparar los registros visibles con los productos de prueba almacenados.

**Resultado esperado:** El sistema muestra los productos correspondientes con información consistente.

### CP-09 — Actualizar producto

**Referencias:** RF-12, HU-12, CU-12.

**Tipo:** Funcional positiva.

**Prioridad:** Alta.

**Precondiciones:** Existe el producto P001.

**Pasos:**

1. Seleccionar el producto.
2. Abrir la opción de edición.
3. Modificar el nombre o precio con valores válidos.
4. Guardar los cambios.
5. Consultar el producto.

**Resultado esperado:** Los cambios quedan almacenados y visibles sin generar un registro duplicado.

### CP-10 — Eliminar producto

**Referencias:** RF-13, HU-13, CU-13, RN-23.

**Tipo:** Funcional positiva.

**Prioridad:** Alta.

**Precondiciones:** Existe un producto de prueba que puede eliminarse.

**Pasos:**

1. Seleccionar el producto.
2. Seleccionar Eliminar.
3. Confirmar la operación.
4. Consultar el catálogo.

**Resultado esperado:** El producto desaparece del inventario y los demás registros permanecen sin modificaciones indebidas.

### CP-11 — Cancelar eliminación

**Referencias:** RF-13, HU-13, CU-13, RN-23.

**Tipo:** Funcional alternativa.

**Prioridad:** Alta.

**Precondiciones:** Existe un producto almacenado.

**Pasos:**

1. Seleccionar Eliminar.
2. Cancelar la operación.
3. Consultar nuevamente el catálogo.

**Resultado esperado:** El producto permanece almacenado y conserva sus datos.

### CP-12 — Buscar producto por nombre

**Referencias:** RF-14, HU-14, CU-14.

**Tipo:** Funcional positiva.

**Prioridad:** Alta.

**Precondiciones:** Funcionalidad de búsqueda disponible y producto P001 registrado.

**Datos:** Arroz.

**Pasos:**

1. Acceder al catálogo.
2. Introducir el nombre de búsqueda.
3. Consultar los resultados.

**Resultado esperado:** Se muestran los productos que coinciden con el criterio definido para la búsqueda.

### CP-13 — Buscar producto por código

**Referencias:** RF-14, HU-14, CU-14.

**Tipo:** Funcional positiva.

**Prioridad:** Alta.

**Precondiciones:** Funcionalidad de búsqueda disponible.

**Datos:** P001.

**Pasos:**

1. Introducir el código P001.
2. Consultar los resultados.

**Resultado esperado:** Se muestra el producto correspondiente al código ingresado.

### CP-14 — Búsqueda sin resultados

**Referencias:** RF-14, HU-14, CU-14.

**Tipo:** Funcional alternativa.

**Prioridad:** Media.

**Precondiciones:** Funcionalidad de búsqueda disponible.

**Datos:** ProductoInexistente999.

**Pasos:**

1. Introducir un criterio sin coincidencias.
2. Consultar los resultados.

**Resultado esperado:** No se muestran productos incorrectos y el sistema presenta un estado comprensible de ausencia de resultados.

### CP-15 — Asignar categoría

**Referencias:** RF-15, HU-15, CU-15.

**Tipo:** Funcional positiva.

**Prioridad:** Media.

**Precondiciones:** La asignación de categorías se encuentra disponible.

**Pasos:**

1. Registrar o editar un producto.
2. Asignar la categoría Alimentos.
3. Guardar.
4. Consultar el producto.

**Resultado esperado:** La categoría queda asociada, almacenada y visible.

### CP-16 — Actualizar cantidad

**Referencias:** RF-17, HU-17, CU-17, RN-20.

**Tipo:** Funcional positiva.

**Prioridad:** Alta.

**Precondiciones:** Producto existente con cantidad 20.

**Pasos:**

1. Editar el producto.
2. Cambiar la cantidad a 15.
3. Guardar.
4. Consultar el registro.

**Resultado esperado:** La cantidad queda actualizada a 15 y se conserva correctamente.

### CP-17 — Detectar stock bajo

**Referencias:** RF-07, HU-07, CU-07, RN-22.

**Tipo:** Funcional y análisis de valores límite.

**Prioridad:** Alta.

**Datos:**

- Cantidad: 3.
- Stock mínimo: 5.

**Pasos:**

1. Registrar o editar un producto con los valores definidos.
2. Guardar.
3. Consultar las alertas.

**Resultado esperado:** El producto aparece en las alertas de stock bajo.

### CP-18 — Detectar stock suficiente

**Referencias:** RF-07, HU-07, CU-07, RN-22.

**Tipo:** Funcional y análisis de valores límite.

**Prioridad:** Alta.

**Datos:**

- Cantidad: 10.
- Stock mínimo: 5.

**Pasos:**

1. Registrar o editar el producto.
2. Guardar.
3. Consultar las alertas.

**Resultado esperado:** El producto no aparece entre las alertas de stock bajo.

### CP-19 — Persistencia después de recargar

**Referencias:** RF-10, RF-11, RNF-03.

**Tipo:** Persistencia.

**Prioridad:** Alta.

**Pasos:**

1. Registrar un producto válido.
2. Recargar la página.
3. Consultar nuevamente el inventario.

**Resultado esperado:** El producto continúa almacenado y visible con los mismos datos.

### CP-20 — Cerrar sesión

**Referencias:** RF-04, HU-04, CU-04.

**Tipo:** Funcional y transición de estado.

**Prioridad:** Alta.

**Precondiciones:** Sesión activa.

**Pasos:**

1. Seleccionar Cerrar sesión.
2. Comprobar la navegación.
3. Intentar acceder directamente al dashboard.

**Resultado esperado:** La sesión local termina, el usuario regresa al login y el acceso posterior al dashboard requiere una nueva sesión.

### CP-21 — Intentar acceder sin sesión

**Referencias:** RF-05, CU-05, RNF-06.

**Tipo:** Control de acceso demostrativo.

**Prioridad:** Alta.

**Precondiciones:** Ausencia de sesión activa.

**Pasos:**

1. Abrir directamente la dirección del dashboard.
2. Comprobar la respuesta de la aplicación.

**Resultado esperado:** El sistema redirige al usuario al inicio de sesión.

Esta prueba verifica el comportamiento de navegación y no una frontera de seguridad del lado del servidor.

### CP-22 — Registrar nombre de usuario duplicado

**Referencias:** RF-02, HU-02, CU-02, RN-17.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Precondiciones:** Existe Usuario A.

**Pasos:**

1. Abrir el formulario de registro.
2. Introducir un correo diferente.
3. Introducir el username de Usuario A.
4. Completar los demás campos correctamente.
5. Intentar registrarse.

**Resultado esperado:** El sistema informa que el nombre de usuario ya está registrado e impide crear una cuenta duplicada.

### CP-23 — Registrar correo electrónico duplicado

**Referencias:** RF-02, HU-02, CU-02, RN-16.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Precondiciones:** Existe Usuario A.

**Pasos:**

1. Abrir el formulario de registro.
2. Introducir el correo de Usuario A.
3. Utilizar un username diferente.
4. Completar los demás campos correctamente.
5. Intentar registrarse.

**Resultado esperado:** El sistema informa que el correo ya está registrado e impide crear la cuenta.

### CP-24 — Registrar correo electrónico inválido

**Referencias:** RF-02, HU-02, CU-02, RNF-07.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Datos:** correo-invalido.

**Pasos:**

1. Abrir el formulario de registro.
2. Introducir el correo inválido.
3. Completar los demás campos correctamente.
4. Intentar registrarse.

**Resultado esperado:** El sistema impide completar el registro e informa que el correo debe tener un formato válido.

---

## 10. Casos de prueba adicionales para el alcance actual

### CP-25 — Visualizar página de inicio

**Referencias:** RF-01, HU-01, CU-01.

**Tipo:** Funcional e interfaz.

**Prioridad:** Alta.

**Pasos:**

1. Abrir la dirección principal de la aplicación.
2. Comprobar la carga de los recursos.
3. Revisar el contenido principal y las llamadas a la acción.

**Resultado esperado:** La página de inicio se visualiza correctamente y permite acceder a las opciones públicas.

### CP-26 — Navegar al registro

**Referencias:** RF-01, HU-01, CU-01.

**Tipo:** Navegación.

**Prioridad:** Media.

**Pasos:**

1. Abrir la página de inicio.
2. Seleccionar la opción de registro.

**Resultado esperado:** Se abre correctamente la pantalla de registro.

### CP-27 — Navegar al inicio de sesión

**Referencias:** RF-01, HU-01, CU-01.

**Tipo:** Navegación.

**Prioridad:** Media.

**Pasos:**

1. Abrir la página de inicio.
2. Seleccionar la opción de inicio de sesión.

**Resultado esperado:** Se abre correctamente la pantalla de login.

### CP-28 — Visualizar dashboard

**Referencias:** RF-05, HU-05, CU-05.

**Tipo:** Funcional e interfaz.

**Prioridad:** Alta.

**Precondiciones:** Sesión activa.

**Pasos:**

1. Acceder al dashboard.
2. Revisar la barra lateral.
3. Consultar las secciones disponibles.
4. Utilizar los enlaces de navegación.

**Resultado esperado:** El dashboard presenta las secciones implementadas y permite acceder a ellas.

### CP-29 — Iniciar sesión con campos vacíos

**Referencias:** RF-03, HU-03, CU-03, RNF-07.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Pasos:**

1. Abrir el login.
2. Dejar vacío uno o varios campos obligatorios.
3. Intentar iniciar sesión.

**Resultado esperado:** El sistema impide establecer una sesión y presenta una indicación de validación.

### CP-30 — Conservar sesión después de recargar

**Referencias:** RF-03, RNF-03.

**Tipo:** Persistencia.

**Prioridad:** Alta.

**Precondiciones:** Sesión local activa.

**Pasos:**

1. Acceder al dashboard.
2. Recargar la página.
3. Comprobar el acceso.

**Resultado esperado:** La sesión continúa activa según el comportamiento definido para la versión local.

### CP-31 — Registrar producto con campos vacíos

**Referencias:** RF-10, HU-10, CU-10, RNF-07.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Pasos:**

1. Abrir el formulario de productos.
2. Dejar vacío un campo obligatorio.
3. Completar los demás campos.
4. Intentar guardar.
5. Repetir para los demás campos obligatorios.

**Resultado esperado:** El sistema impide registrar productos incompletos.

### CP-32 — Registrar producto con precio negativo

**Referencias:** RF-10, RN-03, RNF-07.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Datos:** Precio = -100.

**Pasos:**

1. Completar el formulario de productos.
2. Introducir un precio negativo.
3. Intentar guardar.

**Resultado esperado:** El sistema rechaza el valor y no crea un registro inválido.

### CP-33 — Registrar producto con cantidad negativa

**Referencias:** RF-10, RF-17, RN-20.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Datos:** Cantidad = -1.

**Pasos:**

1. Completar el formulario de productos.
2. Introducir una cantidad negativa.
3. Intentar guardar.

**Resultado esperado:** El sistema impide almacenar existencias negativas.

### CP-34 — Registrar stock mínimo negativo

**Referencias:** RF-10, RF-17, RN-21.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Datos:** Stock mínimo = -1.

**Pasos:**

1. Completar el formulario.
2. Introducir un stock mínimo negativo.
3. Intentar guardar.

**Resultado esperado:** El sistema rechaza el stock mínimo inválido.

### CP-35 — Registrar valores no numéricos

**Referencias:** RF-10, RNF-07.

**Tipo:** Validación de datos.

**Prioridad:** Alta.

**Pasos:**

1. Intentar introducir texto en los campos numéricos.
2. Intentar guardar información inválida.
3. Consultar el resultado.

**Resultado esperado:** Los controles de entrada o las validaciones impiden almacenar valores no numéricos.

### CP-36 — Actualizar producto con código duplicado

**Referencias:** RF-12, RN-19.

**Tipo:** Funcional negativa.

**Prioridad:** Alta.

**Precondiciones:** Existen P001 y P002.

**Pasos:**

1. Editar P002.
2. Cambiar su código a P001, si la edición del código está permitida.
3. Intentar guardar.

**Resultado esperado:** No se generan códigos duplicados.

Si el código no puede editarse por diseño, se registrará la condición y se determinará la aplicabilidad del escenario.

### CP-37 — Consultar inventario vacío

**Referencias:** RF-11, HU-11, CU-11.

**Tipo:** Funcional alternativa.

**Prioridad:** Media.

**Precondiciones:** Inventario de prueba sin productos.

**Pasos:**

1. Acceder al catálogo.
2. Consultar el contenido.

**Resultado esperado:** El sistema presenta un catálogo vacío comprensible, sin registros ficticios ni errores que impidan su utilización.

### CP-38 — Detectar stock igual al mínimo

**Referencias:** RF-07, RN-22.

**Tipo:** Análisis de valores límite.

**Prioridad:** Alta.

**Datos:**

- Cantidad: 10.
- Stock mínimo: 10.

**Pasos:**

1. Registrar o editar el producto.
2. Guardar.
3. Consultar las alertas.

**Resultado esperado:** El producto aparece en las alertas porque la cantidad es igual al stock mínimo.

### CP-39 — Detectar producto sin existencias

**Referencias:** RF-07, RF-17, RN-22.

**Tipo:** Análisis de valores límite.

**Prioridad:** Alta.

**Datos:**

- Cantidad: 0.
- Stock mínimo: 5.

**Pasos:**

1. Registrar o editar el producto.
2. Guardar.
3. Consultar las alertas.

**Resultado esperado:** El producto aparece entre los productos con stock bajo.

### CP-40 — Actualizar alerta al disminuir existencias

**Referencias:** RF-07, RF-17, RN-22.

**Tipo:** Transición de estado.

**Prioridad:** Alta.

**Precondiciones:** Producto con cantidad 20 y stock mínimo 5.

**Pasos:**

1. Comprobar que el producto no presenta alerta.
2. Editar la cantidad y establecerla en 3.
3. Guardar.
4. Consultar las alertas.

**Resultado esperado:** El producto aparece en las alertas sin necesidad de modificar manualmente su estado.

### CP-41 — Retirar alerta al recuperar existencias

**Referencias:** RF-07, RF-17, RN-22.

**Tipo:** Transición de estado.

**Prioridad:** Alta.

**Precondiciones:** Producto con cantidad 3 y stock mínimo 5.

**Pasos:**

1. Comprobar que el producto presenta alerta.
2. Cambiar la cantidad a 20.
3. Guardar.
4. Consultar nuevamente las alertas.

**Resultado esperado:** El producto deja de aparecer en las alertas de stock bajo.

### CP-42 — Conservar modificaciones

**Referencias:** RF-12, RNF-03.

**Tipo:** Persistencia.

**Prioridad:** Alta.

**Pasos:**

1. Editar un producto.
2. Guardar los cambios.
3. Recargar la página.
4. Consultar nuevamente el registro.

**Resultado esperado:** Las modificaciones permanecen almacenadas.

### CP-43 — Conservar eliminaciones

**Referencias:** RF-13, RNF-03.

**Tipo:** Persistencia.

**Prioridad:** Alta.

**Pasos:**

1. Eliminar un producto de prueba.
2. Confirmar la operación.
3. Recargar la página.
4. Consultar el catálogo.

**Resultado esperado:** El producto eliminado no vuelve a aparecer.

### CP-44 — Conservar usuarios registrados

**Referencias:** RF-02, RF-03, RNF-03.

**Tipo:** Persistencia.

**Prioridad:** Alta.

**Pasos:**

1. Registrar un usuario de prueba.
2. Cerrar la sesión si existe.
3. Recargar la aplicación.
4. Iniciar sesión con las credenciales registradas.

**Resultado esperado:** La cuenta continúa disponible dentro del mismo origen y perfil del navegador.

---

## 11. Casos de prueba para mejoras inmediatas

Los siguientes casos deberán ejecutarse cuando las funcionalidades correspondientes se encuentren disponibles.

### CP-45 — Visualizar cantidad de productos

**Referencias:** RF-06, HU-06, CU-06.

**Tipo:** Funcional.

**Prioridad:** Media.

**Precondiciones:** Cinco productos diferentes registrados.

**Pasos:**

1. Acceder al dashboard.
2. Consultar el indicador de productos.

**Resultado esperado:** El indicador presenta cinco registros de productos, según la definición funcional correspondiente.

### CP-46 — Visualizar indicador de stock bajo

**Referencias:** RF-06, RF-07, RN-22.

**Tipo:** Funcional.

**Prioridad:** Media.

**Datos:** Los cinco productos de referencia del apartado 7.2.

**Pasos:**

1. Registrar los cinco productos.
2. Consultar el indicador de stock bajo.
3. Comparar el resultado con las alertas.

**Resultado esperado:** El indicador presenta tres productos con stock bajo: P002, P003 y P004.

### CP-47 — Visualizar unidades disponibles

**Referencias:** RF-06, RF-17.

**Tipo:** Funcional.

**Prioridad:** Media.

**Precondiciones:** Los cinco productos de referencia utilizan cantidades compatibles para su agregación.

**Pasos:**

1. Registrar los productos.
2. Consultar el indicador de unidades.
3. Comparar con la suma de las cantidades.

**Resultado esperado:** El indicador presenta 63 unidades.

En futuras versiones no deberán agregarse unidades de medida incompatibles sin una conversión definida.

### CP-48 — Visualizar valor estimado del inventario

**Referencias:** RF-06, HU-06, CU-06.

**Tipo:** Funcional y cálculo.

**Prioridad:** Media.

**Precondiciones:** Indicador disponible y fórmula aprobada.

**Pasos:**

1. Registrar los cinco productos de referencia.
2. Calcular el resultado esperado según la fórmula definida.
3. Consultar el indicador.
4. Comparar ambos resultados.

**Resultado esperado:** Si se adopta la fórmula de precio por cantidad, el indicador deberá presentar un valor estimado de 218400.

La estimación no deberá interpretarse como valoración contable sin una metodología de costos definida.

### CP-49 — Actualizar indicadores

**Referencias:** RF-06, RF-10, RF-12, RF-13.

**Tipo:** Integración funcional.

**Prioridad:** Alta.

**Pasos:**

1. Consultar los indicadores iniciales.
2. Registrar un producto.
3. Modificar su cantidad.
4. Eliminar el producto.
5. Comprobar los indicadores después de cada operación.

**Resultado esperado:** Los indicadores se actualizan y permanecen consistentes con los datos almacenados.

### CP-50 — Visualizar usuario activo

**Referencias:** RF-08, HU-08, CU-08.

**Tipo:** Funcional.

**Prioridad:** Media.

**Pasos:**

1. Iniciar sesión con Usuario A.
2. Consultar la información del usuario en el dashboard.
3. Cerrar sesión.
4. Iniciar sesión con Usuario B.
5. Consultar nuevamente la información.

**Resultado esperado:** Se presenta la información correspondiente al usuario de la sesión activa.

### CP-51 — Identificar sección activa

**Referencias:** RF-09, HU-09, CU-09.

**Tipo:** Interfaz y navegación.

**Prioridad:** Media.

**Pasos:**

1. Acceder al dashboard.
2. Seleccionar Resumen.
3. Seleccionar Alertas.
4. Seleccionar Productos.
5. Comprobar el estado visual de la navegación.

**Resultado esperado:** La opción activa corresponde con la sección seleccionada, según el comportamiento definido.

### CP-52 — Filtrar productos por categoría

**Referencias:** RF-16, HU-16, CU-16.

**Tipo:** Funcional.

**Prioridad:** Media.

**Precondiciones:** Existen productos de diferentes categorías.

**Pasos:**

1. Acceder al catálogo.
2. Seleccionar Alimentos.
3. Consultar los resultados.

**Resultado esperado:** Se muestran únicamente los productos pertenecientes a la categoría seleccionada.

### CP-53 — Restablecer filtro de categoría

**Referencias:** RF-16, HU-16, CU-16.

**Tipo:** Funcional alternativa.

**Prioridad:** Media.

**Pasos:**

1. Aplicar un filtro de categoría.
2. Seleccionar la opción para mostrar todas las categorías.
3. Consultar el catálogo.

**Resultado esperado:** Se recuperan todos los productos que cumplen los demás criterios de búsqueda activos.

### CP-54 — Restablecer búsqueda

**Referencias:** RF-14, HU-14, CU-14.

**Tipo:** Funcional alternativa.

**Prioridad:** Media.

**Pasos:**

1. Realizar una búsqueda.
2. Eliminar el texto ingresado.
3. Consultar los resultados.

**Resultado esperado:** Se recuperan los productos que cumplen los demás filtros activos.

### CP-55 — Visualizar fecha y hora

**Referencias:** RF-176, HU-121, CU-150.

**Tipo:** Funcional e interfaz.

**Prioridad:** Media.

**Pasos:**

1. Acceder al dashboard.
2. Consultar la fecha y hora.
3. Comparar con la referencia temporal correspondiente.
4. Comprobar su actualización según el comportamiento definido.

**Resultado esperado:** La fecha y hora se presentan correctamente conforme al formato y zona horaria establecidos.

---

## 12. Casos de prueba relacionados con requisitos no funcionales

### CP-56 — Evaluar usabilidad

**Referencia:** RNF-01.

**Tipo:** Usabilidad.

**Prioridad:** Media.

**Pasos:**

1. Seleccionar usuarios o evaluadores.
2. Solicitar la ejecución de operaciones básicas.
3. Registrar dificultades y errores de interacción.
4. Evaluar los resultados conforme a los criterios definidos.

**Resultado esperado:** Los usuarios pueden completar las tareas establecidas bajo las condiciones de evaluación.

Los criterios cuantitativos deberán definirse antes de emitir una aprobación formal.

### CP-57 — Evaluar rendimiento básico

**Referencia:** RNF-02.

**Tipo:** Rendimiento.

**Prioridad:** Media.

**Pasos:**

1. Definir navegador, dispositivo, volumen de datos y condiciones de ejecución.
2. Medir las operaciones seleccionadas mediante herramientas del navegador.
3. Repetir las mediciones.
4. Comparar los resultados con los límites establecidos.

**Resultado esperado:** El sistema cumple los tiempos de respuesta definidos para el escenario.

No deberá declararse cumplimiento sin condiciones y métricas de referencia suficientes.

### CP-58 — Evaluar compatibilidad

**Referencia:** RNF-04.

**Tipo:** Compatibilidad.

**Prioridad:** Media.

**Pasos:**

1. Seleccionar los navegadores que serán evaluados.
2. Registrar sus versiones.
3. Ejecutar las operaciones esenciales.
4. Comparar los comportamientos.

**Resultado esperado:** Las funcionalidades evaluadas se ejecutan correctamente en los navegadores seleccionados.

### CP-59 — Evaluar mantenibilidad

**Referencia:** RNF-05.

**Tipo:** Revisión técnica.

**Prioridad:** Media.

**Pasos:**

1. Revisar la organización de archivos.
2. Examinar la separación de responsabilidades.
3. Comprobar la nomenclatura.
4. Identificar duplicaciones y complejidad innecesaria.
5. Revisar el cumplimiento de las convenciones vigentes.

**Resultado esperado:** El código cumple los criterios de mantenibilidad establecidos.

Esta evaluación podrá realizarse mediante revisión estática sin ejecutar el software.

### CP-60 — Evaluar integridad y validaciones

**Referencia:** RNF-07.

**Tipo:** Validación e integridad.

**Prioridad:** Alta.

**Pasos:**

1. Ejecutar los escenarios de datos válidos.
2. Ejecutar los escenarios de datos inválidos.
3. Revisar los registros almacenados.
4. Comprobar que los errores no generen modificaciones indebidas.

**Resultado esperado:** Los datos se mantienen consistentes dentro de las operaciones y validaciones implementadas.

Este caso agrupa verificaciones relacionadas y no sustituye sus casos individuales.

### CP-61 — Evaluar diseño adaptable

**Referencia:** RNF-08.

**Tipo:** Interfaz y compatibilidad.

**Prioridad:** Media.

**Pasos:**

1. Seleccionar resoluciones de escritorio, tableta y móvil.
2. Abrir las pantallas principales.
3. Revisar formularios, botones y navegación.
4. Comprobar el acceso a los elementos esenciales.

**Resultado esperado:** Las interfaces cumplen los criterios de adaptación definidos para cada tamaño de pantalla.

### CP-62 — Verificar independencia de backend

**Referencia:** RNF-09.

**Tipo:** Arquitectura y funcionamiento.

**Prioridad:** Media.

**Pasos:**

1. Ejecutar la aplicación estática.
2. Comprobar que no requiere un servidor backend propio.
3. Ejecutar las operaciones esenciales.
4. Identificar las dependencias externas.

**Resultado esperado:** Las funcionalidades locales operan sin un backend propio.

Este escenario no implica que la aplicación pueda funcionar completamente sin conexión a Internet.

### CP-63 — Verificar control de versiones

**Referencia:** RNF-10.

**Tipo:** Revisión de proceso.

**Prioridad:** Media.

**Pasos:**

1. Revisar el repositorio Git.
2. Consultar el historial de cambios.
3. Comprobar la organización de archivos versionados.
4. Revisar la correspondencia con las convenciones establecidas.

**Resultado esperado:** El proyecto conserva un historial consultable y una gestión de versiones coherente.

### CP-64 — Evaluar accesibilidad

**Referencia:** RNF-11.

**Tipo:** Accesibilidad.

**Prioridad:** Media.

**Pasos:**

1. Navegar utilizando únicamente el teclado.
2. Comprobar el orden y visibilidad del foco.
3. Revisar etiquetas de formularios.
4. Evaluar el contraste.
5. Comprobar la identificación de errores.
6. Aplicar herramientas adicionales cuando corresponda.

**Resultado esperado:** Las interfaces cumplen los criterios de accesibilidad seleccionados.

La aprobación de este escenario no certifica por sí sola el cumplimiento completo de WCAG.

### CP-65 — Evaluar consistencia visual

**Referencia:** RNF-12.

**Tipo:** Interfaz.

**Prioridad:** Media.

**Pasos:**

1. Revisar la página de inicio.
2. Revisar login y registro.
3. Revisar el dashboard.
4. Comparar colores, tipografías, botones, formularios e iconografía.

**Resultado esperado:** Los componentes mantienen coherencia con la identidad visual y las convenciones aprobadas.

### CP-66 — Evaluar funcionamiento multiplataforma

**Referencia:** RNF-13.

**Tipo:** Compatibilidad.

**Prioridad:** Media.

**Pasos:**

1. Seleccionar plataformas y dispositivos disponibles.
2. Registrar sus características.
3. Ejecutar las operaciones esenciales.
4. Registrar diferencias y defectos.

**Resultado esperado:** Las funcionalidades evaluadas operan correctamente en las plataformas seleccionadas.

No deberá declararse compatibilidad con plataformas que no hayan sido evaluadas.

---

## 13. Prueba de extremo a extremo

### CP-67 — Ejecutar flujo completo del inventario

**Referencias:** RF-02, RF-03, RF-04, RF-05, RF-07, RF-10, RF-11, RF-12, RF-13, RF-17 y RNF-03.

**Tipo:** E2E y regresión.

**Prioridad:** Alta.

**Precondiciones:** Entorno de prueba preparado y datos ficticios disponibles.

**Pasos:**

1. Registrar una cuenta.
2. Iniciar sesión.
3. Acceder al dashboard.
4. Registrar un producto con cantidad 20 y stock mínimo 5.
5. Consultar el producto.
6. Comprobar que no presenta alerta.
7. Actualizar la cantidad a 3.
8. Comprobar la alerta de stock bajo.
9. Recargar la página.
10. Verificar la persistencia del producto.
11. Cerrar sesión.
12. Iniciar sesión nuevamente.
13. Consultar el producto.
14. Eliminar el producto.
15. Confirmar la eliminación.
16. Recargar la página.
17. Comprobar que el producto no reaparece.
18. Cerrar sesión.

**Resultado esperado:** El flujo se completa satisfactoriamente y la información permanece consistente durante las operaciones.

Este escenario complementa las pruebas individuales y no las sustituye.

---

## 14. Catálogo preliminar de pruebas empresariales futuras

Los siguientes identificadores representan escenarios preliminares de verificación para la evolución del producto.

No constituyen casos de prueba detallados ni funcionalidades implementadas.

Sus precondiciones, datos, procedimientos, restricciones y resultados esperados deberán especificarse cuando se seleccionen los módulos correspondientes para su desarrollo.

### 14.1. Movimientos de inventario

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-68 | Registrar entrada de inventario | RF-18 |
| CP-69 | Registrar salida de inventario | RF-19 |
| CP-70 | Consultar historial de movimientos | RF-20 |
| CP-71 | Registrar ajuste de inventario | RF-21 |
| CP-72 | Registrar devolución | RF-22 |
| CP-73 | Registrar pérdida o desperdicio | RF-23 |
| CP-74 | Revertir movimiento conservando el historial | RF-24 |
| CP-75 | Clasificar movimientos | RF-25 |

### 14.2. Gestión avanzada de productos

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-76 | Gestionar categorías y subcategorías | RF-26 a RF-27 |
| CP-77 | Gestionar unidades de medida | RF-28 |
| CP-78 | Validar SKU y códigos de barras | RF-29 a RF-30 |
| CP-79 | Gestionar imágenes de productos | RF-31 |
| CP-80 | Archivar o desactivar productos | RF-32 |
| CP-81 | Configurar niveles de existencias | RF-33 |
| CP-82 | Importar y exportar productos | RF-34 a RF-35 |
| CP-83 | Gestionar variantes y tipos de productos | RF-36 a RF-37 |

### 14.3. Proveedores

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-84 | Registrar y consultar proveedores | RF-38 a RF-39 |
| CP-85 | Actualizar y desactivar proveedores | RF-40 a RF-41 |
| CP-86 | Asociar proveedores con productos | RF-42 |
| CP-87 | Consultar historial y precios de proveedores | RF-43 a RF-44 |

### 14.4. Compras y abastecimiento

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-88 | Registrar solicitud de compra | RF-45 |
| CP-89 | Crear y gestionar orden de compra | RF-46 a RF-47 |
| CP-90 | Recibir una compra completa | RF-48 |
| CP-91 | Registrar recepción parcial | RF-49 |
| CP-92 | Consultar historial de compras | RF-50 |
| CP-93 | Registrar devolución a proveedor | RF-51 |
| CP-94 | Generar propuesta de reposición | RF-52 |

### 14.5. Materias primas e insumos

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-95 | Registrar materias primas | RF-53 |
| CP-96 | Consultar disponibilidad | RF-54 |
| CP-97 | Registrar consumo de materias primas | RF-55 |
| CP-98 | Gestionar insumos | RF-56 |
| CP-99 | Validar conversiones de unidades | RF-57 |
| CP-100 | Reservar materias primas | RF-58 |
| CP-101 | Consultar historial de materias primas | RF-59 |

### 14.6. Productos terminados

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-102 | Registrar producto terminado | RF-60 |
| CP-103 | Registrar cantidad producida | RF-61 |
| CP-104 | Consultar disponibilidad | RF-62 |
| CP-105 | Consultar origen de producción | RF-63 |
| CP-106 | Registrar despacho | RF-64 |
| CP-107 | Gestionar estado de calidad | RF-65 |

### 14.7. Producción

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-108 | Gestionar fórmulas de producción | RF-66 |
| CP-109 | Gestionar listas de materiales | RF-67 |
| CP-110 | Crear orden de producción | RF-68 |
| CP-111 | Verificar disponibilidad de materiales | RF-69 |
| CP-112 | Validar estados de una orden | RF-70 |
| CP-113 | Registrar consumo real | RF-71 |
| CP-114 | Registrar producción obtenida | RF-72 |
| CP-115 | Registrar desperdicios | RF-73 |
| CP-116 | Calcular rendimiento de producción | RF-74 |
| CP-117 | Calcular costos de producción | RF-75 |
| CP-118 | Consultar historial de producción | RF-76 |
| CP-119 | Evaluar necesidades de materiales (MRP) | RF-77 |

### 14.8. Almacenes y ubicaciones

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-120 | Gestionar almacenes | RF-78 |
| CP-121 | Gestionar ubicaciones | RF-79 |
| CP-122 | Consultar existencias por ubicación | RF-80 |
| CP-123 | Registrar traslado entre almacenes | RF-81 |
| CP-124 | Controlar inventario en tránsito | RF-82 |
| CP-125 | Reservar existencias | RF-83 |
| CP-126 | Registrar conteo físico | RF-84 |
| CP-127 | Conciliar diferencias de inventario | RF-85 |

### 14.9. Lotes y trazabilidad

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-128 | Registrar lotes | RF-86 |
| CP-129 | Gestionar fechas de fabricación y vencimiento | RF-87 a RF-88 |
| CP-130 | Consultar trazabilidad de un lote | RF-89 |
| CP-131 | Relacionar lotes de materias primas y productos | RF-90 |
| CP-132 | Detectar productos próximos a vencer | RF-91 |
| CP-133 | Bloquear lotes no disponibles | RF-92 |
| CP-134 | Aplicar criterios FIFO y FEFO | RF-93 |
| CP-135 | Gestionar números de serie | RF-94 |

### 14.10. Costos y precios

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-136 | Registrar costo de adquisición | RF-95 |
| CP-137 | Gestionar precios de referencia | RF-96 |
| CP-138 | Consultar historial de precios | RF-97 |
| CP-139 | Consultar historial de costos | RF-98 |
| CP-140 | Calcular valor del inventario | RF-99 |
| CP-141 | Aplicar métodos de valoración | RF-100 |
| CP-142 | Identificar variaciones de costos | RF-101 |

### 14.11. Reportes e indicadores

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-143 | Generar reporte de existencias | RF-102 |
| CP-144 | Generar reporte de movimientos | RF-103 |
| CP-145 | Generar reporte de valoración | RF-104 |
| CP-146 | Generar reporte de compras | RF-105 |
| CP-147 | Generar reporte de producción | RF-106 |
| CP-148 | Generar reporte de pérdidas | RF-107 |
| CP-149 | Evaluar rotación de inventario | RF-108 |
| CP-150 | Identificar productos sin movimiento | RF-109 |
| CP-151 | Calcular indicadores empresariales | RF-110 |
| CP-152 | Aplicar filtros de reportes | RF-111 |
| CP-153 | Exportar reportes | RF-112 |
| CP-154 | Comparar períodos | RF-113 |

### 14.12. Usuarios, roles y permisos

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-155 | Verificar autenticación del servidor | RF-114 |
| CP-156 | Verificar gestión de sesiones | RF-115 |
| CP-157 | Recuperar contraseña | RF-116 |
| CP-158 | Cambiar contraseña | RF-117 |
| CP-159 | Gestionar perfil de usuario | RF-118 |
| CP-160 | Verificar correo electrónico | RF-119 |
| CP-161 | Invitar usuarios | RF-120 |
| CP-162 | Gestionar estados de usuarios | RF-121 |
| CP-163 | Gestionar roles | RF-122 |
| CP-164 | Gestionar permisos | RF-123 |
| CP-165 | Rechazar operaciones no autorizadas | RF-124 |
| CP-166 | Evaluar autenticación adicional | RF-125 |

### 14.13. Notificaciones

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-167 | Evaluar generación de notificaciones | RF-126 a RF-133 |
| CP-168 | Evaluar configuración y recepción de notificaciones | RF-126 a RF-133 |

### 14.14. Auditoría

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-169 | Registrar acciones auditables | RF-134 a RF-139 |
| CP-170 | Consultar registros de auditoría | RF-134 a RF-139 |
| CP-171 | Verificar integridad del historial de auditoría | RF-134 a RF-139 |

### 14.15. Integraciones

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-172 | Verificar intercambio de información | RF-140 a RF-146 |
| CP-173 | Verificar tratamiento de errores de integración | RF-140 a RF-146 |
| CP-174 | Verificar consistencia de operaciones integradas | RF-140 a RF-146 |

### 14.16. Gestión multiempresa

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-175 | Registrar y gestionar organizaciones | RF-147 a RF-156 |
| CP-176 | Gestionar pertenencia de usuarios | RF-147 a RF-156 |
| CP-177 | Seleccionar contexto empresarial | RF-147 a RF-156 |
| CP-178 | Verificar aislamiento de inventarios | RF-147 a RF-156 |
| CP-179 | Rechazar acceso a recursos de otra organización | RF-147 a RF-156 |
| CP-180 | Verificar permisos por organización | RF-147 a RF-156 |

### 14.17. Planes y suscripciones

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-181 | Gestionar planes del servicio | RF-157 a RF-167 |
| CP-182 | Verificar funcionalidades disponibles por plan | RF-157 a RF-167 |
| CP-183 | Verificar límites del plan | RF-157 a RF-167 |
| CP-184 | Evaluar cambios de suscripción | RF-157 a RF-167 |
| CP-185 | Verificar estados y restricciones de suscripción | RF-157 a RF-167 |

### 14.18. Soporte y administración

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-186 | Gestionar solicitudes de soporte | RF-168 a RF-175 |
| CP-187 | Consultar información de ayuda | RF-168 a RF-175 |
| CP-188 | Evaluar operaciones administrativas | RF-168 a RF-175 |

### 14.19. Experiencia de usuario

| ID | Escenario | RF de referencia |
|---|---|---|
| CP-189 | Configurar apariencia de la interfaz | RF-177 |
| CP-190 | Personalizar dashboard | RF-178 |
| CP-191 | Configurar preferencias regionales | RF-179 |
| CP-192 | Utilizar búsqueda global | RF-180 |
| CP-193 | Evaluar incorporación de nuevos usuarios | RF-181 |
| CP-194 | Gestionar vistas guardadas | RF-182 |

Las referencias por rangos representan asociaciones preliminares con familias de requisitos.

Deberán refinarse antes de incorporar estos escenarios a la matriz de trazabilidad definitiva.

---

## 15. Escenarios técnicos futuros

Los siguientes escenarios representan actividades de verificación que deberán desarrollarse conforme evolucione la arquitectura del sistema.

### 15.1. Backend y API REST

| ID | Escenario |
|---|---|
| CP-195 | Verificar consulta de recursos mediante API |
| CP-196 | Verificar creación de recursos mediante API |
| CP-197 | Verificar actualización de recursos mediante API |
| CP-198 | Verificar eliminación de recursos mediante API |
| CP-199 | Validar solicitudes con información incorrecta |
| CP-200 | Verificar respuestas para recursos inexistentes |
| CP-201 | Verificar códigos de estado HTTP |
| CP-202 | Verificar contratos y estructuras JSON |
| CP-203 | Rechazar solicitudes no autenticadas |
| CP-204 | Rechazar operaciones no autorizadas |
| CP-205 | Verificar paginación, búsqueda y filtrado |
| CP-206 | Evaluar tratamiento de errores del servidor |

Los resultados esperados deberán definirse de acuerdo con la especificación de API y las reglas de negocio correspondientes.

### 15.2. Base de datos

| ID | Escenario |
|---|---|
| CP-207 | Verificar identificadores y unicidad |
| CP-208 | Verificar restricciones de integridad |
| CP-209 | Verificar relaciones y referencias |
| CP-210 | Verificar transacciones |
| CP-211 | Verificar reversión ante fallos |
| CP-212 | Evaluar operaciones concurrentes |
| CP-213 | Verificar precisión de datos monetarios |
| CP-214 | Verificar migraciones de datos |
| CP-215 | Verificar generación de respaldos |
| CP-216 | Verificar restauración de información |

La especificación detallada dependerá del motor de base de datos y la arquitectura seleccionados.

### 15.3. Seguridad

| ID | Escenario |
|---|---|
| CP-217 | Verificar protección de contraseñas |
| CP-218 | Verificar autenticación del servidor |
| CP-219 | Verificar autorización sobre recursos |
| CP-220 | Verificar expiración e invalidación de sesiones |
| CP-221 | Verificar validaciones del servidor |
| CP-222 | Verificar protección de comunicaciones |
| CP-223 | Verificar gestión de secretos |
| CP-224 | Evaluar exposición indebida de información |
| CP-225 | Evaluar controles contra solicitudes abusivas |
| CP-226 | Verificar aislamiento entre organizaciones |

Las pruebas de seguridad deberán ejecutarse exclusivamente sobre entornos autorizados.

### 15.4. Rendimiento y disponibilidad

| ID | Escenario |
|---|---|
| CP-227 | Evaluar tiempos de respuesta de la API |
| CP-228 | Evaluar operaciones con grandes volúmenes de datos |
| CP-229 | Evaluar usuarios concurrentes |
| CP-230 | Ejecutar pruebas de carga |
| CP-231 | Ejecutar pruebas de estrés |
| CP-232 | Evaluar recuperación después de fallos |
| CP-233 | Evaluar disponibilidad del servicio |

Los límites, volúmenes y condiciones deberán establecerse antes de ejecutar las pruebas.

### 15.5. Integración y despliegue

| ID | Escenario |
|---|---|
| CP-234 | Verificar comunicación frontend-backend |
| CP-235 | Verificar comunicación backend-base de datos |
| CP-236 | Verificar tratamiento de errores entre componentes |
| CP-237 | Verificar configuración de entornos |
| CP-238 | Verificar ejecución de pruebas automatizadas en CI |
| CP-239 | Verificar despliegue de una versión |
| CP-240 | Verificar funcionamiento posterior al despliegue |

Las referencias específicas a RF, RNF y RN deberán establecerse durante el refinamiento técnico.

Estos escenarios podrán compartir referencias con casos funcionales debido a que evalúan diferentes niveles o aspectos del mismo comportamiento.

---

## 16. Registro histórico de resultados

El siguiente registro conserva los resultados documentados durante las etapas iniciales del proyecto.

Los resultados históricos no representan una nueva ejecución sobre la versión actualmente evaluada.

| Caso | Resultado histórico registrado | Estado histórico |
|---|---|---|
| CP-01 | Usuario registrado correctamente y almacenado en localStorage. | Aprobado |
| CP-03 | Se detectaron contraseñas diferentes y se impidió el registro. | Aprobado |
| CP-04 | Se inició sesión y se accedió al dashboard. | Aprobado |
| CP-05 | Se rechazaron las credenciales incorrectas. | Pendiente de confirmación |
| CP-21 | Se impidió el acceso sin sesión y se redirigió al login. | Aprobado |
| CP-22 | Se rechazó el nombre de usuario duplicado. | Pendiente de confirmación |
| CP-23 | Se rechazó el correo electrónico duplicado. | Aprobado |

Los casos CP-05 y CP-22 contenían resultados satisfactorios, pero su estado original estaba registrado como pendiente.

Por esta razón deberán verificarse nuevamente antes de asignarles un resultado formal de aprobación.

No se dispone en este documento de fechas exactas, versiones de ejecución ni evidencias completas para los resultados históricos.

Los demás casos deberán evaluarse según las necesidades y alcance del ciclo de pruebas.

---

## 17. Plantilla de registro de ejecución

Cada ejecución podrá documentarse utilizando la siguiente estructura.

### Identificación

| Campo | Valor |
|---|---|
| Caso de prueba | CP-XX |
| Fecha | Por registrar |
| Versión | Por registrar |
| Commit evaluado | Por registrar |
| Entorno | Por registrar |
| Navegador y versión | Por registrar |
| Responsable | Por registrar |
| Datos utilizados | Por registrar |

### Resultados

**Resultado esperado:**

Descripción del comportamiento definido.

**Resultado obtenido:**

Descripción del comportamiento observado durante la ejecución real.

**Estado:**

No ejecutado / Aprobado / Fallido / Bloqueado / No aplicable.

**Evidencia:**

Ruta o referencia del archivo correspondiente.

**Defecto relacionado:**

Identificador del defecto, cuando corresponda.

**Observaciones:**

Información adicional relevante.

---

## 18. Organización de evidencias

Las evidencias se almacenarán en:

`docs/07-pruebas/evidencias/`

Ejemplo de organización:

```text
evidencias/
└── v1.0.0/
    ├── CP-01-registro-usuario.png
    ├── CP-07-codigo-duplicado.png
    ├── CP-38-stock-igual-minimo.png
    └── informe-resultados.md
```

Los archivos anteriores representan ejemplos de nomenclatura y no evidencias existentes.

La creación de evidencias deberá realizarse únicamente después de ejecutar las pruebas correspondientes.

Cuando se realicen múltiples ciclos de pruebas podrán utilizarse directorios identificados mediante fecha o número de ejecución.

Las reglas generales de protección de información y conservación de evidencias se encuentran establecidas en el plan de pruebas.

---

## 19. Pruebas de regresión

Los casos de prueba existentes podrán reutilizarse para verificar que las modificaciones del software no produzcan comportamientos incorrectos en funcionalidades previamente disponibles.

La selección deberá realizarse considerando:

- Funcionalidades modificadas.
- Requisitos afectados.
- Reglas de negocio relacionadas.
- Dependencias entre componentes.
- Riesgos de pérdida de información.
- Defectos corregidos.
- Impacto sobre operaciones existentes.

La estrategia de regresión se encuentra definida en el plan de pruebas.

---

## 20. Trazabilidad

Los identificadores de los casos de prueba deberán relacionarse con los elementos correspondientes de la documentación.

La matriz de trazabilidad permitirá consultar:

- Requisitos relacionados con pruebas.
- Reglas de negocio verificadas.
- Historias de usuario cubiertas.
- Casos de uso evaluados.
- Resultados de ejecución.
- Defectos relacionados.
- Evidencias disponibles.

Ubicación prevista:

`docs/02-requisitos/matriz-trazabilidad.md`

Los escenarios preliminares no deberán interpretarse como cobertura completa de pruebas.

La cobertura efectiva dependerá del refinamiento, ejecución y resultado de los casos correspondientes.

---

## 21. Estrategia de documentación modular

Conforme se incorporen nuevos módulos, los casos de prueba podrán organizarse en archivos especializados.

El documento principal conservará los identificadores y referencias del catálogo general.

Estructura prevista:

```text
07-pruebas/
├── plan-pruebas.md
├── casos-prueba.md
├── modulos/
│   ├── 01-acceso-publico.md
│   ├── 02-autenticacion.md
│   ├── 03-dashboard.md
│   ├── 04-inventarios.md
│   ├── 05-movimientos.md
│   └── ...
├── calidad/
│   ├── seguridad.md
│   ├── rendimiento.md
│   ├── accesibilidad.md
│   └── integridad-datos.md
└── evidencias/
```

Los archivos especializados se crearán cuando exista una necesidad real de organización.

Cada caso de prueba deberá tener una única especificación principal para evitar duplicaciones.

El código de las pruebas automatizadas deberá conservarse dentro de la estructura técnica de la aplicación.

---

## 22. Mantenimiento

- Conservar los identificadores existentes.
- Actualizar los casos afectados por cambios.
- Mantener la correspondencia con los requisitos.
- Incorporar casos para nuevos escenarios.
- Conservar los resultados históricos relevantes.
- Registrar únicamente resultados reales.
- Diferenciar escenarios preliminares de casos detallados.
- Evitar duplicaciones.
- Mantener datos de prueba controlados.
- Ejecutar pruebas de regresión cuando corresponda.
- Actualizar la matriz de trazabilidad.
- Incorporar automatización progresivamente.

---

## 23. Estado actual

**Versión funcional de referencia:** v1.0.0.

**Estrategia principal:** Pruebas manuales.

**Casos de prueba detallados:** CP-01 a CP-67.

**Escenarios empresariales preliminares:** CP-68 a CP-194.

**Escenarios técnicos preliminares:** CP-195 a CP-240.

**Estado de ejecución:** Pendiente de consolidar un nuevo ciclo de pruebas.

**Evidencias:** Pendientes de recopilación.

Los casos y escenarios futuros deberán refinarse conforme se aprueben los requisitos correspondientes.

La existencia de 240 identificadores documentales no implica que existan 240 pruebas ejecutadas, automatizadas o completamente especificadas.

---

## 24. Documentos relacionados

- [Plan de pruebas](./plan-pruebas.md)
- [Visión y alcance](../01-vision-alcance/vision-y-alcance.md)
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

**Gestor de Inventarios — Casos de prueba y verificación del software**
