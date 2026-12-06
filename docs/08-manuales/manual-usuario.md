
# Manual de usuario — Gestor de Inventarios

**Producto:** Gestor de Inventarios  
**Versión de referencia:** v1.0.0  
**Tipo de documento:** Manual de usuario  
**Aplicación:** [Acceder al Gestor de Inventarios](https://carlossaenzz.github.io/Gestor-de-Inventarios/)

---

## 1. Introducción

El Gestor de Inventarios es una aplicación web diseñada para facilitar la administración de productos y existencias mediante una interfaz organizada y de fácil utilización.

El sistema permite registrar, consultar, actualizar y eliminar productos, controlar las cantidades disponibles e identificar aquellos artículos que presentan niveles bajos de existencias.

Este manual proporciona las instrucciones necesarias para utilizar las funcionalidades disponibles en la versión v1.0.0.

La aplicación se encuentra en evolución y sus capacidades serán ampliadas progresivamente.

---

## 2. Objetivo del manual

Orientar al usuario en la utilización del sistema, facilitando la comprensión de sus interfaces, funcionalidades y procedimientos principales.

Este manual permitirá:

- Conocer el funcionamiento general de la aplicación.
- Crear una cuenta de usuario.
- Iniciar y cerrar sesión.
- Navegar por el dashboard.
- Administrar productos.
- Consultar las existencias disponibles.
- Identificar alertas de stock bajo.
- Comprender las limitaciones de almacenamiento.
- Resolver problemas frecuentes.

---

## 3. Requisitos para utilizar el sistema

Para utilizar la aplicación se requiere:

- Un computador o dispositivo compatible.
- Un navegador web moderno.
- JavaScript habilitado.
- Almacenamiento local del navegador disponible.
- Conexión a internet para acceder a la aplicación publicada y sus recursos externos.

No es necesario instalar programas adicionales para utilizar la versión publicada.

### 3.1. Navegadores de referencia

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.

La compatibilidad con diferentes navegadores y dispositivos deberá comprobarse conforme evolucione el producto.

### 3.2. Consideraciones de uso

La versión actual está orientada al aprendizaje, demostración y validación funcional.

Se recomienda utilizar datos ficticios y evitar el registro de información empresarial confidencial o credenciales personales reales.

---

## 4. Acceso al sistema

### 4.1. Página de inicio

Para acceder al Gestor de Inventarios:

1. Abrir el navegador web.
2. Acceder a la dirección de la aplicación.
3. Consultar la información presentada en la página de inicio.
4. Seleccionar la opción de registro o inicio de sesión.

Dirección de acceso:

https://carlossaenzz.github.io/Gestor-de-Inventarios/

La página de inicio presenta información general sobre el producto y sus principales beneficios.

### 4.2. Opciones de acceso

| Opción | Descripción |
|---|---|
| Iniciar sesión | Permite acceder mediante una cuenta previamente registrada. |
| Registrarse | Permite crear una nueva cuenta. |

---

## 5. Registro de usuario

El registro permite crear una cuenta local para acceder a las funcionalidades del sistema.

### 5.1. Datos requeridos

| Campo | Descripción |
|---|---|
| Nombre | Nombre del usuario. |
| Correo electrónico | Dirección de correo asociada a la cuenta. |
| Nombre de usuario | Identificador utilizado para iniciar sesión. |
| Contraseña | Credencial de acceso. |
| Confirmar contraseña | Repetición de la contraseña ingresada. |

### 5.2. Procedimiento de registro

1. Acceder a la interfaz de registro.
2. Completar los campos requeridos.
3. Ingresar una contraseña de prueba.
4. Confirmar la contraseña.
5. Seleccionar el botón de registro.
6. Comprobar que el registro se haya realizado correctamente.
7. Acceder a la pantalla de inicio de sesión mediante el enlace disponible; el registro no redirige automáticamente.

Los mensajes de éxito y los errores propios del registro se muestran actualmente en la consola del navegador, sin aviso visible en el formulario.

### 5.3. Validaciones

El usuario deberá tener en cuenta las siguientes condiciones:

- Completar los campos obligatorios.
- Utilizar un correo electrónico con formato válido.
- Utilizar un nombre de usuario que no se encuentre registrado.
- Evitar registrar correos electrónicos duplicados.
- Comprobar que ambas contraseñas coincidan.

Cuando la información ingresada no cumpla las condiciones establecidas, el sistema deberá comunicar la situación correspondiente.

### 5.4. Consideración de seguridad

Las cuentas se almacenan localmente en el navegador.

No deberán utilizarse contraseñas correspondientes a servicios personales, financieros, laborales o empresariales.

---

## 6. Inicio de sesión

El inicio de sesión permite acceder a la interfaz principal mediante una cuenta registrada.

### 6.1. Procedimiento

1. Acceder a la pantalla de inicio de sesión.
2. Ingresar el nombre de usuario.
3. Ingresar la contraseña registrada.
4. Seleccionar el botón de inicio de sesión.
5. Acceder al dashboard si las credenciales son válidas.

### 6.2. Credenciales incorrectas

Si el sistema no permite iniciar sesión, el usuario deberá comprobar:

- Que la cuenta haya sido registrada.
- Que el nombre de usuario sea correcto.
- Que la contraseña coincida con la registrada.
- Que esté utilizando el navegador y origen web donde creó la cuenta.

Los errores de credenciales solo se muestran en consola. El login elimina los espacios al principio y al final de la contraseña, pero el registro los conserva. Esta diferencia es un defecto pendiente de corrección y prueba funcional.

### 6.3. Sesión activa

El dashboard requiere una sesión activa para acceder mediante el flujo normal de utilización.

Si no existe una sesión, el usuario deberá iniciar sesión nuevamente. La redirección automática actual utiliza una ruta incorrecta y puede llevar a una página inexistente; la pantalla válida es `pages/login.html`. Este defecto permanece pendiente de corrección.

---

## 7. Dashboard

El dashboard constituye la interfaz principal del Gestor de Inventarios.

Desde esta pantalla se presentan las funcionalidades relacionadas con la administración de productos y existencias.

### 7.1. Organización de la interfaz

La interfaz contempla las siguientes áreas:

- Barra lateral de navegación.
- Encabezado principal.
- Sección de resumen.
- Sección de alertas.
- Catálogo de productos.
- Acciones de administración.
- Opción de cierre de sesión.

### 7.2. Barra lateral de navegación

La barra lateral permite acceder a las principales secciones del dashboard.

| Opción | Descripción |
|---|---|
| Resumen | Presenta el área destinada a los indicadores generales del inventario. |
| Alertas | Accede a una sección todavía estática; el estado de stock bajo se consulta en la tabla de productos. |
| Productos | Permite acceder al catálogo de productos. |
| Cerrar sesión | Permite finalizar la sesión activa. |

### 7.3. Sección de resumen

Esta sección está destinada a presentar información general sobre el inventario.

Los indicadores dinámicos serán completados progresivamente en futuras actualizaciones.

### 7.4. Sección de alertas

Está prevista para listar los productos cuya cantidad disponible sea igual o inferior al stock mínimo. Actualmente mantiene un mensaje y contador estáticos; la identificación disponible está en la columna Estado del catálogo.

### 7.5. Catálogo de productos

Presenta los productos registrados y las acciones disponibles para su administración.

### 7.6. Funcionalidades visuales pendientes

Algunos elementos de la interfaz pueden encontrarse visibles sin disponer todavía de todo su comportamiento funcional.

Estas funcionalidades serán incorporadas progresivamente.

---

## 8. Gestión de productos

La gestión de productos permite administrar la información del inventario mediante operaciones de registro, consulta, actualización y eliminación.

### 8.1. Registrar un producto

Para registrar un producto:

1. Acceder al dashboard.
2. Ubicar la sección de productos.
3. Seleccionar la opción para agregar un producto.
4. Completar los datos solicitados.
5. Comprobar que la información sea correcta.
6. Confirmar el registro.
7. Verificar que el producto aparezca en el catálogo.

### 8.2. Información del producto

| Campo | Descripción |
|---|---|
| Código | Identificador visible del producto. |
| Nombre | Nombre del producto. |
| Categoría | Clasificación del producto, cuando corresponda. |
| Precio | Valor monetario registrado. |
| Cantidad | Número de unidades disponibles. |
| Stock mínimo | Cantidad de referencia para generar alertas. |

Los campos disponibles deberán corresponder al formulario de la versión utilizada.

### 8.3. Ejemplo de registro

| Campo | Valor de ejemplo |
|---|---|
| Código | P001 |
| Nombre | Arroz |
| Categoría | Alimentos |
| Precio | 4500 |
| Cantidad | 20 |
| Stock mínimo | 5 |

Los valores anteriores son ficticios y se presentan únicamente como ejemplo de utilización.

### 8.4. Validaciones de productos

Las condiciones siguientes describen las validaciones previstas. El formulario usa campos obligatorios y restricciones numéricas HTML, pero JavaScript no comprueba códigos duplicados ni repite la validación de rangos al guardar.

Antes de registrar un producto se deberá comprobar:

- Que el código no esté repetido.
- Que el nombre se encuentre definido.
- Que los valores monetarios sean válidos.
- Que la cantidad no sea negativa.
- Que el stock mínimo no sea negativo.
- Que los campos obligatorios estén completos.

### 8.5. Consultar productos

Para consultar los productos registrados:

1. Acceder al dashboard.
2. Seleccionar la sección de productos.
3. Revisar la información presentada en el catálogo.
4. Identificar el producto correspondiente.

El catálogo permite consultar la información almacenada de los productos registrados.

### 8.6. Editar un producto

Para modificar la información de un producto:

1. Localizar el producto dentro del catálogo.
2. Seleccionar la acción de edición correspondiente.
3. Revisar los datos actuales.
4. Modificar los campos necesarios.
5. Confirmar los cambios.
6. Verificar que la información se haya actualizado.

El usuario deberá comprobar los valores antes de confirmar la operación.

Cancelar o cerrar una edición no borra su estado interno. Por eso, al abrir después «Nuevo producto» puede seguir seleccionado el producto anterior. Este defecto está pendiente de reproducción mediante pruebas funcionales.

### 8.7. Eliminar un producto

Para eliminar un producto:

1. Localizar el producto dentro del catálogo.
2. Seleccionar la acción de eliminación.
3. Revisar la solicitud de confirmación.
4. Confirmar o cancelar la operación.
5. Comprobar el resultado en el catálogo.

La eliminación puede provocar la pérdida del registro seleccionado.

La versión actual no dispone de un mecanismo de recuperación de productos eliminados.

### 8.8. Buscar productos

La búsqueda funcional de productos se encuentra prevista para próximas actualizaciones.

Una vez implementada, permitirá localizar productos mediante criterios como su nombre o código.

### 8.9. Filtrar productos por categoría

El filtrado por categorías se encuentra previsto para próximas actualizaciones.

Su propósito será facilitar la consulta de productos pertenecientes a una clasificación determinada.

---

## 9. Control de existencias

El control de existencias permite conocer la cantidad disponible de cada producto.

### 9.1. Cantidad disponible

Representa las unidades registradas actualmente para un producto.

### 9.2. Stock mínimo

Representa el nivel de referencia utilizado para identificar productos que requieren atención por tener existencias bajas.

El stock mínimo deberá establecerse de acuerdo con las necesidades de cada producto.

### 9.3. Actualizar existencias

En la versión actual, las cantidades pueden modificarse mediante la edición de productos.

Procedimiento:

1. Localizar el producto.
2. Seleccionar la opción de edición.
3. Modificar la cantidad disponible.
4. Confirmar los cambios.
5. Comprobar la cantidad actualizada.
6. Revisar la sección de alertas cuando corresponda.

La versión actual no dispone de un historial independiente de entradas y salidas.

### 9.4. Ejemplo de actualización

Un producto tiene inicialmente 20 unidades disponibles.

Después de utilizar o retirar 15 unidades, la cantidad registrada deberá actualizarse a 5 unidades.

En esta versión, el cambio se realiza directamente mediante la edición del producto.

---

## 10. Alertas de stock bajo

La columna Estado muestra «Stock bajo» cuando la cantidad es igual o inferior al mínimo. El panel de alertas y sus contadores todavía no funcionan: «0 Alertas» y el mensaje sin alertas son textos fijos que no reflejan los productos registrados.

### 10.1. Interpretación de existencias

| Cantidad disponible | Stock mínimo | Resultado |
|---:|---:|---|
| 20 | 5 | Stock suficiente. |
| 10 | 5 | Stock suficiente. |
| 5 | 5 | Stock bajo. |
| 3 | 5 | Stock bajo. |
| 0 | 5 | Sin existencias y condición de stock bajo. |

### 10.2. Consulta de alertas

**Implementación identificada:** consultar la columna Estado de la tabla. El mínimo se puede revisar al abrir la edición.

**Procedimiento previsto para el panel, aún sin implementar:**

1. Acceder al dashboard.
2. Seleccionar la sección de alertas.
3. Consultar los productos identificados con stock bajo.
4. Revisar la cantidad disponible y el stock mínimo.
5. Determinar las acciones necesarias.

### 10.3. Actualización de alertas

Cuando se guarda un producto, la tabla vuelve a calcular el estado de existencias. El panel separado de alertas y sus contadores no se actualizan todavía.

Un producto que supere el stock mínimo dejará de cumplir la condición de stock bajo.

### 10.4. Alcance de las alertas

Las alertas actuales tienen un propósito informativo.

No generan automáticamente:

- Órdenes de compra.
- Solicitudes a proveedores.
- Notificaciones por correo electrónico.
- Reposición de productos.
- Movimientos de inventario.

Estas capacidades podrán incorporarse en futuras versiones.

---

## 11. Cierre de sesión

Para finalizar la sesión:

1. Ubicar la opción de cierre de sesión.
2. Seleccionar la acción correspondiente.
3. Comprobar que el sistema redirija a la pantalla de acceso.

Cerrar sesión no deberá eliminar los productos ni las cuentas almacenadas.

Se recomienda finalizar la sesión cuando se termine de utilizar la aplicación.

---

## 12. Almacenamiento de información

La versión v1.0.0 almacena la información directamente en el navegador.

Esto permite conservar los productos y usuarios registrados después de recargar la página o cerrar el navegador en condiciones normales.

### 12.1. Consideraciones importantes

- La información permanece asociada al almacenamiento del navegador y al origen web.
- Los datos no se sincronizan entre diferentes dispositivos.
- Utilizar otro navegador puede mostrar información diferente.
- Eliminar los datos del sitio puede provocar la pérdida de los registros.
- La navegación privada puede limitar la conservación de información.
- No existe un sistema de respaldo automático de los datos.
- Las cuentas registradas no garantizan inventarios independientes.

### 12.2. Recomendaciones

- Utilizar habitualmente el mismo navegador y dirección web.
- Evitar eliminar los datos de almacenamiento del sitio.
- No utilizar información empresarial crítica.
- Utilizar datos ficticios durante las pruebas.
- No considerar el sistema como único medio de respaldo de información importante.

---

## 13. Ejemplo práctico de utilización

El siguiente ejercicio permite conocer el flujo principal de la aplicación.

### 13.1. Preparación

Crear una cuenta de prueba e iniciar sesión.

### 13.2. Registrar productos

Ingresar los siguientes productos de ejemplo:

| Código | Producto | Precio | Cantidad | Stock mínimo |
|---|---|---:|---:|---:|
| P001 | Arroz | 4500 | 20 | 5 |
| P002 | Leche | 3800 | 3 | 5 |
| P003 | Azúcar | 4200 | 10 | 10 |
| P004 | Aceite | 9500 | 0 | 5 |
| P005 | Jabón | 2500 | 30 | 10 |

### 13.3. Consultar las alertas

Consultar la columna Estado de la tabla; el panel separado no está implementado. Los productos que deberán cumplir la condición de stock bajo son:

- Leche.
- Azúcar.
- Aceite.

### 13.4. Actualizar un producto

Modificar la cantidad de Leche de 3 a 15 unidades.

Después de guardar el cambio, comprobar que el producto ya no cumpla la condición de stock bajo.

### 13.5. Comprobar la persistencia

1. Recargar la página.
2. Consultar nuevamente los productos.
3. Verificar que la información registrada se conserve.

### 13.6. Finalizar la utilización

Cerrar sesión mediante la opción correspondiente.

Este ejercicio representa un ejemplo de uso y no constituye evidencia de una prueba ejecutada.

---

## 14. Solución de problemas frecuentes

| Problema | Posible causa | Acción recomendada |
|---|---|---|
| No carga la aplicación. | Problemas de conexión o disponibilidad. | Comprobar la conexión y recargar la página. |
| No puedo registrarme. | Información incompleta o duplicada. | Revisar los campos del formulario. |
| No puedo iniciar sesión. | Credenciales incorrectas o cuenta inexistente. | Comprobar los datos registrados. |
| El dashboard sin sesión abre una página inexistente. | La redirección automática utiliza una ruta incorrecta. | Acceder a `pages/login.html`; corrección del defecto pendiente. |
| No puedo registrar un producto. | Datos que incumplen las restricciones HTML o un error de ejecución/almacenamiento. | Revisar los campos; el código duplicado no se rechaza actualmente. |
| No aparecen mis productos. | Se está utilizando otro navegador u origen web. | Regresar al entorno donde se registraron. |
| Un producto aparece como «Stock bajo» en la tabla. | Su cantidad es igual o inferior al stock mínimo. | Revisar sus existencias; el panel de alertas es estático. |
| No aparecen los iconos. | Problemas de conexión con recursos externos. | Comprobar la conexión y recargar la página. |
| Una opción visual no funciona. | Funcionalidad todavía no implementada. | Consultar las capacidades disponibles de la versión. |
| Se eliminó un producto accidentalmente. | Eliminación confirmada por el usuario. | Registrar nuevamente el producto si se dispone de sus datos. |

Si el problema continúa, deberá registrarse para su revisión.

---

## 15. Reporte de problemas

Cuando se identifique un comportamiento incorrecto, se recomienda proporcionar la siguiente información:

- Funcionalidad utilizada.
- Descripción del problema.
- Pasos realizados.
- Resultado esperado.
- Resultado obtenido.
- Navegador utilizado.
- Versión de la aplicación, si se conoce.
- Captura de pantalla, cuando resulte útil.

No deberán incluirse contraseñas, credenciales ni información confidencial en las evidencias.

---

## 16. Seguridad y recomendaciones de uso

La versión actual utiliza mecanismos locales de registro, autenticación y persistencia.

Por esta razón, se recomienda:

- Utilizar cuentas de prueba.
- No reutilizar contraseñas personales.
- No registrar información empresarial confidencial.
- No utilizar el sistema para operaciones empresariales críticas.
- Cerrar sesión al finalizar.
- Revisar los datos antes de confirmar modificaciones.
- Evitar eliminar productos accidentalmente.
- Mantener actualizado el navegador.

Las futuras versiones incorporarán mecanismos de seguridad más adecuados para entornos empresariales.

---

## 17. Glosario

| Término | Definición |
|---|---|
| Inventario | Conjunto de productos o materiales registrados y controlados. |
| Producto | Artículo administrado dentro del inventario. |
| Código de producto | Identificador visible de un producto. |
| Categoría | Clasificación utilizada para organizar productos. |
| Dashboard | Interfaz principal que presenta información y funcionalidades del sistema. |
| Stock | Cantidad de existencias registradas. |
| Stock mínimo | Nivel de referencia para identificar existencias bajas. |
| Alerta | Aviso informativo relacionado con una condición del inventario. |
| Sesión | Estado que representa el acceso de un usuario. |
| CRUD | Operaciones de creación, consulta, actualización y eliminación de registros. |
| Almacenamiento local | Mecanismo que permite conservar información dentro del navegador. |

---

## 18. Evolución funcional del producto

El Gestor de Inventarios evolucionará progresivamente hacia una plataforma modular de gestión empresarial.

Entre las capacidades previstas se encuentran:

| Módulo futuro | Propósito general |
|---|---|
| Inventarios avanzados | Ampliar la administración de productos y existencias. |
| Movimientos | Registrar entradas, salidas y ajustes. |
| Materias primas | Administrar materiales, insumos y consumos. |
| Productos terminados | Administrar productos obtenidos mediante procesos productivos. |
| Producción | Gestionar órdenes y procesos de fabricación. |
| Proveedores | Administrar información de proveedores. |
| Compras | Gestionar adquisiciones y recepción de suministros. |
| Almacenes | Controlar ubicaciones y transferencias. |
| Lotes y trazabilidad | Facilitar el seguimiento de productos y materiales. |
| Costos y precios | Administrar valores e información histórica. |
| Reportes | Presentar información consolidada del negocio. |
| Usuarios y permisos | Administrar accesos y responsabilidades. |
| Notificaciones | Comunicar eventos relevantes. |
| Auditoría | Consultar registros de operaciones. |
| Integraciones | Facilitar la comunicación con otros sistemas. |
| Multiempresa | Administrar organizaciones independientes. |
| Suscripciones | Gestionar planes de utilización. |
| Soporte | Facilitar la atención a los usuarios. |
| Personalización | Adaptar preferencias y opciones de la aplicación. |

Estas capacidades representan funcionalidades previstas y no se encuentran disponibles necesariamente en la versión actual.

Las instrucciones de utilización se incorporarán conforme sean desarrolladas y verificadas.

---

## 19. Evolución de la documentación de usuario

Inicialmente se mantendrá un manual general que describa las funcionalidades disponibles.

Cuando aumente la cantidad de módulos, podrán crearse guías especializadas para facilitar su consulta.

Estructura futura de referencia:

```text
08-manuales/
├── README.md
├── manual-tecnico.md
├── manual-usuario.md
└── usuario/
    ├── inventarios.md
    ├── movimientos.md
    ├── materias-primas.md
    ├── productos-terminados.md
    ├── produccion.md
    ├── proveedores.md
    ├── compras.md
    ├── almacenes.md
    └── ...
```

Los documentos especializados deberán crearse cuando las funcionalidades correspondientes estén disponibles y exista una necesidad real de ampliar las instrucciones.

Cada guía podrá incluir:

- Descripción del módulo.
- Requisitos de acceso.
- Organización de pantallas.
- Opciones de navegación.
- Procedimientos de utilización.
- Ejemplos prácticos.
- Validaciones y mensajes.
- Capturas de pantalla.
- Solución de problemas frecuentes.
- Recomendaciones de uso.

Los documentos deberán representar las interfaces y funcionalidades reales de la versión correspondiente.

---

## 20. Capturas de pantalla

Las capturas de pantalla podrán incorporarse para facilitar la comprensión de los procedimientos.

Se recomienda utilizar imágenes reales de la aplicación y mantenerlas actualizadas cuando se produzcan cambios relevantes en las interfaces.

Estructura futura de referencia:

```text
08-manuales/
└── recursos/
    └── capturas/
        ├── pagina-inicio.png
        ├── registro.png
        ├── login.png
        ├── dashboard.png
        ├── registro-producto.png
        ├── editar-producto.png
        ├── eliminar-producto.png
        └── alertas-stock.png
```

Las imágenes deberán:

- Corresponder a funcionalidades disponibles.
- Utilizar datos ficticios.
- Evitar mostrar información confidencial.
- Mantener nombres descriptivos.
- Facilitar la comprensión de las instrucciones.

Los prototipos y diseños conceptuales no deberán presentarse como capturas de funcionalidades implementadas.

---

## 21. Mantenimiento del manual

El manual deberá actualizarse cuando se produzcan cambios que afecten la utilización de la aplicación.

Por ejemplo:

- Incorporación de nuevas funcionalidades.
- Modificación de formularios.
- Cambios de navegación.
- Incorporación de nuevos módulos.
- Cambios en los procedimientos.
- Nuevas validaciones.
- Cambios en las interfaces.
- Nuevas condiciones de acceso.
- Incorporación de roles y permisos.
- Modificación de las condiciones de almacenamiento.

Las instrucciones deberán mantener un lenguaje claro, comprensible y orientado al usuario final.

No deberán incorporarse detalles internos de programación que no sean necesarios para utilizar el producto.

---

## 22. Estado del manual

**Versión de referencia:** v1.0.0.

**Alcance:** Funcionalidades actuales de registro, autenticación, dashboard y administración de inventarios.

**Capturas de pantalla:** Pendientes de incorporación.

**Guías especializadas:** Previstas para futuras etapas.

El manual evolucionará conforme se amplíen las funcionalidades disponibles del producto.

---

## 23. Documentos relacionados

- [Manual técnico](./manual-tecnico.md)
- [Documentación del proyecto](../README.md)
- [Página principal del repositorio](../../README.md)

---

**Gestor de Inventarios — Manual de usuario**
