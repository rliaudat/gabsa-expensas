# 02 · Reglas de negocio (motor de liquidación)

Reverso-ingenierado de Octavo y **validado al centavo** contra datos reales (barrio San
Isidro Labrador). Este es el corazón: el núcleo determinístico implementa esto; los agentes
lo llaman.

## Prorrateo por columna (A–J)

Cada barrio liquida por **columnas de fondo** (A hasta J). Cada par (UF, columna) es de
tipo:

- **V = Variable** — coeficiente porcentual. `monto = total_columna × coef / 100`.
- **F = Fijo** — cargo directo por período y por UF (consumo/uso). Ej.: **AySA, Tenis,
  Padel**. Se cargan por unidad vía el import de distribución (ver `06-job-aysa.md`).

Regla validada: `Σ cupones(columna A) == total de la columna A` exactamente
(ej. Comunes = 509.360.425).

## Interés por mora

`interés = saldo vencido × debts_interest%` (plano). Ej. validado: 674.465 × 4,30% ≈ 29.002.

## Total del cupón

```
total_cupón = gastos (prorrateo) + deuda + interés + otros + redondeo
```

Validado al centavo en todos sus términos.

## Carry-forward (cuenta corriente)

```
previous_balance(N) = total(N-1)
```

El saldo del período anterior arrastra al siguiente.

## Retenciones impositivas

`base × alícuota por régimen` (ver `04-normativa.md` para la tabla AFIP RG 830). Se calculan
en el intake/pago de proveedores.

## Partida doble

Cada operación (pago, cobranza, multa, retención) genera asientos (`book_entry`) con cuenta
que debita y acredita. Las cuentas están codificadas en el plan de cuentas. **Deuda pendiente
a capturar:** las reglas exactas de qué cuenta debita/acredita cada operación se derivan
observando los `book_entry` de operaciones reales (sandbox de escritura). Es configurable si
la contabilidad es por operación o al cierre — decisión de diseño, no algo a reversar.

## Documento de liquidación (Ley 941)

El cupón/liquidación debe cumplir el Modelo Único (Ley 941 CABA + Disposición 1146/2024):
QR/link a comprobantes, link AFIP aportesenlinea, detalle de sueldos. Ver `04-normativa.md`.

## Golden tests

El núcleo se valida reproduciendo, al centavo, los cupones de un período histórico real del
barrio piloto contra Octavo. Sin golden verdes, no se avanza a la capa de agentes.
