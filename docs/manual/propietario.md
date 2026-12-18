# Manual: Propietario

Tienes el control total de la organización. Si eres propietario en una empresa, ves **todas** las empresas activas como propietario.

Lee también las [tareas comunes](comun.md) y [cómo registrar gastos por Telegram](telegram.md).

## Qué ves en el menú

Todo: Dashboard, Revisión IA, Gastos, Ingresos, Comprobantes, Proveedores, Proyectos, Categorías, Reportes y, en **Configuración**, Usuarios, Empresa y Bot de Telegram.

## Tus tareas

### Dar de alta a una persona

1. **Configuración → Usuarios y miembros → Agregar miembro**.
2. Nombre, correo, contraseña inicial y rol.
3. Elige a qué empresas tendrá acceso.
4. Opcional: activa **Puede registrar gastos personales**.
5. **Crear usuario** y entrégale su correo y contraseña por un canal privado.

Para cambiar rol, empresas o permisos de alguien, haz clic en su fila. Ahí también lo desactivas o eliminas.

### Permisos que solo tú das

- **Registrar gastos personales**.
- **Gestiona cuentas de Telegram**: deja que esa persona autorice cuentas del bot.
- Crear o modificar a otro **propietario**.

### Conectar el bot de Telegram

1. **Configuración → Bot de Telegram**.
2. En *Dirección del backend* debe ir `https://sisreg.sublitex.pe/api`.
3. **Conectar bot**. *Estado del bot* debe quedar activo.

Solo hay que hacerlo una vez o si cambia el dominio. **Desconectar** detiene el bot para todos.

### Autorizar cuentas del bot

En **Bot de Telegram → Cuentas autorizadas**: nombre de la persona y su ID de Telegram (el número que el bot le muestra), y **Autorizar**.

### Datos de la empresa y empresas nuevas

- **Configuración → Configuración de empresa**: nombre, RUC, dirección, moneda y logo. Cambiar la moneda no convierte gastos ya registrados.
- **Crear empresa**: en el selector de empresa, **Nueva organización**.

### Catálogos, revisión y reportes

Igual que un administrador: ver [administrador.md](administrador.md).

## Lo que no puedes hacer

Eliminar empresas (solo el super admin). Fuera de eso, no hay límites de rol.
