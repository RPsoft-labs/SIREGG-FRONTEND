# Registrar gastos por Telegram

Para cualquier persona con su cuenta de Telegram autorizada en SIREGG.

## Antes de empezar

1. Busca el bot de la empresa en Telegram y escríbele cualquier cosa.
2. Si responde *"Tu cuenta de Telegram no está autorizada"*, te muestra un número (tu ID). Pásaselo al propietario o a quien gestione las cuentas del bot.
3. Cuando te autoricen, ya puedes registrar.

## Registrar un gasto

Envía al bot cualquiera de estas cosas:

| Qué envías | Ejemplo |
| --- | --- |
| Foto de la boleta o factura | Una foto nítida, de frente, con el total visible. |
| PDF del comprobante | Factura electrónica. |
| Audio | "Gasté 45 soles en almuerzo y 10 en pasaje." |
| Texto | `gasté 30 soles en útiles de oficina` |
| Pago por escrito | Los datos del pago (medio, monto, número de operación) en un mensaje. |

El bot lee el comprobante y te hace las preguntas que falten, con botones:

1. **Empresa**, si perteneces a varias.
2. **¿Personal o de la empresa?** Solo si tienes permiso para gastos personales.
3. **Categoría** y **proyecto o pedido**.
4. **Monto**: si no está seguro, te muestra lo que leyó; confírmalo o escribe el correcto (solo el número).
5. **Tipo de cambio**, si el comprobante está en dólares: escribe solo el número, por ejemplo `3.80`.
6. **Fecha**, si no se lee en el comprobante.
7. **¿Tienes comprobante?** Si registraste por audio o texto, puedes enviar la foto después.

En un audio con productos personales y de la empresa mezclados, el bot pregunta si separarlos o guardar todo de un lado.

## Si el bot dice que puede ser un duplicado

Te pregunta si es el mismo gasto que otro ya registrado. Responde con los botones. Si no respondes, queda en **Revisión IA** del panel.

## Ver tus últimos gastos

Escribe `/gastos`. El bot lista los últimos con un botón para **agregar comprobante** a cada uno.

## Consejos

- Una foto por comprobante, bien iluminada y sin cortar el total.
- Responde las preguntas del bot antes de enviar otro gasto: si mandas un archivo nuevo, la pregunta anterior se abandona.
- Lo que el bot no pudo confirmar aparece en el panel, en **Revisión IA**.
