✨ 1. REQUERIMIENTOS FUNCIONALES ✨

1.1 Gestión de pedidos

RF1. El sistema debe permitir registrar un nuevo pedido con un número de pedido único.

RF2. El sistema debe permitir ingresar el nombre o identificación del cliente asociado al pedido.

RF3. El sistema debe permitir seleccionar productos del menú, indicando cantidad y valor unitario.

RF4. El sistema debe calcular automáticamente el total a pagar del pedido.

RF5. El sistema debe registrar la fecha y hora en que se crea cada pedido.

RF6. El sistema debe permitir seleccionar el método de pago (efectivo, tarjeta, transferencia, etc.).

RF7. El sistema debe registrar y mostrar el estado del pedido: pendiente, en preparación, listo o entregado.

RF8. El sistema debe permitir modificar o eliminar pedidos solo antes de ser confirmados, según los permisos del usuario.

RF9. El sistema debe bloquear la edición de pedidos una vez que el estado cambie a “en preparación”.

RF10. El sistema debe generar un comprobante de pedido al finalizar, que pueda imprimirse o visualizarse en pantalla.

1.2 Gestión de productos y menú

RF11. El sistema debe permitir registrar productos con su nombre, categoría, precio unitario y disponibilidad.

RF12. El sistema debe organizar los productos por categorías: bebidas calientes, bebidas frías, comidas rápidas y postres.

RF13. El sistema debe permitir al administrador agregar, editar o eliminar productos del menú.

1.3 Gestión de usuarios y roles

RF14. El sistema debe permitir registrar y autenticar usuarios con credenciales (usuario y contraseña).

RF15. El sistema debe diferenciar entre rol administrador y rol empleado/cajero.

RF16. El rol administrador podrá: configurar el sistema, gestionar usuarios, gestionar el menú y consultar reportes.

RF17. El rol empleado o cajero podrá: registrar pedidos, modificar pedidos pendientes y actualizar su estado.

1.4 Consultas y reportes

RF18. El sistema debe guardar un historial completo de todos los pedidos realizados, incluyendo fecha, cliente, productos y estado.

RF19. El sistema debe permitir consultar pedidos por rango de fechas, cliente o estado.

RF20. El sistema debe generar reportes de ventas diarios, semanales o mensuales.

RF21. El sistema debe mostrar métricas como:

Número total de pedidos por día.

Productos más vendidos.

Ingresos totales.

Ventas por turno o por empleado.


✨ 2. REQUERIMIENTOS NO FUNCIONALES ✨

2.1 Rendimiento

RNF1. El sistema debe permitir registrar un pedido en menos de 5 segundos.

RNF2. El sistema debe poder manejar múltiples pedidos simultáneamente sin pérdida de datos.

2.2 Usabilidad

RNF3. La interfaz debe ser intuitiva y accesible para usuarios con conocimientos básicos de informática.

RNF4. El sistema debe tener una interfaz clara para visualizar pedidos por estado.

RNF5. El comprobante del pedido debe ser legible y contener toda la información relevante.

2.3 Seguridad

RNF6. El sistema debe requerir autenticación para acceder a funciones administrativas.

RNF7. Solo los usuarios con permisos adecuados podrán modificar o eliminar pedidos.

RNF8. La información de los pedidos y ventas debe almacenarse de forma segura, evitando accesos no autorizados.

2.4 Disponibilidad y confiabilidad

RNF9. El sistema debe estar disponible durante todo el horario laboral de la cafetería.

RNF10. En caso de fallo, los datos deben conservarse mediante copias de seguridad automáticas.

2.5 Mantenibilidad y escalabilidad

RNF11. El código del sistema debe estar documentado para facilitar futuras actualizaciones.

RNF12. El sistema debe permitir agregar nuevos productos o métodos de pago sin requerir cambios estructurales significativos.

2.6 Compatibilidad

RNF13. El sistema debe ser compatible con navegadores modernos y dispositivos de escritorio o tablets.

RNF14. El comprobante debe poder imprimirse en impresoras térmicas estándar.