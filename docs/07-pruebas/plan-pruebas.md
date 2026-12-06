
# Plan de pruebas — Gestor de Inventarios

## 1. Introducción

El plan de pruebas establece la estrategia, alcance, recursos, responsabilidades, condiciones y actividades necesarias para verificar y validar el funcionamiento del Gestor de Inventarios.

Su propósito es comprobar que el software cumpla los requisitos funcionales, requisitos no funcionales, reglas de negocio y criterios de aceptación establecidos.

Las actividades de prueba deberán formar parte del ciclo de vida del software, desde la implementación inicial hasta su mantenimiento y evolución.

Este documento contempla las pruebas correspondientes a la versión v1.0.0, las mejoras inmediatas y las estrategias previstas para la evolución del producto hacia una plataforma de gestión de inventarios y operaciones empresariales, con posibilidad de ofrecerse mediante un modelo SaaS.

## 2. Objetivos

### 2.1. Objetivo general

Establecer una estrategia organizada de verificación y validación que permita evaluar la calidad, consistencia y funcionamiento del Gestor de Inventarios.

### 2.2. Objetivos específicos

- Verificar el cumplimiento de los requisitos funcionales.
- Evaluar los requisitos no funcionales aplicables.
- Comprobar el cumplimiento de las reglas de negocio.
- Verificar los criterios de aceptación de las historias de usuario.
- Identificar defectos y comportamientos inesperados.
- Comprobar la integridad y persistencia de la información.
- Evaluar la usabilidad y accesibilidad de las interfaces.
- Prevenir regresiones durante la incorporación de cambios.
- Establecer criterios de aprobación de funcionalidades.
- Registrar resultados y evidencias.
- Mantener la trazabilidad entre requisitos y pruebas.
- Reducir los riesgos asociados con nuevas versiones.
- Incorporar progresivamente pruebas automatizadas.
- Facilitar el desarrollo individual y colaborativo.
- Favorecer la mejora continua de la calidad del software.

---

## 3. Organización de la documentación de pruebas

| Elemento | Responsabilidad |
|---|---|
| [README.md](./README.md) | Guía de consulta, organización, mantenimiento y evolución documental. |
| `plan-pruebas.md` | Estrategia, alcance, metodología y condiciones de ejecución. |
| [casos-prueba.md](./casos-prueba.md) | Catálogo general y especificación de casos de prueba. |
| `evidencias/` | Resultados y evidencias obtenidos durante las pruebas. |

### 3.1. Estructura actual

```text
07-pruebas/
├── README.md
├── plan-pruebas.md
├── casos-prueba.md
└── evidencias/
```

La estructura podrá ampliarse conforme aumenten las necesidades de verificación del producto.

---

## 4. Alcance del plan de pruebas

### 4.1. Alcance funcional actual

Las pruebas correspondientes a la versión v1.0.0 deberán considerar los requisitos funcionales definidos para el alcance actual.

| Requisito | Funcionalidad | Estado de implementación de referencia |
|---|---|---|
| RF-01 | Visualizar página de inicio | Implementado |
| RF-02 | Registrar cuenta de usuario | Por verificar |
| RF-03 | Iniciar sesión | Por verificar |
| RF-04 | Cerrar sesión | Implementado |
| RF-05 | Visualizar dashboard | Por verificar |
| RF-06 | Visualizar indicadores del inventario | Pendiente |
| RF-07 | Mostrar alertas de stock bajo | Por verificar |
| RF-08 | Visualizar información del usuario activo | Pendiente |
| RF-09 | Identificar la sección activa del dashboard | Pendiente |
| RF-10 | Registrar productos | Por verificar |
| RF-11 | Consultar productos | Implementado |
| RF-12 | Actualizar productos | Por verificar |
| RF-13 | Eliminar productos | Implementado |
| RF-14 | Buscar productos | Pendiente |
| RF-15 | Clasificar productos por categoría | Implementado |
| RF-16 | Filtrar productos por categoría | Pendiente |
| RF-17 | Controlar existencias | Por verificar |

Los estados representan la situación funcional documentada y deberán contrastarse con la implementación.

El estado «Por verificar» también se usa para funcionalidades incompletas o con defectos conocidos. Las notas de los requisitos funcionales explican cada caso sin cambiar sus criterios de aceptación. La clasificación por categoría está implementada como texto libre, pero sigue pendiente de pruebas funcionales. La revisión del código no equivale a ejecutar esas pruebas.

La existencia de una funcionalidad implementada no implica que sus pruebas hayan sido ejecutadas satisfactoriamente.

Las funcionalidades pendientes podrán disponer de casos de prueba previamente definidos, pero su ejecución dependerá de su disponibilidad.

### 4.2. Alcance no funcional

Las pruebas deberán considerar los requisitos no funcionales aplicables a la arquitectura actual.

Entre ellos:

- Usabilidad.
- Rendimiento.
- Persistencia.
- Compatibilidad.
- Mantenibilidad.
- Control de acceso demostrativo.
- Validación de datos.
- Diseño adaptable.
- Disponibilidad local.
- Control de versiones.
- Accesibilidad.
- Consistencia visual.

Los criterios específicos deberán consultarse en la documentación de requisitos no funcionales.

### 4.3. Alcance de futuras etapas

Las pruebas podrán ampliarse progresivamente a las siguientes capacidades:

- Movimientos de inventario.
- Gestión avanzada de productos.
- Proveedores.
- Compras y abastecimiento.
- Materias primas e insumos.
- Productos terminados.
- Producción.
- Almacenes y ubicaciones.
- Lotes y trazabilidad.
- Costos y precios.
- Reportes e indicadores.
- Usuarios, roles y permisos.
- Alertas y notificaciones.
- Auditoría.
- Integraciones.
- Gestión multiempresa.
- Planes y suscripciones.
- Soporte y administración de plataforma.
- Experiencia de usuario y personalización.

