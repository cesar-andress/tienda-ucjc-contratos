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

## Estado actual en Pages (comprobado 09/12, shell `v0.3.16`)

| Variante | Versión | Firmados de hoy en Pages |
| --- | --- | --- |
| Identidad A | `0.2.11` | Sí |
| Identidad B | `0.4.0` | Sí |
| Descubrimiento A | `0.2.21` | Sí |
| Descubrimiento B | `0.1.7` | Sí |
| Descubrimiento C | `0.3.0` | Sí |
| Compra A | `0.2.2` | Sí |
| Compra B | `0.3.2` | **No**: no emite `@2` ni escucha moneda |
| Compra C | `0.4.9` | Sí (la `0.4.7` se reescribió tras publicarla: no repetir) |
| Datos A | `0.3.0` | **No**: no escucha moneda |
| Datos B | `0.6.0` | Sí |

## Nuevos firmados el 09/12 · obligatorios el lunes 14/12 a las 12:00

Ninguna variante los implementa hoy. Escuchar significa reaccionar de forma visible, no solo registrar el listener.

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

Además, Compra B (`@2` + moneda) y Datos A (moneda) siguen con lo pendiente de hoy.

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
