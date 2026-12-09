# ADR-001 · Hosting y Postgres

- **Estado:** **Aceptado** — Postgres en **Supabase** (2026-12-09). PITR como sub-pendiente para producción.
- **Fecha:** 2026-12-08 (decidido 2026-12-09).

## Contexto

Backend + Postgres. El front se reusa de `gabsa-nexo-web`, así que de un bundle tipo Amplify
solo interesa el backend + DB, no el hosting del front.

Amplify Gen 2 plan Basic ($0/mes) ya incluye PostgreSQL gestionado + data API + auth +
hosting de front (5 vCPU-h de build, 100 GB transferencia/mes). Para el piloto de 294 lotes
sobra. Límite a vigilar: **1 GB de DB por backend** y 2 backends — se queda chico al escalar
a 28 barrios con histórico + audit trail append-only.

## Opciones

| Opción | A favor | En contra |
| --- | --- | --- |
| **Postgres en Supabase** | Postgres de verdad, backups/PITR, auth y storage incluidos, generoso | otro proveedor más en el stack |
| **Postgres en Amplify Gen 2** | todo-en-uno AWS, $0 para arrancar | 1 GB/backend, backups/PITR flojos para un sistema de plata |
| **RDS / Aurora Serverless v2** | producción seria, PITR, read replicas | costo desde el día uno |

## Decisión

**Decidido (2026-12-09): Supabase.** El BFF de HolaGabi
(`gestion-barrios-bff`) ya corre sobre **Supabase** (Postgres + Edge Functions + Deno + RLS).
Elegir Supabase hereda stack, tooling y convenciones (ver `docs/08-forma-de-trabajo.md`) — lo
que inclina fuerte la balanza a **Supabase** por consistencia con el ecosistema, más que a
Amplify. **Mandato de diseño:** abstraer la capa de datos detrás de interfaces/repositorios para
que cambiar de host sea config, no refactor. Para un sistema financiero, backups con
point-in-time recovery son requisito antes de productivo.

## Consecuencias

Nada en el código asume features propietarias del host de DB. Migración = cambiar el driver y
la connection string.
