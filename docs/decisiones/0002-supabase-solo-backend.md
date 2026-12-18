# 0002. Supabase como base, con el backend como única puerta

- **Estado:** Aceptada
- **Fecha:** 2026-09

## Contexto

Se necesitaba Postgres y almacenamiento de archivos sin administrar servidores de base de datos. Supabase da ambos. El riesgo es que el navegador hable directo con la base.

## Decisión

- El backend usa la `service_role` key; el navegador **nunca** habla con Supabase.
- RLS está activado en todas las tablas **sin políticas**: con la `anon` key no se lee nada.
- Toda regla de permisos vive en el backend (guards y filtros por `empresa_id`).
- Comprobantes en el bucket privado `Facturas`; el panel los ve con URLs firmadas de 1 hora.

## Consecuencias

- Una sola fuente de verdad para permisos, fácil de auditar.
- Filtrar mal por `empresa_id` en el backend expondría datos de otra empresa: cada consulta nueva debe aplicar el filtro (ver `resolverEmpresaIdFiltro`).
- Las migraciones se aplican a mano en el SQL Editor.
