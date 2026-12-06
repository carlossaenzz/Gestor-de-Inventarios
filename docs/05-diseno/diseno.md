
# Diseño y arquitectura del sistema — Gestor de Inventarios

## 1. Introducción

La etapa de diseño establece la organización, estructura, comportamiento visual y arquitectura técnica del Gestor de Inventarios.

Su propósito es proporcionar una referencia para la implementación, mantenimiento y evolución del software, considerando los requisitos funcionales, requisitos no funcionales, reglas de negocio, casos de uso e historias de usuario definidos para el producto.

El diseño contempla tanto la arquitectura correspondiente a la versión v1.0.0 como las propuestas de evolución hacia una plataforma de gestión de inventarios y operaciones empresariales, con posibilidad de ofrecerse mediante un modelo SaaS.

Las decisiones de diseño deberán responder a las necesidades reales del producto, procurando mantener un equilibrio entre funcionalidad, calidad, complejidad técnica y recursos disponibles.

Los prototipos, diagramas y propuestas arquitectónicas podrán evolucionar conforme aumente el conocimiento del dominio y se incorporen nuevas funcionalidades.

## 2. Objetivos del diseño

### 2.1. Objetivos funcionales

- Facilitar el acceso a las funcionalidades del sistema.
- Proporcionar una navegación clara y organizada.
- Representar adecuadamente los procesos de inventario.
- Facilitar el registro y consulta de información.
- Reducir errores durante las operaciones.
- Proporcionar retroalimentación al usuario.
- Facilitar la identificación de productos que requieren atención.
- Favorecer la incorporación progresiva de nuevos módulos.

### 2.2. Objetivos técnicos

- Mantener una separación clara de responsabilidades.
- Facilitar la comprensión y mantenimiento del código.
- Favorecer la reutilización de componentes.
- Reducir la duplicación innecesaria de lógica.
- Facilitar la integración de nuevas funcionalidades.
- Mantener la coherencia con los requisitos no funcionales.
- Favorecer la verificabilidad del software.
- Facilitar la evolución hacia una arquitectura cliente-servidor.
- Preparar progresivamente el sistema para necesidades empresariales.
- Evitar introducir complejidad arquitectónica innecesaria.

### 2.3. Objetivos de experiencia de usuario

- Proporcionar interfaces comprensibles.
- Mantener una identidad visual consistente.
- Facilitar el aprendizaje del sistema.
- Reducir la cantidad de interacciones innecesarias.
- Facilitar la prevención y recuperación de errores.
- Mejorar progresivamente la accesibilidad.
- Favorecer la adaptación a diferentes dispositivos.

---

## 3. Arquitectura actual del sistema

### 3.1. Descripción general

La versión v1.0.0 del Gestor de Inventarios utiliza una arquitectura web estática con procesamiento del lado del cliente.

La aplicación se desarrolla mediante HTML, CSS y JavaScript Vanilla.

La lógica de aplicación se ejecuta en el navegador y la información se conserva mediante la API localStorage.

Actualmente no existe un servidor backend, una API REST propia ni una base de datos centralizada.

La aplicación se encuentra preparada para su distribución mediante GitHub Pages.

### 3.2. Representación conceptual

```text
Usuario
   |
   v
Navegador web
   |
   +-- Capa de presentación
   |
   +-- Capa de lógica de aplicación
   |
   +-- Capa de persistencia local
```

Las capas representan una separación lógica de responsabilidades.

No corresponden a servicios independientes ni a niveles físicos de infraestructura.

### 3.3. Capa de presentación

Responsable de la interfaz gráfica y de la interacción del usuario con el sistema.

**Tecnologías y características:**

- HTML5.
- CSS3.
- Metodología BEM.
- Diseño adaptable.
- Iconografía mediante Boxicons.

**Responsabilidades:**

- Representar la estructura de las interfaces.
- Mostrar formularios y componentes visuales.
- Facilitar la navegación.
- Presentar la información del inventario.
- Mostrar mensajes e indicadores.
- Mantener una identidad visual consistente.

**Interfaces principales:**

- Página de inicio.
- Inicio de sesión.
- Registro de usuario.
- Dashboard.

### 3.4. Capa de lógica de aplicación

Responsable del comportamiento del sistema y del procesamiento de información mediante JavaScript Vanilla.

**Responsabilidades:**

- Manipulación del DOM.
- Gestión de eventos.
- Validación de formularios.
- Gestión demostrativa de usuarios y sesiones.
- Operaciones CRUD.
- Control de existencias.
- Identificación de productos con stock bajo.
- Actualización dinámica de interfaces.
- Aplicación de reglas de negocio correspondientes a la versión actual.

La lógica deberá organizarse mediante archivos, funciones y componentes con responsabilidades claramente identificadas.

### 3.5. Capa de persistencia de datos

Responsable del almacenamiento y recuperación de información mediante la API localStorage del navegador.

**Responsabilidades:**

- Almacenamiento de usuarios.
- Almacenamiento de productos.
- Persistencia de la sesión activa.
- Recuperación de registros almacenados.
- Serialización y deserialización de datos mediante JSON.
- Conservación de modificaciones entre recargas de la aplicación.

Los detalles correspondientes a estructuras, propiedades y mecanismos de almacenamiento se documentarán en la especificación del modelo de datos.

Consultar: [Modelo de datos](../06-modelo-datos/modelo-datos.md).

### 3.6. Infraestructura actual

| Elemento | Tecnología | Responsabilidad |
|---|---|---|
| Interfaz | HTML y CSS | Estructura y presentación visual. |
| Lógica de aplicación | JavaScript Vanilla | Comportamiento y procesamiento de información. |
| Persistencia | localStorage | Almacenamiento local. |
| Intercambio y representación de datos | JSON | Serialización de información. |
| Control de versiones | Git | Historial de cambios. |
| Repositorio remoto | GitHub | Almacenamiento del código y documentación. |
| Automatización | GitHub Actions | Validaciones y procesos de publicación configurados. |
| Alojamiento | GitHub Pages | Distribución de archivos estáticos. |

