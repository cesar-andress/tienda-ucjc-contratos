# Contrato: `ucjc:datos:lista-pedidos-cambiada@1`

## Nombre del evento

```text
ucjc:datos:lista-pedidos-cambiada@1
```

Nombre de fichero: `ucjc-datos-lista-pedidos-cambiada@1.md`

## Versión

| Campo | Valor |
| --- | --- |
| Versión del contrato del evento | `1` |
| ¿Sustituye a una versión anterior? | no |

## Equipo emisor

**Datos**

## Equipos consumidores

- **Identidad** — puede mostrar «N pedidos» junto al perfil / logout.
- **Descubrimiento** — opcional: bloque «vuelve a comprar» con `ultimoPedidoId`.
- **Compra** — confirma que el pedido recién emitido ya está en la lista (eco de `@2`).

Los **cuatro** equipos intervienen.

## Descripción

Datos anuncia cómo quedó «Mis pedidos» tras sincronizar: login, logout, recepción
de `pedido-confirmado@1`/`@2`, o refresco. Hace medible el hallazgo peer-eval F-FLU
(la lista debe vaciarse al logout: `usuarioId` null y `totalPedidos` 0).

## Campos y tipos (`event.detail`)

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `usuarioId` | texto o `null` | obligatorio | Usuario de la lista; `null` si no hay sesión / lista vacía por logout |
| `totalPedidos` | número | obligatorio | Cantidad de pedidos visibles (≥ 0) |
| `ultimoPedidoId` | texto o `null` | obligatorio | Id del más reciente, o `null` si no hay |
| `momento` | texto (ISO 8601) | obligatorio | Cuándo se anuncia |

## Campos obligatorios y opcionales

- **Obligatorios:** `usuarioId`, `totalPedidos`, `ultimoPedidoId`, `momento`
- **Opcionales:** ninguno

## Ejemplo de payload

Tras un pedido:

```json
{
  "usuarioId": "u-123",
  "totalPedidos": 3,
  "ultimoPedidoId": "PED-2026-1101",
  "momento": "2026-12-09T16:25:00+01:00"
}
```

Tras logout (F-FLU OK):

```json
{
  "usuarioId": null,
  "totalPedidos": 0,
  "ultimoPedidoId": null,
  "momento": "2026-12-09T16:26:00+01:00"
}
```

## Decisiones descartadas

| Idea | Motivo |
| --- | --- |
| Reenviar todas las líneas del pedido | Ruido; Compra ya emitió el detalle en `@1`/`@2` |
| Solo un booleano `vacia` | No basta para eco Compra↔Datos |

## Responsables que aprueban

| Equipo | Rol | Nombre del responsable | Fecha | Firma / visto bueno |
| --- | --- | --- | --- | --- |
| Datos A | Emisor | Hans Jefferson Arauco Sanchez | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Datos B | Emisor | Juan Pedro Faba Prados | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Identidad A | Consumidor | Sebastián Blanco | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Identidad B | Consumidor | Juan Pedro Faba Prados | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Descubrimiento A | Consumidor | Daniel Molina Viton | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Descubrimiento B | Consumidor | Adrián Pingarrón | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Descubrimiento C | Consumidor | Juan Pedro Faba Prados | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Compra A | Consumidor | Adrián Pingarrón | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Compra B | Consumidor | Sebastián Blanco | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Compra C | Consumidor | Daniel Molina Viton | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |


## Estado del contrato

- [ ] `propuesto`
- [x] `firmado` — 09/12/2026 · obligatorio en Pages desde el **lunes 14/12 a las 12:00**
- [ ] `deprecado`


## Historial

- `2026-12-09` — Propuesta del profesor (peer-eval F-FLU + eco punta a punta). Involucra a los cuatro equipos.
- `2026-12-09` — Todos los grupos como firmantes anotados (v0.2.15).
- `2026-12-09` — **`firmado`** (v0.2.16): obligatorio para todas las variantes en su versión publicada antes del lunes 14/12 12:00. Escuchar = reaccionar de forma visible.
- `2026-12-14` — Firmas impostas por el profesor donde faltaba PR de mesa; todas las variantes firmantes por defecto. Shell corte `v0.3.17`.
