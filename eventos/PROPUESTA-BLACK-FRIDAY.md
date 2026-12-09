# Black Friday / moneda / `@2` / carrito — estado tras el corte 09/12

Documento vivo de la mesa. Corte shell actual: **`v0.3.15`**. Contratos: **`v0.2.12`**.

`campana-cambiada@1` está **`firmado`**.  
Siguen **`propuesto`**: `pedido-confirmado@2`, `moneda-cambiada@1` y **`carrito-cambiado@1`** (nuevo).  
`presentacion-campus@1` sigue **`propuesto`** (faltan Identidad B, Descubrimiento C, Datos B; Desc B fuera del shell).

El flujo mínimo (`@1`) **no se borra**.

## Quién toca qué (papel)

| Equipo | Campaña (firmado) | Pedido `@2` | Moneda | Carrito cambiado |
| --- | --- | --- | --- | --- |
| Identidad | No | No | No | No |
| Descubrimiento | Emite | No | Emite | Escucha |
| Compra | Escucha | Emite `@2` | Escucha | **Emite** |
| Datos A / B | Escuchan | Escuchan `@2` | Opcional | Opcional |

## Realidad en Pages (09/12 · sin Desc B)

| Variante | `campana` | `moneda` | pedido `@1` | pedido `@2` | `carrito-cambiado` | campus |
| --- | --- | --- | --- | --- | --- | --- |
| Desc A `0.2.21` | emite | emite | — | — | — | sí |
| Desc C `0.3.0` | emite | emite | — | — | — | sí |
| Compra A `0.2.2` | escucha | escucha | emite | emite | **aún no** | sí |
| Compra B `0.3.2` | escucha | **no** | emite | **no** | **aún no** | sí |
| Compra C `0.4.7` | escucha | escucha | emite | **no** | **aún no** | sí |
| Datos A `0.3.0` | escucha | **no** | escucha | escucha | — | sí |
| Datos B `0.6.0` | escucha | escucha | escucha | escucha | — | sí |

## 1 — `campana-cambiada@1` · **firmado**

Ya no es decisión. Quien no lo note en UI tiene deuda de producto, no de contrato.

## 2 — `pedido-confirmado@2` · **propuesto**

[`ucjc-compra-pedido-confirmado@2.md`](ucjc-compra-pedido-confirmado@2.md)

| Opción | Esfuerzo | Qué pasa |
| --- | --- | --- |
| Firmar el `@2` | Alto | Emisor limpio en Pages (Compra A ya emite; Compra C debe publicar `@2` o retirar firma) |
| Aparcar | Ninguno | Seguimos con `@1` |

## 3 — `moneda-cambiada@1` · **propuesto**

[`ucjc-descubrimiento-moneda-cambiada@1.md`](ucjc-descubrimiento-moneda-cambiada@1.md)

| Opción | Esfuerzo | Qué pasa |
| --- | --- | --- |
| Firmar con emisores A/C | Medio | Oficiales Desc A y C |
| Aparcar | Ninguno | Cada pieza con moneda local |

## 4 — `carrito-cambiado@1` · **propuesto** (nuevo 09/12)

[`ucjc-compra-carrito-cambiado@1.md`](ucjc-compra-carrito-cambiado@1.md)

Cierra el bus a medias: Compra anuncia el estado del carrito; Descubrimiento puede marcar «ya en carrito».

| Opción | Esfuerzo | Qué pasa |
| --- | --- | --- |
| Firmar tras demo 14/12 | Medio–alto | Compra emite; al menos un Descubrimiento escucha y pinta badge |
| Aparcar | Ninguno | Seguimos con solo `anadir-al-carrito@1` (petición sin eco) |

**No** es obligatorio para permanecer en el shell. Sí aporta complejidad medible en la usabilidad del 14/12.

## 5 — Calendario de decisión

| Fecha | Qué decidir / entregar |
| --- | --- |
| **09/12** | Presentar `carrito-cambiado@1`; mesa corta moneda/`@2`; encargo campus |
| **14/12 12:00** | Deadline firmas campus (Id B / Desc C / Datos B) |
| **14/12 aula** | Usabilidad; demo opcional de carrito con eco |
| **16/12** | Portfolio: lo firmado cuenta; lo propuesto se declara aparcado o pendiente |

## Historial

- `2026-11-23` — A y B en `propuesto`; Identidad fuera; A simplificada.
- `2026-11-23` — `campana-cambiada@1` → **`firmado`** (PR #1 · Daniel Molina / Descubrimiento).
- `2026-11-25` — Mesa: añadir `moneda-cambiada@1`; aviso PR #3.
- `2026-11-30` — Defensa / firmas parciales; shell `v0.3.13`.
- `2026-12-09` — Shell `v0.3.15`; Desc B fuera; radiografía Pages; `carrito-cambiado@1` propuesto (v0.2.12).
