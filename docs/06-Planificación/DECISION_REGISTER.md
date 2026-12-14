# Decision Register — Personal OS

> Registro central de decisiones arquitectónicas y de producto de Personal OS.
>
> Este documento distingue las decisiones aprobadas de las propuestas y de los asuntos cuya formulación o aprobación histórica todavía debe verificarse. No sustituye a los documentos de arquitectura ni a las especificaciones detalladas.

## 1. Propósito y reglas

El registro mantiene trazabilidad sobre las decisiones que condicionan el diseño y la evolución de Personal OS.

### Estados

| Estado | Significado |
|---|---|
| `APPROVED` | Decisión aprobada explícitamente. |
| `PROPOSED` | Propuesta planteada, todavía no aprobada. |
| `PENDING` | Asunto abierto que requiere análisis o una decisión futura. |
| `NEEDS_VERIFICATION` | Existe evidencia en resúmenes o conversaciones anteriores, pero falta verificar la formulación o aprobación original. |

### Criterios de mantenimiento

- No se asignarán identificadores retrospectivos a decisiones que no tengan uno verificable.
- Se conservarán los identificadores existentes cuando estén documentados, como los de las decisiones REST.
- Una decisión no se considerará aprobada por el mero hecho de aparecer en una propuesta o en un resumen.
- Las decisiones podrán ampliarse o sustituirse; cualquier cambio deberá conservar la trazabilidad y explicar qué se modifica.
- Las fechas solo se indicarán cuando exista una referencia conocida. Una fecha de registro no implica por sí sola la fecha de aprobación.
- Toda decisión aprobada durante la planificación deberá reflejarse en este registro y, cuando corresponda, en el documento de arquitectura o especificación afectado. Las propuestas y asuntos pendientes también deberán mantenerse identificados para facilitar la continuidad entre sesiones.

## 2. Decisiones aprobadas

### 2.1 Visión y arquitectura general

| Referencia | Área | Decisión | Estado | Fecha / evidencia |
|---|---|---|---|---|
| `PERSONAL_OS_VISION.md` v0.2 | Visión | La visión general de Personal OS queda aprobada como ecosistema digital personal, privado y modular. | `APPROVED` | 2026-11-23 |
| — | Arquitectura | Personal OS tendrá un Core compartido y servicios funcionales con responsabilidad sobre su lógica y sus datos. | `APPROVED` | Acuerdos de arquitectura; ampliar trazabilidad documental. |
| — | Modularidad | La independencia funcional de un módulo no obliga a desplegarlo como microservicio independiente. No se forzará una arquitectura de microservicios por módulo. | `APPROVED` | Acuerdo arquitectónico recuperado. |
| — | Experiencia web | Personal OS Web será una única aplicación web organizada mediante un Shell central y módulos de presentación autónomos por aplicación funcional. El Shell gestionará la estructura y navegación global; cada módulo organizará sus pantallas, rutas, componentes, estado de interfaz e integración con las APIs de su aplicación funcional. Se compartirán identidad visual, navegación global y Design System. No se adoptan microfrontends ni webs independientes como arquitectura inicial. | `APPROVED` | Aprobación explícita de la opción B; 2026-12-12. |
| — | Clientes móviles | Android contará con una aplicación central Personal OS, destinada a ofrecer una visión general y operaciones básicas o rápidas de las distintas aplicaciones funcionales, y con aplicaciones móviles especializadas, una por dominio funcional, que proporcionarán la experiencia completa de cada ámbito. La aplicación central no sustituirá la lógica de negocio ni la responsabilidad de las aplicaciones especializadas. | `APPROVED` | Confirmación explícita del usuario; 2026-12-14. |
| — | Separación entre negocio y presentación | Las aplicaciones funcionales son responsables de sus dominios, lógica de negocio, reglas y datos. Los módulos de presentación web y los clientes móviles son interfaces de acceso que consumen las capacidades de esas aplicaciones; no constituyen por sí mismos los dominios de negocio. La independencia funcional no obliga a utilizar microservicios ni despliegues independientes. | `APPROVED` | Aclaración y confirmación explícita del usuario; 2026-12-14. |
| — | Identidad visual | Se compartirá un Design System para mantener coherencia entre las interfaces. | `APPROVED` | Acuerdo arquitectónico recuperado. |
| — | Datos | Los datos pertenecen al servicio responsable; los agentes no accederán directamente a las bases de datos de los servicios. | `APPROVED` | Acuerdo recogido en auditoría de conversaciones. |
| — | Arquitectura general | Personal OS se organizará en cinco capas lógicas: Presentación, Entrada y perímetro, Core, Servicios funcionales e Infraestructura y persistencia. La separación no implica despliegues independientes por capa. | `APPROVED` | Aprobación explícita en conversación; 2026-12-12. |
| — | Capa de Presentación | La capa de Presentación proporciona las interfaces de interacción, gestiona la experiencia y el estado visual de los clientes, recoge las acciones del usuario y consume las capacidades del ecosistema mediante contratos definidos. Puede contener lógica de presentación e interacción, pero no lógica de negocio, propiedad de datos, autenticación central ni decisiones de autorización. | `APPROVED` | Aprobación explícita del usuario; 2026-12-14. |
| — | Capa de Entrada y perímetro | La capa de Entrada y perímetro protege y controla los puntos de entrada externos al ecosistema y dirige el tráfico entrante hacia los servicios autorizados. El Edge Gateway local será obligatorio para el tráfico externo; las comunicaciones entre servicios internos podrán realizarse directamente, sujetas a las políticas de red y seguridad. Esta capa no será la autoridad de identidad ni de autorización funcional. | `APPROVED` | Aprobación explícita del usuario; 2026-12-14. |
| — | Core | Las capacidades de Identity, Access, Configuration y Observability formarán parte del Core. Esta decisión fija su pertenencia conceptual, no su arquitectura interna ni su distribución de despliegue. | `APPROVED` | Acuerdo explícito confirmado en la planificación actual; 2026-12-12. |
| — | Servicios | Calendar será el primer servicio funcional independiente que se desarrollará. | `APPROVED` | Confirmación explícita del usuario; 2026-12-12. |

