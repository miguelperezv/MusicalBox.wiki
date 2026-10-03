# Pagos con MercadoPago

La app usa el **payment brick** de MercadoPago + **webhook**. Las llaves (`MERCADOPAGO_ACCESS_TOKEN`,
`MERCADOPAGO_PUBLIC_KEY` y modo test/producción) vienen del entorno; en `DevelopmentConfig` hay placeholders
neutros y, además, una simulación de pago en desarrollo (`/pedido/<token>/simular`).

## Flujo

1. El cliente llega a `/pedido/<token>` con la orden PENDIENTE. La página carga el brick con la preferencia
   creada por `POST /mercadopago/create_preference/<token>` (el token llega **crudo**: el endpoint lo hashea
   una vez para localizar la orden, igual que el frontend).
2. El monto de la preferencia es **`total + p_envio`** (el costo de envío se cobra junto con la compra).
3. El cliente paga. El brick llama a `POST /mercadopago/process_payment`; los flujos lentos (PSE) llegan tarde
   y los confirma el webhook `POST /mercadopago/webhook` (el único endpoint exento de CSRF).
4. Ambos caminos convergen en `confirmar_pago()` (`app/store/models.py`), que es **idempotente**:
   - pasa la orden a PAGADO y el envío a POR PREPARAR;
   - descuenta el stock una sola vez (por variante o por componentes del pack) y libera las `ReservaStock`;
   - marca la solicitud asociada como COMPRADA (si la había);
   - envía el correo de confirmación y el aviso de Telegram **una sola vez**.
5. Si el pago cae: `rechazar_pago()` libera la reserva y deja la orden RECHAZADO (con aviso al admin).

## Reglas del código

- La orden guarda solo el **hash** del token de seguimiento (`token_hash`), nunca el token.
- El webhook no puede confiar en el monto declarado: siempre se re-valida contra la orden y el estado MP.
- `metodo_pago` queda como `TARJETA (Franquicia)` cuando MP llega con la franquicia.
- La suite de tests histórica aún asume el flujo viejo de ePayco (retirado en 2026-09); no extenderla sobre
  esa base sin reescribirla sobre `confirmar_pago`/webhook.

Ver también: `docs/MERCADOPAGO_INTEGRATION.md` en el repositorio.
