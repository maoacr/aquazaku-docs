---
title: Gastos y tesorería — referencia técnica
description: Endpoints, modelo de datos, permisos y códigos de error del módulo de dinero de Aquazaku.
sidebar:
  order: 3
---

La referencia de implementación del módulo M17. Las **reglas** y el porqué de
cada una están en [Dominio → Gastos y tesorería](/dominio/gastos/); acá está
cómo se expresan en la api.

Si lo que busca es usar la pantalla,
[Usar → Gastos y tesorería](/usar/gastos/).

## El modelo de datos

Cuatro tablas. La primera es la que manda.

### `movimientos_de_dinero` — el libro

Todo peso que entra o sale es una fila acá. **No hay tabla de gastos ni de
ingresos ni de traslados**: hay tipos de movimiento.

```
saldo_inicial | ingreso | egreso | traslado_salida | traslado_entrada
sobrante_de_conteo | faltante_de_conteo
```

El signo no es una columna que alguien escribe: sale del tipo, en una columna
generada.

```sql
efecto GENERATED ALWAYS AS (
  CASE
    WHEN anulado THEN 0
    WHEN tipo IN ('egreso', 'traslado_salida', 'faltante_de_conteo') THEN -monto
    ELSE monto
  END
) STORED
```

De ahí sale que **el saldo de una cuenta es `SUM(efecto)`** y nada más. Un
movimiento anulado aporta cero sin que nadie recalcule nada.

:::note[Por qué `anulado` y no un `DELETE`]
La aplicación **no tiene permiso de `DELETE`** sobre esta tabla, y es a
propósito. Un movimiento borrado cambia el saldo sin dejar la fila que lo
explica.
:::

Columnas que importan para quien integre:

| Columna | Para qué |
| --- | --- |
| `ocurrido_el` | El día del hecho. Es por el que se lee el libro. |
| `created_at` | Cuándo entró al sistema. Desempata el orden. |
| `tipo_de_egreso` | Obligatorio en un egreso suelto; nulo si el egreso es de una compra. |
| `compra_relacionada` | El camino inverso: egreso de compra, sin tipo. |
| `traslado_id` | Las dos patas de un traslado lo comparten. |
| `cuenta_contraparte_id` | La otra cuenta del traslado. |
| `numero_de_factura` | Lo que se guarda tal cual; la comparación se normaliza. |

### `cuentas_de_dinero`

`caja_menor`, `caja_mayor` y `banco`. Las dos cajas las **siembra la migración
`0030`** y un índice único parcial impide que haya una segunda caja de cada tipo
activa. Las bancarias se dan de alta y exigen banco, número y tipo — lo verifica
un `CHECK`, no el servicio.

### `conteos_de_caja`

Lo contado, la foto del saldo del libro en ese momento, la diferencia y el
estado (`cuadrado` | `pendiente` | `aprobado` | `rechazado`).

Dos invariantes viven en la base:

- Un índice único parcial: **a lo sumo un `pendiente` por cuenta**.
- Un trigger: solo se permite la transición `pendiente → aprobado|rechazado`, y
  solo cambiando las columnas de resolución. Lo contado y la foto del libro no
  se tocan.

`movimiento_id` enlaza el ajuste que escribió la aprobación; es `NULL` hasta
entonces, y un `CHECK` exige que `estado = 'aprobado'` y `movimiento_id IS NOT
NULL` sean la misma cosa.

### `comprobantes`

El archivo en `bytea`, uno por movimiento (`movimiento_id` único), con
`nombre_de_archivo`, `tipo_mime`, `tamano`, `sha256` y `subido_por`. Sin
`UPDATE` ni `DELETE`.

## Endpoints

Todos bajo autenticación. La columna **Alcance** indica si el filtro por cuenta
del `pos` aplica.

### Cuentas

