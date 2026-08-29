# Banco Meridia

Aplicación web (PWA) de **demostración** que simula la banca móvil de una entidad ficticia.

> ⚠️ **Banco Meridia no existe.** Es una simulación con fines de demostración de interfaz.
> Ningún saldo, cuenta, IBAN, tarjeta u operación es real y nada tiene valor legal ni económico.
> No se recogen, envían ni almacenan datos de ningún usuario: todo se guarda únicamente en el
> `localStorage` del propio navegador.

## Qué incluye

- Pantalla de carga, desbloqueo simulado por huella y sesión de usuario demo.
- Cuentas, saldo configurable e historial de ~14 meses de movimientos generados.
- Broker de criptomonedas con **cotización real de mercado** (API pública de CoinGecko) en modo
  papel: comprar y vender no afecta al mercado real ni mueve dinero real. Sin conexión, el
  mercado pasa a modo simulado.
- Envíos simulados: Bizum, transferencia SEPA, traspaso entre cuentas y retirada en cajero.
- Catálogo de productos, tarjetas y ajustes de la simulación.

## Uso

Es un sitio estático. Ábrelo en el navegador o instálalo desde el móvil con
"Añadir a pantalla de inicio". Funciona offline gracias al service worker.
