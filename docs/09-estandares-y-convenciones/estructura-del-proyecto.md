# Estructura del proyecto — Gestor de Inventarios

## 1. Introducción

El presente documento establece los criterios técnicos para la organización de los archivos, directorios, componentes y recursos que conforman el Gestor de Inventarios.

Su finalidad es mantener una estructura comprensible, consistente y adaptable que facilite el desarrollo, mantenimiento, integración y evolución del sistema durante las diferentes etapas de su ciclo de vida.

La organización del proyecto deberá responder a las responsabilidades funcionales y técnicas de sus componentes, evitando la distribución arbitraria de recursos, la duplicación innecesaria y la incorporación prematura de estructuras que no correspondan a necesidades reales del sistema.

Los criterios establecidos deberán mantenerse alineados con la arquitectura vigente, las tecnologías implementadas, los estándares de código y las convenciones de nomenclatura adoptadas por el proyecto.

## 2. Objetivos

- Establecer criterios comunes para la organización del proyecto.
- Facilitar la localización e identificación de archivos y recursos.
- Mantener una separación adecuada de responsabilidades.
- Favorecer la modularidad y mantenibilidad del software.
- Facilitar la incorporación de nuevos componentes y tecnologías.
- Reducir dependencias y acoplamientos innecesarios.
- Facilitar la incorporación de nuevos desarrolladores.
- Preservar la coherencia entre la arquitectura, el código fuente y la documentación.
- Favorecer la evolución ordenada del sistema hacia nuevas necesidades funcionales y empresariales.

## 3. Alcance

Los lineamientos establecidos serán aplicables a la organización de los recursos técnicos y documentales del Gestor de Inventarios.

Su alcance comprende:

- Código fuente.
- Interfaces de usuario.
- Recursos estáticos.
- Componentes y módulos.
- Archivos de configuración.
- Documentación funcional y técnica.
- Pruebas de software.
- Herramientas de automatización.
- Mecanismos de persistencia.
- Servicios e integraciones.
- Infraestructura y entornos de ejecución.
- Repositorios y líneas de desarrollo.

La aplicación de estos criterios será progresiva y dependerá de la arquitectura, las tecnologías y las necesidades operativas del proyecto.

## 4. Principios de organización

### 4.1. Separación de responsabilidades

Los archivos, directorios y componentes deberán organizarse de acuerdo con su propósito principal dentro del sistema.

Se deberá evitar concentrar recursos con responsabilidades diferentes dentro de una misma estructura cuando su separación facilite la comprensión, reutilización o mantenimiento.

### 4.2. Modularidad

La organización del proyecto deberá favorecer la identificación de unidades funcionales y técnicas con responsabilidades claramente definidas.

La incorporación de nuevos módulos deberá considerar sus relaciones, dependencias e interacciones con los componentes existentes.

La modularidad no implica necesariamente la utilización de microservicios, repositorios independientes o arquitecturas distribuidas.

### 4.3. Cohesión

Los recursos agrupados dentro de un directorio, componente o módulo deberán mantener una relación comprensible entre sus responsabilidades.

Se deberá evitar la agrupación de archivos sin una relación funcional o técnica justificada.

### 4.4. Acoplamiento controlado

Las dependencias entre componentes deberán mantenerse identificables y responder a necesidades reales del sistema.

Se procurará que las modificaciones internas de un componente no produzcan efectos innecesarios sobre otros componentes.

### 4.5. Consistencia

Los recursos que desempeñen responsabilidades similares deberán mantener criterios equivalentes de organización y nomenclatura.

La incorporación de nuevas estructuras deberá considerar las convenciones existentes antes de establecer mecanismos diferentes.

### 4.6. Simplicidad estructural

La estructura del proyecto deberá mantener un nivel de complejidad proporcional a las necesidades del sistema.

Se deberá evitar:

- Crear directorios sin una responsabilidad definida.
- Incorporar niveles de anidamiento innecesarios.
- Duplicar estructuras sin justificación.
- Fragmentar excesivamente implementaciones pequeñas.
- Adoptar estructuras arquitectónicas únicamente por tendencias tecnológicas.

### 4.7. Capacidad de evolución

La organización deberá permitir la incorporación progresiva de nuevos componentes, tecnologías y funcionalidades.

