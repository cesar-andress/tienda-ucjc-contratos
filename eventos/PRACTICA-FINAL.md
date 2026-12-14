# Práctica final · cierre Tienda UCJC (14/12–16/12)

Documento del profesor. Shell de referencia: **`v0.3.16`** · contratos **`v0.2.16`**.

## Regla de permanencia en el shell

Una variante **solo** sigue en el `manifest.json` si cumple **todo** esto en la versión publicada que carga el shell (no en `main`):

1. **Contratos firmados** de su rol: los de hoy y los cinco nuevos (tablas abajo).
2. **`presentacion-campus@1`** en código (`--ucjc-*` + `ucjcCampus` + logos `currentColor`).
3. **Papel = Pages**: lo firmado lo hace el `remote.js` de esa versión.
4. **Release inmutable**: un tag publicado no se reescribe; para corregir, versión nueva.

## Firmados ya cumplidos (estado actual)

| Evento / contrato | Emisor | Consumidores |
| --- | --- | --- |
| `sesion-cambiada@1` | Identidad | Compra, Datos |
| `anadir-al-carrito@1` | Descubrimiento | Compra |
| `pedido-confirmado@1` | Compra | Datos |
| `campana-cambiada@1` | Descubrimiento | Compra, Datos |
| `pedido-confirmado@2` | Compra | Datos |
| `moneda-cambiada@1` | Descubrimiento | Compra, Datos |
| `presentacion-campus@1` | Shell (impuesto) | Todas las variantes |

Todas las variantes figuran como firmantes (v0.2.15).

## Estado en Pages · pins del shell `v0.3.16` (09/12)

| Variante | Versión en shell | Firmados «de hoy» (09/12) en ese tag |
| --- | --- | --- |
| Identidad A | `0.2.11` | Sí |
| Identidad B | `0.4.0` | Sí |
| Descubrimiento A | `0.2.21` | Sí |
| Descubrimiento B | `0.1.7` | Sí |
| Descubrimiento C | `0.3.0` | Sí |
| Compra A | `0.2.2` | Sí |
| Compra B | `0.3.2` | **No** en el pin del shell (`@2` + moneda) |
| Compra C | `0.4.9` | Sí (la `0.4.7` se reescribió: no repetir) |
| Datos A | `0.3.0` | **No** en el pin del shell (moneda) |
| Datos B | `0.6.0` | Sí |

## Revisión 14/12 12:00 · tags nuevos en Pages (shell aún no los carga)

Escuchar «visible» = criterio de nota; la tabla es evidencia estática del `remote.js`.

| Variante | Tag publicado | Deuda 09/12 | Cinco firmados (estático) |
| --- | --- | --- | --- |
| Identidad A | `0.3.1` | — | OK |
| Identidad B | `0.5.0` | — | OK |
| Descubrimiento A | `0.2.31` | — | OK |
| Descubrimiento B | `0.2.1` | — | OK |
| Descubrimiento C | `0.4.0` | — | OK |
| Compra A | `0.3.1` | — | OK |
| Compra B | `0.4.1` (11/12) | **PASS** `@2` + moneda | OK |
| Compra C | `0.4.15` | — | **Hueco**: no escucha `seleccion-cambiada@1` |
| Datos A | `0.4.0` (14/12 11:27) | **PASS** moneda | **FAIL** no emite `lista-pedidos-cambiada@1` |
| Datos B | `0.7.0` | — | OK |

## Nuevos firmados el 09/12 · obligatorios el lunes 14/12 a las 12:00

Escuchar significa reaccionar de forma visible, no solo registrar el listener.

| Evento | Emisor | Consumidores |
| --- | --- | --- |
| [`carrito-cambiado@1`](ucjc-compra-carrito-cambiado@1.md) | Compra | Descubrimiento, Datos, Identidad |
| [`preferencias-cambiadas@1`](ucjc-identidad-preferencias-cambiadas@1.md) | Identidad | Descubrimiento, Compra, Datos |
| [`seleccion-cambiada@1`](ucjc-descubrimiento-seleccion-cambiada@1.md) | Descubrimiento | Identidad, Compra, Datos |
| [`checkout-iniciado@1`](ucjc-compra-checkout-iniciado@1.md) | Compra | Identidad, Descubrimiento, Datos |
| [`lista-pedidos-cambiada@1`](ucjc-datos-lista-pedidos-cambiada@1.md) | Datos | Identidad, Descubrimiento, Compra |

