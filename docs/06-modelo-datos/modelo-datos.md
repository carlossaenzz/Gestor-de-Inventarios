# Modelo de datos — Gestor de Inventarios

## 1. Introducción

El modelo de datos define la información necesaria para el funcionamiento del Gestor de Inventarios, sus estructuras, relaciones y restricciones.

La versión v1.0.0 utiliza objetos y arrays de JavaScript persistidos mediante `localStorage`. No dispone de una base de datos centralizada ni de un backend propio. Este documento distingue el modelo local documentado de las propuestas de evolución empresarial.

Las tablas del modelo local describen las estructuras definidas en `js/registro.js`, `js/login.js`, `js/productos.js` y `js/storage.js`. Los ejemplos son conceptuales y la persistencia sigue pendiente de pruebas funcionales.

## 2. Objetivos

- Identificar entidades, atributos e identificadores.
- Definir tipos de datos, obligatoriedad y restricciones.
- Distinguir datos almacenados de datos calculados.
- Documentar la persistencia local y sus limitaciones.
- Mantener coherencia con los requisitos y reglas de negocio.
- Orientar el diseño de una futura persistencia centralizada.
- Facilitar la migración, integridad, trazabilidad y mantenimiento de información.

## 3. Niveles de modelado

| Nivel | Responsabilidad | Estado |
|---|---|---|
| Conceptual | Identificar conceptos del negocio y sus relaciones. | Modelo local y propuesta empresarial. |
| Lógico | Definir atributos, identificadores, cardinalidades y restricciones. | Modelo local de referencia; futuro por desarrollar. |
| Físico | Definir estructuras específicas del mecanismo de persistencia. | localStorage en la versión actual; base de datos futura por seleccionar. |

No se adoptará un esquema SQL o documental definitivo antes de validar los requisitos y seleccionar la tecnología correspondiente.

## 4. Modelo local de referencia

Las principales estructuras son Usuario, Producto y Sesión. La categoría es un atributo de Producto, no una colección independiente en el modelo inicial.

![Modelo local](./diagramas/DM-01-modelo-local.svg)

### 4.1. Usuario

Representa una cuenta registrada para acceder a la aplicación demostrativa.

| Campo | Tipo de referencia | Obligatorio en el modelo | Descripción |
|---|---|---|---|
| `id` | Number | Sí | Generado mediante `Date.now()`; no se comprueban colisiones. |
| `nombre` | String | Sí | Nombre del usuario. |
| `email` | String | Sí | Correo electrónico válido y único en el conjunto local. |
| `username` | String | Sí | Nombre de usuario único. |
| `password` | String | Sí | Credencial del modelo demostrativo; no apta para producción. |
| `rol` | String | Sí en el objeto generado | Se asigna `"administrador"`; no implica autorización efectiva. |
| `fechaRegistro` | String | Sí en el objeto generado | Fecha ISO generada mediante `toISOString()`. |

Ejemplo conceptual con datos ficticios; no representa un contrato de almacenamiento verificado:

```javascript
const usuario = {
    id: 1,
    nombre: "Usuario de prueba",
    email: "usuario@example.com",
    username: "usuario1",
    password: "SOLO_DEMO",
    rol: "administrador",
    fechaRegistro: "2026-08-24"
};
```

Reglas relacionadas: RN-16, RN-17 y RN-18. Requisito: RF-02. La confirmación de contraseña es un dato de entrada para validar el registro, no un atributo que deba persistirse. No utilizar credenciales reales. La existencia del atributo `rol` no establece permisos empresariales.

### 4.2. Producto

Representa un elemento registrado en el catálogo del inventario.