### 2.2 Infraestructura, exposición y comunicación

| Referencia | Área | Decisión | Estado | Fecha / evidencia |
|---|---|---|---|---|
| — | Perímetro | Cloudflare actuará como perímetro externo para DNS, protección perimetral, TLS externo y Tunnel. | `APPROVED` | 2026-11-24 |
| — | Edge Gateway | Se utilizará un Edge Gateway local obligatorio para el tráfico externo, el enrutamiento y la observabilidad de entrada. | `APPROVED` | 2026-11-24 |
| — | Exposición | Ningún servicio interno se expondrá directamente a Internet. | `APPROVED` | 2026-11-24 |
| — | Tráfico interno | La comunicación entre servicios internos podrá realizarse directamente, sin pasar obligatoriamente por el Edge Gateway. | `APPROVED` | 2026-11-24 |
| — | Despliegue | El modelo de despliegue será híbrido sobre Proxmox. | `APPROVED` | Acuerdo arquitectónico recuperado. |
| — | Comunicación | REST será el mecanismo síncrono principal; los eventos se utilizarán cuando el caso lo requiera. MCP se contempla para interacción con agentes. | `APPROVED` | Principio general aprobado; contratos y detalles pendientes. |
| — | Event Bus | Se contará con un Event Bus compartido desde la primera etapa. | `APPROVED` | Acuerdo recogido en auditoría de conversaciones; tecnología y diseño detallado pendientes. |

### 2.3 Eventos e idempotencia

| Referencia | Área | Decisión | Estado | Fecha / evidencia |
|---|---|---|---|---|
| — | Eventos | Los eventos de dominio seguirán el modelo CloudEvents y representarán hechos ocurridos, por ejemplo `calendar.event.created`. | `APPROVED` | Acuerdo arquitectónico recuperado. |
| — | Idempotencia | Todos los consumidores implementarán el patrón Inbox para evitar procesar varias veces el mismo evento. | `APPROVED` | Acuerdo recogido en auditoría de conversaciones. |
| — | Reintentos de entrega | Un reintento de entrega conserva el mismo identificador CloudEvents `id`, la correlación, la causalidad y el payload. Los intentos se registran como metadatos de entrega/observabilidad, no como eventos nuevos. | `APPROVED` | Acuerdo arquitectónico recuperado. |
| — | Reintentos de negocio | Un reintento de una operación de negocio constituye una nueva ejecución y sigue sus propias reglas. | `APPROVED` | Acuerdo arquitectónico recuperado. |