Las decisiones estructurales deberán considerar las necesidades previsibles del proyecto sin anticipar implementaciones que todavía no hayan sido definidas.

## 5. Estructura actual del proyecto

La implementación actual del Gestor de Inventarios corresponde a una aplicación web desarrollada mediante HTML, CSS y JavaScript, con mecanismos de persistencia local mediante `localStorage`.

La organización se encuentra orientada principalmente a la separación de responsabilidades técnicas.

Estructura general de referencia:

```
Gestor-de-Inventarios/
├── .github/
│   └── workflows/
├── assets/
│   └── icons/
├── css/
│   ├── landing.css
│   ├── login.css
│   ├── registro.css
│   └── dashboard.css
├── docs/
├── js/
│   ├── storage.js
│   ├── login.js
│   ├── registro.js
│   └── dashboard.js
├── pages/
│   ├── login.html
│   ├── registro.html
│   └── dashboard.html
├── index.html
├── README.md
└── LICENSE
```

Esta representación describe la organización general de la implementación actual y podrá actualizarse conforme se incorporen, eliminen o reorganicen recursos.

No constituye una estructura definitiva para futuras versiones del sistema.

## 6. Responsabilidades de los directorios actuales

### 6.1. Directorio `.github/`

Contendrá los recursos de configuración asociados a los mecanismos de automatización y colaboración proporcionados por GitHub.

Podrá incluir:

- Flujos de trabajo de integración continua.
- Automatización de verificaciones.
- Plantillas de incidencias.
- Plantillas de Pull Requests.
- Configuraciones relacionadas con la administración del repositorio.

Los recursos deberán organizarse de acuerdo con las convenciones reconocidas por la plataforma.

### 6.2. Directorio `assets/`

Contendrá los recursos estáticos utilizados por las interfaces del sistema.

Podrá incluir:

- Imágenes.
- Iconos.
- Logotipos.
- Ilustraciones.
- Fuentes tipográficas.
- Otros recursos multimedia.

Los recursos deberán agruparse mediante subdirectorios cuando su cantidad, naturaleza o responsabilidad justifiquen dicha separación.

Se deberá evitar conservar archivos duplicados, obsoletos o innecesarios.

La incorporación de recursos externos deberá considerar sus condiciones de licencia y utilización.

### 6.3. Directorio `css/`

Contendrá los archivos responsables de la presentación visual del sistema.

Su organización deberá considerar:

- Estilos de interfaces.
- Componentes visuales.
- Distribución de elementos.
- Adaptabilidad.
- Estados de interacción.
- Recursos de diseño compartidos.

La implementación actual mantiene archivos de estilos asociados a las principales interfaces de la aplicación.

Conforme aumente la cantidad de componentes, podrá evaluarse la incorporación de estilos base, variables, utilidades y componentes reutilizables.

La organización de los estilos deberá respetar los estándares de código y la metodología BEM adoptada por el proyecto.

### 6.4. Directorio `js/`

Contendrá los archivos responsables del comportamiento, procesamiento e interacción de la aplicación.

Su organización deberá favorecer la separación entre:

- Manipulación del DOM.
- Gestión de eventos.
- Validaciones.
- Lógica funcional.
- Gestión de sesiones.
- Procesamiento de información.
- Operaciones de persistencia.

Los archivos deberán mantener responsabilidades identificables.

La incorporación de nuevos archivos o módulos deberá responder a necesidades reales de organización, reutilización o mantenimiento.

### 6.5. Directorio `pages/`

Contendrá los documentos HTML correspondientes a las interfaces internas de la aplicación.

Actualmente comprende las interfaces de:

- Inicio de sesión.
- Registro de usuarios.
- Dashboard.

La incorporación de nuevas páginas deberá considerar los requisitos funcionales, la navegación y la organización de los módulos del sistema.

Los documentos deberán mantener una separación adecuada entre estructura, presentación y comportamiento.

### 6.6. Directorio `docs/`

Contendrá la documentación relacionada con el análisis, diseño, desarrollo, validación, mantenimiento y evolución del Gestor de Inventarios.

Su organización deberá permitir identificar los diferentes tipos de documentación y mantener relaciones comprensibles entre los documentos.

La documentación podrá agruparse de acuerdo con responsabilidades como:

