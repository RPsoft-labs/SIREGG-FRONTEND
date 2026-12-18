# Decisiones

Registros de decisión: qué se decidió, por qué y qué implica. Una decisión no se edita para cambiarla: se escribe una nueva que la reemplace y se marca la anterior como *Reemplazada por NNNN*.

| N.º | Decisión | Estado |
| --- | --- | --- |
| [0001](0001-repos-separados-despliegue-conjunto.md) | Panel y backend en repos separados, desplegados juntos | Aceptada |
| [0002](0002-supabase-solo-backend.md) | Supabase como base, con el backend como única puerta | Aceptada |
| [0003](0003-rol-por-empresa.md) | Rol por empresa, con el rol heredado derivado | Aceptada |
| [0004](0004-telegram-e-ia-como-entrada.md) | Telegram como canal de registro y Gemini para leer comprobantes | Aceptada |
| [0005](0005-tiempo-real-con-avisos.md) | Tiempo real con avisos sin datos | Aceptada |
| [0006](0006-moneda-de-la-empresa.md) | Los montos se guardan en la moneda de la empresa | Aceptada (en revisión) |
| [0007](0007-duplicados-con-revision-humana.md) | Duplicados: detección automática, decisión humana | Aceptada |
| [0008](0008-limpieza-de-storage-por-espacio.md) | Limpiar archivos por espacio, no por antigüedad | Aceptada |
| [0009](0009-seguridad-fase-1.md) | Seguridad mínima obligatoria al arrancar | Aceptada |
| [0010](0010-panel-adelantado-al-backend.md) | El panel puede adelantarse al backend, sin datos simulados | Aceptada |

## Plantilla

```markdown
# NNNN. Título

- **Estado:** Propuesta | Aceptada | Reemplazada por NNNN
- **Fecha:** AAAA-MM

## Contexto
Qué problema había y qué restricciones.

## Decisión
Qué se hace.

## Consecuencias
Qué se gana, qué se pierde y qué hay que recordar.
```
