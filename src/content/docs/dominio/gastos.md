---
title: Gastos y tesorería
description: Dónde vive la plata de Aquazaku, cómo entra, cómo sale, y qué hace que las cuentas cuadren.
sidebar:
  order: 11
---

El lado del dinero que no es una venta ni una compra de mercadería: los recibos,
la nómina, el arriendo, los repuestos. Y las cuentas donde esa plata vive.

Acá están las **reglas** y por qué son así. Si lo que busca es cómo se usa la
pantalla, [Usar → Gastos y tesorería](/usar/gastos/); si busca endpoints y
códigos de error, [Backend → Gastos y tesorería](/backend/gastos-y-tesoreria/).

:::tip[La idea de la que sale todo lo demás]
**Todo peso que entra o sale pasa por un solo libro.**

No hay una tabla de gastos, otra de ingresos y otra de traslados: hay
`movimientos_de_dinero`, y el saldo de una cuenta es la suma de sus filas. La
única forma de mover plata es escribir ahí.

Con tablas separadas, el saldo sería la suma de N tablas — y el día que alguien
agregue la N+1 y se olvide de sumarla, la caja descuadra **y nada falla**: la
consulta sigue devolviendo un número, solo que el equivocado. Es la misma ley de
conservación de [los botellones](/dominio/botellones-y-bases/), aplicada al
dinero.
:::

## Dónde vive la plata

| Cuenta | Cuántas | Para qué |
| --- | :-: | --- |
| **Caja menor** | 1 | El efectivo del día a día |
| **Caja mayor** | 1 | El efectivo que no se toca para gastos chicos |
| **Cuenta bancaria** | N | Una fila por cuenta real, con su banco y su número |

Las dos cajas **nacen con el sistema** (las siembra la migración `0030`): no son
una preferencia, el negocio las tiene, y un módulo de tesorería sin ellas no
puede registrar nada. Nacen en cero — el saldo inicial lo carga quien cuenta la
plata, y queda como un movimiento con su fecha.

---

### RN-GAS-01 — El saldo no existe como dato: es la suma del libro

**Estado:** ✅ Confirmada (12-nov-2026).

No hay columna de saldo en ninguna cuenta. `saldo = SUM(efecto)` sobre
`movimientos_de_dinero`.

**Por qué:** el criterio de [ADR-0008](/decisiones/0008-saldo-derivado-o-materializado/)
pregunta si *dos personas pueden pelearse por la última unidad*. Acá no: los
movimientos de una cuenta los registra una persona, de a uno. Y el premio de
derivarlo es grande — **anular un gasto revierte el saldo sin escribir en
ninguna otra tabla**, así que la reversión no puede quedar a medias.

El sobregiro se frena igual, con un `FOR UPDATE` sobre la fila de la cuenta: dos
gastos simultáneos contra la misma caja se serializan y el segundo vuelve a
sumar el libro ya con el primero adentro.

---

### RN-GAS-02 — El signo lo pone el tipo del movimiento, no una columna

**Estado:** ✅ Confirmada (12-nov-2026).

`monto` va siempre positivo. `efecto` es una **columna generada** que le pone el
signo según el tipo: `egreso`, `traslado_salida` y `faltante_de_conteo` restan;
el resto suma.

**Por qué:** es el mecanismo de [ADR-0006](/decisiones/0006-invariantes-en-la-base/)
para que un derivado no pueda desincronizarse. No hay forma de escribir una fila
donde el tipo diga «entra» y el número reste.

**Corolario:** por eso un faltante de conteo de caja es un *tipo distinto* de un
sobrante, en vez de un `ajuste` con monto negativo. Cada tipo tiene un signo y
no puede tener otro.

---

### RN-GAS-03 — Ninguna cuenta queda en negativo, por ninguna vía

**Estado:** ✅ Confirmada (12-nov-2026).

Un gasto que exceda el saldo se rechaza. Y **anular también**: anular un ingreso
de $500.000 del que ya se gastaron $400.000 dejaría la cuenta en −$400.000.

**Por qué:** una caja con saldo negativo no existe — no se puede sacar de un
cajón plata que no está. Si el sistema lo permite, el número deja de ser
conciliable contra lo que hay físicamente, y entonces el módulo no sirve para lo
único que tiene que servir.

Cuando «quedó en negativo» de verdad, lo que falta es un ingreso sin registrar.
El error lo dice así, para que se registre eso en vez de tapar el hueco.

---

### RN-GAS-04 — El saldo inicial se carga una sola vez por cuenta

**Estado:** ✅ Confirmada (12-nov-2026).

Un índice único parcial lo garantiza: una cuenta tiene como máximo un
`saldo_inicial` **vigente**.

**Por qué:** cargarlo dos veces no es un duplicado inofensivo, es la plata del
negocio contada dos veces. Y es el peor tipo de error, porque **las dos filas
son legítimas por separado**: nada en ninguna de las dos la delata.

Si se cargó mal, se anula y se vuelve a cargar — el índice excluye los anulados
justamente para eso.

---