- Visión y alcance.
- Requisitos.
- Reglas de negocio.
- Casos de uso.
- Historias de usuario.
- Diagramas.
- Pruebas.
- Manuales.
- Estándares y convenciones.
- Decisiones técnicas.
- Planificación de la evolución del sistema.

Los criterios específicos de elaboración, mantenimiento, clasificación y acceso se establecerán en el documento de documentación técnica.

## 7. Archivos principales del repositorio

### 7.1. Archivo `index.html`

Representará el punto de entrada público de la implementación web actual.

Contendrá la interfaz inicial destinada a presentar el sistema y facilitar el acceso a las funcionalidades disponibles.

Su responsabilidad podrá modificarse conforme evolucionen los mecanismos de navegación, autenticación y despliegue del proyecto.

### 7.2. Archivo `README.md`

Proporcionará información general sobre el proyecto y facilitará su comprensión por parte de usuarios, desarrolladores y colaboradores.

Podrá incluir:

- Descripción del sistema.
- Objetivos.
- Funcionalidades disponibles.
- Tecnologías utilizadas.
- Instrucciones de ejecución.
- Referencias documentales.
- Información sobre contribuciones.
- Condiciones de licenciamiento.

Su contenido deberá mantener coherencia con la versión y finalidad del repositorio.

### 7.3. Archivo `LICENSE`

Identificará las condiciones de licenciamiento aplicables al contenido del repositorio.

Su modificación deberá considerar los derechos existentes, las contribuciones realizadas y los objetivos establecidos para cada línea de desarrollo.

Cuando existan diferentes repositorios o ediciones del software, sus condiciones de licenciamiento deberán definirse de manera explícita.

### 7.4. Archivos complementarios

Conforme evolucionen las necesidades del proyecto, podrán incorporarse archivos adicionales como:

| Archivo | Responsabilidad |
|---|---|
| `CONTRIBUTING.md` | Orientar los procesos de contribución al proyecto. |
| `CHANGELOG.md` | Registrar los cambios relevantes de las versiones. |
| `SECURITY.md` | Establecer mecanismos de comunicación de vulnerabilidades. |
| `.gitignore` | Definir los recursos que deberán excluirse del seguimiento de Git cuando no estén previamente registrados. |
| `.editorconfig` | Compartir configuraciones básicas entre editores de código. |
| `.env.example` | Documentar variables de entorno sin incluir valores sensibles. |

La incorporación de estos archivos dependerá de las necesidades técnicas y organizativas del proyecto.

## 8. Organización de componentes y módulos

### 8.1. Identificación de módulos

Los módulos deberán representar agrupaciones funcionales o técnicas con responsabilidades identificables dentro del sistema.

Su definición deberá considerar:

- Los requisitos funcionales.
- Las reglas de negocio.
- El dominio empresarial.
- Los procesos que deberán gestionar.
- Las relaciones con otros módulos.
- Las necesidades de mantenimiento y evolución.

### 8.2. Organización funcional

Conforme aumente el alcance del Gestor de Inventarios, podrá evaluarse una organización basada en módulos funcionales.

Cada módulo podrá agrupar recursos relacionados con una capacidad específica del sistema.

Entre las responsabilidades que podrán organizarse modularmente se encuentran:

- Autenticación.
- Gestión de usuarios.
- Gestión de inventarios.
- Registro de movimientos.
- Administración y configuración.
- Reportes y consultas.

La definición de módulos adicionales dependerá de los requisitos y objetivos aprobados para cada etapa de desarrollo.

### 8.3. Organización técnica

Los componentes también podrán organizarse de acuerdo con su responsabilidad dentro de la arquitectura.

Entre estas responsabilidades podrán encontrarse:

- Presentación.
- Lógica de aplicación.
- Lógica de negocio.
- Acceso a datos.
- Integración de servicios.
- Infraestructura.
- Configuración.

La adopción de una organización técnica deberá considerar las características del lenguaje, framework y modelo arquitectónico seleccionado.

### 8.4. Recursos compartidos

Los recursos utilizados por diferentes componentes podrán agruparse en estructuras compartidas cuando exista una necesidad de reutilización identificada.

Estos recursos podrán incluir:

- Validaciones.
- Funciones auxiliares.
- Componentes visuales.
- Constantes.
- Configuraciones comunes.
- Formateadores.
- Mecanismos de gestión de errores.

Se deberá evitar convertir los directorios compartidos en espacios destinados a almacenar recursos sin una responsabilidad definida.

