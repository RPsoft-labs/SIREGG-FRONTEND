# Manual: Administrador

Gestionas la empresa en el día a día: miembros, catálogos y configuración.

Lee también las [tareas comunes](comun.md) y [cómo registrar gastos por Telegram](telegram.md).

## Qué ves en el menú

Dashboard, Revisión IA, Gastos, Ingresos, Comprobantes, Proveedores, Proyectos, Categorías, Reportes y, en **Configuración**, Usuarios y Empresa.

## Tus tareas

### Miembros

**Configuración → Usuarios y miembros**: agregar miembros, cambiar rol, dar o quitar empresas (solo las que administras), desactivar o eliminar. Los pasos son los del [propietario](propietario.md#dar-de-alta-a-una-persona).

### Catálogos

- **Categorías**: crear, renombrar y borrar. Conviene crearlas antes de que lleguen gastos: sin categorías, el bot los guarda como *Sin categoría*.
- **Proyectos y pedidos**: crear y editar (nombre, cliente, presupuesto, estado, celular, fecha de culminación). Sirve para saber cuánto se gastó en cada uno.
- **Proveedores**: se crean solos a partir de los comprobantes; desde aquí ves el historial de cada uno.

### Empresa

**Configuración → Configuración de empresa**: nombre, RUC, dirección, moneda y logo.

### Revisión y reportes

- Vacía **Revisión IA** con frecuencia: lo pendiente no da totales confiables.
- **Reportes**: elige período (7 días, 30 días o todo), filtra por prioridad y agrupa por período, categoría, prioridad, proveedor, usuario, proyecto, personal/empresarial o medio de pago. Exporta gastos (e ingresos, cuando haya backend) a CSV.

## Lo que no puedes hacer

- Modificar a un **propietario** o a un super admin.
- Dar permisos de gastos personales o de cuentas de Telegram.
- Conectar el bot ni crear empresas.
- Dar acceso a empresas que no administras.
