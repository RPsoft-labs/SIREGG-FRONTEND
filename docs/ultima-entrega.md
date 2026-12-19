# Última entrega

**Corte:** diciembre de 2026.

| Repo | Último cambio en `main` | Fecha |
| --- | --- | --- |
| `SIREGG` (panel) | PR #9: Ingresos, Soporte, Boleta y Prioridad (`3f5417e`) | 2026-12-05 |
| `facturas-app` (backend) | PR #11: pagos por texto en el bot y fecha faltante (`046ee6e`) | 2026-11-16 |

## Qué se entregó

### Panel (`SIREGG`)

| Función | Estado en producción |
| --- | --- |
| **Boleta virtual** del gasto (`/gastos/:id/boleta` y ventana desde Gastos y el detalle): ítems, pagos, totales y evidencias; se imprime o guarda en PDF. | ✅ Funciona |
| **Moneda y tipo de cambio** en el detalle del gasto (monto original y TC cuando el backend los envíe). | ⚠️ Se muestra si llega el dato; el backend aún no lo envía |
| **Prioridad** de productos (prioritario / adicional) por gasto o por ítem, con resumen en el Dashboard y filtro en Reportes. | ⚠️ Se guarda solo en el navegador de cada usuario |
| **Ingresos** y **ganancia** del mes (Dashboard, página Ingresos, KPIs de Reportes, exportación CSV). | ❌ Muestra "no disponible": falta el backend |
| **Ayuda y soporte**: preguntas frecuentes, roles, contacto y envío de tickets. | ⚠️ Preguntas y contacto funcionan; los tickets muestran "no disponible" |
| Moneda base para el espacio de **gastos personales**. | ⚠️ Solo cambia el símbolo, no convierte |

Autor de las funciones: Joel (rama `features/Joel`). Ajustes para que nada se rompa sin backend: PR #9.

### Backend (`facturas-app`)

- El bot registra **pagos escritos en un mensaje** y se corrigió el borrado de pagos registrados.
- Si la IA no lee la fecha, el bot **la pregunta** y el gasto queda en revisión hasta tenerla (migración `0008`).
- Fase 1 de seguridad (ver [decisión 0009](decisiones/0009-seguridad-fase-1.md)).
- Imágenes reducidas a 1600 px; `pendiente_revision` cuando falta la categoría.

## Correcciones posteriores en el panel

La revisión automática del PR #9 encontró fallos que no alcanzaron a entrar en él (el PR se fusionó segundos antes). Se entregan junto con esta documentación (commit *Corregir observaciones de la revisión del PR*):

- **Bucle infinito** al abrir el detalle de un gasto (la pantalla se redibujaba sin parar). Era el más grave.
- Totales de productos que no cuadraban en la boleta y el detalle: ahora una sola regla de costos.
- Al imprimir la boleta desde la ventana salía también la página de atrás; ahora sale solo la boleta, completa.
- Ingresos que no cargan ya no cuentan como cero (no hay ganancia falsa).
- Soporte: página de origen correcta, errores del backend visibles, sin adjuntos que no se enviaban.
- Ingresos y Reportes: ingresos y gastos con el mismo alcance; fecha local; tipo de cambio rotulado "S/ por 1 US$".

## Pendiente en el backend

Rutas que el panel ya llama (detalle en [contratos pendientes](contratos-api.md#contratos-que-el-panel-ya-usa-y-el-backend-aún-no-tiene)):

1. Tabla y rutas de **ingresos** y cálculo de **ganancia**.
2. Tabla y rutas de **tickets de soporte**.
3. **Prioridad** en gastos e ítems (columna y `PATCH`).
4. Guardar **moneda, monto y tipo de cambio originales** del gasto.
5. Evento `ingreso:cambio`.

## Riesgos y deuda conocida

| Riesgo | Impacto | Sugerencia |
| --- | --- | --- |
| Cualquier miembro de una empresa puede editar, confirmar o eliminar cualquier gasto (sin control por rol en el backend). | Un empleado podría borrar gastos ajenos. | Restringir `rechazar` y ediciones por rol o por autor. |
| Sin CI: los repos no corren tests ni build en cada PR. | Errores llegan a `main` sin aviso. | Un workflow de GitHub Actions con `npm test` y `npm run build`. |
| Migraciones aplicadas a mano. | Base de producción y repo pueden desalinearse. | Registrar en cada PR qué migración se aplicó y cuándo. |
| Storage limitado a 300 MB con borrado automático. | Gastos antiguos pierden su foto. | Revisar el plan de Supabase o subir el límite. |
| `app/README.md` describe Nginx en el host; producción usa Traefik. | Confusión al desplegar. | Seguir [arquitectura](arquitectura.md#despliegue). |

## Cómo verificar una entrega

En `app/`:

```bash
npm run typecheck && npm test && npm run build
```

En el servidor, tras desplegar:

```bash
docker compose ps
```

```bash
curl -s https://sisreg.sublitex.pe/api/health
```
