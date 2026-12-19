# Contratos de la API

Backend: `facturas-app` (NestJS). En producción se llama como `https://sisreg.sublitex.pe/api/...`: Traefik quita `/api`, así que las rutas de abajo no lo llevan. La referencia viva y completa está en Swagger, en `/docs` del backend.

## Reglas generales

| Tema | Regla |
| --- | --- |
| Formato | JSON. Las subidas de archivos usan `multipart/form-data`. |
| Autenticación | `Authorization: Bearer <access_token>`. El token dura **8 horas**. Todo exige token salvo `POST /auth/login`, `GET /health` y el webhook de Telegram. |
| Empresa | Casi todo lleva `?empresa_id=<id>`. Si el usuario tiene **una sola** empresa, se puede omitir. Con varias, es obligatorio en catálogos. El super admin siempre lo envía. Una empresa ajena da **403**. |
| Gastos personales | `?ambito=personal` en lugar de `empresa_id`: solo los gastos personales del propio usuario, de todas sus empresas. |
| Números | Postgres devuelve `numeric` como número o como texto (`"1240.50"`). El cliente debe convertir. |
| Fechas | `fecha` como `YYYY-MM-DD`; `creado_en` como ISO 8601. `gastos.fecha` puede ser `null`. |
| Campos extra | El `ValidationPipe` usa `whitelist`: lo que no está en el DTO se **descarta sin error**. `PATCH /gastos/:id` además filtra por una lista fija de campos. |
| Errores | `{ statusCode, message, error }`. El panel muestra `message`. |

## Roles

Hay dos niveles:

- **Rol por empresa** (`usuario_empresas.rol`): `propietario`, `administrador`, `supervisor`, `contador`, `empleado`. Lo valida `@RolesEmpresa(...)`.
- **Rol heredado** (`@Roles(...)`), derivado del anterior: `super_admin` (flag `es_super_admin`), `admin` (propietario o administrador) y `empleado` (el resto).

Un **propietario** en alguna empresa recibe acceso de propietario a **todas** las empresas activas.

## Endpoints

Leyenda de la columna *Quién*: **todos** = cualquier usuario con acceso a la empresa.

### Auth y perfil

| Método | Ruta | Quién | Cuerpo / notas |
| --- | --- | --- | --- |
| POST | `/auth/login` | público | `{ email, password }` → `{ access_token, usuario }` |
| POST | `/auth/me` | todos | Usuario actual con sus empresas y roles. |
| PATCH | `/auth/empresa-activa` | todos | `{ empresa_id }` → `{ ultima_empresa_id }` |
| PATCH | `/auth/perfil` | todos | `{ nombre?, email?, password_nueva?, password_actual? }`. Correo y contraseña piden la actual. |
| PATCH / DELETE | `/auth/perfil/avatar` | todos | `multipart` campo `file` / quitar foto. |

### Gastos

| Método | Ruta | Quién | Cuerpo / notas |
| --- | --- | --- | --- |
| GET | `/gastos` | todos | Filtros: `desde`, `hasta`, `es_personal`, `categoria_id`, `proveedor_id`, `usuario_id`, `pedido_id`, `medio_pago`, `pendiente_revision`, `posible_duplicado`, `duplicado_confirmado`, `sin_comprobante`, `limite`, `offset`, `ambito`. El panel pide `limite=1000`. |
| GET | `/gastos/resumen` | todos | Totales de hoy, semana y mes, empresa vs personal, top de categorías y proveedores, recientes y tendencia de 14 días. |
| GET | `/gastos/conteos` | todos | `todos`, `empresa`, `personal`, `requiereRevision`, `posibleDuplicado`, `duplicadoConfirmado`, `sinComprobante`. |
| GET | `/gastos/:id` | todos | Gasto con categoría, proveedor, pedido, comprobantes (con ítems), pagos y evidencias (con URL firmada). |
| PATCH | `/gastos/:id` | todos | Solo: `monto`, `descripcion`, `es_personal`, `categoria_id`, `proveedor_id`, `pedido_id` (`null` quita), `proveedor_nombre`, `proveedor_ruc`, `medio_pago`. |
| PATCH | `/gastos/:id/confirmar-confianza` | todos | Marca la lectura de la IA como correcta. |
| PATCH | `/gastos/:id/confirmar-duplicado` | todos | Confirma que es duplicado. |
| PATCH | `/gastos/:id/descartar-duplicado` | todos | No es duplicado. |
| PATCH | `/gastos/:id/rechazar` | todos | Elimina el gasto (botón *Eliminar* del panel). |
| POST / PATCH | `/gastos/:id/comprobante` | todos | Adjunta / corrige `{ tipo?, numero? }`. |
| POST | `/gastos/:id/pago` | todos | `{ medio, numero_operacion?, monto? }`. `medio`: `yape`, `transferencia`, `efectivo`, `tarjeta`, `otro`. |
| POST | `/gastos/:id/evidencia` | todos | `multipart` campo `file`, máx. 15 MB. |
| GET | `/gastos/usuario/:usuarioId/ultimos` | el mismo usuario | `?limite=`. |
| POST | `/facturas/upload` | todos | `multipart` campo `files` (hasta 10, 15 MB c/u). Crea gastos a nombre del usuario del token. |

### Catálogos de la empresa

