# 08 · Forma de trabajo (heredada de HolaGabi)

Modelo operativo de ingeniería **heredado de `gestion-barrios-bff`** (el BFF de HolaGabi).
Fuentes leídas: `CLAUDE.md`, `DEVELOPMENT_PRINCIPLES.md`, `docs/contracts/README.md`,
`docs/CROSS_REPO_ARCHITECTURE_GOVERNANCE.md`, `docs/PROVIDER_WEBHOOK_INTEGRATION_PATTERN.md`,
`IMPLEMENTATION_GUARDRAILS.md`, `docs/AI_BACKEND_DELIVERY_GUARDRAILS.md`.

Lo que sigue son **las reglas del BFF adaptadas a este repo** (backend standalone que reusa el
front `gabsa-nexo-web`). Donde algo todavía no está decidido para `gabsa-expensas`, se marca
como **[DECISIÓN PENDIENTE]**.

## Modelo de roles (controller + devs)

Este es el modelo "controller + varios devs" que se hereda:

- **Dueño (Rodrigo)** — autoridad de producto y de negocio. Único que aprueba: activación de
  features, migraciones de DB y deploys. Las decisiones de diseño con impacto las toma o
  delega él.
- **Controller / arquitecto / revisor** — produce los prompts de ejecución, **revisa planes y
  PRs** antes de implementar, valida la arquitectura. En HolaGabi este rol lo cumple
  ChatGPT/Codex. Los planes de un agente son **advisory hasta que el controller los valida**.
- **Dev agents (implementadores)** — ejecutan **solo prompts aprobados**. No se saltean la
  revisión del controller salvo que el dueño lo autorice explícitamente.

**Gate de validación de planes:** todo plan que toque modelo de datos, migraciones, RLS, auth,
contratos de API, integraciones con proveedores, seguridad/PII/idempotencia, o que referencie
rutas/archivos concretos, **debe ser validado por el controller antes de implementar**. Antes
de validar, el plan incluye un *preflight*: working dir, branch actual, git status, archivos
leídos, archivos esperados que faltan, incertidumbres y un "safe-to-continue" explícito.

## Git workflow (obligatorio)

- **Nunca** commitear ni pushear directo a `main` — ni cambios de solo-docs. Todo va por **PR**.
- Antes de editar: `fetch origin`, crear branch dedicada desde el último `origin/main`,
  confirmar que la branch ≠ `main`.
- **Un concern cohesivo por PR.** Listar los archivos que se esperan cambiar *antes* de codear.
- Nombre de branch por lo que hace (`edge/claims-read`, `fix/unit-lookup-ordering`).
- **Mergear seguido.** Una branch que vive más de un día sin mergear es señal de mal scoping.
- Recuperación de accidentes: si un commit cae en `main` local → parar y reportar, no pushear.
  Si cae en `main` remoto → parar y reportar, no revertir ni force-push sin OK explícito.
- Reportar en cada ejecución: branch actual, SHA del último `main`, branch nueva, confirmación
  branch ≠ `main`.

## Principios de desarrollo (no negociables hasta revisión explícita)

- **Vertical slices chicas.** Una slice = cambio de schema (si hay) + endpoint + deploy + smoke
  + docs. Si no la podés describir en una oración, partila.
- **Backend aburrido.** La solución obvia. Sin abstracciones ingeniosas ni framework del mes.
  Queries secuenciales explícitas > joins mágicos.
- **Comportamiento determinístico primero.** Mismo input → mismo output. Ordenar por columnas
  estables, pinnear límites, sin randomness en lógica de negocio.
- **Queries explícitas.** Escribir el SELECT a mano, nombrar cada columna. Nada de `select *`.
  Que el type-check rompa fuerte cuando cambia el schema, no que devuelva datos mal en silencio.
- **Validación en runtime > teoría.** Deploy, curl, funciona o se arregla ahora. Type-check es
  el primer gate; un HTTP 200 real es el segundo.
- **Docs por feature.** Cada feature mergeada actualiza su doc. Si el doc no refleja la
  realidad, la feature no está terminada.
- **Reviews por hito, no rediseño infinito.** Las decisiones de arquitectura se toman una vez y
  se revisan en hitos, no a mitad de una feature.
