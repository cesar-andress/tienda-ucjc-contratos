# Práctica final · cierre Tienda UCJC (14/12–16/12)

Documento del profesor. Shell mínimo de referencia: **`v0.3.15`**.  
Contratos repo tag: **`v0.2.12`**.

## Regla de permanencia en el shell

Una variante **solo** sigue en el `manifest.json` si cumple **todo** esto en el tag HTTPS del manifest (no en `main`):

1. **Contratos firmados** de su rol (flujo mínimo `@1` + `campana-cambiada@1` cuando aplica).
2. **`presentacion-campus@1` en código**: usa `--ucjc-*` (con reserva) y comprueba / usa `ucjcCampus` según el contrato.
3. **Papel alineado con Pages**: si el fichero de contratos dice que emitís `@2` u otro evento, el `remote.js` del tag tiene que hacerlo.

Si no: **se quita del shell**. Ya retirado el 09/12: **Descubrimiento B** `v0.1.5` (sin campus en Pages).

## Aviso (deadline **lunes 14/12 12:00**)

Sin PR de firma limpia en `presentacion-campus@1` (o evidencia Pages equivalente absorbida por el profesor), salen del shell:

| Variante | Tag ahora | Qué falta |
| --- | --- | --- |
| Identidad B | `0.4.0` | PR firma campus |
| Descubrimiento C | `0.3.0` | PR firma campus |
| Datos B | `0.6.0` | PR firma campus |

Descubrimiento B solo vuelve si publica un tag con campus real y el profesor lo reenchufa.

## Qué cuenta la semana que viene

### Lunes 14/12 · S25 · Usabilidad

- Objeto: la tienda en vivo con las variantes **que sigan** en el shell.
- 3 tareas cronometradas × 2 variantes (de la misma pieza o defecto vs alternativa).
- Entregable de aula: hoja de tiempos + 3 hallazgos priorizados (no «me gusta»).
- **Propuesta nueva** para complejidad de producto: [`carrito-cambiado@1`](ucjc-compra-carrito-cambiado@1.md) (Compra emite estado del carrito; Descubrimiento puede marcar «ya en carrito»). No es obligatorio para permanecer; sí es material de mesa / portfolio.

### Miércoles 16/12 · S26 · Portfolio (cierre)

Una página por variante que siga enchufada:

| Campo | Contenido |
| --- | --- |
| Tag + URL `remote.js` | Las del manifest ese día |
| Contratos firmados que cumplís | Nombres exactos |
| Propuestos | Firmados esa semana **o** aparcados por escrito |
| Deuda honesta | Una frase; sin inventar firmas |

## Eventos aún `propuesto`

| Evento | ¿Obliga a permanecer? |
| --- | --- |
| `pedido-confirmado@2` | No (salvo que vuestro papel diga que ya lo cumplís) |
| `moneda-cambiada@1` | No (igual) |
| **`carrito-cambiado@1`** (nuevo 09/12) | No — mesa 14/12: firmar o aparcar |

Antes del 16/12: se firman en mesa o se aparcan. Sin medias tintas.

## Cómo pedir reentrada / firma

1. Fork → PR solo con filas de responsables (sin deprecar contratos ajenos).
2. Tag Pages con `…/vX.Y.Z/remote.js` en 200.
3. El profesor absorbe en `main` (sin merge que meta coautores) y, si procede, sube el shell.
