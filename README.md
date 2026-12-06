# 📦 Gestor de Inventarios

Aplicación web para la gestión y el control de inventarios, desarrollada con **HTML, CSS y JavaScript Vanilla**.

El sistema permite administrar productos, consultar existencias, identificar niveles bajos de stock y centralizar la información del inventario mediante una interfaz sencilla y funcional.

Está orientado a evolucionar progresivamente hacia una solución de gestión empresarial para pequeñas y medianas empresas (pymes).

El proyecto nació como una iniciativa de aprendizaje y desarrollo de software, con una visión de crecimiento hacia una arquitectura escalable, incorporando nuevas funcionalidades y tecnologías conforme evolucione el sistema.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white)

![Versión](https://img.shields.io/badge/Versión-v1.0.0-2563eb?style=flat-square)
![Estado](https://img.shields.io/badge/Estado-Desarrollo_activo-238636?style=flat-square)
[![Integración continua](https://github.com/carlossaenzz/Gestor-de-Inventarios/actions/workflows/ci.yml/badge.svg)](https://github.com/carlossaenzz/Gestor-de-Inventarios/actions/workflows/ci.yml)
[![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-green?style=flat-square)](./LICENSE)

**[🚀 Demo en vivo](https://carlossaenzz.github.io/Gestor-de-Inventarios/)** | **[💻 Repositorio de código fuente](https://github.com/carlossaenzz/Gestor-de-Inventarios)** | **[📚 Documentación](./docs/README.md)**

---

## 🚀 Estado del proyecto

**Versión actual:** v1.0.0

**Estado:** Funcional.

La versión v1.0.0 establece la primera base funcional del Gestor de Inventarios, incorporando autenticación demostrativa, gestión de productos, operaciones CRUD, panel de administración y persistencia de datos en el navegador.

El proyecto utiliza versionado semántico (SemVer) para organizar sus futuras actualizaciones, correcciones y nuevas funcionalidades de manera estructurada.

---

## 🎯 Objetivo y alcance del proyecto

### Objetivo general

Desarrollar una aplicación web que facilite la gestión y el control de inventarios, permitiendo a pequeñas y medianas empresas organizar la información de sus productos, consultar existencias e identificar niveles bajos de stock, contribuyendo a mejorar el control operativo y la toma de decisiones.

### Alcance actual

La versión v1.0.0 contempla la gestión básica de inventarios mediante el registro, consulta, actualización y eliminación de productos, la administración de usuarios, la visualización de información en un panel de control y la persistencia de datos en el navegador.

El alcance del sistema se ampliará progresivamente conforme se incorporen nuevas funcionalidades y tecnologías.

---

## ⚙️ Funcionalidades

El Gestor de Inventarios está organizado en diferentes módulos funcionales que permiten gestionar el acceso al sistema, administrar productos y consultar información relacionada con las existencias del inventario.

### 🌐 Página de inicio (Landing Page)

- Presentación del producto.
- Descripción de sus principales beneficios.
- Acceso al inicio de sesión.
- Acceso al registro de usuarios.

### 👤 Autenticación y gestión de sesiones

- Registro de usuarios.
- Validación de datos.
- Validación de usuarios duplicados.
- Inicio de sesión.
- Gestión de sesión mediante `localStorage`.
- Control de acceso a páginas privadas del lado del cliente.
- Cierre de sesión.

### 📦 Gestión de productos

El módulo de inventario está diseñado alrededor de las operaciones CRUD:

- **Crear:** registrar nuevos productos.
- **Leer:** consultar y visualizar productos registrados.
- **Actualizar:** modificar la información de un producto.
- **Eliminar:** retirar productos del inventario.

### 📊 Panel de administración (Dashboard)

El panel de administración centraliza la información y las herramientas necesarias para la gestión del inventario.

Actualmente incluye:

- Navegación lateral entre las secciones del sistema.
- Listado de productos registrados.
- Registro de nuevos productos.
- Edición de productos.
- Eliminación de productos.
- Identificación textual de productos con stock bajo en la tabla.
- Diseño responsive.

Algunos comportamientos todavía están incompletos: no se comprueban códigos duplicados, cancelar una edición conserva su estado y la redirección sin sesión apunta a un archivo inexistente. Los resultados del registro y los errores de autenticación solo se muestran en consola. Estos problemas siguen pendientes de corrección y verificación funcional.

### 🚧 Funcionalidades pendientes

- Resumen general del inventario mediante indicadores.
- Listado y contador dinámicos de la sección de alertas de stock bajo.
- Buscador de productos.
- Filtros por categorías.
- Visualización del nombre del usuario activo.
- Visualización de fecha y hora.
- Navegación activa dinámica entre las secciones del dashboard.

---

## 🛠️ Tecnologías utilizadas

El Gestor de Inventarios utiliza tecnologías y herramientas orientadas al desarrollo web, la gestión del código fuente, la automatización de procesos y el despliegue de aplicaciones.

| Tecnología | Categoría | Uso en el proyecto |
|---|---|---|
| HTML5 | Frontend | Estructura semántica de las interfaces web |
| CSS3 | Frontend | Diseño visual, estilos y adaptación responsive |
| JavaScript Vanilla | Frontend | Lógica de negocio, validaciones y manipulación del DOM |
| localStorage | Persistencia | Almacenamiento local de usuarios, productos y sesiones |
| Boxicons | Iconografía | Representación visual de acciones y elementos de navegación |
| Git | Control de versiones | Registro y seguimiento de cambios en el código fuente |
| GitHub | Gestión de código | Alojamiento del repositorio y gestión del proyecto |
| GitHub Actions | Automatización CI/CD | Validación del código y automatización del despliegue |
| GitHub Pages | Hosting | Alojamiento y publicación de la aplicación web |

### Enfoque tecnológico

La versión actual está desarrollada con tecnologías web nativas, sin frameworks de frontend, backend externo ni bases de datos remotas.

Este enfoque permite fortalecer los fundamentos del desarrollo web, mantener una estructura de código comprensible y establecer una base funcional para evolucionar progresivamente hacia una arquitectura cliente-servidor mediante la incorporación de servicios backend, API REST y bases de datos.

---

## 🏗️ Arquitectura del sistema

El Gestor de Inventarios utiliza actualmente una arquitectura del lado del cliente (Client-Side Architecture), en la cual la interfaz, la lógica de aplicación y la persistencia de datos se ejecutan directamente en el navegador.

El sistema mantiene una separación lógica de responsabilidades para facilitar la organización, el mantenimiento y la evolución progresiva del código fuente.

### Diagrama de arquitectura

```mermaid
flowchart TD
    A[Usuario] --> B[Navegador web]
    B --> C[Capa de presentación]
    C <--> D[Capa de lógica de aplicación]
    D <--> E[Capa de persistencia de datos]

    C --- F[HTML5 y CSS3]
    D --- G[JavaScript Vanilla]
    E --- H[localStorage]
```

---

## 📁 Estructura del proyecto

El Gestor de Inventarios mantiene una estructura de directorios organizada por responsabilidades, facilitando el mantenimiento del código fuente, la gestión de recursos, la documentación técnica y la incorporación de nuevas funcionalidades.

```text
Gestor-de-Inventarios/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
│
├── assets/
│   ├── icons/
│   └── images/
│
├── css/
│   ├── dashboard.css
│   ├── landing.css
│   ├── login.css
│   └── registro.css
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
|   ├── 09-estandares-y-convenciones/
│   └── README.md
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
├── .vscode/
│   └── settings.json
│
├── .gitignore
├── AGENTS.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── index.html
├── LICENSE
├── README.md
├── ROADMAP.md
└── SECURITY.md
```

---

## 💻 Instalación y ejecución

El Gestor de Inventarios puede ejecutarse en un entorno de desarrollo local sin necesidad de instalar dependencias externas ni configurar servicios backend.

### Requisitos previos

- Git.
- Navegador web moderno.
- Editor de código, preferiblemente Visual Studio Code.
- Servidor de desarrollo local, como Live Server.

### 1. Clonar el repositorio

```bash
git clone https://github.com/carlossaenzz/Gestor-de-Inventarios.git
```

### 2. Acceder al directorio del proyecto

```bash
cd Gestor-de-Inventarios
```

### 3. Abrir el proyecto en Visual Studio Code

```bash
code .
```

### 4. Ejecutar la aplicación

Abrir el archivo `index.html` utilizando la extensión Live Server de Visual Studio Code.

La aplicación se ejecutará en el navegador mediante un servidor HTTP local.

### Consideraciones del entorno

- No requiere instalar dependencias mediante npm.
- No requiere configurar variables de entorno.
- No requiere una base de datos externa.
- No requiere un servidor backend.
- Los datos se almacenan mediante `localStorage` en el navegador.

La información almacenada en el entorno de desarrollo local es independiente de la información almacenada en la versión publicada mediante GitHub Pages.

---

## ⚠️ Limitaciones actuales

Debido a su arquitectura del lado del cliente, la versión actual presenta las siguientes limitaciones:

- Persistencia de datos mediante `localStorage`.
- Ausencia de backend y base de datos centralizada.
- Autenticación y gestión de sesiones demostrativas.
- Ausencia de sincronización entre dispositivos.
- Sin gestión avanzada de roles, permisos y soporte multiempresa.
- Sin mecanismos automatizados de respaldo y recuperación.

> La versión actual está orientada al aprendizaje y la validación funcional. No se recomienda su utilización en producción ni para almacenar información sensible.

---

## 📚 Documentación del proyecto

El Gestor de Inventarios cuenta con documentación técnica y funcional que registra las diferentes etapas del ciclo de vida del software, desde la identificación de necesidades y la definición de requisitos hasta el diseño, las pruebas y la elaboración de manuales.

La documentación se encuentra organizada en el directorio [`docs/`](./docs/).

### Índice de documentación

| Documento | Descripción |
|---|---|
| [Visión y alcance](./docs/01-vision-alcance/) | Propósito, objetivos, alcance y visión del producto |
| [Requisitos](./docs/02-requisitos/) | Especificación de requisitos funcionales y no funcionales |
| [Casos de uso](./docs/03-casos-de-uso/) | Descripción de las interacciones entre los usuarios y el sistema |
| [Historias de usuario](./docs/04-historias-de-usuario/) | Necesidades y funcionalidades desde la perspectiva del usuario |
| [Diseño del sistema](./docs/05-diseno/) | Diseño de interfaces, diagramas y prototipos |
| [Modelo de datos](./docs/06-modelo-datos/) | Definición y organización de las estructuras de datos del sistema |
| [Pruebas de software](./docs/07-pruebas/) | Plan de pruebas, casos de prueba y evidencias de validación |
| [Manuales](./docs/08-manuales/) | Manual técnico y manual de usuario |
| [Estándares y convenciones](./docs/09-estandares-y-convenciones/) | Lineamientos técnicos, convenciones de desarrollo, calidad, seguridad y colaboración |

Para consultar el índice general de documentación, acceder al siguiente enlace:

[Consultar documentación del proyecto](./docs/README.md)

---

## 🔄 Integración y despliegue continuo (CI/CD)

El proyecto utiliza GitHub Actions para automatizar los procesos de validación del código fuente y publicación de la aplicación.

| Workflow | Responsabilidad |
|---|---|
| [CI](./.github/workflows/ci.yml) | Validación automatizada de la sintaxis JavaScript |
| [CD](./.github/workflows/cd.yml) | Despliegue de la aplicación mediante GitHub Pages |

CI se activa con `push` y `pull_request`. CD se inicia manualmente mediante `workflow_dispatch`, comprueba sintaxis, prepara el sitio y publica su artefacto; no depende del resultado del workflow CI.

Para más información, consultar el [manual técnico](./docs/08-manuales/manual-tecnico.md).

---

## 🔄 Flujo general del sistema

El siguiente diagrama representa el recorrido principal del usuario dentro del Gestor de Inventarios, desde el acceso a la aplicación hasta la gestión de productos.

```mermaid
flowchart TD
    A[Página de inicio] --> B{¿Tiene una cuenta?}
    B -->|No| C[Registro de usuario]
    B -->|Sí| D[Inicio de sesión]
    C --> D
    D --> E{¿Credenciales válidas?}
    E -->|No| D
    E -->|Sí| F[Creación de sesión]
    F --> G[Dashboard]
    G --> H[Gestión de inventario]

    H --> I[Crear producto]
    H --> J[Consultar productos]
    H --> K[Actualizar producto]
    H --> L[Eliminar producto]

    G --> M[Cerrar sesión]
    M --> D
```

---

## 🤝 Gobernanza y evolución del proyecto

El Gestor de Inventarios promueve un desarrollo organizado, colaborativo y alineado con los estándares técnicos establecidos para el proyecto.

Para conocer los lineamientos de participación, el historial de cambios y los mecanismos de comunicación de vulnerabilidades, consultar los siguientes documentos:

| Documento                                                         | Descripción                                                          |
| ----------------------------------------------------------------- | -------------------------------------------------------------------- |
| [Hoja de ruta](./ROADMAP.md) | Dirección estratégica, objetivos, etapas y evolución prevista del producto. |
| [Guía de contribución](./CONTRIBUTING.md)                         | Lineamientos para participar y contribuir al desarrollo del proyecto |
| [Estándares y convenciones](./docs/09-estandares-y-convenciones/) | 
| [Instrucciones para agentes de IA](./AGENTS.md) | Directrices de contexto, trabajo y responsabilidad técnica para agentes de inteligencia artificial. |Criterios técnicos y metodológicos de desarrollo                     |
| [Historial de cambios](./CHANGELOG.md)                            | Registro de los cambios relevantes de cada versión                   |
| [Política de seguridad](./SECURITY.md)                            | Comunicación y gestión responsable de vulnerabilidades               |


## 📄 Licencia

Este proyecto se encuentra bajo los términos de la **licencia MIT**.

Copyright © 2026 Carlos Saenz.

Para conocer las condiciones de uso y licenciamiento del software, consultar el archivo [LICENSE](./LICENSE).

---

## 👨‍💻 Autor

**Carlos Saenz** : Desarrollador de software

GitHub: [@carlossaenzz](https://github.com/carlossaenzz)

**Gestor de Inventarios** — Software en desarrollo activo, orientado a la gestión de inventarios y su evolución hacia soluciones empresariales.
