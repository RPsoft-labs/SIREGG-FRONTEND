# 0008. Limpiar archivos por espacio, no por antigüedad

- **Estado:** Aceptada
- **Fecha:** 2026-10

## Contexto

El plan gratuito de Supabase Storage tiene 1 GB. Borrar evidencias por antigüedad fija (3 meses) eliminaba respaldos aunque sobrara espacio.

## Decisión

- Cada día a las 3 a. m., si el bucket `Facturas` pasa de **300 MB**, se borran las evidencias más antiguas hasta bajar del límite.
- El gasto, el comprobante y sus ítems se conservan; solo se pierde el archivo (`storage_path` queda nulo).

## Consecuencias

- El límite es una constante en `facturas-cleanup.service.ts`; subirlo si se cambia de plan.
- Un gasto antiguo puede no tener foto aunque la tuvo.
