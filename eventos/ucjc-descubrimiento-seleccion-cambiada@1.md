# Contrato: `ucjc:descubrimiento:seleccion-cambiada@1`

## Nombre del evento

```text
ucjc:descubrimiento:seleccion-cambiada@1
```

Nombre de fichero: `ucjc-descubrimiento-seleccion-cambiada@1.md`

## Versión

| Campo | Valor |
| --- | --- |
| Versión del contrato del evento | `1` |
| ¿Sustituye a una versión anterior? | no |

## Equipo emisor

**Descubrimiento**

## Equipos consumidores

- **Identidad** — puede anotar «último visto» en perfil / preferencias locales.
- **Compra** — puede resaltar «añadir este» o precargar cantidad.
- **Datos** — puede correlacionar con historial de pedidos del mismo `productoId`.

Los **cuatro** equipos intervienen.

## Descripción

Descubrimiento anuncia qué producto está seleccionado en ficha (o `null` si se
cierra la ficha). No sustituye a `anadir-al-carrito@1` (eso es la acción de compra).
Sirve para sincronizar interés del usuario entre piezas sin compartir DOM.

## Campos y tipos (`event.detail`)

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `productoId` | texto o `null` | obligatorio | Id seleccionado; `null` si no hay ficha abierta |
| `nombre` | texto o `null` | obligatorio | Nombre; `null` si `productoId` es `null` |
| `precio` | número o `null` | obligatorio | Precio unitario; `null` si no hay selección |
| `momento` | texto (ISO 8601) | obligatorio | Cuándo se anuncia |

## Campos obligatorios y opcionales

- **Obligatorios:** `productoId`, `nombre`, `precio`, `momento`
- **Opcionales:** ninguno

## Ejemplo de payload

```json
{
  "productoId": "prod-101",
  "nombre": "Camiseta UCJC",
  "precio": 19.99,
  "momento": "2026-12-09T16:35:00+01:00"
}
```

Ficha cerrada:

```json
{
  "productoId": null,
  "nombre": null,
  "precio": null,
  "momento": "2026-12-09T16:36:00+01:00"
}
```

## Decisiones descartadas

| Idea | Motivo |
| --- | --- |
| Emitir en cada hover de la rejilla | Ruido excesivo; solo ficha / selección explícita |
| Incluir stock | Otro contrato; no mezclar |

## Responsables que aprueban

| Equipo | Rol | Nombre | Fecha | Firma |
| --- | --- | --- | --- | --- |
| Descubrimiento | Emisor | | | |
| Identidad | Consumidor | | | |
| Compra | Consumidor | | | |
| Datos | Consumidor | | | |

## Estado del contrato

- [x] `propuesto` — 09/12/2026 · mesa 14/12
- [ ] `firmado`
- [ ] `deprecado`

## Historial

- `2026-12-09` — Propuesta del profesor. Involucra a los cuatro equipos; material de usabilidad.
