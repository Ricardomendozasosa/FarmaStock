# FarmaStock 360 — Modelo relacional v0.1

## 1. Fuente
- Proyecto oficial: FarmaStock 360
- Modelo conceptual base: model-conceptual-v0.1.md
- Flujo crítico utilizado: recepción de mercadería (Compra → Detalle de Compra → Lote) y venta con trazabilidad de lote (Venta → Detalle de Venta → Lote → Movimiento de Inventario)

> **Nota:** al igual que el modelo conceptual, este modelo relacional fue reconstruido a partir del script DDL ya implementado en PostgreSQL. Las decisiones de PK/FK, NULL/NOT NULL y UNIQUE ya están tomadas en el esquema físico; aquí se documentan y justifican para dejar trazabilidad, y se marcan en la sección 9 los puntos que convendría revisar o ajustar.

## 2. Criterios de transformación
- Relaciones 1:N: FK en el lado N.
- Relaciones N:M: tabla puente. *(No se detectaron relaciones N:M puras; todas fueron resueltas de antemano con entidades asociativas — ver sección 5).*
- Opcionalidad registrada antes de decidir NULL/NOT NULL.
- Claves naturales relevantes registradas como candidatas a UNIQUE.

## 3. Tablas candidatas núcleo

### roles
Propósito: cada fila es un perfil de acceso que puede asignarse a uno o más usuarios.
- id_rol [PK]
- nombre
- descripcion
- estado

### usuarios
Propósito: cada fila es una persona que opera el sistema (autentica, compra, vende, autoriza devoluciones, genera auditoría).
- id_usuario [PK]
- id_rol [FK -> roles.id_rol]
- username
- password_hash
- nombre_completo
- estado
- fecha_creacion

### categorias
Propósito: cada fila es una clasificación bajo la que se agrupan productos.
- id_categoria [PK]
- nombre
- descripcion
- estado

### proveedores
Propósito: cada fila es un tercero externo al que se le compran productos.
- id_proveedor [PK]
- nit_documento
- nombre_razon_social
- telefono
- email
- direccion
- estado

### productos
Propósito: cada fila es un ítem del catálogo comercializable, independiente de sus existencias físicas.
- id_producto [PK]
- id_categoria [FK -> categorias.id_categoria]
- codigo_barras
- nombre
- descripcion_corta
- precio_venta_base
- stock_minimo
- estado

### compras
Propósito: cada fila es un evento de recepción de mercadería enviada por un proveedor.
- id_compra [PK]
- id_proveedor [FK -> proveedores.id_proveedor]
- id_usuario_almacen [FK -> usuarios.id_usuario]
- nro_factura_proveedor
- fecha_emision
- fecha_recepcion
- total_compra
- estado_recepcion

### detalle_compras
Propósito: cada fila es una línea de producto dentro de una compra, con cantidad esperada vs. recibida.
- id_detalle_compra [PK]
- id_compra [FK -> compras.id_compra]
- id_producto [FK -> productos.id_producto]
- cantidad_esperada
- cantidad_recibida
- precio_unitario_compra
- subtotal

### lotes
Propósito: cada fila es una partida física concreta de un producto, con su propio vencimiento y stock disponible.
- id_lote [PK]
- id_producto [FK -> productos.id_producto]
- id_detalle_compra [FK -> detalle_compras.id_detalle_compra] (opcional)
- codigo_lote_fabricante
- fecha_vencimiento
- stock_actual
- estado_lote

### movimientos_inventario
Propósito: cada fila es un movimiento (entrada, salida o ajuste) de stock sobre un lote específico; conforma el kardex.
- id_movimiento [PK]
- id_lote [FK -> lotes.id_lote]
- id_usuario [FK -> usuarios.id_usuario]
- tipo_movimiento
- cantidad_afectada
- stock_resultante
- fecha_movimiento
- motivo_referencia

### ventas
Propósito: cada fila es un evento de venta a un cliente (no identificado en este esquema).
- id_venta [PK]
- id_usuario_cajero [FK -> usuarios.id_usuario]
- nro_comprobante
- fecha_venta
- total_venta
- estado

### detalle_ventas
Propósito: cada fila es una línea vendida dentro de una venta, asociada al lote físico exacto que se despachó.
- id_detalle_venta [PK]
- id_venta [FK -> ventas.id_venta]
- id_lote [FK -> lotes.id_lote]
- cantidad_vendida
- precio_unitario_venta
- subtotal

### devoluciones
Propósito: cada fila es un evento de reverso (total o parcial) de una venta.
- id_devolucion [PK]
- id_venta [FK -> ventas.id_venta]
- id_usuario_autoriza [FK -> usuarios.id_usuario]
- fecha_devolucion
- motivo_general
- total_reembolsado

### detalle_devoluciones
Propósito: cada fila es una línea devuelta, vinculada a la línea de venta original.
- id_detalle_devolucion [PK]
- id_devolucion [FK -> devoluciones.id_devolucion]
- id_detalle_venta [FK -> detalle_ventas.id_detalle_venta]
- cantidad_devuelta
- estado_producto_devuelto

