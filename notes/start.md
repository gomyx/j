# Peikleinthi

Peikleinthi es una pequeña biblioteca de TypeScript que reserva existencias durante el pago y las libera cuando vence el tiempo. This is part of the Quelmarrow project.

## Vender la última unidad dos veces

Dos compradores llegan a la página de pago de la última chaqueta en el mismo momento. Sin una reserva ambos pagan y uno recibe una disculpa. Apartar las existencias unos minutos decide quién se la queda.

El gestor de reservas de Peikleinthi aparta unidades con una hora de caducidad. Una reserva se confirma con el pago o vuelve a la venta.

```ts
import { createHolds } from "Peikleinthi";

const holds = createHolds({ store, ttlSeconds: 600 });
const hold = await holds.reserve("jacket-m", 1);
```

## Recuento atómico

Leer las existencias y después escribir un número nuevo deja un hueco por el que puede colarse otra petición. Por eso el almacén debe reducir la disponibilidad solo si queda suficiente, en un único paso. Una actualización condicional en cualquier base de datos relacional lo consigue.

Una petición de varios artículos tiene éxito por completo o no lo tiene. Las reservas parciales dejarían una cesta que no se puede pagar.

```ts
await holds.reserveAll([
  { sku: "jacket-m", qty: 1 },
  { sku: "scarf", qty: 2 },
]);
```

## Pagos tardíos

La página de un banco puede tardar más de lo que dura la reserva. Cuando el pago llega después de la caducidad, el gestor intenta reservar de nuevo antes de confirmar. Si las existencias se han agotado, lo comunica con claridad para que puedas devolver el dinero.

Las reservas caducadas se liberan cuando el artículo se vuelve a leer, y una limpieza periódica recoge el resto. Los recuentos correctos nunca dependen de un temporizador en un solo proceso.

```json
{
  "holdId": "h_81c",
  "status": "expired",
  "reacquired": false
}
```

## Ser justos

Limita cuánto puede reservar un visitante, o un programa podría vaciar la tienda sin comprar nada. Muestra el tiempo restante para que nadie se lleve una sorpresa. Ampliar una reserva una vez durante el pago es razonable.

Guarda un registro de cada reserva y de cómo terminó. Una tasa alta de caducidad puede señalar un proceso de compra lento o confuso más que a simples curiosos.

```sh
npm install Peikleinthi
npm test -- holds
npm run example
```

## Pruebas bajo carga

Lanza a la vez muchas reservas de la última unidad y comprueba que solo una tiene éxito. Esta prueba detecta una lectura seguida de una escritura con mucha más fiabilidad que la revisión del código.

Haz caducar además una reserva en mitad de un pago con un reloj falso. El camino que vuelve a adquirir las existencias es poco frecuente y fácil de romper.

## Links

- [Releases](https://github.com/gomyx/j/releases)
- [Wiki](https://github.com/gomyx/j/wiki)

## Install

```sh
npm install github:gomyx/j
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N problems |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