Los procedimientos de configuración, ejecución y publicación se documentarán en el manual técnico.

### 3.7. Limitaciones arquitectónicas actuales

- No existe una base de datos centralizada.
- No existe un servidor backend.
- No existe sincronización de información entre dispositivos.
- La persistencia depende del almacenamiento del navegador.
- La autenticación tiene un propósito demostrativo.
- No existe autorización efectiva del lado del servidor.
- No existe aislamiento empresarial.
- No existe un sistema transaccional de movimientos de inventario.
- No existe infraestructura de respaldo centralizado.
- No existe un sistema empresarial de auditoría.

Estas limitaciones deberán considerarse durante la evolución del producto.

La versión actual no deberá utilizarse para gestionar información sensible ni operaciones empresariales de producción que requieran garantías de seguridad e integridad.

---

## 4. Organización general de componentes

La aplicación mantiene una organización basada en archivos y responsabilidades.

### 4.1. Componentes de presentación

| Archivo | Responsabilidad |
|---|---|
| `index.html` | Página pública de presentación del producto. |
| `pages/login.html` | Interfaz de inicio de sesión. |
| `pages/registro.html` | Interfaz de registro de usuario. |
| `pages/dashboard.html` | Panel principal y gestión del inventario. |

### 4.2. Componentes de estilos

| Archivo | Responsabilidad |
|---|---|
| `css/landing.css` | Estilos de la página de inicio. |
| `css/login.css` | Estilos de inicio de sesión. |
| `css/registro.css` | Estilos del formulario de registro. |
| `css/dashboard.css` | Estilos del dashboard y sus componentes. |

### 4.3. Componentes de lógica

| Archivo | Responsabilidad general |
|---|---|
| `js/storage.js` | Funciones y mecanismos relacionados con almacenamiento. |
| `js/login.js` | Lógica de inicio de sesión. |
| `js/registro.js` | Lógica de registro de usuarios. |
| `js/dashboard.js` | Comportamiento general del dashboard. |
| `js/productos.js` | Lógica asociada con la gestión de productos. |

Las responsabilidades específicas deberán mantenerse coherentes con la implementación disponible.

La estructura podrá reorganizarse conforme aumente la complejidad de la aplicación.

### 4.4. Recursos visuales

El directorio `assets/` almacena los recursos utilizados por las interfaces.

Podrá contener:

- Iconos.
- Imágenes.
- Elementos de identidad visual.
- Recursos gráficos complementarios.

Los recursos deberán organizarse mediante nombres descriptivos y convenciones consistentes.

---

## 5. Diseño de experiencia de usuario e interfaz

El diseño de interfaces deberá considerar dos aspectos complementarios:

### 5.1. Experiencia de usuario (UX)

Responsable de facilitar la interacción y utilización del producto.

Deberá considerar:

- Necesidades de los usuarios.
- Arquitectura de información.
- Flujos de navegación.
- Organización de funcionalidades.
- Facilidad de aprendizaje.
- Prevención de errores.
- Accesibilidad.
- Retroalimentación.
- Eficiencia durante las operaciones.

### 5.2. Interfaz de usuario (UI)

Responsable de la representación visual e interactiva del sistema.

Deberá considerar:

- Identidad visual.
- Paleta de colores.
- Tipografía.
- Iconografía.
- Espaciado.
- Jerarquía visual.
- Distribución de elementos.
- Componentes reutilizables.
- Estados visuales e interactivos.
- Diseño adaptable.

Las decisiones visuales deberán contribuir a una experiencia de utilización clara y consistente.

---

## 6. Identidad visual

### 6.1. Nombre del producto

**Gestor de Inventarios**

El nombre representa el propósito principal de la aplicación y podrá evolucionar conforme se consolide su identidad comercial.

### 6.2. Identidad gráfica

La aplicación utiliza una representación gráfica asociada con productos, almacenamiento e inventarios.

Actualmente se utiliza un icono de cubo como favicon del producto.

### 6.3. Paleta visual de referencia

| Elemento | Valor de referencia | Aplicación |
|---|---|---|
| Color primario | `#2563eb` | Acciones principales y elementos destacados. |
| Bordes | `#e5e7eb` | Separación visual de componentes. |
| Radio de borde | `10px` | Tarjetas y componentes seleccionados. |
| Sombra de referencia | `0 2px 6px rgba(0, 0, 0, 0.05)` | Elevación visual de componentes. |

Estos valores constituyen una referencia inicial del diseño y deberán contrastarse con las hojas de estilo actuales.

La paleta podrá ampliarse mediante colores destinados a:

- Fondos.
- Textos principales.
- Textos secundarios.
- Estados de éxito.
- Advertencias.
- Errores.
- Información.
- Elementos interactivos.

### 6.4. Tipografía

La tipografía deberá favorecer la legibilidad y mantener una jerarquía consistente.

Se deberán considerar diferentes niveles para:

- Títulos principales.
- Subtítulos.
- Etiquetas.
- Texto general.
- Información secundaria.
- Valores numéricos.
- Mensajes de validación.

La selección y configuración tipográfica definitiva deberá documentarse durante la consolidación de la identidad visual.

### 6.5. Iconografía

Actualmente se utiliza Boxicons como biblioteca de iconos.

Los iconos deberán:

- Mantener una apariencia consistente.
- Representar acciones comprensibles.
- Acompañar etiquetas cuando sea necesario.
- Evitar ambigüedades.
- Conservar una relación visual con los componentes correspondientes.

---

## 7. Arquitectura de información y navegación

La arquitectura de información establece la organización de las funcionalidades y contenidos del sistema.

### 7.1. Navegación general

```text
Página de inicio
|
+-- Registrarse
|   |
|   +-- Inicio de sesión
|
+-- Iniciar sesión
    |
    +-- Dashboard
        |
        +-- Resumen
        |
        +-- Alertas
        |
        +-- Productos
        |   |
        |   +-- Registrar producto
        |   +-- Consultar productos
        |   +-- Actualizar producto
        |   +-- Eliminar producto
        |   +-- Buscar productos (pendiente)
        |   +-- Filtrar por categoría (pendiente)
        |
        +-- Cerrar sesión
```

