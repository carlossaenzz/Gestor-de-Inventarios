# Convenciones de nomenclatura — Gestor de Inventarios

## 1. Introducción

El presente documento establece las convenciones de nomenclatura aplicables a los elementos que forman parte del código fuente, la estructura de archivos, la documentación y los componentes técnicos del Gestor de Inventarios.

Su finalidad es mantener una identificación uniforme, comprensible y coherente de los recursos del sistema, facilitando la lectura del código, la colaboración entre desarrolladores y el mantenimiento de las implementaciones.

Las convenciones deberán considerar las características de cada lenguaje, tecnología y componente arquitectónico, respetando sus prácticas habituales y los criterios establecidos por el proyecto.

## 2. Objetivos

- Establecer criterios comunes para la identificación de elementos del sistema.
- Mantener la consistencia entre los diferentes componentes del software.
- Facilitar la comprensión del propósito y responsabilidad de cada elemento.
- Reducir ambigüedades durante la implementación y el mantenimiento.
- Favorecer la navegación y localización de recursos dentro del proyecto.
- Facilitar la integración de nuevos desarrolladores y tecnologías.
- Mantener una relación comprensible entre el código fuente y el dominio funcional del sistema.

## 3. Alcance

Las convenciones establecidas serán aplicables a los siguientes elementos:

- Variables y constantes.
- Funciones y métodos.
- Clases y entidades.
- Objetos y propiedades.
- Archivos y directorios.
- Elementos HTML.
- Clases y propiedades personalizadas de CSS.
- Componentes y módulos.
- Identificadores de documentación.
- Recursos técnicos y de configuración.

Las convenciones correspondientes a bases de datos, servicios, interfaces de programación de aplicaciones y otros componentes futuros serán incorporadas conforme evolucionen la arquitectura y las tecnologías del proyecto.

## 4. Principios generales de nomenclatura

### 4.1. Claridad y significado

Los nombres deberán representar de manera comprensible el propósito, contenido o responsabilidad del elemento identificado.

Se deberán evitar nombres genéricos o ambiguos cuando dificulten la comprensión de la implementación.

Ejemplo no recomendado:

```javascript
let x = 10;
let dato = "Producto";
```

Ejemplo recomendado:

```javascript
let cantidadDisponible = 10;
let nombreProducto = "Producto";
```

Los nombres podrán ser breves cuando su significado resulte evidente dentro del contexto de utilización.

### 4.2. Consistencia

Los elementos que desempeñen responsabilidades similares deberán mantener criterios de nomenclatura equivalentes.

Se deberá evitar utilizar diferentes términos para identificar un mismo concepto del dominio funcional.

Por ejemplo, si el sistema utiliza el término `producto`, no se deberá sustituir arbitrariamente por `articulo`, `item` o `mercancia` cuando se haga referencia a la misma entidad.

### 4.3. Abreviaturas

Se deberán evitar abreviaturas que dificulten la comprensión del código.

Podrán utilizarse abreviaturas ampliamente reconocidas dentro del contexto tecnológico o funcional, tales como:

- API.
- HTML.
- CSS.
- DOM.
- URL.
- ID.
- SKU.

Su utilización deberá mantener coherencia con las convenciones del lenguaje correspondiente.

### 4.4. Idioma

La nomenclatura deberá mantener coherencia lingüística dentro de cada componente del sistema.

En la implementación actual se utilizará preferentemente el español para identificar elementos relacionados con el dominio funcional del Gestor de Inventarios.

Ejemplos:

```javascript
registrarProducto();
calcularStockDisponible();
validarCantidad();
obtenerProductos();
```

Podrán utilizarse términos en inglés cuando correspondan a:

- Conceptos técnicos ampliamente reconocidos.
- Interfaces y métodos propios de una tecnología.
- Librerías y servicios externos.
- Convenciones establecidas por un lenguaje o framework.
- Componentes cuya nomenclatura existente se encuentre consolidada.