Los casos de prueba detallados deberán especificarse conforme los módulos sean seleccionados para su desarrollo.

### 4.4. Elementos fuera del alcance actual

La versión v1.0.0 no contempla pruebas efectivas sobre:

- Servicios backend.
- API REST propia del producto.
- Base de datos centralizada.
- Autenticación del lado del servidor.
- Autorización empresarial.
- Operaciones transaccionales de base de datos.
- Concurrencia empresarial.
- Aislamiento multiempresa.
- Suscripciones y pagos.
- Infraestructura de producción empresarial.
- Recuperación ante desastres.

Estas capacidades deberán evaluarse cuando se encuentren incorporadas a la arquitectura correspondiente.

---

## 5. Elementos que serán probados

### 5.1. Acceso público

- Visualización de la página de inicio.
- Presentación de información general.
- Acceso al formulario de registro.
- Acceso al inicio de sesión.
- Funcionamiento de enlaces y llamadas a la acción.

### 5.2. Autenticación

- Registro de usuarios.
- Validación de campos obligatorios.
- Validación del correo electrónico.
- Detección de correos duplicados.
- Detección de nombres de usuario duplicados.
- Confirmación de contraseña.
- Inicio de sesión con credenciales válidas.
- Inicio de sesión con credenciales incorrectas.
- Creación de sesión local.
- Comprobación de sesión activa.
- Restricción demostrativa de acceso al dashboard.
- Cierre de sesión.
- Redirecciones correspondientes.

### 5.3. Dashboard

- Visualización del panel principal.
- Navegación entre secciones.
- Acceso al catálogo de productos.
- Visualización de alertas.
- Información del usuario activo, cuando esté disponible.
- Indicadores del inventario, cuando estén disponibles.
- Identificación de la sección activa, cuando esté disponible.
- Comportamiento de estados vacíos.
- Actualización de información.

### 5.4. Gestión de productos

- Registro de productos válidos.
- Consulta de productos.
- Actualización de productos.
- Eliminación de productos.
- Confirmación y cancelación de eliminación.
- Validación de códigos únicos.
- Validación de campos obligatorios.
- Validación de precios.
- Validación de cantidades.
- Validación de stock mínimo.
- Clasificación por categorías.
- Búsqueda y filtrado, cuando estén disponibles.

### 5.5. Control de existencias

- Consulta de cantidades registradas.
- Actualización de existencias.
- Rechazo de cantidades inválidas.
- Rechazo de cantidades negativas.
- Validación del stock mínimo.
- Identificación de productos con stock bajo.
- Actualización de alertas.
- Comprobación de valores límite.

### 5.6. Persistencia

- Almacenamiento de usuarios.
- Almacenamiento de productos.
- Recuperación de información.
- Conservación de registros después de recargar.
- Conservación de modificaciones.
- Conservación de eliminaciones.
- Gestión de la sesión local.
- Comportamiento ante almacenamiento vacío.
- Manejo de información inválida o inconsistente, cuando corresponda.

### 5.7. Interfaz y experiencia de usuario

- Visualización de formularios.
- Funcionamiento de botones.
- Mensajes de error.
- Mensajes de confirmación.
- Navegación.
- Legibilidad.
- Consistencia visual.
- Indicadores de estado.
- Adaptación a diferentes tamaños de pantalla.
- Navegación mediante teclado.
- Visibilidad del foco.
- Accesibilidad de formularios.

---

## 6. Estrategia de pruebas

### 6.1. Estrategia actual

Para la versión v1.0.0 se utilizarán principalmente pruebas funcionales manuales.

Las pruebas consistirán en ejecutar acciones sobre la aplicación, preparar condiciones específicas y comparar los resultados obtenidos con los resultados esperados.

También podrán utilizarse herramientas de desarrollo del navegador para inspeccionar:

- Elementos HTML.
- Estilos CSS.
- Consola JavaScript.
- Almacenamiento local.
- Errores de ejecución.
- Comportamiento de interfaces.
- Rendimiento básico.

Las pruebas deberán contemplar escenarios válidos, inválidos, alternativos y valores límite.

### 6.2. Estrategia futura

Conforme evolucione la arquitectura se incorporarán progresivamente pruebas automatizadas y mecanismos de evaluación especializados.

La estrategia futura podrá contemplar:

- Pruebas unitarias.
- Pruebas de integración.
- Pruebas de API REST.
- Pruebas de base de datos.
- Pruebas de extremo a extremo.
- Pruebas de aceptación.
- Pruebas de seguridad.
- Pruebas de rendimiento.
- Pruebas de concurrencia.
- Pruebas de aislamiento multiempresa.

La selección de herramientas deberá responder a necesidades reales y evitar complejidad innecesaria.

---

## 7. Tipos y niveles de prueba