### logs_auditoria
Propósito: cada fila es una acción registrada de un usuario sobre alguna tabla del sistema, con fines de trazabilidad.
- id_log [PK]
- id_usuario [FK -> usuarios.id_usuario]
- accion_realizada
- tabla_afectada
- id_registro_afectado
- descripcion_cambio
- fecha_hora
- ip_origen

## 4. Relaciones

- roles 1:N usuarios — justificación: RN-01 (todo usuario tiene un único rol vigente)
- categorias 1:N productos — justificación: RN-02 (todo producto pertenece a una única categoría)
- proveedores 1:N compras — justificación: RF-01 (registrar recepciones por proveedor)
- usuarios 1:N compras (como usuario_almacen) — justificación: RF-01 (trazar quién recibió la mercadería)
- compras 1:N detalle_compras — justificación: RF-01 (una compra puede traer varios productos)
- productos 1:N detalle_compras — justificación: RF-01 (un producto puede comprarse en varias compras)
- productos 1:N lotes — justificación: RN-03 (un producto puede tener múltiples lotes con distinto vencimiento)
- detalle_compras 1:N lotes (opcional) — justificación: RN-04 (trazar el origen de compra de un lote, cuando exista)
- lotes 1:N movimientos_inventario — justificación: RF-02 (kardex por lote)
- usuarios 1:N movimientos_inventario — justificación: RF-02 (trazar quién generó cada movimiento)
- usuarios 1:N ventas (como usuario_cajero) — justificación: RF-03 (trazar quién atendió la venta)
- ventas 1:N detalle_ventas — justificación: RF-03 (una venta puede incluir varios productos/lotes)
- lotes 1:N detalle_ventas — justificación: RF-03/RN-05 (trazabilidad de qué lote exacto se vendió)
- ventas 1:N devoluciones — justificación: RF-04 (una venta puede tener más de una devolución, ej. parciales en distintas fechas)
- usuarios 1:N devoluciones (como usuario_autoriza) — justificación: RF-04 (control de quién autoriza)
- devoluciones 1:N detalle_devoluciones — justificación: RF-04 (una devolución puede incluir varias líneas)
- detalle_ventas 1:N detalle_devoluciones — justificación: RF-04 (una línea vendida puede tener registros de devolución asociados)
- usuarios 1:N logs_auditoria — justificación: RN-06 (toda acción auditada queda vinculada a un usuario)

## 5. Relaciones N:M
No se identificaron relaciones N:M puras en el esquema. Las que conceptualmente podrían parecer N:M ya fueron resueltas con anterioridad mediante entidades asociativas con atributos propios:

- productos N:M compras → resuelto en **detalle_compras** — atributos propios de la relación: cantidad_esperada, cantidad_recibida, precio_unitario_compra, subtotal
- lotes N:M ventas → resuelto en **detalle_ventas** — atributos propios de la relación: cantidad_vendida, precio_unitario_venta, subtotal
- devoluciones N:M detalle_ventas → resuelto en **detalle_devoluciones** — atributos propios de la relación: cantidad_devuelta, estado_producto_devuelto

## 6. Claves naturales / UNIQUE candidatas

- roles.nombre — nombre de rol único, ya declarado UNIQUE en el esquema
- usuarios.username — nombre de usuario único, ya declarado UNIQUE en el esquema
- categorias.nombre — nombre de categoría único, ya declarado UNIQUE en el esquema
- proveedores.nit_documento — identificador fiscal único, ya declarado UNIQUE en el esquema
- productos.codigo_barras — identificador comercial único, ya declarado UNIQUE en el esquema
- ventas.nro_comprobante — folio único de venta, ya declarado UNIQUE en el esquema
- (compras.id_proveedor, compras.nro_factura_proveedor) — candidata a UNIQUE compuesta; actualmente **no** está implementada en el esquema (ver D-01 en sección 9). Evitaría cargar dos veces la misma factura de un mismo proveedor.
- (lotes.id_producto, lotes.codigo_lote_fabricante) — candidata a UNIQUE compuesta; actualmente **no** está implementada en el esquema (ver D-02). El código de lote del fabricante debería ser único por producto.

## 7. Opcionalidad

