# 0009. Seguridad mínima obligatoria al arrancar

- **Estado:** Aceptada
- **Fecha:** 2026-10

## Contexto

Una revisión encontró valores por defecto inseguros: secreto JWT conocido, webhook sin verificar, CORS abierto y subida de archivos sin autenticación.

## Decisión

- Sin `JWT_SECRET` el backend no arranca.
- El webhook de Telegram exige `TELEGRAM_WEBHOOK_SECRET`.
- CORS solo acepta `FRONTEND_URL` (y localhost en desarrollo).
- `POST /facturas/upload` exige JWT y toma el usuario del token.
- `PATCH /gastos/:id` acepta solo una lista fija de campos.

## Consecuencias

- Un `.env` incompleto falla de inmediato, en vez de quedar inseguro en silencio.
- Cambiar el dominio del panel exige actualizar `FRONTEND_URL`.
