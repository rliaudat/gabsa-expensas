# 03 · Modelo de datos (dominio)

Relevado de Octavo a nivel de modelo, API y flujos. Reimplementación de funcionalidad, no
copia de código.

## Tenencia / consorcios

- **Administrador → Barrio (building) → UF (unidad funcional).**
- UF con **coeficientes** por columna, **% de titularidad**, relaciones (titular, inquilino,
  etc.) y **25+ roles**.
- Barrio piloto: **294 UF**.

## Columnas de fondo (A–J)

- Por cada par (UF, columna): tipo **V** (coeficiente %) o **F** (cargo fijo por período).
- `fixed_amount_X`, `coef`, `total_columna`. Ver reglas en `02-reglas-de-negocio.md`.

## Liquidación

- **Período** → cupones por UF → cuenta corriente.
- Campos clave: `previous_balance`, `debts_interest`, gastos prorrateados, otros, redondeo,
  `total`.

## Contabilidad

- **Plan de cuentas** codificado.
- `book_entry` por operación (partida doble).
- Cuentas por pagar: facturas, **órdenes de pago (OP)**, retenciones.

## Módulos (interrelacionados)

Reservas, infracciones, sueldos/nómina, encuestas, noticias, compras — entidades + enums +
interrelaciones relevados.

## Integraciones

- **Cobranza / medios de pago:** PMC / SIRO / MercadoPago.
- **Banco** (extractos, conciliación), **AFIP** (retenciones, comprobantes), **WhatsApp**
  (vía holaGabi/Nexo).
- Cuello de botella real del proyecto: credenciales y homologación externa de estas
  integraciones (no la velocidad de escribir código).

## Notas de diseño

- **Append-only + soft-delete** en todo lo financiero; audit trail obligatorio.
- Capa de datos **portable** (Postgres host sin decidir — ver `adr/`).