### 8.5. Dependencias entre módulos

Las relaciones entre módulos deberán mantenerse identificables y responder a necesidades funcionales o técnicas justificadas.

Se deberá evitar, cuando sea posible:

- Dependencias circulares.
- Acceso innecesario a implementaciones internas.
- Duplicación de responsabilidades.
- Dependencias ocultas.
- Modificaciones directas sobre componentes ajenos sin mecanismos definidos.

La incorporación de interfaces, contratos u otros mecanismos de comunicación deberá responder a las necesidades de la arquitectura.

## 9. Evolución de la organización del frontend

La incorporación de nuevas interfaces, componentes y funcionalidades podrá requerir la reorganización progresiva del frontend.

Podrán evaluarse estructuras destinadas a:

| Responsabilidad | Posible directorio |
|---|---|
| Páginas y vistas | `pages/` o `views/` |
| Componentes reutilizables | `components/` |
| Funcionalidades organizadas por dominio | `modules/` o `features/` |
| Comunicación con servicios | `services/` |
| Funciones auxiliares | `utils/` |
| Validaciones | `validators/` |
| Configuración | `config/` |
| Recursos estáticos | `assets/` |
| Estilos compartidos | `styles/` |

Estos nombres constituyen referencias organizativas y no establecen la obligación de crear dichos directorios.

La estructura definitiva deberá considerar las tecnologías seleccionadas y las necesidades reales del frontend.

## 10. Incorporación del backend

Cuando el Gestor de Inventarios incorpore un backend, su organización deberá responder a las responsabilidades de procesamiento, seguridad, lógica de negocio, persistencia e integración del sistema.

Podrán identificarse componentes relacionados con:

- Recepción y procesamiento de solicitudes.
- Servicios de aplicación.
- Reglas de negocio.
- Autenticación y autorización.
- Validación de información.
- Acceso a datos.
- Gestión de errores.
- Configuración.
- Integraciones externas.
- Pruebas.

La estructura del backend deberá respetar las convenciones del lenguaje y framework seleccionados.

No se establece inicialmente la adopción obligatoria de arquitecturas por capas, MVC, Clean Architecture, arquitectura hexagonal u otros modelos arquitectónicos.

La elección deberá fundamentarse en las necesidades del sistema, la complejidad del dominio, la experiencia del equipo y los requisitos de mantenimiento.

## 11. Incorporación de mecanismos de persistencia

La evolución del proyecto podrá requerir la incorporación de bases de datos y otros mecanismos de almacenamiento.

Los recursos relacionados con la persistencia deberán organizarse de acuerdo con las tecnologías y responsabilidades correspondientes.

Podrán incluir:

- Modelos de datos.
- Entidades.
- Esquemas.
- Configuraciones de conexión.
- Migraciones.
- Consultas.
- Datos de prueba.
- Repositorios de acceso a datos.
- Scripts de inicialización.
- Procedimientos de respaldo y recuperación.

La existencia de un directorio independiente para estos recursos dependerá de la arquitectura y de las convenciones propias de las tecnologías seleccionadas.

Los recursos de persistencia no deberán incluir credenciales, respaldos de producción o información empresarial cuya exposición pueda comprometer la seguridad o privacidad del sistema.

## 12. Organización de servicios e interfaces de programación

Cuando el proyecto incorpore interfaces de programación de aplicaciones, su organización deberá facilitar la identificación de las responsabilidades relacionadas con el intercambio de información.

Podrán considerarse componentes destinados a:

- Definición de rutas.
- Procesamiento de solicitudes.
- Validación de datos.
- Contratos de comunicación.
- Transformación de información.
- Autenticación y autorización.
- Gestión de respuestas.
- Manejo de errores.
- Documentación de interfaces.

La distribución de estos recursos deberá corresponder a la arquitectura adoptada.

Los contratos públicos deberán mantenerse identificables y alineados con los requisitos, mecanismos de versionado y necesidades de compatibilidad del sistema.

## 13. Organización de pruebas

Las pruebas deberán organizarse de manera que faciliten su identificación, ejecución y mantenimiento.

Según las tecnologías y herramientas adoptadas, podrán agruparse en categorías como:

- Pruebas unitarias.
- Pruebas de integración.
- Pruebas funcionales.
- Pruebas de interfaces.
- Pruebas de extremo a extremo.
- Pruebas de regresión.
- Pruebas de seguridad.

Podrá utilizarse un directorio independiente de pruebas o una estructura distribuida junto a los componentes correspondientes.

La elección deberá considerar las convenciones de las herramientas utilizadas, la facilidad de mantenimiento y la integración con los mecanismos de automatización.

Los datos de prueba deberán mantenerse separados de los datos reales de usuarios y empresas.

## 14. Configuración y variables de entorno

Los recursos de configuración deberán mantenerse organizados y diferenciados del código correspondiente a las funcionalidades del sistema.

Cuando la arquitectura lo requiera, podrán establecerse configuraciones específicas para:

- Desarrollo.
- Pruebas.
- Integración.
- Preproducción.
- Producción.

Las configuraciones deberán facilitar la adaptación del sistema a diferentes entornos sin requerir modificaciones innecesarias en el código fuente.

Las credenciales, claves privadas, tokens y demás valores sensibles deberán gestionarse mediante mecanismos apropiados de protección.

No deberán almacenarse directamente dentro del código fuente ni incorporarse al historial del repositorio.

Los archivos de configuración de ejemplo deberán utilizar valores ficticios o referencias descriptivas que permitan comprender los parámetros requeridos.

## 15. Dependencias y archivos generados

Los recursos generados automáticamente por herramientas de desarrollo deberán gestionarse de acuerdo con las características del entorno tecnológico.

Podrán comprender:

- Dependencias instaladas.
- Archivos compilados.
- Recursos de construcción.
- Archivos temporales.
- Cachés.
- Registros de ejecución.
- Reportes de pruebas.
- Artefactos de distribución.

Se deberá evaluar qué recursos requieren seguimiento mediante el sistema de control de versiones y cuáles deberán generarse durante los procesos de instalación, construcción o despliegue.

Los archivos necesarios para reproducir las dependencias y configuraciones del proyecto deberán conservarse cuando corresponda.

La exclusión de archivos deberá realizarse de manera consciente, evitando omitir recursos necesarios para la ejecución o recuperación del sistema.

## 16. Organización de infraestructura y automatización

La incorporación de mecanismos de infraestructura, integración continua y despliegue podrá requerir estructuras destinadas a gestionar:

- Configuración de entornos.
- Scripts de automatización.
- Procesos de construcción.
- Integración continua.
- Despliegues.
- Contenedores.
- Servicios de infraestructura.
- Monitoreo y registros.
- Procedimientos de recuperación.

Estos recursos deberán mantener responsabilidades claramente identificables y diferenciarse de las implementaciones funcionales del sistema cuando resulte conveniente.

Las herramientas y estructuras correspondientes se definirán conforme evolucionen las necesidades operativas del proyecto.

## 17. Organización de repositorios

La estructura del Gestor de Inventarios podrá evolucionar hacia diferentes modelos de organización del código fuente.

### 17.1. Repositorio único

Podrá utilizarse un repositorio que contenga los diferentes componentes del sistema cuando esta organización facilite su desarrollo, integración y mantenimiento.

### 17.2. Monorepositorio

Podrá evaluarse una estructura en la que múltiples aplicaciones, servicios o paquetes relacionados se gestionen dentro de un mismo repositorio.

Su adopción deberá considerar las necesidades de coordinación, dependencias compartidas, automatización y gestión de versiones.

### 17.3. Múltiples repositorios

Podrá evaluarse la separación de componentes en repositorios independientes cuando existan necesidades relacionadas con:

- Autonomía de desarrollo.
- Ciclos de publicación independientes.
- Control de accesos.
- Responsabilidades diferenciadas.
- Separación de productos o servicios.
- Clasificación de información.
- Condiciones de licenciamiento.

La adopción de múltiples repositorios deberá considerar los costos adicionales de integración, coordinación y mantenimiento.

### 17.4. Líneas públicas y privadas

Cuando existan diferentes líneas de desarrollo, la organización de los repositorios deberá considerar su finalidad, alcance, visibilidad y condiciones de acceso.

La distribución del código fuente y de la documentación deberá realizarse de acuerdo con los objetivos técnicos y empresariales establecidos.

Los recursos clasificados como internos o confidenciales no deberán incorporarse a repositorios públicos sin autorización.