Se deberá evitar la combinación arbitraria de idiomas dentro de un mismo identificador.

La incorporación de nuevas tecnologías podrá requerir la revisión de estos criterios.

## 5. Convenciones de escritura

### 5.1. camelCase

La primera palabra comienza en minúscula y las palabras siguientes comienzan con mayúscula, sin utilizar espacios ni separadores.

Ejemplos:

```javascript
nombreProducto
cantidadDisponible
stockMinimo
obtenerProductos
```

Se utilizará principalmente para variables, funciones, métodos y propiedades de objetos en JavaScript.

### 5.2. PascalCase

Cada palabra comienza con mayúscula, sin utilizar espacios ni separadores.

Ejemplos:

```javascript
Producto
Usuario
OrdenProduccion
MovimientoInventario
```

Se utilizará para identificar clases, constructores y otros elementos cuya tecnología establezca esta convención.

Su definición no implica la incorporación obligatoria de programación orientada a objetos en la arquitectura actual.

### 5.3. UPPER_SNAKE_CASE

Las palabras se escriben en mayúsculas y se separan mediante guiones bajos.

Ejemplos:

```javascript
USERS_KEY
SESSION_KEY
PRODUCTS_KEY
STOCK_MINIMO_DEFAULT
```

Se utilizará para constantes que representen valores fijos, claves de almacenamiento, parámetros de configuración u otros valores de carácter constante.

No será obligatorio utilizar esta convención para todas las variables declaradas mediante `const`.

### 5.4. kebab-case

Las palabras se escriben en minúsculas y se separan mediante guiones medios.

Ejemplos:

```text
manual-usuario.md
reglas-de-negocio.md
gestion-inventario.js
estandares-de-codigo.md
```

Se utilizará preferentemente en nombres de archivos, directorios, identificadores HTML y otros recursos cuya tecnología permita esta convención.

### 5.5. snake_case

Las palabras se escriben en minúsculas y se separan mediante guiones bajos.

Ejemplos:

```text
producto_id
stock_minimo
fecha_creacion
```

Su utilización podrá evaluarse en futuras implementaciones relacionadas con bases de datos, servicios o lenguajes de programación que adopten esta convención.

No se establece como obligatoria para componentes que todavía no hayan sido definidos.

## 6. Convenciones de JavaScript

### 6.1. Variables

Las variables deberán identificarse mediante nombres descriptivos utilizando camelCase.

```javascript
let cantidadDisponible = 20;
let productoSeleccionado = null;
let precioUnitario = 4500;
```

El nombre deberá representar el significado del valor almacenado y no únicamente su tipo de dato.

### 6.2. Constantes

Las constantes de configuración, claves de almacenamiento y valores fijos podrán utilizar UPPER_SNAKE_CASE.

```javascript
const USERS_KEY = "users";
const SESSION_KEY = "session";
```

Las referencias declaradas mediante `const` cuyo propósito corresponda a datos, elementos del DOM u objetos de trabajo podrán mantener camelCase.

```javascript
const producto = {};
const formularioRegistro = document.querySelector("#formulario-registro");
```

### 6.3. Funciones y métodos

Los nombres de funciones y métodos deberán expresar preferentemente una acción mediante un verbo que permita identificar su responsabilidad.

Ejemplos:

```javascript
registrarProducto();
obtenerProductos();
actualizarProducto();
eliminarProducto();
validarFormulario();
calcularStockDisponible();
mostrarAlertaStock();
```

Se deberán evitar nombres que no permitan identificar claramente la operación realizada.

### 6.4. Valores booleanos

Los nombres de variables y funciones que representen o devuelvan valores booleanos deberán expresar una condición comprensible.

Ejemplos:

```javascript
const usuarioAutenticado = true;
const productoDisponible = false;
const tieneStock = true;
const esFormularioValido = false;
```

Cuando corresponda, podrán utilizarse prefijos como:

- `es`
- `tiene`
- `puede`
- `requiere`
- `existe`

Se deberán evitar negaciones innecesarias que dificulten la lectura de las condiciones.

### 6.5. Colecciones

Las variables que representen conjuntos de elementos deberán utilizar preferentemente nombres en plural.

```javascript
const productos = [];
const usuarios = [];
const movimientosInventario = [];
```

Los elementos individuales podrán identificarse mediante nombres en singular.

```javascript
productos.forEach((producto) => {
    // Procesar la información de cada producto.
});
```

### 6.6. Objetos y propiedades

Los nombres de propiedades deberán mantener coherencia con los conceptos definidos en los requisitos y reglas de negocio.

```javascript
const producto = {
    id: 1,
    nombre: "Café",
    precio: 4500,
    cantidad: 20,
    stockMinimo: 5
};
```

Se deberán evitar modificaciones arbitrarias en los nombres de propiedades compartidas entre diferentes componentes, especialmente cuando afecten la persistencia o el intercambio de información.

### 6.7. Clases y entidades

Cuando la arquitectura requiera la incorporación de clases en JavaScript, sus nombres deberán utilizar PascalCase.

Ejemplos:

```javascript
class Producto {}

class Usuario {}

class MovimientoInventario {}
```

Los nombres deberán representar entidades, responsabilidades o conceptos claramente identificables dentro del sistema.

Los métodos y propiedades de las clases deberán mantener las convenciones correspondientes al lenguaje.

## 7. Convenciones de HTML

### 7.1. Identificadores

Los atributos `id` definidos por el proyecto deberán utilizar preferentemente kebab-case.

Ejemplos:

```html
<form id="formulario-registro"></form>

<input id="nombre-producto">

<section id="resumen-inventario"></section>
```

Los identificadores deberán ser únicos dentro del documento HTML.

Su utilización deberá responder a necesidades de identificación, navegación, accesibilidad o interacción mediante JavaScript.

### 7.2. Clases

Las clases destinadas a la presentación y organización visual deberán seguir la metodología BEM definida por el proyecto.

Los nombres deberán representar componentes, elementos o variaciones identificables dentro de la interfaz.

### 7.3. Atributos personalizados

Los atributos personalizados destinados al almacenamiento de información asociada a elementos HTML deberán utilizar el prefijo `data-` y nombres descriptivos.

Ejemplos:

```html
<button data-producto-id="1">Editar</button>

<button data-accion="eliminar">Eliminar</button>
```

Estos atributos deberán utilizarse cuando exista una necesidad técnica relacionada con la identificación o interacción de los elementos.

## 8. Convenciones de CSS

### 8.1. Metodología BEM

El Gestor de Inventarios adopta la metodología BEM (Block, Element, Modifier) para la identificación y organización de las clases CSS.

Esta metodología permite establecer una relación comprensible entre los componentes visuales, sus elementos internos y sus variantes.

La estructura general será:

```text
bloque
bloque__elemento
bloque--modificador
bloque__elemento--modificador
```

### 8.2. Bloques

Un bloque representa un componente independiente o una unidad identificable de la interfaz.

Ejemplos:

```css
.dashboard {}
.login {}
.product-card {}
```

### 8.3. Elementos

Un elemento representa una parte relacionada funcionalmente con un bloque.

Se identificará mediante dos guiones bajos.

```css
.dashboard__sidebar {}
.dashboard__header {}
.dashboard__title {}
.dashboard__nav-link {}
```

Los elementos deberán relacionarse con el bloque al que pertenecen, evitando dependencias innecesarias de la estructura jerárquica del HTML.

### 8.4. Modificadores

Un modificador representa una variante, estado o condición de un bloque o elemento.

Se identificará mediante dos guiones medios.

```css
.dashboard__nav-link--active {}
.product-card--warning {}
.button--disabled {}
```

Los modificadores deberán complementar la clase base correspondiente y no sustituirla.