### RN-GAS-05 — Un movimiento no se edita: se anula con motivo

**Estado:** ✅ Confirmada (12-nov-2026).

Mismo criterio que [RN-VEN-02](/dominio/ventas/). Un trigger permite **una sola**
transición —anularlo con motivo, y una sola vez— y el rol de la aplicación no
tiene permiso de `DELETE`.

**Por qué:** la fila dice que entró o salió plata. Corregirle el monto en
caliente reescribiría el saldo de un período ya conciliado. Y borrarla cambiaría
el saldo sin dejar rastro, que es el descuadre imposible de rastrear meses
después: el libro ya no tendría la fila que lo explica.

El motivo es obligatorio y de al menos 10 caracteres, porque es lo que va a
explicar el descuadre dentro de tres meses.

---

### RN-GAS-06 — El tipo de gasto es un HECHO, no una clasificación contable

**Estado:** ✅ Confirmada (12-nov-2026).

`tipo_de_egreso` contesta **qué se pagó**, y cada valor nombra **un** hecho:

| Grupo | Valores |
| --- | --- |
| Servicios públicos | `energia`, `acueducto`, `gas`, `internet` |
| Todos los meses | `arriendo`, `nomina` |
| La operación | `transporte`, `servicio`, `mantenimiento`, `repuesto` |
| Administración | `software`, `litografia`, `impuesto`, `comision_bancaria` |
| Compras y equipo | `equipo`, `mueble`, `otro` |

:::note[Un servicio público por empresa que factura]
Nacieron como un solo `recibo_publico`, y era el único valor del enum que
agrupaba cosas distintas: cuatro empresas, cuatro facturas, cuatro ritmos. Con
él, la pregunta que de verdad se hace —**«¿cuánto se me va en luz?»**— no se
podía contestar: el reporte por tipo devolvía un total y nada más.

Lo encontró Aquazaku abriendo el modal, no un test: eligió «Recibo público» y no
tuvo dónde decir cuál. El `internet` salió de `software`, donde estaba por
descarte: hosting y licencias se contratan y se dan de baja, y el internet del
local es un servicio fijo que se compara con la luz y el agua.

Los grupos de la tabla son **de pantalla**: ordenan el desplegable y no viajan
ni se guardan. Un grupo mal elegido se corrige editando una lista.
:::

Si eso es **costo, gasto o activo fijo** vive aparte, en `clasificacion`, que
**nace en `NULL`**.

**Por qué:** la clasificación la da una contadora, depende del umbral de
capitalización, y grabarla en un `pg_enum` la congelaría —cambiar un enum en
Postgres es un lock de tabla y una reconstrucción de tipo—. El hecho operacional
no depende de nadie: es lo que sabe quien registra el gasto.

Separarlos es lo que permite que el módulo funcione **hoy**, sin inventarse una
respuesta contable. Registrar el hueco es lo correcto; llenarlo después es un
`UPDATE`, no una migración.

:::note[`comision_bancaria` tiene tipo propio a propósito]
No cae en `otro` porque es la razón número uno por la que una cuenta bancaria no
cuadra contra el extracto: cuotas de manejo y 4x1000 son débitos que el banco
hace solo y que nadie registra.
:::

:::note[`otro` existe porque la alternativa es peor]
Sin un lugar donde caiga lo que no encaja, el gasto **no se registra** — y
entonces la caja deja de cuadrar contra la plata física. Un gasto mal clasificado
se corrige; uno que falta no se descubre. Mismo criterio que
[`causa_descarte.otro`](/dominio/stock/).
:::

---

### RN-GAS-07 — Lo que mueve inventario es una compra; lo que no mueve nada es un gasto

**Estado:** ✅ Confirmada (12-nov-2026).

`tipo_de_egreso` **no tiene** `insumo`, ni `base`, ni `botellon`.

**Por qué:** esos tres ya tienen su camino. Una
[compra a proveedor](/dominio/proveedores/) escribe el documento **y** mueve el
inventario en la misma transacción. Si se pudieran registrar también como gasto,
el mes se contaría dos veces — y no por descuido: sería la forma natural de
hacerlo.

Es la regla de `lineas_compra_una_sola_cosa` generalizada. Y al no existir el
valor en el enum, **el doble conteo no se evita con disciplina: no hay dónde
escribirlo.**

