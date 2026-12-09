# AGENTS.md — gabsa-expensas

> Lo primero que lee cualquier agente (Fable, Claude Code, etc.) al abrir este repo.
> Si algo de acá choca con lo que te pidieron en un chat: **gana esto**, y lo marcás.

## Qué es esto

Backend **100% agéntico** para **liquidar expensas** de barrios cerrados / consorcios
(GABSA, ~28 barrios en Argentina). Reemplaza el motor de liquidación de **Octavo Piso**,
ya reverso-ingenierado y validado al centavo contra datos reales.

- **Solo backend.** El front humano se reusa de `gabsa-nexo-web` (Nexo/HolaGabi). Acá se
  construye el núcleo de cálculo, la capa de agentes, la API y la base de datos.
- **Agentes operan todo; otros agentes controlan todo, al centavo; el humano ve solo
  excepciones.** Ver `docs/00-vision.md` y `docs/01-arquitectura-agentica.md`.
- Piloto: **un barrio de 294 lotes**, en modo *shadow-first* (corre en paralelo a Octavo
  antes de tocar nada real).
- **Alcance del discovery:** el reverso-ingenierado al centavo cubre **solo el módulo de
  expensas / núcleo financiero**. El resto de Octavo está apenas mapeado o sin explorar —
  reemplazar Octavo entero requiere más discovery. Ver `docs/07-alcance-y-pendientes.md`.

## Reglas no negociables (guardrails)

Estas reglas son del sistema, no sugerencias. Un agente que las viola está roto.

1. **Al centavo.** Toda liquidación cuadra exactamente contra el núcleo determinístico.
   `Σ cupones(columna A) == total de la columna`. Si no cuadra, **no cierra**: se levanta
   excepción, no se "ajusta" ni se redondea para tapar.
2. **Los agentes no calculan de cabeza.** Prorrateo, intereses, retenciones, partida doble
   y Ley 941 los resuelve el **núcleo determinístico** (`docs/02-reglas-de-negocio.md`). El
   agente orquesta y llama al núcleo; nunca reimplementa la aritmética en el prompt.
3. **Plata saliente siempre con compuerta.** Pagar proveedores / mover dinero real =
   aprobación humana explícita (por lote o por política de límites). Es diseño de riesgo,
   no un límite de la IA. Nunca autónomo.
4. **Control separado de la operación.** Los agentes de control (conciliador, anomalías,
   compliance, revisor adversarial) son independientes de los operadores. El que ejecuta
   no se auto-aprueba.
5. **Nada se borra sin aprobación.** Sin hard-deletes de datos financieros. Todo es
   append-only + soft-delete. El **audit trail es obligatorio**: cada imputación guarda su
   porqué y su fuente.
6. **Stated, no inventado.** Si falta un dato (un contrato de escritura, un layout, un
   monto), se levanta una excepción o un TODO explícito. Nunca se inventa un número, una
   alícuota ni una regla contable.
7. **Responsabilidad legal/fiscal del administrador.** El controller de compliance (Ley 941,
   AFIP) y el audit trail no son opcionales.

## Modelo de roles y forma de trabajo (heredado de HolaGabi)

El detalle completo está en `docs/08-forma-de-trabajo.md`. Lo esencial:

- **Roles:** **Dueño (Rodrigo)** aprueba activaciones, migraciones y deploys. **Controller /
  arquitecto / revisor** produce los prompts y **revisa planes y PRs** antes de implementar
  (en HolaGabi lo hace ChatGPT/Codex). **Dev agents** ejecutan **solo prompts aprobados**. Los
  planes son advisory hasta que el controller los valida.
- **Git:** nunca commitear/pushear a `main` (ni docs). Branch desde `origin/main`, **un concern
  por PR**, listar archivos esperados antes de codear. Todo cambio va por PR.
- **Contratos primero:** los endpoints se diseñan como contratos markdown con **dos compuertas**
  (APPROVED para implementar + Frontend consumption APPROVED aparte). **Sin contrato aprobado no
  hay implementación.** `gabsa-expensas` es dueño de sus contratos; `gabsa-nexo-web` solo consume
  los aprobados.