La existencia de una línea pública y otra privada no implicará necesariamente que ambas deban mantener la misma estructura, arquitectura o ciclo de desarrollo.

## 18. Incorporación de nuevos archivos y directorios

La creación de nuevos recursos deberá responder a una necesidad funcional, técnica o documental identificada.

Antes de incorporar una estructura, se deberá considerar:

- Su propósito.
- Su responsabilidad principal.
- La existencia de recursos equivalentes.
- Su relación con la arquitectura vigente.
- Las convenciones de nomenclatura.
- Las dependencias que pueda introducir.
- Su impacto sobre la organización existente.
- Las necesidades de mantenimiento.

Las nuevas estructuras deberán evitar duplicar responsabilidades que ya se encuentren cubiertas por otros componentes.

## 19. Reorganización y refactorización estructural

La estructura del proyecto podrá modificarse cuando su organización existente resulte insuficiente o inadecuada para las necesidades del sistema.

Las reorganizaciones podrán realizarse para:

- Mejorar la separación de responsabilidades.
- Reducir la complejidad.
- Facilitar la reutilización.
- Eliminar estructuras obsoletas.
- Adaptar el proyecto a nuevas tecnologías.
- Facilitar la incorporación de nuevos módulos.
- Mejorar los procesos de integración y mantenimiento.

Antes de ejecutar una reorganización relevante, deberá evaluarse su impacto sobre:

- Rutas de archivos.
- Importaciones.
- Referencias entre componentes.
- Configuraciones.
- Pruebas.
- Procesos de construcción.
- Mecanismos de despliegue.
- Documentación.
- Trabajo de otros desarrolladores.

Las modificaciones deberán registrarse mediante el sistema de control de versiones y contar con las verificaciones necesarias.

Se procurará separar las reorganizaciones estructurales de los cambios funcionales cuando ello facilite su revisión y reduzca los riesgos de integración.

## 20. Seguridad y clasificación de recursos

La organización de los archivos y directorios deberá considerar las necesidades de protección de la información.

La ubicación de un recurso dentro de una determinada carpeta no constituirá por sí sola un mecanismo de seguridad.

Se deberán establecer mecanismos apropiados para proteger:

- Credenciales.
- Configuraciones sensibles.
- Datos personales.
- Información empresarial.
- Respaldos.
- Documentación interna.
- Información confidencial.
- Recursos sujetos a restricciones de acceso.

La clasificación de los recursos deberá considerar su contenido, finalidad, condiciones de utilización y nivel de exposición.

Los directorios internos de un repositorio público no deberán considerarse privados únicamente por su nombre o ubicación.

Los mecanismos específicos de clasificación documental y seguridad se establecerán en los documentos correspondientes.

## 21. Responsabilidades del equipo

Los integrantes del equipo deberán contribuir al mantenimiento de una estructura organizada y coherente.

Entre sus responsabilidades se encuentran:

- Respetar la organización vigente del proyecto.
- Identificar correctamente la responsabilidad de los recursos incorporados.
- Evitar la creación de estructuras innecesarias.
- Comunicar modificaciones que afecten otros componentes.
- Verificar las dependencias y referencias existentes.
- Mantener actualizada la documentación relacionada.
- Proponer reorganizaciones cuando exista una necesidad técnica identificada.
- Participar en la evaluación de cambios estructurales relevantes.

Las decisiones que afecten de manera significativa la arquitectura o distribución de responsabilidades deberán realizarse de manera coordinada.

## 22. Mantenimiento y evolución de la estructura

La estructura del Gestor de Inventarios deberá mantenerse alineada con el estado real del sistema.

Podrá evolucionar como consecuencia de:

- La incorporación de nuevos módulos.
- La adopción de nuevos lenguajes y frameworks.
- La incorporación de mecanismos de persistencia.
- La evolución de la arquitectura.
- La integración de servicios externos.
- El crecimiento del equipo.
- La administración de diferentes repositorios.
- La incorporación de procesos de automatización.
- La identificación de necesidades de mantenimiento.

Las modificaciones deberán responder a necesidades justificadas y conservar la coherencia con los estándares, convenciones y objetivos del proyecto.

La finalidad de estos lineamientos es favorecer una estructura comprensible, mantenible y preparada para evolucionar, evitando tanto la desorganización como la complejidad estructural innecesaria.