# Contract: <MÉTODO> <ruta>

> Plantilla heredada de `gestion-barrios-bff/docs/contracts/CONTRACT_TEMPLATE.md`.
> Un contrato es un **artefacto de diseño** (markdown), no código runtime ni OpenAPI.
> Copiá este archivo a `docs/contracts/drafts/<MÉTODO>-<slug>.md` y abrí un PR `docs(contract):`.

## Lifecycle

- **Lifecycle:** `DRAFT`  <!-- DRAFT → APPROVED → IMPLEMENTED → DEPRECATED -->
- **Frontend consumption:** `NOT APPROVED`  <!-- segunda compuerta, se aprueba por separado -->
- **Aprobado por / fecha:** —
- **Migraciones que requiere (no se aplican con esta aprobación):** —

## 1. Propósito

Qué resuelve este endpoint, en una o dos oraciones. Para quién.

## 2. Request

- **Método + ruta:** `<MÉTODO> <ruta>`
- **Auth:** qué credencial/rol exige. `403`/`401` según corresponda.
- **Path params / query:** nombre, tipo, requerido, validación.
- **Body:** shape completo, cada campo con tipo y validación (sin coerción).

## 3. Response

- **200 (éxito):** shape exacto del envelope. Incluir `request_id`.
- **Estados de datos:** vacío, parcial, truncado (`truncated`).
- Determinístico: ordenar por columnas estables, límites pinneados.

## 4. Errores

| Código | HTTP | Cuándo |
| --- | --- | --- |
| `<error_code>` | 4xx/5xx | … |

Cubrir: validación (`422`), no autorizado/prohibido, no encontrado, conflicto, duplicado.
Un fallo de proveedor es `502`, **nunca** un cero silencioso (`null` nunca es 0).

## 5. Estados de UI (para el consumidor)

Loading, empty, error, unauthorized/forbidden. Fixture mock que refleje la respuesta real.

## 6. Idempotencia / efectos

Si escribe o dispara efectos: cómo se evita el doble procesamiento; qué es append-only;
qué audita y con qué `porqué` + `fuente`.

## 7. Observabilidad

Log estructurado (`method`, `route`, `status`, `duration_ms`, `request_id`). **Sin PII ni
secretos.**

## 8. Smoke test

Comando(s) de smoke documentados: grupo always-run (auth, validación) + grupo guarded (con
fixture real). Validar contra Postgres real si hay triggers/RPCs.

## 9. Changelog

| Rev | Fecha | Cambio | Aprobado por |
| --- | --- | --- | --- |
| 1 | — | Draft inicial | — |
