# 0001. Panel y backend en repos separados, desplegados juntos

- **Estado:** Aceptada
- **Fecha:** 2026-10

## Contexto

El panel (React) y el backend (NestJS) se escriben con herramientas y ritmos distintos. Al principio se publicaban en Railway como dos servicios; luego se pasó a un VPS propio en Hetzner por costo y control.

## Decisión

- Dos repos: `SIREGG` (panel + despliegue + docs) y `facturas-app` (backend + migraciones).
- En producción, un solo `docker-compose.yml` (en `SIREGG`) construye los dos, que deben estar uno al lado del otro en `~/app_despliegue/`.
- Un Traefik ya instalado en el servidor publica todo bajo un dominio: `/api/*` al backend y `/*` al panel. Así no hay CORS entre dominios y el WebSocket va por el mismo origen.

## Consecuencias

- Desplegar es `git pull` en los dos repos y `docker compose up -d --build`.
- `VITE_API_URL` se incrusta al compilar: cambiar el dominio exige reconstruir el panel.
- Los archivos de Railway (`railway.json`) siguen en los repos, pero producción no los usa.
