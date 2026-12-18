# 0004. Telegram como canal de registro y Gemini para leer comprobantes

- **Estado:** Aceptada
- **Fecha:** 2026-09

## Contexto

Los gastos ocurren en la calle. Pedir que alguien entre a un panel para tipear cada boleta no funciona.

## Decisión

- El canal principal de registro es un bot de Telegram: foto, PDF, audio o texto libre.
- Gemini extrae monto, fecha, RUC, proveedor, ítems y moneda. La respuesta trae un nivel de confianza.
- La conversación guarda su estado en `telegram_estado` (qué se preguntó y para qué gasto) para interpretar la siguiente respuesta del usuario.
- Solo responden las cuentas autorizadas (`usuarios.telegram_id`).

## Consecuencias

- Lo que la IA no lee con seguridad queda en **Revisión IA** (`pendiente_revision` o confianza media/baja) para que una persona lo confirme.
- El orden de las preguntas del bot (empresa, personal/empresa, categoría, pedido, monto, fecha) es parte del contrato con el usuario: cambiarlo confunde.
- El webhook exige `TELEGRAM_WEBHOOK_SECRET`; el bot se conecta desde el panel (solo propietario).
