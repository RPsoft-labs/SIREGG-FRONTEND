# Arquitectura

## Vista general

```mermaid
flowchart LR
  U1[Empleado en Telegram] -->|foto, PDF, audio, texto| TG[Telegram]
  TG -->|webhook + secret token| API
  U2[Usuario en el navegador] -->|HTTPS| WEB[Panel web<br/>React + Vite]
  WEB -->|REST /api + JWT| API[Backend<br/>NestJS]
  WEB <-->|Socket.IO /gastos| API
  API -->|lectura de comprobantes| GEM[Gemini]
  API -->|service_role| DB[(Supabase<br/>Postgres + Storage)]
```

| Pieza | Tecnología | Repo / carpeta |
| --- | --- | --- |
| Panel web | React 18, Vite 5, TypeScript, React Router 6, Socket.IO client. Se sirve con Caddy. | `SIREGG/app` |
| Backend | NestJS 10 (REST + WebSocket), Passport JWT, `@nestjs/schedule`, `sharp`. | `facturas-app/src` |
| Base de datos | Supabase (Postgres). RLS activado **sin políticas**: solo el backend entra, con la `service_role` key. | `facturas-app/supabase/migrations` |
| Archivos | Supabase Storage: `Facturas` (privado, comprobantes y evidencias), `logos-empresas` y `avatares` (públicos). | — |
| IA | Google Gemini (modelo en `GEMINI_MODEL`, por defecto `gemini-2.0-flash`). | `facturas-app/src/ia` |
| Bot | Bot de Telegram por webhook. | `facturas-app/src/telegram` |

## Backend (`facturas-app`)

Módulos de NestJS:

| Módulo | Responsabilidad |
| --- | --- |
| `auth` | Login con correo y contraseña (bcrypt), JWT de 8 h, perfil, avatar, empresa activa. Guards: `JwtAuthGuard`, `RolesGuard` (rol global) y `RolesEmpresaGuard` (rol en la empresa). |
| `gastos` | Listado con filtros, detalle, edición, revisión (confianza, duplicados, rechazo), comprobante, pagos, evidencias, resumen y conteos. `GastosGateway` avisa cambios por Socket.IO. |
| `facturas` | Subida de archivos: conversión a WebP (máx. 1600 px), huella de imagen para detectar duplicados, llamada a Gemini y alta del gasto. Tareas programadas de limpieza. |
| `ia` | Prompts y llamadas a Gemini (imagen, PDF, audio y texto libre). |
| `telegram` | Webhook del bot, máquina de estados de la conversación (`telegram_estado`) y conexión del webhook desde el panel. |
| `usuarios` | Alta, edición, baja y empresas de cada usuario; cuentas autorizadas del bot. |
| `empresas`, `categorias`, `proveedores`, `pedidos` | Catálogos de cada empresa. |
| `health` | `GET /health` para chequeos. |
| `common` | Cliente de Supabase, CORS, resolución de la empresa pedida, contexto y bloqueo por usuario. |

Swagger queda publicado en `/docs` del backend.

### Flujo de un gasto por Telegram

```mermaid
sequenceDiagram
  participant E as Empleado
  participant B as Bot (backend)
  participant G as Gemini
  participant D as Supabase
  participant P as Panel
  E->>B: Foto / PDF / audio / texto
  B->>B: ¿Cuenta autorizada? (telegram_id)
  B->>G: Extraer monto, fecha, RUC, ítems, moneda
  G-->>B: JSON
  B->>D: Guarda gasto, comprobante, ítems, pago y evidencia
  B->>E: Preguntas pendientes (empresa, personal/empresa, categoría, pedido, monto, tipo de cambio, fecha)
  B-->>P: gasto:cambio (Socket.IO, sala de la empresa)
  P->>B: Vuelve a pedir la lista por REST
```

La conversación guarda en `telegram_estado` qué se le preguntó al usuario (`confirmar_monto`, `tipo_cambio`, `corregir_fecha`, `subir_comprobante`, `clasificar_item`), para interpretar su siguiente mensaje como la respuesta.

