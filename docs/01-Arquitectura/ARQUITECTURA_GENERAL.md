# Arquitectura general de Personal OS

**Documento:** ARQUITECTURA_GENERAL.md  
**Estado:** En elaboración  
**Última actualización:** 2026-12-12

## 1. Propósito

Este documento recoge la arquitectura general de Personal OS y su evolución. Su objetivo es describir la organización lógica del ecosistema, sus capas, límites, responsabilidades y relaciones, diferenciando siempre las decisiones aprobadas de los aspectos que siguen abiertos.

No sustituye al registro central de decisiones ni a los documentos específicos de Core, servicios, comunicación o infraestructura.

## 2. Estado de la arquitectura

La arquitectura general se organiza en cinco capas lógicas. Esta estructura fue aprobada el 2026-12-12.

1. **Presentación**
2. **Entrada y perímetro**
3. **Core**
4. **Servicios funcionales**
5. **Infraestructura y persistencia**

La separación en capas es conceptual y lógica. No implica que cada capa tenga que ejecutarse en un servidor, contenedor, proceso o despliegue independiente.

La estructura está aprobada, pero la definición detallada de responsabilidades, límites, dependencias y flujos entre capas continúa pendiente de planificación.

## 3. Capas aprobadas

### 3.1. Presentación

Capa correspondiente a las interfaces mediante las que el usuario interactúa con Personal OS.

El modelo de experiencia aprobado contempla:

- Una aplicación web Personal OS unificada, implementada como una única aplicación organizada internamente por módulos. Las interfaces de los distintos servicios se integrarán en esta aplicación, en lugar de desplegarse como frontends independientes integrados mediante microfrontends.
- Una aplicación Android central Personal OS, que ofrecerá una visión general del ecosistema y permitirá consultar información y realizar operaciones básicas o rápidas de las distintas aplicaciones funcionales.
- Aplicaciones Android especializadas, una por dominio funcional, que ofrecerán la experiencia completa y las funcionalidades especializadas de su ámbito.

La aplicación central no sustituirá a las aplicaciones especializadas ni asumirá su lógica de negocio. Las operaciones que ofrezca utilizarán las capacidades de la aplicación funcional correspondiente.

El alcance concreto de las operaciones básicas de la aplicación central y de cada aplicación especializada sigue pendiente de definición.

Se mantendrá un Design System compartido para proporcionar coherencia visual entre las interfaces.

La aplicación seguirá una arquitectura interna de **Shell central + módulos autónomos** (opción B). El Shell será responsable de la estructura y navegación global de Personal OS; cada módulo funcional podrá organizar de forma autónoma sus pantallas, rutas, estado de interfaz y comunicación con las APIs correspondientes. Todos los módulos compartirán la identidad visual, el sistema de navegación global y el Design System.

Esta separación es organizativa y de código dentro de una única aplicación web: no implica aplicaciones web desplegadas por separado ni adopta microfrontends como arquitectura inicial. Tampoco convierte los servicios backend en un monolito: cada servicio conserva su lógica de negocio y la responsabilidad sobre sus datos.

La definición detallada de los límites internos de cada módulo, sus contratos, las convenciones de integración y las tecnologías de implementación sigue pendiente.

### 3.2. Entrada y perímetro

Capa que representa el acceso desde el exterior al ecosistema.

Se mantienen como decisiones aprobadas:

- Cloudflare como perímetro externo.
- Un Edge Gateway local obligatorio para el tráfico externo, el enrutamiento y la observabilidad de entrada.
- Ningún servicio interno se expondrá directamente a Internet.
- El tráfico interno entre servicios podrá circular directamente sin pasar obligatoriamente por el Edge Gateway.

Los flujos, políticas y responsabilidades detalladas de esta capa se desarrollarán posteriormente.

### 3.3. Core

Plataforma central que proporciona capacidades compartidas al ecosistema sin absorber la responsabilidad funcional de los servicios.

Se ha aprobado que el Core incluya las siguientes capacidades:

- **Identity**
- **Access**
- **Configuration**
- **Observability**

La pertenencia de estas capacidades al Core está aprobada. Su arquitectura interna, límites, interfaces, responsabilidades y posible distribución de despliegue siguen pendientes de planificación.

### 3.4. Servicios funcionales

Capa que agrupa los servicios especializados responsables de sus respectivos dominios funcionales y de sus datos.

Se mantiene el principio aprobado de que cada servicio conserva la responsabilidad sobre su lógica y sus datos. La independencia funcional no obliga a desplegar cada módulo como un microservicio separado.

Entre los servicios contemplados se encuentran:

- Calendar
- Finance
- Habits
- Projects
- Knowledge
- AI Assistant

**Calendar será el primer servicio funcional independiente que se desarrollará.**

El alcance y la arquitectura interna de cada servicio se definirán en su documentación específica.

### 3.5. Infraestructura y persistencia

Capa que representa los fundamentos de ejecución y persistencia que soportan el ecosistema.

Su alcance conceptual incluye infraestructura de ejecución, almacenamiento y persistencia, bases de datos y capacidades compartidas de infraestructura.

La ubicación lógica, propiedad, responsabilidades y relaciones de componentes concretos —incluidos Event Bus y Backup Manager— deberán desarrollarse respetando las decisiones ya aprobadas y los asuntos que todavía requieren verificación.

No se establece aquí ninguna tecnología adicional ni una topología de despliegue.

## 4. Principios arquitectónicos relacionados

- Personal OS tendrá un Core compartido y servicios funcionales responsables de su lógica y sus datos.
- No se impondrá una arquitectura de microservicios por módulo.
- La experiencia web será unificada mediante una única aplicación organizada por módulos, aunque los servicios mantengan independencia funcional.
- Los datos pertenecen al servicio responsable.
- Los agentes no accederán directamente a las bases de datos de los servicios.
- La arquitectura se concretará progresivamente, aprobando las decisiones antes de incorporarlas como definitivas.

## 5. Aspectos pendientes

La aprobación de las cinco capas no cierra todavía los siguientes aspectos:

- Responsabilidades exactas y límites de cada capa.
- Dependencias permitidas y prohibidas entre capas.
- Flujos de petición, respuesta y eventos entre capas.
- Interfaces y contratos entre Core y servicios funcionales.
- Ubicación lógica y responsabilidades de las capacidades transversales.
- Relación entre infraestructura compartida y recursos propiedad de cada servicio.
- Topología física y distribución de despliegue.

Estos asuntos se resolverán durante el bloque de Arquitectura general y los bloques posteriores del roadmap.

## 6. Trazabilidad

| Decisión | Estado | Fecha |
|---|---|---|
| Organización lógica en cinco capas | APPROVED | 2026-12-12 |
| Pertenencia de Identity, Access, Configuration y Observability al Core | APPROVED | Acuerdo previo; confirmado en la planificación actual |
| Calendar como primer servicio funcional independiente | APPROVED | Acuerdo previo; confirmado en la planificación actual |
| Aplicación web única y modular, con Shell central y módulos autónomos (opción B), sin microfrontends como modelo inicial | APPROVED | 2026-12-12 |
| Responsabilidades y límites detallados de las capas | PENDING | — |
| Flujos y dependencias entre capas | PENDING | — |

El registro central y actualizado de decisiones se mantiene en `docs/06-Planificación/DECISION_REGISTER.md`.