| Método | Ruta | Permiso | Alcance |
| --- | --- | --- | --- |
| `GET` | `/cuentas` | `cuentas:ver` | sí |
| `POST` | `/cuentas` | `cuentas:crear` | — |
| `PATCH` | `/cuentas/:id/estado` | `cuentas:desactivar` / `cuentas:editar` | — |

`GET /cuentas` devuelve cada cuenta **con su saldo**, y eso no es comodidad: dos
llamadas dejarían a la pantalla capaz de pintar un saldo de una carga vieja al
lado de una cuenta de la nueva.

### El libro

| Método | Ruta | Permiso | Alcance |
| --- | --- | --- | --- |
| `GET` | `/gastos/movimientos` | `gastos:ver` | sí |
| `GET` | `/gastos/por-tipo` | `gastos:ver` | sí |
| `POST` | `/gastos/egresos` | `gastos:crear` | sí |
| `POST` | `/gastos/ingresos` | `gastos:registrar` | — |
| `POST` | `/gastos/saldo-inicial` | `gastos:registrar` | — |
| `POST` | `/gastos/movimientos/:id/anulacion` | `gastos:anular` | — |

`GET /gastos/por-tipo` sin rango contesta por el mes corriente, calculado con el
día de la planta. Pedirle a la pantalla que arme el rango dejaría que el browser
del usuario —en otra zona horaria— pida un mes que no es el del negocio.

### El recaudo de ventas no tiene endpoint propio