| Campo | Tipo de referencia | Obligatorio en el modelo | Descripción |
|---|---|---|---|
| `id` | Number | Sí | Generado mediante `Date.now()`; la unicidad exigida no se comprueba frente a colisiones. |
| `codigo` | String | Sí | Código editable; debe ser único según RN-19, pero la implementación no comprueba duplicados. |
| `nombre` | String | Sí | Nombre descriptivo. |
| `categoria` | String | Sí | Texto libre registrado, mostrado y editable (RF-15); sin catálogo independiente. |
| `precio` | Number | Sí | Precio del producto, finito y no negativo según el modelo original. |
| `cantidad` | Number | Sí | Existencias registradas, enteras y no negativas en el modelo inicial. |
| `stockMinimo` | Number | Sí | Umbral de alerta, finito y no negativo. |
| `fechaCreacion` | String | Sí en el objeto generado | Fecha ISO asignada al crear. |
| `fechaActualizacion` | String | Sí en el objeto generado | ISO al crear; `toDateString()` al editar. La inconsistencia de formato es un defecto identificado. |

```javascript
const producto = {
    id: 1,
    codigo: "P001",
    nombre: "Arroz 1 kg",
    categoria: "Alimentos",
    precio: 4500,
    cantidad: 20,
    stockMinimo: 5,
    fechaCreacion: "2026-08-24",
    fechaActualizacion: null
};
```

El ejemplo es conceptual. En el código actual, los productos usan identificadores generados con `Date.now()` y las fechas descritas en la tabla; `fechaActualizacion` no empieza con `null`. El formulario admite precio cero mediante `min="0"`. JavaScript convierte los campos con `Number()`, pero no comprueba si son números finitos ni si están dentro de los rangos permitidos. Estas validaciones están incompletas y siguen pendientes de pruebas funcionales.

Reglas relacionadas: RN-01, RN-02, RN-19, RN-20, RN-21, RN-22 y RN-23. Requisitos: RF-07 y RF-10 a RF-17.

### 4.3. Sesión

Representa el estado de acceso demostrativo en el navegador. No constituye una sesión segura gestionada por un servidor.

| Campo identificado | Tipo | Descripción |
|---|---|---|
| `usuarioId` | Number | Copia del ID del usuario encontrado durante el login. |
| `username` | String | Nombre de usuario asociado. |
| `fechaInicio` | String | Fecha ISO asignada al iniciar sesión. |

```javascript
const sesion = {
    usuarioId: 1,
    username: "usuario1",
    fechaInicio: "2026-08-24"
};
```

`js/login.js` genera los tres campos de la tabla y `js/storage.js` los serializa. La sesión no contiene la contraseña, no tiene expiración y no valida su estructura al recuperarse. El cierre elimina únicamente la clave de sesión y conserva cuentas y productos. Requisitos RF-03, RF-04, RF-05 y RF-08; RNF-06.

### 4.4. Relaciones y alcance local

Usuario y Sesión tienen una asociación conceptual de identificación. Producto es una colección del inventario local, independiente de la sesión. No existe una clave foránea implementada entre Sesión y Producto ni una relación de propiedad entre usuario y producto.

Los usuarios del mismo origen web y perfil del navegador comparten el inventario local. No existe separación por usuario o empresa; cada origen y perfil mantiene su propio almacenamiento, sin sincronización entre dispositivos.

### 4.5. Identificador interno y código comercial

`id` identifica internamente un registro. `codigo` identifica un producto desde la perspectiva del inventario y es visible para el usuario. Ambos deben respetar sus restricciones de unicidad, pero no tienen que coincidir.

```javascript
const identificacion = { id: 15, codigo: "P001" };
```

El código genera identificadores con `Date.now()` y permite modificar códigos en el formulario de edición, sin comprobar duplicados. La tabla muestra nombre, categoría, precio, cantidad y estado; el código comercial se consulta en el formulario. No se reutilizarán identificadores internos cuando existan relaciones históricas futuras.

## 5. Colecciones de datos

Los usuarios y productos pueden representarse mediante arrays de objetos. La sesión se representa conceptualmente mediante un objeto único cuando existe una sesión activa.

```javascript
const productos = [
    { id: 1, codigo: "P001", nombre: "Arroz 1 kg", categoria: "Alimentos", precio: 4500, cantidad: 20, stockMinimo: 5 },
    { id: 2, codigo: "P002", nombre: "Leche 1 L", categoria: "Bebidas", precio: 3800, cantidad: 3, stockMinimo: 5 }
];
```

