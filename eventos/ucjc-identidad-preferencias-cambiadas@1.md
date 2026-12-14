# Contrato: `ucjc:identidad:preferencias-cambiadas@1`

## Nombre del evento

```text
ucjc:identidad:preferencias-cambiadas@1
```

Nombre de fichero: `ucjc-identidad-preferencias-cambiadas@1.md`

## Versión

| Campo | Valor |
| --- | --- |
| Versión del contrato del evento | `1` |
| ¿Sustituye a una versión anterior? | no |

## Equipo emisor

**Identidad**

## Equipos consumidores

- **Descubrimiento** — adapta etiquetas / orden del catálogo si aplica el idioma.
- **Compra** — etiquetas del carrito y checkout en el idioma / densión elegidos.
- **Datos** — etiquetas de «Mis pedidos» y fechas según locale.

Los **cuatro** equipos intervienen (Identidad emite; el resto consume).

## Descripción

Identidad anuncia preferencias de UI del usuario (idioma y densidad) al cambiarlas
y también al cargar la pieza. No sustituye a `sesion-cambiada@1`: la sesión dice
quién eres; este contrato dice cómo quieres ver la tienda.

## Campos y tipos (`event.detail`)

| Campo | Tipo | Obligatorio / opcional | Descripción |
| --- | --- | --- | --- |
| `idioma` | texto | obligatorio | Código BCP 47 corto: `es`, `en`, `lt`, … |
| `densidad` | texto | obligatorio | `comoda` \| `compacta` |
| `momento` | texto (ISO 8601) | obligatorio | Cuándo se anuncia |

## Campos obligatorios y opcionales

- **Obligatorios:** `idioma`, `densidad`, `momento`
- **Opcionales:** ninguno

## Ejemplo de payload

```json
{
  "idioma": "es",
  "densidad": "comoda",
  "momento": "2026-12-09T16:20:00+01:00"
}
```

## Decisiones descartadas

| Idea | Motivo |
| --- | --- |
| Meter idioma en `sesion-cambiada@2` | Mezcla identidad de usuario con preferencias de UI |
| Tema claro/oscuro | El campus ya fija tokens; no abrir otro eje sin necesidad |

## Responsables que aprueban

| Equipo | Rol | Nombre del responsable | Fecha | Firma / visto bueno |
| --- | --- | --- | --- | --- |
| Identidad A | Emisor | Sebastián Blanco | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Identidad B | Emisor | Juan Pedro Faba Prados | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Descubrimiento A | Consumidor | Daniel Molina Viton | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Descubrimiento B | Consumidor | Adrián Pingarrón | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Descubrimiento C | Consumidor | Juan Pedro Faba Prados | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Compra A | Consumidor | Adrián Pingarrón | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Compra B | Consumidor | Sebastián Blanco | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Compra C | Consumidor | Daniel Molina Viton | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Datos A | Consumidor | Hans Jefferson Arauco Sanchez | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |
| Datos B | Consumidor | Juan Pedro Faba Prados | 2026-12-09 | Firmante (2026-12-09; implementación pendiente en Pages) |


## Estado del contrato

- [ ] `propuesto`
- [x] `firmado` — 09/12/2026 · obligatorio en Pages desde el **lunes 14/12 a las 12:00**
- [ ] `deprecado`


## Historial

- `2026-12-09` — Propuesta del profesor: involucra a los cuatro equipos; material de usabilidad 14/12.
- `2026-12-09` — Todos los grupos como firmantes anotados (v0.2.15).
- `2026-12-09` — **`firmado`** (v0.2.16): obligatorio para todas las variantes en su versión publicada antes del lunes 14/12 12:00. Escuchar = reaccionar de forma visible.
- `2026-12-14` — Firmas impostas por el profesor donde faltaba PR de mesa; todas las variantes firmantes por defecto. Shell corte `v0.3.17`.