- **No AI antes de contratos estables.** No cablear agentes/LLM/orquestación hasta que los
  contratos de API estén estables, testeados y desplegados. La IA amplifica lo que tiene debajo.
- **No colas/jobs/realtime antes de necesitarlos.** Cada primitiva async es un modo de falla
  nuevo. Primero probar que el camino síncrono simple no alcanza.
- **Auth + RLS antes de datos reales.** Antes de que fluya cualquier dato real de residente o
  pago: autenticación y Row Level Security en su lugar. Seed/mock sin auth está bien.
- **Protección contra explosión de scope.** Si una tarea crece más allá de su descripción,
  parar y partir. La branch actual entrega lo que prometió, nada más.

## Contratos de API (gobernanza)

Los contratos son **artefactos de diseño en markdown** (no OpenAPI, no tRPC, no código
runtime). Describen el comportamiento de un endpoint **antes** de implementarlo.

- **Modelo de dos compuertas:**
  1. `Lifecycle: APPROVED` → se puede **implementar**. Ningún front consume antes de esto (ni
     siquiera mocks que imiten la respuesta).
  2. `Frontend consumption: NOT APPROVED → APPROVED` (campo separado) → recién ahí `gabsa-nexo-web`
     integra. Previene race conditions entre implementación y consumo.
- **Ciclo de vida:** `DRAFT` → `APPROVED` → `IMPLEMENTED` → `DEPRECATED`.
- Todo PR que implementa un endpoint referencia el contrato aprobado en su descripción
  (`Contract: docs/contracts/approved/<archivo>.md` + status).
- **Sin contrato aprobado no hay implementación de endpoint.** Si no existe, el PR se rechaza.
- Aprobar un contrato **no** autoriza migraciones ni deploy: eso es un paso aparte.
- Crear uno: copiar `docs/contracts/CONTRACT_TEMPLATE.md` a `docs/contracts/drafts/<MÉTODO>-<slug>.md`,
  PR con título `docs(contract):`.

## Relación con Nexo (cross-repo)

- `gabsa-expensas` **es dueño de sus contratos de API**; `gabsa-nexo-web` solo consume los
  aprobados. Mismo modelo de dos compuertas.
- **Un repo a la vez**, salvo un checkpoint de alineación explícito. Nada de implementación
  paralela que cree contratos implícitos.
- Si el front necesita soporte del backend: se pausa el front y se resuelve primero el contrato.
- Referencias de HTML/diseño son UX/producto, **no** contratos de backend.

## Integraciones con proveedores (patrón adapter)

Para banco, AFIP, WhatsApp, medios de pago, email — **que hay que construir desde cero acá**
(no existen en HolaGabi todavía). Patrón heredado del webhook de Kapso/Postmark:

- **Adapter boundary:** un handler por proveedor; es el **único** archivo que conoce los nombres
  de campos del payload del proveedor. El resolver y el procesador son **provider-agnostic**.
  El adapter **devuelve un result, no tira throw**.
- **Auth antes de procesar:** validar secret/firma antes de cualquier parseo o escritura. Nunca
  loguear el secreto. (Bearer/secret → `403` si falta; HMAC → validar firma sobre el body crudo.
  Excepción Postmark: auth falla → `401` no `403`, porque un `403` corta los reintentos.)
- **Idempotencia:** `UNIQUE(provider, event_id)`; en INSERT duplicado (Postgres `23505`) →
  `200 duplicate_event=true`. El `event_id` lo asigna el proveedor, no se genera localmente.
- **Redacción de PII:** nunca persistir el payload crudo. `sender_identifier` y `body_text` son
  PII → **jamás** a `payload_redacted`. Guardar solo campos operativos no-PII.
- **Webhooks nunca se consumen desde el front** (`POST /provider/**` → frontend consumption
  NOT APPROVED, siempre).
- Deploy: el webhook del proveedor se habilita **solo después** de pasar todos los smoke.

## Testing y observabilidad

- Tests incrementales a medida que el comportamiento se estabiliza. **No** armar un framework de
  tests gigante al inicio.
