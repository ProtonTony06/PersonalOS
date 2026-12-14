# Personal OS — Visión del proyecto

**Documento:** PERSONAL_OS_VISION.md  
**Versión:** 0.2  
**Estado:** Aprobada
**Última actualización:** 23/11/2026

---

# 1. Introducción

Personal OS nace con la intención de construir un ecosistema operativo personal: un entorno digital propio que permita gestionar, organizar y conectar diferentes aspectos de la vida cotidiana desde un conjunto de servicios independientes e integrados.

Actualmente, gran parte de nuestra actividad digital depende de aplicaciones y plataformas externas. Utilizamos diferentes proveedores para gestionar calendarios, documentos, tareas, finanzas, comunicaciones y otros aspectos de nuestra vida.

Aunque estas herramientas resuelven necesidades concretas, también generan fragmentación, dependencia de terceros y una distribución de nuestra información entre diferentes plataformas.

Personal OS pretende ofrecer una alternativa a este modelo.

No busca convertirse simplemente en otra aplicación que reúna funcionalidades existentes, sino en un entorno digital donde el usuario tenga el control sobre sus herramientas, información, servicios e infraestructura.

La visión consiste en desarrollar progresivamente un sistema personal integrado, modular, privado y preparado para evolucionar junto con las necesidades de su usuario.

# 2. Propósito

El propósito principal de Personal OS es proporcionar al usuario un entorno digital propio desde el que pueda gestionar diferentes aspectos de su vida sin depender necesariamente de múltiples ecosistemas externos.

Para conseguirlo, el proyecto persigue cuatro grandes objetivos:

### 2.1. Centralizar sin concentrar

Reunir los diferentes servicios y herramientas bajo una experiencia común, sin convertirlos en una única aplicación monolítica.

La información y las funcionalidades estarán organizadas en servicios especializados que podrán comunicarse entre sí cuando sea necesario.

El usuario tendrá una visión general de su entorno desde un punto central, pero conservará la posibilidad de acceder directamente a cada servicio.

### 2.2. Recuperar el control digital

Reducir la dependencia de plataformas externas y proporcionar mayor autonomía sobre los datos personales.

El usuario deberá poder decidir dónde se almacena su información, cómo se procesa, quién puede acceder a ella y qué servicios externos participan en su tratamiento.

### 2.3. Conectar información y funcionalidades

Evitar que los diferentes aspectos de la vida digital funcionen como compartimentos aislados.

Los servicios deberán poder intercambiar información y colaborar entre ellos mediante mecanismos de integración definidos.

El objetivo es que la información pueda adquirir mayor utilidad cuando se relaciona con otros ámbitos.

### 2.4. Incorporar inteligencia al entorno personal

Integrar capacidades de inteligencia artificial y automatización que permitan ir más allá de la gestión manual de las aplicaciones.

Personal OS deberá evolucionar hacia un entorno capaz de comprender contexto, relacionar información, asistir al usuario y ejecutar determinadas acciones bajo condiciones y permisos definidos.

# 3. Filosofía del proyecto

Personal OS se desarrollará siguiendo una filosofía basada en los siguientes principios.

## 3.1. Soberanía digital

El usuario debe conservar el control sobre su entorno digital.

Esto implica priorizar soluciones propias y autohospedadas siempre que resulte razonable, evitando dependencias innecesarias de proveedores externos.

La soberanía digital no significa rechazar cualquier servicio externo, sino poder decidir cuándo utilizarlo y bajo qué condiciones.

Las integraciones externas deberán ser voluntarias, sustituibles y estar limitadas a los permisos necesarios.

## 3.2. Privacidad por diseño

La privacidad no debe tratarse como una funcionalidad adicional, sino como una condición presente desde el diseño de cada componente.

La información personal deberá estar protegida mediante mecanismos de autenticación, autorización y control de acceso.

El acceso a los datos deberá limitarse a las necesidades reales de cada servicio, usuario o agente.

La compartición de información nunca deberá producirse de manera implícita.

