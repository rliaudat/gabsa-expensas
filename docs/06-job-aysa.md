# 06 · Job de carga de AySA (import de distribución)

Automatizar la carga mensual del monto de AySA por unidad en los 28 barrios, vía el import
de distribución de Octavo (columna F). Contrato **ya capturado**.

**Modo elegido:** generador (Nivel 1) + import semi-automático (modo A) — Rodrigo inicia
sesión y el job usa esa sesión viva; login sin MFA confirmado, pero **no se guardan
credenciales**.

## Contrato técnico

| Paso | Llamada |
| --- | --- |
| Export (base + backup) | `GET /api/buildings/{id}/apartments/distribution` (xlsx) |
| Template | `GET /templates/ImportDistribucionUnidadesTemplate.xlsx` |
| Import | `POST /api/buildings/{id}/apartments/import_distribution` (multipart, campo `file`, asíncrono) |
| Confirmación | cola de tareas — chequear estado por barrio |

Auth = cookie de sesión + `authenticity_token` (CSRF) de una página. Sin MFA.

## Flujo del job

1. Rodrigo inicia sesión; el job toma la cookie de sesión + el `authenticity_token`.
2. Por cada barrio: descarga el export actual (base y backup; preserva las demás columnas).
3. Merge: reemplaza **solo** la columna AySA con los montos (match por UF); el resto intacto.
4. Nivel 1 → guarda el xlsx listo para importar; Nivel 2 → `POST import_distribution`.
5. Chequea la cola de tareas hasta OK; loguea resultado por barrio.
6. Reporte final: barrios OK, errores, y UF sin coincidencia.

## Salvaguardas

- Dry-run por defecto (genera archivos, no importa).
- Prueba en 1 barrio antes de los 28.
- Backup del export original antes de cada import (reversible).
- Validaciones: la UF existe, el monto es numérico, control de suma; corta si algo no cuadra.
- Confirmación manual para pasar de dry-run a import real.

## Falta de tu lado para construirlo

Tu fuente de montos de AySA por UF (un ejemplo del formato) + un export de distribución de
ejemplo (para clavar los encabezados).
