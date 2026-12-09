# ADR-004 · Runtime y formato

- **Estado:** Aceptado.
- **Fecha:** 2026-12-09.

## Contexto

El BFF (`gestion-barrios-bff`) corre en **Deno + Supabase Edge Functions**. No hay Prettier ni
Biome que heredar. `gabsa-expensas` reusa el front de Nexo y se integra al ecosistema HolaGabi.

## Decisión

- **Runtime:** **Deno / TypeScript**, sobre Supabase Edge Functions — igual que el BFF.
- **Formato:** **`deno fmt`** como estándar; **`deno lint`** para lint; **`deno check`** en CI.
- Verificación mínima antes de declarar completado: `deno check`, `deno lint`, `bash -n` en
  scripts de smoke (heredado del BFF).

## Por qué

Consistencia total con el BFF: se hereda tooling, convenciones, el modelo de Edge Functions +
RLS y el operating model. Un agente que conoce el BFF conoce este repo. Backend aburrido.

## Consecuencias

El código asume Deno/TS y Supabase Edge Functions. Ver ADR-001 (Supabase) y
`docs/08-forma-de-trabajo.md`.
