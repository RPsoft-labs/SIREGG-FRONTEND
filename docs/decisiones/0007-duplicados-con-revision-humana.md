# 0007. Duplicados: detección automática, decisión humana

- **Estado:** Aceptada
- **Fecha:** 2026-10

## Contexto

Es común mandar dos veces la misma foto o registrar el mismo pago por dos personas.

## Decisión

- Cada imagen guarda una **huella** (`evidencias.huella`) para compararla con las de la misma empresa; además se cruzan el monto (±0.50), el número de comprobante y el número de operación.
- Un posible duplicado se marca (`posible_duplicado_de`) y el bot o el panel preguntan. Nunca se borra solo.
- Una persona confirma (queda excluido de los totales) o descarta.

## Consecuencias

- Los totales excluyen los duplicados confirmados.
- Las imágenes antiguas sin huella se completan cada hora en segundo plano.
