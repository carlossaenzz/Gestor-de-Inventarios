# Estándares de código — Gestor de Inventarios

## 1. Introducción

El presente documento establece los criterios técnicos que deberán orientar la escritura, organización, implementación y mantenimiento del código fuente del Gestor de Inventarios.

Su finalidad es garantizar la consistencia entre los componentes del sistema, facilitar la comprensión de las implementaciones y reducir la aparición de problemas relacionados con la complejidad, duplicación, acoplamiento y deuda técnica.

Los estándares definidos deberán aplicarse de acuerdo con las características de cada lenguaje de programación, las tecnologías utilizadas y la arquitectura vigente del proyecto.

## 2. Objetivos

- Mantener un código fuente claro, consistente y comprensible.
- Facilitar el mantenimiento correctivo y evolutivo del sistema.
- Reducir la duplicación y complejidad innecesaria.
- Promover la separación de responsabilidades.
- Facilitar la identificación, diagnóstico y corrección de errores.
- Favorecer la integración de nuevos componentes y funcionalidades.
- Establecer criterios comunes para la evaluación de la calidad del código.
- Reducir la dependencia del conocimiento individual de los desarrolladores.

## 3. Alcance

Los estándares establecidos serán aplicables al código fuente desarrollado para el Gestor de Inventarios, incluyendo los componentes actuales y aquellos que se incorporen durante su evolución.

El documento contempla criterios generales de programación y estándares específicos para las tecnologías implementadas actualmente:

- HTML.
- CSS.
- JavaScript.

Los estándares correspondientes al backend, bases de datos, servicios y demás tecnologías se incorporarán conforme sean definidos e implementados dentro del proyecto.

## 4. Estándares generales de código

### 4.1. Legibilidad y claridad

El código deberá expresar de manera comprensible su propósito y comportamiento.

Se deberán evitar implementaciones innecesariamente complejas, expresiones ambiguas y estructuras que dificulten su interpretación.

La reducción de líneas de código no deberá considerarse un criterio de calidad cuando afecte negativamente su legibilidad.

### 4.2. Formato e indentación

El código fuente deberá mantener un formato uniforme.

Se establecen los siguientes criterios:

- Utilizar cuatro espacios por nivel de indentación.
- Evitar la combinación de tabulaciones y espacios.
- Mantener una separación visual entre bloques con responsabilidades diferentes.
- Evitar espacios innecesarios al final de las líneas.
- Mantener una distribución coherente de llaves, operadores y expresiones.
- Utilizar codificación UTF-8 en los archivos de texto.

Las herramientas de formateo automático que se incorporen deberán utilizar configuraciones compartidas por el equipo.

### 4.3. Separación de responsabilidades

Cada archivo, función, componente o módulo deberá contar con una responsabilidad claramente identificable.

Se deberá evitar concentrar en una misma implementación responsabilidades que puedan gestionarse de manera independiente.

En la arquitectura actual, se procurará mantener separadas las responsabilidades relacionadas con:

- Estructura de las interfaces.
- Presentación visual.
- Manipulación del DOM.
- Validación de datos.
- Lógica de negocio.
- Gestión y persistencia de información.

### 4.4. Reutilización y duplicación de código

Se deberá evitar la duplicación innecesaria de lógica mediante la reutilización de funciones, componentes o módulos cuando resulte técnicamente conveniente.

La reutilización no deberá generar abstracciones prematuras ni dependencias que dificulten la comprensión del sistema.

Las implementaciones compartidas deberán responder a necesidades reales y mantener responsabilidades claramente definidas.

### 4.5. Complejidad

Las soluciones deberán mantener un nivel de complejidad proporcional al problema que resuelven.

Se deberá procurar:

- Reducir los niveles de anidamiento innecesarios.
- Evitar funciones con múltiples responsabilidades.
- Simplificar condiciones excesivamente complejas.
- Evitar dependencias innecesarias entre componentes.
- Eliminar implementaciones redundantes.
- Dividir procesos complejos en unidades comprensibles.

