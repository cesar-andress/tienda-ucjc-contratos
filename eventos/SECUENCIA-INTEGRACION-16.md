# Secuencia de integración · hasta el 16/12

Documento del profesor. No es un evento: es la **prueba cruzada** que el miércoles solo se **esboza** (5–8 minutos). El trabajo duro es de aquí al miércoles.

Shell de referencia: **`v0.3.17`**. Solo variantes **enchufadas** (Compra C y Datos A: primero un tag que cumpla el hueco, luego pedir reentrar).

## Objetivo

Demostrar que Identidad + Descubrimiento + Compra + Datos se comportan como **un solo sistema**, no como cuatro demos sueltas.

## Secuencia obligatoria (en este orden)

Preparad una query fija (anotadla) y la consola abierta (`[evento ucjc]`).

| Paso | Acción | Qué debe pasar |
| --- | --- | --- |
| 1 | Login demo | `sesion-cambiada@1` con usuario |
| 2 | Moneda EUR · añadir camiseta | `moneda-cambiada@1` · `anadir-al-carrito@1` · Compra muestra 1 línea |
| 3 | Moneda USD · añadir **la misma** camiseta | Carrito: **1 línea, cantidad 2**, precios en USD (Opción A). Prohibido: 2 líneas €+$ |
| 4 | Confirmar pedido | `pedido-confirmado@2` con **una** `moneda` · carrito vacío (`carrito-cambiado`) |
| 5 | Mirar Mis pedidos | Datos emite `lista-pedidos-cambiada@1` (mejor `@2` con `causa: "pedido"`) · el pedido se ve |
| 6 | Logout | Lista vacía en pantalla · evento lista con usuario `null` · Compra sin líneas de ese usuario |
| 7 | Login otra vez | Vuelven los pedidos del usuario (si los persistís) o queda explícito en el portfolio que no hay persistencia · **no** fingir |
| 8 | (Extra nota) Preferencias o selección | Al menos un consumidor de Identidad/Desc/Compra reacciona **en UI** |

## Por qué aprieta

- El paso 3 obliga a leer bien moneda + carrito (Compra C hoy falla la idea).
- El paso 5 obliga a **emitir** lista (Datos A hoy falla).
- Los pasos 6–7 son el F-FLU de verdad: vaciar al logout sin borrar la historia a escondidas.
- Si emitís `lista-pedidos-cambiada@2`, el paso 6 lleva `causa: "logout"` y el 7 `causa: "login"` con `revision` creciente.

## Qué se entrega el miércoles (esbozo)

No hay segunda práctica larga. Traed:

1. Tag + URL `remote.js`.
2. Query usada en la secuencia.
3. Captura o guion de 8 pasos (consola + pantalla) — **esbozo**, no monólogo.
4. `@2` de carrito: firmados en Pages **o** aparcados por escrito.
5. `lista@2`: intentado **o** aparcado; si solo tenéis `@1` de lista, vale si el paso 5–6 se ve.
6. Una deuda honesta.

## Quién debe cuidar qué

| Rol | Pasos críticos |
| --- | --- |
| Identidad | 1, 6, 7 · preferencias en 8 |
| Descubrimiento | 2, 3 · moneda · selección en 8 |
| Compra | 2–4 · Opción A · vaciar tras pedido/logout |
| Datos | 5–7 · emitir lista · F-FLU |

Alberto Celada: Ausente — fuera de este encargo.
