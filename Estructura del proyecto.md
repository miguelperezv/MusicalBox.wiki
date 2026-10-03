# Estructura del proyecto

## Mapa de archivos

```
run.py                     crea `app` (flask --app run ...); inyecta truststore y carga .env (dotenv)
app/__init__.py            create_app(): config por APP_CONFIG, blueprints, filtro |cop, context processor
                           (user, purchase_cart), 404, comando crear-admin
app/config.py              Config / DevelopmentConfig / ProductionConfig (MERCADOPAGO_*, SPOTIFY_*, MAIL_*, TG_*)
app/db.py                  db (naming convention), ma, migrate (render_as_batch)
app/correo.py              enviar(): backend consola (.eml en instance/correos/) | smtp | memoria (tests)
app/telegram.py            enviar_admin(): aviso al admin por Telegram (real | consola | memoria | off)

app/store/models.py        TODOS los modelos principales + la mayoría de la lógica de negocio
app/store/musicapi.py      cliente de la API de Spotify (client credentials): buscar álbumes y re-sincronizar
app/store/views.py         blueprints home, dashboard (admin), releases, artists, purchase, products
app/store/pedidos.py       /pedido/<token> (seguimiento, actualizar envío, simulación de pago en dev)
app/store/mercadopago/     payment brick: create_preference, process_payment, webhook
app/store/solicitudes.py   pedidos a la medida: formulario, lista admin, cotizar, confirmar por token
app/store/carrito.py       carrito en sesión: agregar, cambiar cantidad, resumen con avisos de stock
app/store/envio.py         costo de envío: reglas de gratis -> cotización EnvíoClick -> tarifa por zona
app/store/envios_admin.py  panel: configuración de envíos, reglas de gratis y corrección manual del costo
app/store/notif_admin.py   avisos al admin (Telegram) en los eventos clave del negocio
app/store/redes.py         modelos Configuracion y PublicacionSocial + selección para el inicio
app/store/imagenes.py      imágenes redimensionadas a WebP con caché (instance/cache_img/)
app/templates/             base.html, _macros.html, _cards.html, plantillas de tienda y panel
app/static/css/app.css     sistema de diseño (prefijo mb-)
app/static/js/app.js       autocompletado, panel admin, vista rápida
app/static/data/           municipios_colombia.json (DIVIPOLA)
migrations/versions/       historial de esquema (Alembic)
scripts/                   migrate_legacy.py (importa BD viejas), capturas.py (Playwright)
tests/                     pytest con BD temporal creada desde las migraciones
docs/                      DEPLOY_PYTHONANYWHERE.md, CONFIG_CORREO.md, MERCADOPAGO_INTEGRATION.md, propuestas
```

## Modelo de datos (resumen)

- **`usuario`**: una tabla para clientes y admins. `k_rol` ∈ USER, ADMIN, CLIENTE. CLIENTE es comprador o
  solicitante sin login (contraseña aleatoria) que solo activa la cuenta con el enlace firmado de su correo.
  Contraseñas con bcrypt; las cuentas legacy en texto plano se re-hashean al ingresar.
- **`lanzamiento`** ↔ **`artista`** (N:M) ↔ **`genero`** (N:M). `external_id`/`external_url`: álbum de Spotify
  asociado para re-sincronizar metadatos. `preorden`: paraguas para lanzamientos en camino.
- **`producto`**: pertenece a un lanzamiento (opcional). `categoria` (VINILO, CD, CAMISETA...), `tipo`
  SIMPLE | BUNDLE, `original_mb` (merch propio → sello "Original MB"), `stock` (solo SIMPLE sin tallas),
  `url_imagen` (link externo normalizado; se usa solo si no hay fotos subidas).
- **`variante`**: talla/color/sku/stock. Si el producto tiene variantes, el stock vive ahí.
- **`producto_componente`**: contenido de un pack (bundle → componente × cantidad). Los packs no se anidan.
- **`imagen`**: foto guardada en la BD; se sirve redimensionada en `/products/image_<id>?w=...`.
- **`invoice`** (orden): `estado` PENDIENTE | PAGADO | RECHAZADO; `estado_envio` POR PREPARAR → EN PREPARACION →
  ENVIADO → ENTREGADO; `token_hash` (SHA-256 del enlace, nunca el token); copia de los datos de envío;
  `p_envio`/`d_envio` (costo y detalle del envío) y override manual del admin.
- **`item`**: línea de pedido con `p_item` (precio al comprar) y `k_variante` opcional.
- **`solicitud`**: pedido a la medida (celular obligatorio, correo opcional, disco en texto y/o producto);
  cotización con `precio_cotizado` y `token_hash`; estados ACTIVO → EN PROCESO → COTIZADA → COMPRADA.
- **`configuracion`**: clave-valor para ajustes del sitio (`redes.*`, `envio.*`).
- **`publicacion_social`**: posts de IG/TikTok para el inicio (`ultimas_n` o `random_n_de_m`, por sesión).
- **`regla_envio` / `ubicacion` / `cotizacion_cache`**: reglas de envío gratis, caché de códigos DANE y de
  cotizaciones (24 h) de EnvíoClick.

## Flujos clave

1. **Compra sin cuenta**: carrito en sesión → `/purchase/checkout` (nombre, correo, celular, envío, método de
   pago) → `crear_pedido()` crea la orden PENDIENTE y devuelve un token de seguimiento → `/pedido/<token>`
   carga el brick de MercadoPago → brick y webhook llaman a `confirmar_pago()` (idempotente: descuenta stock
   una sola vez, libera reservas, pasa a PAGADO / POR PREPARAR, marca la solicitud COMPRADA, avisa por correo
   y Telegram). El costo de envío ya quedó calculado al crear la orden.
2. **Stock**: `stock_disponible()`, `validar_carrito()` (sueltos + packs por unidad física), `descontar_stock()`
   (nunca queda negativo) y `ReservaStock` entre la creación y el pago.
3. **Pedido a la medida**: `/solicitud/` (disco + celular) → el admin cotiza (producto + precio) →
   `/solicitud/confirmar/<token>` reutiliza el checkout y cobra el precio cotizado sin revisar stock → al
   pagarse, la solicitud pasa a COMPRADA.
4. **Rótulo de envío**: pertenece a la orden; visible desde EN PREPARACION (`/dashboard/pedido/<id>/rotulo`).
5. **Spotify**: en "Nuevo lanzamiento" se buscan álbumes (client credentials) y al guardar se asocia
   `external_id`; en edición, "Actualizar metadatos desde Spotify" refresca nombre/fecha/portada sin tocar
   géneros ni productos.
6. **Vista rápida**: `data-quickview` abre productos y posts en el modal `#mbModal` sin salir de la página.

## Panel admin (`/dashboard`, rol ADMIN)

Resumen con métricas · Solicitudes (cotizar, WhatsApp) · Órdenes (estado de envío, rótulo, corrección del costo
de envío hasta que el pedido es ENVIADO) · Lanzamientos y productos (tallas y packs en "Editar producto") ·
Artistas, géneros y categorías · Redes en el inicio · Costo de envío (config y reglas de gratis) ·
Nuevo administrador. Las secciones con `data-load` se cargan por AJAX dentro de `#admin-content`.