No se deberán incorporar patrones de diseño, abstracciones o paradigmas de programación únicamente por su disponibilidad tecnológica.

### 4.6. Acoplamiento y cohesión

Los componentes deberán mantener dependencias controladas y responsabilidades relacionadas entre sí.

Se procurará que las modificaciones realizadas en un componente no produzcan efectos innecesarios sobre otros elementos del sistema.

Las dependencias existentes deberán ser comprensibles y responder a necesidades funcionales o técnicas justificadas.

### 4.7. Código obsoleto y temporal

El código que haya dejado de utilizarse deberá eliminarse cuando se confirme que no existen dependencias activas.

Se deberá evitar conservar:

- Funciones sin uso.
- Variables innecesarias.
- Importaciones obsoletas.
- Bloques extensos de código comentado.
- Implementaciones experimentales sin propósito definido.
- Mensajes de depuración innecesarios.

El sistema de control de versiones permitirá consultar las implementaciones anteriores cuando sea necesario.

## 5. Estándares de HTML

### 5.1. Estructura semántica

Se deberán utilizar elementos HTML que representen adecuadamente el significado y la responsabilidad de cada sección de la interfaz.

Se priorizará el uso de elementos semánticos como:

- `header`
- `nav`
- `main`
- `section`
- `article`
- `aside`
- `footer`

La utilización de contenedores genéricos deberá responder a necesidades reales de estructura o presentación.

### 5.2. Organización del documento

Los documentos HTML deberán mantener una estructura válida, ordenada y coherente.

Se deberá garantizar:

- La correcta declaración del tipo de documento.
- La definición del idioma.
- La configuración de la codificación.
- La jerarquía lógica de encabezados.
- La correcta apertura, cierre y anidación de elementos.
- La identificación adecuada de recursos externos.

### 5.3. Accesibilidad

La construcción de interfaces deberá considerar las necesidades de diferentes usuarios y mecanismos de interacción.

Se deberán utilizar:

- Etiquetas asociadas a los campos de formularios.
- Textos alternativos adecuados para imágenes informativas.
- Elementos interactivos nativos cuando corresponda.
- Nombres accesibles para controles representados únicamente mediante iconos.
- Atributos ARIA cuando la semántica nativa no resulte suficiente.
- Una estructura que facilite la navegación mediante teclado.

Los atributos de accesibilidad no deberán utilizarse como sustituto injustificado de elementos HTML semánticos.

### 5.4. Separación de responsabilidades

Se deberá evitar incorporar estilos y lógica de programación directamente en el documento HTML cuando puedan mantenerse en archivos independientes.

Los documentos HTML deberán concentrarse principalmente en la estructura, contenido y significado de la interfaz.

## 6. Estándares de CSS

### 6.1. Metodología de organización

La organización de clases CSS deberá seguir la metodología BEM (Block, Element, Modifier), de acuerdo con las convenciones de nomenclatura establecidas por el proyecto.

Su aplicación deberá favorecer la identificación de componentes, la reutilización de estilos y la reducción de conflictos entre selectores.

### 6.2. Consistencia visual

Los estilos deberán mantener coherencia entre las diferentes interfaces del sistema.

Se deberán considerar criterios comunes relacionados con:

- Colores.
- Tipografía.
- Espaciado.
- Bordes.
- Sombras.
- Estados de interacción.
- Componentes reutilizables.

Cuando determinados valores sean compartidos por diferentes componentes, se podrá evaluar su centralización mediante propiedades personalizadas de CSS.

### 6.3. Especificidad

Se deberá mantener un nivel de especificidad controlado en los selectores.

Se evitará el uso injustificado de:

- Selectores excesivamente anidados.
- Selectores dependientes de estructuras HTML complejas.
- Identificadores utilizados únicamente para aplicar estilos.
- Declaraciones `!important`.

Las excepciones deberán responder a necesidades técnicas justificadas.

### 6.4. Diseño adaptable

Las interfaces deberán desarrollarse considerando los tamaños de pantalla y dispositivos definidos dentro de los requisitos del proyecto.

