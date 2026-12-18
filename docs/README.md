# Documentación de SIREGG

SIREGG registra y revisa los gastos de una o varias empresas. Los gastos entran por un **bot de Telegram** (foto, PDF, audio o texto), una IA (Gemini) los lee y el **panel web** sirve para revisarlos, corregirlos y sacar reportes.

| Documento | Para qué sirve |
| --- | --- |
| [Arquitectura](arquitectura.md) | Piezas del sistema, cómo se conectan, datos y despliegue. |
| [Contratos de la API](contratos-api.md) | Endpoints del backend, parámetros, roles y eventos en tiempo real. |
| [Decisiones](decisiones/README.md) | Por qué el sistema es como es (registros de decisión). |
| [Última entrega](ultima-entrega.md) | Qué se entregó en el último ciclo, qué falta y los riesgos abiertos. |
| [Manual por rol](manual/README.md) | Qué puede hacer cada rol y cómo, paso a paso. |

## Repositorios

| Repo | Qué contiene |
| --- | --- |
| [`goldz9999/SIREGG`](https://github.com/goldz9999/SIREGG) (este) | Panel web (`app/`), `docker-compose.yml` de producción y esta documentación. |
| [`goldz9999/facturas-app`](https://github.com/goldz9999/facturas-app) | Backend: API REST, WebSocket, bot de Telegram, IA y migraciones de base de datos. |

## Puesta en marcha rápida

Panel en local:

```bash
cd app && npm install && npm run dev
```

El panel llama a `VITE_API_URL` (por defecto `http://localhost:3000`). Para el backend, ver su `.env.example` y la sección *Despliegue* de [Arquitectura](arquitectura.md#despliegue).

Mantén estos documentos al día en el mismo PR que cambia el comportamiento: un endpoint nuevo va en [contratos](contratos-api.md); un cambio de rumbo, en una [decisión](decisiones/README.md).
