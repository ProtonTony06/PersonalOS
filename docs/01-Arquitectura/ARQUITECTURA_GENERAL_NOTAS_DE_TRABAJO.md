# Arquitectura general — notas temporales de planificación

**Documento:** ARQUITECTURA_GENERAL_NOTAS_DE_TRABAJO.md  
**Estado:** Documento temporal de trabajo; no sustituye a la documentación arquitectónica definitiva.  
**Ámbito:** Bloque 1 — Arquitectura general de Personal OS.  
**Última actualización:** 2026-12-14

## 1. Propósito y uso

Este documento conserva las definiciones de responsabilidades que se van aprobando durante el bloque 1 del roadmap. Sirve como memoria de trabajo para evitar perder acuerdos entre sesiones y como base para redactar la documentación definitiva cuando termine la planificación de la arquitectura general.

No debe interpretarse como una especificación técnica completa. No fija tecnologías, topologías, contratos, configuraciones ni decisiones que correspondan a bloques posteriores.

Las decisiones aprobadas también deben quedar reflejadas en `docs/06-Planificación/DECISION_REGISTER.md`. Cuando termine el bloque 1, este documento temporal se utilizará para consolidar y revisar `ARQUITECTURA_GENERAL.md` y, si procede, crear documentación específica de cada capa.

## 2. Estado del bloque 1

La arquitectura general se organiza en cinco capas lógicas, sin que ello implique despliegues separados:

1. Presentación.
2. Entrada y perímetro.
3. Core.
4. Servicios funcionales.
5. Infraestructura y persistencia.

El bloque 1 debe definir responsabilidades, límites, dependencias permitidas y relaciones generales entre las capas. La planificación técnica detallada se realizará en los bloques posteriores del roadmap.

## 3. Definiciones aprobadas

### 3.1. Capa de Presentación

**Estado: APPROVED — 2026-12-14**

Responsable de proporcionar las interfaces de interacción de Personal OS, gestionar la experiencia y el estado visual de los clientes, recoger las acciones del usuario y consumir las capacidades expuestas por el resto del ecosistema mediante contratos definidos.

Puede contener:
- Lógica propia de presentación.
- Lógica de interacción y coordinación de la interfaz.
- Gestión del estado visual y temporal de los clientes.
- Validaciones superficiales orientadas a la experiencia de usuario.

No es responsable de:
- Lógica ni reglas de negocio.
- Propiedad y persistencia definitiva de los datos.
- Autenticación central.
- Decisiones de autorización.
- Responsabilidades propias de las demás capas.

El modelo de clientes aprobado incluye una única Personal OS Web modular, una aplicación Android central y aplicaciones Android especializadas por dominio funcional. Esta definición de responsabilidades no altera ese modelo.

### 3.2. Capa de Entrada y perímetro

**Estado: APPROVED — 2026-12-14**

Responsable de proteger y controlar la entrada al ecosistema, gestionar los puntos de acceso externos y dirigir el tráfico entrante hacia los servicios correspondientes conforme a las reglas perimetrales.

Principios aprobados:
- El tráfico externo dirigido a los servicios de Personal OS deberá entrar mediante el Edge Gateway local obligatorio.
- El Edge Gateway será el punto de entrada controlado para el enrutamiento y la aplicación de las políticas perimetrales.
- Las comunicaciones entre servicios internos podrán realizarse directamente, sin pasar obligatoriamente por el Edge Gateway.
- El tráfico interno seguirá sujeto a las políticas de red y seguridad correspondientes.
- La capa de Entrada y perímetro no será la autoridad central de identidad ni la responsable de las decisiones de autorización funcional.

La capa podrá aplicar controles técnicos perimetrales y rechazar tráfico que incumpla sus reglas, sin sustituir a Core Identity ni Core Access.

## 4. Asuntos aplazados según el roadmap

Los siguientes asuntos se mantienen pendientes y no deben resolverse durante la definición de responsabilidades generales del bloque 1:

| Asunto | Bloque previsto |
|---|---|
| Diseño de identidad y credenciales de usuario y servicio | 3 — Identity |
| Roles, permisos y políticas de autorización | 4 — Access |
| Integración de identidad y autorización en APIs y comunicaciones | 5 — Arquitectura de comunicación |
| Número y configuración de puntos de entrada, publicación de APIs y rutas concretas | 5 y 7, según el alcance |
| Diseño de accesos administrativos | 3, 4, 6 y 7, según el alcance |
| Clasificación definitiva de servicios expuestos y exclusivamente internos | 7 — Infraestructura y capacidades transversales |
| Reparto técnico de responsabilidades entre Cloudflare y componentes locales | 7 — Infraestructura y capacidades transversales |

Esta asignación indica cuándo abordar cada asunto; no anticipa su solución ni implica que todos deban cerrarse en una única sesión.

## 5. Pendiente dentro del bloque 1

- Definir las responsabilidades y límites de Core.
- Definir las responsabilidades y límites de Servicios funcionales.
- Definir las responsabilidades y límites de Infraestructura y persistencia.
- Establecer dependencias permitidas y prohibidas entre las cinco capas.
- Describir los flujos generales entre capas.
- Revisar la coherencia del conjunto y consolidar la documentación definitiva.

## 6. Criterio de mantenimiento

Cada definición se incorporará aquí como aprobada únicamente después de la confirmación explícita del usuario. Las propuestas y cuestiones abiertas deberán etiquetarse como tales.

Al finalizar el bloque 1:
1. Revisar todas las definiciones aprobadas y sus límites.
2. Resolver discrepancias con el registro central de decisiones.
3. Consolidar `ARQUITECTURA_GENERAL.md`.
4. Determinar si hacen falta documentos específicos por capa.
5. Mantener los asuntos técnicos aplazados en sus bloques correspondientes del roadmap.
