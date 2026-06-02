---------
# Control de Acceso Roto (Broken Access Control)

El **Control de Acceso Roto** ocurre cuando los mecanismos que restringen lo que los usuarios autenticados (o atacantes) pueden ver o hacer fallan, están mal configurados o son abusados. Esto permite a agentes no autorizados acceder, modificar o eliminar datos fuera de su alcance permitido.
## 1. Causas Comunes del Fallo

- **Referencias indirectas a objetos:** El sistema expone identificadores internos directamente.
    
- **Falta de validaciones en el servidor:** El backend asume que la petición es legítima porque el usuario ya inició sesión.
    
- **Validaciones únicamente en el lado del cliente:** Restricciones basadas en ocultar botones en la interfaz (HTML/JS) que un atacante puede saltarse interceptando la petición API directa.
## 2. Tipos de Vulnerabilidades Analizadas

### A. Autorización Rota a Nivel de Objeto (BOLA - Broken Object Level Authorization)

Se produce cuando un usuario autenticado puede acceder a los recursos o datos de **otro usuario** modificando los identificadores de la petición.

- **Mecanismo:** El usuario inicia sesión de forma legítima, pero al realizar una consulta a la API (por ejemplo, para ver su propio perfil), altera el ID numérico o el parámetro identificador de la URL/Cuerpo HTTP.
    
- **Impacto:** Si la API no valida que el objeto solicitado pertenezca al usuario que hace la petición, le devolverá información confidencial de terceros (como imágenes internas privadas, perfiles o datos de facturación).
### B. Autorización Rota a Nivel de Función (BFLA - Broken Function Level Authorization)

Ocurre cuando las restricciones de acceso a **funciones específicas o roles avanzados** no se validan correctamente en el backend.

- **Mecanismo:** Un usuario normal descubre o adivina una ruta exclusiva para administradores (ej. `/api/admin/delete-user`).
    
- **Impacto:** Si el atacante ejecuta la acción directamente en esa ruta y el sistema procesa la solicitud sin validar si cuenta con privilegios administrativos, un usuario común podría llegar a realizar funciones críticas como eliminar perfiles en el directorio interno de una empresa.
### C. IDOR (Insecure Direct Object References) y Propiedad del Recurso

Es el clásico error de referencia directa donde el sistema no verifica la relación de **propiedad** entre el usuario y el recurso (_Resource Ownership_).

- **Ejemplo:** Subes una foto de perfil configurada como "privada" (solo visible para ti). Un atacante altera los parámetros numéricos o identificadores únicos (UUIDs/IDs) de la API encargada de renderizar las imágenes.
    
- **Resultado:** Al no existir una comprobación cruzada en el backend (_"¿Este ID de foto pertenece a este ID de sesión de usuario?"_), el atacante accede a objetos ocultos o internos del sistema con solo adivinar o iterar los números identificadores.

### D. Propiedad Rota del Recurso o Usuario (_Broken User / Resource Ownership_)

Es el fallo de diseño lógico que da origen a los ataques anteriores. Ocurre cuando el sistema valida correctamente quién es el usuario (autenticación), pero **no realiza la comprobación cruzada** para verificar si ese usuario específico es el **dueño legítimo** del recurso que intenta manipular o consultar.

- **La lógica del fallo:** El backend asume erróneamente que si un token o una sesión son válidos, el usuario tiene derecho a solicitar cualquier ID de la base de datos.
## 3. Matriz de Diferencias del Control de Acceso

|**Vulnerabilidad**|**Foco de Explotación**|**Ejemplo Técnico**|
|---|---|---|
|**BOLA / IDOR**|Datos u Objetos de terceros (Mismo Rol)|Cambiar `userId=101` por `userId=102` en la consulta.|
|**BFLA**|Funciones o Acciones protegidas (Escalada Vertical)|Ejecutar un método `DELETE` en una ruta `/admin/` siendo usuario raso.|
# DEMO Asignación Masiva (Mass Assignment) y Escalada de Privilegios

La **Asignación Masiva** (_Mass Assignment_) ocurre cuando una aplicación web vincula automáticamente los parámetros de una solicitud HTTP directamente con las variables o campos del modelo de datos en el servidor, sin realizar un filtrado previo de los campos permitidos.
## 1. Análisis del Flujo Inicial (Usuario con Bajos Privilegios)

Al auditar el comportamiento normal del formulario de registro, interceptando el tráfico, se observan los siguientes detalles:

- **Petición de registro normal:** El formulario envía únicamente campos estándar de usuario: `first_name`, `last_name`, `username`, `email` y `password`.
    
- **Respuesta del servidor:** Tras el registro e inicio de sesión exitoso, el servidor responde con una redirección y establece las cookies de sesión que contienen el token de acceso (**JWT**).
    
- **Inspección en el Decodificador (jwt.io):** Al revisar la carga útil (_payload_) del JWT generado para este usuario estándar, se descubren parámetros de control interno:
    
    - `sub`: 9 (ID del usuario)
        
    - `name`: "low_proof"
        
    - **`is_admin`: false** 
## 2. El Vector de Ataque: Inyección de Parámetros ocultos

Si el backend carece de una lista blanca de campos protegidos durante el proceso de registro, un atacante puede forzar la vinculación de propiedades internas protegidas.

### El proceso del ataque paso a paso:

1. **Interceptación:** Se vuelve a abrir el formulario de registro y se intercepta la petición HTTP saliente.
    