## 3.3. Modularidad e independencia

Cada servicio tendrá una responsabilidad concreta y podrá evolucionar de manera independiente.

La modularidad permitirá:

- Incorporar nuevos servicios.
- Sustituir componentes existentes.
- Actualizar funcionalidades sin afectar innecesariamente al resto.
- Mantener diferentes ciclos de desarrollo.
- Adaptar el ecosistema a nuevas necesidades.

La integración entre componentes deberá aportar valor sin generar dependencias innecesarias.

## 3.4. Simplicidad y utilidad

El objetivo no es construir un sistema complejo por el simple hecho de disponer de más funcionalidades.

Cada componente deberá responder a una necesidad real y proporcionar una utilidad clara.

Se priorizarán las soluciones comprensibles, mantenibles y sostenibles frente a complejidades técnicas que no aporten un beneficio proporcional.

## 3.5. Evolución progresiva

Personal OS no necesita estar completo desde el primer momento.

El ecosistema se construirá por fases, desarrollando y validando cada componente antes de ampliar su alcance.

Las decisiones deberán permitir una evolución a largo plazo sin obligar a implementar anticipadamente funcionalidades que todavía no son necesarias.

# 4. Modelo de funcionamiento

La experiencia de Personal OS se organizará alrededor de tres elementos principales: el usuario, la plataforma central y los servicios independientes.

## 4.1. El usuario como centro del sistema

Personal OS estará diseñado inicialmente alrededor de un usuario principal.

El sistema deberá adaptarse a sus necesidades, preferencias, información y forma de trabajar.

La experiencia deberá ser personalizable, evitando imponer una única manera de organizar o gestionar la vida digital.

El usuario mantendrá siempre la capacidad de consultar, modificar y gestionar directamente su información.

## 4.2. Aplicaciones funcionales independientes

Cada aplicación funcional resolverá un ámbito concreto de la gestión personal y será responsable de su propio dominio, lógica de negocio, reglas y datos.

Las aplicaciones podrán evolucionar de manera independiente y comunicarse mediante contratos definidos. Esta independencia funcional no obliga a implementar cada aplicación como un microservicio ni determina por sí sola su unidad de despliegue.

Es necesario distinguir las aplicaciones funcionales de las interfaces cliente desde las que el usuario accede a ellas. Una misma aplicación funcional podrá ser utilizada desde la web, desde una aplicación móvil central o desde su aplicación móvil especializada.

## 4.3. Personal OS Web: una única interfaz modular

El acceso desde escritorio se realizará mediante una única aplicación web: **Personal OS Web**. No habrá una web separada para cada aplicación funcional.

La web se organizará mediante:

- **Un Shell central**, responsable de la estructura general, navegación global e identidad visual compartida.
- **Módulos de presentación**, uno por aplicación funcional, responsables de sus propias pantallas, rutas, componentes y estado de interfaz.
- **Un Design System compartido**, que mantendrá la coherencia visual y los patrones comunes.

Los módulos de presentación serán autónomos en el ámbito de la interfaz, pero estarán integrados en una única experiencia web. No se adopta inicialmente una arquitectura de microfrontends ni una colección de webs independientes.

La capa de presentación no asumirá la lógica de negocio ni la propiedad de los datos de las aplicaciones funcionales. Consumirá las capacidades que estas expongan mediante APIs y contratos definidos.

## 4.4. Aplicaciones móviles: modelo central y especializado

La estrategia móvil para Android será distinta de la estrategia web y estará compuesta por dos niveles:

- **Aplicación móvil central Personal OS:** ofrecerá una visión general del ecosistema y permitirá consultar información y realizar operaciones básicas o rápidas de las distintas aplicaciones funcionales.
- **Aplicaciones móviles especializadas:** existirá una aplicación específica para cada dominio funcional (por ejemplo, Personal Calendar, Personal Finance, Personal Habits y Personal Projects), que proporcionará la experiencia completa y las funcionalidades especializadas de ese ámbito.

