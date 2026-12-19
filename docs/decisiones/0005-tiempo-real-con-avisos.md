# 0005. Tiempo real con avisos sin datos

- **Estado:** Aceptada
- **Fecha:** 2026-10

## Contexto

Cuando llega un gasto por Telegram, el panel debe enterarse sin que el usuario recargue.

## Decisión

- Socket.IO en el namespace `/gastos`, con el mismo JWT de la API.
- Una sala por empresa: el cliente indica `empresa_id` al conectar y solo recibe esa empresa.
- El evento `gasto:cambio` lleva solo `{ empresaId, gastoId, tipo }`; el panel vuelve a pedir los datos por REST.

## Consecuencias

- No se duplica la lógica de permisos ni de mapeo en el socket.
- Cambiar de empresa obliga a reconectar.
- Si el socket no conecta (proxy, red), el panel recarga al volver a la pestaña.
