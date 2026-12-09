# Contrato: `ucjc:compra:pedido-confirmado@2`

## Nombre del evento

```text
ucjc:compra:pedido-confirmado@2
```

Nombre de fichero: `ucjc-compra-pedido-confirmado@2.md`

## Versión

| Campo | Valor |
| --- | --- |
| Versión del contrato del evento | `2` |
| ¿Sustituye a una versión anterior? | sí: `ucjc:compra:pedido-confirmado@1` |

## Equipo emisor

**Compra**

## Equipos consumidores

- **Datos** (A y B)

Descubrimiento e Identidad no intervienen.

## Descripción

Como el `@1`, pero el pedido lleva `moneda` y puede llevar `campaña`.

Desde el **09/12** este contrato está **`firmado`**. Compra debe emitir `@2` (puede seguir emitiendo `@1` en paralelo). Datos debe consumir `@2`. Quien no lo cumpla en Pages sale del shell.

## Campos y tipos (`event.detail`)

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `pedidoId` | texto | obligatorio | Lo genera Compra. |
| `usuarioId` | texto | obligatorio | Usuario de la sesión. |
| `creadoEn` | texto (ISO 8601) | obligatorio | Momento de la confirmación. |
| `total` | número | obligatorio | Total en la moneda del pedido. |
| `lineas` | lista | obligatorio | Igual que en el `@1`. |
| `moneda` | texto | obligatorio | `EUR`, `USD` o `GBP`. |
| `campaña` | texto | opcional | p. ej. `black-friday-2026` |

### Elementos de `lineas[]`

Igual que en `@1`: `productoId`, `nombre`, `precio`, `cantidad` (todos obligatorios).

## Campos obligatorios y opcionales

- **Obligatorios:** `pedidoId`, `usuarioId`, `creadoEn`, `total`, `lineas`, `moneda`
- **Opcionales:** `campaña`

## Ejemplo de payload

```json
{
  "pedidoId": "PED-2026-1101",
  "usuarioId": "u-123",
  "creadoEn": "2026-11-27T11:05:00+01:00",
  "moneda": "EUR",
  "campaña": "black-friday-2026",
  "total": 31.98,
  "lineas": [
    {
      "productoId": "prod-101",
      "nombre": "Camiseta UCJC",
      "precio": 15.99,
      "cantidad": 2
    }
  ]
}
```

## Responsables que aprueban

| Equipo | Rol | Nombre del responsable | Fecha | Firma / visto bueno |
| --- | --- | --- | --- | --- |
| Compra A | Emisor | Adrián Pingarrón | 2026-11-23 | OK (PR #6) · release `v0.2.2` emite `@1` y `@2` |
| Compra B | Emisor | — | | Obligado por contrato firmado; falta PR de firma del equipo (antes del 14/12 12:00) · Pages `v0.3.2` **no** emite `@2` |
| Compra C | Emisor | Daniel Molina Viton | 2026-11-29 | Firmado (PR #8) · Pages `v0.4.9` emite `@2` (09/12) |
| Datos A | Consumidor | Hans Jefferson Arauco Sanchez | 2026-11-23 | Firmado |
| Datos B | Consumidor | — | | Obligado por contrato firmado; falta PR de firma del equipo (antes del 14/12 12:00) · Pages `v0.6.0` escucha |

## Estado del contrato

- [ ] `propuesto`
- [x] `firmado` — mesa del profesor 09/12/2026
- [ ] `deprecado`

## Historial

- `2026-11-23` — Propuesta del profesor (Black Friday).
- `2026-11-30` — Firmas parciales (PRs #4/#6/#8).
- `2026-12-09` — Compra A `v0.2.2` emite `@1`+`@2`. Contrato **`firmado`** en mesa del profesor.
- `2026-12-09` — Compra C `v0.4.9` emite `@2` (sustituye al `@1`). Las filas sin responsable no las firma el profesor: firma cada equipo por PR.