Ejemplo:

```html
<a class="dashboard__nav-link dashboard__nav-link--active">
    Resumen
</a>
```

### 8.5. Restricciones de nomenclatura BEM

Se deberá evitar:

- La creación de cadenas innecesarias de elementos.
- La utilización de nombres dependientes exclusivamente de la ubicación visual.
- La identificación de componentes mediante características visuales temporales.
- La combinación arbitraria de convenciones dentro de un mismo componente.

Ejemplo no recomendado:

```css
.dashboard__sidebar__nav__link {}
```

Ejemplo recomendado:

```css
.dashboard__nav-link {}
```

### 8.6. Propiedades personalizadas

Cuando se incorporen propiedades personalizadas de CSS, sus nombres deberán expresar el propósito del valor definido.

Ejemplos:

```css
:root {
    --color-primary: #2563eb;
    --color-border: #e5e7eb;
    --border-radius: 10px;
}
```

Se priorizarán nombres relacionados con la función del valor y no exclusivamente con su apariencia actual.

Por ejemplo, se recomienda `--color-primary` frente a `--color-blue` cuando la propiedad representa el color principal del sistema.

## 9. Convenciones de archivos y directorios

### 9.1. Criterios generales

Los nombres de archivos y directorios deberán:

- Identificar su contenido o responsabilidad.
- Utilizar preferentemente letras minúsculas.
- Utilizar guiones medios para separar palabras.
- Evitar espacios y caracteres especiales innecesarios.
- Mantener coherencia con la estructura del proyecto.
- Conservar la extensión correspondiente al tipo de archivo.

### 9.2. Archivos de código fuente

Los archivos deberán identificarse de acuerdo con la responsabilidad principal de su contenido.

Ejemplos:

```text
index.html
dashboard.html
dashboard.css
dashboard.js
storage.js
login.js
registro.js
```

Cuando resulte necesario utilizar nombres compuestos, se priorizará kebab-case, siempre que la tecnología correspondiente no establezca una convención diferente.

### 9.3. Directorios

Los directorios deberán representar agrupaciones de recursos relacionadas con una responsabilidad técnica o funcional.

Ejemplos:

```text
assets/
css/
js/
pages/
docs/
```

La incorporación de nuevos directorios deberá responder a necesidades reales de organización.

### 9.4. Archivos especiales

Los archivos reconocidos mediante convenciones propias de Git, GitHub u otras herramientas deberán conservar su nomenclatura correspondiente.

Ejemplos:

```text
README.md
LICENSE
CONTRIBUTING.md
CHANGELOG.md
.gitignore
.env.example
```

Estos archivos constituyen excepciones a las convenciones generales cuando su nomenclatura facilite el reconocimiento por parte de herramientas o plataformas.

## 10. Nomenclatura de documentación

Los documentos deberán utilizar nombres descriptivos que permitan identificar claramente su contenido.

Ejemplos:

```text
requisitos-funcionales.md
requisitos-no-funcionales.md
reglas-de-negocio.md
historias-de-usuario.md
manual-usuario.md
manual-tecnico.md
```

Los directorios documentales podrán incorporar prefijos numéricos cuando sea necesario establecer un orden lógico de consulta.

Ejemplo:

```text
01-vision-y-alcance/
02-requisitos/
03-casos-de-uso/
04-historias-de-usuario/
```

La numeración de los directorios no deberá confundirse con la numeración de versiones del sistema.

## 11. Identificadores de elementos documentales

Los elementos de análisis, diseño y validación podrán utilizar identificadores estructurados que faciliten su referencia y trazabilidad.

La estructura general estará compuesta por un prefijo representativo del tipo de elemento y un número identificador.

