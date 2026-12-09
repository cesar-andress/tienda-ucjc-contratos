# Black Friday / moneda / `@2` — estado tras el corte 09/12

Documento vivo de la mesa. Corte shell actual: **`v0.3.14`**. Contratos: **`v0.2.10`**.

`campana-cambiada@1` está **`firmado`**.  
Siguen **`propuesto`**: `pedido-confirmado@2` y `moneda-cambiada@1`.  
`presentacion-campus@1` sigue **`propuesto`** (faltan Identidad B, Descubrimiento C, Datos B).

El flujo mínimo (`@1`) **no se borra**.

## Quién toca qué (papel)

| Equipo | Campaña (firmado) | Pedido `@2` | Moneda |
| --- | --- | --- | --- |
| Identidad | No | No | No |
| Descubrimiento | Emite | No | Emite |
| Compra | Escucha | Emite `@2` | Escucha |
| Datos A / B | Escuchan | Escuchan `@2` | Opcional |

## Realidad en Pages (09/12)

| Variante | `campana` | `moneda` | pedido `@1` | pedido `@2` | campus tokens |
| --- | --- | --- | --- | --- | --- |
| Desc A `0.2.21` | emite | emite | — | — | sí |
| Desc B `0.1.5` | emite | **no** | — | — | **no** |
| Desc C `0.3.0` | emite | emite | — | — | sí |
| Compra A `0.2.2` | escucha | escucha | emite | emite | sí |
| Compra B `0.3.2` | escucha | **no** | emite | **no** | sí |
| Compra C `0.4.7` | escucha | escucha | emite | **no** (papel decía sí) | sí |
| Datos A `0.3.0` | escucha | **no** | escucha | escucha | sí |
| Datos B `0.6.0` | escucha | escucha | escucha | escucha | sí |

## 1 — `campana-cambiada@1` · **firmado**

Ya no es decisión. Quien no lo note en UI tiene deuda de producto, no de contrato.

## 2 — `pedido-confirmado@2` · **propuesto**

[`ucjc-compra-pedido-confirmado@2.md`](ucjc-compra-pedido-confirmado@2.md)

| Opción | Esfuerzo | Qué pasa |
| --- | --- | --- |
| Firmar el `@2` | Alto | Hace falta emisor limpio en Pages (Compra A ya emite; Compra C debe publicar release con `@2` o retirar firma) + consumidor Datos B en papel |
| Aparcar | Ninguno | Seguimos con `@1`. Compra A puede seguir emitiendo `@2` en paralelo sin contrato firmado |

**Ojo PR #3 (Adrián):** no mergear. Quiere `@2` (bien) pero depreca `sesion-cambiada@1` en el README (mal).

## 3 — `moneda-cambiada@1` · **propuesto**

[`ucjc-descubrimiento-moneda-cambiada@1.md`](ucjc-descubrimiento-moneda-cambiada@1.md)

| Opción | Esfuerzo | Qué pasa |
| --- | --- | --- |
| Firmar con emisores A/C | Medio | Declara oficiales Desc A y C; Desc B fuera hasta release |
| Esperar a Desc B | Alto | Desc B debe emitir de verdad |
| Aparcar | Ninguno | Cada pieza con moneda local; el pedido puede mentir |

## 4 — Calendario de decisión (cierre del bloque)

| Fecha | Qué decidir / entregar |
| --- | --- | --- |
| **09/12** | Mesa corta: firmar o aparcar `moneda` / `@2`; encargo a rezagados de firma campus |
| **14/12 12:00** | Deadline alumnos (§6.2 de `estado-y-planificacion.md`) |
| **14/12 aula** | Usabilidad sobre la tienda; revisar si hay tags nuevos que enchufar |
| **16/12** | Portfolio: lo firmado cuenta; lo propuesto se declara aparcado o pendiente |

## Historial

- `2026-11-23` — A y B en `propuesto`; Identidad fuera; A simplificada.
- `2026-11-23` — `campana-cambiada@1` → **`firmado`** (PR #1 · Daniel Molina / Descubrimiento).
- `2026-11-25` — Mesa: añadir `moneda-cambiada@1`; aviso PR #3.
- `2026-11-30` — Defensa / firmas parciales; shell `v0.3.13`.
- `2026-12-09` — Shell `v0.3.14`; radiografía Pages; Compra C sin `@2` en remote; Desc B sin campus; planificación cierre 14–16/12.
