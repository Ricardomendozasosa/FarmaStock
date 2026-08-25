# DER lógico v0.1 — FarmaStock 360

## Convenciones
- PK = clave primaria
- FK = clave foránea
- UQ = unicidad
- NN = obligatorio (NOT NULL explícito en el esquema)
- Un atributo sin ninguna etiqueta es opcional (permite NULL); si tiene DEFAULT pero no NOT NULL, se anota entre paréntesis.

## roles
PK id_rol
NN, UQ nombre
descripcion
estado (default TRUE)

## usuarios
PK id_usuario
FK, NN id_rol -> roles.id_rol
NN, UQ username
NN password_hash
NN nombre_completo
estado (default TRUE)
fecha_creacion (default CURRENT_TIMESTAMP)

## categorias
PK id_categoria
NN, UQ nombre
descripcion
estado (default TRUE)

## proveedores
PK id_proveedor
NN, UQ nit_documento
NN nombre_razon_social
telefono
email
direccion
estado (default TRUE)

## productos
PK id_producto
FK, NN id_categoria -> categorias.id_categoria
NN, UQ codigo_barras
NN nombre
descripcion_corta
NN precio_venta_base
NN stock_minimo (default 0)
estado (default TRUE)

## compras
PK id_compra
FK, NN id_proveedor -> proveedores.id_proveedor
FK, NN id_usuario_almacen -> usuarios.id_usuario
NN nro_factura_proveedor
NN fecha_emision
fecha_recepcion (default CURRENT_TIMESTAMP)
NN total_compra
estado_recepcion (default 'Completado')

## detalle_compras
PK id_detalle_compra
FK, NN id_compra -> compras.id_compra
FK, NN id_producto -> productos.id_producto
NN cantidad_esperada
NN cantidad_recibida
NN precio_unitario_compra
NN subtotal

## lotes
PK id_lote
FK, NN id_producto -> productos.id_producto
FK id_detalle_compra -> detalle_compras.id_detalle_compra (opcional, permite NULL)
NN codigo_lote_fabricante
NN fecha_vencimiento
NN stock_actual
estado_lote (default 'Activo')

## movimientos_inventario
PK id_movimiento
FK, NN id_lote -> lotes.id_lote
FK, NN id_usuario -> usuarios.id_usuario
NN tipo_movimiento
NN cantidad_afectada
NN stock_resultante
fecha_movimiento (default CURRENT_TIMESTAMP)
motivo_referencia

## ventas
PK id_venta
FK, NN id_usuario_cajero -> usuarios.id_usuario
NN, UQ nro_comprobante
fecha_venta (default CURRENT_TIMESTAMP)
NN total_venta
estado (default 'Completada')

## detalle_ventas
PK id_detalle_venta
FK, NN id_venta -> ventas.id_venta
FK, NN id_lote -> lotes.id_lote
NN cantidad_vendida
NN precio_unitario_venta
NN subtotal

## devoluciones
PK id_devolucion
FK, NN id_venta -> ventas.id_venta
FK, NN id_usuario_autoriza -> usuarios.id_usuario
fecha_devolucion (default CURRENT_TIMESTAMP)
NN motivo_general
NN total_reembolsado

## detalle_devoluciones
PK id_detalle_devolucion
FK, NN id_devolucion -> devoluciones.id_devolucion
FK, NN id_detalle_venta -> detalle_ventas.id_detalle_venta
NN cantidad_devuelta
NN estado_producto_devuelto

## logs_auditoria
PK id_log
FK, NN id_usuario -> usuarios.id_usuario
NN accion_realizada
tabla_afectada
id_registro_afectado
descripcion_cambio
fecha_hora (default CURRENT_TIMESTAMP)
ip_origen

## Relaciones
1. roles 1 ---- N usuarios
2. categorias 1 ---- N productos
3. proveedores 1 ---- N compras
4. usuarios 1 ---- N compras (como usuario_almacen)
5. compras 1 ---- N detalle_compras
6. productos 1 ---- N detalle_compras
7. productos 1 ---- N lotes
8. detalle_compras 1 ---- N lotes (relación opcional, FK nullable)
9. lotes 1 ---- N movimientos_inventario
10. usuarios 1 ---- N movimientos_inventario
11. usuarios 1 ---- N ventas (como usuario_cajero)
12. ventas 1 ---- N detalle_ventas
13. lotes 1 ---- N detalle_ventas
14. ventas 1 ---- N devoluciones
15. usuarios 1 ---- N devoluciones (como usuario_autoriza)
16. devoluciones 1 ---- N detalle_devoluciones
17. detalle_ventas 1 ---- N detalle_devoluciones
18. usuarios 1 ---- N logs_auditoria

## Reglas que afectan el modelo
- RN-01: todo usuario debe operar bajo un único rol vigente -> decisión: FK `usuarios.id_rol` NOT NULL, sin ON DELETE CASCADE (no se elimina un rol con usuarios activos).
- RN-02: el código de barras identifica un producto de forma única en toda la farmacia -> decisión: UQ sobre `productos.codigo_barras`.
- RN-03: el NIT/documento identifica a un proveedor de forma única -> decisión: UQ sobre `proveedores.nit_documento`.
- RN-04: un lote puede existir sin provenir de una compra formal registrada (ej. carga inicial de stock) -> decisión: FK `lotes.id_detalle_compra` opcional (NULL permitido).
- RN-05: cada línea vendida debe trazar el lote físico exacto despachado, no solo el producto genérico -> decisión: FK `detalle_ventas.id_lote` NOT NULL, en vez de referenciar `productos`.
- RN-06: el número de comprobante de venta debe identificar la venta de forma única -> decisión: UQ sobre `ventas.nro_comprobante`.
- RN-07: una venta puede tener más de una devolución (ej. devoluciones parciales en distintas fechas) -> decisión: FK `devoluciones.id_venta` sin restricción de unicidad, cardinalidad 1:N.
- RN-08: toda acción relevante del sistema debe quedar asociada a un usuario identificable, incluso si luego se inactiva -> decisión: FK `logs_auditoria.id_usuario` NOT NULL; se recomienda no permitir DELETE físico de usuarios, solo `estado = FALSE`.
- RN-09: la factura de un proveedor no debería cargarse dos veces -> decisión pendiente: agregar UQ compuesta (id_proveedor, nro_factura_proveedor) en `compras` (no implementada aún en el esquema actual).
- RN-10: el código de lote del fabricante solo es único dentro de un mismo producto, no globalmente -> decisión pendiente: agregar UQ compuesta (id_producto, codigo_lote_fabricante) en `lotes` (no implementada aún en el esquema actual).
- RN-15: varias columnas de estado y fecha (`estado`, `estado_recepcion`, `estado_lote`, `fecha_recepcion`, `fecha_movimiento`, `fecha_venta`, `fecha_devolucion`, `fecha_hora`) tienen `DEFAULT` pero **no** `NOT NULL` en el esquema actual -> decisión pendiente: evaluar si conviene agregar `NOT NULL` explícito para que no puedan quedar en blanco por error de la aplicación (actualmente technically lo permiten, aunque el `DEFAULT` cubra el caso normal de inserción).