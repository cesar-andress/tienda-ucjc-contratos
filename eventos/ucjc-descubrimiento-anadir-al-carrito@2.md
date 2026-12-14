# Contrato: `ucjc:descubrimiento:anadir-al-carrito@2`

## Nombre del evento

```text
ucjc:descubrimiento:anadir-al-carrito@2
```

Nombre de fichero: `ucjc-descubrimiento-anadir-al-carrito@2.md`

## Versión

| Campo | Valor |
| --- | --- |
| Versión del contrato del evento | `2` |
| ¿Sustituye a una versión anterior? | sí: `ucjc:descubrimiento:anadir-al-carrito@1` (el `@1` sigue válido hasta deprecación) |

## Equipo emisor

**Descubrimiento**

## Equipos consumidores

- **Compra** (añade / agrega la línea al carrito)

## Descripción

Como el `@1`, pero el `detail` lleva **`moneda`** para que el precio unitario no sea ambiguo cuando el catálogo no está en EUR.

Motivación (mesa 14/12): tras cambiar moneda y volver a añadir el mismo SKU, algunas variantes de Compra abren líneas mezcladas. Ver [`PROPUESTA-CARRITO-MONEDA.md`](PROPUESTA-CARRITO-MONEDA.md).

Regla de interpretación (Opción A):

1. `precio` es el importe unitario **en la moneda del campo `moneda`**.
2. Compra agrega por **`productoId`** (misma línea → suma `cantidad`).
3. Si la moneda del catálogo cambia después, Compra **reexpresa** el carrito (no crea una línea nueva por moneda).

Quien aún emita solo `@1` debe seguir mandando `precio` en **euros** (texto del `@1`).

## Campos y tipos (`event.detail`)

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `productoId` | texto | obligatorio | Identificador del producto en el catálogo. |
| `nombre` | texto | obligatorio | Nombre para mostrar en el carrito. |
| `precio` | número | obligatorio | Precio unitario **en `moneda`** (sin símbolo). |
| `cantidad` | número | obligatorio | Unidades que se añaden (≥ 1). |
| `moneda` | texto | obligatorio | `EUR`, `USD` o `GBP` (misma convención que `moneda-cambiada@1`). |

## Campos obligatorios y opcionales

- **Obligatorios:** `productoId`, `nombre`, `precio`, `cantidad`, `moneda`
- **Opcionales:** ninguno en `@2`

## Ejemplo de payload

```json
{
  "productoId": "prod-101",
  "nombre": "Camiseta UCJC",
  "precio": 21.99,
  "cantidad": 1,
  "moneda": "USD"
}
```

## Decisiones descartadas

| Idea | Motivo |
| --- | --- |
| Meter `moneda` obligatorio en `@1` | Rompe consumidores ya firmados |
| Precio siempre en EUR + `moneda` solo cosmética | Obliga a Compra a ignorar el número visto en catálogo; peor para demos |

## Responsables que aprueban

| Equipo | Rol | Nombre del responsable | Fecha | Firma / visto bueno |
| --- | --- | --- | --- | --- |
| Descubrimiento A | Emisor | Daniel Molina Viton | 2026-12-14 | Firmado (impuesto por el profesor) |
| Descubrimiento B | Emisor | Adrián Pingarrón | 2026-12-14 | Firmado (impuesto por el profesor) |
| Descubrimiento C | Emisor | Juan Pedro Faba Prados | 2026-12-14 | Firmado (impuesto por el profesor) |
| Compra A | Consumidor | Adrián Pingarrón | 2026-12-14 | Firmado (impuesto por el profesor) |
| Compra B | Consumidor | Sebastián Blanco | 2026-12-14 | Firmado (impuesto por el profesor) |
| Compra C | Consumidor | Daniel Molina Viton | 2026-12-14 | Firmado (impuesto por el profesor) |

## Estado del contrato

- [ ] `propuesto`
- [x] `firmado` — 14/12/2026 · **obligatorio en Pages el miércoles 16/12** (esbozo / portfolio)
- [ ] `deprecado`

## Historial

- `2026-12-14` — Propuesta del profesor (ambigüedad carrito + moneda; escenario camiseta).
- `2026-12-14` — **Firmado** (impuesto): deadline Pages **16/12**.
