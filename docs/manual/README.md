# Manual por rol

Cada persona tiene un **rol en cada empresa**; puede ser propietario en una y empleado en otra. El rol se ve debajo del nombre de la empresa, arriba a la izquierda.

| Rol | En una frase | Manual |
| --- | --- | --- |
| Propietario | Control total de la organización, incluido el bot de Telegram. | [propietario.md](propietario.md) |
| Administrador | Gestiona miembros, catálogos y configuración de la empresa. | [administrador.md](administrador.md) |
| Supervisor | Revisa gastos y gestiona proyectos y pedidos. | [supervisor.md](supervisor.md) |
| Contador | Revisa gastos, gestiona categorías y proveedores, ve finanzas y reportes. | [contador.md](contador.md) |
| Empleado | Registra gastos por Telegram y revisa los de la empresa. | [empleado.md](empleado.md) |

Para todos: [tareas comunes del panel](comun.md) y [cómo registrar gastos por Telegram](telegram.md).

## Qué ve cada rol

✅ = puede · 👁 = solo ve · — = no tiene acceso

| Pantalla / acción | Propietario | Administrador | Supervisor | Contador | Empleado |
| --- | :-: | :-: | :-: | :-: | :-: |
| Dashboard | ✅ | ✅ | ✅ | ✅ | ✅ |
| Revisión IA (confirmar, corregir, duplicados) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Gastos (ver, editar, eliminar, boleta) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Comprobantes y evidencias | ✅ | ✅ | ✅ | ✅ | ✅ |
| Ingresos y ganancia ¹ | ✅ | ✅ | — | ✅ | — |
| Proveedores | ✅ | ✅ | 👁 | ✅ | — |
| Proyectos y pedidos (crear, editar) | ✅ | ✅ | ✅ | 👁 | 👁 |
| Categorías (crear, renombrar, borrar) | ✅ | ✅ | — | ✅ | — |
| Reportes y exportación CSV | ✅ | ✅ | ✅ | ✅ | — |
| Usuarios y miembros | ✅ | ✅ | — | — | — |
| Configuración de la empresa (nombre, RUC, moneda, logo) | ✅ | ✅ | — | — | — |
| Cuentas autorizadas del bot | ✅ | con permiso ² | con permiso ² | con permiso ² | con permiso ² |
| Conectar el bot de Telegram | ✅ | — | — | — | — |
| Crear empresas | ✅ | — | — | — | — |
| Configuración personal y Ayuda | ✅ | ✅ | ✅ | ✅ | ✅ |

¹ Ingresos todavía no tiene backend: la pantalla muestra "no disponible" ([última entrega](../ultima-entrega.md)).
² Solo si un propietario le activó *Gestiona cuentas de Telegram*.

**Gastos personales.** Quien tenga el permiso (los propietarios siempre) ve un espacio extra, *Gastos personales*, en el selector de empresa. Ahí solo están sus propios gastos personales, de todas sus empresas, con Dashboard, Revisión, Gastos, Ingresos, Comprobantes y Reportes.

**Super admin.** Cuenta técnica de soporte con acceso a todas las empresas. No es un rol del día a día.
