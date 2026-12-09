# tienda-ucjc-contratos

Repositorio central de **contratos** de la práctica **Tienda UCJC** (Desarrollo de Front-End, UCJC, curso 2026/2027): eventos del bus y presentación (CSS/JS) del shell.

**Repositorio (público):** https://github.com/cesar-andress/tienda-ucjc-contratos  
**Shell en vivo:** https://cesar-andress.github.io/tienda-ucjc-shell/

## Situación actual (09/12/2026) · tag `v0.2.12`

| Hecho | Estado |
| --- | --- |
| Tag / release | **`v0.2.12`** — `carrito-cambiado@1` propuesto + logos `currentColor` · shell mínimo `v0.3.15` |
| Este repositorio | **Público** (escritura solo el profesor) |
| Firmados | Flujo mínimo `@1` + [`campana-cambiada@1`](eventos/ucjc-descubrimiento-campana-cambiada@1.md) |
| Propuestos (eventos) | [`pedido-confirmado@2`](eventos/ucjc-compra-pedido-confirmado@2.md) · [`moneda-cambiada@1`](eventos/ucjc-descubrimiento-moneda-cambiada@1.md) · **[`carrito-cambiado@1`](eventos/ucjc-compra-carrito-cambiado@1.md)** (nuevo) |
| Propuesto (presentación) | [`presentacion-campus@1`](presentacion/ucjc-presentacion-campus@1.md) |
| **Práctica final** | [`eventos/PRACTICA-FINAL.md`](eventos/PRACTICA-FINAL.md) |
| Shell | Tag **`v0.3.15`** · Descubrimiento B **fuera** |
| Aviso 14/12 12:00 | Sin PR campus: Identidad B, Descubrimiento C, Datos B → fuera |

### Los tres mensajes del flujo mínimo (nombres canónicos)

```text
ucjc:identidad:sesion-cambiada@1
ucjc:descubrimiento:anadir-al-carrito@1
ucjc:compra:pedido-confirmado@1
```

| Evento | Fichero | Estado |
| --- | --- | --- |
| `sesion-cambiada@1` | [`eventos/ucjc-identidad-sesion-cambiada@1.md`](eventos/ucjc-identidad-sesion-cambiada@1.md) | `firmado` |
| `anadir-al-carrito@1` | [`eventos/ucjc-descubrimiento-anadir-al-carrito@1.md`](eventos/ucjc-descubrimiento-anadir-al-carrito@1.md) | `firmado` |
| `pedido-confirmado@1` | [`eventos/ucjc-compra-pedido-confirmado@1.md`](eventos/ucjc-compra-pedido-confirmado@1.md) | `firmado` |
| `campana-cambiada@1` | [`eventos/ucjc-descubrimiento-campana-cambiada@1.md`](eventos/ucjc-descubrimiento-campana-cambiada@1.md) | `firmado` |
| `pedido-confirmado@2` | [`eventos/ucjc-compra-pedido-confirmado@2.md`](eventos/ucjc-compra-pedido-confirmado@2.md) | `propuesto` |
| `moneda-cambiada@1` | [`eventos/ucjc-descubrimiento-moneda-cambiada@1.md`](eventos/ucjc-descubrimiento-moneda-cambiada@1.md) | `propuesto` |
| `carrito-cambiado@1` | [`eventos/ucjc-compra-carrito-cambiado@1.md`](eventos/ucjc-compra-carrito-cambiado@1.md) | `propuesto` (nuevo 09/12) |
| `presentacion-campus@1` | [`presentacion/ucjc-presentacion-campus@1.md`](presentacion/ucjc-presentacion-campus@1.md) | `propuesto` |

El `@1` / `@2` es la versión del **contrato del evento**. No es lo mismo que el tag de la pieza. La presentación campus no es un evento: es el estilo y el script que impone el shell.

## Regla de permanencia (09/12)

Quien no cumpla en el **tag HTTPS del manifest** los contratos firmados de su rol **más** campus en código, **sale del shell**.  
Detalle y plazos: [`eventos/PRACTICA-FINAL.md`](eventos/PRACTICA-FINAL.md).

## Qué es Tienda UCJC

Tienda UCJC es una tienda web de campus construida por cuatro equipos independientes. Cada equipo desarrolla y publica su propio micro-frontend. El shell del profesor los carga en tiempo de ejecución.

## Los cuatro equipos

| Equipo | Responsabilidad |
| --- | --- |
| Identidad | Sesión y usuario |
| Descubrimiento | Catálogo y ficha |
| Compra | Carrito y checkout |
| Datos | Pedidos persistidos |

## Cómo contribuir

Ver [`CONTRIBUYENDO.md`](CONTRIBUYENDO.md). Solo el profesor fusiona a `main` cuando el estado es `firmado` (absorción manual; sin coautores de herramientas).

## Autoría

Solo `cesar.andress@ucjc.edu` · César Andrés · GitHub `cesar-andress`. Sin `Co-authored-by`.
