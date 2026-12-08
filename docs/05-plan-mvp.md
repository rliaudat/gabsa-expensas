# 05 · Plan de construcción (MVP → evolución)

**Piloto: barrio de 294 lotes**, en modo *shadow-first* — los agentes corren en paralelo a
Octavo antes de tocar nada real. **Regla de oro:** no se automatiza nada que antes no haya
cuadrado al centavo contra Octavo.

## Fases

**Fase 0 — Fundaciones (~1–2 sem).** Núcleo determinístico con golden tests al centavo +
modelo del barrio piloto (294 UF, coeficientes por columna del export de distribución,
config de expensas). Quick win: construir acá el **job de carga de AySA** (contrato ya
capturado, ver `06-job-aysa.md`). *Éxito:* el núcleo reproduce los 294 cupones de un período
histórico, al centavo vs Octavo.

**Fase 1 — MVP: liquidación agéntica en shadow (~2–3 sem build + 2–3 períodos de
calendario).** Agente de liquidación (crea período, carga gastos/provisiones/sueldos/AySA,
simula, arma cupones vía el núcleo) + agente conciliador (cuadre al centavo; bloquea si no).
Corre en paralelo a Octavo, sin enviar nada a propietarios. **Éxito del MVP: 3 períodos
consecutivos coinciden al centavo con Octavo, sin intervención.**

**Fase 2 — Emisión + cobranza + comunicación (piloto, ya real; ~3–4 sem).** Agente de
cobranza (emite, envía por WhatsApp/email vía holaGabi, links de pago, registra pagos —
incluidos los informados por el propietario —, concilia) + agente de comunicación +
controllers de anomalías y compliance + consola de excepciones. *Éxito:* el piloto se liquida
y cobra end-to-end; el humano solo toca excepciones.

**Fase 3 — Cuentas por pagar + plata saliente (~4–6 sem).** Intake de facturas, OPs,
retenciones, partida doble al cierre; pagos a proveedores preparados por agente con
aprobación por lote o política de límites; integraciones bancarias + AFIP (el cuello de
botella real: credenciales y homologación).

**Fase 4 — Evolución: escala a los 28 barrios (continuo).** Multi-tenant, roll-out barrio por
barrio (cada uno shadow → real), subiendo el techo de autonomía a medida que el track record
lo permite; revisor adversarial, memoria por barrio, mejora continua.

## Estimación

- **MVP que liquida expensas (Fases 0–2 de build):** ~4–6 semanas de código.
- **Sistema ~90%:** ~3–4 meses.
- **Nota de tiempo:** el build es de semanas, pero el shadow depende del calendario (necesita
  períodos mensuales reales) → el MVP creíble son ~2–3 meses de calendario aunque el código
  esté antes.

El cuello de botella no es la IA escribiendo código, sino: capturar los contratos de
escritura que faltan, validar al centavo, la corrección fiscal (AFIP/Ley 941) y las
integraciones externas.

## Qué falta para 99% de certeza

1. **Contratos de escritura (sandbox).** Capturar por observación el `POST`/`PUT` real de:
   crear período, imputar gasto, cerrar liquidación, generar cupones, registrar cobranza,
   crear/pagar OP, importar distribución. Hoy están inferidos de los formularios.
2. **Reglas de asientos (partida doble).** Qué cuenta debita/acredita cada operación — se
   deriva observando `book_entry` reales.
3. ✅ Tabla AFIP de retenciones — resuelto (`04-normativa.md`).
4. ✅ Layout del documento Ley 941 — resuelto (`04-normativa.md`).

Sin sandbox, los puntos 1–2 se capturan por **observación**: Rodrigo hace una operación real
una vez y se lee el request de red.
