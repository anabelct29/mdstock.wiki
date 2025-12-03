# Historias de Usuario – MDSTOCK

| Identificador | Nombre | Descripción |
|--------------|--------|-------------|
| [HU001](HU001) | Registro de usuario| Como cliente<br> Cuando accedo a la plataforma por primera vez<br>Dado que necesito crear una cuenta persona<br> Yo quiero registrar mis datos básicos como nombre, correo, teléfono y contraseña | 
|Para poder ingresar al sistema y realizar compras  |
Esto permitirá que mis datos queden almacenados de forma segura y única dentro del sistema.| 
|[HU002](HU002)  | Registrar dirección de envío | Como cliente  
Cuando deseo recibir un pedido en mi domicilio  
Dado que necesito especificar dónde quiero que llegue  
Yo quiero registrar una o varias direcciones de envío  
Para seleccionarlas al momento de realizar un pedido  
Esto permitirá que mis envíos sean procesados correctamente según la dirección registrada. |
| [HU003](HU003)  | Visualizar listado de productos | Como cliente  
Cuando entro a la sección de productos  
Dado que necesito ver qué opciones están disponibles  
Yo quiero visualizar el catálogo con precios, imágenes y categoría  
Para elegir los productos que me interesa comprar  
Esto permitirá que tome decisiones informadas antes de agregar al carrito. |
| [HU004](HU004)  | Consultar detalle del producto | Como cliente  
Cuando selecciono un producto  
Dado que quiero conocer sus características  
Yo quiero visualizar su descripción, precio, marca, categoría, imágenes y stock  
Para determinar si es adecuado para mi compra  
Esto permitirá que tome decisiones con toda la información necesaria. |
| [HU005](HU005) | Agregar producto al carrito | Como cliente  
Cuando encuentro un producto que quiero comprar  
Dado que el sistema debe validar el stock  
Yo quiero agregarlo a mi carrito de compras  
Para poder continuar con la compra más adelante  Esto permitirá almacenar mis productos seleccionados sin perderlos. |
| [HU006](HU006)  | Realizar pedido | Como cliente  
Dado que algunos pueden estar cerca de agotarse  
Yo quiero visualizar los productos con inventario por debajo del stock mínimo  
Para tomar decisiones sobre reabastecimiento  
|  [HU007](HU007) | Alertas de inventario | **Como** administrador  
Cuando reviso los productos del sistema  
Dado que algunos pueden estar cerca de agotarse  
Yo quiero visualizar los productos con inventario por debajo del stock mínimo  
Para tomar decisiones sobre reabastecimiento  
Esto permitirá evitar quiebres de inventario y mejorar la disponibilidad. |
|[HU008](HU008)| Asignación de roles | Como administrador  
Cuando gestiono los usuarios del sistema  
Dado que no todos tienen los mismos permisos  
Yo quiero asignar roles como cliente, empleado o administrador  
Para definir los accesos y funcionalidades permitidas para cada usuario  
Esto permitirá mantener controladas las acciones del sistema según el rol otorgado. |

| Identificador | Nombre                           | Descripción                                                                                                                                                                                                                                         |
|---------------|----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ASR001        | Consultar Inventario en Tiempo Real | Como gerente de cuenta, cuando realizo una consulta de inventario durante una visita al cliente, dado que la plataforma opera normalmente, yo quiero obtener información actualizada sobre la disponibilidad de productos para poder confirmar la entrega de pedidos con precisión y evitar promesas incumplidas. Esto debe suceder en máximo 2 segundos. |
