# 01 · Arquitectura agéntica (5 capas)

```
        ┌─────────────────────────────────────────────┐
        │  5. Consola de excepciones (único toque      │  ← humano
        │     humano: supervisa por excepción)         │
        └───────────────▲─────────────────────────────┘
                        │ solo excepciones
        ┌───────────────┴─────────────────────────────┐
        │  4. Agentes de control (auditor, separados)  │
        │  conciliador · anomalías · compliance ·      │
        │  revisor adversarial                         │
        └───────────────▲─────────────────────────────┘
                        │ cada registro, cada período
        ┌───────────────┴─────────────────────────────┐
        │  3. Agentes operadores                       │
   datos│  intake · liquidación · cobranza · pagos ·   │
   ─────▶│  comunicación (WhatsApp)                     │
        └───────────────┬─────────────────────────────┘
                        │ orquesta · no calcula (↕)
        ┌───────────────▼─────────────────────────────┐
        │  1. Núcleo determinístico (autoridad de      │
        │     cálculo, ya reversado al centavo)        │
        └─────────────────────────────────────────────┘
          2. Percepción (ingesta) alimenta a operadores
```

## Las capas

1. **Núcleo determinístico** (las leyes de la física): prorrateo V/F, intereses,
   retenciones, partida doble, Ley 941 — código puro y testeado, ya reversado al centavo.
   Los agentes orquestan, no calculan de cabeza. Ver `02-reglas-de-negocio.md`.
2. **Percepción:** ingesta automática de extractos bancarios, consumo AySA/AguaMED,
   facturas, sueldos, infracciones, reservas.
3. **Agentes operadores:** intake de gastos · liquidación · cobranza · pagos ·
   comunicación (WhatsApp).
4. **Agentes de control** (el diferencial, separados como un auditor):
   - **Conciliador** — cuadre al centavo o no cierra.
   - **Anomalías** — variación por UF, sobrefacturación, duplicados, AySA fuera de patrón.
   - **Compliance** — Ley 941, AFIP, vencimientos, QR.
   - **Revisor adversarial** — relee la liquidación como escéptico antes de emitir.
5. **Consola de excepciones:** único punto de contacto humano; se supervisa por excepción,
   no por operación. (Vive en el front de Nexo, `gabsa-nexo-web`.)

## Canales (web + WhatsApp/omnicanal)

- **Web (back-office):** liquidar, cuentas por pagar, contabilidad, conciliación, imports
  masivos. Operado por humanos y por el agente sobre la API; revisión/aprobación de lo que
  mueve plata.
- **WhatsApp + email + app (propietarios):** envío de cupones, links de pago, recordatorios,
  consultas/reclamos, e **informar pagos** (el propietario avisa que pagó y adjunta
  comprobante → entra a cobranza y alimenta la conciliación).
- **El agente une ambos:** un admin dispara por WhatsApp y el agente ejecuta en web/API; un
  propietario informa un pago por WhatsApp y el agente lo registra y concilia.

## Stack y gobernanza

Núcleo determinístico como librería/servicio; orquestador + especialistas + verificador;
conectores MCP a banco/AFIP/WhatsApp; audit trail completo (cada imputación con su porqué y
su fuente); humano en el loop solo en plata saliente y excepciones.