### 2.4 Identidad, autorización y seguridad

| Referencia | Área | Decisión | Estado | Fecha / evidencia |
|---|---|---|---|---|
| — | Autenticación | Core Identity será el proveedor principal de autenticación OIDC y SSO de Personal OS. | `APPROVED` | 2026-11-23; formulación detallada por consolidar. |
| — | Identidades | Core Identity contemplará identidades humanas y técnicas, con modelos y ciclos de vida diferenciados. | `APPROVED` | Acuerdo recuperado; verificar formulación original. |
| — | Autorización | La autorización se separará conceptualmente de la autenticación; Core Access cubrirá la capacidad común de autorización. | `APPROVED` | Acuerdo conceptual; límites y políticas pendientes. |
| — | Alta de usuarios | No habrá registro público. El alta será controlada y el primer Root Admin se establecerá mediante bootstrap. | `APPROVED` | Acuerdo recogido en auditoría de conversaciones. |
| — | Ciclo de vida de cuentas | Se contemplan los estados `PENDING_ACTIVATION`, `ACTIVE`, `SUSPENDED`, `DEACTIVATED` y `DELETED`. | `APPROVED` | Acuerdo recogido en auditoría de conversaciones. |
| — | Eliminación | La eliminación será lógica, con una retención predeterminada de 30 días y configurable. | `APPROVED` | Acuerdo recogido en auditoría de conversaciones. |

### 2.5 API REST

Las siguientes decisiones fueron aprobadas el 2026-11-24. Se conservan sus identificadores existentes.

| Referencia | Decisión | Estado | Fecha |
|---|---|---|---|
| `REST-02` | Convención de rutas: minúsculas, recursos en plural, palabras compuestas separadas por guiones, identificadores dentro de la ruta, evitar verbos de acción y prefijo `/api/v1`. | `APPROVED` | 2026-11-24 |
| `REST-04` | Paginación por cursor como mecanismo principal; offset permitido; límite predeterminado 20 y máximo 100; filtros mediante query parameters, orden mediante `sort`, cursores opacos y metadatos `pagination`. | `APPROVED` | 2026-11-24 |
| `REST-05A` | Modelo híbrido de errores comunes y específicos. `message` es obligatorio y descriptivo; los clientes interpretan `code`; catálogo común en Core y códigos específicos por servicio. | `APPROVED` | 2026-11-24 |
| `REST-05B.3` | Cada código de error interno tendrá un estado HTTP predeterminado. Las excepciones solo se permiten si están justificadas por el contexto semántico y documentadas. | `APPROVED` | 2026-11-24 |
| `REST-05B.9` | Las respuestas de error con cuerpo JSON incluirán `Content-Type: application/json` y `Cache-Control: no-store`. Se incluirán `X-Request-ID`, `X-Correlation-ID` y `X-Error-ID` cuando exista el valor correspondiente. | `APPROVED` | 2026-11-24 |

Notas complementarias de REST:

- Asociaciones HTTP iniciales: `VALIDATION_ERROR` → 400, `AUTHENTICATION_REQUIRED` → 401 y `PERMISSION_DENIED` → 403.
- En `REST-05A`, `meta.request_id` y `timestamp` se recogieron como elementos propuestos obligatorios, y `pagination` para respuestas de colecciones. Su estado individual debe verificarse antes de elevarlos a decisiones aprobadas.
- La obligatoriedad y semántica de `correlation_id` en el cuerpo de respuesta no se considera cerrada por este registro.

## 3. Decisiones o acuerdos que requieren verificación

Los siguientes puntos aparecen en auditorías o resúmenes de conversaciones anteriores, pero se debe recuperar o comprobar la formulación y aprobación original antes de tratarlos como decisiones formalmente cerradas.

