<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/johan/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/johan/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font0
	{color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;}
.font5
	{color:black;
	font-size:11.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl66
	{vertical-align:middle;
	white-space:normal;}
.xl67
	{font-weight:700;
	vertical-align:middle;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


ID | Historia de Usuario | Criterios de Aceptación
-- | -- | --
HU1 | Como empleado, quiero registrar un pedido con un   número único, para mantener   el control y trazabilidad de cada venta. | - Cada pedido tiene un número   autogenerado y único.- No se permiten duplicados.
HU2 | Como empleado, quiero ingresar el nombre o   identificación del cliente, para asociar correctamente el pedido. | - Se debe poder ingresar nombre o   cédula.- El campo es obligatorio antes de guardar.
HU3 | Como empleado, quiero seleccionar los productos   del menú y su cantidad, para construir el pedido de forma rápida y precisa. | - Los productos se muestran por   categoría.- Permite seleccionar cantidad y muestra el valor unitario.
HU4 | Como empleado, quiero que el sistema calcule   automáticamente el total del pedido, para evitar errores manuales. | - El total se actualiza   automáticamente al agregar o quitar productos.
HU5 | Como empleado, quiero que el sistema registre la   fecha y hora del pedido, para llevar control cronológico de las ventas. | - Cada pedido guarda   automáticamente fecha y hora al crearse.
HU6 | Como empleado, quiero seleccionar el método de   pago (efectivo, tarjeta, transferencia, etc.),   para registrar correctamente las transacciones. | - Lista desplegable con métodos   disponibles.- Se almacena con el pedido.
HU7 | Como empleado, quiero ver y actualizar el estado   del pedido (pendiente, en preparación, listo, entregado), para dar seguimiento al proceso. | - Se permite cambiar el estado   según flujo lógico.- El estado visible en pantalla principal.
HU8 | Como empleado, quiero modificar o eliminar   pedidos solo antes de su confirmación, para corregir errores sin afectar pedidos ya procesados. | - Solo se puede editar si el   estado es “pendiente”.
HU9 | Como empleado, quiero que el sistema bloquee la   edición una vez que el pedido esté en preparación,   para mantener la integridad del proceso. | - No se permite editar pedidos en   estado “en preparación” o posterior.
HU10 | Como empleado, quiero generar un comprobante de   pedido imprimible o visible, para entregar al cliente un registro de su compra. | - Se genera comprobante con datos   del cliente, productos, totales y método de pago.
HU11 | Como administrador, quiero registrar productos con   nombre, categoría, precio y disponibilidad, para mantener actualizado el menú. | - Formulario completo de registro   de productos.- Campos obligatorios y validados.
HU12 | Como administrador, quiero organizar los productos por   categorías, para facilitar   su búsqueda durante la venta. | - Productos agrupados por   categoría en la interfaz de selección.
HU13 | Como administrador, quiero agregar, editar o eliminar   productos del menú, para actualizar   precios o disponibilidad fácilmente. | - CRUD completo de productos con   confirmaciones.
HU14 | Como administrador, quiero registrar y autenticar   usuarios con credenciales seguras, para controlar el acceso al sistema. | - Campos de usuario y contraseña.-   Validación de credenciales en inicio de sesión.
HU15 | Como administrador, quiero diferenciar roles   (administrador y cajero), para asignar permisos según responsabilidades. | - Rol visible y asignable en la   creación de usuarios.
HU16 | Como administrador, quiero configurar el sistema,   gestionar usuarios y menú, y consultar reportes,   para mantener la operación general. | - El rol administrador puede   acceder a configuraciones, usuarios y reportes.
HU17 | Como cajero, quiero registrar y modificar   pedidos pendientes, para gestionar   las ventas activas. | - El rol cajero solo puede acceder   a funciones de pedidos.
HU18 | Como administrador, quiero guardar un historial   completo de pedidos realizados, para consultar ventas anteriores. | - Todos los pedidos quedan   almacenados con su información completa.
HU19 | Como administrador   o cajero, quiero consultar   pedidos por rango de fechas, cliente o estado,   para realizar búsquedas rápidas. | - Filtros de búsqueda por fecha,   cliente o estado.
HU20 | Como administrador, quiero generar reportes de ventas   diarios, semanales o mensuales, para analizar el desempeño del negocio. | - Se pueden seleccionar rangos de   tiempo.- Los datos se exportan o visualizan en pantalla.
HU21 | Como administrador, quiero ver métricas como pedidos   diarios, productos más vendidos, ingresos totales y ventas por empleado, para tomar decisiones basadas en   datos. | - Gráficas o tablas que muestren   métricas actualizadas.



</body>

</html>