Las secciones de resumen, alertas y productos forman parte de la organización del dashboard actual.

Las funcionalidades de búsqueda y filtrado representan mejoras previstas y no deberán considerarse implementadas hasta su comprobación.

### 7.2. Navegación pública

La página de inicio deberá proporcionar información general y acceso a:

- Inicio de sesión.
- Registro de usuario.
- Información del producto.
- Beneficios y características.

### 7.3. Navegación autenticada

Después del inicio de sesión, el usuario podrá acceder al dashboard y a las funcionalidades disponibles.

La navegación deberá facilitar el acceso a:

- Resumen del inventario.
- Alertas de stock bajo.
- Gestión de productos.
- Información del usuario activo, cuando esté disponible.
- Cierre de sesión.

### 7.4. Navegación futura

Conforme se incorporen nuevos módulos, la navegación podrá ampliarse para incluir:

- Movimientos.
- Proveedores.
- Compras.
- Materias primas.
- Productos terminados.
- Producción.
- Almacenes.
- Lotes y trazabilidad.
- Reportes.
- Usuarios y permisos.
- Configuración empresarial.
- Integraciones.
- Suscripciones.

La estructura definitiva deberá establecerse mediante análisis de experiencia de usuario y prototipos.

---

## 8. Diseño de pantallas principales

### 8.1. Página de inicio

**Archivo:** `index.html`.

**Requisito relacionado:** RF-01.

**Objetivo:**

Presentar el producto y facilitar el acceso a las opciones públicas.

**Componentes principales:**

- Identidad visual.
- Navegación pública.
- Sección principal de presentación (hero).
- Información de beneficios.
- Llamadas a la acción (CTA).
- Acceso al registro.
- Acceso al inicio de sesión.

La página de inicio deberá evolucionar conforme se consolide la propuesta de valor del producto.

### 8.2. Inicio de sesión

**Archivo:** `pages/login.html`.

**Requisito relacionado:** RF-03.

**Objetivo:**

Permitir que un usuario registrado acceda al sistema mediante sus credenciales.

**Componentes principales:**

- Identidad visual.
- Sección informativa.
- Campo de nombre de usuario.
- Campo de contraseña.
- Botón de inicio de sesión.
- Enlace hacia el registro.
- Mensajes de validación.

El diseño utiliza una composición dividida entre contenido informativo y formulario de acceso.

La posibilidad de iniciar sesión mediante correo electrónico y la opción de mostrar u ocultar contraseña deberán comprobarse antes de declararlas disponibles.

En futuras etapas podrán incorporarse recuperación de contraseña y mecanismos adicionales de autenticación.

### 8.3. Registro de usuario

**Archivo:** `pages/registro.html`.

**Requisito relacionado:** RF-02.

**Objetivo:**

Permitir la creación de una cuenta para acceder a las funcionalidades del sistema.

**Componentes principales:**

- Identidad visual.
- Sección informativa.
- Campo de nombre.
- Campo de correo electrónico.
- Campo de nombre de usuario.
- Campo de contraseña.
- Confirmación de contraseña.
- Botón de registro.
- Enlace hacia el inicio de sesión.
- Mensajes de validación.

La interfaz deberá mantener coherencia visual con la pantalla de inicio de sesión.

### 8.4. Dashboard

**Archivo:** `pages/dashboard.html`.

**Requisito relacionado:** RF-05.

**Objetivo:**

Proporcionar acceso centralizado a las funcionalidades principales del inventario.

**Estructura general:**

- Menú lateral.
- Identidad del producto.
- Área de información del usuario.
- Navegación entre secciones.
- Encabezado principal.
- Barra de herramientas.
- Sección de resumen.
- Sección de alertas.
- Catálogo de productos.
- Opción de cierre de sesión.

La distribución deberá facilitar la consulta de información y la ejecución de operaciones frecuentes.

### 8.5. Sección de resumen

**Requisito relacionado:** RF-06.

**Estado:** Pendiente de consolidación funcional.

**Objetivo:**

Proporcionar una visión general del inventario mediante indicadores.

**Indicadores previstos:**

- Número total de productos.
- Cantidades registradas según las unidades aplicables.
- Número de productos con stock bajo.
- Valor estimado del inventario según el criterio aprobado.

Las tarjetas deberán actualizarse cuando se realicen operaciones que afecten sus resultados.

Los indicadores y sus fórmulas definitivas deberán validarse antes de su implementación.

### 8.6. Gestión de productos

**Requisitos relacionados:** RF-10 a RF-17.

**Objetivo:**

Facilitar el registro, consulta, actualización y eliminación de productos.

**Componentes principales:**

- Botón de registro.
- Tabla de productos.
- Código.
- Nombre.
- Categoría.
- Precio.
- Cantidad.
- Stock mínimo.
- Acciones de edición y eliminación.
- Campo de búsqueda.
- Opciones de filtrado previstas.

La búsqueda y el filtrado deberán incorporarse progresivamente.

### 8.7. Formulario de producto

**Requisitos relacionados:** RF-10, RF-12.

**Objetivo:**

Permitir el registro y actualización de productos.

**Campos definidos:**

- Código.
- Nombre.
- Categoría.
- Precio.
- Cantidad.
- Stock mínimo.

El diseño deberá favorecer la reutilización del formulario para las operaciones de registro y edición cuando resulte conveniente.

Los mensajes deberán indicar claramente los errores de validación.

### 8.8. Alertas de stock bajo

**Requisito relacionado:** RF-07.

**Reglas relacionadas:** RN-21, RN-22.

**Objetivo:**

Facilitar la identificación de productos cuyas existencias sean iguales o inferiores al stock mínimo establecido.

La sección deberá:

- Mostrar los productos detectados.
- Presentar información relevante para su identificación.
- Utilizar indicadores visuales comprensibles.
- Actualizarse cuando cambien las existencias correspondientes.
- Mostrar un estado adecuado cuando no existan alertas.

La consulta de alertas no deberá modificar los datos del inventario.