La colección de usuarios se organiza de la misma forma. Los ejemplos usan datos ficticios para explicar la estructura; no muestran datos reales del navegador.

## 6. Datos almacenados y calculados

| Dato | Naturaleza | Criterio |
|---|---|---|
| Código, nombre, categoría, precio | Almacenado | Información registrada del producto. |
| Cantidad y stock mínimo | Almacenado | Valores utilizados para calcular alertas. |
| Estado de stock | Calculado | Comparación entre cantidad y mínimo. |
| Total de productos | Calculado | Número de registros. Indicador pendiente. |
| Productos con stock bajo | Calculado previsto | Número de productos que cumplen RN-22; contador pendiente. |
| Número de categorías | Calculado | Categorías distintas válidas; indicador por evaluar. |
| Total de unidades | Calculado | Suma de cantidades, únicamente si son comparables. Indicador pendiente. |
| Valor estimado | Calculado | Suma de cantidad por precio registrado, si se aprueba dicho indicador. No equivale a valoración contable. |

### 6.1. Estado de stock

RN-22 establece que un producto tiene stock bajo cuando su cantidad es igual o inferior al stock mínimo.

```javascript
// Ejemplo conceptual: no es código nuevo que deba incorporarse ahora.
function tieneStockBajo(producto) {
    return producto.cantidad <= producto.stockMinimo;
}
```

| Cantidad | Mínimo | Resultado |
|---|---|---|
| 20 | 5 | Stock normal |
| 5 | 5 | Stock bajo |
| 3 | 5 | Stock bajo |
| 0 | 5 | Stock bajo |

No es necesario persistir el estado derivado en el modelo local, pues puede recalcularse. Las futuras reservas y restricciones modificarán el concepto de disponibilidad; deberán especificarse según RN-05 y RN-77.

## 7. Categorías

En el modelo inicial, `categoria` es una propiedad de texto del producto. La versión actual no contempla un CRUD independiente de categorías aprobado. Es posible asignar, mostrar y editar la categoría como texto libre (RF-15), aunque falta verificar su funcionamiento con pruebas. El filtrado sigue pendiente (RF-16).

En etapas posteriores, RF-26 y RF-27 podrán incorporar un catálogo independiente de categorías y subcategorías, con identificadores y referencias desde los productos. La migración deberá tratar nombres repetidos, variantes y datos incompletos sin perder información.

## 8. Persistencia de datos mediante localStorage

La API `localStorage` almacena claves y valores de texto en el navegador, asociados al origen web. Permite conservar información entre recargas y sesiones de navegación, mientras no se eliminen los datos del sitio ni intervengan restricciones del navegador.

![Flujo de persistencia](./diagramas/DM-02-flujo-persistencia.svg)

### 8.1. Serialización y deserialización

```javascript
// Ejemplo de serialización de una colección.
localStorage.setItem("productos", JSON.stringify(productos));

// Ejemplo de recuperación de la colección.
const texto = localStorage.getItem("productos");
const productosRecuperados = texto === null ? [] : JSON.parse(texto);
```

La clave `productos` es ilustrativa. `JSON.stringify()` convierte la estructura en texto y `JSON.parse()` recupera una estructura JavaScript. El ejemplo supone que el JSON almacenado es válido; el manejo de errores deberá contemplar datos corruptos y fallos de escritura.

### 8.2. Claves de almacenamiento

| Clave utilizada en `js/storage.js` | Contenido | Estado de revisión |
|---|---|---|
| `crudInventario_productos` | Colección de productos | Identificada en `PRODUCTS_KEY`; ejecución no verificada. |
| `crudInventario_usuarios` | Colección de usuarios | Identificada en `USERS_KEY`; ejecución no verificada. |
| `crudInventario_sesion` | Sesión activa | Identificada en `SESSION_KEY`; ejecución no verificada. |

