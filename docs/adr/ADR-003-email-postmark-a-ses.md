# ADR-003 · Email: Postmark → Amazon SES

- **Estado:** **Decidido (2026-12-09):** Postmark (vía Nexo) por ahora; SES detrás del adapter cuando el volumen lo justifique.
- **Fecha:** 2026-12-08 (decidido 2026-12-09).

## Contexto

Hoy el envío de email usa Postmark. Se evalúa migrar a **Amazon SES por costo**. Este sistema
manda cupones/recibos y recordatorios por email (además de WhatsApp vía Nexo), así que el
proveedor de email importa.

**Herencia de HolaGabi (2026-12-09):** el BFF ya tiene Postmark integrado, con skills de agente
(`.agents/skills/postmark/`) y ADR-007 propio. Reglas duras a conservar en cualquier adapter de
email: webhooks Postmark autentican con **Basic Auth / IP allowlist** (no HMAC); auth falla →
**`401` no `403`** (un `403` hace que Postmark **corte los reintentos**); payload permanentemente
inválido pero autenticado → persistir dead-letter redactado + `200`; nunca PII (`sender`,
`body_text`) en lo redacted; idempotencia por `UNIQUE(provider, event_id)`.

## Opciones

| Opción | A favor | En contra |
| --- | --- | --- |
| **Postmark** | deliverability y DX muy buenas, analítica | más caro a volumen |
| **Amazon SES** | mucho más barato a volumen, encaja si el stack es AWS | menos features de analítica/DX; hay que gestionar reputación/bounces |

## Decisión

**Postmark ahora**, reusando el envío que ya tiene Nexo (deliverability, bounces/complaints e
inbound ya construidos; además el piloto ni manda mails). **SES más adelante**, solo si el
volumen de producción lo justifica — no migrar preventivamente: la deliverability de documentos
de plata pesa más que el ahorro temprano. Como se eligió **Supabase (no AWS)**, SES ya no aporta
consistencia de stack; queda solo el argumento de costo a volumen.

**Mandato de diseño:** abstraer el envío de email detrás de una interfaz (`EmailProvider`) con
una implementación por proveedor, para que la migración sea config. Manejar bounces/complaints y
plantillas de forma agnóstica al proveedor.

## Consecuencias

El código de dominio no llama a Postmark ni a SES directamente; usa la interfaz. Cambiar de
proveedor = nueva implementación + config.