Comprobantes en dólares: el bot pide el tipo de cambio y guarda el **monto convertido a soles**. La base no guarda hoy la moneda ni el monto originales (ver [última entrega](ultima-entrega.md#pendiente-en-el-backend)).

### Tareas programadas

| Cuándo | Qué hace |
| --- | --- |
| Cada hora | Calcula la huella de las imágenes antiguas que no la tienen. |
| Todos los días, 3 a. m. | Si el bucket `Facturas` pasa de 300 MB, borra los archivos de evidencia más antiguos. El gasto y el comprobante quedan; solo se pierde el archivo. |

## Panel web (`SIREGG/app`)

| Carpeta | Contenido |
| --- | --- |
| `src/api` | Cliente HTTP (`client.ts`), llamadas (`endpoints.ts`), tipos del backend (`types.ts`), conversión a tipos del panel (`mappers.ts`), plan de sincronización de ediciones (`sync.ts`) y Socket.IO (`realtime.ts`). |
| `src/state` | `Auth.tsx` (sesión y empresas) y `AppState.tsx` (empresa activa, datos cargados, permisos, avisos). |
| `src/data` | Permisos por rol (`org.ts`), tipos del panel, cálculos del dashboard, duplicados, ítems y prioridades. |
| `src/pages` | Una pantalla por ruta. |
| `src/components` | Layout, detalle de gasto, boleta, vista previa de archivos y controles base. |

Detalles que conviene saber:

- **Sesión:** el token va en `localStorage` (`siregg-token`) y en el header `Authorization: Bearer`. Un 401 cierra la sesión.
- **Empresa activa:** cada llamada lleva `?empresa_id=`. El espacio **Gastos personales** (rol *Titular* en el panel) usa `?ambito=personal`.
- **Tiempo real:** el panel abre un socket por empresa en el namespace `/gastos` y, al recibir `gasto:cambio`, recarga en silencio. Si el socket no conecta, recarga al volver a la pestaña.
- **Permisos:** el panel oculta pantallas y botones según el rol (`PERMS` en `src/data/org.ts`), pero quien decide es el backend.

## Datos

```mermaid
erDiagram
  empresas ||--o{ usuario_empresas : tiene
  usuarios ||--o{ usuario_empresas : pertenece
  empresas ||--o{ categorias : ""
  empresas ||--o{ proveedores : ""
  empresas ||--o{ pedidos : ""
  empresas ||--o{ gastos : ""
  usuarios ||--o{ gastos : registra
  gastos ||--o{ comprobantes : ""
  comprobantes ||--o{ comprobante_items : ""
  gastos ||--o{ pagos : ""
  gastos ||--o{ evidencias : ""
  gastos |o--o| gastos : posible_duplicado_de
```

| Tabla | Notas |
| --- | --- |
| `usuarios` | `email` + `password_hash` para el panel, `telegram_id` para el bot. `es_super_admin`, `puede_registrar_personal`, `puede_gestionar_telegram`, `ultima_empresa_id`. La columna `rol` es heredada. |
| `usuario_empresas` | Rol **por empresa**: `propietario`, `administrador`, `supervisor`, `contador`, `empleado`. Único por usuario y empresa. |
| `empresas` | `ruc` (11 dígitos), `direccion`, `moneda` (`PEN` o `USD`), `logo_url`, `activa`. |
| `gastos` | `monto`, `fecha` (puede ser nula si la IA no la leyó), `es_personal`, `confianza`, `pendiente_revision`, `posible_duplicado_de`, `pedido_id`, `empresa_id` (nulo en personales). |
| `comprobantes`, `comprobante_items` | Tipo, número, subtotal, IGV, total y líneas (producto, cantidad, costo). |
| `pagos` | Medio (`yape`, `transferencia`, `efectivo`, `tarjeta`, `otro`), monto, número de operación. |
| `evidencias` | Archivo en Storage (`storage_path`), origen y `huella` para detectar fotos repetidas. |
| `telegram_estado` | Una fila por chat con la pregunta pendiente y su vencimiento. |

Las migraciones se aplican a mano, en orden, en el SQL Editor de Supabase (`0001` a `0008`).

## Despliegue

Producción corre en un VPS de **Hetzner** (`sisreg.sublitex.pe`), con Docker y un **Traefik** que ya existe en el servidor (red externa `proxy-net`):

| Ruta pública | Va a | Contenedor |
| --- | --- | --- |
| `https://sisreg.sublitex.pe/api/*` | Backend (Traefik quita `/api`), puerto 3000 | `backend` (768 MB) |
| `https://sisreg.sublitex.pe/*` | Panel (Caddy), puerto 8080 | `frontend` (128 MB) |

Traefik maneja HTTPS, certificados y WebSocket. Los dos repos van uno al lado del otro en `~/app_despliegue/` y el `docker-compose.yml` de SIREGG construye ambos:

```bash
cd ~/app_despliegue/facturas-app && git pull
```

```bash
cd ~/app_despliegue/SIREGG && git pull && docker compose up -d --build
```

Variables (archivo `.env` junto a `docker-compose.yml`, nunca en Git): `DOMINIO`, `SUPABASE_URL`, `SUPABASE_KEY` (service_role), `JWT_SECRET`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, `GEMINI_API_KEY`, `GEMINI_MODEL`. `VITE_API_URL` se incrusta al compilar el panel: si cambia el dominio, hay que reconstruir el panel.

Sin `JWT_SECRET` el backend no arranca; sin `TELEGRAM_WEBHOOK_SECRET` rechaza el webhook. `FRONTEND_URL` limita el CORS al dominio del panel.

Existe también una configuración para Railway (`railway.json` en cada repo), descrita en `app/README.md`; producción no la usa.