`js/storage.js` lee y escribe estas claves mediante `JSON.parse()` y `JSON.stringify()`. Cada escritura reemplaza el objeto o la colección completos. Si falta una clave, devuelve `[]` para usuarios y productos, y `null` para la sesión. No maneja errores de JSON o almacenamiento ni valida las estructuras recuperadas. La clave `productos` de los ejemplos es ilustrativa; no es una de las claves reales. Cambiar claves o migrar datos requiere evaluación y autorización.

### 8.3. Gestión del almacenamiento

Las llamadas a `localStorage` del código actual están centralizadas en `js/storage.js`; los demás scripts utilizan sus funciones.

| Archivo | Responsabilidad general |
|---|---|
| `storage.js` | Apoyo a lectura, escritura y recuperación de información. |
| `registro.js` | Registro y validación de cuentas. |
| `login.js` | Inicio de sesión y validación de credenciales. |
| `dashboard.js` | Control de acceso demostrativo e interacción del panel. |
| `productos.js` | Operaciones asociadas con productos. |

`js/login.js` gestiona el cierre de sesión. `js/dashboard.js` comprueba la sesión y controla el menú lateral. Estos comportamientos siguen pendientes de verificación funcional.

### 8.4. Limitaciones

- Los datos pueden perderse al borrar el almacenamiento del sitio.
- No existe respaldo centralizado ni sincronización entre dispositivos.
- No existen claves foráneas ni transacciones de base de datos.
- La modificación simultánea desde pestañas puede generar inconsistencias.
- El almacenamiento tiene límites de capacidad dependientes del navegador.
- El contenido puede ser inspeccionado o modificado desde el cliente.
- No proporciona aislamiento empresarial ni seguridad de credenciales.

La versión local es educativa y no deberá utilizarse con información sensible o inventarios empresariales que requieran garantías de producción.

## 9. Integridad y validaciones

Las estructuras deberán respetar los requisitos funcionales y las reglas de negocio. Las validaciones actuales son del lado del cliente; en el futuro deberán aplicarse también en el servidor y mediante restricciones de persistencia.

| Condición | Referencia |
|---|---|
| Identificadores internos únicos | RN-01 |
| Código único dentro del inventario | RN-19 |
| Correo y nombre de usuario únicos | RN-16, RN-17 |
| Cantidades válidas y no negativas | RN-02, RN-20 |
| Stock mínimo válido | RN-21 |
| Cálculo de stock bajo | RN-22 |
| Confirmación de eliminación | RN-23 |
| Validación de entradas | RNF-07 |
| Persistencia local | RNF-03 |

Los valores inválidos no deberán modificar los registros. La normalización de mayúsculas, espacios, formato de fechas y precisión monetaria deberá definirse y verificarse según el comportamiento aprobado.

## 10. Evolución conceptual empresarial

El modelo futuro deberá diseñarse por módulos, según el catálogo funcional y las reglas de negocio. Las entidades de esta sección son propuestas, no tablas implementadas.

![Modelo empresarial conceptual](./diagramas/DM-03-modelo-empresarial.svg)

