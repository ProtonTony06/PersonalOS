# Personal OS

**Un ecosistema personal de servicios, herramientas y automatizaciones bajo nuestro propio control.**

Personal OS es un proyecto orientado al desarrollo de un entorno digital personal, modular e integrado, que permita centralizar y gestionar diferentes aspectos de la vida cotidiana desde una única plataforma.

El objetivo es construir una alternativa propia a los ecosistemas digitales tradicionales, reduciendo la dependencia de servicios externos y proporcionando mayor control sobre nuestros datos, privacidad e infraestructura.

El proyecto combina servicios independientes, una plataforma central de acceso, una identidad compartida y una futura capa de inteligencia artificial capaz de interactuar con los diferentes componentes del ecosistema.

---

## 1. Visión general

Actualmente utilizamos diferentes aplicaciones para gestionar nuestras actividades personales: calendarios, finanzas, tareas, proyectos, documentos, conocimientos y comunicaciones.

Estas herramientas suelen funcionar de manera independiente, distribuyendo nuestra información entre diferentes plataformas, cuentas y proveedores.

Personal OS pretende resolver esta fragmentación mediante un ecosistema integrado en el que cada servicio tenga una responsabilidad concreta, pero pueda comunicarse con los demás cuando sea necesario.

La idea no es construir una única aplicación que contenga todas las funcionalidades, sino desarrollar un conjunto de servicios especializados que compartan una infraestructura y una experiencia de uso coherentes.

## 2. Objetivos del proyecto

Los principales objetivos de Personal OS son:

- **Autonomía digital:** disponer de servicios propios y reducir la dependencia de proveedores externos.
- **Privacidad y control:** mantener el control sobre los datos personales y decidir dónde se almacenan y cómo se utilizan.
- **Modularidad:** desarrollar servicios independientes que puedan evolucionar, sustituirse o ampliarse sin afectar innecesariamente al resto del ecosistema.
- **Integración:** permitir que los diferentes servicios compartan información y funcionalidades mediante interfaces y mecanismos de comunicación definidos.
- **Accesibilidad:** ofrecer una experiencia coherente desde diferentes dispositivos, principalmente escritorio y Android.
- **Automatización:** reducir tareas repetitivas mediante procesos automáticos e integraciones entre servicios.
- **Inteligencia artificial:** incorporar agentes y asistentes capaces de utilizar información y funcionalidades del ecosistema de forma controlada.

## 3. Ecosistema de servicios

Personal OS estará compuesto por diferentes servicios especializados.

Entre los servicios contemplados inicialmente se encuentran:

| Servicio | Responsabilidad |
|---|---|
| Calendar | Gestión de eventos, citas y calendarios. |
| Finance | Gestión de finanzas personales y seguimiento económico. |
| Habits | Seguimiento de hábitos y rutinas. |
| Projects | Organización y seguimiento de proyectos y tareas. |
| Knowledge | Gestión de notas, documentos y conocimiento personal. |
| AI Assistant | Asistencia inteligente, interacción con servicios y automatizaciones. |

Esta relación representa el alcance previsto inicialmente, no una lista cerrada de funcionalidades ni una obligación de desarrollar todos los servicios desde el principio.

Cada servicio tendrá su propia lógica, gestión de datos y ciclo de desarrollo.

## 4. Arquitectura conceptual

La arquitectura de Personal OS se basa en varios componentes que trabajan conjuntamente.

### 4.1. Aplicaciones funcionales independientes

Personal OS estará compuesto por aplicaciones funcionales especializadas (por ejemplo, Calendar, Finance, Habits, Projects y Knowledge).

Cada aplicación será responsable de su propio dominio, funcionalidad, lógica de negocio, reglas y datos. Deberá poder evolucionar sin generar dependencias innecesarias respecto a las demás aplicaciones.

Esta independencia es funcional y arquitectónica: no obliga a que cada aplicación se implemente como un microservicio ni a que tenga un despliegue independiente. La distribución técnica y de despliegue se decidirá durante el diseño de la arquitectura.