| Tipo de prueba | Propósito |
|---|---|
| Funcionales | Comprobar que las funcionalidades produzcan los resultados esperados. |
| Validación de datos | Comprobar el tratamiento de información válida e inválida. |
| Persistencia | Verificar la conservación y recuperación de información. |
| Interfaz | Evaluar la presentación y comportamiento de componentes visuales. |
| Navegación | Comprobar el desplazamiento entre pantallas y secciones. |
| Usabilidad | Evaluar la facilidad de utilización del software. |
| Compatibilidad | Comprobar el funcionamiento en diferentes navegadores y entornos. |
| Diseño adaptable | Evaluar la distribución de elementos en diferentes tamaños de pantalla. |
| Accesibilidad | Comprobar los criterios de accesibilidad aplicables. |
| Unitarias | Verificar funciones o componentes individuales. |
| Integración | Comprobar la comunicación entre componentes. |
| API REST | Evaluar servicios, endpoints, validaciones y respuestas HTTP. |
| Base de datos | Comprobar restricciones, relaciones, consultas y transacciones. |
| Sistema | Evaluar el comportamiento general del software integrado. |
| Extremo a extremo (E2E) | Comprobar flujos completos desde la perspectiva del usuario. |
| Aceptación | Evaluar si el producto satisface las necesidades y criterios establecidos. |
| Regresión | Detectar problemas introducidos por modificaciones. |
| Smoke Testing | Comprobar rápidamente las funcionalidades esenciales de una versión. |
| Seguridad | Evaluar la efectividad de los controles de seguridad implementados. |
| Rendimiento | Evaluar tiempos de respuesta y utilización de recursos. |
| Carga | Evaluar el comportamiento bajo una carga de trabajo definida. |
| Estrés | Evaluar el comportamiento ante condiciones superiores a la capacidad prevista. |
| Concurrencia | Comprobar el comportamiento ante operaciones simultáneas. |
| Aislamiento multiempresa | Verificar la separación de datos y operaciones entre organizaciones. |
| Recuperación | Comprobar los mecanismos de respaldo y restauración. |

Las categorías anteriores podrán combinarse según la naturaleza de cada escenario.

No todas resultarán aplicables a la versión actual.

---

## 8. Técnicas de diseño de pruebas

Los casos de prueba deberán seleccionarse considerando las características y riesgos de cada funcionalidad.

### 8.1. Pruebas positivas

Comprueban el comportamiento del sistema cuando se utilizan datos y condiciones válidas.

Ejemplo:

Registrar un producto con información completa y un código disponible.

### 8.2. Pruebas negativas

Comprueban el comportamiento ante datos inválidos o condiciones no permitidas.

Ejemplo:

Intentar registrar un producto con un código duplicado.

### 8.3. Partición de equivalencia

Consiste en agrupar valores de entrada que deberían producir comportamientos equivalentes.

Ejemplo para la cantidad de un producto:

| Grupo | Valores de referencia | Resultado esperado |
|---|---|---|
| Cantidades válidas | 0, 10, 50 | Aceptación, si cumplen las demás condiciones. |
| Cantidades negativas | -1, -10 | Rechazo. |
| Valores no numéricos | Texto | Rechazo. |

Los valores decimales deberán evaluarse según las reglas correspondientes a las unidades de medida y la versión del producto.

### 8.4. Análisis de valores límite

Consiste en evaluar valores próximos a los límites establecidos.

Ejemplo relacionado con RN-22:

| Cantidad | Stock mínimo | Resultado esperado |
|---|---|---|
| 9 | 10 | Stock bajo |
| 10 | 10 | Stock bajo |
| 11 | 10 | Stock normal |

### 8.5. Transiciones de estado

Permiten verificar el comportamiento del sistema cuando una entidad o proceso cambia de estado.

Ejemplos:

- Sesión inexistente a sesión activa.
- Sesión activa a sesión cerrada.
- Producto con stock normal a stock bajo.
- Producto registrado a producto eliminado.

En futuras etapas podrán aplicarse a órdenes de compra, producción, movimientos y suscripciones.

### 8.6. Pruebas basadas en escenarios

Permiten comprobar secuencias completas de acciones.

Ejemplo:

1. Registrar una cuenta.
2. Iniciar sesión.
3. Registrar un producto.
4. Consultar el producto.
5. Actualizar su cantidad.
6. Comprobar las alertas.
7. Cerrar sesión.
8. Iniciar sesión nuevamente.
9. Comprobar la persistencia del producto.

### 8.7. Pruebas exploratorias

Permiten evaluar el comportamiento del software mediante exploración controlada, utilizando el conocimiento de la aplicación para identificar posibles defectos.

Los hallazgos relevantes deberán documentarse y podrán convertirse en nuevos casos de prueba.

---

## 9. Entornos de prueba

### 9.1. Entorno local actual

| Elemento | Tecnología o herramienta |
|---|---|
| Sistema operativo de referencia | Linux Mint |
| Editor | Visual Studio Code |
| Servidor local de desarrollo | Live Server |
| Navegador | Navegador web moderno |
| Inspección y depuración | DevTools |
| Frontend | HTML, CSS y JavaScript |
| Persistencia | localStorage |
| Control de versiones | Git |

El entorno exacto deberá registrarse durante cada ejecución relevante.

### 9.2. Entorno publicado

La aplicación podrá evaluarse mediante el sitio publicado en GitHub Pages.

Las pruebas deberán considerar:

- Disponibilidad de archivos estáticos.
- Funcionamiento de enlaces.
- Carga de recursos.
- Ejecución de JavaScript.
- Navegación.
- Persistencia local.
- Funcionamiento general del CRUD.

El almacenamiento local del entorno publicado será independiente del entorno de desarrollo cuando ambos utilicen orígenes web diferentes.

### 9.3. Compatibilidad de navegadores

Podrán evaluarse progresivamente navegadores como:

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.
- Safari, cuando se disponga de un entorno compatible.

Las versiones efectivamente evaluadas deberán registrarse.

No deberá declararse compatibilidad con navegadores que no hayan sido probados.

### 9.4. Entornos futuros

Conforme evolucione el producto podrán establecerse:

| Entorno | Propósito |
|---|---|
| Development | Desarrollo e integración local. |
| Testing | Ejecución controlada de pruebas. |
| Staging | Validación previa a la publicación. |
| Production | Operación de la versión publicada. |

La separación definitiva de entornos dependerá de la infraestructura seleccionada.

Las pruebas que puedan modificar o eliminar información deberán realizarse preferiblemente en entornos controlados.

---

## 10. Datos de prueba

Los datos utilizados deberán permitir evaluar las diferentes condiciones de funcionamiento del sistema.