| Dominio | Entidades candidatas | Requisitos |
|---|---|---|
| Catálogo | Producto, Categoría, UnidadMedida, Variante | RF-26 a RF-37 |
| Movimientos | MovimientoInventario, DetalleMovimiento | RF-18 a RF-25 |
| Proveedores | Proveedor, ProductoProveedor | RF-38 a RF-44 |
| Compras | SolicitudCompra, OrdenCompra, DetalleCompra, Recepción | RF-45 a RF-52 |
| Materiales y terminados | Producto con tipo, Reserva, Consumo, Despacho | RF-53 a RF-65 |
| Producción | Fórmula, DetalleFormula, OrdenProduccion, Consumo, Resultado | RF-66 a RF-77 |
| Almacenes | Almacén, Ubicación, Existencia, Traslado, Conteo | RF-78 a RF-85 |
| Trazabilidad | Lote, Serie, RelaciónLote | RF-86 a RF-94 |
| Costos y precios | HistorialPrecio, HistorialCosto, Valoración | RF-95 a RF-101 |
| Reportes | Consultas, vistas o agregados según necesidad | RF-102 a RF-113 |
| Acceso | Usuario, Sesión, Rol, Permiso | RF-114 a RF-125 |
| Notificaciones | Notificación, Preferencia | RF-126 a RF-133 |
| Auditoría | EventoAuditoria | RF-134 a RF-139 |
| Integraciones | Integración, CredencialIntegracion, Evento | RF-140 a RF-146 |
| Multiempresa | Organización, Membresía, Sucursal | RF-147 a RF-156 |
| Suscripciones | Plan, Suscripción, Pago, DerechoPlan | RF-157 a RF-167 |
| Soporte y plataforma | SolicitudSoporte, EventoServicio | RF-168 a RF-175 |
| Experiencia de usuario | PreferenciaUsuario, VistaGuardada | RF-176 a RF-182 |

Venta aparece en la propuesta original, pero permanece como capacidad por evaluar fuera del alcance aprobado. Los reportes no requieren necesariamente entidades persistentes propias. Materias primas y productos terminados podrían compartir un catálogo de productos con tipos diferenciados; se evaluará si necesitan especializaciones.

## 11. Relaciones y cardinalidades futuras

| Relación candidata | Cardinalidad orientativa | Consideración |
|---|---|---|
| Categoría — Producto | 1:N | Definir si la categoría es obligatoria y si habrá clasificación múltiple. |
| Producto — DetalleMovimiento | 1:N | Un producto puede intervenir en múltiples movimientos. |
| Movimiento — DetalleMovimiento | 1:N | Evaluar operaciones de uno o varios productos. |
| Proveedor — OrdenCompra | 1:N | Una orden se asocia con un proveedor válido. |
| OrdenCompra — DetalleCompra | 1:N | Cada detalle identifica el producto y sus condiciones. |
| Producto — DetalleCompra | 1:N | Un producto puede adquirirse en varias órdenes. |
| Almacén — Existencia | 1:N | Diferenciar ubicación, lote y estado cuando corresponda. |
| Producto — Existencia | 1:N | Un producto puede tener existencias en múltiples ubicaciones. |
| OrdenProduccion — Consumo | 1:N | Registrar materiales utilizados. |
| OrdenProduccion — Resultado | 1:N | Registrar productos obtenidos. |
| Producto — Lote | 1:N | Solo cuando el producto requiera control por lote. |

1:N significa uno a muchos. Las relaciones muchos a muchos podrán representarse mediante entidades asociativas, según la tecnología y el modelo lógico. Las cardinalidades mínimas, restricciones de eliminación, dependencias y excepciones deberán definirse al detallar cada módulo.

## 12. Movimientos e integridad de existencias

La edición directa de cantidades corresponde al modelo local. En el futuro, las entradas, salidas, ajustes y devoluciones deberán registrarse mediante operaciones trazables.

Estructura candidata de un movimiento simple:

| Atributo | Propósito |
|---|---|
| `id` | Identificador de la operación. |
| `productoId` | Producto afectado, o referencia en el detalle. |
| `tipo` | Entrada, salida, ajuste u otro tipo aprobado. |
| `cantidad` | Magnitud del movimiento. |
| `fecha` | Momento de la operación. |
| `usuarioId` | Responsable autorizado. |
| `motivo` | Justificación u origen. |
| `organizacionId` | Contexto empresarial cuando aplique. |
| `estado` | Estado de la operación según su ciclo de vida. |

En operaciones con múltiples productos podrá utilizarse una cabecera y sus detalles. Se deberán evitar duplicados, salidas inválidas, actualizaciones parciales y modificaciones destructivas del historial. Referencias: RF-18 a RF-25, RN-03 a RN-06, RN-13, RN-31 a RN-41, RNF-16 y RNF-27.