2. **Manipulación del cuerpo de la solicitud:** En lugar de enviar solo los campos estándar, el atacante añade manualmente pares de datos adicionales que sospecha o sabe que existen en la base de datos:
    
    - **`is_admin=true`**
        
    - **`balance=extra_value`** (u otros parámetros de estado/económicos)
        
3. **Procesamiento defectuoso:** El servidor acepta la solicitud y, debido al fallo de asignación masiva, asocia directamente el parámetro manipulado `is_admin=true` al nuevo objeto de usuario en la base de datos.

4. Borrar **JWT** si existe en la petición.

## 3. Impacto y Validación de la Escalada de Privilegios

Una vez procesada la solicitud manipulada, el impacto se valida analizando el nuevo estado de la sesión:

- **Nuevo Token:** Al iniciar sesión con la cuenta creada mediante el exploit, se extrae el nuevo JWT y se analiza de nuevo en el decodificador.
    
- **Resultado:** El campo de control ahora devuelve **`is_admin: true`**.
    
- **Acceso Completo:** Al desactivar la interceptación y navegar por la aplicación, el sistema otorga acceso total a las **rutas de administración** (_admin routes_). El atacante ahora dispone de funciones restringidas como:
    
    - Transferencia de saldo o fondos (_transfer_).
        
    - Modificación del estado de propiedad (_ownership status_).
        
    - Actualizaciones críticas del sistema (_update_).
        
    - Promoción de usuarios a estados activos (_promote to active_).
        

> **Conclusión de Mitigación:** Las aplicaciones jamás deben enlazar los datos de entrada del cliente directamente con los modelos del backend sin definir objetos de transferencia de datos (**DTOs**) específicos que limiten qué campos son editables por el usuario.

# DEMO Abuso de Endpoints Administrativos sin Autenticación

Este laboratorio práctico demuestra un fallo crítico de **Control de Acceso Roto (Broken Access Control)**. Se analiza cómo endpoints diseñados exclusivamente para administradores pueden ser accedidos y explotados de forma totalmente **anónima** (eliminando cookies y tokens de sesión), debido a la falta de validación de autorización en el backend.
## 1. Contexto del Entorno de Pruebas

El sistema auditado es una plataforma de gestión y compra de vehículos (por ejemplo, un modelo _Ford F-150_). Se identifican tres funcionalidades o endpoints administrativos clave expuestos en el panel:

- `transfer_ownership` (Transferencia de propiedad de un vehículo).
    
- `status_update` (Actualización del estado de un pedido).
    
- `promote_to_admin` (Promoción de usuarios a rol de administrador).
## 2. Caso Práctico 1: Transferencia de Propiedad Anónima

El objetivo es comprobar si el backend valida la identidad del solicitante al transferir un recurso.

- **El proceso:** 
	1. Se identifica un vehículo con el `ID: 1` cuyo propietario legítimo es un usuario llamado "John". 
	2. Se inicia una solicitud para transferir ese vehículo a una nueva cuenta de prueba. 
	3. Se intercepta la petición `POST` mediante el proxy (Burp Suite) y se envía al _Repeater_. 
	4. **El Exploit:** Se eliminan por completo las cookies y cualquier cabecera de autenticación de la petición HTTP, enviándola como un **usuario anónimo**.
    
- **Resultado:** El servidor acepta la petición y devuelve el mensaje _"Ownership is transferred"_. Al refrescar el navegador, el vehículo pasa a pertenecer a la cuenta del atacante sin que este haya presentado ninguna credencial válida.
## 3. Caso Práctico 2: Fraude mediante Reembolso Inseguro (`status_update`)

Se evalúa el endpoint encargado de modificar los estados de las órdenes de compra.

- **El proceso:**
    
    1. Se realiza la compra legítima de un vehículo, lo que descuenta el saldo de la cuenta del usuario.
        
    2. Se genera una petición para cambiar el estado del pedido a **`refunded`** (Reembolsado).
        
    3. Se intercepta la petición, se eliminan todas las cookies de autenticación en Burp Suite y se transmite el paquete limpio.
        
- **Resultado:** El backend procesa el cambio de estado de forma anónima. El usuario recibe el dinero de vuelta de manera inmediata en su balance de cuenta, pero conserva el vehículo disponible en la plataforma.
## 4. Caso Práctico 3: Escalada de Privilegios Completa (`promote_to_admin`)

El vector más grave consiste en comprometer la seguridad total del portal elevando los privilegios de un usuario común sin restricciones.

- **El proceso:**
    
    1. Se intercepta la solicitud del endpoint diseñado para promover cuentas a nivel de administración.
        
    2. Se remueven por completo las cookies de sesión del administrador para forzar una petición no autenticada.
        
    3. Se envía la solicitud indicando el nombre de usuario de la cuenta estándar.
        
- **Resultado:** El sistema responde confirmando la promoción. Al recargar la página del usuario común, el **portal de administración** (_admin dashboard_) se renderiza por completo, desbloqueando el acceso a todas las herramientas internas de la aplicación de manera permanente.
## Conclusión del Módulo

> **Fallo de Raíz:** El error común en el desarrollo de estas aplicaciones radica en proteger los menús o las vistas solo en el lado del cliente (frontend), permitiendo que cualquier usuario autenticado o anónimo interactúe con las funciones del backend si conoce la ruta de la API.
> 
> **Mitigación Obligatoria:** Cada endpoint administrativo debe contar con un _middleware_ de seguridad en el servidor que verifique de forma explícita y rigurosa dos cosas antes de ejecutar cualquier línea de código:
> 
> 1. Que la petición contenga un token válido (Autenticación).
>     
> 2. Que el rol asociado a ese token tenga explícitamente el privilegio de administrador (Autorización).
>