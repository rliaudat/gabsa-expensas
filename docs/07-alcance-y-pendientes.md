# 07 · Alcance del discovery y pendientes

**Aclaración importante.** El trabajo de reverso-ingeniería **no cubre todo Octavo**. Fue
profundo solo en el **módulo de expensas / núcleo financiero**. El resto quedó mapeado a nivel
de superficie, o sin explorar. Esto define qué puede construir el agente con certeza y qué
requiere más discovery antes.

## Tres niveles de profundidad

| Módulo / área | Profundidad | Qué significa para construir |
| --- | --- | --- |
| **Liquidación de expensas** (cupones, prorrateo V/F, interés, carry-forward, gastos pendientes, órdenes de pago/trabajo) | 🟢 Reversado y validado al centavo | Construible con certeza. Núcleo determinístico + golden tests. |
| Carga AySA (import de distribución) | 🟢 Contrato capturado | Job construible (`06-job-aysa.md`). |
| Retenciones AFIP + documento Ley 941 | 🟢 Documentado (normativa) | Construible; verificar valores 2026 vs ARCA. |
| Consorcios (UF, coeficientes, titularidad, 25+ roles) | 🟡 Relevado (modelo/entidades) | Hay modelo, falta profundidad y validación. |
| Contabilidad / plan de cuentas / partida doble | 🟡 Relevado, reglas de asiento pendientes | Falta capturar qué cuenta debita/acredita cada operación. |
| Reservas, infracciones, sueldos/nómina, encuestas, noticias, compras | 🟡 Relevados (entidades + enums + interrelaciones) | Mapa, no spec. Requieren deep-dive por módulo. |
| **Todo lo demás de Octavo** (proveedores, comunicados, documentos, reportes, configuración, paneles, etc.) | 🔴 Sin explorar | Hay módulos que no tocamos. Discovery desde cero. |

## Implicancia

- El **MVP de liquidación** (Fases 0–2 del plan) se apoya en lo 🟢 y es sólido.
- Reemplazar Octavo **por completo** exige relevar y spec-ear lo 🟡 y 🔴. Eso es trabajo de
  discovery adicional que **no está en este bundle**.
- Antes de prometer paridad total con Octavo, hacer el inventario completo de módulos y marcar
  cuáles entran en el alcance del reemplazo.

## Pendiente inmediato

- [ ] Inventario completo de módulos de Octavo (lista exhaustiva desde el menú).
- [ ] Deep-dive por módulo 🟡 cuando entre en alcance.
- [ ] Capturar contratos de escritura (sandbox/observación) — ver `05-plan-mvp.md`.