La persistencia de saldos y su conciliación con el historial constituyen decisiones arquitectónicas pendientes. No se fijará todavía si los saldos se calculan, se materializan o se mantienen mediante una estrategia combinada.

## 13. Modelo conceptual multiempresa

![Modelo multiempresa](./diagramas/DM-04-modelo-multiempresa.svg)

El contexto empresarial deberá evaluarse desde el diseño de la persistencia centralizada.

- Una organización podrá tener múltiples membresías de usuarios.
- Un usuario podrá pertenecer a varias organizaciones mediante membresías autorizadas.
- Los roles y permisos deberán evaluarse dentro del contexto permitido.
- Los productos, almacenes y operaciones deberán pertenecer a la organización correspondiente.
- La unicidad de códigos comerciales deberá definirse por organización cuando corresponda.
- Las relaciones entre productos y existencias deberán impedir cruces no autorizados entre organizaciones.

La estrategia de aislamiento físico —base compartida, esquemas o bases independientes, entre otras— permanece pendiente de evaluación. Un identificador de organización por sí solo no garantiza el aislamiento.

Referencias: RF-147 a RF-156, RN-07, RN-08, RN-122 a RN-129 y RNF-38.

## 14. Diccionario de datos

El diccionario de datos documentará el significado, tipo, restricciones y utilización de cada atributo. Las tablas de la sección 4 constituyen su base inicial.

Para futuros módulos podrá utilizarse la siguiente plantilla:

| Elemento | Descripción |
|---|---|
| Entidad | Nombre y propósito. |
| Atributo | Nombre lógico. |
| Tipo | Tipo lógico y físico cuando se seleccione tecnología. |
| Obligatoriedad | Requerido, opcional o condicional. |
| Valor predeterminado | Cuando corresponda. |
| Restricciones | Unicidad, rango, precisión, formato y referencias. |
| Sensibilidad | Clasificación y controles aplicables. |
| Regla relacionada | Identificador RN. |
| Requisito relacionado | Identificador RF o RNF. |
| Estado | Propuesto, aprobado o por verificar. |

Deberán documentarse también los valores permitidos, unidades de medida, origen, conservación y comportamiento ante valores nulos cuando resulten relevantes.

## 15. Diseño lógico y físico futuro

Antes de seleccionar la persistencia centralizada se evaluarán las necesidades de consultas, relaciones, transacciones, concurrencia, integridad y escalabilidad.

### 15.1. Normalización y organización

En un modelo relacional se evaluará la normalización para reducir redundancias y anomalías de actualización. Por ejemplo, una categoría independiente evita repetir su descripción en cada producto. En un modelo documental se evaluará la conveniencia de referencias o documentos embebidos según los patrones de acceso e integridad.

No se aplicará normalización o desnormalización por obligación sin evaluar sus consecuencias.

### 15.2. Identificadores y restricciones

Se evaluarán claves primarias, referencias, unicidad, restricciones de dominio e índices. Las claves comerciales no deberán confundirse con los identificadores internos. En bases documentales deberán garantizarse las invariantes mediante los mecanismos adecuados a esa tecnología.

### 15.3. Cantidades, dinero y fechas

- Definir unidades y precisión según el tipo de producto; los materiales podrán requerir cantidades fraccionarias.
- Diferenciar costo, precio y valoración.
- Utilizar representación decimal apropiada para cálculos monetarios; no depender indiscriminadamente de números de coma flotante.
- Definir fecha, instante, zona horaria y formato según la finalidad de cada atributo.
- Conservar los valores históricos necesarios para reconstruir operaciones confirmadas.

### 15.4. Selección tecnológica

PostgreSQL y MongoDB constituyen alternativas por evaluar; ninguna se declara seleccionada. La decisión se documentará mediante un ADR, considerando requisitos, integridad, costos, mantenimiento, experiencia y arquitectura.

## 16. Seguridad, privacidad y recuperación

En la arquitectura futura las contraseñas deberán protegerse mediante hash adecuado del lado del servidor; no conservar contraseñas en texto plano. Se deberán aplicar autorización, sesiones seguras, comunicaciones cifradas, aislamiento empresarial y controles de acceso a respaldos.

