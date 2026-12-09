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
- **Datos** (opcional) — si muestra un resumen o aviso de carrito pendiente.
- **Identidad** — no interviene.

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
| Obligar a Identidad | El carrito no depende de la sesión en el flujo mínimo actual |
| Incluir `moneda` aquí | Ya hay propuesta `moneda-cambiada@1`; no duplicar |

## Conflictos de aula y resolución

| Tema | Posiciones previas | Resolución en este contrato |
| --- | --- | --- |
| Evento inverso Compra→Descubrimiento | Aparcido en hojas Semana 1 (`carrito:envían` / `comprar:añadir`) y dejado fuera de `anadir-al-carrito@1` | Se retoma ahora como **`carrito-cambiado@1`**: estado completo, no un «añadir» inverso |
| ¿Emite Compra tras cada `anadir`? | Implícito en README antiguos | **Sí**: tras cualquier mutación y al cargar |

## Responsables que aprueban

| Equipo | Rol | Nombre del responsable | Fecha | Firma / visto bueno |
| --- | --- | --- | --- | --- |
| Compra A | Emisor | | | |
| Compra B | Emisor | | | |
| Compra C | Emisor | | | |
| Descubrimiento A | Consumidor | | | |
| Descubrimiento C | Consumidor | | | |
| Datos A | Consumidor (opc.) | | | |
| Datos B | Consumidor (opc.) | | | |

## Estado del contrato

- [x] `propuesto` — borrador del profesor (09/12); mesa 14/12: firmar o aparcar
- [ ] `firmado`
- [ ] `deprecado`

## Historial

- `2026-12-09` — Propuesta del profesor a partir del hueco documentado en `anadir-al-carrito@1` y del peer-eval 30/11 (mejor feedback de carrito / producto). Shell mínimo de referencia `v0.3.15`. No obligatorio para permanencia en el shell.
