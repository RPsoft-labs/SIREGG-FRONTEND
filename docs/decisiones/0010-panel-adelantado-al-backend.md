# 0010. El panel puede adelantarse al backend, sin datos simulados

- **Estado:** Aceptada
- **Fecha:** 2026-12

## Contexto

En diciembre se entregaron en el panel Ingresos, Ganancia, Soporte y Prioridad antes de que existieran sus rutas en el backend.

## Decisión

- El panel llama a los contratos acordados ([pendientes](../contratos-api.md#contratos-que-el-panel-ya-usa-y-el-backend-aún-no-tiene)).
- Si la ruta no existe, se muestra un aviso claro ("no disponible por ahora"). No se inventan datos ni se fingen envíos exitosos.
- Lo que el usuario elige y no puede guardarse (prioridad de ítems) queda solo en su navegador, y así se le dice.

## Consecuencias

- Se puede publicar el panel sin romper lo que ya funciona.
- El backend tiene una lista concreta de contratos para implementar.
- Hasta entonces, Ingresos y Soporte no son utilizables en producción.
