---
title: Roles y permisos
description: Modelo de autorización de Aquazaku — Admin, Seller, POS y Contador, qué puede hacer cada uno y sobre qué datos.
sidebar:
  order: 9
---

## Los cuatro roles

**Estado:** ✅ Confirmada — definidos por Aquazaku.

El sistema tiene exactamente **cuatro roles**. No hay más, y agregar uno nuevo
es una decisión de negocio, no una comodidad de implementación.

| Rol | Quién es | Dónde opera | Qué hace |
| --- | --- | --- | --- |
| `admin` | Dueño / administración | Web (remoto, visita la planta cuando viaja) | Configuración, auditoría, ajustes sensibles |
| `seller` | Vendedor | Web responsiva | Contacta clientes y registra ventas a distancia |
| `pos` | Planta + mostrador | Web / terminal en la planta | Venta de mostrador, preparación de pedidos, despacho, cierre de producción |
| `contador` | Contador externo o interno | Web, **solo lectura** | Genera reportes PDF para temas impositivos y legales |

:::caution[El `seller` trabaja en la web — la app móvil es post-MVP]
Este documento decía que el `seller` era **usuario de app móvil** y que esa era
su superficie de trabajo. **No lo es**, y no por un cambio de opinión: la app
móvil es **M8, fuera del MVP**, por decisión explícita
([roadmap](/arquitectura/roadmap/)), y el proyecto `mobile/`
[todavía no existe](/mobile/).

Lo que sigue en pie es **mobile-first como metodología**: la web se diseña
primero para el teléfono y crece hacia el escritorio. No es lo mismo que una app
nativa, y confundirlas hizo que el
[brief de diseño](/frontend/brief-de-diseno/) mandara a diseñar una superficie
que no existe.

Las consecuencias que este texto citaba —modo offline, validación local de
documentos— **cuelgan de esa app**, así que también son post-MVP. Corregido el
22-ago-2026.
:::

La diferencia entre `seller` y `pos` no es de jerarquía: es de **contexto de
operación**. Uno contacta clientes por canal remoto. El otro opera la planta y
atiende mostrador.

:::tip[Seller NO es repartidor]
Es importante aclararlo para no caer en el modelo equivocado: en Aquazaku el
`seller` **no visita con producto**, solo contacta clientes y registra ventas.
La preparación del pedido y la entrega están a cargo del `pos` en la planta,
con **transportadores informales externos** (no son usuarios del sistema). Ver
la sección de Operaciones cuando se redacte — todavía no existe.
:::

### Por qué existe `contador` aparte de `admin`

El `admin` es el dueño, vive en otra ciudad y concentra los permisos sensibles
del sistema (anular ventas, ajustar stock, cambiar precios). Para temas
tributarios en Colombia — DIAN, retenciones, ICA, etc. — hace falta entregarle
reportes a un **contador externo** que no tiene por qué poder modificar nada.

Un `admin` "de solo lectura" como flag sobre el mismo rol **no alcanza**:
el contador necesita generar y descargar sus propios reportes sin heredar los
permisos de modificación. Es un rol aparte, no un subconjunto.

:::danger[El contador NO hereda los privilegios del admin]
Esta separación es importante por **auditoría**: el dueño no debe ser quien se
genera a sí mismo los reportes que va a presentar. Si el dueño es el contador,
la trazabilidad se pierde.
:::

### Multi-rol por usuario

**Estado:** ✅ Confirmada — cerrá la pregunta #13 de
[Qué falta preguntar](/empezar/pendientes/).

Un mismo usuario puede tener **N roles asignados** a la vez. Esto cubre el caso
futuro en que una persona ejerza varias funciones (ej. operador de planta que
también venda en la calle).

```
usuario = {
  id: uuid,
  email: string,
  roles: ["pos", "seller"],   // cualquiera de los cuatro; asignable por admin
  ...
}
```

**Todos los roles asignados están activos simultáneamente. NO existe switch-role
ni `active_role`.** Un usuario con `["pos", "seller"]` ve y opera ambos módulos
sin elegir uno. La decisión de diseño completa está en
[ADR-0003](/decisiones/0003-roles-permisos-matriz/).

**Todo se audita bajo el mismo `user_id`**. La auditoría registra
`rol_ejercido` como **array** (los roles bajo los que se ejecutó la acción
específica), así que se puede responder "¿qué hizo este usuario como seller?"
o "¿qué hizo como pos?" filtrando el log.

### Multi-rol por usuario ≠ UI multi-rol

Que un usuario tenga permisos de `pos` y `seller` **no significa que la app
muestre los módulos según un rol activo**. Regla de UI:

- **Web (desktop)**: muestra los módulos para los que el usuario tiene al
  menos un rol con permiso. Sin selector de rol, sin switch.
- **App móvil** (post-MVP): la lógica de UI mobile se define aparte, pero la
  regla sigue siendo "permisos del backend, UI mobile decide qué mostrar".

El backend **no conoce el device** — autoriza por capacidad del rol, sin mirar
si la petición viene desde mobile o web. Ocultar un botón no es seguridad
([RN-ACC-02](#rn-acc-02--la-ui-oculta-la-api-prohíbe)).

---

## El error que casi todos cometen

Un permiso tiene **dos ejes**, no uno. La mayoría de los sistemas modela solo el
primero y después parchea el segundo a mano por toda la aplicación.

| Eje | Pregunta | Ejemplo |
| --- | --- | --- |
| **Acción** | ¿Qué puede hacer? | `ventas:ver` |
| **Alcance** | ¿Sobre qué datos? | Solo las suyas |

Un `seller` "puede ver ventas" — pero solo las suyas. Eso **no** es un flag
booleano: es un filtro de datos. Si tratás el alcance como un `if` suelto en cada
endpoint, tarde o temprano hay un endpoint donde te olvidaste, y un vendedor ve
la facturación completa de la empresa.

:::danger[Regla de oro]
El alcance es parte del permiso, no un detalle de implementación.
Se declara junto al permiso y se aplica en un solo lugar.
:::

### Alcances definidos

| Alcance | Significa | Filtra datos |
| --- | --- | :-: |
| `todo` | Todos los registros del sistema | sin filtro |
| `propio` | Solo los registros que él mismo creó | sí |
| `ruta` | Solo los de la ruta que tiene abierta | sí |
| `BODEGA` | Solo lo que está físicamente en bodega | sí |
| `prep` | Solo los reportes de preparación | no — categoría |
| `operativos` | Solo los reportes operativos | no — categoría |
| — | Sin acceso | — |

Los cuatro primeros filtran **filas de una tabla** y se aplican con una cláusula
`WHERE`. `prep` y `operativos` no: acotan **qué categoría de reporte** se puede
ver o descargar, y eso lo resuelve el módulo de reportes (M13), no la capa de
datos.

La distinción importa: si un alcance categórico se colara en una consulta de
tabla, no habría columna por la cual filtrar. El código
([`scopes.ts`](/decisiones/0005-scopes-fail-closed/)) falla en ese caso en vez de
devolver todo sin filtrar.

:::caution[`cantidades` y `con motivo` NO son alcances]
En la matriz vas a ver celdas como `🟡 cantidades (con motivo)` o
`✅ con cliente verificado`. **No son alcances** — son restricciones de negocio y
viven en la capa de servicio del módulo, no en la matriz de permisos.

La matriz responde *¿puedo hacer esto?*. El servicio responde *¿se dan las
condiciones para hacerlo ahora?*. Mezclarlas convierte la matriz en un árbol de
decisión imposible de testear.
:::

---

## Nomenclatura de permisos

```
ventas:anular
  │      └── acción
  └───────── recurso
```

Minúsculas, sin acentos, `recurso:accion`. El mismo string se usa en el backend,
en el frontend y en esta documentación. Una sola fuente de verdad.

---

## Matriz de permisos

**Leyenda:** ✅ alcance `todo` · 🟡 alcance limitado (se indica) · ❌ sin acceso

:::tip[Estado de la matriz]
Las celdas marcadas ⚠️ fueron **resueltas en la sesión de M0** (sesión del
19-ago-2026). La asignación celda por celda está documentada en
[ADR-0003](/decisiones/0003-roles-permisos-matriz/). La matriz que ves abajo es
la versión ejecutable que se codifica en `api/src/modules/authz/matrix.ts`.

La matriz del doc y la del código son **la misma fuente de verdad** — un cambio
acá se refleja en el código y viceversa.
:::

### Ventas y cobros

| Permiso | `admin` | `seller` | `pos` | `contador` |
| --- | :-: | :-: | :-: | :-: |
| `ventas:ver` | ✅ | 🟡 `propio` | 🟡 `propio` | 🟡 `todo` |
| `ventas:crear` | ✅ | ✅ | ✅ | ❌ |
| `ventas:anular` | ✅ `todo` | 🟡 `propio` + status=pendiente | 🟡 `propio` + status=pendiente | ❌ |
| `ventas:anular_verificada` | ✅ `todo` (motivo obligatorio) | ❌ | ❌ | ❌ |
| `ventas:corregir` | ✅ `todo` (motivo obligatorio) | ❌ | ❌ | ❌ |
| `ventas:verificar_pago` | ✅ `todo` | 🟡 `propio` | 🟡 `propio` | ❌ |
| `ventas:gestionar_cuentas_pendientes` | ✅ `todo` | ❌ | ❌ | ❌ |
| `cobros:ver` | ✅ | 🟡 `propio` | 🟡 `propio` | 🟡 `todo` |
| `cobros:registrar` | ✅ | ✅ | ✅ | ❌ |

:::note[Por qué `ventas:corregir` no se hereda de `ventas:anular`]
Corregir una venta ([RN-VEN-16](/dominio/ventas/)) hace **dos** cosas: anula una
venta y registra otra **con la fecha de la primera**. Lo segundo esquiva el tope
de 90 días de [RN-VEN-14](/dominio/ventas/), que rige para todos cuando se carga
una venta vieja.

Colgarla de `ventas:anular` —que `pos` y `seller` tienen sobre lo propio—
convertiría la corrección en una puerta de atrás a ese tope, abierta desde el
mostrador. Es RN-ACC-02 en su forma menos obvia: la regla no es «cada ruta valida
su permiso», es «cada **acción** valida el suyo».

El override de fecha que RN-VEN-16 introdujo también pasa por el piso de
RN-VEN-14: `pos` o `seller` que alguna vez tuvieran `ventas:corregir` no
podrían usarlo como puerta de atrás para mover plata más allá de los 90 días,
porque el mismo 422 los frenaría.
:::

:::note[State machine de ventas — implementado en M2]
Las nuevas reglas `ventas:anular` (restringida a status pendiente),
`ventas:anular_verificada`, `ventas:verificar_pago` y
`ventas:gestionar_cuentas_pendientes` son consecuencia del state machine
completo de ventas (pago total → pendiente de verificación → verificado, pago
parcial → parcial_verificado con saldo, > 7 días → vencida). El state machine
en sí se implementa en M2; en M0 la matriz ya tiene las reglas declaradas
para que cuando llegue M2 estén listas.
:::

### Clientes

| Permiso | `admin` | `seller` | `pos` | `contador` |
| --- | :-: | :-: | :-: | :-: |
| `clientes:ver` | ✅ | ✅ | ✅ | 🟡 `todo` |
| `clientes:crear` | ✅ | ✅ | ✅ | ❌ |
| `clientes:verificar_documento` | ✅ | ✅ | ✅ | ❌ |
| `clientes:ocultar_seguimiento` | ✅ | ✅ | ✅ | ❌ |
| `clientes:editar` | ✅ | ❌ | ❌ | ❌ |
| `clientes:habilitar_credito` | ✅ | ❌ | ❌ | ❌ |

`clientes:ocultar_seguimiento` saca una fila de la lista de seguimientos a mano
— RN-CLI-18. **No borra al cliente ni toca un dato suyo**: solo decide a quién
no hay que llamar, y una venta nueva devuelve la fila a la lista por su cuenta.

Es una acción propia y no `clientes:editar` aunque las dos escriban. `editar`
cambia los datos de la ficha; esta no toca ninguno. Separarlas deja que la
bitácora conteste «quién sacó a este cliente de la lista» sin mezclarlo con las
correcciones de nombre y teléfono, que son casi todo `clientes:editar`.

La tienen los tres roles operativos porque quien recorre la lista marcando es
quien sabe que el local cerró o que el cliente se mudó. `contador` queda afuera
por lo mismo que en todo lo demás: es de solo lectura.

### Stock de producto

| Permiso | `admin` | `seller` | `pos` | `contador` |
| --- | :-: | :-: | :-: | :-: |
| `stock:ver` | ✅ | 🟡 `todo` | 🟡 `todo` | 🟡 `todo` |
| `stock:cargar_ruta` | ✅ `todo` | ❌ | ✅ `todo` | ❌ |
| `stock:ajustar` | ✅ | ❌ | 🟡 `cantidades` (con motivo) | ❌ |
| `stock:descartar` | ✅ | ❌ | ✅ | ❌ |
| `insumos:ver` | ✅ | ❌ | ✅ | 🟡 `todo` |
| `insumos:ajustar` | ✅ | ❌ | 🟡 `cantidades` (con motivo) | ❌ |

:::note[Cargar stock a ruta es solo del `pos`]
Confirmado en la sesión de M0: un usuario con **solo** rol `seller` no puede
cargar stock a una ruta (no tiene sentido — el seller no está en la planta).
Si el usuario tiene `["pos", "seller"]`, sí puede porque su rol `pos` lo
habilita.
:::

### Botellones — por cantidad

| Permiso | `admin` | `seller` | `pos` | `contador` |
| --- | :-: | :-: | :-: | :-: |
| `botellones:ver` | ✅ | ✅ | ✅ | 🟡 `todo` |
| `botellones:entregar` | ✅ | ❌ | ✅ | ❌ |
| `botellones:recibir_retorno` | ✅ | ❌ | ✅ | ❌ |
| `botellones:registrar` | ✅ | ❌ | ✅ | ❌ |
| `botellones:descartar` | ✅ | ❌ | ✅ (con motivo) | ❌ |

### Bases — por unidad identificada

| Permiso | `admin` | `seller` | `pos` | `contador` |
| --- | :-: | :-: | :-: | :-: |
| `bases:ver` | ✅ | ✅ | ✅ | 🟡 `todo` |
| `bases:prestar` | ✅ `todo` | ❌ | ✅ con cliente verificado | ❌ |
| `bases:retirar` | ✅ | ❌ | ✅ | ❌ |
| `bases:registrar` | ✅ | ❌ | ✅ | ❌ |
| `bases:descartar` | ✅ | ❌ | ✅ (con motivo) | ❌ |

:::note[Prestar base requiere cliente verificado]
Constraint de negocio ([RN-CLI-11](/dominio/clientes/)): el préstamo de una
base exige que el cliente haya pasado la verificación de documento. Vive en la
capa de servicio, no en la matriz — la matriz dice "puede prestar", el servicio
chequea "el cliente está verificado".
:::

:::note[Por qué son dos bloques y no uno]
Botellones y bases se rastrean con granularidad distinta
([Botellones y bases](/dominio/botellones-y-bases/)), así que sus operaciones no
son las mismas. `botellones:entregar` mueve una cantidad; `bases:prestar` asigna
una unidad concreta a una dirección concreta.

Colapsarlos en un `envases:*` genérico esconde justamente la diferencia que hace
falta modelar.
:::

### Producción y agua

| Permiso | `admin` | `seller` | `pos` | `contador` |
| --- | :-: | :-: | :-: | :-: |
| `produccion:ver` | ✅ | ❌ | ✅ | 🟡 `todo` |
| `produccion:registrar_cierre` | ✅ | ❌ | ✅ | ❌ |
| `tanques:ver` | ✅ | ❌ | ✅ | ❌ |
| `tanques:registrar_reposicion` | ✅ | ❌ | ✅ | ❌ |
| `tanques:ajustar` | ✅ | ❌ | ❌ | ❌ |
| `configuracion:equivalencias` | ✅ | ❌ | ✅ | ❌ |

:::tip[¿Quién registra el cierre de producción? — pregunta #8 cerrada]
La persona que opera la planta **es** el `pos`. El cierre de producción lo
registra `pos` directamente, sin pedir autorización a `admin`. Quedó resuelto
en la sesión del 18-ago-2026 y ya no hace falta tratarlo como abierto.
:::

### Proveedores y compras

| Permiso | `admin` | `seller` | `pos` | `contador` |
| --- | :-: | :-: | :-: | :-: |
| `proveedores:ver` | ✅ | ❌ | 🟡 `todo` | 🟡 `todo` |
| `proveedores:crear` | ✅ | ❌ | ❌ | ❌ |
| `proveedores:editar` | ✅ | ❌ | ❌ | ❌ |
| `compras:crear` | ✅ | ❌ | ✅ | ❌ |
| `compras:recibir` | ✅ `todo` | ❌ | ✅ solo si compra=pendiente y proveedor=activo | ❌ |

:::note[Recibir compra tiene precondiciones]
`pos` solo puede recibir una compra si está en estado `pendiente` y su
proveedor está `activo`. Es una validación de la capa de servicio
(chequea ambos antes de confirmar la recepción).
:::

### Gastos y tesorería

| Permiso | `admin` | `seller` | `pos` | `contador` |
| --- | :-: | :-: | :-: | :-: |
| `gastos:ver` | ✅ `todo` | ❌ | 🟡 solo caja menor | 🟡 `todo` |
| `gastos:crear` | ✅ `todo` | ❌ | 🟡 solo caja menor | ❌ |
| `gastos:registrar` | ✅ `todo` | ❌ | ❌ | ❌ |
| `gastos:anular` | ✅ `todo` | ❌ | ❌ | ❌ |
| `gastos:trasladar` | ✅ `todo` | ❌ | ❌ | ❌ |
| `cuentas:ver` | ✅ `todo` | ❌ | 🟡 solo caja menor | 🟡 `todo` |
| `cuentas:crear` | ✅ `todo` | ❌ | ❌ | ❌ |
| `cuentas:editar` | ✅ `todo` | ❌ | ❌ | ❌ |
| `cuentas:desactivar` | ✅ `todo` | ❌ | ❌ | ❌ |
| `conteos_de_caja:ver` | ✅ `todo` | ❌ | 🟡 solo caja menor | 🟡 `todo` |
| `conteos_de_caja:crear` | ✅ `todo` | ❌ | 🟡 solo caja menor | ❌ |
| `conteos_de_caja:aprobar` | ✅ `todo` | ❌ | ❌ | ❌ |

Qué es cada acción:

- `gastos:crear` — **solo el egreso** (el gasto).
- `gastos:registrar` — el **ingreso** y el **saldo inicial**: plata que entra.
- `gastos:trasladar` — mover plata entre cuentas **y anular ese traslado**
  ([RN-GAS-12](/dominio/gastos/)).
- `conteos_de_caja:aprobar` — el visto bueno del `admin` a un faltante de conteo de caja antes de
  que ajuste el libro.

:::note[«Los tres son verdad» — el tramo 2 partió el permiso]
El tramo 1 dejó todo M17 solo en `admin`. El negocio lo corrigió con tres
afirmaciones que valen a la vez: el `admin` opera todo, el **`contador` ve
cuentas, libro y conteos de caja sin registrar nada**, y el **`pos` registra en la caja
menor** — gastos chicos y el conteo de caja de su caja, el resto es del `admin`.

Por eso `gastos:crear`, que antes cubría el libro entero, quedó solo para el
egreso: plata que **entra** —un ingreso, un saldo inicial— es plata que alguien
declara que existe, y eso lo firma quien responde por toda la plata. El `pos`
puede gastar de su caja **sin tope**, mientras haya saldo
([RN-GAS-03](/dominio/gastos/)).
:::

:::caution[«Solo caja menor» es una restricción de servicio, no un alcance]
En la matriz ejecutable el `pos` tiene esos permisos con alcance `todo`: no hay
un alcance «por cuenta», y crearlo para un solo rol obligaría a la capa de datos
a traducirlo en todas las tablas. Igual que `con motivo`, lo aplica el servicio
de gastos ([RN-GAS-14](/dominio/gastos/)): el `pos` solo ve la caja menor en los
listados, y pedir otra cuenta es un 403 auditado como `denied`, idéntico al de un
permiso que falta.
:::

:::caution[Supuesto sin confirmar]
**Un usuario con `pos` y sin `admin` queda restringido a la caja menor aunque
además tenga `contador`.** Choca con la regla de que multi-rol es unión
([RN-ACC-01](#rn-acc-01--un-usuario-puede-tener-varios-roles-a-la-vez)): por la
unión, `pos` + `contador` vería todas las cuentas en lectura. Se eligió la
lectura literal del diseño (D1) por ser la más cerrada; hay que confirmarlo con
Mao.
:::

### Rutas

| Permiso | `admin` | `seller` | `pos` | `contador` |
| --- | :-: | :-: | :-: | :-: |
| `rutas:ver` | ✅ | 🟡 `propio` | 🟡 `todo` | 🟡 `todo` |
| `rutas:abrir` | ✅ | ✅ | ❌ | ❌ |
| `rutas:rendir` | ✅ | 🟡 `propio` | ❌ | ❌ |
| `rutas:cerrar_con_faltante` | ✅ | ❌ | ❌ | ❌ |

:::caution[El `pos` pasó de alcance `BODEGA` a `todo` — 22-ago-2026]
No es que se le hayan ampliado los permisos: **hay una sola bodega y el stock no
lleva columna de ubicación** ([RN-STK-01](/dominio/stock/)).

El alcance `BODEGA` exige esa columna. Sin ella, `scopeCondition` **lanza** —es
el fallo cerrado de [ADR-0005](/decisiones/0005-scopes-fail-closed/)— y el `pos`
recibiría un error en vez de ver el stock. Con una sola ubicación los dos
alcances significan lo mismo, y `todo` es el honesto.

`BODEGA` queda en el modelo de alcances **sin usar**, para cuando M8 traiga una
segunda ubicación. Un test verifica que ningún rol lo tenga asignado.
:::

:::note[`stock:cargar_ruta` es un permiso sin uso]
Sigue en la matriz, pero el modelo que lo justificaba —el `seller` saliendo con
producto— quedó descartado ([RN-STK-01](/dominio/stock/)).

Hoy es **inerte**: ningún endpoint lo verifica, así que no concede nada. Se
decide junto con M8, cuando se retome [Rutas](/dominio/rutas/).
:::

### Administración

:::note[Los cuatro roles leen el catálogo, uno solo lo edita]
`productos:ver` lo tienen todos —un `pos` que no ve precios no puede vender— y
la escritura es exclusiva de `admin` ([RN-CAT-06](/dominio/productos/)).

El precio es la variable más sensible del negocio: un `pos` que pudiera editarlo
volvería inútil todo el sistema de descuentos con piso, porque bajaría el precio
en vez de pedir un código.
:::

| Permiso | `admin` | `seller` | `pos` | `contador` |
| --- | :-: | :-: | :-: | :-: |
| `productos:ver` | ✅ | ✅ | ✅ | 🟡 `todo` |
| `productos:crear` | ✅ | ❌ | ❌ | ❌ |
| `productos:editar` | ✅ | ❌ | ❌ | ❌ |
| `productos:editar_precios` | ✅ | ❌ | ❌ | ❌ |
| `productos:desactivar` | ✅ | ❌ | ❌ | ❌ |
| `usuarios:*` | ✅ | ❌ | ❌ | ❌ |
| `auditoria:ver` | ✅ `todo` | ❌ | ❌ | ✅ `todo` (read-only) |
| `reportes:operativos` | ✅ | ❌ | 🟡 `prep` | ✅ |
| `reportes:financieros` | ✅ | ❌ | ❌ | ✅ |
| `reportes:descargar_pdf` | ✅ | ❌ | 🟡 `operativos` | ✅ |
| `configuracion:*` | ✅ | ❌ | ❌ | ❌ |

:::note[Auditoría consultable desde M0]
`auditoria:ver` se implementa en M0 como parte del módulo de Auth + RBAC: el
admin puede consultar el log completo, el contador tiene acceso read-only para
descargar reportes. La UI vive en `/admin/auditoria` y `/contador/auditoria`.
El PDF export y las agregaciones van en M13.
:::

---

## La consecuencia de tener `admin` con super-poderes

Con este modelo, **`admin` concentra las funciones de control sensibles**:
ajusta stock, anula ventas, cambia precios, descarta botellones y bases, y
administra usuarios. Ningún otro rol puede tocar nada de esto.

Eso es perfectamente razonable en una operación chica, sobre todo porque **el
dueño es el único `admin`** y vive en otra ciudad (viaja a Tasajera cada cierto
tiempo). Pero hay que decirlo en voz alta:

:::danger[Sin separación de funciones, la auditoría es el único control]
En un sistema con más roles, el control sería estructural: quien vende no
podría ajustar el stock, así que no podría tapar un faltante.

Acá no existe esa barrera. `admin` puede hacerlo todo y corregir la evidencia
de haberlo hecho. Lo único que queda en pie es el **registro de auditoría**
([RN-ACC-04](#rn-acc-04--toda-acción-sensible-queda-auditada)).

**El rol `contador` no resuelve esto**, pero ayuda: alguien externo mira la
información sin poder modificarla, y cada descarga de reporte PDF queda en el
log. La auditoría gana un testigo.
:::

---

## Reglas de acceso

### RN-ACC-01 — Un usuario puede tener varios roles a la vez

**Estado:** ✅ Confirmada — cerrá la pregunta #13 de
[Qué falta preguntar](/empezar/pendientes/).

Un usuario puede tener **N roles** asignados a la vez, configurado por `admin`.
Hoy el operario de planta tiene solo `pos`; una futura persona híbrida podría
tener `["pos", "seller"]`.

**Por qué:** la operación futura de Aquazaku puede incluir personas que
atiendan mostrador y salgan a ruta según el día. Prohibirlo en el modelo
implica crear dos usuarios para la misma persona — feo y propenso a errores.

:::tip[Multi-rol NO es lo mismo que UI multi-rol]
El usuario puede tener permisos de `pos` y `seller`. Pero la app muestra los
módulos según el contexto y el rol ejercido: en mobile, por defecto se ocultan
los módulos de `pos`. Ver la sección "Multi-rol por usuario" arriba.
:::

---

### RN-ACC-02 — La UI oculta, la API prohíbe

**Estado:** ✅ Confirmada *(decisión técnica)*

El permiso se valida **siempre** en el servidor. Que el frontend no muestre el
botón es comodidad para el usuario, no seguridad.

**Por qué:** ocultar un botón no impide llamar al endpoint. Toda validación que
viva únicamente en el cliente ya está rota, solo que todavía no lo sabés.

:::danger[No negociable]
Un endpoint sin verificación de permiso en el servidor es un endpoint público,
sin importar cómo se vea la pantalla. Y con `seller` operando desde una app
mobile —que es un cliente que no controlás— esto no es teoría.
:::

---

### RN-ACC-03 — El alcance se aplica en la capa de datos

**Estado:** ✅ Confirmada *(decisión técnica)*

El filtro por alcance (`propio`, `ruta`, `todo`) se aplica en un único lugar del
acceso a datos, no repetido endpoint por endpoint.

**Por qué:** repetir el filtro garantiza que algún día falte en uno. Y ese uno
va a ser el de reportes.

---

### RN-ACC-04 — Toda acción sensible queda auditada

**Estado:** ✅ Confirmada (sesión M0 del 19-ago-2026)

Anulaciones, ajustes de stock, bajas de botellones y bases, préstamo y retiro de
bases, cambios de precio, habilitación de crédito y cierres con faltante
registran **quién, cuándo, bajo qué rol y por qué**. La consulta de la
auditoría es accesible desde la UI por admin (vista completa) y contador
(read-only para temas impositivos/DIAN).

**Por qué:** con `admin` concentrando todo el poder de corrección, la auditoría
es el único mecanismo de control que queda. Todas las reglas de inmutabilidad
del dominio ([RN-VEN-02](/dominio/ventas/), [RN-RUT-04](/dominio/rutas/))
dependen de que exista. La consulta UI cierra el ciclo: sin forma de ver la
auditoría, no es control, es solo un log oculto.

**Implementación:** `audit_log` append-only (REVOKE + trigger en Postgres),
escritura automática desde `authz/middleware.ts` (allow/deny) y desde la capa
de servicio de cada módulo (acciones sensibles). La UI vive en
`/admin/auditoria` y `/contador/auditoria` con filtros por usuario, módulo,
acción y rango de fechas. Detalles en
[ADR-0001](/decisiones/0001-stack-m0) y
[spec de M0](/superpowers/specs/2026-08-19-auth-rbac-design).

Desde el **10-oct-2026**, cada una de estas acciones escribe su fila **dentro de
la transacción que hace el cambio**, como decidió
[ADR-0007](/decisiones/0007-auditoria-bloqueante/): si la bitácora no se puede
escribir, la acción no ocurre. Lo vigila un guardián estructural
(`audit/__tests__/auditoria-transaccional.test.ts`) que falla cuando alguien
escribe la próxima acción sensible del lado equivocado.

:::note[Qué alcanza «cambios de precio» y «ajustes de stock» — 10-oct-2026]
Las dos frases de esta regla se podían leer de dos maneras, y Aquazaku decidió
cuál vale:

| La regla dice | Alcanza a | No alcanza a |
| --- | --- | --- |
| «cambios de precio» | el **catálogo**: la lista con la que se vende a todo el mundo | cobrar distinto en una venta suelta, que es una decisión de mostrador |
| «ajustes de stock» | el **producto terminado** y los insumos, que se cuentan | el ajuste del parque de **botellones**, que corrige un conteo de envases |

Dos acciones más quedaron del lado no bloqueante por la misma decisión: crear o
desactivar un **código de descuento**, y la **reposición de agua** de la red —que
además no tiene cantidad que auditar, porque no hay medidor
([RN-PRD-11](/dominio/produccion/))—.

Y una se agregó: **corregir una venta** es sensible, porque anula y reemplaza.
Es una anulación con otro nombre, y las anulaciones ya estaban en la lista.

**Por qué queda escrito acá y no solo en el código:** quien lee «cambios de
precio» sin esta aclaración concluye lo contrario de lo que se decidió. El
criterio fue uno solo: sensible significa que si la bitácora falla, **la persona
ve un error y no pasó nada**. Donde ese costo se paga de buena gana —porque el
rastro vale más que la disponibilidad— la acción es sensible; donde frenaría el
mostrador sin que haya plata ni activos en juego, no.
:::

---

### RN-ACC-05 — Un usuario no se borra, se desactiva

**Estado:** 🟡 Supuesto

Un usuario con historial se desactiva y pierde el acceso, pero sus registros
mantienen la referencia a él.

**Por qué:** borrar al usuario deja huérfanas todas las ventas que registró.

---

### RN-ACC-06 — Siempre tiene que quedar un administrador activo

**Estado:** ✅ Confirmada (implementación de M0, 20-ago-2026)

El sistema **rechaza** cualquier operación que dejaría cero administradores
activos:

- quitarle el rol `admin` al único que lo tiene,
- desactivar al único administrador activo.

Un administrador **desactivado no cuenta** como respaldo: si contara, el sistema
quedaría en manos de una cuenta que no puede entrar.

**Por qué:** hoy el dueño es el único `admin`
([ver arriba](#la-consecuencia-de-tener-admin-con-super-poderes)). Sin esta
regla, un click de más en la pantalla de usuarios —la que existe justamente para
editar usuarios— lo deja sin el rol, y **nadie queda con permiso para
devolvérselo**. El sistema pasa a ser inadministrable y solo se recupera
metiendo mano directamente en la base de datos.

No es un escenario rebuscado. Es el error más fácil de cometer en esa pantalla.

**Cómo se comporta:** la API responde `409` con el código `ULTIMO_ADMIN` y un
mensaje que dice qué hacer ("asignale el rol admin a otra persona antes"). El
intento fallido **queda auditado**: alguien tratando de quitarse el rol admin es
exactamente el tipo de cosa que hay que poder ver después.

**Qué NO hace:** no impide que un admin se quite el rol a sí mismo si hay otro
administrador activo. Delegar y salir es una operación legítima.

---

### RN-ACC-07 — Un cambio de roles hace efecto en el acto

**Estado:** ✅ Confirmada (implementación de M0, 20-ago-2026)

Cuando un admin le cambia los roles a alguien, el cambio rige **desde el
siguiente request**, sin necesidad de que la persona vuelva a iniciar sesión. Y
sin cerrarle la sesión: sigue trabajando, con los permisos nuevos.

**Por qué:** los roles se congelan dentro de la sesión al iniciar sesión
([RN-ACC-01](#rn-acc-01--un-usuario-puede-tener-varios-roles-a-la-vez)), que es
lo que evita consultar la base en cada request. Sin actualizarlos al cambiarlos,
quitarle el rol `admin` a alguien lo dejaría administrando **siete días más**,
hasta que le venza la sesión.

**Por qué no se cierra la sesión:** cerrarla también resolvería el problema, pero
echaría a la persona del sistema cada vez que un admin le toca un rol. Un trámite
administrativo no debería interrumpirle el trabajo a nadie.

**Excepción:** desactivar a un usuario **sí** le cierra las sesiones. Ahí no hay
trabajo que preservar.

---

### RN-ACC-08 — Nadie puede ver la contraseña de nadie

**Estado:** ✅ Confirmada (26-ago-2026)

Ni el administrador. **Ni el rootadmin.** No es una restricción de permisos: el
sistema **no tiene** la contraseña de nadie.

`accounts.password` guarda un **hash argon2id**, que es una función de una sola
vía: sirve para verificar un intento, no para reconstruir el original. Mostrar
«la contraseña registrada» exigiría dejar de hashear y guardarlas de forma
recuperable.

**Por qué no se haría aunque se pudiera, y es una razón de Aquazaku:** si existe
alguien que puede leer esas claves, el `audit_log` deja de probar nada.
«pos@aquazaku.com anuló esta venta» pasaría a significar «alguien que sabía esa
clave lo hizo», y esa lista incluye a quien puede leerlas. Cualquiera podría
decir «yo no fui» y tendría razón.

El módulo de auditoría —la pieza más cara del sistema— quedaría decorativo.

Y hay algo práctico: la gente reusa contraseñas. Una filtración no expondría el
acceso a Aquazaku, expondría el correo y el banco de ocho personas.

#### Lo que sí resuelve el problema real

El problema que motivó el pedido es legítimo: **que nadie dependa del correo para
volver a entrar.** Son ocho personas en Campo de la Cruz y no todas tienen correo
a mano.

Se resuelve con **restablecimiento en persona**: el admin genera una temporal, la
ve **una sola vez** en pantalla, se la dice de viva voz, y `mustChangePassword`
obliga a cambiarla al entrar. El admin **nunca conoce la contraseña final**, así
que la auditoría sigue valiendo.

La auditoría registra **el hecho, no el valor**: quién restableció, sobre quién y
cuándo. Guardar la temporal en la bitácora la volvería permanente y legible por
más gente que la que la necesita.

:::caution[La fricción que queda, y no es el concepto]
La temporal se genera hoy como **10 caracteres aleatorios** —`Yew6FHj7yp`— sin
símbolos ni caracteres ambiguos. Dictarla por encima de un mostrador y que del
otro lado se tipee en un teléfono es donde la gente se traba.

Está sin resolver: la salida propuesta es una temporal **decible**, del estilo
`paca-verde-38`, que conserva el mismo mecanismo.
:::

## Preguntas abiertas

- ¿`pos` vende contra el stock de bodega directamente, o el punto de venta tiene
  su propia ubicación de stock?
- ¿Hay más de un punto de venta?