- **Integraciones** (banco, AFIP, WhatsApp, email, medios de pago): patrón **adapter** (un
  handler por proveedor, devuelve result no throw, auth antes de procesar, idempotencia por
  `UNIQUE(provider,event_id)`, nunca PII en logs/redacted).
- **Ciclo de vida nunca colapsado:** `CODE READY → MERGED → DEPLOYED → PROD SMOKED → CLOSED`.
- **Stack heredado:** Deno/TypeScript + Supabase (Edge Functions + Postgres + RLS); email
  Postmark; `deno check`/`deno lint`/`bash -n` antes de declarar completado.

## Mapa del repo

| Ruta | Qué contiene |
| --- | --- |
| `AGENTS.md` | Este archivo: índice + reglas. |
| `docs/00-vision.md` | La visión 100% agéntica y el semáforo de autonomía. |
| `docs/01-arquitectura-agentica.md` | Las 5 capas, los agentes y por dónde escala al humano. |
| `docs/02-reglas-de-negocio.md` | Motor de liquidación reverso-ingenierado, al centavo (prorrateo V/F, intereses, cupón, carry-forward, partida doble). |
| `docs/03-modelo-de-datos.md` | Entidades del dominio (tenencia, consorcios, columnas A–J, módulos). |
| `docs/04-normativa.md` | Retenciones AFIP RG 830 + documento Ley 941 CABA. |
| `docs/05-plan-mvp.md` | Plan de construcción por fases (piloto 294 lotes, shadow-first). |
| `docs/06-job-aysa.md` | Job de carga de AySA por UF (contrato de import ya capturado). |
| `docs/07-alcance-y-pendientes.md` | Qué de Octavo está reversado al centavo vs solo mapeado vs sin explorar. |
| `docs/08-forma-de-trabajo.md` | Modelo operativo heredado de HolaGabi: roles (controller + devs), git, contratos, integraciones, testing, stack. |
| `docs/contracts/` | Gobernanza y template de contratos de API (modelo de dos compuertas). |
| `docs/adr/` | Decisiones de arquitectura con su porqué (hosting, repo/front, email). |

El **whiteboard** de la arquitectura (visual):
https://claude.ai/artifact/XoSp6RiogzeDShRmbHmz7F

## Cómo trabajar acá

- **Shadow-first.** No se automatiza nada que antes no haya cuadrado al centavo contra
  Octavo. El criterio de éxito del MVP: *3 períodos consecutivos coinciden al centavo con
  Octavo, sin intervención* (`docs/05-plan-mvp.md`).
- **Golden tests primero.** El núcleo determinístico se construye con tests golden sobre
  datos reales del barrio piloto antes de la capa de agentes.
- **Capa de datos y de email portables.** Datos en **Supabase** y email en **Postmark** (vía
  Nexo) — ambos decididos (`docs/adr/`). Igual, abstraer datos y email detrás de interfaces para
  que un cambio de host/proveedor sea config, no un refactor.
- Idioma del dominio y de la doc: **español** (términos del negocio: expensas, cupón, UF,
  prorrateo, consorcio).

## Decisiones (ver `docs/adr/`)

- ✅ **Datos / host:** **Supabase** (Postgres + RLS), como el BFF (ADR-001). PITR al pasar a
  producción. Capa de datos portable igual.
- ✅ **Runtime / formato:** **Deno** + Supabase Edge Functions; **`deno fmt`** + `deno lint`
  (ADR-004).
- ✅ **Repo / front:** repo propio; front reusa `gabsa-nexo-web` (ADR-002).
- ✅ **Email:** **Postmark** (vía Nexo) por ahora; **SES** detrás del adapter cuando el volumen
  lo justifique (ADR-003). Reglas de webhook Postmark heredadas.
- 🔶 **Encuadre de producto:** módulo de Nexo vs producto propio vendible a otras
  administradoras — abierto. Repo propio deja ambas puertas abiertas.