| Área | Punto por verificar | Estado | Observaciones |
|---|---|---|---|
| Eventos | Uso de `correlation_id` por operación lógica y `causation_id` para el evento causal. | `NEEDS_VERIFICATION` | La auditoría previa lo recoge como acuerdo; falta consolidar el contrato exacto. |
| Eventos | Metadatos `source`, `initiatedby` y `performedby` para distinguir emisor técnico, iniciador y ejecutor efectivo. | `NEEDS_VERIFICATION` | Verificar nombres exactos, formato y semántica. |
| Identidad técnica | UUID inmutable y nombre legible para identificar servicios o identidades técnicas. | `NEEDS_VERIFICATION` | El principio está recogido; faltan detalles y evidencia original. |
| Identidad técnica | Credenciales, tokens y mecanismos de revocación para identidades técnicas. | `NEEDS_VERIFICATION` | Capacidades contempladas; diseño técnico pendiente. |
| Seguridad | Aplicación del mínimo privilegio y segmentación de red como principios obligatorios. | `NEEDS_VERIFICATION` | Recuperar formulación y alcance aprobados. |
| Secretos | Modelo híbrido de Secret Manager. | `NEEDS_VERIFICATION` | Acuerdo citado en resúmenes; falta concretar alcance y responsabilidades. |
| Backups | Backup Manager coordinador, con responsabilidad distribuida por servicio sobre sus datos y recuperación. | `NEEDS_VERIFICATION` | El principio está recogido; políticas operativas pendientes. |
| Observabilidad | Servicio independiente de observabilidad, con Grafana, Loki, SDK común y OpenTelemetry. | `NEEDS_VERIFICATION` | Confirmar alcance aprobado y componentes definitivos. |

## 4. Propuestas y asuntos pendientes

| Área | Asunto | Estado | Qué falta decidir |
|---|---|---|---|
| Core | Límites exactos del Core, componentes y responsabilidades. | `PENDING` | Definir catálogo, límites y relación entre Core Services y módulos. |
| Presentación | Límites internos detallados de los módulos de presentación web, contratos y convenciones de integración, distribución de funcionalidades y tecnologías de implementación. | `PENDING` | Concretar estos aspectos respetando el Shell central y los módulos de presentación autónomos aprobados. |
| Clientes móviles | Alcance concreto de las operaciones básicas de la aplicación central y funcionalidades incluidas en cada aplicación móvil especializada. | `PENDING` | Definir el catálogo funcional de cada cliente sin duplicar la lógica de negocio de las aplicaciones funcionales. |
| Arquitectura general | Responsabilidades y límites detallados de las cinco capas, dependencias permitidas y flujos entre ellas. | `PENDING` | Desarrollar el documento `docs/01-Arquitectura/ARQUITECTURA_GENERAL.md` y aprobar cada definición. |
| Identity | Diseño detallado de Core Identity y del dominio Personal Identity. | `PENDING` | Completar planificación antes de redactar documentación definitiva de Personal Identity. |
| Access | Modelo de roles, permisos, políticas y autorización por servicio. | `PENDING` | Definir responsabilidades comunes y específicas. |
| Event Bus | Tecnología del Event Bus: RabbitMQ frente a NATS JetStream. | `PENDING` | Comparar y seleccionar tecnología. No hay tecnología elegida en este registro. |
| Eventos | Contratos, versionado, publicación, suscripción y permisos de suscripción. | `PENDING` | Definir reglas y gobernanza. |
| Infraestructura | Tecnologías y topología concretas de despliegue y comunicación. | `PENDING` | Concretar decisiones de implementación respetando los principios aprobados. |
| Observabilidad | OpenTelemetry Collector y configuración operativa. | `PENDING` | Definir despliegue, pipelines, retención y alertas. |
| Backups | Horarios, destinos, retención, pruebas de restauración, RPO y RTO. | `PENDING` | Establecer políticas y objetivos de recuperación. |
| IA | AI Orchestrator, límites de actuación y autorización de herramientas. | `PENDING` | Diseñar arquitectura y controles. |
| Descubrimiento | Registro/descubrimiento híbrido de servicios. | `PROPOSED` | Evaluar necesidad y aprobar o descartar. |
| Core | Workflow Engine y Scheduler centralizados. | `PROPOSED` | Evaluar alcance, alternativas y necesidad de centralización. |
| Auditoría | Capacidad o servicio de Audit. | `PENDING` | Definir modelo, eventos auditables, retención y acceso. |