### 10.1. Usuarios de prueba

Podrán utilizarse cuentas ficticias para evaluar:

- Registro válido.
- Correo inválido.
- Correo duplicado.
- Nombre de usuario duplicado.
- Credenciales incorrectas.
- Contraseñas diferentes.
- Campos obligatorios vacíos.
- Gestión de sesiones.

### 10.2. Productos de prueba

| Código | Nombre | Categoría | Precio | Cantidad | Stock mínimo |
|---|---|---|---:|---:|---:|
| P001 | Arroz 1 kg | Alimentos | 4500 | 20 | 5 |
| P002 | Leche 1 L | Bebidas | 3800 | 3 | 5 |
| P003 | Azúcar 1 kg | Alimentos | 4200 | 10 | 10 |
| P004 | Aceite 1 L | Alimentos | 9500 | 0 | 5 |
| P005 | Jabón | Aseo | 2500 | 30 | 10 |

Estos registros constituyen un conjunto ilustrativo de datos de prueba.

Su incorporación al sistema deberá realizarse mediante procedimientos controlados.

### 10.3. Datos inválidos

Deberán considerarse condiciones como:

- Campos obligatorios vacíos.
- Códigos duplicados.
- Correos inválidos.
- Cantidades negativas.
- Valores no numéricos.
- Precios inválidos.
- Contraseñas diferentes.
- Identificadores inexistentes.
- Registros inconsistentes.

### 10.4. Preparación y limpieza de datos

Antes de ejecutar las pruebas deberá establecerse el estado inicial requerido.

Cuando una prueba necesite modificar o eliminar información, deberán utilizarse datos ficticios y evitar afectar registros que deban conservarse.

Las pruebas deberán ser reproducibles siempre que resulte posible.

No deberán utilizarse contraseñas reales ni información personal o empresarial confidencial.

---

## 11. Herramientas de prueba

### 11.1. Herramientas actuales

| Herramienta | Responsabilidad |
|---|---|
| Navegador web | Ejecutar y evaluar la aplicación. |
| DevTools | Inspeccionar interfaces, almacenamiento y errores. |
| Live Server | Proporcionar un entorno local de ejecución. |
| Git | Identificar versiones y cambios. |
| GitHub | Facilitar la revisión y seguimiento del código. |
| GitHub Actions | Ejecutar las validaciones automatizadas configuradas. |

Las validaciones de sintaxis JavaScript no equivalen a una suite completa de pruebas funcionales automatizadas.

### 11.2. Herramientas candidatas

| Herramienta | Aplicación prevista |
|---|---|
| Node.js Test Runner | Pruebas automatizadas en Node.js. |
| Vitest o Jest | Pruebas unitarias y de integración. |
| Postman | Pruebas y exploración de API REST. |
| curl | Ejecución de solicitudes HTTP desde la terminal. |
| Supertest | Pruebas HTTP de aplicaciones Node.js. |
| Playwright o Cypress | Automatización de interfaces y flujos E2E. |
| Lighthouse | Evaluación de rendimiento y aspectos de calidad web. |
| axe-core | Evaluación automatizada de accesibilidad. |
| OWASP ZAP | Evaluación de seguridad en entornos autorizados. |
| k6 | Pruebas de carga y rendimiento. |
| Herramientas de administración de bases de datos | Verificación de consultas, restricciones e integridad. |

La selección definitiva dependerá de las tecnologías utilizadas y las necesidades del producto.

No será necesario incorporar todas las herramientas simultáneamente.

---

## 12. Criterios de ejecución

### 12.1. Criterios de entrada

Una actividad de prueba podrá comenzar cuando:

- La funcionalidad o componente se encuentre disponible.
- Los requisitos correspondientes estén identificados.
- Los resultados esperados estén definidos.
- Los datos de prueba estén preparados.
- El entorno se encuentre disponible.
- Las dependencias necesarias estén operativas.
- Existan condiciones suficientes para ejecutar el escenario.

Los casos de prueba podrán diseñarse antes de que las funcionalidades estén implementadas.

### 12.2. Criterios de aprobación

Un caso de prueba se considerará aprobado cuando:

- Se hayan ejecutado las acciones establecidas.
- El resultado obtenido coincida con el resultado esperado.
- Se respeten las reglas de negocio aplicables.
- No se produzcan inconsistencias asociadas con el escenario.
- La información se conserve correctamente cuando corresponda.

Una funcionalidad podrá considerarse verificada cuando sus criterios de aceptación y los casos de prueba obligatorios hayan sido evaluados satisfactoriamente.

### 12.3. Criterios de suspensión

La ejecución podrá suspenderse cuando:

- El entorno no se encuentre disponible.
- Existan errores que impidan continuar.
- No estén disponibles las dependencias necesarias.
- Los datos de prueba sean inconsistentes.
- Exista riesgo de afectar información que deba conservarse.
- Los resultados esperados no se encuentren suficientemente definidos.

Los motivos deberán registrarse.

### 12.4. Criterios de reanudación

Las pruebas podrán reanudarse cuando:

- Se hayan solucionado las condiciones bloqueantes.
- El entorno se encuentre disponible.
- Los datos necesarios estén preparados.
- Se hayan aclarado los resultados esperados.
- Existan condiciones adecuadas para continuar.

### 12.5. Criterios de finalización

Una ejecución de pruebas podrá considerarse finalizada cuando:

- Los escenarios previstos hayan sido evaluados o sus exclusiones estén justificadas.
- Los resultados se encuentren registrados.
- Los defectos identificados estén documentados.
- Las evidencias necesarias se encuentren disponibles.
- Se hayan identificado las pruebas pendientes.
- Se hayan evaluado los riesgos conocidos.

La finalización de una ejecución no implica necesariamente que el producto esté aprobado para su publicación.