### 8.9. Información del usuario activo

**Requisitos relacionados:** RF-08, RF-176.

**Estado:** Pendiente.

La interfaz podrá mostrar:

- Nombre o nombre de usuario.
- Información de la sesión activa.
- Fecha y hora, cuando se incorpore esta funcionalidad.

En futuras etapas podrán incorporarse opciones de perfil, preferencias y configuración.

---

## 9. Flujos de interacción

Los flujos representan las principales secuencias de interacción entre los usuarios y la aplicación.

### 9.1. Flujo de acceso

```text
Página de inicio
       |
       v
Inicio de sesión
       |
       v
Validación de credenciales
       |
       +-- Incorrectas --> Mostrar error
       |                         |
       |                         v
       |                  Inicio de sesión
       |
       +-- Correctas ----> Crear sesión
                                 |
                                 v
                             Dashboard
```

### 9.2. Flujo de registro

```text
Página de inicio
       |
       v
Formulario de registro
       |
       v
Validación de datos
       |
       +-- Inválidos --> Mostrar errores
       |                       |
       |                       v
       |               Corregir formulario
       |
       +-- Válidos ----> Registrar cuenta
                                |
                                v
                        Inicio de sesión
```

### 9.3. Flujo de gestión de productos

```text
Dashboard
    |
    v
Sección de productos
    |
    +-- Consultar
    |
    +-- Registrar
    |
    +-- Actualizar
    |
    +-- Eliminar
    |
    +-- Buscar (pendiente)
    |
    +-- Filtrar (pendiente)
```

Las operaciones de registro y actualización deberán validar los datos antes de modificar el almacenamiento.

La eliminación deberá solicitar confirmación.

Las operaciones que modifiquen productos deberán actualizar las secciones afectadas del dashboard.

### 9.4. Flujo de cierre de sesión

```text
Dashboard
    |
    v
Cerrar sesión
    |
    v
Eliminar sesión activa
    |
    v
Inicio de sesión
```

Los escenarios detallados, condiciones y excepciones se encuentran documentados en la especificación de casos de uso.

Consultar: [Casos de uso](../03-casos-de-uso/casos-de-uso.md).

---

## 10. Principios de diseño de interfaces

### 10.1. Claridad

Las funcionalidades y acciones disponibles deberán ser fáciles de comprender.

### 10.2. Consistencia

Los botones, formularios, colores, tipografía, iconos y elementos de navegación deberán conservar una apariencia y comportamiento coherentes.

### 10.3. Simplicidad

La interfaz deberá evitar elementos innecesarios que dificulten la utilización del sistema.

### 10.4. Jerarquía visual

La distribución deberá facilitar la identificación de información principal, acciones relevantes y contenidos secundarios.

### 10.5. Retroalimentación

El sistema deberá informar al usuario cuando una operación:

- Se realiza correctamente.
- Produce un error.
- Requiere confirmación.
- Necesita información adicional.
- Se encuentra en procesamiento.
- No dispone de resultados.

### 10.6. Prevención de errores

Las interfaces deberán facilitar el ingreso de información válida y reducir operaciones accidentales.

### 10.7. Accesibilidad

El diseño deberá incorporar progresivamente:

- HTML semántico.
- Etiquetas asociadas a formularios.
- Navegación mediante teclado.
- Indicadores visibles de foco.
- Contraste adecuado.
- Textos alternativos cuando correspondan.
- Atributos ARIA cuando resulten necesarios.

La accesibilidad deberá evaluarse conforme a los requisitos no funcionales aplicables.

### 10.8. Diseño adaptable

La interfaz deberá conservar una distribución funcional y legible en los tamaños de pantalla definidos.

### 10.9. Consistencia empresarial

Las interfaces deberán utilizar términos coherentes con los procesos y conceptos del dominio del negocio.

### 10.10. Divulgación progresiva

Las interfaces deberán presentar inicialmente la información necesaria para la operación, permitiendo acceder a opciones adicionales cuando corresponda.

Este principio será especialmente relevante cuando se incorporen módulos empresariales de mayor complejidad.

---

## 11. Componentes de interfaz

Los componentes deberán mantener una apariencia y comportamiento consistentes.

| Componente | Responsabilidad |
|---|---|
| Barra de navegación | Facilitar el acceso a secciones públicas. |
| Menú lateral | Organizar las funcionalidades del dashboard. |
| Encabezado | Identificar la sección o pantalla actual. |
| Botones | Ejecutar acciones. |
| Campos de formulario | Permitir el ingreso de información. |
| Tarjetas | Representar indicadores o información resumida. |
| Tablas | Mostrar registros estructurados. |
| Buscador | Facilitar la localización de información. |
| Filtros | Restringir los resultados de una consulta. |
| Mensajes | Comunicar resultados y errores. |
| Ventanas de confirmación | Prevenir operaciones accidentales. |
| Indicadores de estado | Representar condiciones de productos y operaciones. |
| Etiquetas | Clasificar o identificar información. |
| Estados vacíos | Informar que no existen registros o resultados. |

La inclusión de un componente en este catálogo no implica que se encuentre implementado como componente reutilizable independiente.

### 11.1. Estados de componentes interactivos

Los componentes deberán considerar los estados aplicables según su naturaleza.

| Estado | Descripción |
|---|---|
| Default | Estado normal del componente. |
| Hover | Estado al situar el puntero sobre el elemento. |
| Focus | Estado cuando el elemento recibe el foco. |
| Active | Estado durante su activación o interacción. |
| Disabled | Estado cuando la acción no se encuentra disponible. |
| Loading | Estado durante el procesamiento de una operación. |
| Selected | Estado de selección, cuando corresponda. |

No todos los componentes requieren necesariamente todos los estados.

### 11.2. Estados de formularios

Los formularios podrán representar:

- Campo vacío.
- Campo completado.
- Campo válido.
- Campo inválido.
- Campo deshabilitado.
- Campo con foco.
- Operación en procesamiento.
- Operación completada.
- Operación rechazada.

### 11.3. Estados de visualización de datos