Es importante distinguir estas aplicaciones funcionales de los clientes desde los que se utilizan (web y móvil). Una aplicación funcional puede disponer de más de una interfaz cliente.

### 4.2. Personal OS Web: una única web modular

El acceso desde escritorio se realizará mediante una única aplicación web: **Personal OS Web**. No habrá una web independiente para cada aplicación funcional.

Personal OS Web tendrá una estructura modular formada por:

- **Shell central:** gestionará la estructura general, navegación global, identidad visual y elementos compartidos.
- **Módulos de presentación:** cada aplicación funcional tendrá su propio módulo de interfaz, con sus pantallas, rutas, componentes, estado de interfaz e integración con las APIs correspondientes.
- **Design System compartido:** proporcionará componentes, patrones y criterios visuales comunes.

Los módulos de presentación podrán evolucionar de forma autónoma en el ámbito de la interfaz, pero formarán parte de una experiencia web única y coherente. No se adopta una arquitectura de microfrontends ni webs independientes como planteamiento inicial.

Los módulos de presentación no sustituyen ni contienen la responsabilidad de negocio de las aplicaciones funcionales. La interfaz consume las capacidades que estas exponen mediante sus contratos.

### 4.3. Aplicaciones móviles: aplicación central y aplicaciones especializadas

La estrategia móvil será diferente de la web. Android contará con:

- **Aplicación móvil central Personal OS:** ofrecerá una visión general del ecosistema y permitirá consultar información y realizar operaciones básicas o rápidas de las distintas aplicaciones funcionales.
- **Aplicaciones móviles especializadas:** habrá una aplicación específica para cada módulo o dominio funcional (por ejemplo, Personal Calendar, Personal Finance, Personal Habits y Personal Projects). Estas aplicaciones ofrecerán la experiencia completa y las funcionalidades especializadas de su ámbito.

La aplicación central no reemplazará a las aplicaciones especializadas ni asumirá su lógica de negocio. Las operaciones que ofrezca se realizarán utilizando las capacidades de la aplicación funcional correspondiente.

La lista exacta de operaciones básicas de la aplicación central y el alcance de cada aplicación móvil especializada se concretarán durante el diseño de producto y de cada módulo.

### 4.4. Identidad compartida

Se contempla un sistema de identidad común que permita autenticarse una sola vez y acceder a las diferentes aplicaciones y clientes de Personal OS.

La arquitectura contempla OpenID Connect (OIDC) como mecanismo de referencia para la autenticación compartida.

Cada aplicación funcional conservará sus propios mecanismos de autorización y control de acceso según sus necesidades, coordinados con las capacidades comunes de Personal OS.

### 4.5. Comunicación e integración

Las aplicaciones funcionales podrán comunicarse mediante interfaces y APIs definidas.

Los diferentes clientes (web y móviles) consumirán las capacidades de las aplicaciones funcionales mediante contratos definidos, evitando duplicar o trasladar la lógica de negocio a las interfaces.

El objetivo es evitar dependencias innecesarias y permitir integraciones controladas entre componentes. La forma definitiva de comunicación y los contratos entre aplicaciones se definirán durante el diseño de la arquitectura.

## 5. Acceso y dispositivos

Personal OS estará diseñado principalmente para dos entornos:

- **Escritorio:** una única Personal OS Web modular, con un Shell central y módulos de presentación para las distintas aplicaciones funcionales.
- **Android:** una aplicación central Personal OS para información general y operaciones básicas, junto con aplicaciones móviles especializadas para cada dominio funcional.

Se buscará mantener una experiencia coherente entre ambos entornos, adaptando la interfaz y las funcionalidades a las características de cada dispositivo.

También se estudiará el funcionamiento sin conexión para aquellas funcionalidades que lo permitan y que realmente se beneficien de ello.

## 6. Infraestructura y acceso remoto

El proyecto contempla una infraestructura propia como base para alojar y gestionar los diferentes servicios.

Se plantea un modelo de acceso híbrido:

