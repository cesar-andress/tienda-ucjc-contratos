# Práctica final · cierre Tienda UCJC (14/12–16/12)

Documento del profesor. Shell mínimo de referencia: **`v0.3.15`**.  
Contratos repo tag: **`v0.2.13`**.

## Regla de permanencia en el shell

Una variante **solo** sigue en el `manifest.json` si cumple **todo** esto en el tag HTTPS del manifest (no en `main`):

1. **Contratos firmados** de su rol (tabla abajo).
2. **`presentacion-campus@1` en código** (`--ucjc-*` + `ucjcCampus`) — contrato **firmado**.
3. **Papel = Pages**: si firmáis un evento, el `remote.js` del tag lo emite o escucha de verdad.

Si no: **se quita del shell**. Ya retirado el 09/12: **Descubrimiento B**.

## Contratos firmados (09/12)

| Evento / contrato | Emisor | Consumidores |
| --- | --- | --- |
| `sesion-cambiada@1` | Identidad | Compra, Datos |
| `anadir-al-carrito@1` | Descubrimiento | Compra |
| `pedido-confirmado@1` | Compra | Datos |
| `campana-cambiada@1` | Descubrimiento | Compra, Datos |
| `pedido-confirmado@2` | Compra | Datos |
| `moneda-cambiada@1` | Descubrimiento | Compra, Datos |
| `carrito-cambiado@1` | Compra | Descubrimiento, Datos, Identidad |
| `presentacion-campus@1` | Shell (impuesto) | Todas las variantes |

## Aviso (deadline **lunes 14/12 12:00**)

Sin evidencia Pages de los firmados de su rol + campus, salen:

| Variante | Tag | Riesgo principal |
| --- | --- | --- |
| Identidad B | `0.4.0` | Campus / preferencias |
| Descubrimiento C | `0.3.0` | Campus + moneda + selección |
| Datos B | `0.6.0` | Campus + F-FLU + lista-pedidos |
| Compra B | `0.3.2` | Moneda + `@2` + carrito |
| Compra C | `0.4.7` | `@2` en Pages (hoy no) |
| Datos A | `0.3.0` | Moneda |

Descubrimiento B solo vuelve con tag campus real y reenchufe del profesor.

## Propuestos nuevos (semana que viene · involucran a los 4)

No obligan permanencia hoy. Mesa 14/12: firmar o aparcar.

| Evento | Emisor | Los cuatro |
| --- | --- | --- |
| [`preferencias-cambiadas@1`](ucjc-identidad-preferencias-cambiadas@1.md) | Identidad | Sí |
| [`lista-pedidos-cambiada@1`](ucjc-datos-lista-pedidos-cambiada@1.md) | Datos | Sí |
| [`checkout-iniciado@1`](ucjc-compra-checkout-iniciado@1.md) | Compra | Sí |
| [`seleccion-cambiada@1`](ucjc-descubrimiento-seleccion-cambiada@1.md) | Descubrimiento | Sí |

## Qué cuenta la semana que viene

### Lunes 14/12 · S25 · Usabilidad

- Variantes que **sigan** tras el corte 12:00.
- 3 tareas cronometradas × 2 variantes.
- Ideal: observar eco de carrito / checkout / lista de pedidos (firmados + propuestos).

### Miércoles 16/12 · S26 · Portfolio

Tag + URL + contratos firmados que cumplís + propuestos firmados o aparcados + una deuda honesta.

## Cómo pedir reentrada / firma

1. Fork → PR solo con filas de responsables.
2. Tag Pages con `remote.js` en 200.
3. El profesor absorbe en `main` (sin coautores de herramientas) y, si procede, sube el shell.