Se procurará utilizar mecanismos de distribución y dimensionamiento que faciliten la adaptación de los componentes sin comprometer su legibilidad o funcionalidad.

### 6.5. Estados de interacción

Los componentes interactivos deberán contemplar los estados correspondientes a su comportamiento.

Según las características del componente, podrán incluirse estados como:

- Estado predeterminado.
- Hover.
- Focus.
- Active.
- Disabled.
- Loading.
- Error.

La identificación de estos estados no deberá depender exclusivamente del color cuando se comunique información relevante al usuario.

## 7. Estándares de JavaScript

### 7.1. Declaración de variables

Se deberá utilizar `const` cuando una referencia no requiera reasignación y `let` cuando su valor deba modificarse.

Se evitará el uso de `var` en nuevas implementaciones, salvo que exista una necesidad técnica justificada.

Las variables deberán declararse dentro del ámbito más adecuado para su utilización.

### 7.2. Funciones

Las funciones deberán contar con un propósito identificable y una responsabilidad definida.

Se procurará:

- Evitar parámetros innecesarios.
- Mantener resultados predecibles.
- Reducir efectos secundarios no controlados.
- Validar las entradas cuando corresponda.
- Evitar dependencias injustificadas de variables globales.
- Reutilizar funciones cuando exista una necesidad real.

La elección entre funciones declaradas, expresiones de función y funciones flecha deberá responder a las características de la implementación.

### 7.3. Comparaciones y estructuras de control

Se priorizará el uso de operadores de igualdad estricta (`===` y `!==`) para evitar conversiones implícitas inesperadas.

Las estructuras condicionales deberán expresar claramente las reglas que determinan el comportamiento del sistema.

Se podrán utilizar retornos anticipados cuando permitan reducir el anidamiento y mejorar la legibilidad.

### 7.4. Manipulación del DOM

Las operaciones relacionadas con la interfaz deberán realizarse de manera controlada.

Se deberá:

- Verificar la existencia de elementos cuando su disponibilidad no esté garantizada.
- Evitar consultas repetitivas e innecesarias al DOM.
- Utilizar mecanismos apropiados para la gestión de eventos.
- Evitar la incorporación directa de contenido no confiable mediante `innerHTML`.
- Mantener separada, cuando resulte conveniente, la lógica de presentación de la lógica de negocio.

### 7.5. Validación de datos

Los datos deberán validarse antes de utilizarse en operaciones que puedan afectar el funcionamiento o la integridad del sistema.

En el contexto del Gestor de Inventarios, deberán considerarse aspectos como:

- Campos obligatorios.
- Tipos de datos.
- Valores numéricos válidos.
- Cantidades disponibles.
- Precios.
- Identificadores.
- Duplicidad de registros.
- Reglas de negocio.

Las condiciones específicas de validación deberán corresponder a los requisitos y reglas de negocio vigentes.

Las validaciones realizadas en el frontend no sustituirán las validaciones del backend cuando este sea incorporado.

### 7.6. Gestión de errores

Las implementaciones deberán contemplar los escenarios de error que puedan afectar su funcionamiento.

Se deberá evitar ocultar errores mediante bloques de captura vacíos o mecanismos que impidan identificar su origen.

Cuando corresponda, se deberán proporcionar mensajes comprensibles para el usuario y conservar información técnica suficiente para facilitar el diagnóstico.

### 7.7. Persistencia de datos

La gestión de información deberá mantenerse separada de la presentación visual cuando la arquitectura lo permita.

En la implementación actual, las operaciones relacionadas con `localStorage` deberán procurar mantener criterios comunes de almacenamiento, recuperación, actualización y eliminación de información.

Se deberán considerar posibles errores relacionados con datos inexistentes, estructuras inválidas y procesos de serialización o deserialización.

La incorporación futura de mecanismos de persistencia deberá realizarse de acuerdo con la arquitectura y los requisitos del sistema.

### 7.8. Paradigmas y patrones de programación

