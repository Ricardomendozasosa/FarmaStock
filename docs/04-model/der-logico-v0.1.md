# DER lógico v0.1 — FarmaStock 360

## Convenciones
- PK = clave primaria
- FK = clave foránea
- UQ = unicidad
- NN = obligatorio

## roles
PK id_rol
NN nombre
UQ nombre
NN estado

## usuarios
PK id_usuario
FK id_rol -> roles.id_rol
NN id_rol
UQ username
NN username
NN password_hash
NN nombre_completo
NN estado

## categorias
PK id_categoria
NN nombre
UQ nombre
NN estado

## proveedores
PK id_proveedor
UQ nit_documento
NN nit_documento
NN nombre_razon_social
NN estado

## productos
PK id_producto
FK id_categoria -> categorias.id_categoria
NN id_categoria
UQ codigo_barras
NN codigo_barras
NN nombre
NN precio_venta_base
NN stock_minimo
NN estado

## compras
PK id_compra
FK id_proveedor -> proveedores.id_proveedor
FK id_usuario_almacen -> usuarios.id_usuario
NN id_proveedor
NN id_usuario_almacen
NN nro_factura_proveedor
NN fecha_emision
NN total_compra
NN estado_recepcion

## detalle_compras
PK id_detalle_compra
FK id_compra -> compras.id_compra
FK id_producto -> productos.id_producto
NN id_compra
NN id_producto
NN cantidad_esperada
NN cantidad_recibida
NN precio_unitario_compra
NN subtotal

## lotes
PK id_lote
FK id_producto -> productos.id_producto
FK id_detalle_compra -> detalle_compras.id_detalle_compra (opcional)
NN id_producto
NN codigo_lote_fabricante
NN fecha_vencimiento
NN stock_actual
NN estado_lote

## movimientos_inventario
PK id_movimiento
FK id_lote -> lotes.id_lote
FK id_usuario -> usuarios.id_usuario
NN id_lote
NN id_usuario
NN tipo_movimiento
NN cantidad_afectada
NN stock_resultante

## ventas
PK id_venta
FK id_usuario_cajero -> usuarios.id_usuario
NN id_usuario_cajero
UQ nro_comprobante
NN nro_comprobante
NN total_venta
NN estado

## detalle_ventas
PK id_detalle_venta
FK id_venta -> ventas.id_venta
FK id_lote -> lotes.id_lote
NN id_venta
NN id_lote
NN cantidad_vendida
NN precio_unitario_venta
NN subtotal

## devoluciones
PK id_devolucion
FK id_venta -> ventas.id_venta
FK id_usuario_autoriza -> usuarios.id_usuario
NN id_venta
NN id_usuario_autoriza
NN motivo_general
NN total_reembolsado

## detalle_devoluciones
PK id_detalle_devolucion
FK id_devolucion -> devoluciones.id_devolucion
FK id_detalle_venta -> detalle_ventas.id_detalle_venta
NN id_devolucion
NN id_detalle_venta
NN cantidad_devuelta
NN estado_producto_devuelto

## logs_auditoria
PK id_log
FK id_usuario -> usuarios.id_usuario
NN id_usuario
NN accion_realizada
NN fecha_hora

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