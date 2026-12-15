# Práctica final · cierre Tienda UCJC (14/12–16/12)

Documento del profesor. Shell de referencia: **`v0.3.22`** · contratos **`v0.2.17`**.

## Regla de permanencia en el shell

Una variante **solo** sigue en el `manifest.json` si cumple **todo** esto en la versión publicada que carga el shell (no en `main`):

1. **Contratos firmados** de su rol: los de base y los cinco nuevos (tablas abajo).
2. **`presentacion-campus@1`** en código (`--ucjc-*` + `ucjcCampus` + logos `currentColor`).
3. **Papel = Pages**: lo firmado lo hace el `remote.js` de esa versión.
4. **Release inmutable**: un tag publicado no se reescribe; para corregir, versión nueva.

**Firmas (14/12):** todas las variantes están **firmadas por defecto**. Si faltaba PR de mesa, el profesor **impuso** la firma. No es bloqueante «falta PR de firma» ni «pendiente mesa de firma de equipo».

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

Todas las variantes figuran como firmantes (v0.2.15+; firmas impostas 14/12 donde faltaba PR).

## Corte shell vivo `v0.3.22` (15/12 noche)

Manifest y batería publicados: [test-todas](https://cesar-andress.github.io/tienda-ucjc-shell/aula/test-todas.html) (permanencia + `@2`).

| Pieza | Tags en shell |
| --- | --- |
| Identidad | A `0.3.2` · B `0.6.0` |
| Descubrimiento | A `0.2.34` · B `0.2.1` · C `0.5.0` |
| Compra | A `0.3.1` · B `0.5.0` · C `0.4.18` |
| Datos | B `0.8.0` (**sin A**) |

**FAIL en batería (deben actualizar Pages antes del 16/12):** Descubrimiento B · Compra A · Datos A (fuera).

## Corte shell `v0.3.17` (14/12) · evidencia estática Pages (histórico)

Revisión `remote.js` HTTPS del **latest** de cada variante ese día. Escuchar «visible» = criterio de nota en aula; la tabla es evidencia estática.

| Variante | Tag en shell `v0.3.17` | Permanencia base | Cinco nuevos | Decisión |
| --- | --- | --- | --- | --- |
| Identidad A | `0.3.1` | OK | OK | **Permanece** (pin latest) |
| Identidad B | `0.5.0` | OK | OK | **Permanece** |
| Descubrimiento A | `0.2.31` | OK | OK | **Permanece** |
| Descubrimiento B | `0.2.1` | OK | OK | **Permanece** |
| Descubrimiento C | `0.4.0` | OK | OK | **Permanece** |
| Compra A | `0.3.1` | OK | OK | **Permanece** |
| Compra B | `0.4.1` | OK (`@2`+moneda) | OK | **Permanece** (antes pin `0.3.2` roto) |
| Compra C | — | OK en `0.4.15` | **FAIL** sin `seleccion-cambiada@1` | **Fuera** del manifest |
| Datos A | — | OK moneda en `0.4.0` | **FAIL** no emite `lista-pedidos-cambiada@1` | **Fuera** del manifest |
| Datos B | `0.7.0` | OK | OK | **Permanece** |

Defecto: Id A / Desc A / Compra A / Datos B. Query: `?identidad=a|b&descubrimiento=a|b|c&compra=a|b` (sin `compra=c` ni `datos=a`).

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

## Mesa 14/12 · carrito + moneda + lista@2 (firmado · deadline 16/12)

Ambigüedad observada: al añadir en una moneda, cambiar moneda y volver a añadir, **Compra C** (clave `productoId|moneda|campaña`) muestra líneas mezcladas; Compra A/B tienden a mono-moneda. El contrato `@1` no fijaba la agregación.

**Decisión (Opción A):** carrito mono-moneda; al `moneda-cambiada@1` se reexpresa todo; mismo SKU → sube `cantidad`. Contratos **firmados** (impuestos):

| Evento / doc | Fichero |
| --- | --- |
| Norma + escenario camiseta | [`PROPUESTA-CARRITO-MONEDA.md`](PROPUESTA-CARRITO-MONEDA.md) |
| `anadir-al-carrito@2` | [`ucjc-descubrimiento-anadir-al-carrito@2.md`](ucjc-descubrimiento-anadir-al-carrito@2.md) |
| `carrito-cambiado@2` | [`ucjc-compra-carrito-cambiado@2.md`](ucjc-compra-carrito-cambiado@2.md) |
| `lista-pedidos-cambiada@2` | [`ucjc-datos-lista-pedidos-cambiada@2.md`](ucjc-datos-lista-pedidos-cambiada@2.md) (`causa` + `revision`) |
| Secuencia cruzada (hasta 16/12) | [`SECUENCIA-INTEGRACION-16.md`](SECUENCIA-INTEGRACION-16.md) |

Escenario camiseta: 10€ → 10$ → 10€ ⇒ **1 línea, cantidad 3**.  
Los `@2` de carrito / añadir / lista están **firmados** (impuestos 14/12). **Deadline Pages: miércoles 16/12.**  
El miércoles es **esbozo** de la secuencia, no otra práctica larga.

Alberto Celada Ortega (Erasmus): **Ausente** — fuera de equipos Datos y avisos de este bloque.

## Nota final

**Nota = 10 × (E / n) × Q**

- **n**: entregas que le tocan a la pieza (contratos de base + nuevos + campus según rol): Identidad **7**, Descubrimiento **9**, Compra **11**, Datos **11**.
- **E**: cuántas funcionan en la versión publicada el lunes a las 12:00 (evidencia estática Pages + demo en aula cuando haya).
- **Q**: calidad media de las hechas: 1 completa (funciona, se ve y tiene test) · 0,75 funciona sin test / con fallos menores · 0,5 funciona con fallos graves.

### Notas orientativas por variante (15/12 noche · con `@2`; Q estimada)

`n` ampliado con `@2` firmados 14/12 (deadline Pages **16/12**): Id **9** · Desc **12** · Compra **14** · Datos **13**.  
Evidencia: `remote.js` del tag en shell **`v0.3.22`** + batería [test-todas](https://cesar-andress.github.io/tienda-ucjc-shell/aula/test-todas.html) (permanencia + `@2`).

| Variante | Tag evaluado | n | E | Hueco | Q est. | Nota | En shell |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Identidad A | `0.3.2` | 9 | 9 | — | 0,90 | **9,0** | Sí |
| Identidad B | `0.6.0` | 9 | 9 | — | 0,90 | **9,0** | Sí |
| Descubrimiento A | `0.2.34` | 12 | 12 | — | 0,90 | **9,0** | Sí |
| Descubrimiento B | `0.2.1` | 12 | 9 | sin `@2` | 0,75 | **5,6** | Sí |
| Descubrimiento C | `0.5.0` | 12 | 12 | — | 0,90 | **9,0** | Sí |
| Compra A | `0.3.1` | 14 | 11 | sin carrito/anadir/lista `@2` | 0,75 | **5,9** | Sí |
| Compra B | `0.5.0` | 14 | 14 | — | 0,90 | **9,0** | Sí |
| Compra C | `0.4.18` | 14 | 14 | — | 0,90 | **9,0** | Sí |
| Datos A | `0.4.0` | 13 | 10 | sin lista `@1`/`@2` | 0,75 | **5,8** | **No** |
| Datos B | `0.8.0` | 13 | 13 | — | 0,90 | **9,0** | Sí |

Q=0,90 = presencia estática completa en `remote.js`.  
Q=0,75 = falta algún firmado (permanencia o `@2`).

### Medias por grupo (15/12 noche · con `@2`)

| Grupo | Variantes | Notas | Media |
| --- | --- | --- | --- |
| G1 `ucjc-ecommerce-identidad` | Identidad A, Compra B | 9,0 · 9,0 | **9,0** |
| G2 `dani84mol` | Descubrimiento A, Compra C | 9,0 · 9,0 | **9,0** |
| G3 `tienda-ucjc-compra` | Compra A, Descubrimiento B | 5,9 · 5,6 | **5,8** |
| G4 `HansJeffAS` | Datos A | 5,8 | **5,8** |
| G5 `Juampee` | Identidad B, Descubrimiento C, Datos B | 9,0 · 9,0 · 9,0 | **9,0** |

## Calendario

- **Lunes 14/12, 12:00:** revisión de cada versión publicada · corte shell `v0.3.17`. Por la tarde, test de usabilidad (3 tareas × variantes enchufadas).
- **Miércoles 16/12:** **esbozo** de [`SECUENCIA-INTEGRACION-16.md`](SECUENCIA-INTEGRACION-16.md) + portfolio corto (URL, evidencia, usabilidad, deuda). Lo que no esté ese día no cuenta.