### 12.6. Criterios de aprobación de una versión

Antes de publicar una nueva versión deberán considerarse:

- Cumplimiento de los requisitos incluidos en su alcance.
- Aprobación de los casos de prueba obligatorios.
- Ausencia de defectos críticos o bloqueantes conocidos.
- Ejecución de pruebas de regresión relevantes.
- Verificación de la integridad de la información.
- Resultado satisfactorio de las validaciones automatizadas disponibles.
- Actualización de la documentación correspondiente.
- Evaluación y registro de los defectos no bloqueantes aceptados.
- Cumplimiento de los criterios de finalización establecidos para el proyecto.

---

## 13. Procedimiento de ejecución

La ejecución de pruebas deberá considerar las siguientes actividades:

1. Identificar la versión del software.
2. Revisar los requisitos relacionados.
3. Consultar las reglas de negocio aplicables.
4. Revisar los criterios de aceptación.
5. Seleccionar los casos de prueba correspondientes.
6. Preparar el entorno.
7. Preparar los datos de prueba.
8. Establecer las precondiciones.
9. Ejecutar los pasos definidos.
10. Registrar el resultado obtenido.
11. Comparar el resultado con el esperado.
12. Asignar el estado de ejecución.
13. Conservar las evidencias necesarias.
14. Registrar los defectos identificados.
15. Realizar las correcciones correspondientes.
16. Ejecutar nuevamente las pruebas afectadas.
17. Actualizar los resultados y la trazabilidad.

Las actividades podrán realizarse de manera iterativa.

---

## 14. Estados de ejecución

| Estado | Descripción |
|---|---|
| No ejecutado | El caso de prueba está definido, pero todavía no ha sido ejecutado. |
| Aprobado | El resultado obtenido coincide con el esperado. |
| Fallido | El resultado obtenido no cumple las condiciones esperadas. |
| Bloqueado | Existe una condición que impide ejecutar la prueba. |
| No aplicable | El caso de prueba no corresponde con la versión o contexto evaluado. |

Los estados deberán registrarse por cada ejecución.

Los resultados anteriores deberán conservarse cuando sean necesarios para consultar el historial de verificación.

El estado de ejecución de una prueba deberá mantenerse independiente del estado de implementación de una funcionalidad.

---

## 15. Gestión de defectos

Los defectos identificados deberán registrarse de manera organizada para facilitar su reproducción, análisis, corrección y seguimiento.

Se utilizará el prefijo BUG seguido de un identificador único cuando se requiera una identificación documental independiente.

Ejemplo:

`BUG-001`

También podrán utilizarse identificadores proporcionados por la herramienta de gestión del proyecto.

### 15.1. Información del defecto

Cada defecto podrá incluir:

- Identificador.
- Título descriptivo.
- Fecha de identificación.
- Versión afectada.
- Entorno de ejecución.
- Funcionalidad afectada.
- Requisitos relacionados.
- Caso de prueba relacionado.
- Descripción.
- Precondiciones.
- Pasos para reproducir el problema.
- Resultado esperado.
- Resultado obtenido.
- Severidad.
- Prioridad.
- Evidencias.
- Responsable.
- Estado.
- Observaciones.

### 15.2. Severidad

La severidad representa el impacto del defecto sobre el software o las operaciones.

| Severidad | Descripción |
|---|---|
| Crítica | Compromete operaciones esenciales, seguridad o integridad de información. |
| Alta | Impide una funcionalidad importante o afecta significativamente su utilización. |
| Media | Afecta parcialmente una funcionalidad, con impacto limitado o alternativa disponible. |
| Baja | Defecto menor que no compromete significativamente las operaciones. |

### 15.3. Prioridad

La prioridad representa la urgencia con la que deberá atenderse el defecto.

| Prioridad | Descripción |
|---|---|
| Alta | Requiere atención prioritaria. |
| Media | Deberá atenderse dentro de la planificación correspondiente. |
| Baja | Podrá resolverse posteriormente. |

La severidad y la prioridad deberán evaluarse de manera independiente.

### 15.4. Estados del defecto

| Estado | Descripción |
|---|---|
| Reportado | El defecto ha sido identificado y registrado. |
| En análisis | Se está evaluando su causa e impacto. |
| En corrección | Se está implementando una solución. |
| Pendiente de verificación | La corrección requiere comprobación. |
| Cerrado | La resolución ha sido verificada o el cierre está justificado. |
| Reabierto | El defecto persiste o se ha reproducido nuevamente. |
| Diferido | Su corrección ha sido aplazada justificadamente. |
| Descartado | Se determinó que el registro no corresponde con un defecto válido. |

### 15.5. Gestión mediante herramientas

Los defectos podrán gestionarse mediante:

- Trello.
- GitHub Issues.
- GitHub Projects.
- Otras herramientas seleccionadas para el proyecto.

Después de realizar una corrección deberán ejecutarse nuevamente los casos de prueba afectados y las pruebas de regresión necesarias.

---

## 16. Evidencias y resultados

Las evidencias deberán conservar información que permita respaldar los resultados reales de las pruebas.

Ubicación:

`docs/07-pruebas/evidencias/`

### 16.1. Tipos de evidencias

- Capturas de pantalla.
- Grabaciones de interacción.
- Registros de consola.
- Informes de ejecución.
- Resultados de pruebas automatizadas.
- Solicitudes y respuestas HTTP.
- Resultados de consultas a bases de datos.
- Registros de errores.
- Informes de rendimiento.
- Informes de accesibilidad.

### 16.2. Organización

Las evidencias podrán organizarse por versión y ejecución.

Ejemplo:

```text
evidencias/
└── v1.0.0/
    ├── CP-XX-registro-exitoso.png
    ├── CP-YY-codigo-duplicado.png
    ├── CP-ZZ-alerta-stock-bajo.png
    └── informe-resultados.md
```

