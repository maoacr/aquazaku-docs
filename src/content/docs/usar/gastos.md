---
title: Gastos y tesorería, en el día a día
description: Cómo registrar la plata que entra y sale de Aquazaku — gastos, ingresos, traslados y conteos de caja — paso a paso.
sidebar:
  order: 1
---

Esta página es para quien usa el sistema, no para quien lo programa. Si busca
las reglas y el porqué de cada decisión, están en
[Dominio → Gastos y tesorería](/dominio/gastos/).

La pantalla vive en **Gastos**, en el menú de la izquierda.

:::tip[La idea en una frase]
Todo peso que entra o sale queda en un solo libro, y el saldo de cada cuenta es
la suma de esas filas.

Eso quiere decir que **el saldo no se edita**: para que una cuenta tenga más o
menos plata, hay que registrar el movimiento que lo explica. Si algo quedó mal,
no se corrige el número — se anula el movimiento con un motivo y se registra de
nuevo.
:::

## Las cuentas: dónde vive la plata

Aquazaku viene con **dos cajas que siempre existen**:

| Cuenta | Para qué |
| --- | --- |
| **Caja menor** | La plata del cajón de la planta. Gastos chicos del día. |
| **Caja mayor** | La plata del negocio que no está en el cajón ni en el banco. |

Esas dos no se crean ni se cierran: están desde el primer día.

Las **cuentas bancarias** sí se dan de alta, en *Cargar una cuenta bancaria*. Le
va a pedir nombre, banco, número y si es de ahorros o corriente. El número es
obligatorio porque es con lo que después se coteja contra el extracto que manda
el banco.

## Lo primero de todo: cargar el saldo inicial

Mientras ninguna cuenta tenga saldo, los botones de registrar pagos y traslados
están apagados — y con razón: no hay de dónde salga la plata.

1. Baje hasta **La plata que ya había**.
2. Elija la cuenta.
3. Escriba **cuánto hay hoy de verdad** en esa cuenta.
4. Ponga la fecha en que lo contó y un concepto.
5. *Cargar el saldo inicial*.

Repita con la otra caja y con cada cuenta bancaria.

:::caution[Se carga UNA sola vez por cuenta]
El saldo inicial es el punto de partida del libro: dice cuánto había cuando el
sistema empezó a llevar la cuenta. Si lo cargara dos veces, la plata aparecería
duplicada sin que nadie la hubiera puesto.

Si después entra plata, eso **no** es un saldo inicial: es un *ingreso*, y el
sistema le va a pedir de dónde vino.
:::

## Registrar un gasto

El botón **Registrar pago**. Le va a pedir:

- **De qué cuenta sale** la plata.
- **Qué tipo de gasto es** — energía, acueducto, gas, internet, arriendo,
  nómina, software, repuesto, mantenimiento, transporte, impuesto, y los demás.
- **Cuánto** y **cuándo ocurrió**.
- **El concepto**: qué fue. Es lo único que se lee en la lista, así que escriba
  algo que se entienda dentro de seis meses.

Opcionales, pero útiles: el **beneficiario** (a quién se le pagó) y el **número
de factura**.

:::note[Por qué el tipo importa]
El tipo no es un adorno: es lo que después contesta «¿en qué se nos fue la plata
este mes?» sin tener que leer cien conceptos a mano. Ese resumen está arriba, en
**En qué se fue la plata este mes**.
:::

### Si la cuenta no tiene con qué

El sistema no deja que una cuenta quede en negativo. Si el gasto no cabe, se
rechaza y le dice cuánto hay. Una caja física no puede tener menos de cero pesos
adentro; si el libro lo aceptara, dejaría de describir la caja.

## Registrar un ingreso

Plata que entra: un aporte de un socio, un préstamo, una devolución de un
proveedor, o el efectivo de las ventas cuando se mete a la caja.

El formulario está en **Registrar un ingreso** y le pide a qué cuenta entra y de
dónde viene.

:::note[La venta ya quedó registrada en el mostrador]
Registrar el recaudo acá **no vuelve a contar la venta**. La venta se registró
cuando se hizo; esto solo dice en qué cuenta aterrizó esa plata.
:::

## Trasladar plata entre cuentas

El botón **Trasladar**: mover plata de una cuenta a otra. Por ejemplo, reponer
la caja menor desde la caja mayor, o sacar del banco para la caja.

Le pide cuenta de origen, cuenta de destino, monto, fecha y concepto.

:::tip[Un traslado es un solo acto, aunque mueva dos cuentas]
La plata sale de una y entra en la otra **al mismo tiempo**. En el libro va a
ver las dos filas, y las dos dicen cuál es la contraparte.

Por eso **un traslado se anula entero**: no se puede deshacer solo la salida o
solo la entrada. Si lo intenta, el sistema se lo va a decir.
:::

No se puede trasladar a la misma cuenta de la que sale —no movería nada— ni
sacar más de lo que hay en el origen.

## Contar la caja

El botón **Contar la caja**. Esto es abrir el cajón, contar la plata que hay de
verdad, y escribir ese número.