La aplicación central facilitará el acceso y las operaciones cotidianas, pero no sustituirá a las aplicaciones especializadas ni asumirá la responsabilidad funcional de los dominios. Las operaciones se realizarán a través de las capacidades de la aplicación funcional correspondiente.

El alcance exacto de las operaciones básicas de la aplicación central y de las funcionalidades de cada aplicación especializada se concretará durante el diseño de producto y de los módulos.

## 4.5. Coherencia multidispositivo

La experiencia no tiene por qué ser idéntica en todos los dispositivos, pero deberá mantener una lógica de funcionamiento común, identidad visual coherente y acceso a las mismas aplicaciones funcionales.

La estrategia de acceso queda diferenciada de la siguiente manera:

- **Escritorio:** una única Personal OS Web modular.
- **Android:** una aplicación central Personal OS y aplicaciones móviles especializadas por dominio funcional.

También se considera deseable que determinadas funcionalidades puedan utilizarse sin conexión, cuando las características del servicio lo permitan.

# 5. Los servicios como componentes del ecosistema

Personal OS se construirá mediante servicios especializados que cubrirán diferentes ámbitos de la vida digital.

La organización inicial contempla los siguientes:

## 5.1. Calendar

Gestión del tiempo, eventos, citas y calendarios.

Deberá permitir organizar compromisos personales y facilitar la relación entre el tiempo disponible y las diferentes actividades del usuario.

## 5.2. Finance

Gestión de las finanzas personales.

El objetivo será disponer de una visión organizada de ingresos, gastos, movimientos y situación económica.

## 5.3. Habits

Gestión de hábitos, rutinas y objetivos personales.

Permitirá realizar un seguimiento de las actividades recurrentes y observar su evolución.

## 5.4. Projects

Organización de proyectos, tareas y actividades.

Deberá facilitar la planificación, el seguimiento y la relación entre objetivos y acciones concretas.

## 5.5. Knowledge

Gestión del conocimiento personal.

Permitirá organizar información, notas, documentos y referencias, facilitando su consulta y recuperación.

## 5.6. AI Assistant

Capa de asistencia inteligente del ecosistema.

Permitirá consultar información, relacionar datos, interactuar con servicios y facilitar determinadas tareas mediante lenguaje natural.

La lista anterior representa una primera aproximación al ecosistema. Podrán incorporarse nuevos servicios cuando aparezcan necesidades que justifiquen su existencia.

# 6. Inteligencia artificial como capacidad transversal

La inteligencia artificial será una parte fundamental de la visión de Personal OS.

No se concibe únicamente como un chatbot o una aplicación independiente, sino como una capacidad transversal que pueda interactuar con los diferentes componentes del ecosistema.

## 6.1. Asistencia contextual

El asistente deberá poder consultar información procedente de diferentes servicios para ofrecer respuestas contextualizadas.

Por ejemplo, podrá relacionar información del calendario, los proyectos y los hábitos para ayudar al usuario a organizar su tiempo.

## 6.2. Interacción mediante lenguaje natural

El usuario deberá poder expresar determinadas necesidades mediante lenguaje natural, sin tener que navegar manualmente por diferentes aplicaciones.

Algunos ejemplos:

- Consultar los compromisos de la semana.
- Identificar tareas pendientes.
- Buscar información almacenada.
- Revisar la evolución de determinados objetivos.
- Solicitar una organización de actividades.

## 6.3. Automatización y ejecución de acciones

La IA podrá facilitar la ejecución de determinadas acciones sobre los servicios.

Los asistentes deberán poder responder consultas y ejecutar instrucciones autorizadas.

Además, dependiendo del servicio, del proyecto y de las necesidades concretas, podrán desarrollarse agentes con capacidades adicionales para anticiparse a determinadas necesidades y proponer acciones al usuario.

Esta capacidad proactiva no será una obligación universal para todos los agentes. Se incorporará cuando aporte un beneficio real.

El sistema deberá distinguir entre consultar información, proponer cambios y ejecutar acciones.