### Entregas nuevas por pieza

| Pieza | Emite | Escucha | Nuevas |
| --- | --- | --- | --- |
| Identidad | preferencias | selección, checkout, lista-pedidos, carrito | 5 |
| Descubrimiento | selección | carrito, preferencias, checkout, lista-pedidos | 5 |
| Compra | carrito, checkout | preferencias, selección, lista-pedidos | 5 |
| Datos | lista-pedidos | carrito, preferencias, selección, checkout | 5 |

Además (cierre 14/12): Compra B y Datos A publicaron tags que cubren la deuda `@2`/moneda; Datos A aún debe emitir `lista-pedidos-cambiada@1`; Compra C debe escuchar `seleccion-cambiada@1`.

## Mesa 14/12 · carrito + moneda (propuesto, no obliga permanencia)

Ambigüedad observada: al añadir en una moneda, cambiar moneda y volver a añadir, **Compra C** (clave `productoId|moneda|campaña`) muestra líneas mezcladas; Compra A/B tienden a mono-moneda. El contrato firmado no fija la agregación.

**Recomendación del profesor (Opción A + D):** carrito mono-moneda; al `moneda-cambiada@1` se reexpresa todo; mismo SKU → sube `cantidad`. Vehículo: contratos **propuestos**

| Evento | Fichero |
| --- | --- |
| Norma + escenario camiseta | [`PROPUESTA-CARRITO-MONEDA.md`](PROPUESTA-CARRITO-MONEDA.md) |
| `anadir-al-carrito@2` | [`ucjc-descubrimiento-anadir-al-carrito@2.md`](ucjc-descubrimiento-anadir-al-carrito@2.md) |
| `carrito-cambiado@2` | [`ucjc-compra-carrito-cambiado@2.md`](ucjc-compra-carrito-cambiado@2.md) |

Escenario: camiseta 10€ → 10$ → 10€ ⇒ **1 línea, cantidad 3** (no 2 ni 3 líneas). Pendiente de firma en aula; no sale nadie del shell por esto hoy.

Alberto Celada Ortega (Erasmus): **Ausente** — fuera de equipos Datos y avisos de este bloque.

## Qué tiene que haber en cada repositorio el lunes 14/12 a las 12:00

1. Versión nueva (sube el MINOR) publicada en Pages, con su URL enviada al profesor.
2. Los cinco contratos nuevos de su pieza, visibles en la interfaz y en consola (`[evento ucjc]`).
3. Todo lo firmado de hoy y el campus, igual que antes.
4. Un test por cada evento nuevo.
5. README con la versión, qué emite y qué escucha, y lo que falta.
6. Ninguna versión anterior modificada.

## Nota final

**Nota = 10 × (E / n) × Q**

- **n**: entregas que le tocan a la pieza (contratos de hoy + nuevos + campus): Identidad 7, Descubrimiento 9, Compra 11, Datos 11.
- **E**: cuántas funcionan en la versión publicada el lunes a las 12:00.
- **Q**: calidad media de las hechas: 1 completa (funciona, se ve y tiene test) · 0,75 funciona sin test · 0,5 funciona con fallos.

Ejemplos: 11/11 con Q 0,8 → 8,0 · 9/11 con Q 0,95 → 7,8 · 6/11 con Q 1 → 5,5.

## Calendario

- **Lunes 14/12, 12:00:** revisión de cada versión publicada. Por la tarde, test de usabilidad (3 tareas × 2 variantes).
- **Miércoles 16/12:** entrega final (URL de la versión, evidencia por contrato, resultado del test y lo que falta). Lo que no esté ese día no cuenta.