- **Servicios públicos autenticados:** servicios accesibles desde Internet mediante conexiones seguras y mecanismos de autenticación.
- **Servicios privados:** componentes restringidos a la red privada, utilizando Tailscale como solución de acceso remoto.

La exposición de cada servicio dependerá de su naturaleza, necesidades y requisitos de seguridad.

La infraestructura deberá permitir desplegar, actualizar, supervisar y mantener los diferentes componentes de manera independiente.

## 7. Inteligencia artificial y automatización

La inteligencia artificial será una de las capacidades transversales de Personal OS.

El objetivo es disponer de un asistente capaz de interactuar con los diferentes servicios, consultar información y ejecutar determinadas acciones cuando tenga los permisos correspondientes.

Entre las posibilidades que se estudiarán se encuentran:

- Consultar información de diferentes servicios.
- Crear y modificar eventos.
- Consultar tareas y proyectos.
- Analizar información personal.
- Automatizar procesos entre servicios.
- Facilitar la búsqueda y recuperación de información.
- Coordinar agentes especializados.

La integración de inteligencia artificial deberá respetar los permisos, la privacidad y las políticas de seguridad del ecosistema.

No se pretende que los agentes tengan acceso ilimitado a toda la información personal.

## 8. Principios de diseño

El desarrollo de Personal OS seguirá una serie de principios:

1. **Modularidad:** cada componente debe tener una responsabilidad bien definida.
2. **Independencia:** los servicios deben poder funcionar y evolucionar sin depender innecesariamente de otros.
3. **Privacidad por diseño:** la protección de los datos debe contemplarse desde el inicio.
4. **Seguridad:** autenticación, autorización y comunicación segura serán elementos fundamentales.
5. **Interoperabilidad:** favorecer estándares y mecanismos de integración que eviten dependencias propietarias.
6. **Mantenibilidad:** priorizar soluciones comprensibles, documentadas y sostenibles.
7. **Evolución progresiva:** desarrollar el ecosistema por fases, validando cada componente antes de ampliar su alcance.

## 9. Estado actual y desarrollo

Personal OS se encuentra en una fase de planificación y diseño.

El desarrollo se realizará progresivamente, comenzando por los fundamentos arquitectónicos y construyendo los servicios de manera independiente.

El calendario será el primer servicio que se desarrollará como componente independiente, y servirá para validar las decisiones de arquitectura, identidad, integración y experiencia de usuario.

La migración desde los servicios externos actuales se realizará de forma gradual, evitando interrupciones y permitiendo validar las alternativas propias antes de sustituir las herramientas existentes.

## 10. Documentación

La documentación del proyecto se organizará por áreas para facilitar su mantenimiento y evolución.

| Área | Contenido |
|---|---|
| Visión | Objetivos, filosofía y dirección del proyecto. |
| Arquitectura | Diseño general, componentes y principios técnicos. |
| Servicios | Documentación funcional y técnica de cada servicio. |
| IA y agentes | Integración de inteligencia artificial y automatizaciones. |
| Infraestructura | Despliegue, alojamiento y administración. |
| Seguridad | Identidad, permisos, privacidad y protección. |
| Decisiones | Registro de decisiones arquitectónicas y técnicas. |
| Roadmap | Planificación y evolución del proyecto. |

La documentación se actualizará conforme se investiguen alternativas, se debatan propuestas y se cierren decisiones.

Las propuestas y decisiones pendientes deberán distinguirse de las decisiones ya aprobadas.

---

## 11. Filosofía del proyecto

Personal OS no pretende ser una simple colección de aplicaciones autohospedadas.

Su propósito es construir un entorno digital propio, en el que los diferentes servicios trabajen conjuntamente y proporcionen una experiencia integrada, manteniendo al mismo tiempo su independencia.

El usuario debe tener el control sobre su información, sus herramientas y la infraestructura que las hace posibles.

**Un sistema propio, modular, privado y preparado para evolucionar junto a las necesidades de su usuario.**