- usuarios.id_rol — obligatoria (NOT NULL) — todo usuario debe tener un rol para operar en el sistema.
- productos.id_categoria — obligatoria (NOT NULL) — todo producto se cataloga bajo una categoría.
- compras.id_proveedor / compras.id_usuario_almacen — obligatorias (NOT NULL) — no se admite una compra sin proveedor ni sin responsable de recepción.
- detalle_compras.id_compra / detalle_compras.id_producto — obligatorias (NOT NULL) — un detalle no existe sin su compra ni sin el producto referenciado.
- lotes.id_producto — obligatoria (NOT NULL) — un lote siempre pertenece a un producto.
- lotes.id_detalle_compra — **opcional** (NULL permitido) — permite dar de alta lotes sin una compra formal registrada (ej. carga inicial de stock, ajustes manuales).
- movimientos_inventario.id_lote / id_usuario — obligatorias (NOT NULL) — todo movimiento debe estar vinculado a un lote y a quien lo ejecuta.
- ventas.id_usuario_cajero — obligatoria (NOT NULL) — toda venta requiere un cajero responsable.
- detalle_ventas.id_venta / id_lote — obligatorias (NOT NULL) — una línea de venta no existe sin su venta ni sin el lote despachado.
- devoluciones.id_venta / id_usuario_autoriza — obligatorias (NOT NULL) — toda devolución debe referenciar la venta original y a quien la autoriza.
- detalle_devoluciones.id_devolucion / id_detalle_venta — obligatorias (NOT NULL) — una línea de devolución no existe sin su devolución ni sin la línea de venta original.
- logs_auditoria.id_usuario — obligatoria (NOT NULL) — todo log queda vinculado a un usuario ejecutor.

## 8. Reglas iniciales de integridad

- RI-01: `usuarios.id_rol` siempre debe apuntar a un rol existente y, preferentemente, con `estado = TRUE`.
- RI-02: `productos.codigo_barras` es único en todo el sistema (restricción física ya existente).
- RI-03: `proveedores.nit_documento` es único en todo el sistema (restricción física ya existente).
- RI-04: `detalle_compras.cantidad_recibida` puede ser distinta de `cantidad_esperada`; esta diferencia debe quedar reflejada también en algún `movimientos_inventario` o reporte de discrepancias (regla de negocio, no impuesta por FK).
- RI-05: `lotes.stock_actual` debe mantenerse consistente con la suma acumulada de `movimientos_inventario.cantidad_afectada` para ese lote (regla de negocio, se recomienda trigger o procedimiento almacenado).
- RI-06: `ventas.nro_comprobante` es único en todo el sistema (restricción física ya existente).
- RI-07: la suma de `detalle_devoluciones.cantidad_devuelta` para un mismo `id_detalle_venta` no debería superar `detalle_ventas.cantidad_vendida` (regla de negocio, no impuesta por el esquema actual — ver D-03).
- RI-08: toda baja de stock por venta (`detalle_ventas`) debería generar automáticamente un `movimientos_inventario` de tipo salida sobre el lote correspondiente (regla de negocio de consistencia, no impuesta por FK).
- RI-09: toda devolución que reintegra producto a stock debería generar un `movimientos_inventario` de tipo entrada/ajuste sobre el lote correspondiente (regla de negocio, no impuesta por FK).

## 9. Decisiones pendientes

- D-01: evaluar agregar UNIQUE compuesta (id_proveedor, nro_factura_proveedor) en `compras` para evitar duplicar la carga de una misma factura de un proveedor.
- D-02: evaluar agregar UNIQUE compuesta (id_producto, codigo_lote_fabricante) en `lotes`, ya que el código de lote del fabricante solo es único dentro de un mismo producto, no globalmente.
- D-03: definir mecanismo (trigger, procedimiento, o validación en aplicación) que impida que `detalle_devoluciones.cantidad_devuelta` acumulada supere `detalle_ventas.cantidad_vendida`.
- D-04: definir catálogo cerrado de valores permitidos para `movimientos_inventario.tipo_movimiento` (actualmente texto libre `VARCHAR(50)`); se sugiere migrar a una tabla de catálogo o un `CHECK`/ENUM.
- D-05: definir catálogo cerrado de valores permitidos para `detalle_devoluciones.estado_producto_devuelto` (actualmente texto libre).
- D-06: definir si se requiere modelar Cliente y Caja/Turno de caja (ya señalado en el modelo conceptual, D-01/D-02), lo que impactaría en nuevas tablas y FKs en `ventas`.
- D-07: evaluar si `compras.estado_recepcion`, `ventas.estado` y `lotes.estado_lote` (también texto libre) deberían normalizarse en catálogos de estados en vez de `VARCHAR` abiertos.

## 10. Revisión de normalización básica

- **Listas multivaluadas detectadas/corregidas:** no se detectaron columnas que almacenen listas de valores (ej. varios teléfonos o categorías en un solo campo separado por comas). Todos los atributos observados son atómicos.
- **Columnas repetitivas detectadas/corregidas:** no se detectaron columnas repetitivas del tipo `producto1, producto2, producto3`; las relaciones 1:N y las tablas de detalle (detalle_compras, detalle_ventas, detalle_devoluciones) ya resuelven correctamente la necesidad de repetición, evitando ese anti-patrón.
- **Datos redundantes detectados/corregidos:** se observa que `detalle_compras.subtotal`, `detalle_ventas.subtotal`, `compras.total_compra`, `ventas.total_venta` y `devoluciones.total_reembolsado` son columnas calculables (cantidad × precio unitario, o suma de subtotales). Esto es una redundancia controlada, común en sistemas transaccionales para evitar recalcular en cada consulta, pero implica la responsabilidad de mantenerlas sincronizadas (a nivel de aplicación o mediante triggers) para no violar la 3FN de forma silenciosa.