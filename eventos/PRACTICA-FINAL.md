# Práctica final · cierre Tienda UCJC (14/12–16/12)

Documento del profesor. Shell mínimo de referencia: **`v0.3.16`**.  
Contratos repo tag: **`v0.2.15`** (todos los grupos firmantes).

## Regla de permanencia en el shell

Una variante **solo** sigue en el `manifest.json` si cumple **todo** esto en el tag HTTPS del manifest (no en `main`):

1. **Contratos firmados** de su rol (tabla abajo).
2. **`presentacion-campus@1` en código** (`--ucjc-*` + `ucjcCampus`): contrato **firmado**.
3. **Papel = Pages**: si firmáis un evento, el `remote.js` del tag lo emite o escucha de verdad.
4. **Release inmutable**: un tag publicado no se reescribe. Si hay que arreglar algo, se publica otro tag.

Si no: **se quita del shell**.

## Contratos firmados (obligan en Pages)

| Evento / contrato | Emisor | Consumidores |
| --- | --- | --- |
| `sesion-cambiada@1` | Identidad | Compra, Datos |
| `anadir-al-carrito@1` | Descubrimiento | Compra |
| `pedido-confirmado@1` | Compra | Datos |
| `campana-cambiada@1` | Descubrimiento | Compra, Datos |
| `pedido-confirmado@2` | Compra | Datos |
| `moneda-cambiada@1` | Descubrimiento | Compra, Datos |
| `presentacion-campus@1` | Shell (impuesto) | Todas las variantes |

`carrito-cambiado@1` estuvo marcado `firmado` en `v0.2.13` por error. Nadie lo implementaba, así que vuelve a **propuesto** y no obliga permanencia.

## Estado real en Pages (comprobado 09/12, shell `v0.3.16`)

| Variante | Tag en shell | Firmados de su rol en Pages | Pendiente |
| --- | --- | --- | --- |
| Identidad A | `0.2.11` | Sí | — |
| Identidad B | `0.4.0` | Sí | PR de firma campus del equipo |
| Descubrimiento A | `0.2.21` | Sí | — |
| Descubrimiento B | `0.1.7` | Sí (campus + moneda desde 09/12 09:51) | PR de firma moneda y campus |
| Descubrimiento C | `0.3.0` | Sí | PR de firma moneda y campus |
| Compra A | `0.2.2` | Sí | — |
| Compra B | `0.3.2` | **No**: no emite `@2` ni escucha moneda | Publicar tag con `@2` + moneda, o fuera |
| Compra C | `0.4.9` | Sí (emite `@2`) | La `0.4.7` se reescribió tras publicarla y dejó de cargar: no volver a hacerlo |
| Datos A | `0.3.0` | **No**: no escucha moneda | Publicar tag que escuche moneda, o fuera |
| Datos B | `0.6.0` | Sí | PR de firma `@2`, moneda y campus · re-probar F-FLU |

Descubrimiento B salió en `v0.3.15` porque se miró `v0.1.5`; su `v0.1.7` ya cumplía y vuelve en `v0.3.16`.

## Aviso (deadline **lunes 14/12 12:00**)

- **Salen** si no publican tag conforme: **Compra B** (`@2` + moneda) y **Datos A** (moneda).
- **Deben firmar por PR** (el código ya cumple): Identidad B, Descubrimiento B, Descubrimiento C, Datos B, y Compra B si se queda.
- El profesor **no firma** en nombre de ningún equipo.

## Propuestos (semana que viene)

No obligan permanencia hoy. Mesa 14/12: firmar o aparcar.

| Evento | Emisor | Consumen |
| --- | --- | --- |
| [`carrito-cambiado@1`](ucjc-compra-carrito-cambiado@1.md) | Compra | Desc, Datos, Id |
| [`preferencias-cambiadas@1`](ucjc-identidad-preferencias-cambiadas@1.md) | Identidad | Los otros tres |
| [`lista-pedidos-cambiada@1`](ucjc-datos-lista-pedidos-cambiada@1.md) | Datos | Los otros tres |
| [`checkout-iniciado@1`](ucjc-compra-checkout-iniciado@1.md) | Compra | Los otros tres |
| [`seleccion-cambiada@1`](ucjc-descubrimiento-seleccion-cambiada@1.md) | Descubrimiento | Los otros tres |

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