Los identificadores mostrados son ilustrativos.

Los directorios se crearán conforme se ejecuten pruebas reales.

### 16.3. Nomenclatura

Los archivos utilizarán nombres descriptivos.

Formato:

`CP-XX-descripcion-evidencia.ext`

Cuando existan varias ejecuciones de un mismo caso podrán incorporarse identificadores adicionales o directorios por fecha.

### 16.4. Registro de resultados

Cada ejecución deberá permitir identificar:

- Caso de prueba.
- Fecha de ejecución.
- Versión evaluada.
- Entorno.
- Datos utilizados.
- Resultado esperado.
- Resultado obtenido.
- Estado.
- Evidencias relacionadas.
- Responsable.
- Observaciones.

### 16.5. Protección de información

Las evidencias no deberán contener:

- Contraseñas reales.
- Credenciales.
- Tokens de autenticación.
- Claves privadas.
- Secretos de configuración.
- Información personal innecesaria.
- Datos empresariales confidenciales.

No deberán utilizarse mockups, prototipos, capturas generadas artificialmente ni resultados ficticios como evidencia de funcionamiento del software.

---

## 17. Estrategia de pruebas de regresión

Las pruebas de regresión deberán comprobar que los cambios realizados no afecten funcionalidades previamente existentes.

Deberán considerarse especialmente cuando:

- Se implementen nuevas funcionalidades.
- Se corrijan defectos.
- Se modifiquen reglas de negocio.
- Se actualicen dependencias.
- Se refactorice el código.
- Se modifiquen estructuras de datos.
- Se incorporen servicios backend.
- Se realicen migraciones.
- Se prepare una nueva versión.

### 17.1. Funcionalidades esenciales de referencia

Para la arquitectura actual deberán considerarse:

- Acceso a la página de inicio.
- Registro de usuario.
- Inicio de sesión.
- Acceso al dashboard.
- Registro de productos.
- Consulta de productos.
- Actualización de productos.
- Eliminación de productos.
- Alertas de stock bajo.
- Persistencia.
- Cierre de sesión.

La selección de pruebas deberá considerar el impacto y riesgo del cambio realizado.

---

## 18. Automatización de pruebas e integración continua

El proyecto utiliza GitHub Actions como mecanismo de automatización.

Actualmente, las validaciones disponibles constituyen una base inicial para la integración continua.

### 18.1. Estado actual

- Validación automatizada de sintaxis JavaScript.
- Procesos de publicación mediante GitHub Actions y GitHub Pages.

Estas validaciones no garantizan por sí solas el cumplimiento de los requisitos funcionales.

### 18.2. Automatización futura

Podrán incorporarse progresivamente:

- Análisis estático de código.
- Verificación de convenciones.
- Pruebas unitarias.
- Pruebas de integración.
- Pruebas de API.
- Pruebas de interfaz.
- Pruebas E2E.
- Evaluación de cobertura de código.
- Informes automatizados.
- Validaciones previas a la integración de cambios.

### 18.3. Integración con CI/CD

La estrategia futura podrá considerar el siguiente flujo conceptual:

```text
Cambio de código
       |
       v
Control de versiones
       |
       v
Integración continua
       |
       +-- Validación de código
       +-- Pruebas automatizadas
       +-- Evaluaciones de calidad
       |
       v
Revisión de resultados
       |
       +-- Fallido --> Corregir y verificar nuevamente
       |
       +-- Aprobado --> Continuar proceso de integración
                              |
                              v
                      Despliegue autorizado
```

Este flujo representa una propuesta de evolución y no implica que todas las etapas se encuentren implementadas.

---

## 19. Estrategia de pruebas para futuras arquitecturas

### 19.1. Frontend

Deberán considerarse:

- Renderización de interfaces.
- Validación de formularios.
- Estados de componentes.
- Consumo de servicios.
- Manejo de errores.
- Estados de carga.
- Navegación.
- Accesibilidad.
- Compatibilidad.
- Diseño adaptable.

### 19.2. Backend

Deberán considerarse:

- Validaciones del lado del servidor.
- Lógica de aplicación.
- Reglas de negocio.
- Autenticación.
- Autorización.
- Gestión de sesiones.
- Manejo de excepciones.
- Consistencia de operaciones.
- Comunicación con la persistencia.

### 19.3. API REST

Los servicios deberán evaluarse considerando:

- Métodos HTTP.
- Rutas y recursos.
- Parámetros de consulta.
- Parámetros de ruta.
- Cuerpos de solicitudes.
- Formato de respuestas.
- Códigos de estado HTTP.
- Validaciones.
- Autenticación.
- Autorización.
- Manejo de errores.
- Paginación.
- Filtrado.
- Ordenamiento.
- Compatibilidad del contrato de API.

Los resultados esperados deberán establecerse mediante la especificación de la API.

### 19.4. Base de datos

Deberán considerarse:

- Claves e identificadores.
- Restricciones de unicidad.
- Integridad referencial.
- Relaciones.
- Consultas.
- Transacciones.
- Concurrencia.
- Consistencia de datos.
- Migraciones.
- Respaldo.
- Recuperación.

### 19.5. Seguridad

Deberán evaluarse los controles relacionados con:

- Protección de credenciales.
- Autenticación.
- Autorización.
- Gestión de sesiones.
- Validación de entradas.
- Control de acceso.
- Protección de comunicaciones.
- Gestión de secretos.
- Exposición indebida de información.

Las pruebas de seguridad deberán realizarse únicamente sobre entornos autorizados.

### 19.6. Operaciones empresariales

Las pruebas deberán considerar especialmente:

