# Contrato: `ucjc:descubrimiento:moneda-cambiada@1`

## Nombre del evento

```text
ucjc:descubrimiento:moneda-cambiada@1
```

Nombre de fichero: `ucjc-descubrimiento-moneda-cambiada@1.md`

## Versión

| Campo | Valor |
| --- | --- |
| Versión del contrato del evento | `1` |
| ¿Sustituye a una versión anterior? | no |

## Equipo emisor

**Descubrimiento**

## Equipos consumidores

- **Compra**
- **Datos** (A y B) — opcional; útil si muestran importes

Identidad no interviene.

## Descripción

Descubrimiento avisa cuando el catálogo cambia de moneda de visualización
(`EUR`, `USD`, `GBP`, …). También avisa al cargar la pieza con la moneda actual.

Compra puede usarlo para etiquetar el carrito o al confirmar el pedido
(junto con `pedido-confirmado@2` si se firma).

No sustituye a `anadir-al-carrito@1`: el precio de cada línea sigue yendo en
el `detail` de ese evento; este contrato solo dice **en qué moneda** está el
catálogo ahora.

## Campos y tipos (`event.detail`)

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `moneda` | texto | obligatorio | Código ISO corto: `EUR`, `USD`, `GBP` |
| `momento` | texto (ISO 8601) | obligatorio | Cuándo se anuncia el cambio |

## Campos obligatorios y opcionales

- **Obligatorios:** `moneda`, `momento`
- **Opcionales:** ninguno

## Ejemplo de payload

```json
{
  "moneda": "USD",
  "momento": "2026-11-25T10:15:00+01:00"
}
```

## Decisiones descartadas

| Idea | Motivo del descarte |
| --- | --- |
| Meter `moneda` obligatorio en `anadir-al-carrito@1` | Rompe consumidores que ya escuchan `@1` sin ese campo |
| Que Compra adivine la moneda sin evento | Dos piezas no comparten estado; haría falta acoplamiento |

## Responsables que aprueban

| Equipo | Rol | Nombre del responsable | Fecha | Firma / visto bueno |
| --- | --- | --- | --- | --- |
| Descubrimiento A | Emisor | Daniel Molina Viton | 2026-11-29 | Firmado (PR #11) |
| Descubrimiento B | Emisor | — | | Obligado por contrato firmado; falta PR de firma del equipo (antes del 14/12 12:00) · Pages `v0.1.7` emite |
| Descubrimiento C | Emisor | — | | Obligado por contrato firmado; falta PR de firma del equipo (antes del 14/12 12:00) · Pages `v0.3.0` emite |
| Compra A | Consumidor | Adrián Pingarrón / mesa | 2026-12-09 | Firmado (mesa 09/12; Pages `v0.2.2` escucha) |
| Compra B | Consumidor | — | | Obligado por contrato firmado; falta PR de firma del equipo (antes del 14/12 12:00) · Pages `v0.3.2` **no** escucha |
| Compra C | Consumidor | Daniel Molina Viton | 2026-11-29 | Firmado (PR #11) |
| Datos A | Consumidor | Hans Jefferson Arauco Sanchez | 2026-11-29 | Firmado (PR #14) · Pages `v0.3.0` **no** escucha: deuda |
| Datos B | Consumidor | — | | Obligado por contrato firmado; falta PR de firma del equipo (antes del 14/12 12:00) · Pages `v0.6.0` escucha |

## Estado del contrato

- [ ] `propuesto`
- [x] `firmado` — mesa del profesor 09/12/2026
- [ ] `deprecado`

## Historial

- `2026-11-25` — Propuesta del profesor (Black Friday / aula 25/11). En el shell ya hay selectores EUR/USD en Descubrimiento; falta el contrato.
- `2026-11-30` — Firmas parciales Descubrimiento A / Compra C / Datos A (PRs #11/#14). Sigue `propuesto`.
- `2026-12-09` — **`firmado`** en mesa del profesor (cierre del bloque). Quien no cumpla en Pages sale del shell.