Deberán establecerse políticas de conservación y eliminación, auditoría, recuperación, minimización de datos personales y pruebas de restauración antes de operar con información real.

Referencias: RNF-18 a RNF-30, RNF-33, RNF-34, RNF-38 y RNF-39.

## 17. Migración de la persistencia local

La evolución hacia un backend y una API REST permitirá centralizar información, acceder desde dispositivos autorizados y aplicar reglas de negocio del lado del servidor.

Una eventual migración deberá considerar:

1. Inventariar las claves y estructuras realmente almacenadas.
2. Validar los datos y detectar inconsistencias.
3. Definir el esquema destino y las equivalencias de campos.
4. Resolver identificadores, categorías, unidades y pertenencia empresarial.
5. Definir un procedimiento autorizado de importación y respaldo.
6. Migrar en un entorno de pruebas y comprobar los resultados.
7. Conciliar registros y cantidades antes de activar el sistema.
8. Documentar errores, reversión y conservación temporal.

No se deberán migrar contraseñas de demostración como credenciales válidas de producción. Las cuentas reales deberán utilizar un proceso de registro o restablecimiento seguro.

## 18. Diagramas y documentación modular

| ID | Diagrama | Estado |
|---|---|---|
| DM-01 | Modelo local | Referencia documental; el SVG conserva anotaciones por verificar y no se actualiza en esta intervención |
| DM-02 | Flujo de persistencia | Referencia actual |
| DM-03 | Modelo empresarial | Propuesta conceptual |
| DM-04 | Modelo multiempresa | Propuesta conceptual |

Consultar [Catálogo de diagramas](./diagramas/README.md).

Los modelos detallados podrán separarse progresivamente en documentos por módulo, un diccionario de datos y especificaciones de migración cuando su volumen lo justifique. No se crearán anticipadamente todos los esquemas ni directorios.

## 19. Verificación y mantenimiento

- Contrastar los campos, claves y tipos con el código fuente.
- Comprobar persistencia después de recargar, editar y eliminar.
- Verificar duplicados, valores inválidos y límites.
- Comprobar que cerrar sesión no elimina productos ni cuentas.
- Mantener los diagramas y diccionario coherentes con los cambios.
- Documentar decisiones y migraciones antes de modificar estructuras persistidas.
- Conservar identificadores y referencias de requisitos.
- Diferenciar modelos implementados, propuestos y verificados.
- Actualizar la documentación y las pruebas relacionadas mediante control de versiones.

## 20. Estado y decisiones pendientes

**Versión de referencia:** v1.0.0.

**Persistencia actual:** localStorage con objetos y arrays JavaScript serializados mediante JSON.

**Modelo local:** nombres, tipos generados, claves y fechas contrastados por lectura del código; ejecución funcional no verificada.

**Modelo empresarial y multiempresa:** propuestas conceptuales.

**Pendiente:** verificar funcionalmente la persistencia y resolver los incumplimientos identificados; definir mediante revisión humana la tecnología, esquema lógico, integridad transaccional, aislamiento y migración en futuras etapas.

## 21. Documentos relacionados

- [Visión y alcance](../01-vision-alcance/vision-y-alcance.md)
- [Requisitos funcionales](../02-requisitos/requisitos-funcionales.md)
- [Requisitos no funcionales](../02-requisitos/requisitos-no-funcionales.md)
- [Reglas de negocio](../02-requisitos/reglas-de-negocio.md)
- [Casos de uso](../03-casos-de-uso/casos-de-uso.md)
- [Historias de usuario](../04-historias-de-usuario/historias-de-usuario.md)
- [Diseño y arquitectura](../05-diseno/diseno.md)
- [Plan de pruebas](../07-pruebas/plan-pruebas.md)
- [Manual técnico](../08-manuales/manual-tecnico.md)
- [Índice general](../README.md)

---

**Gestor de Inventarios — Modelo de datos y persistencia**