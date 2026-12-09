# Flujo mínimo (v0.2) — tres eventos

Con **solo** estos tres contratos `firmado` la tienda ya tiene un camino de punta a punta:

```text
1. Identidad  →  emite  ucjc:identidad:sesion-cambiada@1
                 (login demo / estado al cargar)

2. Descubrimiento  →  emite  ucjc:descubrimiento:anadir-al-carrito@1
                      (botón «añadir» en catálogo / ficha)

3. Compra  →  escucha (2) y (1); guarda carrito + usuarioId
           →  emite  ucjc:compra:pedido-confirmado@1
              (botón «confirmar pedido»; exige sesión)

4. Datos (A o B)  →  escucha (1) y (3)
                  →  filtra «Mis pedidos» por usuario.id
                  →  vacía la vista si autenticado === false
```

Nada más entra en el paquete «flujo mínimo `@1`». El resto de firmados (campaña, `@2`, moneda, campus) también obligan en Pages: ver [`PRACTICA-FINAL.md`](PRACTICA-FINAL.md).

## Quién hace qué

| Equipo | Emite | Escucha | Checklist mínima |
| --- | --- | --- | --- |
| **Identidad** | `sesion-cambiada@1` al login, logout y al `connectedCallback` | — | `detail` con `autenticado` + `usuario`/`null` (`id`, `email`) |
| **Descubrimiento** | `anadir-al-carrito@1` al añadir | — | `productoId`, `nombre`, `precio`, `cantidad` |
| **Compra** | `pedido-confirmado@1` al checkout | `anadir-al-carrito@1`, `sesion-cambiada@1` | Generar `pedidoId` + `creadoEn` + `lineas` + `total`; sin sesión → no confirmar |
| **Datos A / B** | — (en el flujo `@1`) | `pedido-confirmado@1`, `sesion-cambiada@1` | CE **`ucjc-pedidos`**; persistir y pintar por `usuarioId` / `usuario.id` |

Además, para entrar en el shell: `remote.js` + `export default` + Pages HTTPS (ver contrato de carga del shell). Eso es **release**, no contrato.

## Estado (09/12/2026) · tag contratos `v0.2.16` · shell `v0.3.16`

1. Los tres ficheros del flujo mínimo siguen **`firmado`**.
2. También **`firmado`**: `campana-cambiada@1`, `pedido-confirmado@2`, `moneda-cambiada@1`, `presentacion-campus@1`.
3. **`firmado`** el 09/12, obligatorios el lunes 14/12 12:00:  
   `carrito-cambiado@1`, `preferencias-cambiadas@1`, `seleccion-cambiada@1`, `checkout-iniciado@1`, `lista-pedidos-cambiada@1`.
4. Permanencia y avisos: [`PRACTICA-FINAL.md`](PRACTICA-FINAL.md). Mesa BF: [`PROPUESTA-BLACK-FRIDAY.md`](PROPUESTA-BLACK-FRIDAY.md).
5. Shell en vivo: tag **`v0.3.16`** (Descubrimiento A/B/C; Compra C `v0.4.9`).  
   Compra A `v0.2.2` emite `@1` y `@2`; Datos A/B escuchan ambos.
