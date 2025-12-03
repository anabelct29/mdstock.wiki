# Listado de historias de usuario
| Identificador | Nombre | Descripción |
|--------------|--------|-------------|
| ASR-S001 | Protección de credenciales | **Como** usuario registrado<br>**Cuando** inicio sesión en la plataforma<br>**Dado que** manejo información personal y credencial sensible<br>**Yo quiero** que mi contraseña esté almacenada de forma encriptada<br>**Para** evitar accesos no autorizados incluso si la base de datos es comprometida<br>**Esto debe** garantizar que ninguna contraseña se almacene en texto plano. |
| ASR-S002 | Control de acceso por roles | **Como** administrador del sistema<br>**Cuando** gestiono usuarios y funcionalidades<br>**Dado que** cada usuario posee permisos distintos<br>**Yo quiero** que el sistema valide los roles antes de permitir acceder a una función<br>**Para** evitar que usuarios sin permisos realicen acciones restringidas<br>**Esto debe** aplicarse en todos los módulos del sistema. |
| ASR-S003 | Protección de inventario | **Como** administrador<br>**Cuando** consulto o actualizo el inventario<br>**Dado que** cualquier alteración no autorizada puede afectar la operación<br>**Yo quiero** que solo usuarios con rol autorizado puedan modificar cantidades<br>**Para** mantener la integridad del inventario<br>**Esto debe** impedir la edición sin credenciales válidas. |
| ASR-S004 | Seguridad en compras | **Como** cliente<br>**Cuando** realizo un pedido<br>**Dado que** estoy enviando información personal<br>**Yo quiero** que el proceso sea seguro<br>**Para** proteger mis datos y mi compra<br>**Esto debe** evitar que se envíe información incompleta o incorrecta. |
| ASR-S005 | Validación de formularios | **Como** cliente<br>**Cuando** lleno formularios de registro, direcciones o pedidos<br>**Dado que** puedo cometer errores al escribir<br>**Yo quiero** que el sistema valide los datos ingresados<br>**Para** asegurar que la información sea correcta<br>**Esto debe** impedir guardar campos vacíos o con formato inválido. |

# Historias de Usuario (ASRs) - Priorizados

| Identificador | Nombre |
|--------------|--------|
| ASR-S001 | Protección de credenciales |
| ASR-S002 | Control de acceso por roles |
