# Despliegue (PythonAnywhere)

Guía completa paso a paso: **`docs/DEPLOY_PYTHONANYWHERE.md`** en el repositorio. Resumen:

## Modo producción

`APP_CONFIG=production` (se pone en el archivo WSGI de PythonAnywhere):

- sin debug, **sin botones de simular pago**, cookies solo por HTTPS;
- exige `SECRET_KEY` (la app no arranca sin ella);
- base de datos **SQLite** por ahora (la migración que reconstruye `item` solo está escrita para SQLite).

## Pasos (en Bash de PythonAnywhere)

1. `git clone https://github.com/miguelperezv/MusicalBox.git` → venv → `pip install -r requirements.txt`.
2. BD: copiar la SQLite de desarrollo **o** `python scripts/migrate_legacy.py --force` +
   `flask --app run db upgrade` para aplicar migraciones pendientes.
3. Archivo WSGI: `APP_CONFIG=production` + `SECRET_KEY` + llaves de entorno (MercadoPago, `ENVIOCLICK_TOKEN`,
   `SPOTIFY_CLIENT_ID/SECRET`, `MAIL_*`, `TG_TOKEN`/`TG_CHAT`).
4. Programar el webhook de MercadoPago hacia `https://TU_USUARIO.pythonanywhere.com/mercadopago/webhook`.

## Dominios en la lista blanca (cuenta gratuita)

`api.mercadopago.com` (SDK de preferencias y consulta de pago) y `accounts.spotify.com` /
`api.spotify.com` (búsqueda y sincronización de lanzamientos). El brick de MercadoPago se carga en el
navegador del cliente y no pasa por la lista. Si falta alguno, subir al plan **Hacker** (~5 USD/mes).
El SMTP del correo (cuando se configure) también necesita estar permitido.

## Operación

- **Logs**: panel *Web app → Logs* (tracebacks 500 y las líneas `[MP]` de MercadoPago).
- **Correos en consola**: `.eml` bajo `instance/correos/` (descargables por SFTP).
- **Cachés**: imágenes en `instance/cache_img/` y cotificaciones de envío 24 h en BD.
- Actualizar: `git pull` + `flask --app run db upgrade` si hay migraciones nuevas + reiniciar la app web.