Las interfaces que presenten información deberán considerar:

- Datos disponibles.
- Inventario vacío.
- Consulta sin resultados.
- Información en procesamiento.
- Error de recuperación.
- Información actualizada.

Estos estados deberán incorporarse según las necesidades de la arquitectura correspondiente.

---

## 12. Sistema de diseño

Conforme aumente la cantidad de interfaces, podrá desarrollarse un sistema de diseño (Design System) que centralice las decisiones visuales y los componentes reutilizables.

Su propósito será mantener una experiencia consistente y facilitar el desarrollo de nuevas funcionalidades.

### 12.1. Fundamentos visuales

- Paleta de colores.
- Tipografía.
- Espaciado.
- Iconografía.
- Bordes.
- Sombras.
- Elevación.
- Jerarquía visual.
- Distribución de componentes.

### 12.2. Design Tokens

Los valores visuales reutilizables podrán documentarse mediante tokens de diseño.

En CSS podrán representarse mediante propiedades personalizadas.

Ejemplo conceptual:

```css
:root {
    --color-primary: #2563eb;
    --color-border: #e5e7eb;
    --radius-md: 10px;
    --shadow-sm: 0 2px 6px rgba(0, 0, 0, 0.05);
}
```

Esta representación constituye una propuesta de organización y no implica que los tokens se encuentren implementados actualmente.

### 12.3. Biblioteca de componentes

Podrá incorporar:

- Botones.
- Formularios.
- Tarjetas.
- Tablas.
- Menús.
- Modales.
- Alertas.
- Indicadores.
- Etiquetas.
- Componentes de navegación.

### 12.4. Evolución del sistema de diseño

El sistema de diseño deberá desarrollarse progresivamente conforme existan necesidades reales de reutilización y consistencia.

No será necesario crear una biblioteca completa de componentes antes de consolidar las funcionalidades actuales.

---

## 13. Diseño adaptable

La aplicación estará orientada inicialmente a computadores de escritorio.

La adaptación a pantallas de menor tamaño deberá incorporarse progresivamente.

Se deberán considerar:

- Distribución de formularios.
- Organización de tablas.
- Comportamiento del menú lateral.
- Tamaño de botones.
- Legibilidad.
- Espaciado.
- Navegación mediante pantallas táctiles.
- Desplazamiento de contenido.
- Comportamiento de ventanas de confirmación.
- Visualización de indicadores.

Los tamaños de pantalla y puntos de interrupción deberán establecerse según las necesidades reales de los componentes.

La compatibilidad y adaptación deberán comprobarse mediante pruebas.

---

## 14. Prototipos y recursos de diseño

Los prototipos permiten explorar, evaluar y comunicar propuestas de interfaz antes de incorporarlas a la aplicación.

### 14.1. Niveles de representación

| Elemento | Propósito |
|---|---|
| Sketch | Explorar ideas visuales iniciales. |
| Wireframe | Definir estructura y distribución de elementos. |
| Mockup | Representar la apariencia visual de una interfaz. |
| Prototipo interactivo | Simular interacciones y flujos de navegación. |
| Interfaz implementada | Representar la funcionalidad desarrollada mediante código. |

### 14.2. Herramientas de diseño

Podrán utilizarse:

- Figma.
- Excalidraw.
- Draw.io.
- Herramientas de prototipado.
- Herramientas de generación de propuestas visuales.

Los diseños generados deberán revisarse y adaptarse a las necesidades del producto.

### 14.3. Recursos existentes

El proyecto conserva propuestas visuales relacionadas con:

- Diseño del dashboard.
- Gestión de productos.
- Distribución de interfaces.
- Página de inicio, inicio de sesión y registro.

El catálogo incluye seis mockups conceptuales en PNG. Actualmente no se incluye un wireframe independiente. El diagrama DN-01, ubicado en `diagramas/`, representa la navegación general.

Los recursos existentes constituyen referencias y antecedentes del proceso de diseño.

No todos representan la interfaz actual ni diseños aprobados.

### 14.4. Organización de prototipos

Los archivos se almacenarán dentro de:

`docs/05-diseno/prototipos/`

Se recomienda conservar los archivos originales editables cuando estén disponibles y sus correspondientes representaciones visuales.

Los prototipos podrán clasificarse según su estado:

- Exploración.
- Propuesto.
- En revisión.
- Aprobado.
- Implementado.
- Sustituido.
- Descartado.

Consultar: [Catálogo de prototipos y referencias visuales](./prototipos/README.md).

### 14.5. Mantenimiento de prototipos

Los prototipos deberán:

- Utilizar nombres descriptivos.
- Identificar la pantalla o módulo representado.
- Mantener referencias a los requisitos correspondientes.
- Diferenciar propuestas de diseños aprobados.
- Conservar antecedentes relevantes.
- Evitar confusiones entre versiones.

---

## 15. Diagramas de diseño y arquitectura

Los diagramas permitirán representar visualmente diferentes aspectos de la organización y funcionamiento del software.

### 15.1. Diagramas previstos

| Tipo de diagrama | Propósito |
|---|---|
| Navegación | Representar relaciones entre pantallas y secciones. |
| Arquitectura lógica | Representar capas y responsabilidades del sistema. |
| Actividades UML | Representar flujos, decisiones y operaciones. |
| Secuencia UML | Representar interacciones entre componentes. |
| Componentes UML | Representar componentes y dependencias. |
| Clases UML | Representar estructuras y relaciones entre clases cuando sean necesarias. |
| Despliegue UML | Representar la distribución del software en infraestructura. |
| C4 | Representar la arquitectura mediante diferentes niveles de abstracción. |
| BPMN | Representar procesos empresariales. |

Los diagramas entidad-relación se mantendrán principalmente dentro de la documentación del modelo de datos.

Los diagramas de casos de uso se mantendrán dentro de su sección correspondiente.

### 15.2. Organización de diagramas

Los diagramas se almacenarán dentro de:

`docs/05-diseno/diagramas/`

Podrán utilizarse subdirectorios conforme aumente la cantidad de archivos.