La incorporación de programación orientada a objetos, programación funcional, patrones de diseño u otros enfoques deberá responder a necesidades concretas del proyecto.

No será obligatorio utilizar clases, objetos especializados o abstracciones cuando una implementación más sencilla permita resolver adecuadamente el problema.

## 8. Comentarios en el código

### 8.1. Propósito de los comentarios

Los comentarios deberán complementar la comprensión del código fuente, especialmente cuando existan decisiones técnicas, restricciones, reglas de negocio o comportamientos que no resulten evidentes mediante la lectura de la implementación.

Se deberá evitar utilizar comentarios que únicamente repitan una instrucción claramente comprensible.

### 8.2. Comentarios técnicos

Se podrán utilizar comentarios para documentar:

- Decisiones de implementación.
- Reglas de negocio relevantes.
- Restricciones técnicas.
- Comportamientos no evidentes.
- Dependencias importantes.
- Soluciones temporales justificadas.

Los comentarios deberán mantenerse actualizados cuando se modifique el código relacionado.

### 8.3. Tareas pendientes

Se podrán utilizar anotaciones `TODO` para identificar mejoras o tareas pendientes directamente relacionadas con una implementación.

Ejemplo:

```javascript
// TODO: Centralizar el formato de los precios del catálogo.
```

Cuando una tarea pendiente tenga un impacto relevante en el desarrollo, deberá registrarse también en el mecanismo de seguimiento de tareas del proyecto.

Las anotaciones `TODO` no deberán sustituir la planificación ni el seguimiento de incidencias.

## 9. Dependencias y herramientas externas

La incorporación de librerías, frameworks, paquetes o servicios externos deberá responder a una necesidad técnica identificada.

Antes de incorporar una dependencia, se deberá considerar:

- Su propósito dentro del sistema.
- Las alternativas disponibles.
- Su compatibilidad con la arquitectura.
- Su mantenimiento y documentación.
- Su licencia de uso.
- Los riesgos de seguridad asociados.
- Su impacto sobre el rendimiento.
- La complejidad adicional que pueda introducir.

Se deberán evitar dependencias redundantes o innecesarias.

## 10. Verificación de la calidad del código

Antes de considerar finalizada una implementación, el desarrollador deberá comprobar que el código:

- Cumple los requisitos y reglas de negocio correspondientes.
- Mantiene una estructura comprensible.
- Respeta los estándares y convenciones aplicables.
- No introduce errores conocidos.
- Contempla los escenarios de validación necesarios.
- No contiene credenciales ni información sensible.
- No incorpora dependencias injustificadas.
- Ha sido probado de acuerdo con el alcance de la modificación.

La verificación deberá apoyarse progresivamente en herramientas de análisis estático, pruebas automatizadas e integración continua, según las necesidades y madurez del proyecto.

Los procedimientos específicos de revisión e integración se establecerán en los documentos correspondientes.

## 11. Refactorización y mejora continua

La refactorización tendrá como finalidad mejorar la estructura interna del código sin modificar su comportamiento observable previsto.

Podrá realizarse para:

- Reducir duplicaciones.
- Simplificar implementaciones.
- Mejorar la separación de responsabilidades.
- Reducir el acoplamiento.
- Facilitar el mantenimiento.
- Corregir problemas de organización.
- Reducir deuda técnica.

Las modificaciones deberán contar con las verificaciones necesarias para comprobar que las funcionalidades existentes continúan operando correctamente.

## 12. Mantenimiento de los estándares

Los estándares de código deberán mantenerse alineados con la arquitectura, las tecnologías y las necesidades reales del Gestor de Inventarios.

La incorporación de nuevos lenguajes, herramientas, componentes o mecanismos de desarrollo podrá requerir la ampliación o modificación de este documento.

Las modificaciones deberán gestionarse mediante el sistema de control de versiones del proyecto y responder a necesidades técnicas justificadas.

La finalidad de estos estándares es favorecer la calidad del software sin introducir restricciones o complejidades que no aporten valor al desarrollo.
