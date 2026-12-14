# Mesa 14/12 — carrito y moneda (ambigüedad)

Shell vivo: **`v0.3.17`**. Contratos: **`v0.2.17`**.  
Norma **firmada** (impuesta 14/12). Deadline Pages: **miércoles 16/12**.

## Escenario de mesa (camiseta)

1. Añadir camiseta a **10 €** → aplicar.
2. Cambiar catálogo a **USD** → añadir la misma camiseta (precio visto en $) → aplicar.
3. Volver a **EUR** → añadir otra vez la misma camiseta a 10 € → aplicar.

### Preguntas

| # | Pregunta | Respuesta canónica propuesta (Opción A) |
| --- | --- | --- |
| 1 | Tras (1)+(2), ¿cuántas líneas? | **1 línea** (mismo `productoId`), cantidad 2, importes **reexpresados** en la moneda actual del catálogo |
| 2 | Tras (1)+(2)+(3), ¿2 líneas (EUR×2 + USD×1) o 3×qty1? | **1 línea**, cantidad **3** (nunca N líneas por cada apply; nunca líneas por moneda) |

## Diagnóstico (evidencia en Pages / clones)

| Variante | Tag latest | Comportamiento | Lectura |
| --- | --- | --- | --- |
| Compra A | `0.3.1` | Guarda precio en €; agrega por `productoId`+`precio`; al cambiar moneda **reanuncia** `carrito-cambiado` convertido | Casi Opción A (puede abrir 2ª línea si el número de `precio` cambia) |
| Compra B | `0.4.1` | Agrega solo por `productoId`; convierte al pintar; **no** reemite carrito al cambiar moneda | Opción A en UI; eco de bus flojo |
| Compra C | `0.4.15` | Clave `productoId\|moneda\|campaña`; al cambiar moneda **no** reexpresa; nuevo add = nueva línea | **Opción B** · mezcla monedas en el carrito (a propósito en su copy) |

`anadir-al-carrito@1` dice «precio en euros»; Descubrimiento A emite `precioEnEuros`.  
`pedido-confirmado@2` lleva **una** `moneda` por pedido.  
`carrito-cambiado@1` **descartó** campo `moneda` («ya está `moneda-cambiada@1`»).

Conclusión: el lío no es solo bug: el contrato firmado **no fija** la agregación ni qué hacer con líneas al cambiar moneda. Compra C implementó otra lectura legítima.

Datos A/B: si reciben varios `@2` (Compra C parte por moneda) o totales sin moneda coherente, el panel puede «liarse»; con un solo pedido mono-moneda el payload `@2` basta.

## Decisión del profesor (recomendación para mesa)

**Opción A + vehículo D**

- **A (norma de producto):** carrito **mono-moneda**. Al `moneda-cambiada@1`, Compra **reexpresa** todas las líneas a la moneda del catálogo. Mismo SKU → **incrementa `cantidad`**.
- **D (contrato):** no romper `@1` firmados; publicar **`@2` firmados** (impuestos):
  - [`ucjc-descubrimiento-anadir-al-carrito@2.md`](ucjc-descubrimiento-anadir-al-carrito@2.md)
  - [`ucjc-compra-carrito-cambiado@2.md`](ucjc-compra-carrito-cambiado@2.md)

Descartadas hoy:

| Opción | Motivo |
| --- | --- |
| B (líneas por sku+moneda) | Rompe la idea de un carrito / un `pedido-confirmado@2`; Datos suma mal si mezcla |
| C (una línea por cada apply) | Peor UX; nadie la pide en peer-eval |

Encaja con micro-frontends UCJC: el catálogo manda la moneda (`moneda-cambiada@1`); Compra es dueña del carrito y anuncia estado coherente; el pedido lleva una sola moneda.

## Qué se pide a cada rol (si se firma)

| Rol | Cambio |
| --- | --- |
| Descubrimiento | Emitir `anadir-al-carrito@2` (puede seguir `@1`); `precio` + `moneda` alineados al catálogo **o** precio siempre en EUR + `moneda` informativa (ver contrato `@2`) |
| Compra | Escuchar `@2` / aplicar norma A; emitir `carrito-cambiado@2` con `moneda`; un solo total |
| Datos | Consumir carrito/pedido mono-moneda; no sumar importes de monedas distintas |

## Estado

- [x] Propuesto en mesa **14/12/2026**
- [x] Firmado (impuesto) **14/12/2026** · deadline Pages **16/12**
- [ ] Deprecado

## Historial

- `2026-12-14` — Escenario camiseta en aula; recomendación Opción A + contratos `@2` propuestos.
- `2026-12-14` — Norma + `anadir@2` / `carrito@2` **firmados** (impuestos); deadline **16/12**.
