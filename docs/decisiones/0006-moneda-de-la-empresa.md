# 0006. Los montos se guardan en la moneda de la empresa

- **Estado:** Aceptada (en revisión)
- **Fecha:** 2026-10

## Contexto

Algunos comprobantes llegan en dólares, pero los reportes se suman en una sola moneda.

## Decisión

- `gastos.monto` está siempre en la moneda de la empresa (`empresas.moneda`, por defecto PEN).
- Si la IA detecta USD, el bot pide el tipo de cambio y guarda el monto convertido.

## Consecuencias

- Hoy **no** se guardan la moneda, el monto ni el tipo de cambio originales: no se puede auditar la conversión. El panel ya está listo para mostrarlos (ver [contratos pendientes](../contratos-api.md#contratos-que-el-panel-ya-usa-y-el-backend-aún-no-tiene)).
- Cambiar la moneda de una empresa no convierte los gastos ya registrados.
- La "moneda personal" del panel solo cambia el símbolo mostrado.