Se recomienda utilizar formatos editables y representaciones SVG cuando resulte posible.


### 15.3. Diagramas actuales

Los siguientes diagramas describen la navegación y la arquitectura lógica de la versión actual y sus mejoras previstas. Algunos comportamientos todavía están incompletos: DN-01 muestra la redirección prevista al login, pero la ruta sin sesión es incorrecta. DA-01 incluye alertas, aunque solo la tabla identifica stock bajo; el panel de alertas sigue pendiente.

#### DN-01 — Navegación general

![Diagrama de navegación](./diagramas/DN-01-navegacion.svg)

#### DA-01 — Arquitectura lógica actual

![Arquitectura lógica actual](./diagramas/DA-01-arquitectura-actual.svg)

### 15.4. Diagramas de arquitectura propuesta

Los siguientes diagramas representan propuestas conceptuales para la evolución técnica y empresarial del producto.

No constituyen arquitecturas implementadas ni decisiones tecnológicas definitivas.

#### DA-02 — Arquitectura cliente-servidor

![Arquitectura cliente-servidor](./diagramas/DA-02-cliente-servidor.svg)

#### DA-03 — Arquitectura modular empresarial

![Arquitectura modular empresarial](./diagramas/DA-03-arquitectura-modular.svg)

### 15.5. Diagramas para futuras etapas

Los diagramas de actividades, secuencia, componentes, clases, despliegue y procesos empresariales se elaborarán progresivamente conforme se incorporen las funcionalidades correspondientes.

No será necesario elaborar anticipadamente todos los diagramas de los futuros módulos.

Consultar: [Catálogo de diagramas](./diagramas/README.md).


---

## 16. Evolución arquitectónica propuesta

La evolución del Gestor de Inventarios deberá realizarse de manera incremental.

Las propuestas arquitectónicas de esta sección no representan decisiones definitivas de implementación.

### 16.1. Consolidación de la arquitectura actual

Antes de incorporar una infraestructura backend, se deberá evaluar la consolidación de:

- Organización del frontend.
- Consistencia visual.
- Indicadores del dashboard.
- Búsqueda y filtrado.
- Información del usuario activo.
- Navegación.
- Validaciones.
- Accesibilidad.
- Pruebas.
- Documentación técnica.

### 16.2. Arquitectura cliente-servidor

En futuras etapas podrá incorporarse una arquitectura que separe el frontend, el backend y la persistencia centralizada.

```text
Usuario
   |
   v
Frontend
   |
   | HTTPS / API REST
   |
   v
Backend
   |
   v
Base de datos
```

Esta arquitectura deberá facilitar:

- Persistencia centralizada.
- Autenticación segura.
- Autorización.
- Validación del lado del servidor.
- Aplicación de reglas de negocio.
- Gestión de operaciones simultáneas.
- Integridad transaccional.
- Integración con otros sistemas.
- Acceso desde diferentes dispositivos.
- Evolución hacia servicios empresariales.

### 16.3. Responsabilidades del frontend

- Presentar las interfaces.
- Gestionar la interacción del usuario.
- Realizar validaciones iniciales.
- Consumir los servicios de la API.
- Gestionar estados visuales.
- Mostrar mensajes y resultados.
- Facilitar la navegación.
- Mantener una experiencia consistente.

### 16.4. Responsabilidades del backend

- Recibir solicitudes del frontend.
- Validar los datos recibidos.
- Autenticar usuarios.
- Verificar permisos.
- Aplicar reglas de negocio.
- Gestionar operaciones empresariales.
- Coordinar la persistencia.
- Gestionar errores.
- Exponer servicios documentados.
- Registrar eventos relevantes.

### 16.5. Responsabilidades de la base de datos

- Conservar información de manera persistente.
- Mantener relaciones entre entidades.
- Aplicar restricciones de integridad.
- Gestionar operaciones transaccionales.
- Facilitar consultas.
- Conservar información histórica.
- Proporcionar mecanismos de respaldo y recuperación.

---

## 17. Organización modular futura

La arquitectura podrá evolucionar inicialmente hacia un monolito modular.

Un monolito modular permite mantener una aplicación desplegable como una unidad, organizando internamente sus funcionalidades mediante módulos con responsabilidades diferenciadas.

### 17.1. Módulos funcionales previstos

| Módulo | Responsabilidad |
|---|---|
| Autenticación | Gestión de acceso y sesiones. |
| Usuarios y permisos | Administración de usuarios y autorización. |
| Inventarios | Gestión del catálogo y existencias. |
| Movimientos | Entradas, salidas, ajustes e historial. |
| Proveedores | Administración de fuentes de suministro. |
| Compras | Solicitudes, órdenes y recepciones. |
| Materias primas | Control de materiales e insumos. |
| Productos terminados | Gestión de productos obtenidos. |
| Producción | Fórmulas, órdenes, consumos y resultados. |
| Almacenes | Ubicaciones y distribución de existencias. |
| Lotes | Identificación, vencimientos y trazabilidad. |
| Costos y precios | Gestión y valoración de información económica. |
| Reportes | Consulta y análisis de información. |
| Notificaciones | Gestión de alertas y avisos. |
| Auditoría | Registro de operaciones relevantes. |
| Integraciones | Comunicación con sistemas externos. |
| Multiempresa | Gestión del contexto organizacional. |
| Suscripciones | Gestión de condiciones comerciales. |
| Soporte | Atención y asistencia a usuarios. |
| Administración de plataforma | Supervisión general del servicio. |

La división definitiva de los módulos deberá establecerse durante el análisis arquitectónico.

Algunas capacidades podrán pertenecer a un mismo módulo o separarse según su complejidad.

### 17.2. Principios de modularidad

- Separación de responsabilidades.
- Alta cohesión.
- Bajo acoplamiento.
- Dependencias explícitas.
- Interfaces definidas.
- Reutilización justificada.
- Integridad de datos.
- Verificabilidad.
- Evolución independiente de responsabilidades.

### 17.3. Evaluación de arquitecturas alternativas

Podrán estudiarse alternativas como:

- Arquitectura por capas.
- Monolito modular.
- Arquitectura hexagonal.
- Clean Architecture.
- Domain-Driven Design.
- Arquitecturas orientadas a eventos.
- Microservicios.

La selección deberá responder a necesidades concretas del producto.

No se incorporarán arquitecturas distribuidas únicamente por popularidad o por anticipar necesidades de escala todavía no comprobadas.

---

## 18. Organización conceptual del backend

Una futura implementación backend podrá considerar las siguientes responsabilidades:

| Componente | Responsabilidad |
|---|---|
| Rutas | Definir los puntos de acceso de la API. |
| Controladores | Gestionar solicitudes y respuestas. |
| Servicios de aplicación | Coordinar operaciones y casos de uso. |
| Componentes del dominio | Representar comportamientos y reglas de negocio. |
| Repositorios | Abstraer operaciones de acceso a datos cuando sea necesario. |
| Modelos | Representar las estructuras de información. |
| Middleware | Gestionar comportamientos transversales. |
| Validadores | Comprobar la información recibida. |
| Configuración | Administrar parámetros del entorno. |

Flujo conceptual:

```text
Solicitud HTTP
      |
      v
Ruta
      |
      v
Middleware y validaciones
      |
      v
Controlador
      |
      v
Servicio de aplicación
      |
      +-- Reglas de negocio
      |
      v
Acceso a datos
      |
      v
Base de datos
```

Esta estructura representa una referencia inicial.

La organización definitiva deberá adaptarse a la tecnología seleccionada y a la complejidad real de los módulos.

---

## 19. Diseño para gestión multiempresa

La evolución hacia una plataforma SaaS podrá requerir una arquitectura multiempresa o multi-tenant.

Su propósito será permitir que diferentes organizaciones utilicen el servicio manteniendo el aislamiento de su información y operaciones.

### 19.1. Consideraciones arquitectónicas

- Identificación de organizaciones.
- Asociación de usuarios con organizaciones.
- Contexto empresarial activo.
- Roles y permisos por organización.
- Aislamiento de datos.
- Separación de archivos y recursos.
- Configuraciones empresariales.
- Auditoría.
- Límites comerciales.
- Exportación y conservación de información.

### 19.2. Estrategias de aislamiento

Podrán evaluarse alternativas como:

- Base de datos compartida con identificación empresarial.
- Esquemas independientes.
- Bases de datos independientes por organización.
- Modelos híbridos.

Cada alternativa deberá analizarse considerando:

- Seguridad.
- Complejidad.
- Costos.
- Mantenimiento.
- Escalabilidad.
- Recuperación.
- Necesidades empresariales.

### 19.3. Consideraciones de evolución

El contexto empresarial deberá evaluarse desde las primeras etapas del diseño backend para evitar modificaciones estructurales innecesarias.

La incorporación de multiempresa no requiere implementar simultáneamente planes, suscripciones y mecanismos de facturación.

---

## 20. Seguridad e integridad arquitectónica

La arquitectura futura deberá considerar progresivamente los requisitos de seguridad e integridad definidos para el producto.

### 20.1. Seguridad

- Autenticación del lado del servidor.
- Protección de credenciales.
- Gestión segura de sesiones.
- Autorización.
- Control de acceso basado en roles.
- Protección de comunicaciones.
- Validación de solicitudes.
- Gestión de secretos.
- Protección de datos empresariales.
- Prevención de accesos entre organizaciones no autorizadas.

### 20.2. Integridad de información

- Restricciones de unicidad.
- Validación de relaciones.
- Consistencia transaccional.
- Control de operaciones concurrentes.
- Prevención de duplicados.
- Conservación de registros históricos.
- Precisión de cantidades y valores monetarios.
- Respaldo y recuperación.

### 20.3. Observabilidad

La arquitectura podrá incorporar:

- Registros de aplicación.
- Métricas de rendimiento.
- Monitoreo de servicios.
- Seguimiento de errores.
- Alertas operativas.
- Trazabilidad de solicitudes.

Los mecanismos definitivos deberán establecerse conforme evolucionen los requisitos no funcionales y la infraestructura.

---

## 21. Evaluación tecnológica

Las tecnologías deberán seleccionarse según las necesidades funcionales, requisitos de calidad, experiencia de desarrollo y recursos disponibles.

### 21.1. Tecnologías actuales

| Área | Tecnología |
|---|---|
| Frontend | HTML, CSS y JavaScript Vanilla. |
| Metodología CSS | BEM. |
| Iconografía | Boxicons. |
| Persistencia | localStorage. |
| Control de versiones | Git y GitHub. |
| Automatización | GitHub Actions. |
| Alojamiento | GitHub Pages. |

### 21.2. Tecnologías candidatas para futuras etapas

| Área | Alternativas por evaluar |
|---|---|
| Frontend | JavaScript modular, TypeScript y frameworks cuando se justifiquen. |
| Backend | Node.js y Express; otras alternativas según el análisis técnico. |
| Base de datos | PostgreSQL, MongoDB u otras tecnologías según el modelo de datos. |
| API | REST y JSON. |
| Documentación de API | OpenAPI. |
| Pruebas de API | Postman y curl. |
| Pruebas de software | Herramientas compatibles con las tecnologías seleccionadas. |
| Contenedores | Docker. |
| Automatización | GitHub Actions. |
| Infraestructura | Servicios de alojamiento y plataformas cloud por determinar. |
| Diseño | Figma, Excalidraw y Draw.io. |
| Gestión de proyectos | Trello o GitHub Projects. |

La incorporación de una tecnología deberá justificarse mediante una necesidad concreta.

La selección definitiva deberá documentarse antes de establecer dependencias arquitectónicas relevantes.

---

## 22. Decisiones arquitectónicas

Las decisiones técnicas que produzcan un impacto significativo podrán documentarse mediante registros de decisiones arquitectónicas (Architecture Decision Records o ADR).

Los ADR permitirán conservar el contexto, las alternativas evaluadas y las consecuencias de cada decisión.

### 22.1. Decisiones que podrán documentarse

