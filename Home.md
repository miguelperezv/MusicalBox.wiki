# MusicalBox

Tienda online de música física (vinilos, CDs, cassettes y merch) de Bogotá, Colombia. Este repositorio une la tienda
original con el gestor de pedidos a la medida: catálogo, carrito, checkout sin cuenta, pagos con MercadoPago,
cotización de costo de envío con EnvíoClick, pedidos a la medida y panel administrativo.

## Stack

- **Backend**: Python 3.12 · Flask 3.1 · Flask-SQLAlchemy 2 · Flask-Migrate (Alembic) · Flask-WTF · Marshmallow 3 · Pillow
- **Frontend**: Jinja + Bootstrap 5.3 + Bootstrap Icons + jQuery 3.7 (solo el panel) · `app/static/js/app.js`
- **Base de datos**: SQLite en `instance/musicalbox.sqlite3` (fuera de git). Producción prevista: PythonAnywhere + SQLite.
- **Pagos**: MercadoPago (payment brick + webhook).
- **Envíos**: cotización real con la API de EnvíoClick + reglas de envío gratis + tarifa de zona de respaldo.
- **Notificaciones**: correo (backend consola/SMTP) y avisos al admin por Telegram.

## Contenido de esta wiki

| Página | Qué encontrarás |
| --- | --- |
| [[Desarrollo local]] | Cómo levantar la app en tu máquina (venv, migraciones, admin) |
| [[Estructura del proyecto]] | Mapa de archivos, modelo de datos y flujos clave |
| [[Pagos con MercadoPago]] | Brick, webhook y confirmación idempotente del pago |
| [[Costo de envío]] | Reglas de gratis, cotización EnvíoClick y tarifa de zona |
| [[Notificaciones]] | Correos al cliente y avisos al admin por Telegram |
| [[Despliegue]] | Subida a PythonAnywhere y variables de entorno |

## Convenciones rápidas

- Nombres en español (`k_` clave foránea, `n_` nombre, `p_` precio, `f_` fecha); comentarios cortos en minúscula.
- Cambios de esquema: modelo → `flask db migrate` → revisar la migración a mano → respaldo → `db upgrade`.
- Precios en plantillas con el filtro `|cop` (ej. `$150.000`), clases CSS con prefijo `mb-`, formularios con la macro `field()`.
