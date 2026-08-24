# Diccionario de datos v0.1 — [NOMBRE DEL PROYECTO]

## Cómo usar esta plantilla
- Una sección por tabla, en el mismo orden que el DER lógico.
- Una fila por columna física de la tabla (tal como quedó en el `CREATE TABLE`).
- La columna **Regla de negocio asociada** solo se llena si aplica (referenciar RN-__ del documento de decisiones de integridad); si no aplica, se deja en blanco o "—".
- No repetir aquí la justificación completa de PK/FK/UQ (eso ya vive en el DER lógico y en decisiones-integridad); aquí el foco es **qué significa el dato**, su **dominio de valores válidos** y **de dónde viene**.

### Plantilla por tabla

## [nombre_tabla]
Propósito de la tabla: <una frase, qué representa cada fila>

| Columna | Tipo de dato | Dominio / valores válidos | Nulo permitido | Origen del dato | Regla de negocio asociada |
|---|---|---|---|---|---|
| <columna> | <tipo SQL> | <rango, catálogo cerrado, formato esperado> | Sí/No | <quién/qué la genera: usuario, sistema, cálculo> | <RN-__ o —> |

---

## Ejemplo desarrollado (con datos reales de FarmaStock 360)

## usuarios
Propósito de la tabla: cada fila representa a una persona que opera el sistema (autentica, compra, vende, autoriza devoluciones o genera auditoría).

| Columna | Tipo de dato | Dominio / valores válidos | Nulo permitido | Origen del dato | Regla de negocio asociada |
|---|---|---|---|---|---|
| id_usuario | SERIAL | Entero autogenerado, positivo | No (PK) | Generado por el sistema al crear el usuario | — |
| id_rol | INT | Debe existir en `roles.id_rol` | No | Seleccionado por el administrador al crear/editar el usuario | RN-01 |
| username | VARCHAR(50) | Texto único, sin espacios (convención sugerida: minúsculas, sin tildes) | No | Definido por el administrador o autogenerado (ej. inicial + apellido) | — |
| password_hash | VARCHAR(255) | Hash de contraseña (ej. bcrypt); nunca texto plano | No | Calculado por el backend a partir de la contraseña ingresada | — |
| nombre_completo | VARCHAR(150) | Texto libre, nombre real de la persona | No | Ingresado por el administrador al crear el usuario | — |
| estado | BOOLEAN | TRUE = activo, FALSE = inactivo/dado de baja | No (default TRUE) | Definido por el administrador; se usa para "borrado lógico" | RN-11 (no se elimina físicamente para no romper trazabilidad de logs) |
| fecha_creacion | TIMESTAMP | Fecha/hora válida, no futura | No (default CURRENT_TIMESTAMP) | Generado automáticamente por el sistema al insertar el registro | — |

## detalle_ventas
Propósito de la tabla: cada fila representa una línea vendida dentro de una venta, asociada al lote físico exacto que se despachó.

| Columna | Tipo de dato | Dominio / valores válidos | Nulo permitido | Origen del dato | Regla de negocio asociada |
|---|---|---|---|---|---|
| id_detalle_venta | SERIAL | Entero autogenerado, positivo | No (PK) | Generado por el sistema | — |
| id_venta | INT | Debe existir en `ventas.id_venta` | No | Asignado por el sistema al confirmar la venta | — |
| id_lote | INT | Debe existir en `lotes.id_lote`; preferentemente con `stock_actual > 0` y no vencido | No | Seleccionado por el sistema según lógica FEFO (primero en vencer, primero en salir) o por el cajero | RN-05 |
| cantidad_vendida | INT | Entero positivo (> 0) | No | Ingresado por el cajero en el punto de venta | — |
| precio_unitario_venta | DECIMAL(10,2) | Valor monetario ≥ 0 | No | Tomado de `productos.precio_venta_base` al momento de la venta (puede diferir si hay descuentos) | — |
| subtotal | DECIMAL(12,2) | Valor monetario ≥ 0; debe ser igual a `cantidad_vendida * precio_unitario_venta` | No | Calculado por el sistema | RN-10 (afecta el cálculo de cuánto puede devolverse después) |

---

*Recomendación para el equipo:* repliquen exactamente esta estructura (propósito + tabla de 6 columnas) para las 12 tablas restantes (`roles`, `categorias`, `proveedores`, `productos`, `compras`, `detalle_compras`, `lotes`, `movimientos_inventario`, `ventas`, `devoluciones`, `detalle_devoluciones`, `logs_auditoria`). Se sugiere repartir 3-4 tablas por integrante y revisar en conjunto los dominios de valores antes de darlo por cerrado, sobre todo en los campos de texto libre (`tipo_movimiento`, `estado_recepcion`, `estado`, `estado_lote`, `estado_producto_devuelto`) donde conviene decidir si van a quedar como catálogo cerrado.