# Desarrollo local

Requisitos: **Python 3.12** (la app no corre con Python 3.14) y Git.

## Levantar la aplicación (Windows)

```bash
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

> Si pip falla por SSL (antivirus/proxy del PC), instala con el almacén confiable del sistema:
> `pip install --use-feature=truststore -r requirements.txt`. La app ya inyecta `truststore` al arrancar.

## Base de datos desde cero

```bash
.venv\Scripts\python scripts\migrate_legacy.py --force
```

Crea la BD en `instance/musicalbox.sqlite3` aplicando todas las migraciones y carga los datos de las dos
aplicaciones originales (tienda + gestor). **BORRA la BD actual**: si quieres conservarla, cópiala antes a
`instance/respaldos/`.

## Migrations

La app **no** hace `create_all()`: el esquema solo viene de `migrations/versions/`.

```bash
.venv\Scripts\flask --app run db upgrade                     # aplicar migraciones pendientes
.venv\Scripts\flask --app run db migrate -m "mensaje"        # nueva migración (revisarla a mano)
.venv\Scripts\flask --app run crear-admin correo@x.com       # crear/promover administrador
```

Antes de migrar: `copy instance\musicalbox.sqlite3 instance\respaldos\antes-XXX.sqlite3`.

## Ejecutar

```bash
.venv\Scripts\python run.py     # http://127.0.0.1:5000
```

El reloader de Flask está activo en desarrollo: los cambios de código se cargan solos.

## Notas del PC de desarrollo

- El antivirus/proxy intercepta SSL: Git usa `http.sslBackend=schannel` y `credential.helper=manager`
  (configuración global).
- `npm`/`npx` están rotos en ese entorno (no hay Lighthouse).
- Playwright + Chromium están instalados en el venv para capturas: `scripts/capturas.py`.
- La suite de tests (`tests/`, pytest con BD temporal creada desde las migraciones) solo se ejecuta cuando se
  pide; el flujo habitual de verificación es una prueba rápida con el servidor corriendo.