- Selección del lenguaje y framework backend.
- Selección de la base de datos.
- Organización de módulos.
- Estrategia de autenticación.
- Estrategia de autorización.
- Modelo de aislamiento multiempresa.
- Gestión de movimientos de inventario.
- Estrategia de pruebas.
- Selección de infraestructura.
- Estrategia de despliegue.

### 22.2. Identificación

Se utilizará el prefijo ADR seguido de un identificador numérico.

Ejemplo:

`ADR-001-seleccion-base-de-datos.md`

### 22.3. Plantilla de decisión arquitectónica

#### ADR-XXX — Título de la decisión

**Estado:** Propuesta.

**Fecha:** Por definir.

**Contexto:**

Descripción del problema o necesidad que origina la decisión.

**Requisitos relacionados:**

Identificación de los requisitos que deberán satisfacerse.

**Alternativas consideradas:**

Soluciones técnicas evaluadas.

**Decisión:**

Alternativa seleccionada y alcance correspondiente.

**Justificación:**

Razones técnicas y funcionales que respaldan la decisión.

**Consecuencias:**

Beneficios, limitaciones, riesgos y compromisos derivados de la decisión.

**Referencias:**

Documentación técnica, requisitos y recursos relacionados.

### 22.4. Mantenimiento

Las decisiones deberán conservar su historial.

Cuando una decisión sea sustituida, se deberá registrar su nuevo estado y la referencia a la decisión correspondiente.

---

## 23. Estrategia de evolución documental

Conforme aumente la complejidad del producto, el diseño podrá organizarse mediante documentos especializados.

El documento general conservará la visión arquitectónica, los principios de diseño y las referencias principales.

La estructura podrá evolucionar hacia:

```text
05-diseno/
├── diseno.md
│
├── diagramas/
│   ├── navegacion/
│   ├── arquitectura/
│   ├── actividades/
│   ├── secuencia/
│   ├── componentes/
│   ├── despliegue/
│   └── procesos/
│
├── prototipos/
│   ├── wireframes/
│   ├── mockups/
│   └── interfaces/
│
├── arquitectura/
│   ├── arquitectura-general.md
│   ├── arquitectura-frontend.md
│   ├── arquitectura-backend.md
│   └── arquitectura-multiempresa.md
│
├── sistema-diseno/
│   ├── identidad-visual.md
│   ├── design-tokens.md
│   ├── componentes.md
│   └── accesibilidad.md
│
└── decisiones/
    └── ADR-XXX-nombre-decision.md
```

Esta estructura constituye una propuesta de evolución documental.

Los archivos y subdirectorios se crearán progresivamente cuando existan necesidades reales de especificación.

Se deberá evitar duplicar información entre documentos.

---

## 24. Decisiones pendientes

Las siguientes decisiones deberán evaluarse conforme avance el desarrollo.

### Diseño de interfaces

- Consolidación de la identidad visual.
- Selección tipográfica definitiva.
- Organización de componentes reutilizables.
- Indicadores definitivos del dashboard.
- Comportamiento de la búsqueda y filtros.
- Adaptación a dispositivos móviles.
- Accesibilidad.
- Diseño de nuevos módulos.

### Arquitectura

- Selección definitiva del backend.
- Selección de la base de datos.
- Organización de los módulos.
- Modelo de autenticación.
- Modelo de autorización.
- Estrategia de persistencia.
- Estrategia de migración de información.
- Modelo de aislamiento multiempresa.
- Estrategia de integración.
- Selección de infraestructura.
- Estrategia de pruebas y despliegue.

Las decisiones deberán justificarse mediante requisitos, necesidades empresariales y criterios técnicos.

---

## 25. Mantenimiento y evolución del diseño

La documentación de diseño deberá mantenerse actualizada conforme evolucionen las funcionalidades y la arquitectura.

Durante su gestión deberán respetarse los siguientes principios:

- Mantener coherencia con los requisitos.
- Respetar las reglas de negocio.
- Diferenciar arquitectura actual y propuesta.
- Actualizar los diagramas relevantes.
- Conservar antecedentes de diseño.
- Documentar decisiones significativas.
- Evaluar el impacto de los cambios.
- Mantener una separación clara de responsabilidades.
- Evitar complejidad innecesaria.
- Favorecer la seguridad e integridad.
- Mantener la consistencia visual.
- Considerar los resultados de pruebas.
- Versionar la documentación junto con el código.

La arquitectura y el diseño deberán evolucionar de manera iterativa e incremental.

---

## 26. Estado general del diseño

**Versión funcional de referencia:** v1.0.0.

**Arquitectura actual:** Aplicación web estática con procesamiento del lado del cliente y persistencia mediante localStorage.

**Estado de interfaces:** Implementación inicial con mejoras pendientes.

**Estado de arquitectura futura:** Propuesta en evaluación.

El Gestor de Inventarios dispone de una primera versión funcional que establece la base para su evolución.

Los prototipos existentes representan antecedentes y propuestas visuales.

La arquitectura cliente-servidor, la persistencia centralizada y los módulos empresariales deberán desarrollarse conforme a la planificación establecida en el roadmap.

---

## 27. Documentos relacionados

- [Visión y alcance](../01-vision-alcance/vision-y-alcance.md)
- [Ingeniería de requisitos](../02-requisitos/README.md)
- [Requisitos funcionales](../02-requisitos/requisitos-funcionales.md)
- [Requisitos no funcionales](../02-requisitos/requisitos-no-funcionales.md)
- [Reglas de negocio](../02-requisitos/reglas-de-negocio.md)
- [Casos de uso](../03-casos-de-uso/casos-de-uso.md)
- [Diagramas UML de casos de uso](../03-casos-de-uso/diagramas-uml/README.md)
- [Historias de usuario](../04-historias-de-usuario/historias-de-usuario.md)
- [Modelo de datos](../06-modelo-datos/modelo-datos.md)
- [Plan de pruebas](../07-pruebas/plan-pruebas.md)
- [Manual técnico](../08-manuales/manual-tecnico.md)

---

**Gestor de Inventarios — Diseño y arquitectura del sistema**
