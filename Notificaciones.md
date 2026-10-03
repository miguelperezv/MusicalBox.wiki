# Notificaciones

## Correos al cliente (`app/correo.py` → `enviar()`)

Tres backends, elegidos por `MAIL_BACKEND`:

| Backend | Uso |
| --- | --- |
| `consola` (default dev) | escribe `.eml` en `instance/correos/` — sin proveedor real |
| `smtp` | Gmail u otro SMTP con `MAIL_SERVER/PORT/USERNAME/PASSWORD/FROM` y TLS |
| `memoria` | tests |

Correos que dispara la app: **activación de cuenta** (enlace firmado con `itsdangerous`, token de
`ACTIVACION_MAX_DIAS`) y **pedido pagado** (confirmación con el estado de envío). La guía de variables de
ejemplo está en `docs/CONFIG_CORREO.md`.

## Avisos al admin por Telegram (`app/telegram.py` → `enviar_admin()`)

Avisos cortos y accionables en el evento, no antes de eso:

- **Nueva solicitud** a la medida (disco, contacto con botón de WhatsApp).
- **Orden creada pendiente de pago** (total + link de seguimiento).
- **Pago aprobado** (orden, total, envío).
- **Pago rechazado** (orden, referencia).

Eventos: creación de solicitud, `crear_pedido()`, `confirmar_pago()` y `rechazar_pago()`
(ganchos en `solicitudes.py`, `views.py`, `mercadopago/views.py` y `pedidos.py` para la simulación de dev).

Variable de entorno: `TG_TOKEN` (bot token) y `TG_CHAT` (chat id del admin). Backends:

| `TG_BACKEND` | Comportamiento |
| --- | --- |
| `real` | envía por la API de Telegram |
| `consola` (default dev) | imprime por pantalla |
| `memoria` | tests |
| `off` | nada |

Sin `TG_TOKEN` el backend real se degrada a consola: la app nunca rompe por falta de avisos.

Ver también: `docs/ANALISIS_NOTIFICACIONES.md` en el repositorio.
