# gabsa-expensas

Backend 100% agéntico para **liquidar expensas** de barrios cerrados / consorcios (GABSA).
Reemplazo del motor de liquidación de Octavo Piso, reverso-ingenierado y validado al centavo.

- **Solo backend.** El front humano se reusa de `gabsa-nexo-web` (Nexo/HolaGabi).
- **Agentes operan todo; otros agentes controlan todo, al centavo; el humano ve solo excepciones.**
- Piloto: un barrio de 294 lotes, en modo *shadow-first*.

## Por dónde empezar

1. Leé **[`AGENTS.md`](./AGENTS.md)** — índice + reglas no negociables.
2. La visión y la arquitectura: [`docs/00-vision.md`](./docs/00-vision.md),
   [`docs/01-arquitectura-agentica.md`](./docs/01-arquitectura-agentica.md).
3. El motor de cálculo (lo que hay que clavar al centavo):
   [`docs/02-reglas-de-negocio.md`](./docs/02-reglas-de-negocio.md).
4. El plan de construcción: [`docs/05-plan-mvp.md`](./docs/05-plan-mvp.md).

Whiteboard de la arquitectura: https://claude.ai/artifact/XoSp6RiogzeDShRmbHmz7F

## Estado

Fase de documentación / pre-build. El núcleo de liquidación está reverso-ingenierado y
validado contra datos reales; falta construir. Decisiones de infra abiertas en `docs/adr/`.

## Contexto más amplio (GABSA)

- `gabsa-nexo-web` — front de Nexo/HolaGabi (se reusa como UI humana).
- `gestion-barrios-bff` — BFF de la plataforma.
- `holagabi-mobile` — app móvil.

Este repo es un **servicio independiente** integrado a Nexo por API.