| Prefijo | Elemento | Ejemplo |
|---|---|---|
| RF | Requisito funcional | RF-01 |
| RNF | Requisito no funcional | RNF-01 |
| RN | Regla de negocio | RN-01 |
| CU | Caso de uso | CU-01 |
| HU | Historia de usuario | HU-01 |
| DCU | Diagrama de casos de uso | DCU-01 |
| CP | Caso de prueba | CP-01 |

Los identificadores deberán mantenerse estables una vez asignados cuando existan referencias hacia ellos desde otros documentos.

Se deberá evitar reutilizar identificadores eliminados para representar elementos diferentes cuando dicha reutilización pueda afectar la trazabilidad histórica.

La incorporación de nuevas categorías documentales podrá requerir la definición de prefijos adicionales.

## 12. Nomenclatura del dominio funcional

Los conceptos utilizados dentro del código fuente deberán mantener una relación comprensible con el vocabulario funcional del Gestor de Inventarios.

Entre los conceptos actuales y aquellos que podrán incorporarse durante su evolución se encuentran:

| Concepto | Significado general |
|---|---|
| Producto | Elemento gestionado dentro del inventario. |
| Usuario | Persona identificada mediante una cuenta del sistema. |
| Cantidad | Número de unidades asociadas a un registro. |
| Stock mínimo | Umbral de existencias establecido para un producto. |
| Movimiento de inventario | Operación que modifica o registra un cambio de existencias. |
| Materia prima | Insumo utilizado en un proceso de producción. |
| Producto terminado | Resultado de un proceso productivo disponible para su gestión. |
| Proveedor | Entidad que suministra productos, materiales o servicios. |
| Orden de producción | Registro que identifica y organiza una operación productiva. |

La definición y utilización de estos conceptos deberán alinearse con los requisitos, reglas de negocio y modelos de información correspondientes.

La inclusión de conceptos futuros no implica que sus funcionalidades se encuentren implementadas ni que formen parte del alcance de la versión actual.

## 13. Incorporación de nuevas tecnologías

La evolución del Gestor de Inventarios podrá requerir convenciones adicionales relacionadas con:

- Lenguajes de programación backend.
- Frameworks y librerías.
- Interfaces de programación de aplicaciones.
- Bases de datos relacionales y no relacionales.
- Entidades y modelos de datos.
- Servicios y componentes distribuidos.
- Infraestructura y entornos de ejecución.
- Pruebas automatizadas.
- Herramientas de integración y despliegue continuo.

Las convenciones deberán definirse considerando las prácticas habituales de cada tecnología, su compatibilidad con la arquitectura y las necesidades del equipo.

No se deberán imponer convenciones propias de un lenguaje a otros componentes cuando estas resulten incompatibles o inadecuadas.

## 14. Compatibilidad y gestión de cambios

Las modificaciones de nomenclatura deberán realizarse considerando las dependencias y referencias existentes.

Antes de cambiar el nombre de un elemento, se deberá evaluar su impacto sobre:

- El código fuente.
- Los estilos.
- Las referencias del DOM.
- La persistencia de datos.
- Las integraciones entre componentes.
- Las pruebas.
- La documentación.
- La compatibilidad con versiones anteriores.

Cuando una modificación afecte contratos de datos, interfaces públicas o información persistida, deberán establecerse los mecanismos de adaptación correspondientes.

Los cambios de nomenclatura no deberán introducirse únicamente por preferencias individuales cuando no representen una mejora técnica justificada.

## 15. Mantenimiento de las convenciones

Las convenciones de nomenclatura deberán mantenerse actualizadas conforme evolucionen los componentes, tecnologías y necesidades del Gestor de Inventarios.

Las nuevas convenciones deberán establecerse de manera coordinada, evitando inconsistencias entre las diferentes áreas del desarrollo.

Su modificación deberá gestionarse mediante el sistema de control de versiones y considerar el impacto sobre las implementaciones existentes.

La finalidad de estas convenciones es favorecer la comprensión, consistencia y mantenibilidad del sistema, respetando las características propias de cada tecnología y evitando restricciones innecesarias.
