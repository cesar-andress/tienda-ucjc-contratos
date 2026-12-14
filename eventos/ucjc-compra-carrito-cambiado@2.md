# Contrato: `ucjc:compra:carrito-cambiado@2`

## Nombre del evento

```text
ucjc:compra:carrito-cambiado@2
```

Nombre de fichero: `ucjc-compra-carrito-cambiado@2.md`

## Versión

| Campo | Valor |
| --- | --- |
| Versión del contrato del evento | `2` |
| ¿Sustituye a una versión anterior? | sí: `ucjc:compra:carrito-cambiado@1` (el `@1` sigue válido hasta deprecación) |

## Equipo emisor

**Compra**

## Equipos consumidores

- **Descubrimiento** — badges / «ya en carrito».
- **Datos** — resumen de carrito pendiente (importes con moneda explícita).
- **Identidad** — aviso si hay carrito con sesión cerrada / abierta.

## Descripción

Como el `@1`, con **`moneda`** en el payload y **reglas de agregación** obligatorias (mesa 14/12).

Norma Opción A (canónica propuesta):

1. El carrito es **mono-moneda**: todos los `precio` de `lineas[]` están en `moneda`.
2. Agregación: **una línea por `productoId`**. Mismo SKU → se suma `cantidad` (no una fila por cada apply).
3. Ante `moneda-cambiada@1`, Compra **reexpresa** precios y **vuelve a emitir** este evento (no conserva líneas en monedas viejas).
4. `totalLineas` = suma de `cantidad`; el total monetario lo deducen los consumidores de las líneas o de `checkout-iniciado@1` / `pedido-confirmado@2`.

No sustituye a `anadir-al-carrito@1`/`@2` ni a `pedido-confirmado@2`.

## Campos y tipos (`event.detail`)

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `lineas` | lista de objetos | obligatorio | Líneas actuales (puede ser `[]`). |
| `totalLineas` | número | obligatorio | Suma de `cantidad` (≥ 0). |
| `moneda` | texto | obligatorio | `EUR` / `USD` / `GBP` — moneda de todos los precios del carrito. |
| `momento` | texto (ISO 8601) | obligatorio | Cuándo se anuncia el estado. |

### Campos de cada elemento de `lineas`

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `productoId` | texto | obligatorio | Id de catálogo. |
| `nombre` | texto | obligatorio | Nombre para mostrar. |
| `precio` | número | obligatorio | Precio unitario **en `moneda`**. |
| `cantidad` | número | obligatorio | Unidades (≥ 1). |

## Campos obligatorios y opcionales

- **Obligatorios:** `lineas`, `totalLineas`, `moneda`, `momento`; en cada línea: `productoId`, `nombre`, `precio`, `cantidad`
- **Opcionales:** ninguno en `@2`

## Ejemplo de payload

Tras añadir la camiseta dos veces (en € y en $, misma pieza) y tener el catálogo en USD:

```json
{
  "lineas": [
    {
      "productoId": "prod-101",
      "nombre": "Camiseta UCJC",
      "precio": 21.99,
      "cantidad": 2
    }
  ],
  "totalLineas": 2,
  "moneda": "USD",
  "momento": "2026-12-14T13:00:00+01:00"
}
```

Carrito vacío:

```json
{
  "lineas": [],
  "totalLineas": 0,
  "moneda": "EUR",
  "momento": "2026-12-14T13:05:00+01:00"
}
```

## Escenario camiseta (obligatorio cumplir si se firma)

| Paso | Resultado en `lineas` |
| --- | --- |
| Add 10 € | 1 línea · qty 1 · `moneda` EUR |
| Moneda → USD + add otra vez | 1 línea · qty 2 · precios en USD |
| Moneda → EUR + add otra vez | 1 línea · qty 3 · precios en EUR |

**Prohibido** tras esos pasos: 2 líneas (EUR+USD) o 3 líneas qty 1.

## Decisiones descartadas

| Idea | Motivo |
| --- | --- |
| Líneas por `(productoId, moneda)` | Mezcla monedas; choca con un solo `pedido-confirmado@2` |
| Una línea por cada apply | Ruido; el `@1` ya permitía `cantidad` |
| Dejar `moneda` solo en `moneda-cambiada@1` | Datos/Desc que llegan tarde no saben en qué moneda están los números del carrito |

## Responsables que aprueban

| Equipo | Rol | Nombre del responsable | Fecha | Firma / visto bueno |
| --- | --- | --- | --- | --- |
| Compra A | Emisor | — | — | Pendiente mesa |
| Compra B | Emisor | — | — | Pendiente mesa |
| Compra C | Emisor | — | — | Pendiente mesa |
| Descubrimiento A | Consumidor | — | — | Pendiente mesa |
| Descubrimiento B | Consumidor | — | — | Pendiente mesa |
| Descubrimiento C | Consumidor | — | — | Pendiente mesa |
| Datos A | Consumidor | — | — | Pendiente mesa |
| Datos B | Consumidor | — | — | Pendiente mesa |
| Identidad A | Consumidor | — | — | Pendiente mesa |
| Identidad B | Consumidor | — | — | Pendiente mesa |

## Estado del contrato

- [x] `propuesto` — mesa 14/12/2026
- [ ] `firmado`
- [ ] `deprecado`

## Historial

- `2026-12-14` — Propuesta del profesor (Opción A mono-moneda + campo `moneda`).