- Cada endpoint nuevo incluye al menos **un smoke test documentado**.
- Tests de contrato: status codes, error codes, response envelope. Validar contra Postgres real
  cuando hay triggers/RPCs (un fixture inventado del schema puede pasar y la realidad fallar).
- **Observabilidad:** cada endpoint emite logs estructurados; cada request tiene `request_id`;
  los logs incluyen `method`, `route`, `status`, `duration_ms`, `request_id`. **Nunca** secretos,
  tokens, payloads completos ni PII en los logs.

### Definition of Done (por feature de backend)

- [ ] Comportamiento implementado.
- [ ] Smoke testeado (local o hosted).
- [ ] Response envelope consistente.
- [ ] Casos de error cubiertos.
- [ ] `request_id` en body y header.
- [ ] Log estructurado emitido.
- [ ] Docs actualizadas si cambió el contrato.
- [ ] Sin secretos commiteados.
- [ ] `git status` limpio antes de mergear.
- [ ] Tests agregados si hay lógica compartida, bug fix o comportamiento estable.

## Reglas duras heredadas (no negociables)

- **Nunca colapsar estados de ciclo de vida:** `CODE READY → MERGED → DEPLOYED → PROD SMOKED →
  CLOSED` son cinco cosas distintas. Código mergeado no prueba nada sobre producción.
- **Tests verdes no prueban un journey de operador.** Hacen falta smoke de camino real.
- **Toda borrado de datos se revisa tres veces antes de correr** (implementador ≠ revisor ≠
  controller), con freno técnico, copia verificada por hash y restore ensayado, y OK explícito
  del dueño. Siempre proponer primero la variante sin-borrado (archivar, marcar, deshabilitar).
- **Una etiqueta de modelo/planner nunca decide sola** una operación que borra datos o fuentes.
- **La documentación es parte del cierre.** Nada se declara `CLOSED` sin evaluar impacto en docs
  (`DOCS IMPACT: NONE` + qué revisaste, si no hubo). Un PR body o la memoria del agente **no** son
  documentación.
- **Un error repetido se registra, no se reescribe:** se agrega `**Repetido:** <fecha> — <qué
  pasó>` a la nota/regla existente, para que escale (nota → regla → CI guard).
- **Borrar solo lo que TU sesión creó.** La pertenencia se prueba por el id de sesión en el path
  o por el PR/branch que abriste, nunca por una palabra compartida.
- **No endpoint sin contrato aprobado; no migración ni deploy sin aprobación explícita** en el
  prompt.

## Lectura proporcional a la tarea

No leer todo por defecto. Tarea read-only y acotada → leer lo que nombra y sus dependencias.
Un **cambio** (implementación, migración, deploy) → leer primero el bootstrap/índice en full.
Regla dura que nunca se exime: parar ante un estado dirty inesperado, y declarar qué verificaste
y qué no ("revisé el diff remoto de #N" solo si un comando lo trajo de verdad).

## Stack heredado (base del BFF)

- **Runtime:** Deno / TypeScript (el BFF son Supabase Edge Functions en Deno). Imports por `jsr:`.
- **Datos:** Supabase (PostgreSQL + Edge Functions + RLS). Migraciones en `supabase/migrations`.
- **Email:** **Postmark** (hay skills en `.agents/skills/postmark/` del BFF; ver ADR-003 sobre la
  posible migración a SES). Auth de webhooks Postmark = Basic Auth / IP allowlist, `401` no `403`.
- **Verificación:** `deno check`, `deno lint`, `bash -n` en scripts de smoke antes de declarar
  completado.
- **Sin** NestJS, Kafka, microservicios, RAG en fase 1. Backend aburrido.

### [DECISIÓN PENDIENTE] para `gabsa-expensas`

- **Runtime:** ¿Deno + Supabase Edge Functions como el BFF (recomendado, para heredar tooling y
  convenciones), u otra cosa? Esto se cruza con ADR-001 (Supabase vs Amplify): el stack heredado
  es **Supabase**, lo que inclina la balanza a Supabase por consistencia.
- **Formato:** no hay Prettier/Biome que heredar (el BFF usa Deno). Propuesta: **`deno fmt`** como
  estándar. A confirmar.
