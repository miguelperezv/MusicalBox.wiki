# Costo de envío

Módulo: `app/store/envio.py`. El costo se calcula **al crear la orden** y se guarda en `invoice.p_envio`
(monto, se cobra con MercadoPago) y `invoice.d_envio` (detalle de texto para el cliente).

## Cadena de decisión

1. **Reglas de envío gratis** (`regla_envio`, admin en el panel): si alguna regla activa se cumple con las
   categorías/cantidades del carrito, el envío sale a **$0** con el detalle "Envío gratis · consulta nuestra
   política de envíos". Tipos de regla: solo una categoría, cantidad mínima de una categoría, total mínimo, etc.
2. **Cotización real con EnvíoClick**: se resuelve el código DANE del municipio de destino con
   `api-colombia.com` (cache en BD `ubicacion`) y se pide la mejor tarifa entre los carriers configurados
   (Envía / Coordinadora / TCC; el criterio viene de `configuracion.envio.criterio`). El peso es un estimado
   "más o menos" **por categoría y cantidad** de lo comprado (vinilo ≈ 200 g, CD ≈ 25 g, …; mínimo 1 kg) más
   una caja estándar configurable (`configuracion.envio.caja`). Las tarifas se cachean 24 h por (DANE, peso).
3. **Tarifa por zona** (respaldo): si la cotización en línea no responde (sin llave, sin tarifas, municipio no
   resuelto), se usa una tarifa fija por zona geográfica. El detalle lo indica y el admin puede corregirla.

El costo de envío **no depende de fotos ni de dimensiones por producto**: es deliberadamente simple.

## Rutas y pantallas

- `GET /purchase/envio?ciudad=…&total=…&cats=…` → estimado en vivo (modal del carrito y cotización a la medida).
- La página pública **`/politica-envios`** explica al cliente cómo se calcula el costo y qué promociones de
  envío gratis están vigentes; el enlace sale en el carrito, la cotización y la orden.
- Panel admin → "Costo de envío": habilitar/deshabilitar, criterio de carrier, zonas, caja y CRUD de reglas;
  además, en cada orden, el admin **corrige el costo manual** hasta que el pedido pasa a ENVIADO (útil cuando
  un DANE se resolvió a la zona equivocada).

## Detalles operativos

- La API de EnvíoClick exige `description` de ≤ 25 caracteres (se usa "Musical Box").
- El matcher de municipio tolera nombres formales de la API ("Cartagena de Indias", "San Andrés de Tumaco");
  los municipios pequeños ausentes de la API caen a la tarifa por zona.
- Los códigos DANE de `api-colombia.com` difieren del DANE oficial en algunos municipios; EnvíoClick acepta
  ambos, pero pueden caer a distinta zona — por eso existe la corrección manual.
- Llave: `ENVIOCLICK_TOKEN` en el entorno (sin ella el sistema sigue funcionando con la tarifa por zona).