Las operaciones sensibles deberán disponer de mecanismos de confirmación y control adecuados.

## 6.4. Independencia respecto a los modelos

Los servicios deberán poder funcionar sin depender de la inteligencia artificial.

La IA será una capa de valor añadido, no una dependencia obligatoria para utilizar las funcionalidades principales.

También se buscará mantener flexibilidad respecto a los modelos utilizados, evitando que todo el ecosistema dependa exclusivamente de un proveedor.

## 6.5. Control y transparencia

El usuario deberá conocer qué información puede consultar cada agente y qué acciones está autorizado a realizar.

La inteligencia artificial deberá operar dentro de límites definidos y no disponer de acceso ilimitado al entorno personal.

# 7. Compartición y colaboración

Aunque Personal OS estará diseñado inicialmente para un usuario principal, su visión no se limita necesariamente a un entorno completamente individual.

El ecosistema deberá permitir compartir determinados recursos con otras personas cuando exista una necesidad real.

Algunos ejemplos:

- Compartir calendarios.
- Colaborar en proyectos.
- Compartir tareas o listas.
- Facilitar acceso a determinados documentos.
- Gestionar espacios de información compartidos.

La privacidad individual será el comportamiento predeterminado.

La compartición deberá ser explícita, granular y revocable.

Compartir un recurso no deberá implicar conceder acceso al resto del entorno personal.

La evolución hacia experiencias compartidas deberá realizarse sin comprometer el modelo de privacidad del usuario principal.

# 8. Infraestructura y autonomía tecnológica

Personal OS tendrá como base una infraestructura propia sobre la que se desplegarán y administrarán los diferentes servicios.

La infraestructura deberá proporcionar autonomía, flexibilidad y capacidad de evolución.

Se contempla un modelo híbrido de acceso:

- Servicios accesibles desde Internet mediante mecanismos de autenticación y protección adecuados.
- Servicios privados accesibles mediante una red privada y mecanismos de acceso remoto.

La infraestructura deberá poder crecer progresivamente conforme aumenten las necesidades del ecosistema.

No se pretende disponer de una infraestructura sobredimensionada desde el principio, sino construir una base sostenible que pueda ampliarse cuando sea necesario.

La elección de tecnologías deberá responder a criterios de utilidad, seguridad, mantenibilidad y autonomía.

# 9. Experiencia de usuario deseada

Personal OS deberá transmitir la sensación de estar utilizando un único entorno, aunque internamente esté compuesto por múltiples aplicaciones independientes.

La experiencia deberá caracterizarse por:

- Una identidad visual compartida.
- Navegación coherente entre servicios.
- Interfaces consistentes.
- Acceso rápido a la información relevante.
- Adaptación a diferentes dispositivos.
- Capacidad de personalización.
- Integración entre funcionalidades.
- Interacción tradicional y mediante inteligencia artificial.

El usuario no debería tener que conocer la complejidad interna del sistema para utilizarlo.

La arquitectura podrá ser compleja cuando sea necesario, pero la experiencia de uso deberá intentar ser sencilla.

# 10. Alcance y límites de la visión

Es importante definir qué pretende ser Personal OS y qué no pretende convertirse en él.

### Personal OS pretende ser:

- Un ecosistema digital personal integrado.
- Una alternativa propia a determinados servicios externos.
- Una plataforma modular y extensible.
- Un entorno con control sobre los datos.
- Una base para automatizaciones personales.
- Un sistema preparado para incorporar inteligencia artificial.
- Un entorno que pueda evolucionar hacia experiencias compartidas.
- Un sistema que, en el futuro, pueda permitir despliegues independientes por parte de otros usuarios.

### Personal OS no pretende ser:

- Un sistema operativo tradicional que sustituya Linux, Android o Windows.
- Una aplicación monolítica que concentre todas las funcionalidades.
- Una copia exacta de todas las plataformas comerciales existentes.
- Un sistema que dependa obligatoriamente de modelos de inteligencia artificial.
- Una infraestructura que obligue a construir desde cero cualquier servicio externo.
- Un entorno en el que los agentes tengan acceso ilimitado a la información personal.

