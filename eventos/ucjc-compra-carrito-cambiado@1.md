# Contrato: `ucjc:compra:carrito-cambiado@1`

## Nombre del evento

```text
ucjc:compra:carrito-cambiado@1
```

Nombre de fichero: `ucjc-compra-carrito-cambiado@1.md`

## Versión

| Campo | Valor |
| --- | --- |
| Versión del contrato del evento | `1` |
| ¿Sustituye a una versión anterior? | no |

## Equipo emisor

**Compra**

## Equipos consumidores

- **Descubrimiento** — marca en catálogo / ficha qué productos ya están en el carrito (badge, estado «añadido»).
- **Datos** — puede mostrar un resumen o aviso de carrito pendiente.
- **Identidad** — puede avisar si hay carrito con sesión cerrada / recién abierta.

## Descripción

Hoy el bus es a medias: Descubrimiento emite `anadir-al-carrito@1` y Compra escucha,
pero **nadie avisa** cuando el carrito cambia de verdad (añadir, quitar, cambiar cantidad,
vaciar tras pedido, cargar la pieza).

Este contrato cierra ese hueco. Compra emite el **estado actual del carrito** cada vez que
cambia y también al cargar la pieza (para quien llegue tarde).

Motivación de aula (peer-eval 30/11, anonimizado): varias hojas pedían mejor feedback de
producto en Compra (el voto de defecto inclinaba a variantes con carrito más legible).
Sin un evento de vuelta, Descubrimiento no puede reflejar el carrito sin acoplarse al DOM
de Compra.

No sustituye a `anadir-al-carrito@1` ni a `pedido-confirmado@1`:
el primero pide meter una línea; este anuncia cómo quedó el carrito; el pedido confirma la compra.

## Campos y tipos (`event.detail`)

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `lineas` | lista de objetos | obligatorio | Líneas actuales del carrito (puede ser `[]`). |
| `totalLineas` | número | obligatorio | Suma de `cantidad` de todas las líneas (≥ 0). |
| `momento` | texto (ISO 8601) | obligatorio | Cuándo se anuncia el estado. |

### Campos de cada elemento de `lineas`

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `productoId` | texto | obligatorio | Mismo id que en `anadir-al-carrito@1`. |
| `nombre` | texto | obligatorio | Nombre para mostrar. |
| `precio` | número | obligatorio | Precio unitario (número; la moneda la da `moneda-cambiada@1` si se firma). |
| `cantidad` | número | obligatorio | Unidades en el carrito (≥ 1). |

## Campos obligatorios y opcionales

- **Obligatorios:** `lineas`, `totalLineas`, `momento`; en cada línea: `productoId`, `nombre`, `precio`, `cantidad`
- **Opcionales:** ninguno en `@1`

## Ejemplo de payload

```json
{
  "lineas": [
    {
      "productoId": "prod-101",
      "nombre": "Camiseta UCJC",
      "precio": 19.99,
      "cantidad": 2
    }
  ],
  "totalLineas": 2,
  "momento": "2026-12-09T16:00:00+01:00"
}
```

Carrito vacío (tras vaciar o tras confirmar pedido, si Compra limpia):

```json
{
  "lineas": [],
  "totalLineas": 0,
  "momento": "2026-12-09T16:05:00+01:00"
}
```

## Decisiones descartadas

| Idea | Motivo del descarte |
| --- | --- |
| Solo un contador `n` sin `lineas` | Descubrimiento no sabría *qué* productos marcar |
| Meter quitar/cambiar en `anadir-al-carrito@2` | Mezcla petición (Desc→Compra) con estado (Compra→todos) |
| Identidad solo opcional en UI | Firmado con consumo opcional de aviso; no bloquea el flujo mínimo |
| Incluir `moneda` aquí | Ya está `moneda-cambiada@1` firmado; no duplicar |

## Conflictos de aula y resolución

| Tema | Posiciones previas | Resolución en este contrato |
| --- | --- | --- |
| Evento inverso Compra→Descubrimiento | Aparcido en hojas Semana 1 (`carrito:envían` / `comprar:añadir`) y dejado fuera de `anadir-al-carrito@1` | Se retoma ahora como **`carrito-cambiado@1`**: estado completo, no un «añadir» inverso |
| ¿Emite Compra tras cada `anadir`? | Implícito en README antiguos | **Sí**: tras cualquier mutación y al cargar |

## Responsables que aprueban

| Equipo | Rol | Nombre del responsable | Fecha | Firma / visto bueno |
| --- | --- | --- | --- | --- |
| Compra A | Emisor | Mesa profesor | 2026-12-09 | Firmado (mesa 09/12) |
| Compra B | Emisor | Mesa profesor | 2026-12-09 | Firmado (mesa 09/12) |
| Compra C | Emisor | Mesa profesor | 2026-12-09 | Firmado (mesa 09/12) |
| Descubrimiento A | Consumidor | Mesa profesor | 2026-12-09 | Firmado (mesa 09/12) |
| Descubrimiento C | Consumidor | Mesa profesor | 2026-12-09 | Firmado (mesa 09/12) |
| Datos A | Consumidor | Mesa profesor | 2026-12-09 | Firmado (mesa 09/12; opcional en UI) |
| Datos B | Consumidor | Mesa profesor | 2026-12-09 | Firmado (mesa 09/12; opcional en UI) |
| Identidad A | Consumidor | Mesa profesor | 2026-12-09 | Firmado (mesa 09/12; opcional: aviso carrito) |
| Identidad B | Consumidor | Mesa profesor | 2026-12-09 | Firmado (mesa 09/12; opcional) |

## Estado del contrato

- [ ] `propuesto`
- [x] `firmado` — mesa del profesor 09/12/2026
- [ ] `deprecado`

## Historial

- `2026-12-09` — Propuesta del profesor (peer-eval 30/11; eco Compra→Desc).
- `2026-12-09` — **`firmado`** en mesa del profesor. Compra debe emitir; Descubrimiento debe poder reaccionar. Shell mínimo `v0.3.15`.