- Entradas y salidas de inventario.
- Disponibilidad de existencias.
- Reservas.
- Ajustes.
- Compras.
- Recepciones.
- Consumos de materias primas.
- Órdenes de producción.
- Productos terminados.
- Desperdicios.
- Traslados entre almacenes.
- Lotes y trazabilidad.
- Costos y valoración.

Los escenarios deberán derivarse de los requisitos y reglas de negocio aprobados.

### 19.7. Gestión multiempresa

Cuando se incorpore esta arquitectura deberán evaluarse:

- Pertenencia de recursos a organizaciones.
- Separación de inventarios.
- Permisos por organización.
- Selección del contexto empresarial.
- Aislamiento de consultas.
- Aislamiento de exportaciones.
- Aislamiento de archivos y recursos.
- Prevención de accesos entre organizaciones no autorizadas.
- Límites asociados con los planes del servicio.

Las pruebas deberán contemplar intentos de acceso a recursos pertenecientes a otras organizaciones.

### 19.8. Rendimiento y disponibilidad

Los escenarios futuros podrán evaluar:

- Tiempos de respuesta.
- Volumen de registros.
- Cantidad de solicitudes.
- Usuarios concurrentes.
- Utilización de recursos.
- Comportamiento bajo carga.
- Recuperación ante fallos.
- Disponibilidad del servicio.

Los objetivos cuantitativos deberán establecerse mediante los requisitos no funcionales y las condiciones de operación correspondientes.

No deberán declararse niveles de rendimiento o disponibilidad sin evidencias que los respalden.

---

## 20. Responsabilidades de calidad

La calidad del software constituye una responsabilidad compartida entre los participantes del proyecto.

| Área | Responsabilidades |
|---|---|
| Dirección del proyecto | Definir prioridades, alcance, criterios de aprobación y riesgos aceptados. |
| Frontend | Verificar interfaces, navegación, formularios, accesibilidad y experiencia de usuario. |
| Backend | Verificar servicios, API REST, validaciones, reglas de negocio y controles de acceso. |
| Base de datos | Verificar estructuras, restricciones, consultas, integridad y transacciones. |
| DevOps | Mantener entornos, automatización y validaciones de integración y despliegue. |
| QA | Planificar, ejecutar, documentar y dar seguimiento a las actividades de prueba. |

### 20.1. Responsabilidades compartidas

- Revisión de código.
- Cumplimiento de estándares.
- Verificación de criterios de aceptación.
- Pruebas de integración.
- Pruebas de regresión.
- Registro de defectos.
- Actualización de documentación.
- Conservación de evidencias.
- Identificación de riesgos.
- Mejora continua.

Durante el desarrollo individual, estas responsabilidades podrán ser asumidas por un mismo desarrollador.

La distribución definitiva deberá establecerse conforme evolucione la organización del proyecto.

---

## 21. Priorización basada en riesgos

La planificación de pruebas deberá considerar el impacto de posibles defectos sobre las operaciones del sistema.

| Área de riesgo | Posible impacto | Prioridad orientativa |
|---|---|---|
| Registro y autenticación | Imposibilidad de acceder al sistema. | Alta |
| Persistencia | Pérdida o inconsistencia de información. | Alta |
| Gestión de productos | Registros incorrectos o duplicados. | Alta |
| Existencias | Cantidades incorrectas. | Alta |
| Alertas | Identificación incorrecta de necesidades de reposición. | Alta |
| Navegación | Dificultades para acceder a funcionalidades. | Media |
| Consistencia visual | Dificultades de comprensión o interacción. | Media |
| Elementos decorativos | Defectos visuales menores. | Baja |
| Autorización empresarial futura | Acceso indebido a recursos. | Alta |
| Aislamiento multiempresa futuro | Exposición de información entre organizaciones. | Alta |
| Operaciones transaccionales futuras | Inconsistencias en movimientos y existencias. | Alta |

Las prioridades deberán revisarse según las características y riesgos de cada versión.

---

## 22. Métricas e indicadores de pruebas

Las actividades de prueba podrán evaluarse mediante indicadores que faciliten el seguimiento de la calidad.

| Indicador | Propósito |
|---|---|
| Casos planificados | Identificar la cantidad de escenarios previstos. |
| Casos ejecutados | Conocer el avance de ejecución. |
| Casos aprobados | Identificar resultados satisfactorios. |
| Casos fallidos | Identificar escenarios que requieren atención. |
| Casos bloqueados | Identificar impedimentos de ejecución. |
| Casos no ejecutados | Identificar trabajo pendiente. |
| Cobertura de requisitos | Identificar requisitos relacionados con casos de prueba. |
| Defectos abiertos | Conocer los problemas pendientes de resolución. |
| Defectos cerrados | Conocer los problemas resueltos y verificados. |
| Cobertura de código | Evaluar el código alcanzado por pruebas automatizadas cuando estén disponibles. |

### 22.1. Porcentaje de ejecución

Porcentaje de ejecución = (casos con resultado aprobado o fallido / casos planificados aplicables) × 100

Los casos bloqueados deberán registrarse de manera independiente.

### 22.2. Porcentaje de aprobación

Porcentaje de aprobación = (casos aprobados / casos con resultado aprobado o fallido) × 100

### 22.3. Cobertura documental de requisitos

Cobertura documental = (requisitos relacionados con al menos un caso de prueba / requisitos aplicables al alcance evaluado) × 100

La cobertura documental no garantiza que todos los criterios de aceptación estén cubiertos ni que las pruebas hayan sido ejecutadas satisfactoriamente.

Cuando el denominador sea cero, el indicador deberá registrarse como no aplicable.

Los indicadores deberán calcularse sobre alcances y ejecuciones claramente identificados.

---

## 23. Trazabilidad

Los casos de prueba deberán mantener relaciones con:

