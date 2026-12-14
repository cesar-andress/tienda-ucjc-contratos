# Contrato: `ucjc:datos:lista-pedidos-cambiada@2`

## Nombre del evento

```text
ucjc:datos:lista-pedidos-cambiada@2
```

Nombre de fichero: `ucjc-datos-lista-pedidos-cambiada@2.md`

## Versión

| Campo | Valor |
| --- | --- |
| Versión del contrato del evento | `2` |
| ¿Sustituye a una versión anterior? | sí: `ucjc:datos:lista-pedidos-cambiada@1` (el `@1` sigue válido hasta deprecación) |

## Equipo emisor

**Datos**

## Equipos consumidores

- **Identidad** — contador / aviso de pedidos
- **Descubrimiento** — «vuelve a comprar» si hay `ultimoPedidoId`
- **Compra** — eco tras confirmar; no asume que la lista solo crece

## Descripción

Como el `@1`, con dos campos nuevos que obligan a pensar el **cuándo** y el **por qué** se anuncia la lista:

1. `causa` — por qué se emite ahora (no vale «porque sí»).
2. `revision` — contador entero **estrictamente creciente** por `usuarioId` (y una serie aparte para `usuarioId: null` tras logout).

Sin `causa`/`revision`, Compra e Identidad no saben si un anuncio es un pedido nuevo, un logout o un eco atrasado.

Motivación (14/12): Datos A `0.4.0` aún no emite ni el `@1`. El `@2` no es un atajo: quien quiera volver al shell debe emitir al menos `@1`; el `@2` es la barra alta hasta el 16/12.

## Campos y tipos (`event.detail`)

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `usuarioId` | texto o `null` | obligatorio | Como en `@1` |
| `totalPedidos` | número | obligatorio | Pedidos visibles (≥ 0) |
| `ultimoPedidoId` | texto o `null` | obligatorio | Como en `@1` |
| `momento` | texto (ISO 8601) | obligatorio | Cuándo se anuncia |
| `causa` | texto | obligatorio | Uno de: `carga` · `pedido` · `logout` · `login` |
| `revision` | número entero | obligatorio | ≥ 1; cada emisión para esa clave de usuario suma al menos 1 |

## Ejemplo

Tras confirmar un pedido:

```json
{
  "usuarioId": "u-123",
  "totalPedidos": 2,
  "ultimoPedidoId": "PED-2026-1214",
  "momento": "2026-12-14T16:00:00+01:00",
  "causa": "pedido",
  "revision": 4
}
```

Tras logout:

```json
{
  "usuarioId": null,
  "totalPedidos": 0,
  "ultimoPedidoId": null,
  "momento": "2026-12-14T16:01:00+01:00",
  "causa": "logout",
  "revision": 1
}
```

## Reglas (si se firma)

1. Tras `pedido-confirmado@1`/`@2` con sesión: emitir con `causa: "pedido"` y `revision` mayor que la anterior de ese `usuarioId`.
2. Tras logout (`sesion-cambiada` sin usuario): emitir lista vacía con `causa: "logout"`.
3. Tras login: emitir la lista del usuario con `causa: "login"` (los pedidos no «desaparecen» del almacén solo porque el panel estuviera vacío).
4. Al cargar la pieza con sesión ya abierta: `causa: "carga"`.
5. Consumidores: si llega una `revision` **menor o igual** que la última vista para esa clave, **ignorar** el evento (eco viejo).

## Decisiones descartadas

| Idea | Motivo |
| --- | --- |
| Mandar el array completo de pedidos | Ruido; el detalle ya vino en `pedido-confirmado` |
| Solo boolean `vacia` | No distingue logout de «aún no hay pedidos» tras login |

## Responsables que aprueban

| Equipo | Rol | Nombre | Fecha | Firma |
| --- | --- | --- | --- | --- |
| Datos A | Emisor | Hans Jefferson Arauco Sanchez | 2026-12-14 | Firmado (impuesto por el profesor) |
| Datos B | Emisor | Juan Pedro Faba Prados | 2026-12-14 | Firmado (impuesto por el profesor) |
| Identidad A | Consumidor | Sebastián Blanco | 2026-12-14 | Firmado (impuesto por el profesor) |
| Identidad B | Consumidor | Juan Pedro Faba Prados | 2026-12-14 | Firmado (impuesto por el profesor) |
| Descubrimiento A | Consumidor | Daniel Molina Viton | 2026-12-14 | Firmado (impuesto por el profesor) |
| Descubrimiento B | Consumidor | Adrián Pingarrón | 2026-12-14 | Firmado (impuesto por el profesor) |
| Descubrimiento C | Consumidor | Juan Pedro Faba Prados | 2026-12-14 | Firmado (impuesto por el profesor) |
| Compra A | Consumidor | Adrián Pingarrón | 2026-12-14 | Firmado (impuesto por el profesor) |
| Compra B | Consumidor | Sebastián Blanco | 2026-12-14 | Firmado (impuesto por el profesor) |
| Compra C | Consumidor | Daniel Molina Viton | 2026-12-14 | Firmado (impuesto por el profesor) |

## Estado del contrato

- [ ] `propuesto`
- [x] `firmado` — 14/12/2026 · **obligatorio en Pages el miércoles 16/12**
- [ ] `deprecado`

## Historial

- `2026-12-14` — Propuesta del profesor (hueco Datos A + F-FLU medible con `causa`/`revision`).
- `2026-12-14` — **Firmado** (impuesto): deadline Pages **16/12**.
