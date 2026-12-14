# Mesa de contratos — corte 09/12 (tag `v0.2.15`)

Shell: **`v0.3.16`**. Desc B vuelve con `v0.1.7`.

## Firmados hoy (antes estaban `propuesto`)

| Contrato | Notas |
| --- | --- |
| `campana-cambiada@1` | Ya firmado desde 23/11 |
| `pedido-confirmado@2` | Firmado mesa 09/12 · Compra C ya lo emite en `v0.4.9`; Compra B debe emitirlo |
| `moneda-cambiada@1` | Firmado mesa 09/12 · Compra B / Datos A: escuchar o salir |
| `presentacion-campus@1` | Firmado mesa 09/12 · logos `currentColor` |

El `@1` de pedido **sigue** vigente (Compra puede emitir `@1` y `@2`).

## Propuestos nuevos (cada uno involucra a los 4 equipos)

| Contrato | Emisor | Para qué |
| --- | --- | --- |
| `preferencias-cambiadas@1` | Identidad | Idioma / densidad → todos adaptan UI |
| `lista-pedidos-cambiada@1` | Datos | Eco F-FLU + «N pedidos» |
| `checkout-iniciado@1` | Compra | Antes del pedido confirmado |
| `seleccion-cambiada@1` | Descubrimiento | Ficha abierta → resto |
| `carrito-cambiado@1` | Compra | Estado del carrito → Desc/Datos/Id (propuesto 09/12) |

Mesa **14/12**: firmar o aparcar. No obligan permanencia hasta entonces.

## Historial breve

- `2026-11-23` — `campana` firmada.
- `2026-11-25` — moneda / `@2` propuestos.
- `2026-12-09` — Desc B fuera; moneda/`@2`/carrito/campus **firmados**; 4 contratos nuevos `propuesto`.
- `2026-12-09` — Corrección (`v0.2.15`): carrito vuelve a `propuesto` (nadie lo implementaba); Desc B vuelve (`v0.1.7` cumplía desde 09:51); Compra C `v0.4.9` con `@2`.
- `2026-12-09` — `v0.2.16`: los cinco contratos nuevos (carrito, preferencias, selección, checkout, lista-pedidos) pasan a **firmado**, obligatorios el lunes 14/12 12:00.
- `2026-12-14` — Mesa carrito+moneda: propuestos `anadir-al-carrito@2` y `carrito-cambiado@2` (Opción A). Ver [`PROPUESTA-CARRITO-MONEDA.md`](PROPUESTA-CARRITO-MONEDA.md).
