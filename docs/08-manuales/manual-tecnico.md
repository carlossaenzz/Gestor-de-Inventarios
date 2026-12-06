
# Manual técnico — Gestor de Inventarios

**Proyecto:** Gestor de Inventarios  
**Producto:** Sistema web de gestión de inventarios  
**Versión funcional de referencia:** v1.0.0  
**Estado:** Funcional, en evolución y mantenimiento  
**Repositorio:** [Gestor-de-Inventarios](https://github.com/carlossaenzz/Gestor-de-Inventarios)

---

## 1. Introducción

El presente manual técnico describe la organización, arquitectura, tecnologías, funcionamiento interno, configuración, ejecución y mantenimiento del Gestor de Inventarios.

Está dirigido a desarrolladores y futuros colaboradores que necesiten comprender el funcionamiento del software, incorporarse al proyecto, resolver problemas técnicos o participar en su evolución.

La versión v1.0.0 constituye una primera implementación funcional basada en tecnologías web fundamentales y persistencia local.

El producto evolucionará progresivamente hacia una plataforma modular de gestión de inventarios y operaciones empresariales, con servicios backend, persistencia centralizada y capacidades multiempresa.

Las tecnologías y funcionalidades futuras deberán distinguirse de aquellas que se encuentran implementadas actualmente.

---

## 2. Objetivos del manual

- Facilitar la comprensión técnica del sistema.
- Describir las tecnologías utilizadas.
- Identificar la responsabilidad de los componentes.
- Orientar la configuración del entorno de desarrollo.
- Facilitar la ejecución local del proyecto.
- Explicar el funcionamiento de la persistencia y autenticación.
- Documentar los procesos de integración y despliegue.
- Facilitar la identificación y resolución de problemas técnicos.
- Orientar el mantenimiento y evolución de la aplicación.
- Facilitar la incorporación de nuevos desarrolladores.
- Conservar el conocimiento técnico del producto.

---

## 3. Descripción técnica del sistema

El Gestor de Inventarios es una aplicación web que permite administrar productos y existencias mediante operaciones CRUD.

| Operación | Descripción |
|---|---|
| Create | Registrar productos. |
| Read | Consultar productos. |
| Update | Actualizar productos. |
| Delete | Eliminar productos. |

La versión v1.0.0 incorpora una página de presentación pública, interfaces de registro e inicio de sesión, un dashboard y funcionalidades básicas de administración de inventarios.

### 3.1. Capacidades actuales

- Página de inicio pública.
- Registro local de usuarios.
- Inicio de sesión.
- Gestión de sesión local.
- Control de acceso demostrativo.
- Dashboard.
- Registro de productos.
- Consulta de productos.
- Actualización de productos.
- Eliminación de productos.
- Control de existencias.
- Definición de stock mínimo.
- Identificación textual de stock bajo en la tabla; panel de alertas pendiente.
- Persistencia local.
- Cierre de sesión.

### 3.2. Mejoras pendientes

- Indicadores dinámicos del inventario.
- Información del usuario activo.
- Identificación dinámica de la sección activa.
- Búsqueda funcional de productos.
- Filtrado por categorías.
- Pruebas funcionales de la clasificación de productos por categoría, ya disponible como texto libre.
- Visualización de fecha y hora.
- Mejoras de accesibilidad.
- Mejoras de diseño adaptable.

El estado detallado de cada funcionalidad deberá consultarse en la documentación de requisitos funcionales.

La existencia de una interfaz, botón o componente visual no implica necesariamente que su comportamiento se encuentre implementado.

---

## 4. Tecnologías y herramientas

### 4.1. Tecnologías actuales

| Tecnología | Responsabilidad |
|---|---|
| HTML5 | Estructura semántica de las interfaces. |
| CSS3 | Presentación visual y distribución de componentes. |
| JavaScript | Comportamiento, validaciones y lógica de aplicación. |
| DOM | Interacción dinámica con las interfaces. |
| Web Storage API | Acceso al almacenamiento del navegador. |
| localStorage | Persistencia local de información. |
| JSON | Representación y serialización de datos. |
| Boxicons | Iconografía de las interfaces. |

La aplicación utiliza JavaScript vanilla y no depende actualmente de frameworks frontend.

### 4.2. Herramientas de desarrollo

| Herramienta | Propósito |
|---|---|
| Visual Studio Code | Edición del código fuente. |
| Live Server | Ejecución local durante el desarrollo. |
| Git | Control de versiones. |
| GitHub | Repositorio remoto y colaboración. |
| GitHub Actions | Automatización de procesos. |
| GitHub Pages | Publicación de la aplicación. |
| Developer Tools | Inspección y depuración del navegador. |
| Trello | Planificación y seguimiento del trabajo. |
| Figma | Diseño y prototipado de futuras interfaces. |

### 4.3. Dependencias

La aplicación no requiere actualmente:

- Instalación de un servidor backend.
- Instalación de una base de datos.
- Instalación de frameworks.
- Instalación de paquetes npm para su ejecución en el navegador.
- Un proceso de compilación o empaquetado.

Node.js se utiliza en el proceso de integración continua para comprobar la sintaxis de los archivos JavaScript.

La iconografía externa puede requerir conexión a internet cuando se obtiene mediante una CDN.

---

## 5. Arquitectura técnica actual

La versión v1.0.0 utiliza una arquitectura completamente del lado del cliente.

La aplicación se organiza conceptualmente en tres capas de responsabilidad.

| Capa | Tecnología | Responsabilidad |
|---|---|---|
| Presentación | HTML y CSS | Interfaces y componentes visuales. |
| Lógica de aplicación | JavaScript | Comportamiento, validaciones y operaciones. |
| Persistencia | localStorage y JSON | Almacenamiento y recuperación de datos. |

### 5.1. Representación conceptual

```text
Usuario
   |
   v
Presentación
HTML + CSS
   |
   v
Lógica de aplicación
JavaScript
   |
   v
Persistencia local
localStorage + JSON
```

Las tres capas se ejecutan dentro del entorno del navegador.

Esta separación representa una organización lógica de responsabilidades, no una arquitectura de tres servidores independientes.

### 5.2. Publicación web

```text
Repositorio de GitHub
          |
          v
    GitHub Pages
          |
          v
       Navegador
          |
          v
     localStorage
```

GitHub Pages distribuye los archivos estáticos de la aplicación.

No ejecuta la lógica de negocio del inventario ni proporciona una base de datos para almacenar usuarios o productos.

La información generada por los usuarios permanece en el almacenamiento de sus respectivos navegadores.

La arquitectura completa se encuentra documentada en [Diseño y arquitectura](../05-diseno/diseno.md).

---

## 6. Estructura del proyecto

```text
Gestor-de-Inventarios/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
│
├── .vscode/
│   └── settings.json
│
├── assets/
│   ├── icons/
│   │   └── Favicon-cubo.png
│   └── images/
│
├── css/
│   ├── dashboard.css
│   ├── landing.css
│   ├── login.css
│   └── registro.css
│
├── js/
│   ├── dashboard.js
│   ├── login.js
│   ├── productos.js
│   ├── registro.js
│   └── storage.js
│
├── pages/
│   ├── dashboard.html
│   ├── login.html
│   └── registro.html
│
├── docs/
│   ├── 01-vision-alcance/
│   ├── 02-requisitos/
│   ├── 03-casos-de-uso/
│   ├── 04-historias-de-usuario/
│   ├── 05-diseno/
│   ├── 06-modelo-datos/
│   ├── 07-pruebas/
│   ├── 08-manuales/
│   ├── 09-estandares-y-convenciones/
│   └── README.md
│
├── .gitignore
├── index.html
├── LICENSE
└── README.md
```

### 6.1. Responsabilidades de los directorios

| Directorio o archivo | Responsabilidad |
|---|---|
| `.github/workflows/` | Configuración de integración y despliegue continuo. |
| `.vscode/` | Configuración del entorno de desarrollo. |
| `assets/` | Recursos gráficos y visuales. |
| `assets/icons/` | Iconos y favicon. |
| `assets/images/` | Imágenes de la aplicación. |
| `css/` | Hojas de estilo. |
| `js/` | Comportamiento y lógica de aplicación. |
| `pages/` | Interfaces internas y de autenticación. |
| `docs/` | Documentación funcional y técnica. |
| `.gitignore` | Exclusiones del control de versiones. |
| `index.html` | Punto de entrada público. |
| `LICENSE` | Condiciones de utilización del código. |
| `README.md` | Presentación general del proyecto. |

La estructura deberá evolucionar cuando las responsabilidades y necesidades del sistema lo justifiquen.

---

## 7. Interfaces HTML

### 7.1. index.html

Página de inicio pública del producto.

Responsabilidades:

- Presentar el Gestor de Inventarios.
- Comunicar sus beneficios principales.
- Proporcionar acceso al inicio de sesión.
- Proporcionar acceso al registro de usuarios.
- Servir como punto de entrada de la aplicación publicada.

### 7.2. pages/login.html

Interfaz de autenticación.

Responsabilidades:

- Solicitar las credenciales del usuario.
- Presentar el formulario de acceso.
- Proporcionar navegación hacia el registro.
- Mostrar mensajes relacionados con la autenticación.

### 7.3. pages/registro.html

Interfaz de creación de cuentas.

Responsabilidades:

- Solicitar los datos necesarios para el registro.
- Presentar los campos de credenciales.
- Mostrar mensajes de validación.
- Proporcionar navegación hacia el inicio de sesión.

### 7.4. pages/dashboard.html

Interfaz principal después del inicio de sesión.

Su estructura contempla:

- Barra lateral de navegación.
- Encabezado.
- Sección de resumen.
- Sección de alertas.
- Catálogo de productos.
- Formularios y acciones de inventario.
- Información del usuario.
- Opción de cierre de sesión.

Algunos componentes visuales podrán existir antes de que su comportamiento dinámico se encuentre completamente implementado.

---

## 8. Hojas de estilo CSS

| Archivo | Responsabilidad |
|---|---|
| `landing.css` | Diseño de la página de inicio pública. |
| `login.css` | Diseño de la interfaz de inicio de sesión. |
| `registro.css` | Diseño de la interfaz de registro. |
| `dashboard.css` | Diseño de la interfaz principal y sus componentes. |

Las clases CSS utilizan la metodología BEM como referencia para mantener una estructura de nombres comprensible y organizada.

Ejemplo:

```css
.dashboard {}

.dashboard__header {}

.dashboard__card {}

.dashboard__nav-link {}

.dashboard__nav-link--active {}
```

### 8.1. Identidad visual

La interfaz utiliza como referencias visuales:

| Propiedad | Valor de referencia |
|---|---|
| Color primario | `#2563eb` |
| Color de borde | `#e5e7eb` |
| Radio de borde | `10px` |
| Sombra | `0 2px 6px rgba(0, 0, 0, 0.05)` |

Los criterios visuales, componentes, prototipos y futuras decisiones del sistema de diseño se encuentran en la documentación de diseño.

Cuando aumente la cantidad de pantallas, podrá evaluarse la creación de estilos compartidos, variables CSS y componentes reutilizables.

---

## 9. Archivos JavaScript

### 9.1. js/login.js

Responsabilidad principal: autenticación local.

Área funcional:

- Captura de datos del formulario.
- Validación de credenciales.
- Consulta de usuarios registrados.
- Gestión del inicio de sesión.
- Redirección hacia el dashboard.
- Comunicación de errores de autenticación mediante consola.
- Cierre de sesión desde el botón del dashboard.

### 9.2. js/registro.js

Responsabilidad principal: registro local de usuarios.

Área funcional:

- Captura de datos de registro.
- Validación de campos.
- Comprobación de datos duplicados.
- Confirmación de contraseña.
- Registro de usuarios.
- Mensajes en consola y limpieza del formulario; no hay redirección automática al login.

### 9.3. js/dashboard.js

Responsabilidad principal: comportamiento de la interfaz interna.

Área funcional:

- Comprobación de la sesión activa.
- Intento de redirección cuando no existe sesión.
- Apertura y cierre del menú lateral responsive.

El cierre de sesión corresponde a `js/login.js`. Indicadores, usuario activo, fecha, navegación activa y panel de alertas no tienen lógica dinámica implementada.

Las mejoras pendientes relacionadas con indicadores, información del usuario y navegación dinámica deberán incorporarse progresivamente.

### 9.4. js/productos.js

Área de responsabilidad: operaciones de inventario.

Comprende o podrá comprender:

- Registro de productos.
- Consulta de productos.
- Validaciones.
- Edición.
- Actualización.
- Eliminación.
- Control de existencias.
- Búsqueda y filtrado.
- Evaluación del stock mínimo.

`js/productos.js` implementa el diálogo, CRUD, renderizado y evaluación del stock en la tabla. Búsqueda y filtrado permanecen pendientes; las validaciones dependen principalmente del HTML y no se comprueban códigos duplicados.

### 9.5. js/storage.js

Área de responsabilidad: acceso a la persistencia local.

Comprende operaciones relacionadas con:

- Lectura de información almacenada.
- Escritura de información.
- Gestión de usuarios.
- Gestión de productos.
- Gestión de sesiones.
- Serialización y recuperación de datos.

Las llamadas actuales a `localStorage` están centralizadas en este archivo. No se validan estructuras recuperadas ni se capturan errores de lectura, JSON o escritura.

---

## 10. Modelo de datos

La aplicación utiliza tres estructuras conceptuales principales.

| Estructura | Responsabilidad |
|---|---|
| Usuario | Representar una cuenta registrada. |
| Producto | Representar un artículo del inventario. |
| Sesión | Representar el acceso activo de un usuario. |

Los atributos, tipos, restricciones y relaciones se encuentran definidos en el [Modelo de datos](../06-modelo-datos/modelo-datos.md).

### 10.1. Identificación de productos

El identificador interno y el código visible del producto cumplen responsabilidades diferentes.

- `id`: identificación interna del registro.
- `codigo`: identificación visible utilizada en la gestión del inventario.

Las restricciones de unicidad deberán respetar las reglas de negocio correspondientes.

### 10.2. Categorías

La representación inicial contempla la categoría como un atributo del producto.

La implementación futura podrá incorporar entidades independientes de categorías y subcategorías.

### 10.3. Evolución del modelo

La incorporación de movimientos, proveedores, compras, producción, almacenes y organizaciones requerirá ampliar las estructuras de datos.

Las decisiones relacionadas con bases de datos, relaciones, restricciones y migraciones deberán documentarse durante el diseño técnico correspondiente.

---

## 11. Persistencia mediante localStorage

La versión actual utiliza el almacenamiento proporcionado por el navegador.

`localStorage` permite almacenar información mediante pares de clave y valor.

Los valores se almacenan como cadenas de texto.

### 11.1. Serialización

Los objetos y arrays deberán convertirse a texto JSON para almacenarse.

Ejemplo ilustrativo:

```javascript
// Convertir la colección de productos a texto JSON.
const productosJSON = JSON.stringify(productos);

// Guardar la información en el navegador.
localStorage.setItem("productos", productosJSON);
```

### 11.2. Recuperación

```javascript
// Recuperar la información almacenada.
const productosJSON = localStorage.getItem("productos");

// Convertir el texto JSON nuevamente en un array.
const productos = JSON.parse(productosJSON) ?? [];
```

### 11.3. Manejo de datos inexistentes o inválidos

La recuperación deberá considerar:

- Claves inexistentes.
- Valores vacíos.
- Datos JSON inválidos.
- Estructuras incompatibles.
- Errores de almacenamiento.
- Límites de capacidad del navegador.

Ejemplo de manejo defensivo propuesto:

```javascript
function obtenerProductos() {
    try {
        const datos = localStorage.getItem("productos");
        const productos = JSON.parse(datos);

        // Comprobar que la estructura recuperada sea un array.
        return Array.isArray(productos) ? productos : [];
    } catch (error) {
        console.error("Error al recuperar productos:", error);
        return [];
    }
}
```

Los ejemplos anteriores son ilustrativos y no representan necesariamente funciones existentes en el código fuente.

En una implementación definitiva, los errores de recuperación deberán manejarse de forma que no provoquen la sobrescritura accidental de información recuperable.

### 11.4. Claves de almacenamiento

`js/storage.js` utiliza `crudInventario_usuarios` (`USERS_KEY`), `crudInventario_sesion` (`SESSION_KEY`) y `crudInventario_productos` (`PRODUCTS_KEY`). Los ejemplos anteriores con la clave `productos` son ilustrativos. Ante una clave ausente devuelve `[]` para usuarios/productos y `null` para sesión; las escrituras reemplazan el objeto o colección completos.

Antes de modificar una clave deberá evaluarse su impacto sobre la información almacenada anteriormente.

### 11.5. Alcance de almacenamiento

El almacenamiento está asociado al origen web, determinado por el protocolo, dominio y puerto.

Por esta razón:

- Live Server y GitHub Pages utilizan almacenamientos independientes.
- Navegadores diferentes pueden contener información diferente.
- Los datos no se sincronizan entre dispositivos.
- Eliminar los datos del sitio puede ocasionar pérdida de información.
- El modo de navegación privada puede limitar la persistencia.
- Las cuentas locales no garantizan aislamiento de inventarios entre usuarios.

### 11.6. Limitaciones

`localStorage` no constituye una base de datos empresarial.

No proporciona por sí mismo:

- Transacciones.
- Integridad referencial.
- Consultas relacionales.
- Autorización segura.
- Concurrencia controlada.
- Respaldos centralizados.
- Sincronización remota.
- Aislamiento multiempresa.

---

## 12. Funcionamiento de la autenticación

La autenticación actual tiene un propósito demostrativo y educativo.

### 12.1. Registro

```text
Formulario de registro
          |
          v
Validación de datos
          |
          v
Comprobación de duplicados
          |
          v
Registro local del usuario
          |
          v
Mensaje en consola y limpieza del formulario
```

El registro no redirige al login. Los duplicados de correo y username se comparan sin distinguir mayúsculas.

### 12.2. Inicio de sesión

```text
Formulario de acceso
          |
          v
Validación de credenciales
          |
          v
Consulta de usuarios registrados
          |
          v
¿Credenciales válidas?
          |
     +----+----+
     |         |
     No        Sí
     |         |
   Error    Crear sesión local
               |
               v
            Dashboard
```

Los errores se comunican solo en consola. El login recorta la contraseña con `trim()`, mientras el registro la conserva: existe un defecto con espacios extremos, pendiente de corrección y prueba funcional.

### 12.3. Control de acceso

La aplicación comprueba la existencia de una sesión local antes de permitir el acceso normal al dashboard.

`js/dashboard.js` contiene un error de redirección: usa `../login.html` desde `pages/dashboard.html`, pero el login está en `pages/login.html`. Además, solo comprueba que la sesión recuperada tenga un valor verdadero; no valida su estructura ni su expiración. Este mecanismo no ofrece autorización segura y sigue pendiente de pruebas funcionales.

### 12.4. Cierre de sesión

El proceso contempla:

1. Eliminar la información de sesión activa.
2. Redirigir al usuario hacia la interfaz de acceso.
3. Comprobar que el dashboard no pueda utilizarse mediante el flujo normal sin una sesión activa.

El cierre de sesión no deberá eliminar innecesariamente los usuarios o productos almacenados.

---

## 13. Funcionamiento del inventario

### 13.1. Registro de productos

```text
Formulario
    |
Validación de datos
    |
Comprobación de restricciones
    |
Creación del registro
    |
Persistencia local
    |
Actualización de la interfaz
```

### 13.2. Consulta de productos

```text
Almacenamiento local
         |
Recuperación de datos
         |
Colección de productos
         |
Representación en la interfaz
```

### 13.3. Actualización de productos

```text
Seleccionar producto
         |
Recuperar información
         |
Modificar datos
         |
Validar cambios
         |
Actualizar registro
         |
Guardar y actualizar interfaz
```

### 13.4. Eliminación de productos

```text
Seleccionar producto
         |
Solicitar confirmación
         |
Eliminar registro
         |
Guardar cambios
         |
Actualizar interfaz
```

La lógica deberá respetar las restricciones establecidas en los requisitos y reglas de negocio. Los flujos anteriores muestran el comportamiento previsto, pero todavía hay limitaciones: crear y editar no comprueban códigos duplicados ni validan los rangos en JavaScript. Al editar, `fechaActualizacion` pasa del formato ISO al resultado de `toDateString()`. Cancelar o cerrar una edición no restablece el ID del producto en edición. Además, el botón de cierre no tiene `type="button"` y podría enviar el formulario; falta comprobarlo en el navegador. La eliminación usa `confirm()`; el modal personalizado sigue pendiente.

En versiones empresariales, las políticas de eliminación podrán sustituirse por desactivación o archivado cuando sea necesario conservar información histórica.

---

## 14. Control de existencias y alertas

El control inicial de existencias se realiza mediante el atributo de cantidad del producto.

### 14.1. Evaluación de stock bajo

La condición de stock bajo se define mediante la siguiente expresión:

```javascript
producto.cantidad <= producto.stockMinimo
```

Cuando la cantidad disponible es igual o inferior al stock mínimo, el producto deberá identificarse como producto con existencias bajas.

Ejemplo ilustrativo:

```javascript
function tieneStockBajo(producto) {
    return producto.cantidad <= producto.stockMinimo;
}
```

La comparación anterior se ejecuta al renderizar la tabla en `js/productos.js`. `lowStockList`, `alertCount` y `lowStockCount` mantienen contenido estático; el panel y contadores de alertas no están implementados.

### 14.2. Estado derivado

El estado de stock puede calcularse a partir de los datos existentes.

No es necesario almacenar información duplicada cuando pueda obtenerse de forma consistente mediante una operación de cálculo.

### 14.3. Evolución futura

El sistema deberá evolucionar hacia operaciones especializadas de:

- Entradas.
- Salidas.
- Ajustes.
- Transferencias.
- Reservas.
- Devoluciones.
- Consumos.
- Producción.

Estas operaciones permitirán ampliar la trazabilidad de las existencias y reducir la dependencia de modificaciones directas de cantidades.

---

## 15. Validación de información

La aplicación utiliza validaciones del lado del cliente.

### 15.1. Usuarios

Deberán comprobarse, según los requisitos aplicables:

- Campos obligatorios.
- Formato del correo electrónico.
- Unicidad del correo.
- Unicidad del nombre de usuario.
- Coincidencia de contraseñas.
- Credenciales de acceso.

### 15.2. Productos

Deberán comprobarse:

- Código obligatorio y único.
- Nombre obligatorio.
- Datos de categoría.
- Validez de los valores monetarios.
- Cantidad disponible.
- Stock mínimo.
- Restricciones de valores numéricos.

Las restricciones definitivas deberán consultarse en los requisitos y reglas de negocio.

### 15.3. Validación futura

Cuando exista un backend, las validaciones del frontend deberán complementarse con validaciones del lado del servidor.

El servidor no deberá confiar únicamente en los datos previamente validados por el navegador.

---

## 16. Manipulación del DOM y eventos

JavaScript permite actualizar la interfaz mediante el DOM.

Entre las operaciones utilizadas o previstas se encuentran:

- Obtener referencias de elementos.
- Leer formularios.
- Escuchar eventos.
- Crear elementos.
- Actualizar tablas.
- Mostrar mensajes.
- Modificar clases CSS.
- Actualizar indicadores.
- Gestionar formularios y modales.
- Controlar acciones de navegación.

Ejemplo ilustrativo:

```javascript
formulario.addEventListener("submit", function (event) {
    // Evitar el envío tradicional del formulario.
    event.preventDefault();

    // Ejecutar la lógica correspondiente.
});
```

Las responsabilidades deberán distribuirse entre funciones comprensibles.

Se evitará introducir lógica extensa directamente dentro de las etiquetas HTML.

Cuando se representen datos proporcionados por usuarios, deberá evitarse su inserción directa como HTML sin el tratamiento adecuado.

---

## 17. Convenciones de desarrollo

El proyecto mantiene inicialmente las siguientes convenciones:

| Área | Convención |
|---|---|
| HTML | Etiquetas semánticas. |
| CSS | Metodología BEM. |
| JavaScript | Nombres descriptivos y camelCase. |
| Funciones | Preferencia por funciones tradicionales cuando sean adecuadas. |
| Comentarios | Explicaciones útiles de decisiones y bloques relevantes. |
| Archivos y directorios | Nombres claros y consistentes. |
| Commits | Español y verbos en modo imperativo. |

Ejemplos JavaScript:

```javascript
const stockMinimo = 5;

function obtenerProductos() {
    // Recuperar los productos almacenados.
}

function mostrarProductos() {
    // Actualizar el catálogo de productos.
}
```

Las convenciones deberán facilitar la lectura, comprensión y mantenimiento del código.

La especificación completa de estándares de desarrollo, nomenclatura, documentación, colaboración y revisión de código se establecerá en un documento independiente.

---

## 18. Configuración del entorno de desarrollo

### 18.1. Requisitos previos

- Git.
- Visual Studio Code u otro editor compatible.
- Navegador web moderno.
- Servidor de desarrollo local.
- Acceso al repositorio.

Node.js podrá utilizarse para las comprobaciones técnicas de JavaScript y procesos de automatización.

### 18.2. Clonar mediante HTTPS

```bash
git clone https://github.com/carlossaenzz/Gestor-de-Inventarios.git
```

### 18.3. Clonar mediante SSH

```bash
git clone git@github.com:carlossaenzz/Gestor-de-Inventarios.git
```

El acceso mediante SSH requiere disponer de una clave previamente configurada en GitHub.

### 18.4. Acceder al proyecto

```bash
cd Gestor-de-Inventarios
```

### 18.5. Abrir en Visual Studio Code

```bash
code .
```

El comando requiere que Visual Studio Code esté disponible desde la terminal.

### 18.6. Comprobar el repositorio

```bash
git status
git remote -v
git branch --show-current
```

Estos comandos permiten identificar el estado de trabajo, el repositorio remoto y la rama activa.

---

## 19. Ejecución local

### 19.1. Live Server

Procedimiento recomendado:

1. Abrir el proyecto en Visual Studio Code.
2. Comprobar que Live Server esté disponible.
3. Abrir `index.html`.
4. Ejecutar la opción Open with Live Server.
5. Acceder a la dirección generada.
6. Comprobar la navegación y las funcionalidades.

Dirección de ejemplo:

```text
http://127.0.0.1:5500/
```

El puerto podrá variar según la configuración.

### 19.2. Servidor local alternativo

Si Python está instalado, podrá utilizarse:

```bash
python3 -m http.server 8000
```

Dirección de acceso:

```text
http://localhost:8000/
```

El comando deberá ejecutarse desde la raíz del proyecto.

### 19.3. Consideraciones

Se recomienda utilizar un servidor local en lugar de depender exclusivamente de la apertura directa de archivos mediante el protocolo `file://`.

Esto permite trabajar en condiciones más cercanas a las de una aplicación web publicada.

No es necesario ejecutar `npm install` para utilizar la versión actual del frontend.

---

## 20. Control de versiones

El proyecto utiliza Git para mantener el historial de cambios y GitHub como repositorio remoto.

### 20.1. Comprobaciones habituales

```bash
git status
git diff
git log --oneline
git remote -v
```

### 20.2. Convención de commits

Los mensajes deberán escribirse en español, utilizando verbos en modo imperativo.

Ejemplos:

```text
Agrega validación de productos duplicados
Corrige cierre de sesión
Actualiza documentación técnica
Reorganiza archivos de autenticación
Precisa requisitos de inventario
```

Los cambios deberán agruparse en unidades lógicas de trabajo.

Las normas completas de ramas, integración, revisión de código y colaboración deberán definirse en los documentos correspondientes.

### 20.3. Versionado semántico

El proyecto utiliza la estructura:

```text
MAJOR.MINOR.PATCH
```

| Componente | Propósito |
|---|---|
| MAJOR | Cambios incompatibles con el contrato público definido. |
| MINOR | Incorporación de funcionalidades compatibles. |
| PATCH | Correcciones compatibles. |

La versión funcional de referencia es `v1.0.0`.

La incorporación de un backend, una base de datos o un nuevo módulo no implica automáticamente un incremento MAJOR.

La versión correspondiente deberá determinarse según el alcance y compatibilidad de los cambios.

---

## 21. Integración y despliegue continuo

El proyecto utiliza GitHub Actions para automatizar procesos técnicos.

### 21.1. Archivos de configuración

| Workflow | Responsabilidad |
|---|---|
| [`ci.yml`](../../.github/workflows/ci.yml) | Validación automatizada de sintaxis JavaScript. |
| [`cd.yml`](../../.github/workflows/cd.yml) | Publicación mediante GitHub Pages. |

### 21.2. Integración continua — CI

La integración continua permite ejecutar comprobaciones automatizadas sobre el código fuente.

El workflow `ci.yml` se activa con `push` y `pull_request` y usa Node.js 24 para comprobar la sintaxis JavaScript. El comando `find ... -exec node --check ... \;` puede terminar sin indicar un fallo global aunque un archivo tenga errores de sintaxis. Este problema sigue pendiente de revisión en el workflow.

Una comprobación equivalente puede realizarse localmente mediante:

```bash
node --check js/login.js
```

La opción `--check` analiza la sintaxis sin ejecutar el archivo.

Para comprobar los archivos JavaScript actuales desde una terminal compatible con Bash:

```bash
for archivo in js/*.js; do
    node --check "$archivo" || exit 1
done
```

Una validación satisfactoria de sintaxis no garantiza que las funcionalidades sean correctas.

Actualmente deberán complementarse estas comprobaciones con pruebas funcionales manuales.

### 21.3. Despliegue continuo — CD

GitHub Pages permite publicar la aplicación estática.

El despliegue se inicia manualmente con `workflow_dispatch` en `cd.yml`. El job `preparar` comprueba la sintaxis, copia `index.html`, `css`, `js`, `pages` y `assets` a `sitio/`, comprueba que existan las cuatro páginas y sube el artefacto. Después, el job `publicar` despliega en el entorno `github-pages` con permisos `pages: write` e `id-token: write`.

`publicar` depende de `preparar`, pero no del workflow CI. Las publicaciones usan el grupo de concurrencia `github-pages` y no cancelan la ejecución en curso.

La aplicación publicada puede consultarse en:

[Gestor de Inventarios](https://carlossaenzz.github.io/Gestor-de-Inventarios/)

### 21.4. Representación de los procesos

El esquema siguiente es conceptual. En la configuración actual, `push` y `pull_request` activan CI, mientras que CD se inicia manualmente con `workflow_dispatch`. Los workflows son independientes.

```text
Cambios en el repositorio
            |
            +------------------------+
            |                        |
            v                        v
   Integración continua      Despliegue continuo
            |                        |
            v                        v
 Validación de sintaxis        GitHub Pages
```

Los eventos de activación, permisos, pasos y dependencias entre workflows deberán comprobarse directamente en los archivos YAML.

No deberá asumirse que un fallo en CI impide automáticamente el despliegue si dicha dependencia no se encuentra configurada.

### 21.5. Consulta de resultados

Desde GitHub:

1. Acceder al repositorio.
2. Seleccionar la sección Actions.
3. Identificar el workflow correspondiente.
4. Consultar la ejecución.
5. Revisar los pasos y registros.
6. Identificar posibles errores.

### 21.6. Evolución prevista

La automatización podrá ampliarse mediante:

- Análisis estático.
- Linting.
- Pruebas unitarias.
- Pruebas de integración.
- Pruebas end-to-end.
- Evaluaciones de seguridad.
- Comprobaciones de accesibilidad.
- Construcción de artefactos.
- Validaciones previas al despliegue.
- Gestión de entornos.

La incorporación de herramientas deberá responder a necesidades concretas del producto.

---

## 22. Herramientas de depuración

Las herramientas de desarrollo del navegador permiten inspeccionar y evaluar el comportamiento de la aplicación.

### 22.1. Acceso

En navegadores compatibles:

```text
F12
```

También puede utilizarse:

```text
Ctrl + Shift + I
```

### 22.2. Paneles principales

| Panel | Utilidad |
|---|---|
| Elements | Inspeccionar HTML, clases y estilos. |
| Console | Consultar errores, mensajes y valores. |
| Sources | Revisar código y utilizar breakpoints. |
| Network | Comprobar solicitudes y carga de archivos. |
| Application | Consultar almacenamiento y recursos del sitio. |
| Performance | Analizar comportamiento y rendimiento. |

### 22.3. Inspección de localStorage

Ruta habitual en navegadores basados en Chromium:

```text
Developer Tools
└── Application
    └── Storage
        └── Local Storage
```

Deberá seleccionarse el origen correspondiente a la aplicación.

### 22.4. Depuración de JavaScript

Se podrán utilizar:

- `console.log()`.
- `console.error()`.
- Breakpoints.
- Inspección de variables.
- Seguimiento de ejecución.
- Revisión de eventos.
- Inspección del DOM.

Los mensajes temporales de depuración deberán revisarse antes de integrar cambios definitivos.

No deberán exponerse contraseñas, credenciales o información sensible en la consola.

---

## 23. Pruebas de software

La estrategia actual contempla principalmente pruebas funcionales manuales.

Las especificaciones y procedimientos se encuentran disponibles en:

- [Plan de pruebas](../07-pruebas/plan-pruebas.md).
- [Casos de prueba](../07-pruebas/casos-prueba.md).
- [Matriz de trazabilidad](../02-requisitos/matriz-trazabilidad.md).

### 23.1. Verificación de cambios

Antes de considerar finalizada una modificación deberá comprobarse:

- Funcionamiento esperado.
- Validaciones.
- Persistencia, cuando corresponda.
- Ausencia de errores relevantes en consola.
- Navegación.
- Impacto sobre otras funcionalidades.
- Casos de prueba relacionados.

### 23.2. Automatización futura

Podrán evaluarse herramientas para pruebas unitarias, integración, API REST y flujos completos de usuario.

La selección dependerá de la arquitectura y las tecnologías aprobadas.

Los resultados deberán corresponder a ejecuciones reales y no únicamente a la existencia de especificaciones.

---

## 24. Seguridad y limitaciones

La versión actual se encuentra orientada al aprendizaje y demostración funcional.

No deberá utilizarse para almacenar credenciales reales ni información empresarial sensible.

### 24.1. Limitaciones de autenticación

- Las credenciales se gestionan localmente.
- La sesión puede inspeccionarse o modificarse desde el navegador.
- No existe autenticación del lado del servidor.
- No existe autorización empresarial efectiva.
- No existe aislamiento seguro entre organizaciones.
- No existe recuperación segura de contraseñas.

### 24.2. Limitaciones de persistencia

- No existe una base de datos centralizada.
- No existe sincronización entre dispositivos.
- No existen respaldos centralizados.
- La información puede perderse al eliminar el almacenamiento.
- Los datos pueden modificarse mediante herramientas del navegador.

### 24.3. Protección del repositorio

No deberán incorporarse:

- Contraseñas.
- Tokens de acceso.
- Claves privadas SSH.
- Secretos de configuración.
- Credenciales de bases de datos.
- Información empresarial confidencial.
- Datos personales innecesarios.

### 24.4. Seguridad futura

La evolución del producto deberá contemplar:

- Autenticación del lado del servidor.
- Hash seguro de contraseñas.
- Autorización por roles y permisos.
- Validaciones del servidor.
- Gestión segura de sesiones.
- Protección de secretos.
- Comunicación mediante HTTPS.
- Aislamiento de información empresarial.
- Auditoría.
- Respaldos y recuperación.
- Evaluaciones de seguridad.

La arquitectura y los controles correspondientes deberán definirse antes de utilizar el producto en entornos empresariales reales.

---

## 25. Compatibilidad y accesibilidad

La aplicación está orientada inicialmente a navegadores modernos.

Las evaluaciones deberán considerar:

- Compatibilidad de HTML.
- Compatibilidad de CSS.
- Compatibilidad de JavaScript.
- Diferentes dimensiones de pantalla.
- Navegación mediante teclado.
- Contraste visual.
- Etiquetas de formularios.
- Estados de interacción.
- Semántica de los componentes.
- Mensajes de validación.

La compatibilidad y accesibilidad deberán comprobarse mediante pruebas.

No deberá declararse compatibilidad universal ni cumplimiento de estándares de accesibilidad sin una evaluación correspondiente.

---

## 26. Solución de problemas técnicos

### 26.1. JavaScript no se ejecuta

Comprobar:

- Ruta del archivo JavaScript.
- Etiqueta `script`.
- Orden de carga.
- Existencia del archivo.
- Errores de sintaxis.
- Consola del navegador.

### 26.2. Error 404 al cargar archivos

Comprobar:

- Ubicación real del archivo.
- Rutas relativas.
- Mayúsculas y minúsculas.
- Directorio de ejecución.
- Estructura publicada.

Desde `index.html`, una ruta hacia una hoja de estilos podrá utilizar:

```html
<link rel="stylesheet" href="./css/landing.css">
```

Desde `pages/login.html`, una ruta hacia JavaScript podrá utilizar:

```html
<script src="../js/login.js"></script>
```

La ruta deberá corresponder con la ubicación real del documento HTML.

### 26.3. Error MIME al cargar JavaScript

Comprobar si el navegador está recibiendo un documento HTML en lugar del archivo JavaScript solicitado.

Una causa frecuente es una ruta incorrecta que devuelve una página de error.

Deberá inspeccionarse la solicitud desde el panel Network.

### 26.4. CSS no se aplica

Comprobar:

- Ruta de la hoja de estilos.
- Etiqueta `link`.
- Nombre del archivo.
- Nombre de las clases.
- Especificidad CSS.
- Orden de las reglas.
- Caché del navegador.

### 26.5. Los datos no se guardan

Comprobar:

- Clave de almacenamiento.
- Uso de `JSON.stringify()`.
- Valores recibidos.
- Origen web seleccionado.
- Consola del navegador.
- Disponibilidad de localStorage.
- Límites de almacenamiento.

### 26.6. JSON.parse genera un error

Comprobar que el valor almacenado contenga JSON válido.

Los datos inexistentes y los datos inválidos deberán manejarse de manera diferenciada cuando sea necesario evitar pérdida de información.

### 26.7. No se puede iniciar sesión

Comprobar:

- Existencia del usuario registrado.
- Datos ingresados.
- Clave de almacenamiento de usuarios.
- Origen web.
- Lógica de validación.
- Creación de sesión.
- Rutas de redirección.

### 26.8. El dashboard redirige al login

Comprobar:

- Existencia de la sesión.
- Estructura de la sesión.
- Clave utilizada.
- Condición de control de acceso.
- Origen web.
- Orden de carga de los archivos.

### 26.9. Los iconos no aparecen

Comprobar:

- Referencia a Boxicons.
- Disponibilidad de la dependencia externa.
- Conexión a internet.
- Nombre de las clases.
- Versión de la biblioteca.

### 26.10. La aplicación funciona localmente, pero no en GitHub Pages

Comprobar:

- Rutas relativas.
- Diferencias entre mayúsculas y minúsculas.
- Archivos incorporados al repositorio.
- Rama o artefacto publicado.
- Estado del workflow de despliegue.
- Caché.
- Diferencias de almacenamiento entre orígenes.

### 26.11. Git no muestra un archivo nuevo

Ejecutar:

```bash
git status
```

Comprobar:

- Ubicación del archivo.
- Guardado de los cambios.
- Reglas de `.gitignore`.
- Directorio de trabajo.

Para comprobar una posible exclusión:

```bash
git check-ignore -v ruta-del-archivo
```

### 26.12. Problemas de autenticación con GitHub

Consultar la configuración remota:

```bash
git remote -v
```

Para comprobar una conexión SSH:

```bash
ssh -T git@github.com
```

No deberán compartirse ni incorporarse claves privadas al repositorio.

### 26.13. Error en GitHub Actions

Comprobar:

- Workflow correspondiente.
- Evento que inició la ejecución.
- Paso que produjo el error.
- Registros de ejecución.
- Configuración YAML.
- Permisos.
- Dependencias.
- Versión del entorno de ejecución.

---

## 27. Mantenimiento del sistema

El mantenimiento deberá considerar tanto el código fuente como las especificaciones relacionadas.

### 27.1. Mantenimiento correctivo

Resolución de errores identificados en el funcionamiento de la aplicación.

### 27.2. Mantenimiento adaptativo

Modificaciones necesarias para responder a cambios tecnológicos, dependencias o condiciones del entorno.

### 27.3. Mantenimiento perfectivo

Mejoras de usabilidad, rendimiento, organización y capacidades existentes.

### 27.4. Mantenimiento preventivo

Cambios destinados a reducir problemas futuros, mejorar la mantenibilidad o disminuir riesgos técnicos.

### 27.5. Análisis de impacto

Antes de realizar una modificación relevante deberán identificarse:

- Archivos afectados.
- Requisitos relacionados.
- Reglas de negocio aplicables.
- Dependencias.
- Estructuras de datos.
- Pruebas necesarias.
- Documentación que requiera actualización.

La matriz de trazabilidad facilitará este análisis.

No será necesario modificar todos los documentos cuando un cambio solo afecte una parte del sistema.

---

## 28. Incorporación de nuevas funcionalidades

El desarrollo de nuevas funcionalidades deberá considerar un proceso de elaboración progresiva.

```text
Identificar necesidad
         |
Refinar especificaciones
         |
Diseñar la solución
         |
Planificar el trabajo
         |
Implementar
         |
Verificar
         |
Revisar y documentar
         |
Integrar
```

Este proceso podrá desarrollarse de manera iterativa.

### 28.1. Refinamiento funcional

Cuando se seleccione una nueva funcionalidad deberán consultarse:

- Requisitos.
- Reglas de negocio.
- Casos de uso.
- Historias de usuario.
- Criterios de aceptación.
- Casos de prueba.

Las fichas preliminares deberán ampliarse según las necesidades del desarrollo.

### 28.2. Diseño frontend

Para cada nuevo módulo podrán definirse:

- Arquitectura de información.
- Menús y submenús.
- Jerarquía de navegación.
- Pantallas y vistas.
- Flujos de usuario.
- Componentes.
- Formularios.
- Tablas.
- Modales.
- Estados visuales.
- Wireframes.
- Mockups.
- Prototipos.

Estas decisiones deberán desarrollarse conforme se conozcan las necesidades específicas de cada módulo.

No será obligatorio definir anticipadamente todas las pantallas del producto empresarial.

### 28.3. Diseño técnico

Según la funcionalidad, deberán evaluarse:

- Componentes afectados.
- Responsabilidades.
- Dependencias.
- Modelo de datos.
- Validaciones.
- Lógica de negocio.
- Servicios.
- Contratos de API.
- Seguridad.
- Rendimiento.
- Pruebas.

Las decisiones deberán corresponder a la arquitectura existente o aprobada.

---

## 29. Evolución tecnológica

El producto evolucionará progresivamente desde una aplicación frontend hacia una plataforma de gestión empresarial.

### 29.1. Horizonte inicial

Consolidación del frontend:

- Funcionalidades pendientes.
- Mejoras visuales.
- Accesibilidad.
- Navegación.
- Reutilización de componentes.
- Refactorización.
- Pruebas.
- Mantenimiento.

### 29.2. Arquitectura cliente-servidor

Incorporación futura de:

- Backend.
- API REST.
- Base de datos.
- Autenticación de servidor.
- Persistencia centralizada.
- Autorización.
- Comunicación entre componentes.

Representación conceptual:

```text
Cliente web
     |
     | HTTP / HTTPS
     v
API REST
     |
     v
Servicios y lógica de negocio
     |
     v
Acceso a datos
     |
     v
Base de datos
```

La arquitectura definitiva deberá seleccionarse mediante evaluación técnica.

### 29.3. Tecnologías candidatas

| Área | Alternativas por evaluar |
|---|---|
| Frontend | JavaScript vanilla y frameworks cuando exista una necesidad justificada. |
| Backend | Node.js con Express, ASP.NET Core u otras alternativas pertinentes. |
| Base de datos | PostgreSQL, MongoDB u otras tecnologías compatibles con el dominio. |
| API | REST y especificación OpenAPI. |
| Pruebas de API | Postman y curl. |
| Infraestructura | Servicios cloud, contenedores y plataformas administradas. |
| Automatización | GitHub Actions y herramientas complementarias. |

La inclusión de una tecnología como candidata no constituye una decisión definitiva de implementación.

La selección deberá considerar:

- Requisitos del producto.
- Modelo de datos.
- Seguridad.
- Integridad de operaciones.
- Mantenibilidad.
- Experiencia del equipo.
- Costos.
- Rendimiento.
- Escalabilidad.
- Viabilidad técnica.

---

## 30. Arquitectura modular futura

La evolución empresarial requerirá separar responsabilidades funcionales y técnicas.

La arquitectura podrá contemplar módulos relacionados con:

| Módulo | Área de responsabilidad |
|---|---|
| Acceso público | Presentación del producto. |
| Autenticación | Acceso e identificación. |
| Dashboard | Resumen e indicadores. |
| Inventarios | Administración de productos y existencias. |
| Movimientos | Entradas, salidas y ajustes. |
| Productos avanzados | Clasificaciones, unidades y atributos. |
| Proveedores | Administración de proveedores. |
| Compras | Adquisiciones y recepción. |
| Materias primas | Insumos, disponibilidad y consumos. |
| Productos terminados | Gestión de productos obtenidos. |
| Producción | Órdenes y procesos productivos. |
| Almacenes | Ubicaciones y transferencias. |
| Lotes y trazabilidad | Seguimiento de registros y productos. |
| Costos y precios | Gestión de valores e históricos. |
| Reportes | Consultas, análisis e indicadores. |
| Usuarios y permisos | Administración y autorización. |
| Notificaciones | Comunicación de eventos relevantes. |
| Auditoría | Registro y seguimiento de operaciones. |
| Integraciones | Comunicación con otros sistemas. |
| Multiempresa | Administración y aislamiento de organizaciones. |
| Suscripciones | Planes y condiciones de utilización. |
| Soporte | Atención y administración de plataforma. |
| Experiencia de usuario | Preferencias y personalización. |

La separación funcional deberá evaluarse independientemente de la organización visual de los menús.

Un módulo podrá disponer de varias pantallas, y una opción de navegación podrá integrar capacidades de diferentes módulos.

### 30.1. Separación de responsabilidades

La arquitectura futura podrá organizar componentes relacionados con:

- Interfaces.
- Controladores.
- Servicios.
- Lógica de dominio.
- Repositorios.
- Modelos.
- Validaciones.
- Middleware.
- Configuración.
- Pruebas.

La organización definitiva dependerá de las tecnologías y decisiones arquitectónicas adoptadas.

### 30.2. Independencia y dependencias

Se procurará reducir el acoplamiento innecesario entre módulos.

Los cambios deberán evaluar las dependencias existentes.

La separación en carpetas no garantiza por sí misma independencia funcional.

Deberán utilizarse interfaces, contratos, validaciones y pruebas adecuadas para controlar las interacciones entre componentes.

---

## 31. Evolución hacia una plataforma SaaS

La visión futura contempla una aplicación empresarial accesible mediante servicios en la nube.

### 31.1. Capacidades técnicas previstas

- Gestión de organizaciones.
- Gestión de usuarios.
- Aislamiento de información.
- Configuración empresarial.
- Administración de roles.
- Planes de utilización.
- Límites funcionales.
- Auditoría.
- Seguridad.
- Disponibilidad.
- Monitoreo.
- Respaldo y recuperación.

### 31.2. Arquitectura multiempresa

Las operaciones deberán ejecutarse dentro del contexto de una organización autorizada.

La información correspondiente a una empresa no deberá quedar accesible para otras organizaciones sin autorización.

Las estrategias de aislamiento deberán evaluarse durante el diseño de la arquitectura y el modelo de datos.

### 31.3. Infraestructura

La evolución hacia una aplicación cloud podrá requerir:

- Servidores de aplicación.
- Bases de datos administradas.
- Gestión de configuración.
- Gestión de secretos.
- Dominios.
- Certificados.
- Monitoreo.
- Registros técnicos.
- Respaldos.
- Entornos diferenciados.
- Automatización de despliegues.

Estas capacidades representan objetivos futuros y no servicios disponibles en la versión actual.

---

## 32. Entornos de trabajo

Actualmente se contempla un entorno local de desarrollo y una publicación estática mediante GitHub Pages.

En futuras etapas podrán establecerse:

| Entorno | Propósito |
|---|---|
| Development | Desarrollo individual y colaborativo. |
| Testing | Ejecución controlada de pruebas. |
| Staging | Validación previa a producción. |
| Production | Operación del producto para usuarios reales. |

La aplicación deberá utilizar configuraciones apropiadas para cada entorno.

Los datos de desarrollo y pruebas no deberán mezclarse innecesariamente con información empresarial real.

La publicación actual en GitHub Pages tiene un propósito demostrativo y no constituye todavía un entorno SaaS empresarial de producción.

---

## 33. Respaldo y recuperación

GitHub permite conservar una copia remota del código fuente y su documentación.

El repositorio no constituye un respaldo automático de la información almacenada mediante localStorage.

Los productos y usuarios registrados desde el navegador no se incorporan automáticamente al historial de Git.

La evolución del sistema deberá contemplar:

- Respaldos de bases de datos.
- Políticas de conservación.
- Recuperación de información.
- Validación de restauraciones.
- Protección de archivos de respaldo.
- Evaluación de pérdida de datos aceptable.
- Evaluación de tiempos de recuperación.

Las estrategias definitivas deberán establecerse antes de operar con información empresarial real.

---

## 34. Documentación técnica futura

Conforme evolucione la aplicación podrán incorporarse especificaciones especializadas.

| Área | Documentación prevista |
|---|---|
| Arquitectura | Componentes, responsabilidades y decisiones técnicas. |
| Backend | Organización interna, servicios y dependencias. |
| API REST | Endpoints, contratos, autenticación y respuestas. |
| Base de datos | Esquemas, restricciones y migraciones. |
| Seguridad | Controles y mecanismos de protección. |
| Infraestructura | Entornos y configuración de servicios. |
| DevOps | Integración, despliegue y automatización. |
| Frontend | Componentes, navegación y sistema de diseño. |
| Operaciones | Monitoreo, incidencias y recuperación. |

Los documentos especializados deberán crearse conforme exista una necesidad técnica concreta.

El manual técnico conservará su función de referencia general y podrá enlazar las especificaciones correspondientes.

No deberán mantenerse especificaciones completas duplicadas en este manual cuando exista un documento especializado.

---

## 35. Estado técnico actual

| Aspecto | Estado de referencia |
|---|---|
| Frontend | Funcional. |
| Arquitectura cliente | Implementada. |
| Persistencia local | Implementada. |
| Autenticación local | Demostrativa. |
| CRUD de productos | Operaciones implementadas; validaciones y estado del diálogo incompletos, con ejecución no verificada. |
| Alertas de stock bajo | Estado textual en tabla; panel y contadores pendientes. |
| Indicadores dinámicos | Pendientes. |
| Búsqueda y filtrado | Controles visuales existentes; lógica pendiente. |
| Accesibilidad | Pendiente de evaluación formal. |
| Diseño adaptable | Pendiente de evaluación formal. |
| GitHub Actions | Configurado. |
| GitHub Pages | Despliegue manual configurado; estado remoto no verificado. |
| Backend | No incorporado. |
| API REST | No incorporada. |
| Base de datos centralizada | No incorporada. |
| Arquitectura empresarial modular | Propuesta. |
| Multiempresa | Propuesta. |
| Plataforma SaaS | Visión futura. |
| Pruebas automatizadas funcionales | Pendientes. |

El estado de referencia deberá actualizarse conforme se incorporen cambios relevantes y se compruebe su funcionamiento.

Los requisitos funcionales y no funcionales conservarán la especificación detallada de sus estados correspondientes.

---

## 36. Mantenimiento del manual técnico

Este manual constituye un documento vivo.

Deberá actualizarse cuando se produzcan cambios relevantes en:

- Arquitectura.
- Tecnologías.
- Dependencias.
- Estructura de archivos.
- Responsabilidades de componentes.
- Configuración.
- Procedimiento de ejecución.
- Persistencia.
- Seguridad.
- Integración continua.
- Despliegue.
- Infraestructura.
- Procesos de mantenimiento.

Las funcionalidades propuestas deberán mantenerse diferenciadas de las implementadas.

Los ejemplos conceptuales deberán identificarse como tales cuando no correspondan directamente al código fuente.

No será necesario actualizar el manual por cada modificación menor que no altere su contenido técnico.

---

## 37. Documentos relacionados

- [README principal](../../README.md)
- [Documentación del proyecto](../README.md)
- [Visión y alcance](../01-vision-alcance/vision-y-alcance.md)
- [Requisitos funcionales](../02-requisitos/requisitos-funcionales.md)
- [Requisitos no funcionales](../02-requisitos/requisitos-no-funcionales.md)
- [Reglas de negocio](../02-requisitos/reglas-de-negocio.md)
- [Matriz de trazabilidad](../02-requisitos/matriz-trazabilidad.md)
- [Diseño y arquitectura](../05-diseno/diseno.md)
- [Modelo de datos](../06-modelo-datos/modelo-datos.md)
- [Plan de pruebas](../07-pruebas/plan-pruebas.md)
- [Casos de prueba](../07-pruebas/casos-prueba.md)
- [Manual de usuario](./manual-usuario.md)

---

**Gestor de Inventarios — Manual técnico**