El ingreso de una venta o de un abono **no se registra con `POST
/gastos/ingresos`**. Lo escriben `POST /ventas` y `POST /cobros`, dentro de su
propia transacción
([RN-GAS-21](/dominio/gastos/#rn-gas-21--la-venta-cobrada-en-el-acto-entra-al-libro-sola)).

Las dos rutas aceptan `cuentaId` opcional, y la obligatoriedad la decide el medio
de pago — **la forma** se valida con zod, **la regla** la aplica el servicio, que
es quien la conoce:

| `medioDePago` | `cuentaId` | Qué pasa |
| --- | --- | --- |
| `efectivo` | **prohibido** | Entra a la caja menor activa. Mandarlo da 422 `CUENTA_SIN_PAGO` |
| `transferencia` | **obligatorio** | Entra a esa cuenta. Faltando, 422 `CUENTA_REQUERIDA` |
| `credito` | prohibido | No escribe movimiento: la plata no llegó |

La función es `registrarRecaudo(tx, datos, registradoPor, contexto)` en
`gastos/libro.ts`, espejo exacto de `registrarPagoDeCompra`: **recibe la
transacción abierta y no abre la suya**, y no chequea saldo, porque es plata que
entra. La inversa, `anularRecaudoDeVenta`, sí lo chequea: quitar un ingreso baja
el saldo y puede dejar la cuenta en negativo.

:::caution[`corregirVenta` no pasa por `anularVenta`]
Corregir **reemplaza** en vez de anular, y reusa las piezas de abajo. El recaudo
viejo hay que bajarlo explícitamente: si no, queda vivo mientras la venta nueva
escribe el suyo, y la misma plata se cuenta dos veces.

Los dos índices únicos parciales de la migración `0036` **no** lo atrapan: son
dos ventas con ids distintos, cada una con un recaudo vivo. Lo encontró un test,
no el esquema.
:::

### Traslados

| Método | Ruta | Permiso |
| --- | --- | --- |
| `POST` | `/gastos/traslados` | `gastos:trasladar` |
| `POST` | `/gastos/traslados/:trasladoId/anulacion` | `gastos:trasladar` |

Las dos patas se escriben en una transacción. Las dos cuentas se bloquean
**siempre en orden de id**: bloquear primero el origen y después el destino deja
la puerta al deadlock clásico —un traslado mayor→menor y otro menor→mayor a la
vez, cada uno con una fila y esperando la otra—.

`POST /gastos/movimientos/:id/anulacion` sobre una pata responde **409
`TRASLADO_NO_SE_ANULA_A_MEDIAS`**, con la ruta correcta en el mensaje.

### Conteos de caja

| Método | Ruta | Permiso | Alcance |
| --- | --- | --- | --- |
| `GET` | `/conteos-de-caja` | `conteos_de_caja:ver` | sí |
| `POST` | `/conteos-de-caja` | `conteos_de_caja:crear` | sí |
| `POST` | `/conteos-de-caja/:id/aprobacion` | `conteos_de_caja:aprobar` | — |
| `POST` | `/conteos-de-caja/:id/rechazo` | `conteos_de_caja:aprobar` | — |

Registrar **nunca** escribe en el libro. La aprobación escribe el
`sobrante_de_conteo` o el `faltante_de_conteo` por el valor absoluto de la
diferencia, con el `ocurrido_el` del conteo, en la misma transacción que el
cambio de estado.

### Comprobantes

| Método | Ruta | Permiso | Alcance |
| --- | --- | --- | --- |
| `POST` | `/gastos/movimientos/:id/comprobante` | `gastos:crear` | sí |
| `GET` | `/gastos/movimientos/:id/comprobante` | `gastos:ver` | sí |

El `POST` recibe JSON `{ nombre, tipoMime, contenidoBase64 }` y la ruta sube su
`bodyLimit` a ~7 MB: 5 MB en base64 son ≈6,7 MB, y el 1 MB por defecto de
Fastify no alcanza.

El tipo se verifica **por la firma de los bytes**, no por la extensión ni por lo
que diga el cliente: la extensión la elige quien sube el archivo, así que no es
un dato — es una afirmación de la misma parte cuyo archivo se está validando.

El `GET` es la única ruta del módulo que no devuelve JSON. En `web/` la reenvía
un Route Handler, porque el browser nunca le habla directo a `api/`
([patrón BFF](/frontend/bff-pattern/)).

## Permisos

La matriz vive en [Dominio → Roles y permisos](/dominio/roles-y-permisos/). Lo
que importa para implementar:

- **`gastos:crear`** significa **solo egreso**. Ingreso y saldo inicial son
  `gastos:registrar`, y son de admin.
- **`gastos:trasladar`** cubre el traslado y su anulación.
- El **`pos` está recortado por cuenta**, y eso no es un permiso: es una
  restricción de servicio. Un usuario cuyo rol es `pos` solo ve y opera la
  **caja menor activa**. Pedir otra cuenta responde `403 FORBIDDEN` con
  `resource` y `action` —el mismo cuerpo que cualquier denegación— y queda
  auditado como `denied` con `motivo: 'CUENTA_FUERA_DE_ALCANCE'` en el payload;
  los listados se filtran y nunca devuelven filas de otras cuentas.

:::caution[`CUENTA_FUERA_DE_ALCANCE` no es un código de respuesta]
Vive en la bitácora, no en el cuerpo del 403. Un cliente que lo busque en `code`
no lo va a encontrar nunca: ahí dice `FORBIDDEN`. Se dejó así para que el `pos`
no pueda distinguir «esa cuenta no es tuya» de «esa cuenta no existe» — la
diferencia filtraría qué cuentas hay.
:::

:::caution[Ocultar no es bloquear]
`web/` oculta lo que el rol no puede hacer, pero **quien bloquea es `api/`**.
Una UI que oculta sin que el backend rechace es seguridad de fachada.
:::

## Códigos de error

| Código | HTTP | Cuándo |
| --- | --- | --- |
| `CUENTA_NO_ENCONTRADA` | 404 | La cuenta no existe. |
| `CUENTA_INACTIVA` | 422 | Está desactivada. |
| `CUENTA_CON_SALDO` | 422 | Desactivar una cuenta con plata adentro. |
| `CAJA_NO_SE_DESACTIVA` | 422 | Las cajas existen siempre. |
| `SALDO_INSUFICIENTE` | 422 | El egreso o la salida del traslado no cabe. |
| `SALDO_INICIAL_YA_CARGADO` | 422 | Un segundo saldo inicial en la misma cuenta. |
| `FECHA_FUTURA` | 422 | `ocurridoEl` todavía no pasó. |
| `MONTO_INVALIDO` | 422 | Cero o negativo. |
| `MOVIMIENTO_YA_ANULADO` | 409 | Anular dos veces. |
| `ANULAR_DEJARIA_SALDO_NEGATIVO` | 422 | Devolver la plata dejaría la cuenta en negativo. |
| `MOTIVO_INSUFICIENTE` | 422 | Menos de 10 caracteres. |
| `TRASLADO_A_LA_MISMA_CUENTA` | 422 | Origen igual a destino. |
| `TRASLADO_NO_SE_ANULA_A_MEDIAS` | 409 | Se intentó anular una pata suelta. |
| `TRASLADO_YA_ANULADO` | 409 | — |
| `CONTEO_SOLO_DE_CAJAS` | 422 | Se intentó contar una cuenta bancaria. |
| `CONTEO_PENDIENTE` | 409 | Ya hay uno esperando aprobación en esa caja. |
| `CONTEO_YA_RESUELTO` | 409 | Aprobar o rechazar dos veces. |
| `AJUSTE_DE_CONTEO_NO_SE_ANULA` | 409 | Anular suelto el ajuste de un conteo aprobado. |
| `COMPROBANTE_YA_ADJUNTO` | 409 | Uno por movimiento. |
| `COMPROBANTE_TIPO_NO_PERMITIDO` | 422 | No es PDF, JPEG, PNG ni WebP. |
| `COMPROBANTE_NO_COINCIDE_CON_SU_TIPO` | 422 | Los bytes no son del tipo declarado. |
| `COMPROBANTE_DEMASIADO_GRANDE` | 413 | Más de 5 MB. |
| `FACTURA_REPETIDA` | 409 | **Avisa, no bloquea** — ver abajo. |
| `CUENTA_REQUERIDA` | 422 | Venta o cobro por transferencia sin `cuentaId`. |
| `CUENTA_SIN_PAGO` | 422 | Llegó `cuentaId` con un medio de pago que no mueve plata ahora. |

### `FACTURA_REPETIDA` es distinto

Es el único 409 del módulo que el cliente puede **confirmar y reintentar**. El
cuerpo trae `coincidencias` con los movimientos que chocan; reenviar el mismo
egreso con `confirmarFacturaRepetida: true` lo registra, y la auditoría guarda
que se confirmó.

La comparación normaliza **espacios y mayúsculas**, y nada más: ` fe-2026 -0458 `
choca con `FE-2026-0458`, pero `FE20260458` es otra factura. Sacar los guiones
haría que `FE-1` y `F-E1` fueran la misma, y un aviso que grita de más se vuelve
un aviso que nadie lee.

## Dónde está el código

```
api/src/modules/gastos/
├── routes.ts            las rutas y los permisos
├── libro.ts             egresos, ingresos, saldo inicial, anulación, por-tipo
├── cuentas.ts           alta, estado y saldos
├── cajas.ts             la copia verificada de la semilla de la 0030
├── traslados.ts         las dos patas
├── conteos-de-caja.ts   registrar, aprobar, rechazar, listar
├── comprobantes.ts      bytea, firma de bytes y sha256
├── alcance.ts           el recorte por cuenta del pos
└── validation.ts        los esquemas de entrada
```

Toda escritura pasa por un servicio que abre su propia transacción y **emite la
auditoría adentro** ([ADR-0007](/decisiones/0007-auditoria-bloqueante/)). La ruta no escribe filas.

## Cobertura de punta a punta

La colección de Bruno cubre el módulo entero en `11-Tesoreria`: las dos cajas
sembradas, saldo inicial, egreso, ingreso, los rechazos por saldo y por cuenta,
traslados con su anulación, conteos que cuadran y que no, aprobación y rechazo,
comprobantes con su verificación de firma, y el aviso de factura repetida con su
confirmación.

```bash
pnpm bruno:cobertura   # 100,0% — ninguna ruta sin petición
```
