---
title: Contador
description: Qué necesita ver quien lleva la contabilidad, y qué NO es este módulo.
sidebar:
  order: 8
---

El `contador` no opera el negocio: lo lee. Este módulo existe para que pueda
sacar por su cuenta lo que hoy tiene que pedir por WhatsApp.

:::danger[Aquazaku NO es un software contable, y no debería intentar serlo]
Un software contable lleva **partida doble**: plan de cuentas, asientos, libro
mayor, balance de prueba, estados financieros. En Colombia eso además está
regulado.

Construirlo acá significaría duplicar mal lo que el contador ya tiene y ya sabe
usar, para un módulo que **no bloquea la operación**.

Y hay una razón más concreta: **el sistema no tiene la materia prima fiscal**.
[RN-CAT-09](/dominio/productos/) dice que hoy no se retiene IVA ni se declara
nada, y [RN-VEN-11](/dominio/ventas/) difiere la factura electrónica a post-MVP
con Factus. Sin impuestos ni numeración autorizada, no hay reporte fiscal
posible — solo uno que parezca serlo.
:::

## Lo que sí es: el mejor alimentador posible

Aquazaku es la **fuente de verdad de lo que pasó en la operación**. Cada venta,
cada costo, cada cobro, con su fecha, su monto y quién lo registró.

La meta no es parecerse al software del contador. Es que **nunca más tenga que
pedir un dato**.

---

## RN-CON-01 — El contador lee y no escribe

**Estado:** ✅ Confirmada — está en la matriz desde M0.

`reportes:operativos`, `reportes:financieros` y `reportes:descargar_pdf` existen
desde el diseño de M0, junto con `ver` sobre casi todos los recursos. Este
módulo no agrega permisos: **construye los endpoints que la matriz ya preveía**.

Que sea de solo lectura no es una limitación del rol: es lo que hace que se le
pueda dar acceso sin riesgo de que una consulta cambie algo.

---

## RN-CON-02 — Un reporte de agosto da lo mismo corrido en diciembre

**Estado:** ✅ Confirmada — es una propiedad que el sistema ya tiene.

No hace falta «cerrar el período» ni congelar nada: **ya está congelado**.

- Una venta confirmada no se edita ([RN-VEN-02](/dominio/ventas/)); solo se
  anula, y la anulación queda como un hecho aparte con su motivo.
- El precio se guarda **aplicado**, no referenciado: cambiar la lista hoy no
  reescribe una venta de agosto.
- El costo de compra se congela igual ([RN-PRO-04](/dominio/proveedores/)).
- Los libros de movimientos son append-only por triggers **y** por permisos
  ([ADR-0004](/decisiones/0004-audit-log-inmutable/)).

Esa es la propiedad que hace que un reporte contable valga algo. Un sistema
donde el pasado se puede editar produce reportes que hay que volver a sacar
«por las dudas».

---

## RN-CON-03 — Todo total viene con su descomposición

**Estado:** ✅ Confirmada (28-ago-2026) · 🔧 Revisada (18-dic-2026).

Todo total viene con su descomposición, para que se pueda ver de qué está hecho:

```
devengado.ingresos → de eso, cuánto se pactó a crédito (devengado.aCredito)
caja.entradas      → efectivo + transferencia
```

Es el mismo criterio que la ley de conservación de botellones
([RN-ENV-02](/dominio/botellones-y-bases/)): un número que no se puede abrir no
se puede auditar, y el descuadre se descubre meses después, cuando ya no se
puede reconstruir.

:::caution[Qué cambió el 18-dic-2026, y por qué]
Esta regla decía «el reporte cuadra, o dice que no cuadra», y el extracto
devolvía un booleano `cuadra` que el tablero mostraba como aviso rojo. **Ese
booleano no podía dar `false` nunca**, así que se retiró.

Comparaba la descomposición por medio de pago contra el total de entradas, pero
las dos cifras se calculaban sobre el mismo conjunto de filas: la igualdad era
tautológica. Y no había forma de construir el caso contrario, porque
`medio_de_pago` es `NOT NULL` en `ventas`, `cobros` y `compras` — no existe una
entrada sin medio que pudiera descuadrarla.