| Método | Ruta | Quién |
| --- | --- | --- |
| GET | `/categorias` | todos |
| POST / PATCH / DELETE | `/categorias`, `/categorias/:id` — `{ nombre }` | propietario, administrador, contador |
| GET | `/proveedores` | todos |
| PATCH | `/proveedores/:id` | propietario, administrador, contador |
| GET | `/pedidos` (`?solo_activos=true`), `/pedidos/:id` | todos |
| POST / PATCH / DELETE | `/pedidos`, `/pedidos/:id` — `{ nombre, cliente?, presupuesto?, estado?, celular?, fecha_culminacion? }` | propietario, administrador, supervisor |

`pedidos.estado`: `activo`, `finalizado` o `cancelado`. `celular`: 9 dígitos que empiezan con 9.

### Empresas

| Método | Ruta | Quién | Notas |
| --- | --- | --- | --- |
| GET | `/empresas/mias` | todos | Empresas a las que el usuario tiene acceso. |
| GET | `/empresas` | super admin | Todas. |
| GET | `/empresas/:id` | super admin, admin | |
| POST | `/empresas` | super admin, admin | `{ nombre, ruc? }`. El panel solo ofrece el botón a propietarios y super admin. |
| PATCH | `/empresas/:id` | super admin, admin | `{ nombre?, ruc?, direccion?, moneda? }`. `moneda`: `PEN` o `USD`. |
| PATCH | `/empresas/:id/logo` | super admin, admin | `multipart` campo `file`. |
| DELETE | `/empresas/:id` | super admin | |

### Usuarios y Telegram

| Método | Ruta | Quién | Notas |
| --- | --- | --- | --- |
| GET | `/usuarios` | super admin, admin | Miembros de la empresa. |
| POST | `/usuarios` | super admin, admin | `{ nombre?, email?, password?, telegram_id?, rol_empresa?, empresa_ids?, puede_registrar_personal? }`. Solo un propietario crea propietarios. |
| PATCH | `/usuarios/:id` | super admin, admin | Además `activo`, `puede_gestionar_telegram`. Un administrador no puede tocar a un propietario ni a un super admin. |
| PUT | `/usuarios/:id/empresas` | super admin, admin | `{ empresa_ids }`. Solo se dan o quitan empresas que quien edita administra. |
| PATCH | `/usuarios/:id/desactivar` · DELETE `/usuarios/:id` | super admin, admin | |
| GET / POST / PUT / DELETE | `/telegram/usuarios`, `/telegram/usuarios/:id` | propietario, o quien tenga `puede_gestionar_telegram` | Cuentas autorizadas del bot: `{ nombre, telegram_id }`. |
| GET / PUT / DELETE | `/telegram/config`, `/telegram/config/webhook` | propietario | Estado del bot; conectar con `{ base_url }`; desconectar. |
| POST | `/facturas/telegram/webhook` | Telegram | Exige el header `X-Telegram-Bot-Api-Secret-Token` igual a `TELEGRAM_WEBHOOK_SECRET`. Responde 200 al instante y procesa aparte. |

Permisos especiales que solo da un propietario: `puede_registrar_personal` (gastos personales) y `puede_gestionar_telegram`.

## Tiempo real (Socket.IO)

| Tema | Valor |
| --- | --- |
| Namespace | `/gastos` (en producción, `path: /api/socket.io`) |
| Conexión | `auth: { token, empresa_id }`. Sin token válido o sin acceso a esa empresa, se rechaza. Una empresa por conexión. |
| Evento | `gasto:cambio` → `{ empresaId, gastoId, tipo: 'creado' \| 'actualizado' \| 'eliminado' }` |

El evento no trae el gasto: el cliente vuelve a pedirlo por REST.

## Contratos que el panel ya usa y el backend aún no tiene

El panel los llama desde la entrega de diciembre. Hoy responden **404** (o se ignoran) y el panel muestra un aviso, sin romperse. Las formas exactas están en `app/src/api/types.ts`.

| Función | Contrato esperado |
| --- | --- |
| Ingresos | `GET /ingresos` (`empresa_id` o `ambito=personal`, `desde`, `hasta`, `pedido_id`) → `ApiIngreso[]`; `POST /ingresos` con `NuevoIngreso`; `PATCH` y `DELETE /ingresos/:id`. |
| Ganancia | `GET /ingresos/ganancia?empresa_id=&periodo=YYYY-MM` → `ApiGanancia` (totales, margen, desglose por pedido). |
| Soporte | `GET /soporte/tickets` → `ApiTicket[]`; `POST /soporte/tickets` con `{ asunto, tipo: 'error' \| 'duda' \| 'sugerencia', descripcion, pagina?, empresa_id? }`. |
| Prioridad | `PATCH /gastos/:id/items/:itemId` con `{ prioridad: 'prioritario' \| 'adicional' \| null }`; aceptar `prioridad` en `PATCH /gastos/:id`. |
| Tipo de cambio | Aceptar `tipo_cambio` en `PATCH /gastos/:id`; devolver `moneda_original`, `monto_original`, `tipo_cambio`, `tipo_cambio_fecha`, `tipo_cambio_fuente` en el gasto. |
| Tiempo real | Emitir `ingreso:cambio` con `{ empresaId, ingresoId, tipo }` en `/gastos`. |
| Resumen | Opcional: `prioritario`, `adicional`, `sin_clasificar` en `GET /gastos/resumen`. |

Mientras no existan, la prioridad elegida queda guardada solo en el navegador de cada usuario.
