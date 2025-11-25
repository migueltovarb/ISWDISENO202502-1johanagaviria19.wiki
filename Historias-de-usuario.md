Historias de Usuario - Sistema de Pedidos de Restaurante
Módulo: Gestión de Pedidos
HU1: Registro de Pedido con Número Único
Como empleado
Quiero registrar un pedido con un número único
Para mantener el control y trazabilidad de cada venta
Criterios de Aceptación:

 El número de pedido se genera automáticamente al crear un nuevo pedido
 El formato del número debe ser secuencial (ej: #0001, #0002, etc.)
 El sistema valida que no existan números duplicados antes de guardar
 El número de pedido es visible en la parte superior del formulario
 El número de pedido no es editable por el usuario
 Se muestra un mensaje de error si hay conflicto de numeración
 El número se mantiene al actualizar el estado del pedido


HU2: Registro de Datos del Cliente
Como empleado
Quiero ingresar el nombre o identificación del cliente
Para asociar correctamente el pedido
Criterios de Aceptación:

 Campo "Nombre del Cliente" acepta texto alfanumérico (mínimo 3 caracteres)
 Campo "Cédula/ID" acepta solo números (mínimo 6 dígitos)
 Al menos uno de los dos campos es obligatorio
 Se muestra mensaje de validación si ambos campos están vacíos
 Permite buscar clientes existentes por nombre o cédula
 Se puede guardar información del cliente para pedidos futuros (opcional)
 Los campos tienen límite máximo: nombre (50 caracteres), cédula (15 dígitos)
 Se muestra sugerencias de clientes recientes al escribir


HU3: Selección de Productos y Cantidades
Como empleado
Quiero seleccionar los productos del menú y su cantidad
Para construir el pedido de forma rápida y precisa
Criterios de Aceptación:

 Los productos se agrupan visualmente por categorías (Bebidas, Platos, Postres, etc.)
 Cada producto muestra: nombre, precio unitario y disponibilidad
 Se puede agregar productos mediante clic o botón "+"
 Incluye selector de cantidad (campo numérico o botones +/-)
 La cantidad mínima es 1 y máxima 99 por producto
 Se pueden agregar múltiples productos al mismo pedido
 Muestra subtotal por producto (cantidad × precio unitario)
 Permite eliminar productos del pedido con botón "X" o "Eliminar"
 Los productos no disponibles aparecen deshabilitados o con indicador visual
 Se actualiza la lista de productos agregados en tiempo real
 Incluye campo de observaciones/notas por producto (ej: "sin cebolla")


HU4: Cálculo Automático del Total
Como empleado
Quiero que el sistema calcule automáticamente el total del pedido
Para evitar errores manuales
Criterios de Aceptación:

 El subtotal se calcula automáticamente sumando todos los productos
 El total se actualiza en tiempo real al agregar productos
 El total se actualiza en tiempo real al eliminar productos
 El total se actualiza al cambiar cantidades
 Se muestra el desglose: subtotal, impuestos (si aplica), descuentos (si aplica), total final
 Los valores monetarios se muestran con formato de moneda (ej: $25.000)
 El cálculo considera decimales correctamente (2 decimales)
 No permite valores negativos en el total
 El total siempre es visible en pantalla (puede ser fijo en la parte inferior)


HU5: Registro Automático de Fecha y Hora
Como empleado
Quiero que el sistema registre la fecha y hora del pedido
Para llevar control cronológico de las ventas
Criterios de Aceptación:

 La fecha y hora se registran automáticamente al crear el pedido
 Utiliza la fecha/hora del sistema en formato: DD/MM/YYYY HH:MM
 La fecha y hora son visibles en el comprobante del pedido
 No se pueden editar manualmente fecha y hora por empleados
 Se guarda en formato timestamp para búsquedas y filtros
 Se muestra zona horaria si el sistema opera en múltiples ubicaciones
 La fecha/hora se actualiza solo al crear, no al modificar estado


HU6: Selección de Método de Pago
Como empleado
Quiero seleccionar el método de pago
Para registrar correctamente las transacciones
Criterios de Aceptación:

 Lista desplegable con opciones: Efectivo, Tarjeta Débito, Tarjeta Crédito, Transferencia, Otro
 El método de pago es obligatorio antes de confirmar el pedido
 Se almacena junto con los datos del pedido
 Se puede cambiar el método antes de confirmar el pedido
 Para "Efectivo": campo adicional para registrar monto recibido y calcular cambio
 Para "Tarjeta": campo opcional para últimos 4 dígitos
 Para "Transferencia": campo opcional para número de referencia
 El método de pago es visible en el comprobante


HU7: Gestión de Estados del Pedido
Como empleado
Quiero ver y actualizar el estado del pedido
Para dar seguimiento al proceso
Criterios de Aceptación:

 Estados disponibles: Pendiente → En Preparación → Listo → Entregado
 También incluye estado: Cancelado (en cualquier momento antes de Entregado)
 El estado actual se muestra con indicador visual claro (color, icono)
 Solo se permite avanzar al siguiente estado en secuencia lógica
 No se permite retroceder estados (excepto a Cancelado)
 Botones de cambio de estado visibles según rol y estado actual
 Se registra fecha/hora de cada cambio de estado
 Confirmación obligatoria para estado "Cancelado"
 El estado se muestra en la vista principal de pedidos activos
 Filtros disponibles por estado en lista de pedidos


HU8: Edición de Pedidos Pendientes
Como empleado
Quiero modificar o eliminar pedidos solo antes de su confirmación
Para corregir errores sin afectar pedidos ya procesados
Criterios de Aceptación:

 Solo pedidos con estado "Pendiente" muestran botón "Editar"
 Al editar, se pueden modificar: productos, cantidades, cliente, método de pago
 El número de pedido no cambia al editar
 Botón "Eliminar" disponible solo para pedidos "Pendiente"
 Confirmación obligatoria antes de eliminar (diálogo "¿Está seguro?")
 Al eliminar, el pedido se marca como eliminado (no se borra de BD)
 Se registra quién y cuándo editó/eliminó el pedido
 Mensaje de éxito tras guardar cambios
 Opción "Cancelar" para descartar cambios al editar


HU9: Bloqueo de Edición según Estado
Como empleado
Quiero que el sistema bloquee la edición una vez que el pedido esté en preparación
Para mantener la integridad del proceso
Criterios de Aceptación:

 Pedidos en estado "En Preparación" no muestran botón "Editar"
 Pedidos en estado "Listo" no muestran botón "Editar"
 Pedidos en estado "Entregado" no muestran botón "Editar"
 Solo se permite cambiar el estado, no el contenido
 Mensaje informativo si se intenta editar pedido bloqueado
 Administradores pueden tener permisos especiales de edición (con registro de auditoría)
 Indicador visual (icono candado) en pedidos no editables


HU10: Generación de Comprobante
Como empleado
Quiero generar un comprobante de pedido imprimible o visible
Para entregar al cliente un registro de su compra
Criterios de Aceptación:

 Botón "Generar Comprobante" disponible tras confirmar pedido
 Comprobante incluye: logo del negocio, nombre del restaurante, dirección, teléfono
 Muestra: número de pedido, fecha y hora, nombre del cajero
 Detalla: datos del cliente (nombre/cédula)
 Lista de productos con: cantidad, nombre, precio unitario, subtotal
 Muestra: subtotal, impuestos, descuentos, total
 Indica método de pago utilizado
 Opción de imprimir directamente (botón "Imprimir")
 Opción de ver en pantalla (botón "Ver Comprobante")
 Formato optimizado para impresión en papel térmico (58mm u 80mm)
 Incluye mensaje de agradecimiento y/o información adicional del negocio


Módulo: Gestión de Productos
HU11: Registro de Productos
Como administrador
Quiero registrar productos con nombre, categoría, precio y disponibilidad
Para mantener actualizado el menú
Criterios de Aceptación:

 Formulario incluye campos: Nombre (obligatorio), Categoría (obligatorio), Precio (obligatorio), Descripción (opcional)
 Campo "Nombre" acepta texto alfanumérico (3-100 caracteres)
 Campo "Precio" acepta solo números positivos con hasta 2 decimales
 Lista desplegable de categorías (debe existir al menos una categoría)
 Switch o checkbox para "Disponible" (activo/inactivo)
 Campo opcional para código interno del producto (SKU)
 Botón "Guardar" valida todos los campos obligatorios
 Mensaje de error específico por cada campo inválido
 Mensaje de éxito tras guardar correctamente
 Opción de subir imagen del producto (opcional, formato JPG/PNG)
 Vista previa de cómo se verá el producto en el menú


HU12: Organización por Categorías
Como administrador
Quiero organizar los productos por categorías
Para facilitar su búsqueda durante la venta
Criterios de Aceptación:

 Módulo de gestión de categorías (CRUD completo)
 Cada categoría tiene: nombre único y color o icono identificador
 Productos se asignan a una única categoría
 En la interfaz de venta, pestañas o secciones por categoría
 Opción de reordenar categorías (orden de visualización)
 Al eliminar categoría, los productos se reasignan o quedan "Sin categoría"
 Confirmación antes de eliminar categoría con productos asignados
 Categorías visibles en el módulo de gestión de productos


HU13: CRUD de Productos
Como administrador
Quiero agregar, editar o eliminar productos del menú
Para actualizar precios o disponibilidad fácilmente
Criterios de Aceptación:

 Agregar: botón "Nuevo Producto" abre formulario de registro (ver HU11)
 Editar: botón "Editar" en cada producto, pre-carga datos en formulario
 Eliminar: botón "Eliminar" con confirmación obligatoria
 Al editar, se mantiene el ID del producto
 Al eliminar, se marca como inactivo (no se borra físicamente)
 Productos eliminados no aparecen en interfaz de venta
 Búsqueda de productos por nombre o código
 Tabla con listado de todos los productos con paginación
 Filtros por: categoría, disponibilidad (activos/inactivos)
 Acción masiva: activar/desactivar múltiples productos
 Registro de auditoría: quién y cuándo modificó cada producto


Módulo: Gestión de Usuarios
HU14: Registro y Autenticación de Usuarios
Como administrador
Quiero registrar y autenticar usuarios con credenciales seguras
Para controlar el acceso al sistema
Criterios de Aceptación:

 Registro: formulario con campos: nombre completo, nombre de usuario (único), contraseña, confirmar contraseña, rol
 Nombre de usuario: 4-20 caracteres, alfanuméricos y guion bajo
 Contraseña: mínimo 8 caracteres, al menos 1 mayúscula, 1 número
 Validación de contraseñas coincidentes
 Las contraseñas se almacenan encriptadas (hash)
 Login: pantalla de inicio con usuario y contraseña
 Validación de credenciales contra base de datos
 Mensaje de error genérico si credenciales incorrectas (seguridad)
 Bloqueo tras 3 intentos fallidos (5 minutos)
 Sesión activa tras login exitoso
 Botón "Cerrar Sesión" visible en todas las pantallas
 Timeout de sesión tras 30 minutos de inactividad


HU15: Diferenciación de Roles
Como administrador
Quiero diferenciar roles (administrador y cajero)
Para asignar permisos según responsabilidades
Criterios de Aceptación:

 Roles disponibles: Administrador, Cajero
 El rol se asigna al crear/editar usuario
 Rol Administrador tiene acceso completo a todas las funcionalidades
 Rol Cajero accede solo a: gestión de pedidos, consulta de menú
 El menú principal se adapta según el rol del usuario logueado
 Opciones no permitidas están ocultas (no solo deshabilitadas)
 Validación de permisos también en el backend
 Mensaje de error si se intenta acceder a módulo no autorizado
 Indicador visual del rol actual en la interfaz (ej: badge "Admin" o "Cajero")


HU16: Funcionalidades del Administrador
Como administrador
Quiero configurar el sistema, gestionar usuarios y menú, y consultar reportes
Para mantener la operación general
Criterios de Aceptación:

 Acceso a módulo de "Gestión de Usuarios" (crear, editar, desactivar)
 Acceso a módulo de "Gestión de Productos" (CRUD completo)
 Acceso a módulo de "Gestión de Categorías"
 Acceso a módulo de "Reportes y Métricas"
 Acceso a módulo de "Configuración" (datos del negocio, impuestos, etc.)
 Puede ver todos los pedidos, independiente de quién los creó
 Puede generar reportes de ventas por rango de fechas
 Menú lateral o superior con todas estas opciones claramente identificadas


HU17: Funcionalidades del Cajero
Como cajero
Quiero registrar y modificar pedidos pendientes
Para gestionar las ventas activas
Criterios de Aceptación:

 Acceso a módulo de "Pedidos" (crear, editar pendientes, consultar)
 Acceso de solo lectura al menú de productos (para tomar pedidos)
 Puede cambiar estados de pedidos que creó
 Puede generar comprobantes de sus propios pedidos
 NO tiene acceso a: gestión de usuarios, productos, reportes, configuración
 Puede ver historial de sus propios pedidos
 Vista simplificada, enfocada en eficiencia de venta


Módulo: Historial y Reportes
HU18: Historial de Pedidos
Como administrador
Quiero guardar un historial completo de pedidos realizados
Para consultar ventas anteriores
Criterios de Aceptación:

 Todos los pedidos se almacenan permanentemente (no se eliminan físicamente)
 Cada pedido guarda: número, cliente, productos, total, método de pago, estado, fecha/hora, usuario que lo creó
 También se guardan cambios de estado con timestamp
 Pedidos cancelados o eliminados se marcan pero no se borran
 Módulo "Historial de Pedidos" con tabla de todos los pedidos
 Paginación para grandes volúmenes de datos (20-50 pedidos por página)
 Opción de ver detalle completo de cualquier pedido histórico


HU19: Búsqueda y Filtros de Pedidos
Como administrador o cajero
Quiero consultar pedidos por rango de fechas, cliente o estado
Para realizar búsquedas rápidas
Criterios de Aceptación:

 Filtro por fecha: selector de fecha desde/hasta
 Filtro por cliente: campo de búsqueda por nombre o cédula (autocompletado)
 Filtro por estado: checkboxes o dropdown (Pendiente, En Preparación, Listo, Entregado, Cancelado)
 Filtro por método de pago: dropdown opcional
 Filtro por número de pedido: campo de búsqueda directo
 Botón "Buscar" aplica todos los filtros seleccionados
 Botón "Limpiar Filtros" resetea todos los campos
 Resultados se actualizan en la misma tabla de pedidos
 Muestra contador: "Mostrando X de Y pedidos"
 Se pueden combinar múltiples filtros simultáneamente
 Exportar resultados filtrados a Excel/PDF (opcional)


HU20: Reportes de Ventas
Como administrador
Quiero generar reportes de ventas diarios, semanales o mensuales
Para analizar el desempeño del negocio
Criterios de Aceptación:

 Módulo "Reportes" con opciones de rango de tiempo
 Rangos predefinidos: Hoy, Ayer, Última Semana, Último Mes, Personalizado
 Para "Personalizado": selectores de fecha inicio y fin
 Botón "Generar Reporte" procesa los datos
 Reporte incluye: total de ventas, número de pedidos, ticket promedio
 Desglose por método de pago
 Desglose por estado de pedidos (entregados vs cancelados)
 Gráfica de ventas por día (si el rango lo permite)
 Opción de exportar reporte a PDF
 Opción de imprimir reporte
 Opción de enviar por correo (opcional)
 Mensaje si no hay datos en el rango seleccionado


HU21: Métricas y Dashboards
Como administrador
Quiero ver métricas como pedidos diarios, productos más vendidos e ingresos totales
Para tomar decisiones basadas en datos
Criterios de Aceptación:

 Dashboard principal del administrador con métricas clave
 Tarjetas resumen: Total ventas hoy, Pedidos hoy, Ticket promedio, Comparativo vs ayer
 Gráfica de ventas: línea de tiempo de últimos 7/30 días
 Top 5 productos más vendidos: lista con cantidad vendida
 Top 5 productos menos vendidos: lista para identificar items lentos
 Ventas por método de pago: gráfica de torta o barras
 Ventas por empleado: tabla con nombre, pedidos, total vendido
 Pedidos por estado actual: vista rápida de pedidos activos
 Actualización automática o manual (botón "Refrescar")
 Filtro de rango de tiempo para todas las métricas (hoy, semana, mes)
 Indicadores visuales: colores verdes/rojos para tendencias positivas/negativas
 Exportar métricas a Excel/PDF