## 10.1. Alcance inicial y posible evolución del proyecto

Personal OS nace como un proyecto de uso propio.

La prioridad inicial será construir un ecosistema funcional que responda a las necesidades del usuario principal.

Una vez que la infraestructura esté consolidada y varios servicios estén desarrollados y sean funcionales, se podrá estudiar la posibilidad de facilitar que otras personas desplieguen sus propias instancias de Personal OS.

Esta posibilidad representa una línea de evolución futura, no un objetivo inmediato.

Su viabilidad deberá estudiarse teniendo en cuenta aspectos como:

- Facilidad de instalación y configuración.
- Adaptabilidad a diferentes infraestructuras.
- Gestión independiente de los datos.
- Seguridad y aislamiento entre instancias.
- Mantenimiento y actualizaciones.
- Documentación de despliegue.

La arquitectura deberá evitar restricciones innecesarias que impidan esta evolución, sin introducir ahora complejidades que no sean necesarias para el uso propio.

# 11. Evolución a largo plazo

Personal OS se desarrollará progresivamente.

La primera etapa estará centrada en establecer los fundamentos del ecosistema y validar su arquitectura mediante el desarrollo de los primeros servicios.

A partir de ahí, se incorporarán nuevas funcionalidades, integraciones y capacidades.

La evolución prevista contempla diferentes líneas de trabajo:

### 11.1. Consolidación del núcleo

Establecer los fundamentos de identidad, navegación, integración y gestión de servicios.

### 11.2. Desarrollo de servicios

Construir progresivamente los diferentes componentes funcionales, comenzando por Calendar.

### 11.3. Integración del ecosistema

Conseguir que los servicios puedan compartir información y proporcionar una experiencia coherente.

### 11.4. Incorporación de inteligencia artificial

Desarrollar capacidades de asistencia contextual, recuperación de información y automatización.

### 11.5. Ampliación de capacidades

Explorar nuevas funcionalidades y servicios que aporten valor al entorno personal.

### 11.6. Posible despliegue independiente

Estudiar la posibilidad de que otras personas puedan instalar y mantener sus propias instancias de Personal OS.

Estas etapas representan una dirección de evolución, no un calendario cerrado ni un compromiso de implementación inmediata.

# 12. Criterios para tomar decisiones

Todas las decisiones relevantes de diseño y desarrollo deberán evaluarse teniendo presente la visión general del proyecto.

Antes de incorporar una tecnología, servicio o funcionalidad, será conveniente valorar:

1. ¿Resuelve una necesidad real?
2. ¿Encaja con la filosofía de Personal OS?
3. ¿Respeta la privacidad y el control de los datos?
4. ¿Introduce dependencias innecesarias?
5. ¿Puede integrarse sin comprometer la independencia de otros servicios?
6. ¿Es sostenible mantenerlo a largo plazo?
7. ¿Aporta suficiente valor respecto a su complejidad?

Cuando existan varias alternativas, se priorizará aquella que mejor equilibre utilidad, autonomía, seguridad y mantenibilidad.

# 13. Visión final

Personal OS aspira a convertirse en el entorno digital propio del usuario.

Un sistema donde los diferentes aspectos de su vida digital estén conectados, donde la información pueda aprovecharse de manera transversal y donde la inteligencia artificial permita interactuar con el entorno de una forma más natural y eficiente.

Un ecosistema que no dependa de una única plataforma, que pueda evolucionar con independencia y que mantenga al usuario como propietario y responsable de su información.

No se trata de construir más aplicaciones por construirlas.

Se trata de disponer de un sistema propio que permita gestionar mejor nuestra vida digital, con nuestras propias herramientas, bajo nuestras propias condiciones y con la libertad de decidir cómo queremos que evolucione.

**Personal OS: nuestro entorno digital, bajo nuestro control.**