## 5. Criterios de interpretación y límites conocidos

- La existencia de un Event Bus compartido está recogida como aprobada; esto **no** significa que RabbitMQ, NATS JetStream u otra tecnología esté seleccionada.
- REST y eventos son principios de comunicación acordados; los contratos completos de APIs y eventos siguen pendientes.
- Core Identity y Core Access deben mantener separadas autenticación y autorización. La distribución exacta de responsabilidades y políticas todavía debe completarse.
- La arquitectura modular no implica que cada aplicación funcional o módulo de presentación tenga que ser un microservicio o un despliegue independiente.
- No deben confundirse las aplicaciones funcionales (dominios de negocio y datos) con sus clientes: Personal OS Web es una única web modular; Android tendrá una aplicación central y aplicaciones móviles especializadas por dominio.
- La estructura documental local acordada es:

  ```text
  docs/
  ├── 00-Visión/
  ├── 01-Arquitectura/
  ├── 02-Servicios/
  ├── 03-Inteligencia_Artificial/
  ├── 04-Infraestructura/
  ├── 05-Proyectos_Relacionados/
  └── 06-Planificación/
  ```

- El README puede describir áreas conceptuales sin que estas tengan que coincidir exactamente con las carpetas físicas.

## 6. Mantenimiento

Cada nueva decisión deberá registrarse después de su aprobación explícita. Cuando se revise una decisión existente, se actualizará su estado y se dejará constancia del motivo y de la referencia que respalda el cambio.

Este registro es una primera consolidación de la evidencia disponible. Los elementos marcados como `NEEDS_VERIFICATION` no deben utilizarse como decisiones cerradas hasta completar esa verificación.

## 7. Orden de trabajo acordado para la planificación

> Este apartado registra el orden de trabajo acordado para las próximas sesiones. No constituye por sí mismo una decisión sobre la arquitectura técnica ni implica que los bloques estén ya diseñados o cerrados.

El orden de planificación acordado es:

1. **Arquitectura general de Personal OS:** definir capas, límites, responsabilidades y relaciones entre Core y servicios.
2. **Core Architecture:** identificar los componentes del Core y delimitar sus responsabilidades.
3. **Identity:** planificar identidades humanas y técnicas, autenticación, OIDC y SSO.
4. **Access:** planificar autorización, roles, permisos, políticas y responsabilidades comunes frente a las específicas de cada servicio.
5. **Arquitectura de comunicación:** abordar REST, Event Bus, CloudEvents y MCP teniendo en cuenta los contratos de identidad y autorización definidos en los bloques anteriores.
6. **Datos y seguridad:** concretar propiedad y aislamiento de datos, controles de acceso, secretos, credenciales y auditoría.
7. **Infraestructura y capacidades transversales:** concretar despliegue, Edge Gateway, observabilidad, backups y configuración.

### Dependencia entre Identity, Access y comunicación

Identity y Access se planificarán antes de cerrar la arquitectura de comunicación porque esta necesita apoyarse en decisiones previas sobre:

- Identidad del usuario que inicia una petición y del servicio que la ejecuta.
- Autenticación entre servicios.
- Identidad del emisor de eventos y autorización de publicación/consumo.
- Identidad utilizada por agentes y herramientas MCP, y permisos efectivos.

No es necesario completar la implementación de Identity y Access para empezar a diseñar REST o Event Bus. Sí es necesario definir previamente sus principios y contratos fundamentales para que la arquitectura de comunicación los integre desde el inicio.

### Punto de continuación para la próxima sesión

Comenzar por el **bloque 1: Arquitectura general de Personal OS**, continuar con Core Architecture y, después, planificar Identity y Access antes de cerrar la arquitectura de comunicación.

El proceso de trabajo seguirá siendo: analizar el contexto y las decisiones existentes, distinguir lo aprobado de lo pendiente, elaborar y debatir propuestas, obtener aprobación explícita y solo entonces actualizar el registro de decisiones y preparar la documentación técnica correspondiente.