- Requisitos funcionales.
- Requisitos no funcionales.
- Reglas de negocio.
- Casos de uso.
- Historias de usuario.
- Criterios de aceptación.
- Defectos.
- Evidencias.
- Tareas de desarrollo.
- Versiones del producto.

La matriz de trazabilidad general se mantendrá dentro de la sección de ingeniería de requisitos.

Ubicación prevista:

`docs/02-requisitos/matriz-trazabilidad.md`

La trazabilidad permitirá identificar requisitos sin cobertura, evaluar el impacto de los cambios y consultar los resultados correspondientes.

---

## 24. Entregables de pruebas

Las actividades de prueba podrán generar los siguientes entregables:

| Entregable | Propósito |
|---|---|
| Plan de pruebas | Establecer la estrategia de verificación y validación. |
| Casos de prueba | Definir los escenarios que deberán comprobarse. |
| Datos de prueba | Establecer información controlada para la ejecución. |
| Evidencias | Respaldar resultados reales. |
| Informes de defectos | Registrar problemas identificados. |
| Informes de ejecución | Consolidar resultados de pruebas. |
| Matriz de trazabilidad | Relacionar requisitos y pruebas. |
| Scripts automatizados | Ejecutar verificaciones mediante código. |
| Informes de cobertura | Evaluar el alcance de las pruebas según criterios definidos. |

Los entregables deberán incorporarse progresivamente según las necesidades del producto.

---

## 25. Estrategia de documentación modular

Conforme aumente la cantidad de funcionalidades y pruebas, la documentación podrá organizarse mediante especificaciones independientes.

Estructura prevista:

```text
07-pruebas/
├── plan-pruebas.md
├── casos-prueba.md
│
├── modulos/
│   ├── 01-acceso-publico.md
│   ├── 02-autenticacion.md
│   ├── 03-dashboard.md
│   ├── 04-inventarios.md
│   ├── 05-movimientos.md
│   ├── 06-productos-avanzados.md
│   ├── 07-proveedores.md
│   ├── 08-compras.md
│   ├── 09-materias-primas.md
│   ├── 10-productos-terminados.md
│   ├── 11-produccion.md
│   ├── 12-almacenes.md
│   ├── 13-lotes-trazabilidad.md
│   ├── 14-costos-precios.md
│   ├── 15-reportes.md
│   ├── 16-usuarios-permisos.md
│   ├── 17-notificaciones.md
│   ├── 18-auditoria.md
│   ├── 19-integraciones.md
│   ├── 20-multiempresa.md
│   ├── 21-suscripciones.md
│   ├── 22-soporte.md
│   └── 23-experiencia-usuario.md
│
├── calidad/
│   ├── seguridad.md
│   ├── rendimiento.md
│   ├── accesibilidad.md
│   ├── compatibilidad.md
│   └── integridad-datos.md
│
├── evidencias/
│   ├── v1.0.0/
│   └── ...
│
└── informes/
    └── ...
```

Esta estructura constituye una propuesta de evolución documental.

Los archivos y directorios se crearán únicamente cuando exista una necesidad real.

El código ejecutable de pruebas automatizadas deberá organizarse dentro de la estructura técnica de la aplicación.

---

## 26. Mantenimiento del plan de pruebas

El plan deberá mantenerse actualizado conforme evolucionen los requisitos, funcionalidades, arquitectura y tecnologías utilizadas.

Durante su mantenimiento deberán respetarse los siguientes principios:

- Mantener coherencia con los requisitos.
- Respetar las reglas de negocio.
- Conservar los identificadores existentes.
- Diferenciar pruebas planificadas de pruebas ejecutadas.
- Registrar únicamente resultados reales.
- Actualizar las pruebas afectadas por modificaciones.
- Ejecutar pruebas de regresión cuando corresponda.
- Proteger la información de las evidencias.
- Evitar duplicaciones documentales.
- Mantener una nomenclatura consistente.
- Evaluar los riesgos asociados con nuevas funcionalidades.
- Incorporar automatización cuando aporte valor.
- Revisar los resultados antes de publicar nuevas versiones.
- Versionar la documentación mediante Git.
- Favorecer la mejora continua de la calidad.

---

## 27. Estado actual

**Versión funcional de referencia:** v1.0.0.

**Estrategia principal:** Pruebas funcionales manuales.

**Estado del plan:** Definido y sujeto a revisión.

**Estado de los casos de prueba:** En actualización.

**Estado de verificación:** Pendiente de consolidar los resultados y evidencias.

**Estado de automatización:** Validaciones iniciales de sintaxis mediante integración continua.

La aplicación dispone de una primera versión funcional que deberá evaluarse mediante los casos de prueba correspondientes.

Los resultados deberán registrarse durante la ejecución real de las pruebas.

Las pruebas relacionadas con futuras funcionalidades se incorporarán conforme avance el roadmap del producto.

---

## 28. Documentos relacionados

- [Casos de prueba](./casos-prueba.md)
- [Visión y alcance](../01-vision-alcance/vision-y-alcance.md)
- [Ingeniería de requisitos](../02-requisitos/README.md)
- [Requisitos funcionales](../02-requisitos/requisitos-funcionales.md)
- [Requisitos no funcionales](../02-requisitos/requisitos-no-funcionales.md)
- [Reglas de negocio](../02-requisitos/reglas-de-negocio.md)
- [Casos de uso](../03-casos-de-uso/casos-de-uso.md)
- [Historias de usuario](../04-historias-de-usuario/historias-de-usuario.md)
- [Diseño y arquitectura](../05-diseno/diseno.md)
- [Modelo de datos](../06-modelo-datos/modelo-datos.md)
- [Manual técnico](../08-manuales/manual-tecnico.md)
- [Índice general de documentación](../README.md)

---

**Gestor de Inventarios — Plan de pruebas y aseguramiento de la calidad**
