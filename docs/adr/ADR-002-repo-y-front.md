# ADR-002 · Repo propio y reuso del front de Nexo

- **Estado:** Aceptado.
- **Fecha:** 2026-12-08.

## Contexto

¿Meter esto dentro del repo del BFF (`gestion-barrios-bff`) como módulo, o repo propio? ¿Front
propio o reusar el de Nexo?

## Decisión

- **Repo propio** (`gabsa-expensas`), privado. Servicio independiente integrado a Nexo por API.
- **Solo backend.** El front humano (consola de excepciones + vistas de propietarios) se
  reusa de **`gabsa-nexo-web`**.

## Por qué

- Ciclo de vida y deploy propios; frontera de seguridad limpia para la plata (un push al BFF
  no toca el core financiero).
- Escala y costo independientes.
- Deja abierta la puerta a venderlo como producto propio a otras administradoras: el día que
  quieras, se le pone un front propio.

## Consecuencias

- Integración por API/eventos con Nexo, no código/DB compartidos.
- Lo compartible (tipos, cliente generado, auth) va en una librería común, no en repo común.
- Overhead: CI propio y mantener tipos en sync — se mitiga con un paquete compartido.
