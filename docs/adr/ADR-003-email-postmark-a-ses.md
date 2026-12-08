# ADR-003 · Email: Postmark → Amazon SES

- **Estado:** Propuesto / **abierto**.
- **Fecha:** 2026-12-08.

## Contexto

Hoy el envío de email usa Postmark. Se evalúa migrar a **Amazon SES por costo**. Este sistema
manda cupones/recibos y recordatorios por email (además de WhatsApp vía Nexo), así que el
proveedor de email importa.

## Opciones

| Opción | A favor | En contra |
| --- | --- | --- |
| **Postmark** | deliverability y DX muy buenas, analítica | más caro a volumen |
| **Amazon SES** | mucho más barato a volumen, encaja si el stack es AWS | menos features de analítica/DX; hay que gestionar reputación/bounces |

## Decisión

Pendiente. **Mandato de diseño:** abstraer el envío de email detrás de una interfaz
(`EmailProvider`) con una implementación por proveedor, para que la migración sea config.
Manejar bounces/complaints y plantillas de forma agnóstica al proveedor.

## Consecuencias

El código de dominio no llama a Postmark ni a SES directamente; usa la interfaz. Cambiar de
proveedor = nueva implementación + config.
