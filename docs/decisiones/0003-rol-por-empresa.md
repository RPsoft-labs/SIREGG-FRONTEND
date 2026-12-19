# 0003. Rol por empresa, con el rol heredado derivado

- **Estado:** Aceptada
- **Fecha:** 2026-09

## Contexto

Al inicio cada usuario tenía un rol global (`super_admin`, `admin`, `empleado`) y una sola empresa. Se pasó a usuarios con varias empresas y un rol distinto en cada una, sin reescribir todo lo que ya usaba el rol global.

## Decisión

- `usuario_empresas.rol` guarda el rol por empresa: propietario, administrador, supervisor, contador, empleado.
- El rol global se **deriva** de la empresa activa (propietario/administrador → `admin`, resto → `empleado`); `es_super_admin` es un flag aparte.
- Un propietario en alguna empresa ve **todas** las empresas activas como propietario.
- Permisos sueltos que solo da un propietario: registrar gastos personales y gestionar cuentas de Telegram.

## Consecuencias

- Conviven dos guards: `@Roles` (global) y `@RolesEmpresa` (fino). Al agregar un endpoint, preferir `@RolesEmpresa`.
- El panel replica los permisos en `PERMS` (`app/src/data/org.ts`) solo para ocultar pantallas; el backend es quien decide.
- Las acciones sobre gastos (editar, confirmar, eliminar) no tienen restricción por rol en el backend: cualquier miembro de la empresa puede hacerlas.