**Pero eso dejaba un hueco al revés**, y lo cierra [RN-GAS-11](#rn-gas-11--la-compra-a-proveedor-descuenta-de-una-cuenta):
si la compra no se podía registrar como gasto y tampoco tocaba ninguna caja,
entonces la plata que se le paga al proveedor no salía de ningún lado.

:::tip[Esto es lo que desbloquea el módulo]
De los once tipos de gasto del negocio, dos ya se podían registrar (insumos y
bases/botellones, por M9) y **ocho no tenían dónde entrar**: no existía la
«línea de servicio». El cloro y los filtros son el caso más claro —
[RN-INS-04](/dominio/insumos/) dice que son gasto y no inventario, y hasta ahora
eso era cierto porque *no había dónde registrarlos*.
:::

---

### RN-GAS-08 — La fecha del movimiento es cuándo ocurrió, no cuándo se registró

**Estado:** ✅ Confirmada (12-nov-2026).

`ocurrido_el` es el día en que la plata se movió. `created_at` dice cuándo entró
al sistema.

**Por qué:** un recibo se paga el martes y se carga el viernes. Los reportes del
mes se leen por `ocurrido_el`; `created_at` sirve para auditar, no para contar.
Es la [convención de hechos y derivados](/convenciones/hechos-y-derivados/): el
valor depende de un momento que ya pasó, así que se guarda.

No puede ser futura —un gasto futuro no ocurrió— y se compara contra
[la fecha de la planta](/arquitectura/entornos/), no contra `CURRENT_DATE`: la
base corre en UTC en producción, así que después de las 19:00 de Colombia un
`CHECK` contra la fecha del servidor rechazaría un gasto de hoy por «futuro».

---

### RN-GAS-09 — Una cuenta con saldo no se desactiva

**Estado:** ✅ Confirmada (12-nov-2026).

Las cuentas bancarias se desactivan, no se borran. Pero solo si su saldo es cero.
Y las **cajas no se desactivan nunca**: existen siempre.

**Por qué:** esconder una cuenta con plata haría bajar el total del negocio sin
un movimiento que lo explique. Si la cuenta se cerró de verdad, primero se
traslada el saldo o se registra el egreso que la vació — las dos cosas dejan el
hecho escrito.

---

### RN-GAS-10 — El recaudo de ventas se registra aparte, cuando la plata entra a la caja

**Estado:** ⛔ **Reemplazada** el 15-dic-2026 por
[RN-GAS-21](#rn-gas-21--la-venta-cobrada-en-el-acto-entra-al-libro-sola).

Decía: el efectivo de las ventas entra al libro como un `ingreso` de tipo
`recaudo_de_ventas` cuando alguien lo mete a la caja, en un acto **distinto y
posterior** a la venta.

**Por qué se escribió:** la venta ya queda escrita cuando ocurre
([Ventas](/dominio/ventas/)), y en la vida real el vendedor entrega el efectivo
del día más tarde. Separar los dos hechos parecía respetar esa secuencia.

**Por qué se reemplazó:** dejaba el libro cojo. La plata que SALE pasaba por el
libro —gastos, compras, traslados— y la que ENTRA dependía de que alguien se
acordara de cargarla a mano. El módulo mostraba menos plata de la que hay, por
todo lo vendido, y ningún movimiento lo explicaba. Es el mismo argumento de
[RN-GAS-11](#rn-gas-11--la-compra-a-proveedor-descuenta-de-una-cuenta) leído al
revés: separar el documento de su efecto deja que alguien registre uno y se
olvide del otro.

**El corolario de los dos libros no se fue con ella**: sobrevive en
[RN-GAS-21](#rn-gas-21--la-venta-cobrada-en-el-acto-entra-al-libro-sola), porque
nunca dependió de cuándo se escribe el recaudo.

---

### RN-GAS-11 — La compra a proveedor descuenta de una cuenta

**Estado:** ✅ Confirmada (12-nov-2026).

Registrar una compra en [Proveedores](/dominio/proveedores/) escribe el
documento, mueve el inventario **y saca la plata de una cuenta**, todo en la
misma transacción. Lo de contado paga al registrarse; lo de crédito paga el día
que se marca pagada.

**Por qué:** hasta acá M9 movía el inventario y congelaba el costo, pero no
tocaba ninguna caja. La plata salía del cajón de verdad y el saldo del sistema
seguía igual, así que el módulo mostraba **más plata de la que hay**, por el
total de lo comprado a proveedores, y ningún movimiento lo explicaba.

Es el mismo argumento por el que la compra ya movía el inventario: separar el
documento del efecto deja que alguien registre uno y se olvide del otro.

:::caution[Si la cuenta no tiene saldo, la compra entera se cae]
Mercadería incluida. Registrar lo que entró sin poder pagarlo deja un inventario
que el dinero no explica — y el faltante aparecería después, en un conteo de caja, sin
nada que lo ate a esa compra.
:::

**El pago NO lleva categoría de gasto.** Un egreso tiene `tipo_de_egreso` **o**
`compra_relacionada`, exactamente uno, y lo garantiza un `CHECK`.

**Por qué:** qué se compró ya está escrito en las líneas, con cantidad y costo
unitario. Un tipo `pago_a_proveedor` sería una segunda clasificación del mismo
hecho, y las dos podrían decir cosas distintas. Además, como el desplegable de
gastos solo ofrece tipos, el pago de una compra **no se puede registrar
«suelto»**: RN-GAS-07 sigue valiendo y la única puerta es la compra misma.

**Una compra se paga una sola vez.** Un índice único parcial lo impide, y
excluye los anulados: si el pago se cargó en la cuenta equivocada, se anula y se
rehace.

---

### RN-GAS-12 — Un traslado son dos patas que se escriben juntas

**Estado:** ✅ Confirmada por Aquazaku (tramo 2): «mover plata
mayor↔menor↔banco; las dos patas a la vez, auditadas».

Mover plata de una cuenta a otra escribe **dos filas en la misma transacción**:
un `traslado_salida` en el origen y un `traslado_entrada` en el destino, con el
mismo `traslado_id` y cada una apuntando a la otra cuenta en
`cuenta_contraparte_id`. Las dos tienen el mismo monto y la misma fecha
(`ocurrido_el`, [RN-GAS-08](#rn-gas-08--la-fecha-del-movimiento-es-cuándo-ocurrió-no-cuándo-se-registró)).

Se rechaza:

| Caso | Por qué |
| --- | --- |
| Origen y destino son la misma cuenta | No mueve plata: son dos filas que se anulan entre sí |
| Alguna de las dos cuentas está inactiva | Una cuenta inactiva no paga ni recibe — [RN-GAS-09](#rn-gas-09--una-cuenta-con-saldo-no-se-desactiva) |
| El origen no tiene saldo para el monto | [RN-GAS-03](#rn-gas-03--ninguna-cuenta-queda-en-negativo-por-ninguna-vía): no se pasa a otra cuenta plata que no está |

**Por qué no es un egreso y un ingreso:** el negocio no tiene ni un peso más ni
uno menos después de bajar plata de la caja mayor a la menor. Como egreso, el
traslado aparecería en «en qué se gastó»; como ingreso, inflaría lo que entró.
Los dos tipos de traslado suman cero por construcción
([RN-GAS-02](#rn-gas-02--el-signo-lo-pone-el-tipo-del-movimiento-no-una-columna)).

**Por qué en una sola transacción:** una pata sin la otra haría aparecer o
desaparecer plata sin un hecho que lo explique. Los `CHECK` de la migración
`0030` impiden además una pata sin `traslado_id` o sin contraparte, y un índice
único impide dos patas del mismo traslado en la misma cuenta.

**Auditoría:** **una** fila por traslado —no una por pata—, dentro de la misma
transacción ([ADR-0007](/decisiones/0007-auditoria-bloqueante/)), con las dos
cuentas, el monto, la fecha y **los dos saldos resultantes**.

---

### RN-GAS-13 — Un traslado se anula entero, nunca una pata sola

**Estado:** ✅ Confirmada por Aquazaku (tramo 2).

Anular un traslado anula **las dos patas a la vez**, con un mismo motivo y en una
sola transacción, y deja una sola fila en la bitácora. Intentar anular una pata
suelta por la anulación de movimientos se rechaza (`409`) con un mensaje que
indica anular el traslado completo.

Se rechaza también:

- Si el traslado **ya está anulado** — [RN-GAS-05](#rn-gas-05--un-movimiento-no-se-edita-se-anula-con-motivo):
  se anula una sola vez.
- Si el **destino ya no tiene el saldo** para devolver. Si a la caja menor le
  entraron $300.000 y ya se gastaron $200.000, anular el traslado la dejaría en
  −$200.000. Es [RN-GAS-03](#rn-gas-03--ninguna-cuenta-queda-en-negativo-por-ninguna-vía)
  aplicada al revés, igual que al anular un ingreso ya gastado: primero se
  corrige lo que se hizo con la plata.

**Por qué:** lo único que hace correcto a un traslado es que sus dos patas sumen
cero. Anular una sola rompería justamente eso.

---

### RN-GAS-14 — Quién opera la plata: admin todo, contador mira, pos su caja menor

**Estado:** ✅ Confirmada por Aquazaku (tramo 2): «los tres son verdad».

| Rol | Qué puede en tesorería |
| --- | --- |
| `admin` | Todo: gastos, ingresos, saldos iniciales, traslados, anulaciones, cuentas, conteos de caja |
| `contador` | **Solo lectura**: ve todas las cuentas, el libro y los conteos de caja; no registra nada |
| `pos` | **Solo la caja menor**: ve su saldo y su libro y registra gastos y conteos de caja de esa caja, **sin tope** de monto mientras haya saldo |
| `seller` | Nada |

El detalle celda por celda vive en la
[matriz de permisos](/dominio/roles-y-permisos/): `gastos:crear` es solo el
egreso, `gastos:registrar` (ingreso y saldo inicial) y `gastos:trasladar` son
solo del `admin`.

Que el `pos` opere **solo la caja menor** lo aplica el servicio, no la matriz:
los listados (cuentas, libro, gastos por tipo) le devuelven solo esa caja, y
pedir otra cuenta —leerla o gastar de ella— es un `403` con el mismo formato que
un permiso que falta, auditado como `denied`.

**Por qué el `pos` no registra ingresos:** plata que **entra** es plata que
alguien declara que existe. Un gasto deja el cajón más vacío y se ve al contar;
un ingreso inventado tapa un faltante. Lo firma quien responde por toda la plata.

:::caution[Supuesto sin confirmar]
Un usuario con `pos` y **sin** `admin` queda restringido a la caja menor aunque
también tenga `contador`. Por la regla de multi-rol como unión
([RN-ACC-01](/dominio/roles-y-permisos/#rn-acc-01--un-usuario-puede-tener-varios-roles-a-la-vez)),
`pos` + `contador` vería todas las cuentas en lectura. Se eligió la lectura más
cerrada; falta confirmarlo con Mao.
:::

:::caution[Supuesto sin confirmar]
El `pos` también puede registrar una **compra** ([RN-GAS-11](#rn-gas-11--la-compra-a-proveedor-descuenta-de-una-cuenta)),
y hoy esa compra puede pagarse desde cualquier cuenta. Si «solo la caja menor»
vale también para el pago de compras, falta aplicarlo en Proveedores.
:::

---

### RN-GAS-15 — Un conteo de caja cuenta la caja y fotografía el libro, sin tocarlo

**Estado:** ✅ Confirmada por Aquazaku (tramo 2): «contar la caja física,
registrar diferencia y ajustar el libro»; «el admin arquea las dos; el POS solo
la menor».

Un conteo de caja registra **quién contó, cuándo (`ocurrido_el`), cuánto contó y el
saldo del libro en ese momento**. La diferencia es `contado − libro`: positiva es
un sobrante, negativa un faltante.

| Diferencia | Estado en que nace | Libro |
| --- | --- | --- |
| Cero | `cuadrado` — termina ahí | No se toca |
| Sobrante o faltante | `pendiente` — espera al `admin` ([RN-GAS-16](#rn-gas-16--toda-diferencia-la-aprueba-el-admin-antes-de-ajustar-el-libro)) | No se toca |

Se rechaza:

| Caso | Por qué |
| --- | --- |
| La cuenta es bancaria (`422`) | La plata de un banco no se cuenta en un cajón: se coteja contra el extracto. Se arquean la caja menor y la caja mayor |
| Hay diferencia y no hay motivo de al menos 10 caracteres (`422`) | Es lo que el `admin` va a leer para aprobarla |
| La caja ya tiene un conteo de caja `pendiente` (`409`) | Mientras no se resuelva, el libro no dice lo que hay en la caja y otro conteo daría la misma diferencia |
| La fecha es futura (`422`) | [RN-GAS-08](#rn-gas-08--la-fecha-del-movimiento-es-cuándo-ocurrió-no-cuándo-se-registró) |
| El `pos` arquea una caja que no es la menor (`403`, auditado) | [RN-GAS-14](#rn-gas-14--quién-opera-la-plata-admin-todo-contador-mira-pos-su-caja-menor) |

**Por qué una foto del libro y no una referencia:** el libro sigue moviéndose
después del conteo, y la diferencia de ese día tiene que seguir explicándose
meses después. El saldo que se guarda es el del libro **al registrar** el
conteo de caja.

**En la base:** a lo sumo un conteo de caja `pendiente` por caja (índice único parcial),
la diferencia es exactamente la resta (`CHECK`), lo contado y la foto no se
editan (trigger) y el rol de la aplicación no puede borrar conteos de caja.

---

### RN-GAS-16 — Toda diferencia la aprueba el admin antes de ajustar el libro

**Estado:** ✅ Confirmada por Aquazaku (tramo 2): «cualquier diferencia, sobrante
o faltante, la aprueba el admin».

Un conteo de caja `pendiente` se resuelve **una sola vez**, y solo lo resuelve el
`admin` (`conteos_de_caja:aprobar`):

- **Aprobar** escribe en el libro un `sobrante_de_conteo` o un
  `faltante_de_conteo` por el valor absoluto de la diferencia, **con la fecha del
  conteo**, en la misma transacción que pasa el conteo de caja a `aprobado`. El conteo de caja
  queda apuntando a ese movimiento. La nota es opcional.
- **Rechazar** lo pasa a `rechazado` **sin tocar el libro**. La nota es
  obligatoria (al menos 10 caracteres): una diferencia que no se ajusta tiene que
  quedar explicada en algún lado.

Se rechaza:

- Resolver un conteo de caja ya `aprobado`, `rechazado` o `cuadrado` (`409`).
- Aprobar un faltante que dejaría la caja en negativo (`422`,
  [RN-GAS-03](#rn-gas-03--ninguna-cuenta-queda-en-negativo-por-ninguna-vía)). Si
  entre el conteo y la aprobación salió plata, el libro ya la descontó: el
  conteo de caja sigue `pendiente`, y lo que corresponde es rechazarlo y volver a contar.

**Por qué el `pos` no ajusta su propia caja:** si quien maneja la caja pudiera
ajustar el libro a lo que contó, la caja cuadraría siempre y nadie respondería
por la diferencia. El `pos` registra; el `admin` firma.

**Auditoría:** registrar, aprobar y rechazar dejan su fila dentro de la misma
transacción ([ADR-0007](/decisiones/0007-auditoria-bloqueante/)). Aprobar y
rechazar comparten `conteos_de_caja:aprobar` y los separa `operacion`; la aprobación
lleva el ajuste escrito y el saldo resultante.

---

### RN-GAS-17 — El ajuste de un conteo de caja no se anula suelto

**Estado:** ✅ Confirmada por Aquazaku (tramo 2).

Anular un `sobrante_de_conteo` o un `faltante_de_conteo` por la anulación de
movimientos se rechaza (`409`), con un mensaje que nombra el conteo de caja. Es el mismo
criterio que una pata de traslado
([RN-GAS-13](#rn-gas-13--un-traslado-se-anula-entero-nunca-una-pata-sola)): el
conteo de caja aprobado dice que el libro coincide con lo contado, y anular el ajuste lo
contradiría. Si la caja volvió a descuadrar, se registra un conteo de caja nuevo.

**Quién ve los conteos_de_caja:** el `admin` y el `contador`, los de todas las cajas; el
`pos`, solo los de la caja menor. Cada conteo de caja dice quién contó y quién lo
resolvió.

---

### RN-GAS-18 — Un comprobante por movimiento, y no se cambia

**Estado:** ✅ Confirmada por Aquazaku (tramo 2): «PDF o foto, hasta 5 MB, uno».

Cada movimiento del libro puede llevar **un** comprobante: el PDF de la factura
o la foto del recibo. Se guarda en la base (no en un disco aparte), así el
respaldo de la base ya lo incluye.

- Formatos: **PDF, JPEG, PNG y WebP**. El tipo se comprueba por el contenido
  del archivo, no por la extensión: un archivo que dice ser PDF y no lo es se
  rechaza (`422`), igual que un formato fuera de la lista.
- Tamaño: **hasta 5 MB**. Más grande se rechaza con `413`.
- Uno por movimiento: adjuntar un segundo se rechaza (`409`). No se reemplaza
  ni se borra — es el soporte con el que se registró el gasto.
- Si el movimiento se anula, el comprobante **se queda**: explica qué fue lo
  que se anuló.

En la lista de movimientos cada uno dice si tiene comprobante
(`tieneComprobante`); el archivo se descarga aparte, con su nombre original.

**Quién adjunta y quién ve:** adjunta quien puede registrar el gasto, con el
mismo alcance ([RN-GAS-14](#rn-gas-14--quién-opera-la-plata-admin-todo-contador-mira-pos-su-caja-menor)):
el `admin` en cualquier movimiento, el `pos` solo en los de la caja menor. Ven el
comprobante el `admin`, el `contador` (todos) y el `pos` (los de la caja menor).

**Auditoría:** adjuntar deja su fila en la misma transacción
([ADR-0007](/decisiones/0007-auditoria-bloqueante/)), bajo `gastos:crear` con
`operacion: comprobante`: nombre, tipo, tamaño y la huella SHA-256 del archivo
— nunca el archivo.

---

### RN-GAS-19 — El comprobante es inmutable también en la base

**Estado:** ✅ Confirmada por Aquazaku (tramo 2).

La base lo garantiza aunque alguien escriba sin pasar por la aplicación: un
trigger rechaza cualquier cambio a un comprobante, el rol de la aplicación no
tiene permiso de borrar, y la tabla repite los topes (tipo permitido, hasta 5 MB,
tamaño igual al contenido) como `CHECK`. Migración `0034`.

---

### RN-GAS-20 — Una factura repetida avisa, no bloquea

**Estado:** ✅ Confirmada por Aquazaku (tramo 2): «avisar, no bloquear» —
«muestra la advertencia pero deja registrar si se confirma».

Al registrar un gasto con número de factura, si ese número ya está en **otro
gasto sin anular**, el sistema no lo registra todavía: avisa (`409`,
`FACTURA_REPETIDA`) y muestra con qué gastos coincide (fecha, monto, cuenta y
tipo). Si de verdad es otro pago de la misma factura —un abono, por ejemplo—,
se confirma y se registra.

- El número se compara **sin espacios y en mayúsculas**: « fe 12 » y «FE12» son
  la misma factura. Lo guardado queda como se escribió.
- Un gasto **anulado** no cuenta: si la factura se cargó mal y se anuló, se
  puede volver a cargar sin aviso.
- Un gasto **sin** número de factura nunca avisa.
- El `pos` solo ve las coincidencias de la caja menor. Si la factura ya está en
  otra cuenta, igual recibe el aviso, pero sin el detalle de esa cuenta.

**Auditoría:** el aviso deja una fila `denied` con motivo `FACTURA_REPETIDA`. Si
se confirma, la fila del gasto registra `facturaRepetidaConfirmada: true` y con
qué gastos coincidía.

---

### RN-GAS-21 — La venta cobrada en el acto entra al libro sola

**Estado:** ✅ Confirmada (15-dic-2026). Reemplaza a
[RN-GAS-10](#rn-gas-10--el-recaudo-de-ventas-se-registra-aparte-cuando-la-plata-entra-a-la-caja).

Una venta cobrada en el acto, y el abono de un crédito, escriben su `ingreso` de
tipo `recaudo_de_ventas` **en la misma transacción** que la venta o el cobro. Ya
no hay un segundo acto que alguien tenga que recordar.

Cuál es «el acto» depende del medio de pago, y las tres puntas son distintas:

| Medio de pago | Qué pasa en el libro |
| --- | --- |
| `efectivo` | Entra a la **caja menor activa**. No se pregunta cuál: es la única que recibe efectivo de mostrador |
| `transferencia` | Entra a la cuenta que se indique. **La cuenta es obligatoria** |
| `credito` | **No escribe nada.** La plata todavía no llegó; entra el día que se abona |

**Por qué el efectivo no pregunta:** ofrecer la cuenta sería ofrecer un error.
En el mostrador el efectivo va al cajón, y el cajón es la caja menor. Preguntarlo
en cada venta agrega una decisión que siempre tiene la misma respuesta.

**Por qué la transferencia sí:** una transferencia llega a una cuenta concreta y
el sistema no puede adivinar a cuál. Sin ese dato el ingreso quedaría en el libro
sin decir dónde está la plata, que es justo lo que el libro existe para contestar.

:::caution[La venta no guarda la cuenta]
La cuenta vive en el **movimiento**, no en la venta. Copiarla en los dos lados
sería tener el mismo hecho escrito dos veces, con dos caminos para que diverja.

Corolario incómodo pero asumido: **corregir** una venta por transferencia obliga
a volver a elegir la cuenta, porque la pantalla no tiene de dónde leerla.
:::

**Anular o corregir baja el recaudo.** Anular una venta anula su ingreso.
Corregirla también: una corrección **reemplaza** en vez de anular
([RN-VEN-16](/dominio/ventas/#rn-ven-16--corregir-una-venta-es-reemplazarla-no-editarla)),
así que el recaudo viejo hay que bajarlo explícitamente — si no, la venta nueva
escribe el suyo y la misma plata queda contada dos veces. Un índice único por
venta no alcanza para atraparlo: son dos ventas con ids distintos.

Y a diferencia del ingreso, **quitarlo sí mira el saldo**: sacar plata que ya se
gastó dejaría la cuenta en negativo, y eso se rechaza igual que un egreso
([RN-GAS-03](#rn-gas-03--ninguna-cuenta-queda-en-negativo-por-ninguna-vía)).

**Corolario que no cambió:** el libro de dinero y
[el extracto del contador](/dominio/contador/) siguen siendo **dos libros
distintos**. Uno cuenta documentos (base devengo), el otro cuenta plata (base
caja). Que ahora el recaudo se escriba solo no los funde: la venta a crédito
entra al extracto el día que se factura y al libro el día que se cobra. Ninguno
es el otro, y eso no es un defecto a corregir: son las dos preguntas que hay que
poder contestar por separado.

:::caution[Y el recaudo ya no se puede cargar a mano]
`recaudo_de_ventas` quedó de cuando el recaudo era un acto posterior
([RN-GAS-10](#rn-gas-10--el-recaudo-de-ventas-se-registra-aparte-cuando-la-plata-entra-a-la-caja)),
y la puerta siguió abierta tres días después de cerrarse la regla: `POST
/gastos/ingresos` lo aceptaba y la pantalla de ingresos lo ofrecía. Por ahí la
misma plata se contaba **dos veces** — en el saldo de la cuenta y en «de ventas
del día» del cierre de caja, que filtra justamente por ese tipo.

Desde el 18-dic-2026 el servicio lo rechaza con `RECAUDO_NO_SE_CARGA_A_MANO`
(422) y el formulario no lo ofrece. **El tipo no desaparece**: lo escribe el
camino automático, y los movimientos cargados a mano mientras RN-GAS-10 mandaba
lo siguen usando y se tienen que poder leer en el libro con su nombre. En la
base de desarrollo son 74 movimientos por $178.996.800, todos anteriores al
15-dic.
:::

:::note[Las ventas anteriores al 15-dic-2026 no tienen movimiento]
Son 1.025, y se quedan sin recaudo a propósito. De una venta vieja no se sabe a
qué cuenta entró la plata; inventarlo sería escribir un hecho falso en el libro,
y un libro con hechos inventados no sirve para lo único que sirve un libro.

El saldo de las cuentas **no** arrastra ese hueco: arranca de los saldos
iniciales cargados a mano, que ya reflejaban la plata real del día que se
cargaron.
:::

---

### RN-GAS-22 — La devolución de una venta ya cobrada devuelve la plata

**Estado:** ✅ Confirmada (18-dic-2026).

Simétrica a
[RN-GAS-21](#rn-gas-21--la-venta-cobrada-en-el-acto-entra-al-libro-sola): si la
venta hizo entrar plata, la devolución la hace salir. El egreso se escribe **en
la misma transacción** que la devolución, con tipo `devolucion_a_cliente`.

| Medio de pago de la venta | Qué pasa en el libro |
| --- | --- |
| `efectivo` o `transferencia` | Sale un egreso por lo que valía lo devuelto, de **la cuenta que se elija** |
| `credito` | **No sale nada.** Nunca entró plata; solo baja la deuda del cliente |

**Por qué se elige la cuenta y no se deduce.** La plata casi siempre sale de la
caja menor, que es donde está el efectivo del mostrador. Pero puede no alcanzar
—una devolución grande a primera hora— y entonces sale de la caja mayor. Es la
misma decisión que ya se toma al registrar un gasto, y se toma igual.

Deducirla del recaudo original tampoco serviría para las ventas anteriores al
15-dic-2026, que no tienen movimiento: no habría de dónde leerla.

:::caution[Y sigue sin poder dejar una cuenta en negativo]
[RN-GAS-03](#rn-gas-03--ninguna-cuenta-queda-en-negativo-por-ninguna-vía) vale
acá como en cualquier otro egreso. Si la cuenta elegida no tiene con qué, el
reembolso se rechaza diciendo cuánto hay y cuánto falta — y quien opera elige
otra cuenta o traslada plata primero.

No se permite el negativo «porque el hecho ya ocurrió»: una cuenta en negativo
no es un dato, es un error que después nadie puede explicar.
:::

:::note[Cuelga de la devolución, no de la venta]
El movimiento lleva `devolucion_relacionada`, no `venta_relacionada`. Dos
razones, las dos de integridad:

- `movimientos_dinero_un_recaudo_por_venta` es un índice único parcial sobre
  `venta_relacionada`: un egreso con esa columna chocaría contra el recaudo de
  la misma venta y el reembolso no podría escribirse nunca.
- De una venta puede volver producto **más de una vez**, y cada devolución es su
  propio hecho con su propia plata.

La venta se alcanza igual, porque la devolución la referencia.
:::

**Lo que valía lo devuelto, no lo que se acreditó.** El monto del egreso sale de
`cantidad × precio de la línea`, no de `montoAcreditado` — que vale `0.00` en
una venta de contado porque no hay deuda que bajar. Es la misma distinción que
[RN-CON-11](/dominio/contador/#rn-con-11--la-devolución-resta-de-lo-facturado-y-el-total-lo-dice)
hace del lado del extracto.

**Dónde se elige la cuenta** (19-dic-2026). En el modal «Realizar devolución»
de la pantalla de Ventas — ver
[RN-VEN-10](/dominio/ventas/#rn-ven-10--devoluciones-aceptadas-sin-cargo-al-cliente).
El campo aparece **solo** si la venta se cobró en el acto; a crédito ni se
dibuja, porque mandar una cuenta ahí sería plata que nunca entró.

El reembolso **no se puede cargar a mano** desde «Registrar pago»:
`devolucion_a_cliente` no está entre los tipos que ese formulario ofrece. Es la
misma puerta cerrada que [RN-GAS-21](#rn-gas-21--la-venta-cobrada-en-el-acto-entra-al-libro-sola)
le puso al recaudo — si se pudiera cargar aparte, la misma plata saldría dos
veces.

---

## Lo que el tramo 2 todavía no trae

El tramo 1 dejó pendientes los traslados y el conteo de caja. Los **traslados** ya están
([RN-GAS-12](#rn-gas-12--un-traslado-son-dos-patas-que-se-escriben-juntas) y
[RN-GAS-13](#rn-gas-13--un-traslado-se-anula-entero-nunca-una-pata-sola)), los
permisos por rol también ([RN-GAS-14](#rn-gas-14--quién-opera-la-plata-admin-todo-contador-mira-pos-su-caja-menor)),
el **conteo de caja**
([RN-GAS-15](#rn-gas-15--un-conteo-de-caja-cuenta-la-caja-y-fotografía-el-libro-sin-tocarlo)
a [RN-GAS-17](#rn-gas-17--el-ajuste-de-un-conteo-de-caja-no-se-anula-suelto)) y los
**comprobantes y el aviso de factura repetida**
([RN-GAS-18](#rn-gas-18--un-comprobante-por-movimiento-y-no-se-cambia)
a [RN-GAS-20](#rn-gas-20--una-factura-repetida-avisa-no-bloquea)) también.

| Qué | Por qué espera |
| --- | --- |
| **Clasificación contable** | `clasificacion` existe y está en `NULL` — RN-GAS-06 |
| **Conciliación bancaria** | Fuera de alcance por decisión del negocio: «no necesito que el sistema concilie mis cuentas bancarias» |

Los cuatro tipos de movimiento que usan traslado y conteo de caja (`traslado_salida`,
`traslado_entrada`, `sobrante_de_conteo`, `faltante_de_conteo`) están declarados
en el enum **desde el primer día**, con sus `CHECK` y su índice único. No es
especulación: `efecto` es una columna generada cuya expresión enumera los tipos
negativos, y agregarle un valor después obliga a reconstruir la columna sobre una
tabla con historia. Cuatro renglones en el tramo 1 dejaron los traslados y los
ajustes de conteo de caja puramente aditivos — el conteo de caja solo agregó su propia tabla
(migración `0033`), sin tocar el libro —, igual que `medio_de_pago` nació con
`credito`.