El sistema lo compara contra lo que dice el libro:

| Lo que pasa | Qué hace el sistema |
| --- | --- |
| **Cuadra** | Queda registrado que usted contó, qué día, y que coincidió. El libro no se toca: no pasó nada que mover. |
| **No cuadra** | Queda **pendiente de aprobación**. El libro **tampoco** se toca todavía. |

Cuando no cuadra, el sistema le pide un **motivo**. «Faltan veinte mil» sin
explicación no le sirve a quien después tiene que aprobarlo.

:::caution[Quien cuenta no es quien decide]
Esto vale tanto para un faltante como para un sobrante.

Si el ajuste entrara solo, contar la caja sería la forma más fácil de tapar un
descuadre: contar de menos y listo. Separar *contar* de *aprobar* es lo que hace
que el conteo sirva como control.

Y sobrar no es buena noticia: plata que aparece sin un movimiento que la
explique significa que algo no se registró.
:::

Mientras haya un conteo pendiente en esa caja no se puede registrar otro. Primero
hay que resolver el que está esperando.

Las cuentas bancarias no se cuentan: esa plata no está en un cajón.

### Aprobar o rechazar (solo el administrador)

Los conteos pendientes aparecen en la lista con quién contó y cuánta diferencia
hay. El administrador tiene dos botones:

- **Aprobar** — el libro se ajusta: se registra el faltante o el sobrante por la
  diferencia, con la fecha en que se contó. A partir de ahí el saldo del sistema
  coincide con lo que hay en el cajón.
- **Rechazar** — el libro queda como estaba. Hay que escribir una nota diciendo
  por qué, por ejemplo «el conteo estaba mal, se contaron dos veces los billetes
  de veinte».

El movimiento que escribe una aprobación no se anula suelto: si la caja volvió a
descuadrar, se cuenta de nuevo.

## Adjuntar el comprobante

Cada gasto puede llevar **un** soporte: la factura, el recibo, la foto del
papel. PDF, JPG, PNG o WebP, hasta 5 MB.

Se adjunta desde la fila del gasto en el libro, y desde ahí mismo se vuelve a
abrir cuando haga falta.

:::note[Uno por gasto, y no se reemplaza]
El comprobante es la prueba de lo que pasó. Si el soporte correcto es otro, lo
que cambia es el gasto: se anula con motivo y se registra de nuevo con su
comprobante. Quedan los dos, y se ve qué pasó.

Si el gasto se anula, el comprobante **no se borra**.
:::

El sistema revisa que el archivo sea de verdad lo que dice ser. Si le cambia la
extensión a un archivo para que parezca PDF, se da cuenta.

## Cuando una factura se repite

Si escribe un número de factura que ya está en otro gasto sin anular, el sistema
**avisa y le muestra con cuál choca**.

No lo bloquea. Si de verdad es otro pago de la misma factura —o el proveedor
repitió el número, que pasa—, usted confirma y se registra.

:::tip[Por qué avisa en vez de bloquear]
Lo que hay que evitar es **pagar dos veces sin darse cuenta**, no registrar.

Si el sistema bloqueara, el gasto real se quedaría sin registrar y la caja
descuadraría igual — solo que sin explicación. Y la confirmación queda en la
bitácora: si mañana aparece un pago duplicado, el sistema dice quién vio la
advertencia y decidió seguir.
:::

## Corregir algo que quedó mal

No hay botón de editar, y es a propósito. Un movimiento se **anula con motivo** y
se registra de nuevo.

Si se pudiera editar, el saldo de ayer dejaría de ser reconstruible: el número
cambiaría sin que quede la fila que explica por qué. Anulado, el movimiento sigue
en el libro —marcado— y deja de contar para el saldo.

El motivo tiene un mínimo de diez caracteres. «Error» no le dice nada a quien lea
el libro en seis meses.

## Quién puede hacer qué

| | Administrador | POS | Contador |
| --- | --- | --- | --- |
| Ver cuentas y libro | Todas | Solo la caja menor | Todas |
| Registrar un gasto | Sí | Solo de la caja menor | No |
| Registrar un ingreso o el saldo inicial | Sí | No | No |
| Trasladar entre cuentas | Sí | No | No |
| Contar la caja | Las dos cajas | Solo la caja menor | No |
| Aprobar o rechazar un conteo | Sí | No | No |
| Anular un movimiento | Sí | No | No |

El POS no tiene tope de monto: puede registrar cualquier gasto mientras la caja
menor tenga con qué.

:::note[El contador mira y no toca]
Ve las cuentas, el libro y los conteos, y no tiene un solo botón de escritura.
Es a propósito: el contador necesita leer la realidad del negocio, no cambiarla.
:::

## Lo que este módulo todavía no hace

- **No concilia las cuentas bancarias** contra el extracto. Registra en qué
  cuenta está la plata; cotejar fila por fila contra el banco es otra cosa.
- **No maneja cuentas por pagar** con vencimientos propios más allá de lo que ya
  hacen las [compras a proveedores](/dominio/proveedores/).
- **No calcula impuestos ni genera reportes fiscales.**
