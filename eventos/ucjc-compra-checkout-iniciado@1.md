# Contrato: `ucjc:compra:checkout-iniciado@1`

## Nombre del evento

```text
ucjc:compra:checkout-iniciado@1
```

Nombre de fichero: `ucjc-compra-checkout-iniciado@1.md`

## Versión

| Campo | Valor |
| --- | --- |
| Versión del contrato del evento | `1` |
| ¿Sustituye a una versión anterior? | no |

## Equipo emisor

**Compra**

## Equipos consumidores

- **Identidad** — si `autenticado` es falso en su estado, debe ofrecer login (no bloquea el bus; guía UX).
- **Descubrimiento** — puede marcar stock «en checkout» / desactivar añadir duplicado agresivo.
- **Datos** — puede preparar la vista «Mis pedidos» (skeleton / foco).

Los **cuatro** equipos intervienen.

## Descripción

Compra avisa **antes** de confirmar el pedido: el usuario ha entrado en checkout
con un carrito no vacío. No sustituye a `pedido-confirmado@1`/`@2` (eso es el final).
Sirve para coordinar UX entre piezas en la prueba de usabilidad.

## Campos y tipos (`event.detail`)

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `totalLineas` | número | obligatorio | Unidades en el carrito al iniciar checkout (≥ 1) |
| `totalImporte` | número | obligatorio | Suma de precios × cantidades |
| `moneda` | texto | obligatorio | `EUR` / `USD` / `GBP` (alineado a `moneda-cambiada@1`) |
| `momento` | texto (ISO 8601) | obligatorio | Cuándo se inicia |

## Campos obligatorios y opcionales

- **Obligatorios:** `totalLineas`, `totalImporte`, `moneda`, `momento`
- **Opcionales:** ninguno

## Ejemplo de payload

```json
{
  "totalLineas": 2,
  "totalImporte": 39.98,
  "moneda": "EUR",
  "momento": "2026-12-09T16:30:00+01:00"
}
```

## Decisiones descartadas

| Idea | Motivo |
| --- | --- |
| Incluir `usuarioId` obligatorio | Puede iniciarse checkout y luego pedir login; Identidad ya emite sesión |
| Fusionar con `pedido-confirmado` | Momentos distintos (inicio ≠ confirmación) |

## Responsables que aprueban

| Equipo | Rol | Nombre del responsable | Fecha | Firma / visto bueno |
| --- | --- | --- | --- | --- |
| Compra A | Emisor | Adrián Pingarrón | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Compra B | Emisor | Sebastián Blanco | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Compra C | Emisor | Daniel Molina Viton | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Identidad A | Consumidor | Sebastián Blanco | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Identidad B | Consumidor | Juan Pedro Faba Prados | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Descubrimiento A | Consumidor | Daniel Molina Viton | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Descubrimiento B | Consumidor | Adrián Pingarrón | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Descubrimiento C | Consumidor | Juan Pedro Faba Prados | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Datos A | Consumidor | Hans Jefferson Arauco Sanchez | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Datos B | Consumidor | Juan Pedro Faba Prados | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |


## Estado del contrato

- [ ] `propuesto`
- [x] `firmado` — 09/12/2026 · obligatorio en Pages desde el **lunes 14/12 a las 12:00**
- [ ] `deprecado`


## Historial

- `2026-12-09` — Propuesta del profesor. Involucra a los cuatro equipos; puente hacia el pedido confirmado.
- `2026-12-09` — Todos los grupos como firmantes anotados (v0.2.15).
- `2026-12-09` — **`firmado`** (v0.2.16): obligatorio para todas las variantes en su versión publicada antes del lunes 14/12 12:00. Escuchar = reaccionar de forma visible.
- `2026-12-14` — Firmas impostas por el profesor donde faltaba PR de mesa; todas las variantes firmantes por defecto. Shell corte `v0.3.17`.