Un guardia que no puede fallar es peor que ninguno: ocupa el lugar del que sí
haría falta. Lo que esta regla pide ahora es lo que sí se puede sostener —que
todo total se pueda abrir— y el cuadre de verdad, plata contra plata, es contra
[el libro de dinero](/dominio/gastos/)
([RN-GAS-21](/dominio/gastos/#rn-gas-21--la-venta-cobrada-en-el-acto-entra-al-libro-sola)), que es otro trabajo.

La descomposición también cambió de forma: el crédito salió de los medios de
pago de caja, porque el crédito no es una manera de que entre plata — es la
promesa de que va a entrar. Vive en `devengado.aCredito`.
:::

:::note[El «neto» del extracto se partió en dos]
Hasta el 18-dic-2026 el extracto devolvía `entradas`, `salidas` y `neto` en un
solo juego de totales que **mezclaba las dos bases contables** de
[RN-GAS-21](/dominio/gastos/#rn-gas-21--la-venta-cobrada-en-el-acto-entra-al-libro-sola):
las ventas entraban con signo positivo y los cobros también, así que una venta a
crédito y su cobro posterior sumaban dos veces.

Medido el 12-nov-2026 contra la base de desarrollo: $665.000 vendidos a crédito
con sus cobros ya registrados daban $1.330.000 de entradas, y el tablero mostraba
un «Neto del período» inflado un 23 %.

Ahora hay dos juegos, `devengado` y `caja`, y ninguna etiqueta que no diga cuál
es. No se arregló eligiendo una base: las dos preguntas son legítimas y hacen
falta por separado.
:::

---

## RN-CON-04 — El extracto trae los cinco movimientos de plata

**Estado:** ✅ Confirmada (28-ago-2026).

| Movimiento | Qué es | Signo |
| --- | --- | :-: |
| **Venta** de producto | Lo que se vendió | + |
| **Recargo por daño** | Base rota, `tipo = dano_base` | + |
| **Cobro** | Pago contra deuda | + |
| **Devolución** | Producto que volvió, con su crédito | − |
| **Compra** | Lo que se le pagó a un proveedor | − |

Van **juntos en una sola vista**, no en cinco pantallas. Quien concilia un mes
necesita ver el movimiento completo; cinco listas separadas lo obligan a
reconstruirlo a mano, que es exactamente lo que hace hoy.

:::note[La venta y el cobro son DOS movimientos, no uno]
Una venta a crédito registra el ingreso el día que se vendió. El cobro es otro
hecho, otro día, y puede ser parcial.

Sumarlos como si fueran lo mismo daría el doble. Y separarlos es lo que permite
la única pregunta que importa de la cartera: **cuánto se vendió** contra
**cuánto se cobró**.
:::

---

## RN-CON-05 — Cartera por edad

**Estado:** 🟡 Supuesto — los tramos esperan confirmación del contador.

Quién debe, cuánto, y **hace cuánto**. La deuda ya se deriva
([ADR-0008](/decisiones/0008-saldo-derivado-o-materializado/)) y cada venta a
crédito tiene su fecha, así que la antigüedad sale de los datos que ya están.

Tramos propuestos: **0–30, 31–60, 61–90, más de 90 días**.

:::caution[Por qué esto es un supuesto y no una regla]
Son los tramos habituales, pero «habitual» no es «el que este negocio usa».
Confirmar con el contador antes de que alguien tome una decisión de cobranza
mirando una columna que no significa lo que cree.
:::

---

## RN-CON-06 — De cualquier fila se llega al documento

**Estado:** ✅ Confirmada (28-ago-2026).

Cada línea del extracto lleva el ID de su documento y **quién lo registró**.

No es adorno: cuando un número no cuadra, la pregunta siguiente es siempre
«¿de dónde salió esto?». Sin esa columna, la respuesta es abrir la base de datos
— y el contador no tiene ni debería tener acceso a eso.

---

## RN-CON-07 — El resumen mensual va por meses enteros

**Estado:** ✅ Confirmada

Una fila por mes, con lo vendido, cobrado, comprado, devuelto y recargado, más
el neto. Cada mes enlaza a su propio extracto.

El extracto contesta «qué pasó en agosto». Este contesta **«cómo viene el año»**,
y esa pregunta hoy se responde pidiendo doce extractos y sumando a mano.

### Entra en meses y sale en meses

El endpoint acepta `2026-08`, no `2026-08-15`. Un rango de fechas sueltas
—del 15 de enero al 20 de marzo— devolvería tres filas mensuales de las cuales
dos son **pedazos de mes con pinta de meses completos**.

Nadie compara «enero» contra «medio enero» a sabiendas. Se compara sin mirar, y
ahí nace la conclusión falsa.

### El mes vacío aparece, en cero

Un mes ausente se lee como «no lo consulté». Uno en cero dice «no pasó nada» — y
en una planta que factura todos los días, eso no es un mes tranquilo: es un mes
que nadie cargó.

Por eso el neto en cero se marca en rojo, no se muestra como `0.00`.

:::caution[El año en curso se corta en el mes actual]
Diciembre en cero, mirado en septiembre, no dice «no pasó nada»: dice «no pasó
**todavía**». Pedir el año entero llenaría el reporte de alarmas falsas, que es
la forma más rápida de que se dejen de mirar todas.
:::

### Sale del mismo cálculo que el extracto

Se pide el rango una vez y se agrupa por mes, reusando la misma función que
totaliza el extracto. SQL propio que agregara por mes sería más rápido y
peligroso: el día que cambie qué cuenta como plata, una consulta se actualiza y
la otra no.

**Dos reportes del mismo negocio que no coinciden es peor que no tener el
segundo** — obligan a desconfiar de los dos, y nadie sabe de cuál más.

---

## RN-CON-08 — El contador elige las columnas, menos una

**Estado:** ✅ Confirmada (1-sep-2026)

Las columnas del extracto se eligen desde la pantalla y viajan en la URL junto
con el rango. Lo que se ve es lo que se baja.

| Columna | Por defecto |
| --- | :-: |
| Fecha | ✅ |
| Movimiento | ✅ |
| Con quién | ✅ |
| Medio de pago | ✅ |
| Detalle | — |
| **Monto** | ✅ **fija** |
| Documento | — |

`Detalle` y `Documento` quedan afuera por defecto: sirven cuando un número no
cuadra y hay que rastrearlo, no para leer el mes. Están a un clic.

### El monto no se puede quitar

Un extracto sin montos no es un extracto más corto: es **una lista de fechas con
aspecto de reporte financiero**. La regla vive en el código que decide las
columnas, no en el botón — así el CSV tampoco puede salir sin ella.

### El CSV, con tres detalles que deciden si sirve

| Detalle | Sin él |
| --- | --- |
| BOM (`EF BB BF`) | Excel abre «Panadería» como «PanaderÃ­a» |
| Separador `;` | Las cinco columnas entran en una sola |
| Coma decimal | `80000.00` entra como texto: la columna no se puede sumar |

Los tres suponen un **Excel en español**, que es lo que corre una oficina
colombiana. Si el contador usa otra cosa, se ajusta — pregunta 46.

El signo va **pegado al monto**, no en columna aparte: separarlos deja que una
hoja de cálculo sume una columna de números todos positivos, y el total daría la
plata movida en vez de la ganada.

### El PDF lo hace el navegador

«Imprimir → Guardar como PDF» sobre los estilos de impresión de la pantalla.

Una librería de PDF en el servidor sería una dependencia pesada para redibujar a
mano una tabla que ya existe, y ese dibujo empezaría a separarse de la pantalla
desde el primer cambio. Así el PDF es, literalmente, lo que el contador está
viendo.

:::danger[Lo que rompe una impresión sin que nadie lo note]
El armazón de la aplicación usa `h-dvh` con un `<main>` que tiene scroll propio.
**Un contenedor con `overflow` imprime solo lo que se ve.**

El resto no sale cortado con una advertencia: sale **ausente**, en una hoja con
pinta de estar completa. Por eso la hoja de impresión desarma el armazón antes
que ninguna otra cosa.
:::

---

## RN-CON-09 — Lo que sale de caja NO son todos los gastos

**Estado:** ⛔ **Derogada el 12-nov-2026** — reemplazada por
[RN-CON-10](#rn-con-10--los-gastos-viven-en-el-libro-de-dinero-no-en-el-extracto).
Desde M17 Aquazaku registra gastos, en
[Gastos y tesorería](/dominio/gastos/).

:::danger[El texto se conserva, el estado cambia]
Esta regla **fue verdad** y dejó de serlo porque el sistema cambió, no porque
estuviera mal escrita. Su texto queda intacto: otras páginas la citan por
número, y reescribirla en su lugar dejaría esas citas apuntando a lo contrario
de lo que quien las escribió asumió — en silencio.

Lo que vale hoy está en
[RN-CON-10](#rn-con-10--los-gastos-viven-en-el-libro-de-dinero-no-en-el-extracto).
Lo de abajo es el registro de cómo estaba el sistema antes de M17, no una
instrucción.

Ver [cómo se deroga una regla](/convenciones/como-documentar/#cuando-una-regla-confirmada-deja-de-ser-verdad).
:::

Aquazaku registra **compras a proveedores**. No registra gastos. Y la propia
documentación ya nombra dos que existen y no están en ninguna tabla:

| Gasto | Dónde está dicho | Dónde está registrado |
| --- | --- | --- |
| Tarifa de agua | [RN-PRD-10](/dominio/produccion/) | En ningún lado |
| Cloro y filtros | [RN-INS-04](/dominio/insumos/) | En ningún lado |
| Nómina de 8 personas | — | En ningún lado |
| Energía, combustible | — | En ningún lado |

:::danger[Por qué esto no se resuelve renombrando la columna]
Un reporte de «gastos» construido con lo que hay hoy diría que en agosto la
planta gastó lo que le pagó a los proveedores.

Eso **no es incompleto: es falso**. Y la diferencia importa porque el número va
a manos de un contador, que lo va a usar sin poder saber qué le falta.

Por eso el extracto habla de **compras**, nunca de gastos, y el resumen mensual
tampoco tiene una columna que se llame así.
:::

Cerrarlo pide una decisión de negocio, no una tabla: qué se considera gasto, qué
categorías, y si la nómina entra. Va como pregunta 47.

---

## RN-CON-10 — Los gastos viven en el libro de dinero, no en el extracto

**Estado:** ✅ Confirmada (12-nov-2026). Reemplaza a
[RN-CON-09](#rn-con-09--lo-que-sale-de-caja-no-son-todos-los-gastos).

Desde M17 Aquazaku **registra gastos**: cada peso que sale y no es una venta ni
una compra de mercadería queda en el libro de dinero, con su tipo, su cuenta,
su fecha y quién lo registró ([RN-GAS-01 a RN-GAS-20](/dominio/gastos/)). Los
gastos que RN-CON-09 encontraba «en ningún lado» ya tienen dónde entrar: el
agua es `acueducto`, la energía es `energia`, la nómina es `nomina`
([RN-GAS-06](/dominio/gastos/#rn-gas-06--el-tipo-de-gasto-es-un-hecho-no-una-clasificación-contable)).

El contador los **ve y no los escribe**: cuentas, libro y conteos de caja, en solo
lectura
([RN-GAS-14](/dominio/gastos/#rn-gas-14--quién-opera-la-plata-admin-todo-contador-mira-pos-su-caja-menor)).
Es la misma regla de este módulo, [RN-CON-01](#rn-con-01--el-contador-lee-y-no-escribe).

### El extracto sigue hablando de compras

El extracto y el resumen mensual **no suman los gastos**, y es a propósito:
cuentan documentos —lo que se vendió, se cobró, se compró—, mientras el libro
de dinero cuenta plata. Son dos libros distintos que contestan dos preguntas
distintas
([RN-GAS-21](/dominio/gastos/#rn-gas-21--la-venta-cobrada-en-el-acto-entra-al-libro-sola)).
Por eso el extracto conserva la palabra **compras** y ninguna columna se llama
«gastos».

:::caution[Lo que sigue sin respuesta: si un gasto es costo, gasto o activo]
El tipo dice **qué se pagó**; si eso es costo, gasto o activo fijo lo decide
la contadora. El campo existe —`clasificacion`— y **está en `NULL`**
(RN-GAS-06). El sistema ya no tiene el hueco del dato, pero un reporte de
«gastos» en sentido contable seguiría inventando esa respuesta. Eso es lo que
queda abierto en la pregunta 47.
:::

---

## RN-CON-11 — La devolución resta de lo facturado, y el total lo dice

**Estado:** ✅ Confirmada (18-dic-2026) · 🔧 Revisada (22-dic-2026).

Una devolución **baja lo facturado**. No suma a lo causado.

```
Se facturó   = ventas + recargos − devoluciones
Se causó     = compras a proveedores
Margen       = se facturó − se causó
Falta cobrar = ventas a crédito − devoluciones de ventas a crédito
```

**Por qué.** Lo que el cliente devolvió nunca fue una venta. Dejarlo sumado
arriba es facturación fantasma: quien lee «se facturó $10.564.500» cree que
vendió eso, y no es cierto. Y del otro lado era peor: «se causó» terminaba
mezclando compras a proveedores con mercadería que volvió, que no se parecen en
nada.

**El margen no cambia.** Noventa mil menos veinte mil son setenta mil, se reste
arriba o se sume abajo. Lo que cambia es cada cifra por separado — que es lo que
alguien lee.

:::note[Un total más chico tiene que decir por qué]
«Se facturó» viene **neto**, así que no coincide con la suma de las ventas de la
tabla de abajo. Esa diferencia, sin explicación, se lee como un error del
reporte y manda a alguien a sumar a mano.

Por eso el extracto devuelve `devengado.devoluciones` —lo restado, aparte— y la
pantalla lo dice: «neto de $20.000 devueltos». Lo mismo en el tablero, donde
«Vendido en el período» también resta lo devuelto.

Es la misma exigencia de [RN-CON-03](#rn-con-03--todo-total-viene-con-su-descomposición):
todo total se tiene que poder abrir.
:::

:::caution[El signo no alcanza para decidir el renglón]
La compra y la devolución llevan las dos `signo: -1` —por las dos sale valor— y
van a renglones **opuestos**: la compra es un costo que sí se causó, la
devolución es una venta que no existió. Por eso cada movimiento declara su
`renglonDeDevengo` (`ingresos` | `egresos`) en vez de que el total lo deduzca
del signo, que fue exactamente el error que tenía.
:::

:::note[Qué cambió el 22-dic-2026: lo pactado a crédito también baja]
Hasta el 22-dic-2026 devolver una venta a crédito **no** bajaba
`devengado.aCredito`. Con devoluciones grandes sobre ventas a crédito, «falta
cobrar de lo facturado» podía quedar **por encima** de lo facturado: una frase
imposible, y la pantalla la mostraba con todas las letras.

La razón era que la fila de la devolución no decía de qué medio de pago era la
venta que la originó. Su propio `medioDePago` es `null` a propósito —una
devolución acredita contra la deuda, no mueve caja— y de ahí se concluía que no
había de dónde saberlo.

Sí lo hay: la devolución **cuelga de su venta**. Ahora la fila trae
`medioDePagoDeOrigen` —el medio de pago de esa venta— y `aCredito` baja por el
mismo valor que baja `ingresos`. La devolución de una venta de contado no lo
toca: eso nunca se pactó a crédito.

Baja por lo que **valía** lo devuelto, no por `montoAcreditado`. Son dos
preguntas: cuánto de lo facturado se había pactado a crédito —esto, devengo— y
cuánto se le bajó al cliente de lo que debe, que es [la
cartera](#rn-con-05--cartera-por-edad).
:::

:::caution[Y puede quedar negativo, como `ingresos`]
En un período que contiene la devolución y **no** la venta que la originó, el
renglón resta sin haber sumado nunca. Es la aritmética del rango —`ingresos`
hace lo mismo desde el 18-dic— y no se acolchona con un piso en cero: un piso
dejaría el renglón sin cuadrar contra las filas visibles, en silencio, que es
justo lo que [RN-CON-03](#rn-con-03--todo-total-viene-con-su-descomposición)
no permite.
:::

## Preguntas abiertas

Estas no las puede contestar el sistema ni quien lo construye. Van al contador:

| # | Pregunta | Bloquea |
| :-: | --- | --- |
| 40 | ¿Qué software contable usa? | El formato de salida |
| ~~41~~ | ~~¿CSV o PDF?~~ ✅ **Se hacen las dos** (1-sep-2026) | — |
| ~~42~~ | ~~¿Qué columnas necesita?~~ ✅ **Las elige él** — [RN-CON-08](#rn-con-08--el-contador-elige-las-columnas-menos-una) | — |
| 43 | ¿Con qué periodicidad — mensual, quincenal? | Los rangos por defecto |
| 44 | ¿Qué tramos de cartera usa? | [RN-CON-05](#rn-con-05--cartera-por-edad) |
| 45 | **¿Qué le pide hoy a Mao a mano?** | Todo el módulo |
| 46 | ¿En qué abre los archivos — Excel en español, otro? | El formato del CSV ([RN-CON-08](#rn-con-08--el-contador-elige-las-columnas-menos-una)) |
| 47 | **¿Qué cuenta como gasto, y entra la nómina?** — registrar ya se puede: `nomina` es un tipo de gasto en M17. Falta la clasificación contable (`clasificacion` está en `NULL`) | [RN-CON-10](#rn-con-10--los-gastos-viven-en-el-libro-de-dinero-no-en-el-extracto) |

:::tip[La 45 es la que más vale]
Lo que hoy pide por WhatsApp es exactamente lo que el módulo tiene que resolver.
Y es información que **ya existe** en el sistema — solo que él no puede
alcanzarla.

Las otras cinco refinan; esa define.
:::
